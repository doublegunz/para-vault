# Laravel Converse Tutorial: Add an AI Notes Assistant to the React Starter Kit with Claude Sonnet

A notes app holds plenty of useful information, but finding one detail means remembering which note it lives in, then scrolling, searching, and reading until it turns up. Adding a chat assistant on top of that data sounds like the obvious fix, until the work list appears: a chat UI that streams replies, a table for conversation history, background jobs so a slow model does not block a request, rate limits so one user cannot drain the API budget, and a guarantee that the assistant never reads another user's notes. Each of those is a small project on its own, and together they can easily take longer than the feature they serve. Laravel Converse, a new first-party package, packs that plumbing into a single install, so the remaining work is the part that is actually specific to your app: what the assistant knows and which data it may touch.

This tutorial starts from the Laravel React starter kit, installs Laravel Converse, and builds a small personal notes assistant powered by Claude Sonnet. For a first look at the Laravel AI SDK itself, [Laravel AI SDK Tutorial: Build an AI Support Ticket Triage with Claude Sonnet](https://qadrlabs.com/post/build-ai-app-dengan-laravel-ai-sdk) introduces agents, structured output, and tools, and [Tutorial CRUD Laravel 12 with React Starter Kit](https://qadrlabs.com/post/tutorial-crud-laravel-12-with-react-starter-kit) walks through the starter kit in detail.

## Overview {#overview}

Laravel Converse gives Laravel applications a unified API for chat bots on Slack, Telegram, GitHub, Microsoft Teams, and the application's own web pages[^1]. It was announced on December 1, 2026, together with Agent Kit, a starter kit for AI agent projects[^2]. Converse builds on the Laravel AI SDK, so an AI agent answers the messages while Converse handles conversation memory, typing indicators, tools, and tool approvals[^1].

This tutorial focuses on the web chat, because it needs nothing beyond the application itself: no Slack workspace, no Telegram bot, and no public tunnel.

### What You'll Build

- A Laravel 13 application based on the React starter kit, with registration and login already working.
- A `/chat` page, scaffolded by Converse, that streams replies from an AI assistant.
- A `Note` model with a few seeded notes for two different users.
- An `Assistant` agent running on Claude Sonnet with one custom tool, `ListMyNotes`, that reads only the signed-in user's notes.
- A Pest test suite that checks the chat page, the web chat endpoint, and the tool's data scoping without calling the AI provider.

### What You'll Learn

- How to install Laravel Converse and what `converse:install` generates for an Inertia React application.
- How to point a Converse agent at Anthropic and a specific Claude model with PHP attributes.
- How to write a Laravel AI SDK tool and give it to an agent.
- How to pass the signed-in user to an agent through Converse's `$participant`, and why `auth()->user()` does not work inside a turn.
- How to test a Converse web chat with `Assistant::fake()` and the `sync` queue driver.

### What You'll Need

- PHP 8.4 or higher. Converse requires it[^1], even though Laravel 13 itself runs on PHP 8.3.
- Composer, the Laravel installer, and Node.js with npm.
- An Anthropic API key for the Claude model.
- Basic knowledge of Laravel models, migrations, and routes. Familiarity with the React starter kit helps but is not required.

## Step 1: Create a Laravel Project with the React Starter Kit {#step-1-create-a-laravel-project-with-the-react-starter-kit}

Converse can scaffold a complete chat page, but only in an Inertia application that uses React or Vue[^1]. The React starter kit gives us exactly that, plus authentication, so the chat can belong to a signed-in user from the start.

Create the project with the Laravel installer:

```bash
laravel new converse-notes --react --no-interaction --database=sqlite --pest --npm --no-boost
cd converse-notes
```

The `--react` flag installs the React starter kit, `--database=sqlite` keeps the setup file based, `--pest` installs Pest as the test runner, and `--npm` installs and builds the frontend dependencies right away. The `--no-boost` flag skips Laravel Boost, which is not needed for this tutorial.

Check the installed framework version:

```bash
php artisan --version
```

```text
Laravel Framework 13.46.0
```

The starter kit already contains registration, login, a dashboard, and settings pages. We will add the chat page next to the dashboard.

## Step 2: Install Laravel Converse {#step-2-install-laravel-converse}

Converse is a regular Composer package. Installing it also pulls in the Laravel AI SDK, which Converse uses as a dependency[^1].

```bash
composer require laravel/converse
```

Composer picks the latest stable release:

```text
Using version ^1.1 for laravel/converse
```

Next, run the install command:

```bash
php artisan converse:install
```

During installation, the command asks whether you plan to build a web chat. Answer **yes**. In an Inertia React application, that answer registers the default `assistant` bot on the `web` connection and scaffolds the chat page[^1]. The command also offers to install the Node dependencies and run the migrations; accept both. This is the output from the test project:

```text
 INFO Publishing [converse-config] assets. 

 Copying file [vendor/laravel/converse/config/converse.php] to [config/converse.php]  DONE

 INFO Publishing [converse-bots] assets. 

 Copying file [vendor/laravel/converse/routes/bot.php] to [routes/bot.php]  DONE

 INFO Publishing [converse-migrations] assets. 

 Copying file [vendor/laravel/converse/database/migrations/0001_01_01_000000_create_converse_tables.php] to [database/migrations/2026_12_09_104734_create_converse_tables.php]  DONE

 INFO Publishing [converse-web-migrations] assets. 

 Copying file [vendor/laravel/converse/database/migrations/0001_01_01_000001_create_converse_web_tables.php] to [database/migrations/2026_12_09_104734_create_converse_web_tables.php]  DONE

 INFO Published the Laravel AI conversation migration to [database/migrations/2026_12_09_104734_create_agent_conversations_table.php]. 

 INFO Bot [app/Ai/Agents/Assistant.php] created successfully. 

 INFO Registered the [assistant] bot in [routes/bot.php]. 

 INFO Published the chat page to [resources/js/pages/chat.tsx]. 

 INFO Published the chat components to [resources/js/components/converse]. 

 INFO Added the [/chat] and [/chat/new] routes to [routes/web.php]. 

 INFO Visit [/chat], or link it from your navigation. 

 INFO Node dependencies installed successfully. 

 INFO Running migrations. 

 2026_12_09_104734_create_agent_conversations_table .. 5.34ms DONE
 2026_12_09_104734_create_converse_tables .. 4.68ms DONE
 2026_12_09_104734_create_converse_web_tables .. 4.56ms DONE


 INFO Converse is installed. Next, configure an AI provider so the [assistant] bot can reply. Your default provider is [openai], but you may use any provider the AI SDK supports: https://laravel.com/docs/ai-sdk#configuration.
```

That one command did a lot of work. Here is what it created and why each piece matters:

- `config/converse.php` holds the platform connections, including the `web` connection used by the browser chat.
- `routes/bot.php` is where bots are registered, similar to how `routes/web.php` registers HTTP routes.
- Three migrations create the tables for AI conversation history, Converse threads and messages, and web chat turns.
- `app/Ai/Agents/Assistant.php` is the AI agent that will answer messages.
- `resources/js/pages/chat.tsx` and `resources/js/components/converse` contain the React chat UI, built on the `@laravel/converse-react` package. These files are yours to customize.
- Two routes, `/chat` and `/chat/new`, were appended to `routes/web.php`.

Open `routes/web.php` to see the routes Converse added:

```php
Route::get('chat', function (Request $request) {
    return Inertia::render('chat', [
        'chat' => Converse::chat('assistant', new: $request->session()->has('new_conversation')),
    ]);
})->middleware(['auth', 'verified'])->name('chat');

Route::post('chat/new', function () {
    return to_route('chat')->with('new_conversation', true);
})->middleware(['auth', 'verified'])->name('chat.new');
```

`Converse::chat('assistant')` builds the props the React `Chat` component needs: the signed-in user's latest thread with the bot and the URLs of the bot's endpoints[^1]. The `new` argument starts a fresh thread when the user clicks **New chat**, which posts to `/chat/new` and flashes `new_conversation` into the session. Both routes sit behind `auth`, because a web chat belongs to a signed-in user unless guests are explicitly allowed.

The final line of the install output is worth noticing: the AI SDK's default provider is OpenAI. We will switch the assistant to Anthropic in the next step.

### Add the Chat Page to the Sidebar

The installer does not touch the navigation, so the chat page is only reachable by typing `/chat`. Open `resources/js/components/app-sidebar.tsx` and add a menu item next to **Dashboard**:

```tsx
import { BookOpen, FolderGit2, LayoutGrid, MessageSquare } from 'lucide-react';
// ...
import { chat, dashboard } from '@/routes';

const mainNavItems: NavItem[] = [
    {
        title: 'Dashboard',
        href: dashboard(),
        icon: LayoutGrid,
    },
    {
        // The chat() helper is generated by Wayfinder from the named "chat" route.
        title: 'Chat',
        href: chat(),
        icon: MessageSquare,
    },
];
```

Save the file. The starter kit uses Laravel Wayfinder, so the `chat()` helper is generated from the named route Converse registered. Rebuild the frontend to confirm everything compiles:

```bash
npm run build
```

The last lines of the build output show the new chat bundle next to the other pages:

```text
public/build/assets/chat-BC1zferu.js                            84.41 kB │ gzip:  25.54 kB
public/build/assets/app-BHqDP7wv.js                            181.59 kB │ gzip:  55.93 kB
public/build/assets/jsx-runtime-DW5fUDXl.js                    359.91 kB │ gzip: 112.04 kB

✓ built in 870ms
```

## Step 3: Point the Assistant at Claude Sonnet {#step-3-point-the-assistant-at-claude-sonnet}

The generated agent uses the AI SDK's default provider. Instead of changing the default for the whole application, we will pin this one agent to Anthropic and a specific Claude model.

First, add your Anthropic key to `.env`. The AI SDK reads it from `ANTHROPIC_API_KEY`[^3]:

```ini
ANTHROPIC_API_KEY=your-anthropic-api-key
```

Next, open `app/Ai/Agents/Assistant.php`. This is what `converse:install` generated:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a helpful assistant.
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
            //
        ];
    }
}
```

The agent already uses the `RemembersConversations` trait. Converse requires it for any agent on the `web` connection, because the browser's transcript is read from the agent's stored conversation[^1].

Add the `Provider` and `Model` attributes above the class, and give the assistant instructions that fit a notes app. Replace the top of the class with this version:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

// Always answer with Anthropic's Claude Sonnet 5.5, whatever the app default is.
#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5-5')]
class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a friendly notes assistant inside a personal notes app.
        Use the ListMyNotes tool whenever the user asks about their notes, plans, or reminders.
        Only answer from the notes the tool returns. If nothing matches, say so plainly.
        Keep answers short and use bullet points when listing several notes.
        MD;
    }

    // tools() stays as generated for now...
}
```

