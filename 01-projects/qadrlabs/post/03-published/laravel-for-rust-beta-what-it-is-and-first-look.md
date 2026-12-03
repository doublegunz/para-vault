# Laravel for Rust Beta: What It Is, How It Compares, and a First Look

A Laravel application that grows past a certain size starts to hit limits that have nothing to do with code quality. Each PHP worker holds its own copy of the framework in memory, cold starts after a scale-to-zero take long enough for users to notice, and the server bill grows with traffic faster than the team would like. The usual escape hatch is a rewrite in Go or Rust, and that is where the pain starts. Rust's web ecosystem is fast and safe, but it arrives in pieces: a router from one crate, a database layer from another, a template engine from a third, and no agreed answer for queues, sessions, validation, or testing. A team that leaves Laravel for raw performance also leaves behind the conventions that made it productive in the first place.

That trade-off is exactly what Laravel set out to remove. On 1 December 2026 the Laravel team released the first beta of **Laravel for Rust**[^1], a full-stack Rust framework that brings Laravel's routing, middleware, sessions, authentication, models, queues, mail, workflows, and testing helpers to a compiled language. This article explains what was announced, what ships in the box, how the code compares to the Laravel PHP you already know, how to read the official performance claim, and then walks through a short hands-on first look with a small JSON API built and tested on a real machine.

## Overview {#overview}

This is primarily an informational article about a new framework release, with one practical section near the end. The first half covers the announcement, the feature set, and a side-by-side comparison with Laravel PHP. The second half creates a fresh Laravel for Rust application, switches it to SQLite, and adds a small notes API with feature tests, so the claims in the first half are backed by code that actually compiles and runs. Every terminal output shown in that section comes from a real run.

### What This Article Covers

- What Laravel for Rust is, when it was released, and where its code and crate live.
- The features the beta ships with and the Rust libraries it is built on.
- How routes, models, migrations, validation, and tests look in Laravel for Rust compared with Laravel PHP.
- What the official performance claim says, and how to read it.
- A hands-on first look: installing the Laravel CLI, creating an application, and building a tested notes API on SQLite.
- Who should try the beta now and who is better served by waiting for 1.0.

### What You'll Learn

- How the new Laravel CLI creates both PHP and Rust applications, and how to resolve a `PATH` conflict with the older Composer-based installer.
- How a Laravel for Rust application is laid out and which Laravel PHP concepts map to which Rust constructs.
- How to declare a model with `#[model]`, write a forward-only migration, and validate input with a fill struct.
- How to write feature tests with `#[laravel::test]` and run them with `cargo test`.
- Why a compiled Laravel application trades longer build times for lower memory and higher throughput.

### What You'll Need

