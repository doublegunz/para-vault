# Laravel for Go: What It Is, How It Compares to Laravel Rust, and a First Look

Go is one of the most widely deployed backend languages in the world, and it earned that place by being fast, simple, and easy to ship as a single binary. Building a full web application in it is a different story. The standard library gives a solid HTTP server, but sessions, validation, migrations, an ORM, queues, authentication, and a modern frontend story are left to the team, and every team assembles that stack a little differently. A Laravel developer who moves to Go for performance usually spends the first weeks choosing libraries and wiring them together instead of building features.

Days after the [Laravel for Rust beta](https://qadrlabs.com/post/laravel-for-rust-beta-what-it-is-how-it-compares-and-a-first-look), Taylor Otwell announced the second new member of the family: **Laravel for Go**[^1], a full-stack Go framework with routing, models, queues, durable workflows, authentication, and Inertia built in. This article covers what was announced, what ships in the box, how it compares with both Laravel PHP and Laravel for Rust, and then walks through a hands-on first look: the same small notes API from the Rust article, rebuilt in Go and tested on a real machine.

## Overview {#overview}

Like the Laravel for Rust article, this is primarily an informational article with one practical section near the end. The first half covers the announcement, the feature set, and a three-way comparison between Laravel PHP, Laravel for Rust, and Laravel for Go. The second half creates a fresh Laravel for Go application, switches it to SQLite, adds a notes API with feature tests, and measures build time, binary size, and memory use so they can be compared with the Rust numbers. Every terminal output in that section comes from a real run.

### What This Article Covers

- What Laravel for Go is, why it was built alongside Laravel for Rust, and where its code lives.
- The features the first release ships with.
- How Laravel for Go compares with Laravel PHP and Laravel for Rust, including the trade-off Taylor Otwell describes.
- A hands-on first look: updating the Laravel CLI, creating an application, and building a tested notes API on SQLite.
- Build time, disk use, binary size, and memory measured on the same machine that ran the Rust article.
- Which of the three frameworks fits which kind of team.

### What You'll Learn

- How the Laravel CLI creates PHP, Rust, and Go applications from one command, and how to keep it from clashing with the older Composer installer.
- How a Laravel for Go application is laid out and how models, migrations, validation, and route model binding look in idiomatic Go.
- How to write feature tests with `tests.New(t)` and run them with `go test`.
- Why Go's fast compiler changes the day-to-day feel of a compiled Laravel application.

### What You'll Need

- Go 1.27 or newer, which is the minimum version the framework requires[^2].
- Node.js and Git, which the CLI uses for the frontend toolchain[^2].
- Basic Go knowledge: structs, packages, functions that return `error`, and generics.
- Familiarity with Laravel PHP helps for the comparison sections. Reading the [Laravel for Rust first look](https://qadrlabs.com/post/laravel-for-rust-beta-what-it-is-how-it-compares-and-a-first-look) first is useful but not required.

## What Was Announced {#what-was-announced}

The announcement came as a post on X from Taylor Otwell titled "Introducing Laravel for Go"[^1]. Its central point is that Rust and Go were always going to be built together. In his words, when he decided to bring Laravel to another language, "Rust and Go were the two obvious choices", both being fast, type-safe, compiled languages, so he built both in parallel out of a single monorepo workspace[^1].

A few facts are worth pinning down:

- **It is idiomatic Go.** The announcement describes Laravel Go as "100% idiomatic Go" that "doesn't try to force Go to be something it isn't"[^1]. Handlers are plain functions, models are plain structs, and errors are returned values.
- **It has the same features as Laravel for Rust.** That includes full Inertia support, queues, durable workflows, and a local WebSocket server compatible with Reverb, written in Go[^1].
- **It is built on `net/http`.** The application is an `http.Handler` and each request embeds the standard `*http.Request`, so handlers and middleware from other Go libraries plug straight in[^3][^2].
- **It runs on Laravel Cloud from day one**, including scale-to-zero compute, managed queues, and scheduled tasks[^1].
- **It is open source under the MIT license**, like Laravel PHP[^3]. The application skeleton lives in `laravel/go`[^4] and the framework in `laravel/go-framework`[^5], published as the Go module `go.laravel.com`. The version tested later in this article is `v0.1.0`, and the official site labels the documentation as version `0.x`, so breaking changes before 1.0 are possible.

The announcement also explains why Go was worth the effort. Go is one of the most widely deployed backend languages, yet it "hasn't had a definitive batteries-included, full-stack framework that also pairs cleanly with a modern frontend via Inertia and React / Vue"[^1]. That gap, rather than raw speed, is the pitch.

## What Ships in the Box {#what-ships-in-the-box}

The official product page groups the framework's features into four areas, and every item links to its own documentation page[^3]. The list reads like a Laravel PHP feature list translated into Go, which is the intent: the value is not any single piece, but the fact that they share one set of conventions.

- **Requests and pages**: routing with groups, middleware, and resource routes; declarative validation rules on structs; Inertia pages in React, Vue, or Svelte with server-side rendering; and Laravel's middleware alongside any `net/http` middleware[^3].
- **Data**: models as plain Go structs with relationships and factories; one migration API for PostgreSQL, MySQL, and SQLite; a cache with in-memory, database, and Redis drivers; and file storage for local disks and S3-compatible services[^3].
- **Users**: login, registration, and email verification; authorization policies; social login with Google, GitHub, and Microsoft; and notifications over email, SMS, and Slack[^3].
- **Concurrency and jobs**: tasks that fan work out across goroutines and join the results; queues backed by the database, Redis, or Amazon SQS; durable multi-day workflows that survive deploys and restarts; and broadcasting over WebSockets[^3].

Two details are specific to the Go version. Server-side templates are supported through Go's `html/template`, with layouts, auto-escaping, and fragment rendering, so a team can skip Inertia and build a classic server-rendered app or pair it with HTMX[^3]. And every new application ships with `AGENTS.md`, `CLAUDE.md`, and focused skills under `.agents/skills/`, while the `go.laravel.com` module bundles the Markdown documentation for the exact version in `go.mod`[^3]. On the test machine that documentation sat at `~/go/pkg/mod/go.laravel.com@v0.1.0/docs/`, 69 files available offline the moment Go downloads the module.

## Laravel PHP vs Laravel for Rust vs Laravel for Go {#laravel-php-vs-laravel-for-rust-vs-laravel-for-go}

With three Laravel frameworks on the table, the useful question is no longer "PHP or something compiled" but "which of the three fits this team". The vocabulary is shared, and the differences come from each language's habits.

| Concept | Laravel PHP | Laravel for Rust | Laravel for Go |
| --- | --- | --- | --- |
| Create an app | `laravel new app --php` | `laravel new app --rust` | `laravel new app --go` |
| App configuration | `bootstrap/app.php` | `src/app.rs` | `bootstrap/app.go` |
| API routes | `routes/api.php` | `src/routes/api.rs` | `routes/api.go` |
| Handler | Controller method | `async fn` handler | `func(r *web.Request) *web.Response` |
| Model | Eloquent class | Struct with `#[model]` | Plain struct with `json` tags |
| Query | `Post::where(...)->get()` | `Post::query().filter(...)` | `model.Query[models.Post]().Where(...).Get(r)` |
| Validated input | Form Request | Fill struct with `Valid<T>` | Form struct with `Rules()` and `r.Validate[T]()` |
| Route model binding | Type-hinted parameter | `note: Note` argument | `model.FromRoute[models.Note](r, "note")` |
| Migrations | `up()` and `down()` | Forward-only | Forward-only |
| Tests | Pest or PHPUnit | `#[laravel::test]` and `cargo test` | `tests.New(t)` and `go test` |

Several rows show the Go philosophy clearly. There are no macros or attributes: a model is an ordinary struct, and the framework uses Go generics such as `model.Query[models.Post]()` to know which table to query[^6]. Route model binding is an explicit function call rather than a magic argument. Errors are returned and checked with `if err != nil`, and `web.Fail(err)` turns them into the right HTTP response, such as a `404` for a missing row[^6].

Migrations behave like they do in Rust. There is no `down` function and no rollback command; the documentation explains that rolling back a schema change in production risks losing live data, so undoing a change means writing a new migration[^7].

Taylor Otwell's own summary of the Go and Rust trade-off is the most honest guide. Compared with Laravel Rust, Laravel Go trades "a bit of the 'magic' syntax, macros, and raw top-end speed (barely!)" for very similar real-world throughput, "super fast compile times, much less disk space usage", and straightforward syntax that works well for both humans and coding agents[^1]. The hands-on section below puts real numbers on the compile time and disk space part of that claim.

Concurrency is where Go's model shows through the framework. Every request already runs in its own goroutine, and the `task` package adds helpers for running independent work concurrently, with the caller's application, user, and trace carried along and panics returned as ordinary errors[^8]. This example from the product page counts users and orders at the same time[^3]:

```go
users, orders, err := task.Both(r,
	db.Table("users").Count,
	db.Table("orders").Count,
)
```

`task.Both` runs the two count queries in separate goroutines and waits for both, so the handler is only as slow as the slower query instead of the sum of the two. The same page shows `r.Background(...)` for work that should run after the response has been sent, and workflows whose steps checkpoint their results so a `run.Sleep(72 * time.Hour)` does not hold memory for three days[^3].

## Trying It Out: A First Look {#trying-it-out-a-first-look}

To compare the two compiled frameworks fairly, this section rebuilds the exact notes API from the Laravel for Rust article: list notes, create a note with validation, show one note, and delete it, all covered by feature tests, on SQLite so there is no database server to install. Everything below ran on Ubuntu with Go 1.27.0 and Node.js 26, on the same 8-core machine used for the Rust article, and the outputs are copied from the terminal.

### Updating the Laravel CLI

Laravel for Go is created with the same Laravel CLI as Laravel for Rust, installed with the same one-line script[^2]:

```bash
curl -fsSL https://laravel.com/install.sh | sh
```

If the CLI is already installed from the Rust beta, run this command again anyway. On the test machine, the CLI installed for the Rust article was version 0.3.0, and its `laravel new --help` only listed `--php` and `--rust`. Running the script again installed 0.4.0, which adds the Go option:

```bash
laravel --version
```

```
Laravel CLI 0.4.0
```

```
Options:
      --php   Use Laravel for PHP without asking
      --rust  Use Laravel for Rust without asking
      --go    Use Laravel for Go without asking
```

The output must start with `Laravel CLI`. The older Composer-based `laravel/installer` also installs a command named `laravel`, and if it comes first on your `PATH`, `laravel new --go` fails because that installer only knows Laravel PHP. The installation guide recommends running `which -a laravel`, then either moving the new CLI's `PATH` line below the Composer entry in your shell profile or removing the old installer with `composer global remove laravel/installer`[^2]. A gentler option for a quick test is to rename the Composer binary for a while, for example to `laravel-php`, and rename it back afterwards.

### Creating the Application

Create the application with the `--go` flag, which skips the language question[^2]:

```bash
laravel new laravel-go-demo --go
cd laravel-go-demo
```

The CLI downloads the skeleton, writes `.env` with a generated `APP_KEY`, installs the frontend dependencies, and compiles the application[^2]. On the test machine the whole command took 1 minute and 17 seconds, most of it spent on npm and on downloading Go modules; the equivalent Rust command took about two minutes. Go 1.27 was not installed beforehand, only Go 1.26, and Go's toolchain switching downloaded 1.27 automatically because the skeleton's `go.mod` declares `go 1.27`. The top level of the project looks like this:

```
bootstrap/app.go    # Options(): routes, middleware, database drivers, migrations
routes/             # web.go, api.go, channels.go
handlers/           # one package per resource
models/             # plain structs, including User
database/
  migrations/       # Go migration functions and the All list
tests/              # tests.go and feature tests
resources/js/       # Inertia + React + TypeScript pages
main.go
go.mod              # module app
.env
```

The Go module is always named `app`, whatever the directory is called, so imports of the application's own packages start with `app/`, such as `app/models`[^2]. The `bootstrap/app.go` file plays the role of `bootstrap/app.php`, and the top-level directory names will be familiar to anyone who has used Laravel PHP.

### Switching to SQLite

New applications default to PostgreSQL. Each database driver is its own Go package, so the program compiles only the drivers listed in `bootstrap/app.go`[^9]. Open that file and swap the PostgreSQL driver for SQLite in two places, the import and the `Drivers` field:

```go
// bootstrap/app.go
import (
	// ...
	"go.laravel.com/db/sqlite" // was "go.laravel.com/db/postgres"
	// ...
)

func Options() laravel.Options {
	return laravel.Options{
		// ...
		Drivers:    []db.Driver{sqlite.Driver}, // was postgres.Driver
		Migrations: migrations.All,
		// ...
	}
}
```

This is the Go counterpart of the Cargo feature switch in the Rust article: an application that never uses PostgreSQL does not carry its driver. The SQLite driver is written in pure Go, so no C compiler is needed[^9]. Next, open `.env` and point `DATABASE_URL` at a file:

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

The path is relative to the application root, and Laravel creates the file the first time it connects[^9]. Save both files and run the migrations:

```bash
laravel migrate
```

On the test machine, this first run did not migrate anything. Go downloaded the SQLite driver's dependencies and then stopped with this message:

```
go: downloading modernc.org/sqlite v1.62.0
go: downloading modernc.org/libc v1.80.1
go: downloading modernc.org/memory v1.12.1
go: downloading github.com/dustin/go-humanize v1.1.0
go: downloading modernc.org/mathutil v1.7.1
go: downloading github.com/remyoudompheng/bigfft v0.0.0-20230129092748-24d4a6f8daec
go: updates to go.mod needed; to update it:
	go mod tidy
```

The new import pulls in packages that `go.mod` does not list yet, and Go refuses to change `go.mod` on its own during a build. Run the command Go suggests, then migrate again:

```bash
go mod tidy
laravel migrate
```

```
◇ Migrating `0001_01_01_000000_create_users_table`...
◇ Migrating `0001_01_01_000001_create_cache_table`...
◇ Migrating `0001_01_01_000002_create_jobs_table`...
◆ 3 migrations ran.
```

The three default migrations create the users and sessions tables, the cache tables, and the jobs table, and `storage/database.sqlite` now exists.

### Creating the Notes Migration

As with Rust, the CLI passes any command it does not own to the application, so `make:migration` works like its Artisan counterpart. Without the CLI, `go run . make:migration` does the same[^2].

```bash
laravel make:migration create_notes_table
```

```
◆ Migration created at `database/migrations/2026_12_03_005558_create_notes_table.go`.
```

The command does two things. It creates the migration file, and it registers it in `database/migrations/migrations.go`, which holds the list of every migration compiled into the binary:

```go
// database/migrations/migrations.go
var All = []db.Migration{
	{Name: "0001_01_01_000000_create_users_table", Run: createUsersTable},
	{Name: "0001_01_01_000001_create_cache_table", Run: createCacheTable},
	{Name: "0001_01_01_000002_create_jobs_table", Run: createJobsTable},
	{Name: "2026_12_03_005558_create_notes_table", Run: createNotesTable},
}
```

Go has no runtime class discovery the way PHP scans a directory, so migrations are registered in an explicit slice. That slice is passed to `bootstrap/app.go` as `Migrations: migrations.All`. The generated file only contains `ID()` and `Timestamps()`. Open it and add the two note columns:

```go
// database/migrations/2026_12_03_005558_create_notes_table.go
package migrations

import (
	"context"

	"go.laravel.com/schema"
)

func createNotesTable(ctx context.Context) error {
	return schema.Create(ctx, "notes", func(table *schema.Blueprint) {
		table.ID()
		table.String("title")
		table.Text("body")
		table.Timestamps()
	})
}
```

The schema builder reads almost word for word like `Schema::create` in PHP, with `table.String(...)` in place of `$table->string(...)`. The function receives a `context.Context` that carries the database connection, which is the pattern Laravel for Go uses everywhere. There is only one function and no `down` to write[^7]. Save the file and migrate:

```bash
laravel migrate
```

```
◇ Migrating `2026_12_03_005558_create_notes_table`...
◆ 1 migration ran.
```

### Declaring the Note Model

Create `models/note.go`. A model is a plain struct with an `ID` field and one field per column[^6]:

```go
// models/note.go
package models

import "time"

type Note struct {
	ID        int64     `json:"id"`
	Title     string    `json:"title"`
	Body      string    `json:"body"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}
```

There is no base struct to embed, no macro, and no code generation step. Laravel infers the table name `notes` from the struct name `Note` and each column name from the field name in snake case, so `CreatedAt` maps to `created_at`[^6]. The `json` tags are standard Go struct tags that decide how the model looks in a JSON response. Because the file is in the `models` package, nothing else needs to be registered; Go compiles every file in a package automatically.

### Writing the Handlers

Create `handlers/notes/notes.go`. Each handler is a function that takes a `*web.Request` and returns a `*web.Response`, and the file also holds the form struct that validates new notes:

```go
// handlers/notes/notes.go
package notes

import (
	"go.laravel.com/model"
	"go.laravel.com/validation"
	"go.laravel.com/validation/rule"
	"go.laravel.com/web"

	"app/models"
)

// StoreNote lists exactly which fields a request may send,
// and Rules declares how each one is validated.
type StoreNote struct {
	Title string `json:"title"`
	Body  string `json:"body"`
}

func (f *StoreNote) Rules() validation.Rules {
	return validation.For(f,
		rule.Field(&f.Title, rule.Required, rule.Max(100)),
		rule.Field(&f.Body, rule.Required),
	)
}

// GET /api/notes
func Index(r *web.Request) *web.Response {
	notes, err := model.Query[models.Note]().OrderByDesc("id").Get(r)
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(notes)
}

// POST /api/notes
func Store(r *web.Request) *web.Response {
	form, err := r.Validate[StoreNote]()
	if err != nil {
		return web.Fail(err)
	}

	note := models.Note{Title: form.Title, Body: form.Body}
	if err := model.Create(r, &note); err != nil {
		return web.Fail(err)
	}

	return web.Created(note)
}

// GET /api/notes/{note}
func Show(r *web.Request) *web.Response {
	note, err := model.FromRoute[models.Note](r, "note")
	if err != nil {
		return web.Fail(err)
	}

	return web.JSON(note)
}

// DELETE /api/notes/{note}
func Destroy(r *web.Request) *web.Response {
	note, err := model.FromRoute[models.Note](r, "note")
	if err != nil {
		return web.Fail(err)
	}

	if err := model.Delete(r, &note); err != nil {
		return web.Fail(err)
	}

	return web.NoContent()
}
```

The file is longer than its Rust counterpart, mostly because of the `if err != nil` blocks, and every step is visible. Here is what each part does.

`StoreNote` is a form struct, and its `Rules` method declares the validation rules by pointing at each field. `r.Validate[StoreNote]()` decodes the JSON body into the struct and runs those rules. When they fail, it returns an error, and `web.Fail(err)` turns that into a 422 response with Laravel's usual error shape[^10]. The documentation insists on a separate form struct rather than validating straight into the model, so a client cannot set columns the form never offered[^6]. Copying `form.Title` and `form.Body` into `models.Note` by hand is the Go equivalent of `#[Fillable]`.

`Index` uses `model.Query[models.Note]()`, where the type parameter tells the query builder which model and table to use. `Get` returns an empty slice rather than `nil` when there are no rows, so the JSON response is `[]` instead of `null`[^6].

`Show` and `Destroy` call `model.FromRoute`, which reads the `{note}` route parameter, parses it as the model's `ID` type, and loads the row. When the row does not exist, it returns a not-found error, and `web.Fail` responds with a `404`[^6]. `web.Created` and `web.NoContent` produce the `201` and `204` responses a JSON API is expected to return[^11].

### Registering the Routes

Open `routes/api.go` and add the four note routes below the existing `/version` route:

```go
// routes/api.go
package routes

import (
	laravel "go.laravel.com"
	"go.laravel.com/config"
	"go.laravel.com/routing"
	"go.laravel.com/web"

	"app/handlers/notes"
)

func API(route *routing.Router, cfg *config.Config) {
	route.Get("/version", version)

	route.Get("/notes", notes.Index)
	route.Post("/notes", notes.Store)
	route.Get("/notes/{note}", notes.Show)
	route.Delete("/notes/{note}", notes.Destroy)
}

func version(*web.Request) *web.Response {
	return web.JSON(map[string]string{"laravel": laravel.Version})
}
```

Routes in `API` are mounted under `/api`, as in Laravel PHP. Handlers are passed as plain function values, `notes.Index` rather than a string or an array, so a typo in a handler name is a compile error. Save the file and list the routes:

```bash
laravel route:list
```

```
Method    URI                                   Name            Handler
GET|HEAD  /up                                                   health check
GET|HEAD  /                                                     welcome.Show
GET|HEAD  /api/version                                          routes.version
GET|HEAD  /api/notes                                            notes.Index
POST      /api/notes                                            notes.Store
GET|HEAD  /api/notes/{note}                                     notes.Show
DELETE    /api/notes/{note}                                     notes.Destroy
POST      /broadcasting/auth                                    routing.(*Channels).Authorize
ANY       /{fallback...}                                        Closure
ANY       /api/{fallback...}                                    go.laravel.com.notFound
ANY       /storage/private/local/{fallback...}  storage.local   go.laravel.com.mountedDisk.serve
ANY       /storage/{fallback...}                storage.public  go.laravel.com.mountedDisk.serve
```

The four note routes appear next to the routes the skeleton and framework register on their own, such as the `/up` health check, broadcasting authentication, and the storage routes. The handler column shows Go's own package and function names.

### Writing Feature Tests

The skeleton's `tests/tests.go` defines a `tests.New(t)` helper that builds the application with a testing environment and a fresh database. On SQLite, each test client gets a new in-memory database, and every client runs inside a transaction that is never committed[^12]. Create `tests/feature/notes_test.go`:

```go
// tests/feature/notes_test.go
package feature_test

import (
	"fmt"
	"strings"
	"testing"

	"app/tests"
)

func TestNotesStartEmpty(t *testing.T) {
	client := tests.New(t)

	// "" is the path of the body itself, which is a JSON list
	client.GetJSON("/api/notes").AssertOK().AssertJSONCount("", 0)
}

func TestANoteCanBeCreated(t *testing.T) {
	client := tests.New(t)

	client.PostJSON("/api/notes", map[string]any{"title": "First note", "body": "Hello from Go"}).
		AssertCreated().
		AssertJSON(map[string]any{"title": "First note", "body": "Hello from Go"})

	client.GetJSON("/api/notes").
		AssertOK().
		AssertJSONCount("", 1).
		AssertJSONPath("0.title", "First note")
}

func TestANoteRequiresATitleAndBody(t *testing.T) {
	client := tests.New(t)

	client.PostJSON("/api/notes", map[string]any{"title": ""}).
		AssertUnprocessable().
		AssertInvalid("title", "body")
}

func TestATitleCannotExceed100Characters(t *testing.T) {
	client := tests.New(t)

	client.PostJSON("/api/notes", map[string]any{"title": strings.Repeat("a", 101), "body": "Too long"}).
		AssertInvalid("title").
		AssertValid("body")
}

func TestAMissingNoteReturns404(t *testing.T) {
	client := tests.New(t)

	client.GetJSON("/api/notes/999999").AssertNotFound()
}

type createdNote struct {
	ID int64 `json:"id"`
}

func TestANoteCanBeDeleted(t *testing.T) {
	client := tests.New(t)

	// Read the generated ID instead of assuming it is 1
	note := client.PostJSON("/api/notes", map[string]any{"title": "Temporary", "body": "Delete me"}).
		AssertCreated().
		JSON[createdNote]()

	client.DeleteJSON(fmt.Sprintf("/api/notes/%d", note.ID)).AssertNoContent()
	client.GetJSON(fmt.Sprintf("/api/notes/%d", note.ID)).AssertNotFound()
}
```

These are the same six tests as in the Rust article, and the assertion names map one to one: `AssertCreated`, `AssertUnprocessable`, `AssertInvalid`, `AssertValid`, `AssertNotFound`, and `AssertJSONPath` all have PHP and Rust twins[^12]. `AssertJSON` only checks the keys it is given, so the generated `id` and timestamps do not need to be known in advance. `JSON[createdNote]()` decodes the response body into a small struct to read the new ID. The documentation recommends this because auto-increment IDs keep counting between tests even though each test's changes are rolled back[^12]. Run the note tests with `-v` to see each one:

```bash
go test ./tests/feature -run 'Note|Title' -v
```

```
=== RUN   TestNotesStartEmpty
--- PASS: TestNotesStartEmpty (0.00s)
=== RUN   TestANoteCanBeCreated
--- PASS: TestANoteCanBeCreated (0.00s)
=== RUN   TestANoteRequiresATitleAndBody
--- PASS: TestANoteRequiresATitleAndBody (0.00s)
=== RUN   TestATitleCannotExceed100Characters
--- PASS: TestATitleCannotExceed100Characters (0.00s)
=== RUN   TestAMissingNoteReturns404
--- PASS: TestAMissingNoteReturns404 (0.00s)
=== RUN   TestANoteCanBeDeleted
--- PASS: TestANoteCanBeDeleted (0.00s)
PASS
ok  	app/tests/feature	0.022s
```

All six tests pass in 0.022 seconds. The `-run` flag takes a regular expression, and `Note|Title` matches all six test names. A plain `go test ./...` runs these together with the skeleton's own tests.

### Calling the API From the Terminal

Start the server. `npm run dev` starts the server, a queue worker, the scheduler, and Vite together for full-stack work, while `go run .` starts only the server, which is enough for an API[^2]:

```bash
go run .
```

```
Server running at `http://127.0.0.1:8000`. Press Ctrl+C to stop.
```

In a second terminal, create a note:

```bash
curl -s -X POST http://127.0.0.1:8000/api/notes \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"title":"Hello Laravel for Go","body":"Written from curl"}'
```

```
{"id":1,"title":"Hello Laravel for Go","body":"Written from curl","created_at":"2026-12-03T00:57:17.181354Z","updated_at":"2026-12-03T00:57:17.181354Z"}
```

The JSON follows the model's `json` tags, and the framework filled in the ID and both timestamps. Now send an invalid request with an empty title and no body:

```bash
curl -s -X POST http://127.0.0.1:8000/api/notes \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{"title":""}'
```

```
{"message":"The title field is required. (and 1 more error)","errors":{"title":["The title field is required."],"body":["The body field is required."]}}
```

This body is identical, character for character, to the one Laravel for Rust returned in the earlier article, and both match Laravel PHP. A client written against one of the three backends would not notice a switch to another. Finally, request a note that does not exist:

```bash
curl -s -i http://127.0.0.1:8000/api/notes/999 -H 'Accept: application/json'
```

```
HTTP/1.1 404 Not Found
Content-Length: 51
Content-Type: application/json
Vary: Origin
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Request-Id: 1d90f2744006fdc21baeb41fd9be8bd1
Date: Thu, 03 Dec 2026 00:57:17 GMT

{"message":"db: no row in notes matched the query"}
```

`model.FromRoute` and `web.Fail` produced the 404 with no lookup code in the handler, and the default middleware added the security headers and a request ID. The message is detailed because the generated `.env` sets `APP_DEBUG=true`. With debug turned off, as it must be in production[^2], the same request returns a generic body:

```
{"message":"Not Found"}
```

### Building the Binary

Stop the development server with Ctrl+C. The deployment steps from the installation guide build the frontend and then the Go binary[^2]. For the API comparison only the Go part matters:

```bash
go build -o app .
du -h app
```

```
51M	app
```

The numbers are where Go and Rust differ most. With an empty build cache, `go build` took 29 seconds on the test machine, and its cache grew to 483 MB. The Rust release build of the same API on the same machine took 4 minutes and 45 seconds, and the Rust build directory for the framework had grown to 3.6 GB, plus 215 MB in the project's own `target/`. After a real code change, here changing the `rule.Max(100)` in the handler, the Go rebuild took 2.4 seconds. That is the "super fast compile times, much less disk space usage" from the announcement[^1], measured.

The result is one 51 MB executable that contains the application, the framework, the migrations, and the views. Deployment means copying it next to `.env`, `public/`, and `storage/`, running `./app migrate --force`, and starting `./app`[^2]. To get a feel for its memory use, start the binary in the background and read its resident memory in kilobytes:

```bash
./app &
ps -o rss=,comm= -C app
```

```
24916 app
```

After sending 200 sequential requests to `/api/notes` with `curl`, the same command reported:

```
32704 app
```

Roughly 25 MB idle and 33 MB after some traffic. The Rust binary in the earlier article measured 38 MB and 50 MB under the same informal test. These are single local measurements, not benchmarks, and they say nothing about throughput under load. They do show that both compiled frameworks stay in the tens of megabytes for a small application.

## Which Laravel Should a Team Pick? {#which-laravel-should-a-team-pick}

Laravel now offers three frameworks with one set of conventions, and the right choice depends on the team more than on benchmarks. Taylor Otwell's own framing is that Rust and Go give developers "great choices" in languages "broadly taken seriously by software engineering as a profession"[^1], not that either replaces PHP.

Laravel for Go is the natural pick for teams that already write Go, or that want a compiled backend with a short feedback loop. A build in seconds, a small cache, simple syntax, and tests that finish in a fraction of a second make it feel close to the edit-and-refresh rhythm of PHP. Its plain structs and explicit error handling also suit coding agents, which the bundled skills and documentation are designed for[^3].

Laravel for Rust fits teams that want the strongest compile-time guarantees and the last bit of raw speed, and who accept minutes-long release builds and gigabytes of build artifacts in exchange. Its typed columns catch a misspelled column at compile time, where Laravel for Go passes column names as strings, such as `OrderByDesc("id")`.

Laravel PHP is still the default for most products. It has the largest ecosystem, no compile step at all, and years of production history. Both new frameworks are at version 0.x, and neither has packages like Livewire or the long tail of community libraries yet.

For a team on the fence, the hands-on sections of the two articles are a practical test: the same notes API, the same six tests, and the same JSON responses in both languages. Building that small API takes an afternoon and shows quickly which language the team enjoys working in.

## Conclusion {#conclusion}

Laravel for Go completes the pair Taylor Otwell built alongside Laravel for Rust. The hands-on test showed that Laravel's conventions fit idiomatic Go with very little friction, and that Go's compiler gives a compiled Laravel application a much faster feedback loop. Here is what to take away.

- **Laravel for Go is a new full-stack Go framework, built in parallel with Laravel for Rust.** It is MIT licensed, published as the `go.laravel.com` module at version 0.x, built on `net/http`, and supported on Laravel Cloud from day one.
- **It is plain, idiomatic Go.** Models are structs, handlers are functions that return `*web.Response`, generics pick the model in `model.Query[T]()`, and errors are returned values that `web.Fail` turns into the right HTTP status.
- **The feature set matches Laravel for Rust.** Inertia with React, Vue, or Svelte, queues, durable workflows, broadcasting with a Go Reverb server, authentication, policies, and `go test` feature tests all ship in the box.
- **Compile time is the headline difference.** On the same machine, a cold build took 29 seconds in Go against 4 minutes 45 seconds in Rust, a rebuild after an edit took about 2 seconds, and the build cache was 483 MB instead of several gigabytes.
- **The API surface is identical across languages.** The same notes API returned the same validation error JSON in Go, Rust, and Laravel PHP, so frontends and mobile clients do not need to know which backend they talk to.
- **One CLI creates all three.** `laravel new` with `--php`, `--rust`, or `--go` comes from the same tool, so update it to the latest version and check `laravel --version` if the older Composer installer is still on your `PATH`.

## References {#references}

[^1]: Taylor Otwell on X: "Introducing Laravel for Go." @ [https://x.com/taylorotwell/status/2128190652580352275](https://x.com/taylorotwell/status/2128190652580352275)
[^2]: Laravel Go Documentation: Installation @ [https://laravel.com/go/docs/installation](https://laravel.com/go/docs/installation)
[^3]: Laravel Go: the full-stack Go framework | Laravel @ [https://laravel.com/go](https://laravel.com/go)
[^4]: laravel/go: Laravel Go is a full-stack web framework for ambitious applications @ [https://github.com/laravel/go](https://github.com/laravel/go)
[^5]: laravel/go-framework: Laravel Go is a web application framework for building ambitious applications @ [https://github.com/laravel/go-framework](https://github.com/laravel/go-framework)
[^6]: Laravel Go Documentation: Models @ [https://laravel.com/go/docs/models](https://laravel.com/go/docs/models)
[^7]: Laravel Go Documentation: Migrations @ [https://laravel.com/go/docs/migrations](https://laravel.com/go/docs/migrations)
[^8]: Laravel Go Documentation: Tasks @ [https://laravel.com/go/docs/tasks](https://laravel.com/go/docs/tasks)
[^9]: Laravel Go Documentation: Database @ [https://laravel.com/go/docs/database](https://laravel.com/go/docs/database)
[^10]: Laravel Go Documentation: Validation @ [https://laravel.com/go/docs/validation](https://laravel.com/go/docs/validation)
[^11]: Laravel Go Documentation: Responses @ [https://laravel.com/go/docs/responses](https://laravel.com/go/docs/responses)
[^12]: Laravel Go Documentation: Testing @ [https://laravel.com/go/docs/testing](https://laravel.com/go/docs/testing)