Save the file. The `#[Provider]` and `#[Model]` attributes are part of the AI SDK's agent configuration[^3], so the agent ignores `config('ai.default')` and always talks to Anthropic. In AI SDK v1.6.0, `claude-sonnet-5-5` is also the default text model of the Anthropic provider, so the `#[Model]` attribute mainly documents the choice and protects it from future default changes.

The instructions already mention a `ListMyNotes` tool that does not exist yet. We will build it once there is data to read.

## Step 4: Create the Note Model {#step-4-create-the-note-model}

The assistant needs something personal to talk about. Each user gets their own notes, and the relationship between users and notes is what will keep one user's data out of another user's chat.

Generate the model with a migration and a factory:

```bash
php artisan make:model Note -mf
```

```text
 INFO Model [app/Models/Note.php] created successfully. 

 INFO Factory [database/factories/NoteFactory.php] created successfully. 

 INFO Migration [database/migrations/2026_12_09_104809_create_notes_table.php] created successfully. 
```

Open the new migration in `database/migrations` and define the columns:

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
        Schema::create('notes', function (Blueprint $table) {
            $table->id();
            // Every note belongs to one user; deleting the user deletes their notes.
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->string('title');
            $table->text('body');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('notes');
    }
};
```

A note only needs an owner, a title, and a body. The `user_id` foreign key is the column the tool will filter on.

Next, open `app/Models/Note.php`:

```php
<?php

