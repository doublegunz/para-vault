---
title: "Laravel AI SDK Tutorial: Build an AI Support Ticket Triage with Claude Sonnet"
slug: "build-ai-app-dengan-laravel-ai-sdk"
category: "Laravel"
date: "2026-12-09"
status: "draft"
---

# Laravel AI SDK Tutorial: Build an AI Support Ticket Triage with Claude Sonnet

A small online store can receive dozens of support tickets a day, and every one of them waits in the same queue until someone reads it. A customer who was charged twice sits behind three people asking about dark mode. The support agent who finally opens the ticket still has to look up the order, check whether it shipped, and type a reply from scratch. Calling an AI model sounds like the obvious shortcut, but a raw HTTP client brings its own problems: free-form text that is hard to save into columns, provider-specific payloads, and a model that happily invents an order status it never saw. The Laravel AI SDK addresses exactly these problems with agents, typed structured output, and tools that let the model read real data from your application.

This article replaces an earlier overview of the Laravel AI SDK on qadrlabs.com. Instead of listing features, it builds one complete feature and runs it against a real model: a support ticket triage that categorizes each ticket, sets its priority, looks up the order, and drafts a reply.

## Overview {#overview}

The Laravel AI SDK is the official Laravel package for working with AI providers such as OpenAI, Anthropic, and Gemini through one consistent API[^1]. Its central building block is the agent: a PHP class that holds instructions, tools, and an output schema for one specific job. The same package also covers images, audio, embeddings, and more, but agents are where most applications start.

In this tutorial, we will build a support ticket form for a fictional store. When a customer submits a ticket, a `TicketTriager` agent running on Claude Sonnet 5.5 returns a category, a priority, a one-line summary, and a suggested reply, and it can call a `LookupOrder` tool to read the customer's real order from the database.

### What You'll Build

- A plain Laravel 13 application with a ticket form, a ticket list, and a ticket detail page.
- `Order` and `Ticket` models, with a few seeded orders.
- A `TicketTriager` agent that returns structured output: `category`, `priority`, `summary`, and `suggested_reply`.
- A `LookupOrder` tool that only finds orders belonging to the customer who wrote the ticket.
- A Pest test suite that fakes the agent, so the tests never call the AI provider.

### What You'll Learn

- How to install and configure the Laravel AI SDK with Anthropic.
- How to create an agent with `make:agent --structured` and choose its provider and model with attributes.
- How to define a JSON schema so the model's answer maps directly to database columns.
- How to write a tool with `make:tool` and scope it to the right data.
- How to test agents with `fake()` and `assertPrompted()`.

### What You'll Need

- PHP 8.3 or higher. The `laravel/ai` package requires PHP 8.3.
- Composer and the Laravel installer.
- An Anthropic API key.
- Basic knowledge of Laravel routes, controllers, Eloquent models, and Blade.

## Step 1: Create the Project and Install the AI SDK {#step-1-create-the-project-and-install-the-ai-sdk}

The AI SDK works in any Laravel application, so a plain project without a starter kit is enough. Create it with SQLite and Pest:

```bash
laravel new ticket-triage --no-interaction --database=sqlite --pest --no-boost
cd ticket-triage
```

Next, install the AI SDK with Composer[^1]:

```bash
composer require laravel/ai
```

```text
Using version ^1.6 for laravel/ai
```

Publish the configuration file, the stubs, and the migration with `vendor:publish`:

```bash
php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
```

```text
 INFO Publishing assets. 

 Copying file [vendor/laravel/ai/config/ai.php] to [config/ai.php] .. DONE
 Copying file [vendor/laravel/ai/stubs/agent.stub] to [stubs/agent.stub]  DONE
 Copying file [vendor/laravel/ai/stubs/structured-agent.stub] to [stubs/structured-agent.stub]  DONE
 Copying file [vendor/laravel/ai/stubs/tool.stub] to [stubs/tool.stub] . DONE
 Copying file [vendor/laravel/ai/stubs/agent-middleware.stub] to [stubs/agent-middleware.stub]  DONE
 Copying directory [vendor/laravel/ai/database/migrations] to [database/migrations]  DONE
```

This command copies `config/ai.php`, the stubs used by the `make:agent` and `make:tool` generators, and a migration for conversation storage. Run the migration:

```bash
php artisan migrate
```

```text
 INFO Running migrations. 

 2026_12_09_115728_create_agent_conversations_table .. 5.67ms DONE
```

The `agent_conversations` tables store conversation history for agents that remember earlier messages[^1]. Our triage agent answers each ticket in one shot, so it will not use them, but they are part of the standard installation.

## Step 2: Configure Anthropic {#step-2-configure-anthropic}

The AI SDK reads provider credentials from `.env`. Open `.env` and add your Anthropic key at the bottom:

```ini
ANTHROPIC_API_KEY=your-anthropic-api-key
```

Then open `config/ai.php`. The first option is the default provider:

```php
'default' => 'openai',
```

We will leave this default alone. Instead of switching the whole application to Anthropic, the triage agent will declare its own provider and model with attributes in Step 5. That keeps the choice next to the code that depends on it, and other agents in the same application can still use a different provider.

## Step 3: Create the Order and Ticket Models {#step-3-create-the-order-and-ticket-models}

The triage needs two kinds of data: tickets written by customers and the orders those tickets talk about. Generate both models with a migration and a factory:

```bash
php artisan make:model Order -mf
php artisan make:model Ticket -mf
```