- Rust 1.99 or newer, which is the minimum version the framework requires[^2].
- Node.js and Git, which the installer expects for the frontend toolchain.
- Basic Rust knowledge: structs, `async` functions, and `Result`. The [Learn Rust for Beginners](https://qadrlabs.com/course/learn-rust-for-beginners-programming-fundamentals-from-zero) course covers these.
- Familiarity with Laravel PHP helps for the comparison sections but is not required.

## What Was Announced {#what-was-announced}

The announcement came from the official Laravel blog in a post by Taylor Otwell titled "Introducing Laravel Rust", published on 1 December 2026[^1]. The product is called "Laravel Rust" on the blog and "Laravel for Rust" in the repository README[^3]; this article uses the second name. It is open source under the MIT license[^3] and available today as a first beta.

A few facts are worth pinning down, because they shape how seriously to take the release:

- **It is a reimagining, not a port.** The announcement describes it as "not a blind port of Laravel to Rust", but Laravel reimagined in idiomatic Rust for a modern, high-performance stack[^1].
- **It is close to feature parity.** Laravel says the framework is near feature parity with Laravel PHP, and that the small gaps that remain will be closed within the coming weeks[^1].
- **It is asynchronous from top to bottom.** The framework is built end to end on Axum and Tokio, so HTTP handlers, middleware, database queries, the HTTP client, Redis, queues, S3, SQS, and WebSockets are all non-blocking, while blocking work such as bcrypt hashing is moved onto Tokio's blocking thread pool[^1].
- **It ships as a single binary.** Migrations compile into the application binary, so a deployed server can run `migrate` without the source files[^1][^4].
- **It is built with AI-assisted development in mind.** Every new application ships with agent skills that guide coding agents on how to write and test idiomatic Laravel Rust code[^1].
- **The code is split across two repositories.** `laravel/rust` is the application skeleton that new projects start from[^3], and `laravel/rust-framework` holds the framework itself[^5]. Applications depend on the `laravel-rust` crate; the version tested later in this article is 0.1.4.
- **It is a beta.** The installation guide warns that releases before 1.0 may include breaking changes to APIs and configuration[^2].

The same day, Laravel published a companion post announcing that Laravel Cloud now also runs Rails, Django, Go, and Node applications, along with a Cloud MCP server and other additions[^6]. For Laravel for Rust itself, the announcement gives two deployment paths: run the compiled binary on your own servers, or push it to Laravel Cloud for managed Postgres and MySQL databases, Valkey caches, scale-to-zero compute, managed queues, WebSockets, and object storage[^1].

## What Ships in the Box {#what-ships-in-the-box}

The skeleton's README lists the features the framework provides out of the box, and the list reads almost exactly like the Laravel PHP README[^3]. That is deliberate. The pitch is not "a fast Rust router", which the ecosystem already has, but the full set of pieces a production web application needs, with one set of conventions tying them together.

- **Routing and middleware**, with route files under `src/routes/` and a health check route at `/up`.
- **Inertia frontends** in React, Vue, or Svelte, including deferred props, live props, and server-side rendering[^1]. New applications come with React, TypeScript, and Tailwind preinstalled[^2].
- **Request validation** through typed input structs.
- **Session and cache** storage with several back ends.
- **A database ORM** with typed queries and relationships, built on SQLx and supporting PostgreSQL, MySQL, MariaDB, and SQLite.
- **Database-agnostic schema migrations** written in Rust.
- **Background jobs**, concurrent tasks, and durable workflows.
- **Real-time event broadcasting** with a Reverb WebSocket server written in Rust and included with the framework[^1].
- **Raw SQL through `db::query!`**, which turns captured Rust variables into bound query parameters at compile time instead of concatenating them into the SQL string[^1].
- **Production extras** such as automatic OpenTelemetry tracing, social login, feature flags, and mail with Resend and Amazon SES transports[^1].
- **Testing helpers** for HTTP feature tests, database refreshing, and fakes for mail, queues, and other subsystems.

Database drivers are opt-in Cargo features on the `laravel-rust` crate (`database-postgres`, `database-mysql`, and `database-sqlite`), so an application only compiles the drivers it uses[^7]. The skeleton's `Cargo.toml` enables PostgreSQL, Redis, and SQS by default[^3].

Each new project also ships with an `AGENTS.md` file and a set of skills under `.agents/skills/` that teach coding agents to read the version-matched documentation bundled inside the crate instead of guessing APIs from Laravel PHP[^3]. That detail turned out to be useful in practice: the full documentation lives in the crate's `docs/` directory, so it is available offline the moment Cargo downloads the dependency.

## Laravel PHP vs Laravel for Rust: Side by Side {#laravel-php-vs-laravel-for-rust-side-by-side}

The fastest way to understand Laravel for Rust is to line it up against the Laravel PHP concepts it replaces. The vocabulary is intentionally familiar, but several behaviors change because Rust checks types at compile time and has no runtime reflection to lean on.

| Laravel PHP | Laravel for Rust |
| --- | --- |
| `routes/web.php`, `routes/api.php` | `src/routes/web.rs`, `src/routes/api.rs` |
| `bootstrap/app.php` | `src/app.rs` with `Application::configure()` |
| Controllers | Handler functions in `src/http/handlers/` |
| Eloquent model class | Struct annotated with `#[model]` |
| `#[Fillable]` or `$fillable` | Fill struct with `#[laravel::input(fills = Model)]` |
| Form Request | The same fill struct, validated with `Valid<T>` |
| Migrations with `up()` and `down()` | Forward-only `migrate()` functions, no rollback |
| Lazy-loaded relationships | No lazy loading; eager load with `.with(...)` |
| `php artisan` | `laravel <command>` (or `cargo run -- <command>`) |
| Pest or PHPUnit | `#[laravel::test]` with `cargo test` |

Two rows in that table deserve a closer look because they change how applications are written.

Migrations are forward-only. There is no `down` function and no rollback command, and the documentation explains why: rolling back a schema change in production risks losing live data, so undoing a change means writing a new forward migration[^8]. Teams used to `php artisan migrate:rollback` during development will reach for `laravel migrate:fresh` instead.

Relationships are never lazy-loaded. The documentation states that relationships must be loaded up front with `with`, or queried directly through methods such as `post.comments()`, which prevents accidental N+1 queries by design[^9]. In Laravel PHP, preventing lazy loading is an opt-in safety switch; in Laravel for Rust it is simply how the ORM works.

Queries lean on the type system as well. Conditions are built from typed model columns and combined with `&`, `|`, and `!` instead of nested `where` closures. This example comes from the announcement[^1]:

```rust
let posts = Post::query()
    .filter(
        Post::published_at.is_not_null()
            & (Post::votes.ge(10) | Post::user_id.eq(user.id)),
    )
    .order_by(Post::published_at.desc())
    .with((Post::user, Post::comments))
    .limit(10)
    .get()
    .await?;
```

`Post::published_at` and `Post::votes` are generated from the model's fields, so a misspelled column or a comparison against the wrong type fails to compile. The `.with(...)` call is the explicit eager loading that replaces lazy loading. According to the announcement, the filter compiles into parameterized SQL with the `AND` and `OR` precedence kept exact[^1]:

```sql
where "published_at" is not null and ("votes" >= $1 or "user_id" = $2)
```

The routing file in a fresh application shows how close the surface stays to Laravel PHP. This is the skeleton's `src/routes/api.rs`:

```rust
use laravel::prelude::*;
use serde_json::json;

pub fn routes(route: &mut Router) {
    route.get("/version", async || Json(json!({ "laravel": laravel::VERSION })));

    route.fallback(async || laravel::abort(404));
}
```

The `route.get(...)` call reads exactly like `Route::get(...)` in PHP, and the closure returns a `Json` response much like returning an array from a PHP route. The differences are Rust's: the closure is `async`, and the `routes` function receives a mutable `Router` instead of calling a static facade. The `fallback` route returns a 404 for any unmatched URI under `/api`.

## The Performance Claim in Context {#the-performance-claim-in-context}

Performance is the headline reason to consider a compiled framework, and the announcement puts a single number on it: in Laravel's internal benchmarks on Laravel Cloud, Laravel Rust runs 18 times faster than Laravel PHP while using significantly less CPU and memory[^1]. The announcement presents this as lower infrastructure cost, lower tail latency, and more headroom for a single instance during a traffic spike.

Two things are worth keeping in mind when reading that number. First, it comes from Laravel's own benchmarks on Laravel's own platform, so it is a vendor figure rather than an independent measurement, and the announcement links to a separate benchmark post for the methodology. Second, how much of it carries over depends on the workload. The async design helps most when requests spend their time waiting: while one request waits on a slow query, a webhook, or an AI API call, the same threads keep serving other requests and jobs[^1]. An application whose bottleneck is a slow database query will not get 18 times faster because the framework around that query did.

There is also a cost on the other side. Rust has to compile, and Laravel PHP does not. In the hands-on section below, creating the application took about two minutes because the CLI compiles it, and the release build of a small API took close to five minutes on the test machine. That is the price of a single fast binary, and it shows up in every deploy pipeline. The same section measures the binary's size and memory use on a real machine, which gives a small first-hand data point next to the official claim.

## Trying It Out: A First Look {#trying-it-out-a-first-look}

Reading about a framework only goes so far, so this section creates a real application and builds a small notes API on top of it: list notes, create a note with validation, show one note, and delete it, all covered by feature tests. The application uses SQLite so there is no database server to set up. Everything below was run on Ubuntu with Rust 1.99, and the outputs are copied from the terminal.

### Installing the Laravel CLI

Laravel for Rust is created and managed through a new Laravel CLI, which is a separate binary from the Composer-based `laravel/installer` many PHP developers already have. The installation guide gives a one-line installer for macOS and Linux[^2]:

```bash
curl -fsSL https://laravel.com/install.sh | sh
```

The script downloads the CLI into `~/.laravel/bin` and adds a line to your shell profiles that puts that directory on your `PATH`. Open a new terminal afterwards, then check which `laravel` binary your shell finds first:

```bash
laravel --version
```

```
Laravel CLI 0.3.0
```

The output must start with `Laravel CLI`. If it prints something like `Laravel Installer 5.x` instead, the older Composer installer is ahead of `~/.laravel/bin` on your `PATH`. The documentation suggests running `which -a laravel` to see every `laravel` binary, then either moving the `PATH` line the new installer added below the Composer entry or removing the old installer with `composer global remove laravel/installer`[^2]. This is not a one-way move for PHP work: the new CLI creates Laravel PHP applications too, through `laravel new example-app --php` and the familiar starter kit flags such as `--react`, `--livewire`, and `--pest`.

### Creating the Application

With the CLI in place, create a new application. Without a flag, `laravel new` asks which language to use; passing `--rust` skips the question[^2]:

```bash
laravel new laravel-rust-demo --rust
cd laravel-rust-demo
```

The CLI downloads the skeleton, writes `.env` with a generated `APP_KEY`, installs the frontend dependencies, and compiles the application so the first command starts quickly. That first compile is the slowest step; on the test machine the whole command took about two minutes. The resulting project looks like this at the top level:

```
src/
  app.rs            # Application::configure(): routing, middleware, auth
  routes/           # web.rs, api.rs, channels.rs
  http/handlers/    # request handlers
  models/           # #[model] structs and factories
database/
  migrations/       # Rust migration files compiled into the binary
tests/              # #[laravel::test] feature tests
resources/js/       # Inertia + React + TypeScript pages
Cargo.toml
.env
```

A Laravel PHP developer will recognize almost every directory name. The main structural differences are that configuration lives in Rust code under `src/config/`, and that `src/app.rs` plays the role of `bootstrap/app.php`.

### Switching to SQLite

New applications default to PostgreSQL. To use SQLite, the documentation says to swap the database feature on the `laravel-rust` crate and point `.env` at a file[^2]. Open `Cargo.toml` and change the feature list on the `laravel-rust` dependency:

```toml
[dependencies]
# Replace "database-postgres" with "database-sqlite" so only the SQLite driver is compiled
laravel-rust = { version = "0.1", features = ["database-sqlite", "redis", "sqs"] }
```

Database drivers are Cargo features, so this change decides which driver gets compiled into the binary at all. An application that never uses PostgreSQL does not carry its driver code.

Next, open `.env` and replace the two database lines:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

The path is relative to the application root, and `?mode=rwc` tells SQLite to create the file the first time the application connects. Save both files and run the default migrations:

```bash
laravel migrate
```

```
◇ Migrating `0001_01_01_000000_create_users_table`...
◇ Migrating `0001_01_01_000001_create_cache_table`...
◇ Migrating `0001_01_01_000002_create_jobs_table`...
◆ 3 migrations ran.
```

The CLI compiled the application with the new feature first, then ran the three migrations that every new application ships with: users and sessions, cache, and jobs. `storage/app/database.sqlite` now exists.

### Creating the Notes Migration

The CLI forwards any command it does not own to the application, so `make:migration` works the way `php artisan make:migration` does:

```bash
laravel make:migration create_notes_table
```

```
◆ Migration created at `database/migrations/2026_12_02_012749_create_notes_table.rs`.
```

The generated file only contains `id()` and `timestamps()`. Open it and add the two columns the notes need:

```rust
// database/migrations/2026_12_02_012749_create_notes_table.rs
use laravel::db::AnyTransaction;

pub async fn migrate(tx: &mut AnyTransaction<'_>) -> laravel::Result<()> {
    tx.schema()
        .create("notes", |table| {
            table.id();
            table.string("title");
            table.text("body");
            table.timestamps();
        })
        .await
}
```

The schema builder reads almost exactly like Laravel PHP's `Schema::create`, with `table.string(...)` instead of `$table->string(...)`. The function receives a transaction, so the whole migration runs atomically. Notice that there is only a `migrate` function: as covered earlier, there is no `down` to write[^8]. Save the file and run the migration:

```bash
laravel migrate
```

```
◇ Migrating `2026_12_02_012749_create_notes_table`...
◆ 1 migration ran.
```

### Declaring the Note Model

Create a new file at `src/models/note.rs` and declare the model as a plain Rust struct:

```rust
// src/models/note.rs
use laravel::model::model;
use laravel::time::Timestamp;

// #[model] maps this struct to the `notes` table (snake case, plural)
// and derives Clone, Debug, and Serialize automatically.
#[model]
pub struct Note {
    pub id: i64,
    pub title: String,
    pub body: String,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}
```

Unlike an Eloquent model, the columns are spelled out as typed fields. That is what lets the compiler reject a query that compares `title` to an integer or reads a column that does not exist. The `#[model]` macro infers the table name from the struct name, generates functions such as `query`, `find`, `create`, and `delete`, and makes the struct serializable so it can be returned as JSON[^10].

Then register the module in `src/models/mod.rs` so Rust compiles it and other files can import `Note`:

```rust
// src/models/mod.rs
mod note;
mod user;

pub use note::Note;
pub use user::{User, UserFactory};
```

Rust only compiles modules that are declared, so forgetting this `mod note;` line would leave the model out of the build entirely.

### Writing the Handlers

Create `src/http/handlers/notes.rs`. This file plays the role of a resource controller and also holds the input struct that validates new notes:

```rust
// src/http/handlers/notes.rs
use laravel::http::{Created, NoContent};
use laravel::model::create;
use laravel::prelude::*;

use crate::models::Note;

// A fill struct: lists exactly which columns a request may write,
// and the validation rules for each one.
#[laravel::input(fills = Note)]
#[validate(anyone)]
pub struct NewNote {
    #[validate(required, max_length(100))]
    pub title: String,
    #[validate(required)]
    pub body: String,
}

// GET /api/notes
pub async fn index() -> laravel::Result<Json<Vec<Note>>> {
    let notes = Note::query().order_by(Note::id.desc()).get().await?;

    Ok(Json(notes))
}

// POST /api/notes
pub async fn store(Valid(input): Valid<NewNote>) -> laravel::Result<Created<Note>> {
    let note = create!(Note { ..input }).await?;

    Ok(Created(note))
}

// GET /api/notes/{note}
pub async fn show(note: Note) -> Json<Note> {
    Json(note)
}

// DELETE /api/notes/{note}
pub async fn destroy(note: Note) -> laravel::Result<NoContent> {
    note.delete().await?;

    Ok(NoContent)
}
```

There is a lot of Laravel packed into these few lines, so it is worth going through them one at a time.

`NewNote` is a fill struct. The `fills = Note` argument means `create!(Note { ..input })` can only write the `title` and `body` fields declared here, so a client that sends extra fields such as `id` cannot mass-assign them. This replaces Laravel PHP's `#[Fillable]` attribute and a Form Request in one place[^10]. The `#[validate(anyone)]` line is an authorization rule: every input struct must declare who may submit it, and leaving it out is a compile error rather than a forgotten check[^11].

`Valid<NewNote>` is the extractor that runs validation. When the rules fail, the handler never runs, and the framework responds with a 422 JSON error in the same shape Laravel PHP uses.

`index` uses a typed column, `Note::id.desc()`, for ordering. A typo in the column name would fail to compile instead of failing at runtime.

`show` and `destroy` take a `Note` argument directly. This is route model binding: the framework reads the `{note}` route parameter, loads the matching row, and returns a 404 automatically when it does not exist[^10]. `Created` and `NoContent` produce `201` and `204` responses.

Register the module in `src/http/handlers/mod.rs`:

```rust
// src/http/handlers/mod.rs
pub mod notes;
pub mod welcome;
```

### Registering the Routes

Open `src/routes/api.rs` and add the four note routes below the existing `/version` route:

```rust
// src/routes/api.rs
use laravel::prelude::*;
use serde_json::json;

use crate::http::handlers::notes;

pub fn routes(route: &mut Router) {
    route.get("/version", async || Json(json!({ "laravel": laravel::VERSION })));

    route.get("/notes", notes::index);
    route.post("/notes", notes::store);
    route.get("/notes/{note}", notes::show);
    route.delete("/notes/{note}", notes::destroy);

    route.fallback(async || laravel::abort(404));
}
```

Routes in this file are mounted under `/api`, just like `routes/api.php` in Laravel PHP. The `{note}` parameter name matches the `Note` model in snake case, which is how the framework knows which model to bind. Save the file and confirm the routes with `route:list`:

```bash
laravel route:list
```

```
Method         URI                 Handler                      
GET|HEAD       /                   welcome::show
GET|HEAD       /api/version        Closure
GET|HEAD       /api/notes          notes::index
POST           /api/notes          notes::store
GET|HEAD       /api/notes/{note}   notes::show
DELETE         /api/notes/{note}   notes::destroy
POST           /broadcasting/auth  laravel::channels::Channels
GET|POST|HEAD  /_workflow/resume   laravel::url::accept
ANY            /{fallback}         Closure
ANY            /api/{fallback}     Closure
```

The four note routes appear with their handler names, next to the routes the skeleton and framework register on their own, such as broadcasting authentication and the workflow resume endpoint.

### Writing Feature Tests

Create `tests/notes.rs`. Each test function takes an `Application` argument, which gives it a fresh application with its own isolated database copy, much like `RefreshDatabase` in a Pest test[^12]:

```rust
// tests/notes.rs
use laravel::testing::prelude::*;

#[laravel::test]
async fn notes_start_empty(app: Application) {
    app.get("/api/notes")
        .await
        .assert_ok()
        .assert_json_count(0);
}

#[laravel::test]
async fn a_note_can_be_created(app: Application) {
    // Create a note through the API and check the 201 response body
    app.post("/api/notes")
        .json(json!({ "title": "First note", "body": "Hello from Rust" }))
        .await
        .assert_created()
        .assert_json(json!({ "title": "First note", "body": "Hello from Rust" }));

    // The note now shows up in the list
    app.get("/api/notes")
        .await
        .assert_ok()
        .assert_json_count(1)
        .assert_json_path("0.title", "First note");
}

#[laravel::test]
async fn a_note_requires_a_title_and_body(app: Application) {
    app.post("/api/notes")
        .json(json!({ "title": "" }))
        .await
        .assert_unprocessable()
        .assert_invalid(&["title", "body"]);
}

#[laravel::test]
async fn a_title_cannot_exceed_100_characters(app: Application) {
    app.post("/api/notes")
        .json(json!({ "title": "a".repeat(101), "body": "Too long" }))
        .await
        .assert_invalid(&["title"])
        .assert_valid(&["body"]);
}

#[laravel::test]
async fn a_missing_note_returns_404(app: Application) {
    app.get("/api/notes/999999").await.assert_not_found();
}

#[laravel::test]
async fn a_note_can_be_deleted(app: Application) {
    let response = app
        .post("/api/notes")
        .json(json!({ "title": "Temporary", "body": "Delete me" }))
        .await;

    response.assert_created();

    // Read the generated ID instead of assuming it is 1
    let id = response.json()["id"].as_i64().unwrap();

    app.delete(&format!("/api/notes/{id}")).await.assert_no_content();
    app.get(&format!("/api/notes/{id}")).await.assert_not_found();
}
```

The assertion names will look familiar to anyone who has written Laravel feature tests: `assert_ok`, `assert_created`, `assert_unprocessable`, `assert_invalid`, `assert_not_found`, and `assert_json_path` map directly to their PHP counterparts. The delete test reads the created note's ID from the response rather than hardcoding `1`, because each test runs inside a rolled-back transaction and auto-increment IDs keep counting between tests[^12]. Run only this test file:

```bash
cargo test -q --test notes -- --format pretty
```

```
running 6 tests
test a_title_cannot_exceed_100_characters ... ok
test notes_start_empty ... ok
test a_missing_note_returns_404 ... ok
test a_note_can_be_deleted ... ok
test a_note_can_be_created ... ok
test a_note_requires_a_title_and_body ... ok

test result: ok. 6 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
```

All six tests pass in 0.02 seconds. Cargo runs them in parallel, which is possible because each test borrows its own database copy. The `-q` flag hides Cargo's build lines and `--format pretty` keeps the per-test listing. A plain `cargo test` runs this file together with the skeleton's own tests.

### Calling the API From the Terminal

For a final check, start the application. `laravel dev` starts the server, a queue worker, and Vite together, which is what you want for full-stack work[^2]. For an API-only check, `cargo run` starts just the server:

```bash
cargo run
```

```
Server running at `http://127.0.0.1:8000`. Press Ctrl+C to stop.
```

In a second terminal, create a note:

```bash
curl -s -X POST http://127.0.0.1:8000/api/notes \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"title":"Hello Laravel for Rust","body":"Written from curl"}'
```

```
{"id":1,"title":"Hello Laravel for Rust","body":"Written from curl","created_at":"2026-12-02T01:28:25.533182Z","updated_at":"2026-12-02T01:28:25.533182Z"}
```

The model is serialized to JSON with every field, and the timestamps are filled in by the framework. Now send an invalid request with an empty title and no body:

```bash
curl -s -X POST http://127.0.0.1:8000/api/notes \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"title":""}'
```

```
{"message":"The title field is required. (and 1 more error)","errors":{"title":["The title field is required."],"body":["The body field is required."]}}
```

This error body is the same shape Laravel PHP returns for a failed validation, including the `(and 1 more error)` suffix. A frontend or mobile client written against a Laravel PHP API would not notice the difference. Finally, request a note that does not exist:

```bash
curl -s -i http://127.0.0.1:8000/api/notes/999 -H 'Accept: application/json'
```

```
HTTP/1.1 404 Not Found
content-type: application/json
content-length: 23
vary: access-control-request-method, access-control-request-headers
access-control-allow-origin: *
x-frame-options: SAMEORIGIN
x-content-type-options: nosniff
x-request-id: c856736f94ab686220930b220c9ab935
date: Wed, 02 Dec 2026 01:28:25 GMT

{"message":"Not Found"}
```

Route model binding returned the 404 without any lookup code in the handler, and the response already carries CORS and security headers from the default middleware.

### Building the Release Binary

The last step is the one that makes Laravel for Rust different from Laravel PHP at deployment time. Stop the development server with Ctrl+C and build in release mode:

```bash
cargo build --release
du -h target/release/laravel-rust-demo
```

```
69M	target/release/laravel-rust-demo
```

On the test machine the release build took 4 minutes and 45 seconds, and it produced a single 69 MB executable that contains the whole application, the framework, and the migrations. Deployment means copying this binary next to the `public/`, `resources/`, and `storage/` directories and running it, with no PHP runtime, Composer install, or web server configuration[^4]. To get a feel for its footprint, start the binary in the background and read its resident memory in kilobytes:

```bash
./target/release/laravel-rust-demo &
ps -o rss=,comm= -C laravel-rust-demo
```

```
38808 laravel-rust-de
```

The process name is cut to 15 characters by the kernel, which is why it reads `laravel-rust-de`. After sending 200 sequential requests to `/api/notes` with `curl`, the same command reported:

```
50380 laravel-rust-de
```

Roughly 38 MB idle and 50 MB after some traffic, for one process that serves every request on all CPU cores. This is an informal local measurement, not a benchmark, and the binary here also includes the Redis and SQS drivers from the default features. The announcement does not publish an absolute memory figure to compare against, so treat these numbers as a rough baseline for a small application rather than a benchmark.

## Who Should Try It Now (and Who Should Wait) {#who-should-try-it-now-and-who-should-wait}

Laravel for Rust is impressive for a first beta, but it is still a beta, and the right decision depends on what a team is building. The documentation is explicit that breaking changes may arrive before 1.0[^2], and Laravel itself says a few gaps to Laravel PHP remain to be closed in the coming weeks[^1].

It is a good time to try it if a team already knows Rust and has been assembling its own Axum stack piece by piece, because Laravel for Rust replaces a lot of that glue code with conventions. It is also a good fit for new internal tools, side projects, and services where memory per instance or scale-to-zero wake time matters, and for Laravel developers who want a structured way into Rust without learning five unrelated crates first.

It is better to wait for 1.0 if an application is already in production on Laravel PHP and working well, or if the team does not know Rust yet. The borrow checker, compile times, and the stricter type system are real costs, and a framework cannot hide them. A rewrite for throughput alone rarely pays off when most of the time is spent waiting on a database.

Laravel PHP is not going anywhere either. The announcement measures Laravel Rust against Laravel PHP as a sibling framework rather than presenting it as a replacement[^1], and the new Laravel CLI creates PHP applications just as easily as Rust ones. The more likely future is a team running both: Laravel PHP for the main product, and Laravel for Rust for the parts where a compiled binary earns its build time.

## Conclusion {#conclusion}

Laravel for Rust is the first serious attempt to give Rust web development the same "everything included" experience Laravel gave PHP, and the hands-on test showed that the familiar conventions survive the move to a compiled language surprisingly well. Here is what to take away.

- **Laravel for Rust is a beta full-stack framework, released 1 December 2026.** It is MIT licensed, published as the `laravel-rust` crate, and built on Axum and Tokio, with a design reimagined in idiomatic Rust rather than ported line by line from PHP.
- **The concepts map almost one to one.** Routes, models, migrations, validation, route model binding, and feature tests all exist, and a Laravel PHP developer can read a Laravel for Rust application on day one.
- **Some behavior is stricter by design.** Migrations are forward-only, relationships are never lazy-loaded, fill structs replace `$fillable`, and every input struct must declare who may submit it or the code does not compile.
- **The performance claim is promising but vendor-run.** Laravel reports 18x the speed of Laravel PHP with less CPU and memory in its internal benchmarks on Laravel Cloud, so measure your own workload before planning around that number.
- **Compilation is the trade-off.** A release build takes minutes instead of seconds, in exchange for a single binary with a small memory footprint and no runtime to install on the server.
- **The new Laravel CLI covers both languages.** `laravel new --rust` and `laravel new --php` come from the same tool, so check `laravel --version` if the older Composer installer is still on your `PATH`.

## References {#references}

[^1]: Introducing Laravel Rust | Laravel Blog @ [https://laravel.com/blog/introducing-laravel-for-rust](https://laravel.com/blog/introducing-laravel-for-rust)
[^2]: Laravel Rust Documentation: Installation @ [https://laravel.com/rust/docs/installation](https://laravel.com/rust/docs/installation)
[^3]: laravel/rust: Laravel Rust is a full-stack web framework for ambitious applications @ [https://github.com/laravel/rust](https://github.com/laravel/rust)
[^4]: Laravel Rust Documentation: Deployment @ [https://laravel.com/rust/docs/deployment](https://laravel.com/rust/docs/deployment)
[^5]: laravel/rust-framework: Laravel is a web application framework for building ambitious applications. This is the framework implementation in Rust. @ [https://github.com/laravel/rust-framework](https://github.com/laravel/rust-framework)
[^6]: Laravel Rust is here, and Laravel Cloud now runs your framework | Laravel Blog @ [https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework)
[^7]: Laravel Rust Documentation: Database @ [https://laravel.com/rust/docs/database](https://laravel.com/rust/docs/database)
[^8]: Laravel Rust Documentation: Migrations @ [https://laravel.com/rust/docs/migrations](https://laravel.com/rust/docs/migrations)
[^9]: Laravel Rust Documentation: Model Relationships @ [https://laravel.com/rust/docs/model-relationships](https://laravel.com/rust/docs/model-relationships)
[^10]: Laravel Rust Documentation: Models @ [https://laravel.com/rust/docs/models](https://laravel.com/rust/docs/models)
[^11]: Laravel Rust Documentation: Validation @ [https://laravel.com/rust/docs/validation](https://laravel.com/rust/docs/validation)
[^12]: Laravel Rust Documentation: Testing @ [https://laravel.com/rust/docs/testing](https://laravel.com/rust/docs/testing)