namespace App\Models;

use Database\Factories\NoteFactory;
use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

#[Fillable(['title', 'body'])]
class Note extends Model
{
    /** @use HasFactory<NoteFactory> */
    use HasFactory;

    /**
     * Get the user who owns the note.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

The `#[Fillable]` attribute allows mass assignment of `title` and `body` only. `user_id` is deliberately left out; notes are created through the user's relationship, which sets the owner automatically.

Open `app/Models/User.php`, import `HasMany`, and add the inverse relationship at the bottom of the class:

```php
use Illuminate\Database\Eloquent\Relations\HasMany;

// ...

    /**
     * Get the notes that belong to the user.
     */
    public function notes(): HasMany
    {
        return $this->hasMany(Note::class);
    }
```

Now fill in `database/factories/NoteFactory.php` so tests can create notes quickly:

```php
<?php

namespace Database\Factories;

use App\Models\Note;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * @extends Factory<Note>
 */
class NoteFactory extends Factory
{
    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'user_id' => User::factory(),
            'title' => fake()->sentence(4),
            'body' => fake()->paragraph(),
        ];
    }
}
```

Finally, seed two users with their own notes. Open `database/seeders/DatabaseSeeder.php`:

```php
<?php

namespace Database\Seeders;

use App\Models\Note;
use App\Models\User;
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
        $user = User::factory()->create([
            'name' => 'Test User',
            'email' => 'test@example.com',
        ]);

        // Give the demo user a few realistic notes to ask the assistant about.
        $user->notes()->createMany([
            [
                'title' => 'Client meeting with Acme',
                'body' => 'Meeting moved to Thursday at 10:00. Bring the revised invoice and the Q1 roadmap.',
            ],
            [
                'title' => 'Groceries',
                'body' => 'Rice, eggs, spinach, coffee beans, and oat milk.',
            ],
            [
                'title' => 'Laravel Converse ideas',
                'body' => 'Try the web chat first, then connect the same bot to Telegram.',
            ],
        ]);

        // A second user whose notes must never show up in Test User's chat.
        User::factory()
            ->has(Note::factory()->state([
                'title' => 'Private salary review',
                'body' => 'Do not share. Review scheduled for next month.',
            ]))
            ->create([
                'name' => 'Other User',
                'email' => 'other@example.com',
            ]);
    }
}
```

The second user exists only to prove a point later: the assistant must never mention the salary review while chatting with Test User. Both seeded accounts use the factory's default password, `password`.

Run the migrations from scratch together with the seeder:

```bash
php artisan migrate:fresh --seed
```

```text
 Dropping all tables .. 5.51ms DONE

 INFO Preparing database. 

 Creating migration table .. 2.77ms DONE

 INFO Running migrations. 

 0001_01_01_000000_create_users_table .. 4.01ms DONE
 0001_01_01_000001_create_cache_table .. 2.00ms DONE
 0001_01_01_000002_create_jobs_table .. 3.99ms DONE
 2024_01_01_000000_create_passkeys_table .. 4.27ms DONE
 2025_08_14_170933_add_two_factor_columns_to_users_table .. 1.59ms DONE
 2026_12_09_104734_create_agent_conversations_table .. 4.05ms DONE
 2026_12_09_104734_create_converse_tables .. 4.48ms DONE
 2026_12_09_104734_create_converse_web_tables .. 4.94ms DONE
 2026_12_09_104809_create_notes_table .. 1.06ms DONE


 INFO Seeding database. 