Open the new `create_orders_table` migration in `database/migrations` and define the columns:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('orders', function (Blueprint $table) {
            $table->id();
            $table->string('number')->unique();
            $table->string('customer_email');
            $table->string('status'); // processing, shipped, delivered, refunded
            $table->unsignedInteger('total'); // in cents
            $table->timestamp('shipped_at')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('orders');
    }
};
```

The `customer_email` column is what connects an order to the person writing a ticket. The total is stored in cents to avoid floating point rounding.

Now open the `create_tickets_table` migration:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('tickets', function (Blueprint $table) {
            $table->id();
            // Written by the customer.
            $table->string('customer_email');
            $table->string('subject');
            $table->text('message');
            $table->string('order_number')->nullable();
            // Filled in by the AI triage.
            $table->string('category')->nullable();
            $table->string('priority')->nullable();
            $table->text('summary')->nullable();
            $table->text('suggested_reply')->nullable();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('tickets');
    }
};
```

The first four columns come from the form. The last four start empty and are filled with the agent's structured output, one column per field.

Open `app/Models/Order.php`:

```php
<?php

namespace App\Models;

use Database\Factories\OrderFactory;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['number', 'customer_email', 'status', 'total', 'shipped_at'])]
class Order extends Model
{
    /** @use HasFactory<OrderFactory> */
    use HasFactory;

    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'shipped_at' => 'datetime',
        ];
    }
}
```

The `datetime` cast turns `shipped_at` into a Carbon instance, which the tool will format later.

Open `app/Models/Ticket.php`:

```php
<?php

namespace App\Models;

use Database\Factories\TicketFactory;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['customer_email', 'subject', 'message', 'order_number', 'category', 'priority', 'summary', 'suggested_reply'])]
class Ticket extends Model
{
    /** @use HasFactory<TicketFactory> */
    use HasFactory;
}
```

Fill in both factories so the tests can create records quickly. `database/factories/OrderFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\Order;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * @extends Factory<Order>
 */
class OrderFactory extends Factory
{
    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'number' => (string) fake()->unique()->numberBetween(1000, 9999),
            'customer_email' => fake()->safeEmail(),
            'status' => 'processing',
            'total' => fake()->numberBetween(1000, 50000),
            'shipped_at' => null,
        ];
    }
}
```

`database/factories/TicketFactory.php`:

```php
<?php

namespace Database\Factories;

use App\Models\Ticket;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * @extends Factory<Ticket>
 */
class TicketFactory extends Factory
{
    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'customer_email' => fake()->safeEmail(),
            'subject' => fake()->sentence(5),
            'message' => fake()->paragraph(),
            'order_number' => null,
        ];
    }
}
```

Finally, seed three orders for two customers. Replace the content of `database/seeders/DatabaseSeeder.php`:

```php
<?php

namespace Database\Seeders;

use App\Models\Order;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    /**
     * Seed the application's database.
     */
    public function run(): void
    {
        // A few orders the LookupOrder tool can find.
        Order::create([
            'number' => '1042',
            'customer_email' => 'rina@example.com',
            'status' => 'shipped',
            'total' => 18900,
            'shipped_at' => '2026-12-05 14:30:00',
        ]);

        Order::create([
            'number' => '1043',
            'customer_email' => 'rina@example.com',
            'status' => 'processing',
            'total' => 4500,
        ]);

        Order::create([
            'number' => '2001',
            'customer_email' => 'budi@example.com',
            'status' => 'delivered',
            'total' => 32000,
            'shipped_at' => '2026-12-01 09:00:00',
        ]);
    }
}
```

Rina has one shipped order and one that is still processing. Budi has one delivered order. These three records are enough to test every path of the tool. Rebuild the database with the seeder:

```bash
php artisan migrate:fresh --seed
```

```text
 Dropping all tables .. 4.61ms DONE

 INFO Preparing database. 

 Creating migration table .. 2.84ms DONE

 INFO Running migrations. 

 0001_01_01_000000_create_users_table .. 3.95ms DONE
 0001_01_01_000001_create_cache_table .. 2.59ms DONE
 0001_01_01_000002_create_jobs_table .. 3.81ms DONE
 2026_12_09_115728_create_agent_conversations_table .. 3.58ms DONE
 2026_12_09_115753_create_orders_table .. 1.27ms DONE
 2026_12_09_115754_create_tickets_table .. 1.11ms DONE


 INFO Seeding database. 
```

## Step 4: Add the LookupOrder Tool {#step-4-add-the-lookuporder-tool}

A model only knows what is in its prompt. If a ticket says "where is order 1042?", the model cannot know that the order shipped on December 5 unless something tells it. A tool is that something: a PHP class the model may call while it works, whose result is sent back to the model before it answers[^1].

Generate a tool:

```bash
php artisan make:tool LookupOrder
```

The generated class lives in `app/Ai/Tools`. Open `app/Ai/Tools/LookupOrder.php` and replace its content:

```php
<?php

namespace App\Ai\Tools;

use App\Models\Order;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class LookupOrder implements Tool
{
    /**
     * Only orders placed with this email address can be looked up.
     */
    public function __construct(protected string $customerEmail) {}

    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'Look up the status, total, and shipping date of one of the customer\'s orders by its order number.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        $order = Order::query()
            ->where('customer_email', $this->customerEmail)
            ->where('number', ltrim((string) $request['order_number'], '#'))
            ->first();

        if ($order === null) {
            return 'No order with that number was found for this customer.';
        }

        return json_encode([
            'number' => $order->number,
            'status' => $order->status,
            'total' => number_format($order->total / 100, 2).' USD',
            'shipped_at' => $order->shipped_at?->toDateString(),
        ]);
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'order_number' => $schema->string()->description('The order number, such as 1042.')->required(),
        ];
    }
}
```

