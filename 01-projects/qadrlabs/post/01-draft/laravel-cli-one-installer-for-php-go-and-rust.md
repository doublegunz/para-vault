# Laravel CLI: One laravel new Command for PHP, Go, and Rust (Hands-On Test)

Laravel now comes in three languages, and for a short while each one had its own way to start a project. PHP developers ran the Composer-based `laravel/installer`, while the Laravel for Rust and Laravel for Go releases introduced a separate, standalone Laravel CLI. Two binaries that both answer to `laravel` on the same machine is a recipe for confusion: the wrong one runs, the flag you expect is missing, and the error message points somewhere else. The Laravel installation docs now settle this. The PHP guide tells everyone to install the Laravel CLI, calls the Composer package "the older Composer-based Laravel installer", and says that `laravel new` will ask which language you want.

This article tests that claim on a real Linux machine. It installs Laravel CLI 0.5.2, moves the old installer out of the way, and creates one application in each language with the same command. If you missed the earlier first looks, start with [Laravel for Rust Beta: What It Is, How It Compares, and a First Look](https://qadrlabs.com/post/laravel-for-rust-beta-what-it-is-how-it-compares-and-a-first-look) and [Laravel for Go: What It Is, How It Compares to Laravel Rust, and a First Look](https://qadrlabs.com/post/laravel-for-go-what-it-is-how-it-compares-to-laravel-rust-and-a-first-look).

## Overview {#overview}

This is a hands-on look at the installer, not a framework tutorial. Nothing here builds a feature. The goal is to confirm what the new `laravel new` does for each language, what each new application contains by default, and what to change before the first migration runs. Every output below comes from real commands run on December 10, 2026.

### What This Article Covers

- What the Laravel installation docs now say about the Laravel CLI and the older Composer installer
- Installing Laravel CLI 0.5.2 and making sure `laravel` points to it
- The language prompt in `laravel new`, plus the `--php`, `--go`, and `--rust` flags
- Creating, migrating, testing, and serving one application in each language
- A side-by-side comparison of the defaults each language ships with
- How the CLI behaves inside scripts and AI coding agents

### What You'll Learn

- How to install the Laravel CLI and resolve a `PATH` conflict with the Composer installer
- Which prompts `laravel new` asks for PHP, Go, and Rust
- Why Go and Rust applications fail their first `laravel migrate`, and how to switch them to SQLite
- How the CLI runs your application's commands, such as `laravel route:list` or `laravel migrate`
- Why the CLI prints JSON instead of prompts when an AI agent runs it

### What You'll Need

- Linux or macOS with `curl` (Windows users can follow along with the PowerShell installer)
- PHP 8.3 or newer and Composer for the PHP application
- Node.js and npm for the frontend assets
- Go for the Go application (the toolchain fetches the required version automatically when `GOTOOLCHAIN=auto` is set)
- Rust and Cargo for the Rust application
- Basic comfort with a terminal

## What Changed in the Installation Docs {#what-changed-in-the-installation-docs}

The Laravel documentation is now split by language, with the PHP guide living under `laravel.com/php/docs`. Its installation page lists three requirements before your first application: PHP, Composer, and the Laravel CLI[^1]. It links the CLI to the `laravel/cli` repository on GitHub[^2] and describes it as the tool that "creates new Laravel applications and runs your application's commands".

The Composer package that PHP developers have used for years, `laravel/installer`, is now described as "the older Composer-based Laravel installer". The docs do not delete it from your machine, but they do explain how to put the new CLI ahead of it on your `PATH`, and how to remove the old one with `composer global remove laravel/installer` if you no longer need it[^1].

The Go and Rust guides use the same wording. Both say: "When it asks which language you'd like to use, choose Go" (or Rust), "If you'd rather skip the question, such as in a script, pass `--go`" (or `--rust`)[^3][^4].

### When Did the Language Prompt Arrive?

The CLI moves fast. Its release repository shows eight versions in one week: 0.3.0 on December 1, 0.4.0 on December 2, and 0.5.2 on December 7, 2026[^5]. The language prompt is not new in 0.5.x. Comparing `laravel new --help` from 0.4.0 and 0.5.2 gives identical output, so the prompt and the three language flags have been there since the Laravel for Go release. What changed recently is the PHP documentation, which now sends every Laravel developer to this CLI instead of the Composer package.

## Installing the Laravel CLI {#installing-the-laravel-cli}

The CLI is a single native binary, so installing it does not need PHP or Composer. The installer script downloads the release for your platform and places it in `~/.laravel/bin`.

### Running the Installer

On macOS and Linux, run:

```bash
curl -fsSL https://laravel.com/install.sh | sh
```

The script downloads the binary and adds `~/.laravel/bin` to your `PATH` by appending a line to your shell profile, such as `~/.bashrc` or `~/.zshrc`. That line sources `~/.config/laravel-cli/env.sh`, which prepends `~/.laravel/bin` to `PATH` only if it is not already there. On Windows, the docs use `powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"` instead[^1].

If you prefer to manage your shell profile yourself, the installer respects an environment variable that skips the profile edit:

```bash
curl -fsSL https://laravel.com/install.sh | LARAVEL_CLI_NO_MODIFY_PATH=1 sh
```

This version only installs the binary. You then add `. "$HOME/.config/laravel-cli/env.sh"` to your profile by hand, or put `~/.laravel/bin` on your `PATH` however you like. On the test machine, the installer finished with:

```
Installed Laravel CLI 0.5.2 to `~/.laravel/bin`
```

### Resolving PATH Conflicts

The Composer installer also installs a command named `laravel`, usually in `~/.config/composer/vendor/bin` on Linux or `~/.composer/vendor/bin` on macOS. Laravel Herd ships one too. When two of them are on your `PATH`, the first match wins, so open a new terminal and check which one runs:

```bash
which -a laravel
laravel --version
```

`which -a` lists every `laravel` binary in `PATH` order. The docs say the version output should start with `Laravel CLI`[^1]. On the test machine, after opening a new terminal, `which -a laravel` listed only the binary inside `~/.laravel/bin`, and the version check printed:

```
Laravel CLI 0.5.2
```

If `laravel --version` prints `Laravel Installer 5.x` instead, the Composer directory comes first. The docs suggest moving the CLI's `PATH` line below the Herd or Composer entries in your profile, or removing the old package with `composer global remove laravel/installer`.

A third option works if you still want the old installer around for a while: rename it. The Composer binary is a plain PHP script, so it keeps working under another name:

```bash
mv ~/.config/composer/vendor/bin/laravel ~/.config/composer/vendor/bin/laravel-php
```

Now `laravel` resolves to the new CLI, and `laravel-php --version` still prints `Laravel Installer 5.32.0`. Rename it back to undo the change. Keep in mind that `composer global update` may restore the original file name.

## The Commands the CLI Knows {#the-commands-the-cli-knows}

Before creating anything, it helps to see how small the CLI's own surface is. Running `laravel --help` prints:

```
Laravel CLI
Usage: laravel <COMMAND> [ARGS]...
Commands:
  new <NAME>  Create a Laravel application
  dev         Start the application's development processes
  <COMMAND>   Run an application console command
Options:
  -h, --help     Print help
  -V, --version  Print version
Examples:
  laravel new example-app
  laravel route:list --json
  laravel help route:list
  laravel -- dev
  laravel -- --help
Run application commands from the project directory or any of its subdirectories.
Use `--` to run an application command whose name this CLI reserves, such as `dev` or `--help`.
```

The CLI owns only two commands: `new` and `dev`. Everything else is forwarded to the application in the current directory. In a PHP project, `laravel route:list` runs the Artisan command. In a Go or Rust project, `laravel migrate` compiles the application if needed and runs its own console command. The `--` separator exists for the rare case where your application defines a command with the same name as one of the CLI's.

The `new` command is where the languages meet. Running `laravel new --help` prints:

```
Create a Laravel application
Usage: laravel new [OPTIONS] [NAME]
Arguments:
  [NAME]  The application's directory name
Options:
      --php   Use Laravel for PHP without asking
      --rust  Use Laravel for Rust without asking
      --go    Use Laravel for Go without asking
  -h, --help  Print help
PHP options:
      --database <DRIVER>          The database driver your application will use [possible values: mysql, mariadb, pgsql, sqlite, sqlsrv]
      --react                      Install the React Starter Kit
      --svelte                     Install the Svelte Starter Kit
      --vue                        Install the Vue Starter Kit
      --livewire                   Install the Livewire Starter Kit
      --livewire-class-components  Generate stand-alone Livewire class components
      --workos                     Use WorkOS for authentication
      --teams                      Install team support
      --no-authentication          Do not generate authentication scaffolding
      --pest                       Install the Pest testing framework
      --phpunit                    Install the PHPUnit testing framework
      --npm                        Install and build NPM dependencies
      --no-node                    Skip installing and building NPM dependencies
      --boost                      Install Laravel Boost to improve AI assisted coding
      --no-boost                   Skip Laravel Boost installation
      --using <PACKAGE>            Install a custom starter kit from a community maintained package
  -f, --force                      Forces install even if the directory already exists
```

Two things stand out. First, the three language flags sit at the top, each described as "without asking", which tells you a prompt appears when none of them is passed. Second, the PHP options carry over almost one to one from the Composer installer: `--database`, the starter kit flags, `--pest`, `--boost`, `--using`, and `--force` all keep their names. If you already script project creation with flags, as shown in [Skip the Prompts: Using Laravel Installer Flags to Create Projects Faster](https://qadrlabs.com/post/skip-the-prompts-using-laravel-installer-flags-to-create-projects-faster), adding `--php` is the main change. Go and Rust have no options of their own in this version.

## Trying It Out: One Command, Three Languages {#trying-it-out-one-command-three-languages}

With the CLI in place, the test creates three applications side by side in one folder: `php-app`, `go-app`, and `rust-app`. Each one is created a different way, to cover the prompt, the arrow-key choice, and the flag.

### The Language Prompt

Running `laravel new` with a name and no language flag shows an animated Laravel logo, then the first question:

```bash
laravel new my-app
```

```
◆  Which language would you like to use? ─────────────────────────╮
│  › ● PHP                                                        │
│    ○ Rust                                                       │
│    ○ Go                                                         │
├─────────────────────────────────────────────────────────────────╯
```

PHP is selected by default, so pressing Enter keeps the old behavior. Use the arrow keys to pick Rust or Go. This confirms the claim in the docs: one installer now covers all three frameworks.

### PHP: The Familiar Path

The PHP application uses the flag, then accepts the default answer for every remaining question:

```bash
laravel new php-app --php
```

Only two questions follow:

```
◆  Do you want to use a starter kit? ─────────────────────────────╮
│  ○ Yes / ● No                                                   │
├─────────────────────────────────────────────────────────────────╯
```

```
◆  Which frontend stack do you want to build on? ─────────────────╮
│  › ● Blade                  No additional frontend scaffolding  │
│    ○ React                                                      │
│    ○ Svelte                                                     │
│    ○ Vue                                                        │
│    ○ Livewire                                                   │
```

After choosing No and Blade, the CLI installs Composer packages, installs and builds the npm assets, configures Laravel Boost, and finishes with:

```
✔  Laravel Boost ─────────────────────────────────────────────────╮
│  Agents      Claude Code, Antigravity, Codex, OpenCode, Pi      │
│  Installed   Guidelines, 5 skills, MCP server                   │
├────────────────────── run `php artisan boost:install` to change ╯
✔  Application ready ─────────────────────────────────────────────╮
│  You can start your local development using:                    │
│                                                                 │
│  1. cd php-app                                                  │
│  2. composer run dev                                            │
│  New to Laravel? Check out our documentation:                   │
│  https://laravel.com/php/docs                                   │
│  Build something amazing!                                       │
╰
```

The defaults are the ones a Laravel 13 developer would expect. The new application runs Laravel Framework 13.46.0, uses SQLite with `database/database.sqlite` already created and migrated, installs Pest as the test runner, and includes Laravel Boost because the default answer for Boost is yes. There was no database question and no testing question; the CLI picked SQLite and Pest silently. Pass `--database`, `--phpunit`, or `--no-boost` when you want something else.

The test suite passes straight away:

```bash
cd php-app
php artisan test
```

```
   PASS  Tests\Unit\ExampleTest
  ✓ that true is true
   PASS  Tests\Feature\ExampleTest
  ✓ the application returns a successful response                        0.10s  
  Tests:    2 passed (2 assertions)
  Duration: 0.20s
```

This is also a good moment to try the command forwarding. Running `laravel route:list` inside the project gives the same result as `php artisan route:list`:

```bash
laravel route:list
```

```
  GET|HEAD  / ............................................... routes/web.php:5
  POST      _boost/browser-logs boost.browser-logs › vendor/laravel/boost/src…
  GET|HEAD  storage/{path} storage.local › vendor/laravel/framework/src/Illum…
  PUT       storage/{path} storage.local.upload › vendor/laravel/framework/sr…
  GET|HEAD  up ........................... Illuminate\Foundation › HealthCheck
                                                            Showing [5] routes
```

Starting the server with `php artisan serve` and requesting the home page with `curl` returned HTTP 200 with the usual `Laravel` welcome page.

### Go: Picked From the Prompt

The Go application is created without a flag, choosing Go with the arrow keys:

```bash
laravel new go-app
```

```
✔  Which language would you like to use? ─────────────────────────╮
│  Go                                                             │
✔  Application ready ─────────────────────────────────────────────╮
│  You can start your local development using:                    │
│                                                                 │
│  1. cd go-app                                                   │
│  2. laravel migrate                                             │
│  3. laravel dev                                                 │
│  New to Laravel? Check out the documentation:                   │
│  https://laravel.com/go/docs                                    │
│  Build something amazing!                                       │
╰
```

Go asks nothing after the language. The CLI downloads the skeleton, writes `.env`, generates `APP_KEY`, installs npm dependencies, and compiles the application so the first command starts quickly[^3]. The `go.mod` file shows the module is always named `app` and depends on `go.laravel.com v0.3.0`, two minor versions ahead of the 0.1.0 covered in the earlier Go article.

Following the suggested next step fails on a machine without a configured PostgreSQL server:

```bash
cd go-app
laravel migrate
```

```
■ failed to connect to `user=postgres database=laravel`: 127.0.0.1:5432 (127.0.0.1): failed SASL auth: FATAL: password authentication failed for user "postgres" (SQLSTATE 28P01)
```

This is expected. New Go applications default to PostgreSQL, and the docs recommend developing against the same database you use in production[^3]. For a quick test, SQLite is simpler. The Go database guide says to swap the driver in `bootstrap/app.go` and point `DATABASE_URL` at a file[^6]. Open `bootstrap/app.go` and change the import and the `Drivers` list:

```go
// bootstrap/app.go
import (
	// ...
	"go.laravel.com/db/sqlite" // was "go.laravel.com/db/postgres"
)

// inside the application options:
		Drivers:    []db.Driver{sqlite.Driver}, // was postgres.Driver
```

Each driver is a separate package, so the program only compiles the drivers it lists. The SQLite driver is written in Go, so no C compiler is needed. Then update `.env`:

```ini
DATABASE_URL=sqlite:storage/database.sqlite
```

Because the import changed, run `go mod tidy` so the module file picks up the SQLite package, then migrate again:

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

The CLI showed a `Compiling...` spinner first, since the driver change forced a rebuild. The whole command took about 20 seconds. The skeleton ships with two feature tests, and both pass:

```bash
go test ./tests/feature
```

```
ok  	app/tests/feature	0.010s
```

Finally, `laravel serve --port=8812` started the server with `Server running at http://127.0.0.1:8812`, and `curl` returned HTTP 200 with an Inertia page titled `Laravel`. The log also warned that Vite has no build yet, which is normal: `laravel dev` starts the Vite dev server alongside the application, or you can run `npm run build` once.

### Rust: Picked With a Flag

The Rust application uses the flag, which skips the language question:

```bash
laravel new rust-app --rust
```

```
✔  Application ready ─────────────────────────────────────────────╮
│  You can start your local development using:                    │
│                                                                 │
│  1. cd rust-app                                                 │
│  2. laravel migrate                                             │
│  3. laravel dev                                                 │
│  New to Laravel? Check out the documentation:                   │
│  https://laravel.com/rust/docs                                  │
│  Build something amazing!                                       │
├─────────────────────────────────────────────────────────────────╯
╰
```

Like Go, Rust asks no further questions. `Cargo.toml` depends on `laravel-rust` 0.3 with the `database-postgres`, `redis`, and `sqs` features, and `.env` points at a local PostgreSQL database. The Rust database guide switches to SQLite by changing the Cargo feature and two `.env` values[^7]. In `Cargo.toml`:

```toml
[dependencies]
laravel-rust = { version = "0.3", features = ["database-sqlite", "redis", "sqs"] }
```

Replacing `database-postgres` with `database-sqlite` swaps which driver gets compiled in. Then in `.env`:

```ini
DB_CONNECTION=sqlite
DATABASE_URL=sqlite://storage/app/database.sqlite?mode=rwc
```

The `mode=rwc` option tells SQLite to create the file on first use, as long as the `storage/app` folder exists. With that in place, migrate:

```bash
cd rust-app
laravel migrate
```

```
◇ Migrating `0001_01_01_000000_create_users_table`...
◇ Migrating `0001_01_01_000001_create_cache_table`...
◇ Migrating `0001_01_01_000002_create_jobs_table`...
◆ 3 migrations ran.
```

This run took about 54 seconds because the feature change triggers a recompile of the framework. The tests pass:

```bash
cargo test -q --test welcome --test api -- --format pretty
```

```
running 1 test
test the_api_reports_laravels_version ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s
running 1 test
test the_welcome_page_renders ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s
```

`laravel serve --port=8813` also served the home page with HTTP 200, with the same Vite warning as Go.

## Side-by-Side: What Each Language Gives You by Default {#side-by-side-what-each-language-gives-you-by-default}

The single command hides real differences between the three skeletons. The table below summarizes what the test machine produced with default answers.

| | PHP | Go | Rust |
| --- | --- | --- | --- |
| Framework package | Laravel Framework 13.46.0 | `go.laravel.com` v0.3.0 | `laravel-rust` 0.3.0 |
| Questions after the language | Starter kit, frontend stack | None | None |
| Default database | SQLite, already migrated | PostgreSQL | PostgreSQL |
| Frontend | Blade + Tailwind (by default) | Inertia + React + TypeScript | Inertia + React + TypeScript |
| Tests in the skeleton | Pest, 2 tests | Go `testing`, 2 tests | `cargo test`, 2 tests |
| AI tooling | Laravel Boost installed | `AGENTS.md`, `CLAUDE.md` | `AGENTS.md`, `CLAUDE.md` |
| `laravel new` time | about 2 min 30 s | about 57 s | about 2 min |
| First `laravel migrate` after switching to SQLite | not needed | about 20 s | about 54 s |
| Run command | `composer run dev` | `laravel dev` | `laravel dev` |

The times come from a single run on one laptop with warm package caches from earlier projects, so treat them as rough. The PHP time includes `npm install` and a production asset build. Go and Rust install npm packages but do not build assets, and Go and Rust spend most of their time compiling.

The biggest practical difference is the database default. A PHP application works the moment `laravel new` finishes, because SQLite needs no server. Go and Rust applications expect PostgreSQL, so plan for either a local PostgreSQL server or the SQLite switch shown above before running `laravel migrate`.

## Running the CLI From Scripts and AI Agents {#running-the-cli-from-scripts-and-ai-agents}

The docs mention passing a language flag "in a script", and there is a good reason. When the CLI decides it is not talking to a person, it stops prompting and prints machine-readable JSON. During this test, running `laravel new` from inside an AI coding agent, without a language flag, returned:

```json
{"success":false,"error":"choose a language with `--php`, `--rust`, or `--go`","log":"/tmp/laravel-cli-59311.log","tail":""}
```

The CLI detected the agent from its environment and refused to guess the language. The same happens without a terminal, for example in CI. This is helpful behavior: an agent gets a clear error instead of hanging on an interactive prompt it cannot answer. When you ask an agent to scaffold a project, or write a setup script, always pass `--php`, `--go`, or `--rust`, plus any PHP options you care about, such as `--database=sqlite --pest --no-boost`.

The Laravel docs also offer a ready-made prompt for agents that points them at `https://laravel.com/for/agents`, which describes the installation steps and defaults in Markdown[^1].

## Conclusion {#conclusion}

The new Laravel CLI keeps its promise. One binary, installed with one script, creates PHP, Go, and Rust applications from the same `laravel new` command, and then runs each application's commands with `laravel <command>`. The language prompt has been in place since version 0.4.0, and the PHP documentation now makes it the official starting point for everyone.

- **One installer for three frameworks.** `laravel new` asks for PHP, Rust, or Go, and the `--php`, `--rust`, and `--go` flags skip the question.
- **The Composer installer is now the older option.** Check `laravel --version` in a new terminal; it should start with `Laravel CLI`. Reorder `PATH`, rename, or remove `laravel/installer` to avoid conflicts.
- **PHP flags carry over.** `--database`, starter kit flags, `--pest`, `--boost`, and `--using` work as before, so existing scripts mostly need `--php` added.
- **Go and Rust default to PostgreSQL.** Switch to SQLite by changing the driver in `bootstrap/app.go` (Go) or the Cargo feature (Rust) and updating `.env` before the first migration.
- **The CLI forwards commands.** `laravel route:list` runs Artisan in a PHP project, and `laravel migrate` compiles and runs the Go or Rust application's command.
- **Scripts and agents get JSON.** Without a terminal or inside an AI agent, the CLI prints JSON and requires a language flag instead of prompting.

## References {#references}

[^1]: Installation - Laravel for PHP @ [https://laravel.com/php/docs/installation](https://laravel.com/php/docs/installation)
[^2]: laravel/cli - GitHub @ [https://github.com/laravel/cli](https://github.com/laravel/cli)
[^3]: Installation - Laravel for Go @ [https://laravel.com/go/docs/installation](https://laravel.com/go/docs/installation)
[^4]: Installation - Laravel for Rust @ [https://laravel.com/rust/docs/installation](https://laravel.com/rust/docs/installation)
[^5]: Releases - laravel/cli-releases @ [https://github.com/laravel/cli-releases/releases](https://github.com/laravel/cli-releases/releases)
[^6]: Database - Laravel for Go @ [https://laravel.com/go/docs/database](https://laravel.com/go/docs/database)
[^7]: Database - Laravel for Rust @ [https://laravel.com/rust/docs/database](https://laravel.com/rust/docs/database)