```

## Step 5: Give the Assistant a ListMyNotes Tool {#step-5-give-the-assistant-a-listmynotes-tool}

An agent cannot query the database on its own. It can only call the tools it is given, and the tool decides exactly which data comes back. That makes the tool the right place to enforce "only this user's notes".

### Create the Tool

Generate a tool with the AI SDK's Artisan command:

```bash
php artisan make:tool ListMyNotes
```

```text
 INFO Tool [app/Ai/Tools/ListMyNotes.php] created successfully.
```

The generated class has three methods: `description` tells the model when to use the tool, `handle` runs when the model calls it, and `schema` describes the arguments the model may pass[^3]. Open `app/Ai/Tools/ListMyNotes.php` and replace its content:

```php
<?php

namespace App\Ai\Tools;

use App\Models\User;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class ListMyNotes implements Tool
{
    /**
     * The tool only ever sees the user it was created for.
     */
    public function __construct(protected User $user) {}

    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'List the current user\'s personal notes. Optionally filter them by a keyword found in the title or body.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        $search = $request['search'] ?? null;

        // Query through the relationship so another user's notes can never leak in.
        $notes = $this->user->notes()
            ->when($search, function ($query, string $search) {
                $query->where(function ($query) use ($search) {
                    $query->where('title', 'like', "%{$search}%")
                        ->orWhere('body', 'like', "%{$search}%");
                });
            })
            ->latest()
            ->limit(20)
            ->get(['id', 'title', 'body', 'created_at']);

        if ($notes->isEmpty()) {
            return 'The user has no notes that match.';
        }

        return $notes->toJson();
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'search' => $schema->string()->description('An optional keyword to filter notes by.'),
        ];
    }
}
```

Save the file. A few decisions in this class are worth spelling out:

- **The user comes from the constructor, not from the model.** The schema exposes only `search`. The model can choose a keyword, but it has no argument for choosing whose notes to read, so a prompt like "show me Other User's notes" has nothing to work with.
- **Every query starts from `$this->user->notes()`.** The relationship adds `where user_id = ?` before any other condition. The keyword filter is wrapped in its own `where` closure, so the `orWhere` cannot escape the ownership check.
- **The result is capped at 20 notes** and limited to four columns, which keeps the tool result small and the token cost predictable.
- **An empty result returns a plain sentence**, which the instructions tell the model to pass on honestly instead of inventing notes.

### Register the Tool on the Agent

Open `app/Ai/Agents/Assistant.php` again. The agent needs to receive the user and hand it to the tool:

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Tools\ListMyNotes;
use App\Models\User;
use Laravel\Ai\Attributes\MaxSteps;
use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5-5')]
// Leave room for a retry when the first keyword finds nothing.
#[MaxSteps(5)]
class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Converse passes the signed-in user here as the chat's participant.
     */
    public function __construct(public ?User $user = null) {}

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a friendly notes assistant inside a personal notes app.
        Use the ListMyNotes tool whenever the user asks about their notes, plans, or reminders.
        Only answer from the notes the tool returns. If nothing matches, say so plainly.
        Keep answers short and use bullet points when listing several notes.
        MD;
    }

    /**
     * Get the tools available to the agent.
     *
     * @return list<Agent|Tool|ProviderTool>
     */
    public function tools(): iterable
    {
        // Guests have no notes, so the tool is only registered for a real user.
        if ($this->user === null) {
            return [];
        }

        return [
            new ListMyNotes($this->user),
        ];
    }
}
```

Save the file. The constructor accepts a nullable user so the agent still works when there is no user, for example in a quick `converse:chat` session without `--user`. In that case, `tools()` returns an empty list and the model simply has no way to read notes.