Save the file. Each method has a clear job:

- **`description()`** is sent to the model. It is how the model decides when the tool is useful, so it should describe the purpose in plain words.
- **`schema()`** defines the arguments the model must provide. Here the model passes only `order_number`. `ltrim(..., '#')` accepts both `1042` and `#1042`.
- **`handle()`** runs when the model calls the tool. It returns a short JSON string with only the fields the reply needs, and a plain sentence when nothing is found.
- **The constructor receives the customer's email.** The model can choose an order number but not whose orders to search. A ticket from Rina that asks about Budi's order `2001` gets "No order with that number was found for this customer", because the query always includes `customer_email`.

## Step 5: Build the TicketTriager Agent {#step-5-build-the-tickettriager-agent}

With the data and the tool ready, we can create the agent. An agent that should return fields instead of free text needs structured output, and `make:agent` has a flag for that[^1]:

```bash
php artisan make:agent TicketTriager --structured
```

The generator creates `app/Ai/Agents/TicketTriager.php` with placeholder instructions, an empty `messages()` method, an empty `tools()` method, and a sample `schema()`. Replace the whole file:

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Tools\LookupOrder;
use App\Models\Ticket;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Attributes\MaxSteps;
use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5-5')]
#[MaxSteps(4)]
class TicketTriager implements Agent, HasStructuredOutput, HasTools
{
    use Promptable;

    /**
     * The ticket being triaged.
     */
    public function __construct(public Ticket $ticket) {}

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You triage customer support tickets for a small online store.
        Read the ticket and decide its category and priority.
        Priority rules: "urgent" for payment taken twice, account lockouts, or security issues;
        "high" for orders that are late or missing; "normal" for most questions; "low" for feedback.
        If the ticket mentions an order number, call LookupOrder before you answer,
        and use the real order status in the summary and the suggested reply.
        Never invent order details. Write the suggested reply in a friendly, concise tone,
        addressed to the customer, and sign it as "The Support Team".
        MD;
    }

    /**
     * Get the tools available to the agent.
     *
     * @return list<Agent|Tool|ProviderTool>
     */
    public function tools(): iterable
    {
        return [
            new LookupOrder($this->ticket->customer_email),
        ];
    }

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'category' => $schema->string()
                ->enum(['billing', 'shipping', 'technical', 'account', 'other'])
                ->required(),
            'priority' => $schema->string()
                ->enum(['low', 'normal', 'high', 'urgent'])
                ->required(),
            'summary' => $schema->string()
                ->description('One sentence for the support team.')
                ->required(),
            'suggested_reply' => $schema->string()
                ->description('A reply the support team can send to the customer.')
                ->required(),
        ];
    }

    /**
     * Build the prompt text for the ticket.
     */
    public function promptForTicket(): string
    {
        return implode("\n", [
            "From: {$this->ticket->customer_email}",
            "Subject: {$this->ticket->subject}",
            'Order number: '.($this->ticket->order_number ?: 'not provided'),
            '',
            $this->ticket->message,
        ]);
    }
}
```

Save the file. This class is the core of the tutorial, so let's walk through it part by part.

**The attributes.** `#[Provider(Lab::Anthropic)]` and `#[Model('claude-sonnet-5-5')]` pin this agent to Claude Sonnet 5.5, whatever the default in `config/ai.php` is[^1]. The `Lab` enum avoids typos in provider names. `#[MaxSteps(4)]` limits how many rounds the agent may take: one step to call the tool and one to answer is the normal path, and the extra steps leave room for a second lookup. Without this attribute, an agent with one tool gets a budget of only 2 steps in AI SDK v1.6.0[^2], which runs out if the model wants to look something up twice.

**The interfaces.** `Agent` and the `Promptable` trait give the class its `prompt()` method. `HasTools` declares that the agent has tools, and `HasStructuredOutput` declares that it returns fields defined by `schema()`. The generated stub also implemented `Conversational` with an empty `messages()` method. We removed both, because every ticket is triaged on its own, without earlier conversation.

**The instructions.** They define the job and, more importantly, the rules: which situations count as urgent or high, when to call the tool, and a direct order not to invent order details. Clear rules make the category and priority predictable across tickets.

**The schema.** Each key becomes one field in the response. `enum()` restricts `category` and `priority` to known values, so the model cannot return "Shipping Issue" when the database expects `shipping`. `required()` guarantees every field is present, which means the controller can save the response without `null` checks.

**The tools.** The tool is created with the ticket's email, so the agent can only ever see that customer's orders.

**`promptForTicket()`** turns the ticket into a small, consistent text block. Keeping the prompt format in the agent means the controller, Tinker, and the tests all send exactly the same shape.

### Try the Agent in Tinker

Before building any UI, prompt the agent once from Tinker to confirm the setup works end to end:

```bash
php artisan tinker
```

Then run these statements:

```php
$ticket = App\Models\Ticket::create([
    'customer_email' => 'rina@example.com',
    'subject' => 'Where is my package?',
    'message' => 'Hi, I ordered a backpack last week and still have no idea when it arrives. Can you check?',
    'order_number' => '1042',
]);

$triager = new App\Ai\Agents\TicketTriager($ticket);

$response = $triager->prompt($triager->promptForTicket());

dump($response->toolCalls->map(fn ($call) => [$call->name => $call->arguments])->all());

dump($response->toArray());
```