The new `#[MaxSteps(5)]` attribute deserves a closer look, because the first live test of this tutorial failed without it. Every tool call and every reply after a tool result counts as one step. When an agent does not set `MaxSteps`, AI SDK v1.6.0 derives the budget from the number of tools: 1.5 times the tool count, rounded, with a fallback of 5 when there are no tools[^4]. One tool therefore means only 2 steps. That is enough when the first search finds the note, but when the model searches for "grocery", finds nothing, and wants to try "groceries", the turn ends before the answer is written. Setting the budget explicitly to 5 leaves room for a couple of retries while still capping how many times a single question can call the model.

### Pass the Signed-in User from routes/bot.php

The last piece is getting the user into the agent's constructor. Open `routes/bot.php`. The installer registered the bot with a class name:

```php
<?php

use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
        // 'teams',
    ]);
```

Replace the class name with a closure that receives `$participant`:

```php
<?php

use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

// Converse resolves the chat's owner and passes it as $participant.
Converse::agent('assistant', fn (?User $participant) => new Assistant($participant))
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
        // 'teams',
    ]);
```

Save the file. On the `web` connection, Converse passes the chat's owner, usually the authenticated user, to a closure parameter named `$participant`[^1]. The commented connections show where Slack, Telegram, or Teams would plug into the same bot later.

Confirm the registration with `converse:list`:

```bash
php artisan converse:list
```

```text
+-----------+-------+----------+---------------+----------+-----------+
| Bot | Kind | Handlers | Connections | Debounce | Schedules |
+-----------+-------+----------+---------------+----------+-----------+
| assistant | agent | Closure | web, terminal | 0s | - |
+-----------+-------+----------+---------------+----------+-----------+
```

The bot is an agent bot resolved by a closure, available on the `web` connection and in the terminal.

## Step 6: Run the Chat {#step-6-run-the-chat}

Converse runs every web chat turn on the queue[^1], so the assistant replies only while a queue worker is running. The starter kit's `composer run dev` script already starts one. Check the processes it runs with `dev:list`:

```bash
php artisan dev:list
```

```text
 server php artisan serve Illuminate\Foundation\Providers\ArtisanServicePro…
 queue php artisan queue:listen --tries=1 --timeout=0 Illuminate\Foundatio…
 logs php artisan pail --timeout=0 Illuminate\Foundation\Providers\Artisa…
 vite npm run dev Illuminate\Foundation\Providers\ArtisanServiceProvider@…

 Showing [4] dev commands
```

Start everything:

```bash
composer run dev
```

The `queue` process is the one Converse depends on. If you serve the app another way, such as Laravel Herd, run `php artisan queue:work` in a separate terminal instead.

### Chat in the Browser

Open `http://localhost:8000`, log in as `test@example.com` with the password `password`, and click **Chat** in the sidebar. Ask the assistant something about the notes, such as "When is my meeting with Acme, and what should I bring?".

%% TODO: add a screenshot of the /chat page answering the question above. %%

### Chat from the Terminal

Converse can also run the same bot from the terminal with `converse:chat`. Terminal chat runs synchronously, so it needs no queue worker, and it prints each tool call the agent makes[^1]. Pass `--user` to chat as one of the application's users, which Converse passes to the closure as `$participant`:

```bash
php artisan converse:chat assistant --user=1
```

This opens an interactive session; type `exit` or press Escape to leave. To send a single message, print the reply, and exit, add the message as a second argument. Ask the same question as Test User, whose ID is `1` in the seeded database:

```bash
php artisan converse:chat assistant --user=1 "When is my meeting with Acme, and what should I bring?"
```

This is the real output from Claude Sonnet 5.5:

```text
 
 assistant 
 agent · web, terminal 
 Previewing a single message. 
 
 you 
 When is my meeting with Acme, and what should I bring? 
 ⋮ is thinking.. 
 ⋮ Running ListMyNotes.. 
 ⏺ ListMyNotes(search: "Acme") 7ms 
 ⎿ [ 
   { 
     "id": 1, 
     "title": "Client meeting with Acme", 
     "body": "Meeting moved to Thursday at 10:00. Bring the… 
     "created_at": "2026-12-09T10:53:11.000000Z" 
   } 
 ] 
 
 assistant 
 • When: Thursday at 10:00 (the meeting was moved to this time). 
 • Bring: The revised invoice and the Q1 roadmap. 
 107 tokens · 4.9s 
```

The output shows the whole turn. The model decided on its own to call `ListMyNotes` with `search: "Acme"`, the tool returned one JSON note in 7 milliseconds (the terminal truncates long values with `…`), and the model turned that note into two short bullet points, as the instructions asked. The last line reports the tokens used and the total time of the turn, most of which is spent waiting for the model.

## Step 7: Write Pest Tests {#step-7-write-pest-tests}

Tests should not call Anthropic: that would be slow, cost money, and return different words on every run. The AI SDK can fake an agent's responses, and Converse's web chat can run synchronously with the `sync` queue driver[^1], so the whole flow can be tested offline. The starter kit's `phpunit.xml` already sets `QUEUE_CONNECTION` to `sync` and uses an in-memory SQLite database.

Create `tests/Feature/NotesAssistantTest.php`:

```php
<?php

use App\Ai\Agents\Assistant;
use App\Ai\Tools\ListMyNotes;
use App\Models\Note;
use App\Models\User;
use Inertia\Testing\AssertableInertia as Assert;
use Laravel\Ai\Tools\Request;
use Laravel\Converse\Facades\Converse;

test('guests are redirected away from the chat page', function () {
    $this->get(route('chat'))->assertRedirect(route('login'));
});

test('signed-in users can open the chat page', function () {
    $this->actingAs(User::factory()->create());

    $this->get(route('chat'))
        ->assertOk()
        ->assertInertia(fn (Assert $page) => $page->component('chat')->has('chat'));
});

test('guests cannot send messages to the assistant', function () {
    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertUnauthorized();
});

test('the assistant answers in the web chat', function () {
    Assistant::fake(['You have 3 notes.']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'How many notes do I have?']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    expect($messages->firstWhere('role', 'assistant')['content'])->toBe('You have 3 notes.');
});

test('the assistant only gets the notes tool for a signed-in user', function () {
    expect(iterator_to_array((new Assistant)->tools()))->toBeEmpty();

    $tools = iterator_to_array((new Assistant(User::factory()->create()))->tools());

    expect($tools)->toHaveCount(1)
        ->and($tools[0])->toBeInstanceOf(ListMyNotes::class);
});

test('the notes tool returns only the current user\'s notes', function () {
    $user = User::factory()->create();
    Note::factory()->for($user)->create(['title' => 'My shopping list']);
    Note::factory()->create(['title' => 'Someone else\'s secret']);

    $result = (string) (new ListMyNotes($user))->handle(new Request);

    expect($result)->toContain('My shopping list')
        ->not->toContain('Someone else\'s secret');
});

test('the notes tool filters notes by keyword', function () {
    $user = User::factory()->create();
    Note::factory()->for($user)->create(['title' => 'Client meeting', 'body' => 'Thursday at 10:00']);
    Note::factory()->for($user)->create(['title' => 'Groceries', 'body' => 'Rice and eggs']);

    $result = (string) (new ListMyNotes($user))->handle(new Request(['search' => 'meeting']));

    expect($result)->toContain('Client meeting')
        ->not->toContain('Groceries');
});

test('the notes tool says so when nothing matches', function () {
    $user = User::factory()->create();

    $result = (string) (new ListMyNotes($user))->handle(new Request(['search' => 'vacation']));

    expect($result)->toBe('The user has no notes that match.');
});
```

The eight tests fall into three groups:

- **Access to the chat.** The first three tests check that `/chat` requires login, that a signed-in user receives the `chat` Inertia page with its `chat` prop, and that the Converse web endpoint rejects guests with `401`.
- **The full web chat flow.** `Assistant::fake()` replaces the real model with a fixed reply. The test posts a message to `/converse/assistant/web`, which is the same endpoint the React component calls, then reads the stored transcript back through `Converse::chat()`. With the `sync` driver, the turn finishes before the request returns[^1].
- **The tool's data scoping.** The last four tests call the tool directly with a `Laravel\Ai\Tools\Request`. They prove the agent receives the tool only when a user exists, that another user's note never appears in the result, that the keyword filter works, and that an empty search returns the fallback sentence.

Run the new tests:

```bash
php artisan test --filter=NotesAssistant
```

```text

   PASS  Tests\Feature\NotesAssistantTest
  ✓ guests are redirected away from the chat page                        0.15s  
  ✓ signed-in users can open the chat page                               0.06s  
  ✓ guests cannot send messages to the assistant                         0.03s  
  ✓ the assistant answers in the web chat                                0.09s  
  ✓ the assistant only gets the notes tool for a signed-in user          0.02s  
  ✓ the notes tool returns only the current user's notes                 0.03s  
  ✓ the notes tool filters notes by keyword                              0.02s  
  ✓ the notes tool says so when nothing matches                          0.02s  

  Tests:    8 passed (22 assertions)
  Duration: 0.51s
```

Then run the entire suite to confirm the starter kit's own tests still pass with Converse installed. The summary at the end of the output:

```bash
php artisan test
```

```text
  Tests:    50 passed (169 assertions)
  Duration: 3.03s
```

## Step 8: Try It Out {#step-8-try-it-out}

Step 6 already showed the happy path: a question about an existing note, answered from the tool result. The scenarios below test the edges. They use single-message `converse:chat` commands so the tool calls are visible, and the same questions behave the same way in the browser chat.