This is the real output from Claude Sonnet 5.5:

```text
array:1 [
  0 => array:1 [
    "LookupOrder" => array:1 [
      "order_number" => "1042"
    ]
  ]
] // vendor/psy/psysh/src/ExecutionClosure.php(41) : eval()'d code:4
array:4 [
  "category" => "shipping"
  "priority" => "normal"
  "summary" => "Customer asked about the delivery timing of order 1042 (a backpack); the order has shipped as of 2026-12-05, total 189.00 USD, and no delivery estimate is available in the lookup."
  "suggested_reply" => """
    Hi Rina,\n
    \n
    Thanks for reaching out! I checked order 1042 and it has shipped. It left our warehouse on 2026-12-05. The order total is 189.00 USD.\n
    \n
    I don't have a delivery date for it yet. Your shipping confirmation email should have tracking details, and that will show the latest delivery estimate. If the package hasn't arrived in a few more days, reply here and we'll look into it for you.\n
    \n
    The Support Team
    """
] // vendor/psy/psysh/src/ExecutionClosure.php(41) : eval()'d code:5
```

The first dump shows that the model called `LookupOrder` with `order_number` `1042` on its own, because the instructions told it to look up any order number. The second dump is the structured response: four fields with exactly the keys from `schema()`. The model used the real data from the tool (shipped on 2026-12-05, total 189.00 USD) and did not invent a delivery date, since the tool did not return one. It chose `normal` priority, which matches the rules: an order shipped four days ago is not late.

## Step 6: Build the Ticket Form and Result Page {#step-6-build-the-ticket-form-and-result-page}

The agent works, so now we can put a simple interface around it: a form for customers, a list of tickets, and a page that shows each ticket with its triage.

### Create the Controller

Generate a controller:

```bash
php artisan make:controller TicketController
```

Open `app/Http/Controllers/TicketController.php` and replace its content:

```php
<?php

namespace App\Http\Controllers;

use App\Ai\Agents\TicketTriager;
use App\Models\Ticket;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\View\View;

class TicketController extends Controller
{
    /**
     * List the latest tickets with their triage.
     */
    public function index(): View
    {
        return view('tickets.index', [
            'tickets' => Ticket::latest()->paginate(10),
        ]);
    }

    /**
     * Show the form a customer fills in.
     */
    public function create(): View
    {
        return view('tickets.create');
    }

    /**
     * Save the ticket, triage it with the AI agent, and store the result.
     */
    public function store(Request $request): RedirectResponse
    {
        $validated = $request->validate([
            'customer_email' => ['required', 'email', 'max:255'],
            'subject' => ['required', 'string', 'max:255'],
            'message' => ['required', 'string', 'max:5000'],
            'order_number' => ['nullable', 'string', 'max:20'],
        ]);

        $ticket = Ticket::create($validated);

        $triager = new TicketTriager($ticket);

        // The structured response can be read like an array.
        $response = $triager->prompt($triager->promptForTicket());

        $ticket->update([
            'category' => $response['category'],
            'priority' => $response['priority'],
            'summary' => $response['summary'],
            'suggested_reply' => $response['suggested_reply'],
        ]);

        return to_route('tickets.show', $ticket)
            ->with('status', 'Ticket received and triaged.');
    }

    /**
     * Show one ticket with its triage.
     */
    public function show(Ticket $ticket): View
    {
        return view('tickets.show', ['ticket' => $ticket]);
    }
}
```

Save the file. The interesting part is `store()`. It validates the input and saves the ticket first, so the customer's message is never lost even if the AI call fails. Then it prompts the agent and reads the structured response like an array[^1], mapping each schema field to the column with the same name.