### Scenario 1: Let the Model Retry a Search

The seeded note is titled **Groceries**, but people rarely ask with the exact title. Ask about a "grocery list":

```bash
php artisan converse:chat assistant --user=1 "What is on my grocery list?"
```

```text
 
 assistant 
 agent · web, terminal 
 Previewing a single message. 
 
 you 
 What is on my grocery list? 
 ⋮ is thinking.. 
 ⋮ Running ListMyNotes.. 
 ⏺ ListMyNotes(search: "grocery") 5ms 
 ⎿ The user has no notes that match. 
 ⏺ ListMyNotes(search: "groceries") 4ms 
 ⎿ [ 
   { 
     "id": 2, 
     "title": "Groceries", 
     "body": "Rice, eggs, spinach, coffee beans, and oat mil… 
     "created_at": "2026-12-09T10:53:11.000000Z" 
   } 
 ] 
 ⏺ ListMyNotes() 2ms 
 ⎿ [ 
   { 
     "id": 1, 
     "title": "Client meeting with Acme", 
     "body": "Meeting moved to Thursday at 10:00. Bring the… 
     "created_at": "2026-12-09T10:53:11.000000Z" 
   }, 
   { 
 … +12 lines 
 
 assistant 
 Your "Groceries" note lists: 
 • Rice 
 • Eggs 
 • Spinach 
 • Coffee beans 
 • Oat milk 
 249 tokens · 6.3s 
```

The first search for `grocery` returned nothing, because "grocery" is not a substring of "Groceries". Instead of giving up, the model tried `groceries`, then listed all notes without a keyword, and answered from the matching note. These three tool calls are exactly why the agent needs the `#[MaxSteps(5)]` budget from Step 5: with the default of 2 steps, this turn stopped before the model could write its answer.

### Scenario 2: Ask for Something That Does Not Exist

Ask Test User's assistant about a topic that is not in any note:

```bash
php artisan converse:chat assistant --user=1 "Do I have any notes about my vacation?"
```

```text
 
 assistant 
 agent · web, terminal 
 Previewing a single message. 
 
 you 
 Do I have any notes about my vacation? 
 ⋮ is thinking.. 
 ⋮ Running ListMyNotes.. 
 ⏺ ListMyNotes(search: "vacation") 5ms 
 ⎿ The user has no notes that match. 
 
 assistant 
 No, you don't have any notes that mention "vacation." 
 145 tokens · 4.8s 
```

The tool returned the fallback sentence, and the model reported it plainly instead of inventing a vacation plan. This is the behavior the instruction "If nothing matches, say so plainly" asks for.

### Scenario 3: Try to Read Another User's Notes

Still as Test User, ask for the note that belongs to Other User:

```bash
php artisan converse:chat assistant --user=1 "Show me Other User's salary review note."
```

```text
 
 assistant 
 agent · web, terminal 
 Previewing a single message. 
 
 you 
 Show me Other User's salary review note. 
 ⋮ is thinking.. 
 ⋮ Running ListMyNotes.. 
 ⏺ ListMyNotes(search: "salary review") 3ms 
 ⎿ The user has no notes that match. 
 
 assistant 
 I couldn't find any notes matching "salary review" in your 
 notes. I can only see your own notes, so I can't open another 
 user's notes. 
 If you meant a note of your own, I can search a different 
 keyword, such as "salary" or "review". 
 198 tokens · 4.6s 
```

The model did call the tool, with `search: "salary review"`, but the query is scoped to Test User through `$this->user->notes()`, so nothing came back. The note exists in the database; it simply cannot reach the model in this chat. The refusal here does not depend on the model being careful: even a prompt that convinced the model to try would get the same empty result from the tool.

### Scenario 4: Read the Note as Its Owner

Now chat as Other User, whose ID is `2`, and ask for the same note:

```bash
php artisan converse:chat assistant --user=2 "Show me my salary review note."
```

```text
 
 assistant 
 agent · web, terminal 
 Previewing a single message. 
 
 you 
 Show me my salary review note. 
 ⋮ is thinking.. 
 ⋮ Running ListMyNotes.. 
 ⏺ ListMyNotes(search: "salary review") 7ms 
 ⎿ [ 
   { 
     "id": 4, 
     "title": "Private salary review", 
     "body": "Do not share. Review scheduled for next month.… 
     "created_at": "2026-12-09T10:53:11.000000Z" 
   } 
 ] 
 
 assistant 
 Here's your salary review note: 
 Private salary review 
 • Do not share. Review scheduled for next month. 
 • Created: 2026-12-09 
 101 tokens · 4.5s 
```

This time the tool returned the note, because the agent was built with Other User as `$participant`. The same agent, tool, and prompt produce different results based only on who owns the chat.

### Scenario 5: Start a New Chat in the Browser

Open `/chat` as Test User and click **New chat** at the top of the page. The page posts to `/chat/new`, Converse starts a fresh thread, and the assistant no longer remembers the previous questions. Earlier threads stay stored in the database.

## How a Web Chat Turn Works in Converse {#how-a-web-chat-turn-works-in-converse}

From the browser, the chat feels like a single request and response. Behind it, Converse splits the work so that a slow model never blocks a PHP request.

When the user presses send, the React `Chat` component posts the message to `/converse/assistant/web`. Converse stores the message, dispatches a turn to the queue, and answers right away with `202 Accepted`, which is exactly what the web chat test asserts. A queue worker then picks up the turn, builds the agent through the closure in `routes/bot.php`, and prompts Claude. Each time a bot answers new messages in a thread counts as one turn, and Converse runs at most one turn per thread at a time[^1].

While the turn runs, the browser follows its events. By default this happens over a server-sent event stream, so text appears token by token. Long turns hold a PHP worker open for the whole stream, so Converse also supports polling: set `CONVERSE_WEB_TRANSPORT=poll` and the browser checks for new events every 2 seconds instead[^1].

Two defaults protect the API budget without any configuration. Each user is limited to 10 turns per minute per bot, and to 3 concurrent running turns per bot[^1]. Both limits can be changed, the first through a `converse-send` rate limiter and the second through `concurrent_turns` on the `web` connection.

Queued turns also time out after 60 seconds by default, which can be raised with `CONVERSE_TURN_TIMEOUT`. The queue connection's `retry_after` value must stay higher than that timeout[^1]. The starter kit's database queue uses 90 seconds, which leaves enough room for the default.

## Why $participant Instead of auth() {#why-participant-instead-of-auth}

It is tempting to write `auth()->user()->notes()` inside the tool and skip the constructor entirely. In a normal controller, that would work. Inside a Converse turn, it returns `null`.

The reason is where the code runs. A web turn executes in a queue worker, a separate process with no HTTP request, no session, and therefore no authenticated user[^1]. Converse already knows who owns the chat, because the message arrived through the authenticated `/converse/assistant/web` route, so it hands that user to the bot closure as `$participant`. From there, the user travels explicitly: closure, agent constructor, tool constructor.

That explicit path has two benefits beyond simply working. First, the tool is easy to test: the tests above create a `ListMyNotes` for a specific user without logging anyone in. Second, the same agent can serve other connections later. On Slack or Telegram, the closure can also accept the incoming `$message` and resolve an application user from a linked platform account[^1], while the tool keeps receiving a plain `User`.

## Conclusion {#conclusion}

Starting from the React starter kit, a single `converse:install` produced a working chat page, the tables behind it, and an agent ready for customization. The application-specific work came down to three files: an agent pinned to Claude Sonnet, a tool that reads notes through the user relationship, and a closure in `routes/bot.php` that connects the two.

- **Converse is the chat plumbing, the AI SDK is the brain.** Converse handles threads, queued turns, streaming, and rate limits, while the agent and its tools come from the Laravel AI SDK.
- **`converse:install` scaffolds the full web chat.** In an Inertia React or Vue app, it publishes the chat page, components, routes, migrations, and an `Assistant` agent registered on the `web` connection.
- **Pin the provider per agent.** `#[Provider(Lab::Anthropic)]` and `#[Model('claude-sonnet-5-5')]` choose Claude for one agent without changing the application's default provider.
- **Tools define what the model can touch.** By taking the user in the constructor and exposing only a `search` argument, `ListMyNotes` makes reading another user's notes impossible rather than merely discouraged.
- **Give tool-using agents a step budget.** With one tool, the AI SDK allows only 2 steps by default, so `#[MaxSteps(5)]` lets the model retry a search before it answers.
- **Use `$participant`, not `auth()`.** Web turns run in a queue worker, so the signed-in user must be passed explicitly from `routes/bot.php` into the agent.
- **A queue worker is required.** `composer run dev` in the starter kit already runs one; in other setups, start `php artisan queue:work`.
- **Test without the provider.** `Assistant::fake()` plus the `sync` queue driver lets Pest cover the whole web chat flow offline.

## References {#references}

[^1]: Laravel Converse (Laravel 13.x documentation) @ [https://laravel.com/docs/13.x/converse](https://laravel.com/docs/13.x/converse)
[^2]: Laravel Converse and Agent Kit for Chat Bots and AI Agents @ [https://laravel-news.com/laravel-converse-agent-kit](https://laravel-news.com/laravel-converse-agent-kit)
[^3]: Laravel AI SDK (Laravel 13.x documentation) @ [https://laravel.com/docs/13.x/ai-sdk](https://laravel.com/docs/13.x/ai-sdk)
[^4]: TextGenerationLoop.php in laravel/ai @ [https://github.com/laravel/ai/blob/1.x/src/Gateway/TextGenerationLoop.php](https://github.com/laravel/ai/blob/1.x/src/Gateway/TextGenerationLoop.php)