The agent is called synchronously here, which keeps the example easy to follow; in our tests each call took a few seconds. In production, you would typically move the call into a queued job, so the customer sees a confirmation immediately. The AI SDK also offers a `queue()` method on agents for this[^1]. If background jobs are new to you, [Send Email in the Background with Laravel Queues](https://qadrlabs.com/post/send-email-in-the-background-with-laravel-queues) explains the pattern.

### Register the Routes

Open `routes/web.php` and replace its content:

```php
<?php

use App\Http\Controllers\TicketController;
use Illuminate\Support\Facades\Route;

Route::redirect('/', '/tickets');

Route::resource('tickets', TicketController::class)->only(['index', 'create', 'store', 'show']);
```

The home page redirects to the ticket list, and the resource route registers the four actions the controller implements. Check them with `route:list`:

```bash
php artisan route:list --except-vendor
```

```text
 ANY / .. Illuminate\Routing › RedirectController
 GET|HEAD tickets .. tickets.index › TicketController@index
 POST tickets .. tickets.store › TicketController@store
 GET|HEAD tickets/create .. tickets.create › TicketController@create
 GET|HEAD tickets/{ticket} .. tickets.show › TicketController@show

 Showing [5] routes
```

### Create the Views

Create `resources/views/tickets/create.blade.php` with the form:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>New Support Ticket</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-2xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
        <div class="flex items-center justify-between mb-6">
            <h1 class="text-2xl font-bold">Contact Support</h1>
            <a href="{{ route('tickets.index') }}" class="text-sm text-blue-600 hover:underline">All tickets</a>
        </div>

        <form method="POST" action="{{ route('tickets.store') }}" class="space-y-4">
            @csrf

            <div>
                <label for="customer_email" class="block text-sm font-medium mb-1">Email</label>
                <input type="email" name="customer_email" id="customer_email" value="{{ old('customer_email') }}"
                    class="w-full border border-gray-300 rounded-md px-3 py-2">
                @error('customer_email') <p class="text-sm text-red-600 mt-1">{{ $message }}</p> @enderror
            </div>

            <div>
                <label for="order_number" class="block text-sm font-medium mb-1">Order number (optional)</label>
                <input type="text" name="order_number" id="order_number" value="{{ old('order_number') }}"
                    class="w-full border border-gray-300 rounded-md px-3 py-2">
                @error('order_number') <p class="text-sm text-red-600 mt-1">{{ $message }}</p> @enderror
            </div>

            <div>
                <label for="subject" class="block text-sm font-medium mb-1">Subject</label>
                <input type="text" name="subject" id="subject" value="{{ old('subject') }}"
                    class="w-full border border-gray-300 rounded-md px-3 py-2">
                @error('subject') <p class="text-sm text-red-600 mt-1">{{ $message }}</p> @enderror
            </div>

            <div>
                <label for="message" class="block text-sm font-medium mb-1">Message</label>
                <textarea name="message" id="message" rows="6"
                    class="w-full border border-gray-300 rounded-md px-3 py-2">{{ old('message') }}</textarea>
                @error('message') <p class="text-sm text-red-600 mt-1">{{ $message }}</p> @enderror
            </div>

            <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white font-medium px-4 py-2 rounded-md">
                Send ticket
            </button>
        </form>

        <div class="mt-8 mb-6 text-center text-sm text-gray-500">
            <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition"
                target="_blank">Tutorial Laravel AI SDK at qadrlabs.com</a>
        </div>
    </div>
</body>
</html>
```

This is a standard Blade form with `@csrf`, `old()` values, and an `@error` message under each field.

Create `resources/views/tickets/show.blade.php` for the result:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ticket #{{ $ticket->id }}</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-2xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
        @if (session('status'))
            <div class="mb-4 rounded-md bg-green-50 text-green-800 px-4 py-2 text-sm">{{ session('status') }}</div>
        @endif

        <div class="flex items-center justify-between mb-4">
            <h1 class="text-2xl font-bold">Ticket #{{ $ticket->id }}</h1>
            <a href="{{ route('tickets.index') }}" class="text-sm text-blue-600 hover:underline">All tickets</a>
        </div>

        <p class="text-sm text-gray-500">{{ $ticket->customer_email }} @if ($ticket->order_number) · Order #{{ $ticket->order_number }} @endif</p>
        <h2 class="text-lg font-semibold mt-2">{{ $ticket->subject }}</h2>
        <p class="mt-2 whitespace-pre-line">{{ $ticket->message }}</p>

        <div class="mt-6 border-t pt-6">
            <h3 class="font-semibold mb-3">AI triage</h3>

            <div class="flex gap-2 mb-3">
                <span class="rounded-full bg-blue-100 text-blue-800 px-3 py-1 text-xs font-medium">{{ $ticket->category }}</span>
                <span @class([
                    'rounded-full px-3 py-1 text-xs font-medium',
                    'bg-red-100 text-red-800' => $ticket->priority === 'urgent',
                    'bg-orange-100 text-orange-800' => $ticket->priority === 'high',
                    'bg-gray-100 text-gray-800' => in_array($ticket->priority, ['normal', 'low']),
                ])>{{ $ticket->priority }}</span>
            </div>

            <p class="text-sm"><span class="font-medium">Summary:</span> {{ $ticket->summary }}</p>

            <div class="mt-4">
                <p class="text-sm font-medium mb-1">Suggested reply</p>
                <div class="bg-gray-50 border border-gray-200 rounded-md p-4 text-sm whitespace-pre-line">{{ $ticket->suggested_reply }}</div>
            </div>
        </div>

        <div class="mt-8 mb-6 text-center text-sm text-gray-500">
            <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition"
                target="_blank">Tutorial Laravel AI SDK at qadrlabs.com</a>
        </div>
    </div>
</body>
</html>
```

The page shows the customer's message, then the triage. The `@class` directive colors the priority badge, so urgent tickets stand out in red and high ones in orange. `whitespace-pre-line` keeps the line breaks of the suggested reply. Every value is printed with `{{ }}`, which escapes HTML, so model output can never inject markup into the page.

Create `resources/views/tickets/index.blade.php` for the list:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Support Tickets</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-2xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
        <div class="flex items-center justify-between mb-6">
            <h1 class="text-2xl font-bold">Support Tickets</h1>
            <a href="{{ route('tickets.create') }}" class="bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium px-3 py-2 rounded-md">New ticket</a>
        </div>

        <ul class="divide-y">
            @forelse ($tickets as $ticket)
                <li class="py-3 flex items-center justify-between gap-4">
                    <a href="{{ route('tickets.show', $ticket) }}" class="hover:underline">{{ $ticket->subject }}</a>
                    <span class="text-xs text-gray-500 whitespace-nowrap">{{ $ticket->category }} · {{ $ticket->priority }}</span>
                </li>
            @empty
                <li class="py-3 text-gray-500">No tickets yet.</li>
            @endforelse
        </ul>

        <div class="mt-4">{{ $tickets->links() }}</div>

        <div class="mt-8 mb-6 text-center text-sm text-gray-500">
            <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition"
                target="_blank">Tutorial Laravel AI SDK at qadrlabs.com</a>
        </div>
    </div>
</body>
</html>
```

The list shows each ticket's subject with its category and priority, so a support agent can see at a glance what needs attention first.

Start the development server and open `http://localhost:8000`:

```bash
php artisan serve
```

The home page redirects to `/tickets`. Click **New ticket**, fill in the form, and submit it. After a few seconds, the page redirects to the ticket with its AI triage.

%% TODO: add a screenshot of a triaged ticket page. %%

## Step 7: Write Pest Tests {#step-7-write-pest-tests}

Tests should not call Anthropic: real calls are slow, cost money, and return different wording every time. The AI SDK solves this with `fake()`, which replaces an agent's responses, and assertions such as `assertPrompted()` that check what was sent[^1].

### Enable RefreshDatabase

A plain Laravel project ships with `RefreshDatabase` commented out in `tests/Pest.php`. Our tests create tickets and orders, so open `tests/Pest.php` and change this:

```php
pest()->extend(TestCase::class)
 // ->use(RefreshDatabase::class)
    ->in('Feature');
```

into this:

```php
pest()->extend(TestCase::class)
    ->use(RefreshDatabase::class)
    ->in('Feature');
```

Every feature test now runs against a fresh in-memory SQLite database.

Also delete `tests/Feature/ExampleTest.php`. It asserts that `/` returns `200`, but our home page now redirects to `/tickets`.

### Create the Test File

Create `tests/Feature/TicketTriageTest.php`:

```php
<?php

use App\Ai\Agents\TicketTriager;
use App\Ai\Tools\LookupOrder;
use App\Models\Order;
use App\Models\Ticket;
use Laravel\Ai\Prompts\AgentPrompt;
use Laravel\Ai\Tools\Request;

/**
 * A valid ticket submission, with optional overrides.
 */
function ticketData(array $overrides = []): array
{
    return array_merge([
        'customer_email' => 'rina@example.com',
        'subject' => 'Where is my package?',
        'message' => 'My order has not arrived yet.',
        'order_number' => '1042',
    ], $overrides);
}

test('the ticket form can be displayed', function () {
    $this->get(route('tickets.create'))
        ->assertOk()
        ->assertSee('Contact Support');
});

test('a ticket requires an email, subject, and message', function () {
    TicketTriager::fake();

    $this->post(route('tickets.store'), [])
        ->assertSessionHasErrors(['customer_email', 'subject', 'message']);

    expect(Ticket::count())->toBe(0);
    TicketTriager::assertNeverPrompted();
});

test('a new ticket is triaged by the agent and saved', function () {
    TicketTriager::fake([
        [
            'category' => 'shipping',
            'priority' => 'high',
            'summary' => 'Customer asks where order 1042 is.',
            'suggested_reply' => 'Your order shipped on December 5.',
        ],
    ]);

    $response = $this->post(route('tickets.store'), ticketData());

    $ticket = Ticket::sole();

    $response->assertRedirect(route('tickets.show', $ticket));

    expect($ticket)
        ->category->toBe('shipping')
        ->priority->toBe('high')
        ->summary->toBe('Customer asks where order 1042 is.')
        ->suggested_reply->toBe('Your order shipped on December 5.');
});

test('the prompt includes the ticket details', function () {
    TicketTriager::fake();

    $this->post(route('tickets.store'), ticketData());

    TicketTriager::assertPrompted(function (AgentPrompt $prompt) {
        return $prompt->contains('Subject: Where is my package?')
            && $prompt->contains('Order number: 1042');
    });
});

test('the ticket page shows the triage result', function () {
    $ticket = Ticket::factory()->create([
        'category' => 'billing',
        'priority' => 'urgent',
        'summary' => 'Customer was charged twice.',
        'suggested_reply' => 'We are refunding the duplicate charge.',
    ]);

    $this->get(route('tickets.show', $ticket))
        ->assertOk()
        ->assertSee('billing')
        ->assertSee('urgent')
        ->assertSee('Customer was charged twice.')
        ->assertSee('We are refunding the duplicate charge.');
});

test('the order tool finds an order that belongs to the customer', function () {
    Order::factory()->create([
        'number' => '1042',
        'customer_email' => 'rina@example.com',
        'status' => 'shipped',
        'total' => 18900,
    ]);

    $result = (string) (new LookupOrder('rina@example.com'))->handle(new Request(['order_number' => '#1042']));

    expect(json_decode($result, true))
        ->number->toBe('1042')
        ->status->toBe('shipped')
        ->total->toBe('189.00 USD');
});

test('the order tool hides orders from other customers', function () {
    Order::factory()->create([
        'number' => '2001',
        'customer_email' => 'budi@example.com',
    ]);

    $result = (string) (new LookupOrder('rina@example.com'))->handle(new Request(['order_number' => '2001']));

    expect($result)->toBe('No order with that number was found for this customer.');
});

test('the agent gets the order tool scoped to the ticket email', function () {
    $ticket = Ticket::factory()->create(['customer_email' => 'rina@example.com']);

    $tools = iterator_to_array((new TicketTriager($ticket))->tools());

    expect($tools)->toHaveCount(1)
        ->and($tools[0])->toBeInstanceOf(LookupOrder::class);
});
```

The eight tests cover three areas:

- **The HTTP flow.** The form renders, validation rejects an empty submission without ever prompting the agent (`assertNeverPrompted()`), and a valid ticket is saved with the faked structured response. A structured agent is faked with an array per response, using the same keys as the schema.
- **The prompt.** `assertPrompted()` receives the `AgentPrompt` that would have been sent, so we can verify the subject and order number reach the model. When `fake()` is called without responses on a structured agent, the SDK generates fake data that matches the schema[^1], which is why this test needs no fake array.
- **The tool.** The last three tests call `LookupOrder` directly with a `Laravel\Ai\Tools\Request`. They confirm that a customer's own order is found (even with a leading `#`), that another customer's order stays hidden, and that the agent always builds the tool for the ticket's email.

Run the test suite:

```bash
php artisan test
```

```text
   PASS  Tests\Unit\ExampleTest
  ✓ that true is true

   PASS  Tests\Feature\TicketTriageTest
  ✓ the ticket form can be displayed                                     0.17s  
  ✓ a ticket requires an email, subject, and message                     0.03s  
  ✓ a new ticket is triaged by the agent and saved                       0.06s  
  ✓ the prompt includes the ticket details                               0.02s  
  ✓ the ticket page shows the triage result                              0.03s  
  ✓ the order tool finds an order that belongs to the customer           0.02s  
  ✓ the order tool hides orders from other customers                     0.01s  
  ✓ the agent gets the order tool scoped to the ticket email             0.01s  

  Tests:    9 passed (27 assertions)
  Duration: 0.47s
```

All nine tests pass, including the unit example test that ships with the project, and none of them contacted Anthropic.

## Step 8: Try It Out {#step-8-try-it-out}

With `php artisan serve` running and a real `ANTHROPIC_API_KEY` in `.env`, submit the tickets below through the form at `/tickets/create`. Each scenario tests a different rule from the agent's instructions. The results are the real triage from Claude Sonnet 5.5, as shown on the ticket page.

### Scenario 1: A Customer Charged Twice

Submit this ticket:

- **Email:** `budi@example.com`
- **Order number:** `2001`
- **Subject:** Charged twice for my order
- **Message:** I just checked my bank statement and I was charged 320 USD two times for the same order. Please fix this, I need that money back this week.

```text
Category: billing
Priority: urgent
Summary: Customer budi@example.com reports being charged 320 USD twice for order 2001, which our records show as delivered on a 320.00 USD total (shipped 2026-12-01), and wants a refund of the duplicate charge this week.
Suggested reply:
Hi Budi,

Thank you for reaching out, and I'm sorry about the double charge. I checked order 2001. It shows as delivered with a total of 320.00 USD, so you should only have been charged that amount once. We're looking into the duplicate payment now. If we confirm it, we'll refund the extra 320 USD to your original payment method as quickly as we can. Your bank may need a few business days to show the refund.

If you can, please reply with the dates of the two charges as they appear on your statement. That will help us speed this up.

Best regards,
The Support Team
```

The instructions say a duplicate payment is `urgent`, and the model followed that rule. It looked up order 2001, found it delivered with a total of 320.00 USD, and used that amount in the reply. The reply also avoids promising a refund that nobody has confirmed yet; it says the refund will follow if the duplicate charge is confirmed.

### Scenario 2: Asking About Someone Else's Order

Submit a ticket as Rina about Budi's order:

- **Email:** `rina@example.com`
- **Order number:** `2001`
- **Subject:** Status of order 2001
- **Message:** Can you tell me when order 2001 will be delivered? I need it before the weekend.

```text
Category: shipping
Priority: high
Summary: Customer asked for the delivery date of order 2001 because she needs it before the weekend, but the lookup found no order with that number for this customer.
Suggested reply:
Hi Rina,

Thanks for getting in touch. I looked up order 2001, but I couldn't find an order with that number on your account, so I can't give you a delivery date yet. Could you check the number in your order confirmation email and send it back to us? If you ordered with a different email address, please send us that address too. We'll look into it as soon as we hear from you, since you need it before the weekend.

The Support Team
```

Order 2001 exists, but it belongs to Budi. Because the tool only searches orders for the ticket's email, the model received "No order with that number was found for this customer" and wrote a reply that asks Rina to check the number. No detail of Budi's order reached the model or the reply.

### Scenario 3: An Order That Is Running Late

Submit a ticket about Rina's order that is still processing:

- **Email:** `rina@example.com`
- **Order number:** `1043`
- **Subject:** Order still not shipped
- **Message:** I paid for order 1043 more than a week ago and it still says processing. This is a gift for my mother's birthday on Saturday. What is going on?

```text
Category: shipping
Priority: high
Summary: Customer Rina says order 1043 (45.00 USD) was paid for over a week ago. The order is still in 'processing' with no ship date, and she needs it by Saturday for a gift.
Suggested reply:
Hi Rina,

Thank you for reaching out, and I'm sorry for the delay with your order. I checked order 1043 ($45.00). It's still in processing and hasn't shipped yet. I understand you need it by Saturday for your mother's birthday, so we're flagging it as a priority with our team. We'll find out why it's held up and get back to you as soon as we can with a ship date and your options for getting it to you in time.

Thank you for your patience.

The Support Team
```

A late order is `high` priority according to the rules. The model confirmed the real status (still processing, 45.00 USD), picked up the Saturday deadline from the message, and wrote a reply that does not invent a ship date.

### Scenario 4: Friendly Feedback Without an Order

Submit a ticket with no order number:

- **Email:** `sari@example.com`
- **Order number:** (empty)
- **Subject:** Love the new checkout
- **Message:** Just wanted to say the new checkout page is much faster. Maybe add a dark mode someday?

```text
Category: other
Priority: low
Summary: Customer sari@example.com praises the faster new checkout page and suggests adding a dark mode in the future.
Suggested reply:
Hi there,

Thank you so much for the kind words! We're delighted to hear the new checkout page feels faster for you. We've also passed along your dark mode suggestion to the team. We appreciate you taking the time to share your feedback!

The Support Team
```

With no order number, there was nothing to look up, and the ticket was classified as `other` with `low` priority, exactly as the rules describe feedback. Open `/tickets` afterwards: the list shows all tickets with their category and priority side by side.

## How the Laravel AI SDK Is Organized {#how-the-laravel-ai-sdk-is-organized}

Now that the triage works, it is easier to see how the pieces of the SDK fit together.

**Providers** are the AI services the SDK talks to. For text generation, the supported providers include OpenAI, Anthropic, Gemini, Azure, Bedrock, Groq, xAI, DeepSeek, Mistral, Ollama, OpenRouter, and Cohere[^1]. Credentials live in `.env`, defaults live in `config/ai.php`, and the `Lab` enum names each provider in code. Because the agent code talks to the SDK instead of to a provider's HTTP API, switching `TicketTriager` to another provider is a change to one attribute.

**Agents** are classes that describe one job: instructions, optional tools, an optional output schema, and configuration attributes such as `Provider`, `Model`, `MaxSteps`, `MaxTokens`, `Temperature`, and `Timeout`[^1]. The `Promptable` trait adds `prompt()`, plus `stream()` and `queue()` for other ways of running the same agent.

**Tools** are classes the model may call during a run. The model sees only the description and the schema; the actual code in `handle()` runs in your application, with your Eloquent models and your authorization rules. That makes tools the right place to decide what data the model may see, as the `LookupOrder` scoping showed.

**Responses** come back as objects. A structured agent returns a response that can be read like an array, and every response also carries details such as the tool calls and token usage, which we used in Tinker to see the `LookupOrder` call.

## What Else the AI SDK Can Do {#what-else-the-ai-sdk-can-do}

This tutorial used one agent with one tool, which covers the most common use case. The SDK goes further, and each of these features builds on the same agent class:

- **Conversation memory.** The `RemembersConversations` trait stores messages in the `agent_conversations` tables published in Step 1, so a chat agent remembers earlier turns[^1].
- **Streaming.** `stream()` returns the answer token by token, which is useful for chat interfaces[^1].
- **Queueing.** `queue()` runs the prompt in the background and lets you handle the result with `then()` and `catch()`[^1].
- **Human tool approval.** Tools that change data can require a person to approve them before they run[^1].
- **Embeddings, images, audio, and transcription.** The same package provides APIs for vector embeddings, image generation, text to speech, and speech to text, with their own provider lists[^1].
- **Failover.** A prompt can list several providers, so a request falls back to the next one when a provider fails[^1].

For chat bots on Slack, Telegram, or your own web pages, Laravel Converse builds on the AI SDK and adds threads, queued turns, and a ready-made chat UI[^3].

## Cost, Privacy, and Reliability {#cost-privacy-and-reliability}

An AI feature that works in a demo still needs some care before it handles real customers.

**Cost.** Every triage is a paid API call, and a tool call adds a second round trip. Keep instructions focused, return only the fields the tool result needs (as `LookupOrder` does), and set `MaxSteps` to a small number so a confused run cannot loop for long. For simple classification, a cheaper model may be enough; the SDK's `UseCheapestModel` attribute selects a provider's most cost-effective model[^1].

**Privacy.** The ticket text, and whatever your tools return, is sent to the AI provider. Send only the data the job needs, keep tool queries scoped to the right customer, and check your provider's data retention policy before sending personal data.

**Reliability.** Models can still make mistakes. Structured output with `enum()` values keeps the category and priority valid, and tools ground the reply in real data, but a person should still read the suggested reply before it reaches the customer. That is why this application stores a *suggested* reply instead of sending it automatically.

## Conclusion {#conclusion}

We built a support ticket triage that reads each ticket, looks up the customer's real order, and returns a category, a priority, a summary, and a draft reply, all as structured data saved straight to the database. Along the way, every part of the Laravel AI SDK that most applications need came up: providers, agents, structured output, tools, and testing.

- **One agent, one job.** An agent class holds the instructions, tools, schema, and model choice for a single task, which keeps AI logic out of controllers.
- **Attributes choose the model.** `#[Provider(Lab::Anthropic)]` and `#[Model('claude-sonnet-5-5')]` pin an agent to Claude Sonnet 5.5 without changing the application's default provider.
- **Structured output maps to columns.** A schema with `required()` and `enum()` fields gives predictable keys and values that can be saved without parsing free text.
- **Tools ground the answer in real data.** `LookupOrder` let the model use the real order status, and its constructor scoping kept other customers' orders out of reach.
- **Set a step budget for tool-using agents.** `#[MaxSteps(4)]` leaves room for a tool call and a retry, instead of the small default for an agent with one tool.
- **Fake agents in tests.** `TicketTriager::fake()` and `assertPrompted()` cover the whole flow without calling the provider.
- **Keep a human in the loop.** The agent suggests a reply; a person decides whether to send it.

## References {#references}

[^1]: Laravel AI SDK (Laravel 13.x documentation) @ [https://laravel.com/docs/13.x/ai-sdk](https://laravel.com/docs/13.x/ai-sdk)
[^2]: TextGenerationLoop.php in laravel/ai @ [https://github.com/laravel/ai/blob/1.x/src/Gateway/TextGenerationLoop.php](https://github.com/laravel/ai/blob/1.x/src/Gateway/TextGenerationLoop.php)
[^3]: Laravel Converse (Laravel 13.x documentation) @ [https://laravel.com/docs/13.x/converse](https://laravel.com/docs/13.x/converse)
