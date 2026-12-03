# Rust CRUD Tutorial: Build a Simple Blog with Axum and MySQL

Rust has a reputation as a systems language: command-line tools, game engines, and code that runs close to the hardware. That reputation leaves a common question unanswered for web developers coming from PHP. Can the same language power an ordinary web application with forms, a database, and HTML pages? The ecosystem answer is yes, but the pieces are spread across several crates, and there is no single `composer create-project` that wires them together. In the [Laravel 13 CRUD tutorial](https://qadrlabs.com/post/laravel-13-crud-tutorial-build-a-simple-blog-step-by-step), a blog with full CRUD took nine steps. This tutorial rebuilds the exact same blog in Rust, step by step, so the two versions can be compared side by side.

## Overview {#overview}

We will build the same post management system as the Laravel version: a listing page with pagination, a create form, a detail page, an edit form, and a delete button. The HTML and Tailwind CSS classes are copied from the Laravel views, so the finished application looks the same. Only the server side changes: Axum handles routing, SQLx talks to MySQL, and Askama renders the HTML templates.

### What You'll Build

A simple blog application with the following features:

- A listing page that displays all posts with pagination (10 posts per page).
- A form to create new posts with title, content, and status fields.
- A detail page to view a single post.
- A form to edit existing posts.
- A delete function with a confirmation prompt.
- Validation messages, a slug generated from the title, and a flash message after every action.

### What You'll Learn

By following this tutorial, you will learn how to:

- Create a Rust web project with Cargo and add the crates it needs.
- Create a MySQL table with SQLx CLI migrations, the Rust counterpart of `php artisan migrate`.
- Map database rows to Rust structs with `sqlx::FromRow`.
- Define routes and handlers with Axum, including path and query parameters.
- Render HTML pages with Askama templates styled with Tailwind CSS.
- Validate form input, return a 404 page, and show flash messages with a cookie.

### What You'll Need

Before getting started, make sure you have:

- Rust 1.85 or higher with Cargo (this tutorial uses Rust 1.99.0). If Rust is new to you, read [Getting to Know Rust: A First Look with Ubuntu and Hello World](https://qadrlabs.com/post/getting-to-know-rust-a-first-look-with-ubuntu-and-hello-world) first.
- MySQL or MariaDB running locally, plus a user that can create databases and users.
- A code editor (Visual Studio Code with the rust-analyzer extension is recommended).
- Basic familiarity with Rust syntax: structs, `impl`, `Result`, and the `?` operator.
- Optional: the [Laravel 13 CRUD tutorial](https://qadrlabs.com/post/laravel-13-crud-tutorial-build-a-simple-blog-step-by-step), if you want to compare each step with its Laravel counterpart.

## Step 1: Create a Rust Project {#step-1-create-rust-project}

Laravel projects start with Composer. Rust projects start with Cargo, the build tool and package manager that ships with Rust. Create a new binary project named `rust-blog`:

```bash
cargo new rust-blog
```

```
    Creating binary (application) `rust-blog` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
```

Cargo creates a folder with a `Cargo.toml` manifest (the equivalent of `composer.json`) and a `src/main.rs` file. Move into the project folder:

```bash
cd rust-blog
```

### Add the Dependencies

A Laravel installation already includes routing, a database layer, and a template engine. In Rust, each of those is a separate crate, so we add them one by one with `cargo add`:

```bash
cargo add axum@0.8.9
cargo add tokio@1.54.1 --features full
cargo add sqlx@0.9.0 --features runtime-tokio,mysql,chrono
cargo add askama@0.16.1
cargo add serde@1.0.229 --features derive
cargo add dotenvy@0.15.7 chrono@0.4.45
cargo add axum-extra@0.12.6 --features cookie
```

The versions are pinned so your project matches this tutorial exactly. Here is what each crate does:

- **axum** is the web framework. It maps URLs to handler functions and extracts data from requests[^1].
- **tokio** is the async runtime that Axum runs on. The `full` feature enables the networking and macro parts we need.
- **sqlx** is the database library. The `mysql` feature adds the MySQL driver, `runtime-tokio` makes it work with Tokio, and `chrono` lets it read date columns into Rust date types[^2].
- **askama** compiles HTML templates into Rust code, so a typo in a template becomes a compile error instead of a runtime error[^3].
- **serde** turns submitted form data into Rust structs.
- **dotenvy** reads the `.env` file, like Laravel does at boot.
- **chrono** provides date and time types for the `created_at` and `updated_at` columns.
- **axum-extra** with the `cookie` feature gives us `CookieJar`, which we will use for flash messages[^4].

Open `Cargo.toml`. The `[dependencies]` section should now look like this:

```toml
[package]
name = "rust-blog"
version = "0.1.0"
edition = "2024"

[dependencies]
askama = "0.16.1"
axum = "0.8.9"
axum-extra = { version = "0.12.6", features = ["cookie"] }
chrono = "0.4.45"
dotenvy = "0.15.7"
serde = { version = "1.0.229", features = ["derive"] }
sqlx = { version = "0.9.0", features = ["runtime-tokio", "mysql", "chrono"] }
tokio = { version = "1.54.1", features = ["full"] }
```

`edition = "2024"` is the Rust edition Cargo uses for new projects, which is why Rust 1.85 or higher is required.

## Step 2: Set Up the Database {#step-2-setup-database}

Laravel can create the database for you during `php artisan migrate`. With Rust we create the database and a dedicated user ourselves, which is also a good habit for real projects: the application only gets the privileges it needs on its own database.

### Create the Database and User

Log in to MySQL as an administrator (for example with `sudo mysql`) and run:

```sql
CREATE DATABASE db_rust_blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'rust_blog_user'@'localhost' IDENTIFIED BY 'secret_password';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_rust_blog.* TO 'rust_blog_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_rust_blog.* TO 'rust_blog_user'@'localhost';

GRANT REFERENCES ON db_rust_blog.* TO 'rust_blog_user'@'localhost';

FLUSH PRIVILEGES;
```

The first statement creates `db_rust_blog` with full Unicode support. The next statements create `rust_blog_user` and allow it to read and write data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) and to manage tables (`CREATE`, `ALTER`, `DROP`, `INDEX`), which the migration tool needs. Replace `secret_password` with a stronger password in a real project.

### Configure the Connection

Create a `.env` file in the project root:

```
DATABASE_URL=mysql://rust_blog_user:secret_password@127.0.0.1:3306/db_rust_blog
```

SQLx and SQLx CLI both read a single `DATABASE_URL` instead of the separate `DB_HOST`, `DB_DATABASE`, and `DB_USERNAME` keys that Laravel uses. The format is `mysql://user:password@host:port/database`. If you use Git, add `.env` to `.gitignore` so the password never reaches your repository.

### Install SQLx CLI

Laravel has Artisan for migrations. The SQLx project provides a command-line tool called SQLx CLI for the same job[^5]. Install it with only the MySQL driver and the pure-Rust TLS backend:

```bash
cargo install sqlx-cli --no-default-features --features mysql,rustls
```

The installation compiles the tool from source, so it takes a few minutes. When it finishes, check the version:

```bash
sqlx --version
```

```
sqlx-cli 0.9.0
```

## Step 3: Create the Migration and the Post Model {#step-3-create-migration-and-model}

With the connection ready, we can define the `posts` table and the Rust struct that represents one row of it. This step covers what `php artisan make:model Post -m` did in the Laravel version.

### Create the Migration

Run the following command from the project root:

```bash
sqlx migrate add -r create_posts_table
```

```
Creating migrations/20261130152017_create_posts_table.up.sql
Creating migrations/20261130152017_create_posts_table.down.sql
```

The `-r` flag creates a reversible migration: an `up` file that applies the change and a `down` file that undoes it. These are the same two directions as the `up()` and `down()` methods in a Laravel migration, except that here they are plain SQL. Your timestamp will be different.

Open the `.up.sql` file and add:

```sql
CREATE TABLE posts (
    id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL UNIQUE,
    content TEXT NOT NULL,
    status ENUM('draft', 'publish') NOT NULL DEFAULT 'draft',
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

Here is how each column maps to the Laravel schema:

- `id BIGINT UNSIGNED ... AUTO_INCREMENT PRIMARY KEY` is what `$table->id()` creates.
- `title VARCHAR(255)` matches `$table->string('title')`.
- `slug VARCHAR(255) NOT NULL UNIQUE` matches `$table->string('slug')->unique()`. The database itself refuses duplicate slugs.
- `content TEXT` matches `$table->text('content')`.
- `status ENUM('draft', 'publish') ... DEFAULT 'draft'` matches the enum column with its default.
- `created_at` and `updated_at` replace `$table->timestamps()`. Laravel fills these columns in PHP. Here MySQL does it: `DEFAULT CURRENT_TIMESTAMP` sets both on insert, and `ON UPDATE CURRENT_TIMESTAMP` refreshes `updated_at` whenever the row changes.

Open the `.down.sql` file and add:

```sql
DROP TABLE IF EXISTS posts;
```

Save both files, then run the migration:

```bash
sqlx migrate run
```

```
Applied 20261130152017/migrate create posts table (11.794497ms)
```

SQLx CLI reads `DATABASE_URL` from `.env`, runs every pending migration, and records it in a `_sqlx_migrations` table, just like Laravel's `migrations` table. You can confirm the structure from the MySQL client:

```bash
mysql -u rust_blog_user -p db_rust_blog -e "DESCRIBE posts"
```

```
+------------+-------------------------+------+-----+---------------------+-------------------------------+
| Field      | Type                    | Null | Key | Default             | Extra                         |
+------------+-------------------------+------+-----+---------------------+-------------------------------+
| id         | bigint(20) unsigned     | NO   | PRI | NULL                | auto_increment                |
| title      | varchar(255)            | NO   |     | NULL                |                               |
| slug       | varchar(255)            | NO   | UNI | NULL                |                               |
| content    | text                    | NO   |     | NULL                |                               |
| status     | enum('draft','publish') | NO   |     | draft               |                               |
| created_at | timestamp               | NO   |     | current_timestamp() |                               |
| updated_at | timestamp               | NO   |     | current_timestamp() | on update current_timestamp() |
+------------+-------------------------+------+-----+---------------------+-------------------------------+
```

This output comes from MariaDB 11.8. MySQL 8 shows `bigint unsigned` and `CURRENT_TIMESTAMP` instead, which means the same thing.

### Create the Post Model

Laravel's `Post` model is a class that Eloquent fills automatically. In Rust, a model is a plain struct, and SQLx fills it through the `FromRow` derive. Create `src/models.rs`:

```rust
use chrono::{DateTime, Utc};

// One row of the `posts` table.
#[derive(sqlx::FromRow)]
pub struct Post {
    pub id: u64,
    pub title: String,
    pub slug: String,
    pub content: String,
    pub status: String,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
}

impl Post {
    // "publish" -> "Publish", like ucfirst() in PHP.
    pub fn status_label(&self) -> String {
        let mut chars = self.status.chars();
        match chars.next() {
            Some(first) => first.to_uppercase().collect::<String>() + chars.as_str(),
            None => String::new(),
        }
    }
}
```

A few details are worth pointing out:

- `#[derive(sqlx::FromRow)]` generates code that copies each column into the field with the same name. A missing column or a wrong type is reported as an error instead of being silently ignored.
- `id` is `u64` because the column is `BIGINT UNSIGNED`.
- `created_at` and `updated_at` are `DateTime<Utc>`. In SQLx, a MySQL `TIMESTAMP` column maps to `DateTime<Utc>`, while `NaiveDateTime` is meant for `DATETIME` columns[^6]. We will come back to this in [Common Pitfalls](#common-pitfalls).
- `status_label()` capitalises the first letter for display, which is what `ucfirst()` does in the Blade views.

There is no `#[Fillable]` equivalent here. Rust has no mass assignment: every `INSERT` and `UPDATE` lists its columns explicitly, as you will see in Step 5.

Save the file.

## Step 4: Build the Post Listing Feature {#step-4-build-post-listing}

The database is ready, so let's build the first page. In Laravel this step needed a resource controller, a Blade view, and a route. In Rust we need the same three things: handler functions, an Askama template, and a router. We also need an error type, because Rust handlers must say what happens when something fails.

### Create the Error Type

In Laravel, a failed query throws an exception and the framework turns it into an error page. In Rust, a function that can fail returns `Result`, and we decide how each error becomes an HTTP response. Create `src/error.rs`:

```rust
use axum::{
    http::StatusCode,
    response::{IntoResponse, Response},
};

// Every way a handler can fail.
pub enum AppError {
    NotFound,
    Database(sqlx::Error),
    Template(askama::Error),
}

impl From<sqlx::Error> for AppError {
    fn from(err: sqlx::Error) -> Self {
        AppError::Database(err)
    }
}

impl From<askama::Error> for AppError {
    fn from(err: askama::Error) -> Self {
        AppError::Template(err)
    }
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        match self {
            AppError::NotFound => (StatusCode::NOT_FOUND, "404 | Post not found").into_response(),
            AppError::Database(err) => {
                eprintln!("database error: {err}");
                (StatusCode::INTERNAL_SERVER_ERROR, "500 | Server error").into_response()
            }
            AppError::Template(err) => {
                eprintln!("template error: {err}");
                (StatusCode::INTERNAL_SERVER_ERROR, "500 | Server error").into_response()
            }
        }
    }
}
```

`AppError` lists the three ways a handler can fail: the post does not exist, the database returned an error, or a template failed to render. The two `From` implementations let us use the `?` operator on SQLx and Askama calls: `?` converts their errors into `AppError` automatically. Finally, `IntoResponse` tells Axum how to turn each variant into an HTTP response. `NotFound` becomes a 404, and the other two become a 500 after printing the real error to the terminal, so the visitor never sees database details.

Save the file.

### Create the Index Handler

Handlers play the role of controller methods. Create `src/handlers.rs` with the `index` handler:

```rust
use askama::Template;
use axum::{
    extract::{Query, State},
    response::Html,
};
use axum_extra::extract::cookie::{Cookie, CookieJar};
use serde::Deserialize;
use sqlx::MySqlPool;

use crate::error::AppError;
use crate::models::Post;
use crate::templates::IndexTemplate;

const PER_PAGE: u64 = 10;

#[derive(Deserialize)]
pub struct Pagination {
    page: Option<u64>,
}

// GET /posts
pub async fn index(
    State(pool): State<MySqlPool>,
    Query(pagination): Query<Pagination>,
    jar: CookieJar,
) -> Result<(CookieJar, Html<String>), AppError> {
    let total: i64 = sqlx::query_scalar("SELECT COUNT(*) FROM posts")
        .fetch_one(&pool)
        .await?;
    let total = total as u64;
    let last_page = total.div_ceil(PER_PAGE).max(1);
    let page = pagination.page.unwrap_or(1).clamp(1, last_page);
    let offset = (page - 1) * PER_PAGE;

    let posts: Vec<Post> =
        sqlx::query_as("SELECT * FROM posts ORDER BY created_at DESC, id DESC LIMIT ? OFFSET ?")
            .bind(PER_PAGE)
            .bind(offset)
            .fetch_all(&pool)
            .await?;

    // Read the flash message once, then delete the cookie.
    let flash = match jar.get("flash").map(|cookie| cookie.value()) {
        Some("created") => Some("Post created successfully."),
        Some("updated") => Some("Post updated successfully."),
        Some("deleted") => Some("Post deleted successfully."),
        _ => None,
    };
    let jar = jar.remove(Cookie::build("flash").path("/"));

    let template = IndexTemplate {
        first_item: if total == 0 { 0 } else { offset + 1 },
        last_item: offset + posts.len() as u64,
        posts,
        flash,
        page,
        last_page,
        total,
    };
    Ok((jar, Html(template.render()?)))
}
```

Laravel's `Post::latest()->paginate(10)` hides a lot of work. Here is the same work written out:

- **Extractors in the signature.** `State(pool)` gives the handler the shared database pool, `Query(pagination)` reads `?page=2` from the URL into the `Pagination` struct, and `jar` gives access to the request cookies. Axum fills these arguments before the handler runs.
- **Counting and clamping.** `SELECT COUNT(*)` returns the total number of posts. `div_ceil` rounds up to get the last page number, and `clamp(1, last_page)` keeps a page number like `?page=999` inside the valid range.
- **Fetching one page.** `query_as` runs the query and converts each row into a `Post` through `FromRow`. `ORDER BY created_at DESC, id DESC` puts the newest posts first, like `latest()`. The extra `id DESC` keeps the order stable when two posts are created in the same second. Each `?` placeholder is filled by `.bind()`, so values are sent separately from the SQL text and cannot cause SQL injection.
- **Reading the flash message.** Laravel stores flash messages in the session. We use a small cookie named `flash` instead. The handler maps its value to a message, then removes the cookie so the message only shows once.
- **Rendering.** `first_item` and `last_item` produce the "Showing 1 to 10 of 12 results" text and the row numbers. `template.render()?` turns the template into a `String`, and returning the updated `jar` together with the HTML sends the cookie removal to the browser.

Save the file.

### Create the Template Structs

Askama connects each HTML file to a Rust struct. The struct fields are the only variables the template can use, and they are checked at compile time. Create `src/templates.rs`:

```rust
use askama::Template;

use crate::models::Post;

#[derive(Template)]
#[template(path = "posts/index.html")]
pub struct IndexTemplate {
    pub posts: Vec<Post>,
    pub flash: Option<&'static str>,
    pub page: u64,
    pub last_page: u64,
    pub total: u64,
    pub first_item: u64,
    pub last_item: u64,
}
```

`#[template(path = "posts/index.html")]` points to a file inside the `templates` folder at the project root, which is where Askama looks by default. This is the counterpart of `view('posts.index', compact('posts'))`, except the "compact" part is the struct itself.

Save the file.

### Create the Index Template

Create a `templates/posts` folder in the project root (next to `src`, not inside it) and add `templates/posts/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manage Posts</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-7xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
        <div class="flex justify-between items-center mb-6">
            <h1 class="text-3xl font-bold text-gray-900">Manage Posts</h1>
            <a href="/posts/create" class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-4 rounded-md transition duration-200 shadow-sm">
                Create New Post
            </a>
        </div>

        {% if let Some(message) = flash %}
            <div class="bg-green-100 border border-green-400 text-green-700 px-4 py-3 rounded relative mb-6" role="alert">
                <span class="block sm:inline">{{ message }}</span>
            </div>
        {% endif %}

        <div class="overflow-x-auto">
            <table class="min-w-full bg-white border border-gray-200 shadow-sm rounded-lg overflow-hidden">
                <thead class="bg-gray-50 border-b border-gray-200">
                    <tr>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider w-16">No</th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Title</th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Slug</th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Status</th>
                        <th class="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Actions</th>
                    </tr>
                </thead>
                <tbody class="divide-y divide-gray-200">
                    {% for post in posts %}
                    <tr class="hover:bg-gray-50 transition duration-150">
                        <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-500 text-center">{{ first_item + loop.index0 as u64 }}</td>
                        <td class="px-6 py-4 text-sm font-medium text-gray-900">{{ post.title }}</td>
                        <td class="px-6 py-4 text-sm text-gray-500 break-words">{{ post.slug }}</td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm">
                            <span class="px-2 inline-flex text-xs leading-5 font-semibold rounded-full {% if post.status == "publish" %}bg-green-100 text-green-800{% else %}bg-gray-100 text-gray-800{% endif %}">
                                {{ post.status_label() }}
                            </span>
                        </td>
                        <td class="px-6 py-4 whitespace-nowrap text-sm font-medium space-x-2">
                            <a href="/posts/{{ post.id }}" class="inline-flex items-center px-3 py-1.5 bg-blue-600 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest hover:bg-blue-700 focus:outline-none transition ease-in-out duration-150 shadow-sm">View</a>
                            <a href="/posts/{{ post.id }}/edit" class="inline-flex items-center px-3 py-1.5 bg-amber-500 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest hover:bg-amber-600 focus:outline-none transition ease-in-out duration-150 shadow-sm">Edit</a>
                            <form action="/posts/{{ post.id }}/delete" method="POST" class="inline-block m-0">
                                <button type="submit" onclick="return confirm('Are you sure you want to delete this post?')" class="inline-flex items-center px-3 py-1.5 bg-red-600 border border-transparent rounded-md font-semibold text-xs text-white uppercase tracking-widest hover:bg-red-700 focus:outline-none transition ease-in-out duration-150 shadow-sm">Delete</button>
                            </form>
                        </td>
                    </tr>
                    {% else %}
                    <tr>
                        <td colspan="5" class="px-6 py-4 text-center text-sm text-gray-500">No posts found.</td>
                    </tr>
                    {% endfor %}
                </tbody>
            </table>
        </div>

        <div class="mt-6 flex justify-between items-center text-sm text-gray-600">
            <p>Showing {{ first_item }} to {{ last_item }} of {{ total }} results</p>
            <div class="space-x-2">
                {% if page > 1 %}
                    <a href="/posts?page={{ page - 1 }}" class="px-3 py-1.5 border border-gray-300 rounded-md hover:bg-gray-50">Previous</a>
                {% endif %}
                {% if page < last_page %}
                    <a href="/posts?page={{ page + 1 }}" class="px-3 py-1.5 border border-gray-300 rounded-md hover:bg-gray-50">Next</a>
                {% endif %}
            </div>
        </div>
    </div>
    <div class="mt-8 mb-6 text-center text-sm text-gray-500">
        <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition" target="_blank">Tutorial CRUD Rust at qadrlabs.com</a>
    </div>
</body>
</html>
```

This is the Laravel `index.blade.php` view with the Blade syntax swapped for Askama syntax:

- `{{ message }}` prints a value and escapes HTML automatically, exactly like `{{ }}` in Blade.
- `{% if let Some(message) = flash %}` only renders the alert when a flash message exists, replacing `@if(session('success'))`.
- `{% for post in posts %} ... {% else %} ... {% endfor %}` works like `@forelse` and `@empty`: the `else` part is rendered when the list is empty.
- `{{ first_item + loop.index0 as u64 }}` replaces `$posts->firstItem() + $loop->index`. `loop.index0` counts from zero as a `usize`, so it is converted to `u64` before the addition.
- URLs are written as plain paths like `/posts/{{ post.id }}/edit` because Axum has no named routes.
- The delete form posts to `/posts/{{ post.id }}/delete`. There is no `@csrf` or `@method('DELETE')`. We will discuss both in Step 8 and in [Common Pitfalls](#common-pitfalls).
- The pagination block at the bottom replaces `$posts->links()` with "Previous" and "Next" links.

Save the template.

### Register the Routes

Finally, wire everything together in `src/main.rs`. Replace its content with:

```rust
mod error;
mod handlers;
mod models;
mod templates;

use axum::{Router, response::Redirect, routing::get};
use sqlx::mysql::MySqlPoolOptions;

#[tokio::main]
async fn main() {
    // Read DATABASE_URL from the .env file.
    dotenvy::dotenv().ok();
    let database_url = std::env::var("DATABASE_URL").expect("DATABASE_URL must be set");

    // A pool keeps a few MySQL connections open and shares them between requests.
    let pool = MySqlPoolOptions::new()
        .max_connections(5)
        .connect(&database_url)
        .await
        .expect("failed to connect to MySQL");

    let app = Router::new()
        .route("/", get(|| async { Redirect::to("/posts") }))
        .route("/posts", get(handlers::index))
        .with_state(pool);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:8000")
        .await
        .expect("port 8000 is already in use");
    println!("Server running on http://127.0.0.1:8000");
    axum::serve(listener, app).await.expect("server error");
}
```

Here is what happens when the program starts:

1. The `mod` lines tell Rust that the other files belong to this program.
2. `#[tokio::main]` starts the Tokio runtime so `main` can be `async`.
3. `dotenvy::dotenv()` loads `.env`, and `MySqlPoolOptions` opens a connection pool. If the credentials are wrong, the program stops immediately with "failed to connect to MySQL".
4. `Router::new()` registers the routes. `/` redirects to `/posts`, and `GET /posts` calls `handlers::index`. `.with_state(pool)` makes the pool available to every handler through the `State` extractor.
5. The server listens on port 8000, the same port `php artisan serve` uses.

Save the file and start the server:

```bash
cargo run
```

The first build compiles every dependency, so it takes a while. Cargo also prints a few `dead_code` warnings such as "variant `NotFound` is never constructed", because some fields and variants are not used yet. They disappear as we add the remaining features. When the build finishes, you should see:

```
Server running on http://127.0.0.1:8000
```

Open `http://127.0.0.1:8000/posts` in your browser. You should see the "Manage Posts" table with "No posts found." and "Showing 0 to 0 of 0 results". Stop the server with `Ctrl+C` before moving on. Unlike `php artisan serve`, a Rust server must be rebuilt after each code change, so we will restart it with `cargo run` after every step.

## Step 5: Build the Create Post Feature {#step-5-build-create-post}

Now let's add the ability to create posts. This step adds a form struct, slug generation, validation, two handlers, a template, and two routes.

### Add the Form Struct, Slug, and Validation

Laravel collects form input with `$request`, creates the slug with `Str::slug()`, and validates with `$request->validate()`. We write each of these in `src/models.rs`. First add the `serde` import at the top:

```rust
use chrono::{DateTime, Utc};
use serde::Deserialize;
```

Then add the following code at the bottom of the file:

```rust
// The fields submitted by the create and edit forms.
#[derive(Deserialize)]
pub struct PostForm {
    pub title: String,
    pub content: String,
    pub status: String,
}

impl Default for PostForm {
    fn default() -> Self {
        PostForm {
            title: String::new(),
            content: String::new(),
            status: String::from("draft"),
        }
    }
}

// "My First Post!" -> "my-first-post"
pub fn slugify(title: &str) -> String {
    let mut slug = String::new();
    for c in title.trim().to_lowercase().chars() {
        if c.is_ascii_alphanumeric() {
            slug.push(c);
        } else if !slug.is_empty() && !slug.ends_with('-') {
            slug.push('-');
        }
    }
    slug.trim_end_matches('-').to_string()
}

// Returns a list of error messages. An empty list means the form is valid.
pub fn validate(form: &PostForm, slug: &str, slug_taken: bool) -> Vec<String> {
    let mut errors = Vec::new();

    if form.title.trim().is_empty() {
        errors.push(String::from("The title field is required."));
    } else if form.title.chars().count() > 255 {
        errors.push(String::from(
            "The title field must not be greater than 255 characters.",
        ));
    }

    if !form.title.trim().is_empty() && slug.is_empty() {
        errors.push(String::from("The slug field is required."));
    } else if slug_taken {
        errors.push(String::from("The slug has already been taken."));
    }

    if form.content.trim().is_empty() {
        errors.push(String::from("The content field is required."));
    }

    if form.status != "draft" && form.status != "publish" {
        errors.push(String::from("The selected status is invalid."));
    }

    errors
}
```

Here is what each part does:

- **`PostForm`** holds the submitted fields. `#[derive(Deserialize)]` lets Axum's `Form` extractor fill it from the request body. The `Default` implementation gives an empty form with "draft" selected, which is what the create page shows first.
- **`slugify()`** lowercases the title, keeps ASCII letters and digits, and replaces every run of other characters with a single hyphen. "My First Post!" becomes `my-first-post`. Unlike `Str::slug()`, it does not transliterate accented letters; it drops them.
- **`validate()`** returns a list of error messages, and an empty list means the input is valid. The checks mirror the Laravel rules `required|max:255` for the title, `required|unique:posts,slug` for the slug, `required` for the content, and `in:draft,publish` for the status. The messages are copied from Laravel's default messages so the two applications behave the same. `chars().count()` counts characters instead of bytes, so a title with multi-byte characters is measured correctly.

Notice that `validate()` does not query the database. The caller checks whether the slug is taken and passes the answer in `slug_taken`, which keeps the function easy to test.

Save the file.

### Add the Create Template Struct

Open `src/templates.rs`, update the import, and add a struct for the create page:

```rust
use askama::Template;

use crate::models::{Post, PostForm};

// ... [IndexTemplate]

#[derive(Template)]
#[template(path = "posts/create.html")]
pub struct CreateTemplate {
    pub form: PostForm,
    pub errors: Vec<String>,
}
```

The template receives the form values and the list of errors. On the first visit both are empty. After a failed submission they carry the old input and the messages, which replaces Laravel's `old()` helper and the `$errors` bag.

Save the file.

### Create the Form Template

Create `templates/posts/create.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Post</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-2xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
        <div class="flex justify-between items-center mb-6">
            <h1 class="text-2xl font-bold text-gray-900">Create Post</h1>
            <a href="/posts" class="text-gray-600 hover:text-gray-900 underline text-sm transition">Back to Manage Posts</a>
        </div>

        {% if !errors.is_empty() %}
            <div class="bg-red-50 border border-red-200 text-red-600 px-4 py-3 rounded mb-6">
                <ul class="list-disc list-inside text-sm">
                    {% for error in errors %}
                        <li>{{ error }}</li>
                    {% endfor %}
                </ul>
            </div>
        {% endif %}

        <form action="/posts" method="POST" class="space-y-6">
            <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Title</label>
                <input type="text" id="title" name="title" value="{{ form.title }}" required
                    class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500 outline-none transition">
            </div>

            <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Content</label>
                <textarea name="content" rows="8" required
                    class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500 outline-none transition resize-y">{{ form.content }}</textarea>
            </div>

            <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Status</label>
                <select name="status" required
                    class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500 outline-none bg-white transition">
                    <option value="draft" {% if form.status == "draft" %}selected{% endif %}>Draft</option>
                    <option value="publish" {% if form.status == "publish" %}selected{% endif %}>Publish</option>
                </select>
            </div>

            <div class="pt-2 flex justify-end">
                <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2 px-6 rounded-md transition duration-200 shadow-sm">
                    Submit Post
                </button>
            </div>
        </form>
    </div>

    <div class="mt-8 mb-6 text-center text-sm text-gray-500">
        <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition" target="_blank">Tutorial CRUD Rust at qadrlabs.com</a>
    </div>
</body>
</html>
```

The structure is identical to `create.blade.php`:

- `{% if !errors.is_empty() %}` shows the red error box only when validation failed, replacing `@if($errors->any())`.
- `value="{{ form.title }}"` and the textarea content refill the form with the submitted values. Because Askama escapes output, a title containing quotes or `<script>` cannot break the HTML.
- `{% if form.status == "draft" %}selected{% endif %}` keeps the chosen status selected.
- There is no `@csrf` field. Axum does not include CSRF protection out of the box. See [Common Pitfalls](#common-pitfalls) for what that means for a real deployment.

Save the template.

### Add the Create and Store Handlers

Open `src/handlers.rs` and update the imports at the top of the file:

```rust
use askama::Template;
use axum::{
    Form,
    extract::{Query, State},
    http::StatusCode,
    response::{Html, IntoResponse, Redirect, Response},
};
use axum_extra::extract::cookie::{Cookie, CookieJar};
use serde::Deserialize;
use sqlx::MySqlPool;

use crate::error::AppError;
use crate::models::{Post, PostForm, slugify, validate};
use crate::templates::{CreateTemplate, IndexTemplate};
```

Then add the following functions below `index`:

```rust
// ... [index]

// GET /posts/create
pub async fn create() -> Result<Html<String>, AppError> {
    let template = CreateTemplate {
        form: PostForm::default(),
        errors: Vec::new(),
    };
    Ok(Html(template.render()?))
}

// POST /posts
pub async fn store(
    State(pool): State<MySqlPool>,
    jar: CookieJar,
    Form(form): Form<PostForm>,
) -> Result<Response, AppError> {
    let slug = slugify(&form.title);
    let slug_taken = slug_exists(&pool, &slug, 0).await?;

    let errors = validate(&form, &slug, slug_taken);
    if !errors.is_empty() {
        // Show the form again with the error list and the old input.
        let html = CreateTemplate { form, errors }.render()?;
        return Ok((StatusCode::UNPROCESSABLE_ENTITY, Html(html)).into_response());
    }

    sqlx::query("INSERT INTO posts (title, slug, content, status) VALUES (?, ?, ?, ?)")
        .bind(form.title.trim())
        .bind(&slug)
        .bind(form.content.trim())
        .bind(&form.status)
        .execute(&pool)
        .await?;

    let jar = jar.add(flash_cookie("created"));
    Ok((jar, Redirect::to("/posts")).into_response())
}

// Is the slug already used by another post? `ignore_id` skips one post (used when updating).
async fn slug_exists(pool: &MySqlPool, slug: &str, ignore_id: u64) -> Result<bool, AppError> {
    let count: i64 = sqlx::query_scalar("SELECT COUNT(*) FROM posts WHERE slug = ? AND id <> ?")
        .bind(slug)
        .bind(ignore_id)
        .fetch_one(pool)
        .await?;
    Ok(count > 0)
}

// A short-lived cookie that carries the success message to the next page.
fn flash_cookie(value: &'static str) -> Cookie<'static> {
    Cookie::build(("flash", value))
        .path("/")
        .http_only(true)
        .build()
}
```

The `store` handler follows the same order as the Laravel `store()` method:

1. **Generate the slug.** `slugify(&form.title)` creates the slug before validation, just like `$request->merge(['slug' => Str::slug(...)])`.
2. **Check uniqueness.** `slug_exists` counts posts with the same slug. The `ignore_id` parameter is `0` here because no post has id 0. In Step 7 we will pass the current post id instead.
3. **Validate.** If there are errors, the handler renders the create form again with the old input and returns status `422 Unprocessable Entity`. Laravel redirects back to the form instead, but the visible result is the same.
4. **Insert.** The `INSERT` statement names every column it writes. `trim()` removes surrounding spaces, which Laravel's `TrimStrings` middleware does for you.
5. **Redirect with a flash message.** `flash_cookie("created")` builds an `HttpOnly` cookie for the whole site, and `Redirect::to("/posts")` sends the browser back to the listing page, where `index` reads and removes the cookie.

The handler returns `Response` instead of `Html<String>` because it can produce two different kinds of responses: an HTML page or a redirect. `.into_response()` converts both into the same type.

Save the file.

### Register the Routes

Open `src/main.rs` and update the routes:

```rust
    let app = Router::new()
        .route("/", get(|| async { Redirect::to("/posts") }))
        .route("/posts", get(handlers::index).post(handlers::store))
        .route("/posts/create", get(handlers::create))
        .with_state(pool);
```

`get(handlers::index).post(handlers::store)` registers two methods on the same path, the same pair that `Route::resource()` creates for `posts.index` and `posts.store`.

Save the file and restart the server with `cargo run`. Open `http://127.0.0.1:8000/posts/create`, fill in the form, and click **Submit Post**. You should be redirected to the listing page with the green "Post created successfully." message.

## Step 6: Build the View Post Detail Feature {#step-6-build-view-post-detail}

Next, let's add the detail page. In Laravel, route model binding finds the post and returns a 404 when it does not exist. We will write that behaviour as a small helper function.

### Add the Show Template Struct

Open `src/templates.rs` and add:

```rust
#[derive(Template)]
#[template(path = "posts/show.html")]
pub struct ShowTemplate {
    pub post: Post,
}
```

Save the file.

### Create the Show Template

Create `templates/posts/show.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>View Post - {{ post.title }}</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-3xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md mt-6">
        <div class="flex justify-between items-start mb-6 pb-6 border-b border-gray-200">
            <div>
                <h1 class="text-3xl font-bold text-gray-900 mb-2">{{ post.title }}</h1>
                <div class="flex items-center space-x-4 text-sm text-gray-500">
                    <span class="flex items-center">
                        <svg class="h-4 w-4 mr-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13.828 10.172a4 4 0 00-5.656 0l-4 4a4 4 0 105.656 5.656l1.102-1.101m-.758-4.899a4 4 0 005.656 0l4-4a4 4 0 00-5.656-5.656l-1.1 1.1" />
                        </svg>
                        {{ post.slug }}
                    </span>
                    <span class="px-2 py-0.5 inline-flex text-xs leading-5 font-semibold rounded-full {% if post.status == "publish" %}bg-green-100 text-green-800{% else %}bg-gray-100 text-gray-800{% endif %}">
                        {{ post.status_label() }}
                    </span>
                </div>
            </div>
            <div class="flex flex-col sm:flex-row space-y-2 sm:space-y-0 sm:space-x-3 items-end sm:items-center">
                <a href="/posts" class="text-sm font-medium text-gray-600 hover:text-gray-900 bg-gray-100 hover:bg-gray-200 px-4 py-2 rounded-md transition shadow-sm border border-gray-200">Back</a>
                <a href="/posts/{{ post.id }}/edit" class="text-sm font-medium text-white bg-indigo-600 hover:bg-indigo-700 px-4 py-2 rounded-md shadow-sm transition">Edit Post</a>
            </div>
        </div>

        <div class="prose max-w-none text-gray-800 leading-relaxed whitespace-pre-wrap text-[17px]">{{ post.content }}</div>

        <div class="mt-10 pt-6 border-t border-gray-100 flex flex-col sm:flex-row sm:justify-between text-sm text-gray-500">
            <span>Posted: {{ post.created_at.format("%b %d, %Y %H:%M UTC") }}</span>
            {% if post.updated_at != post.created_at %}
                <span>Updated: {{ post.updated_at.format("%b %d, %Y %H:%M UTC") }}</span>
            {% endif %}
        </div>
    </div>
    <div class="mt-8 mb-6 text-center text-sm text-gray-500">
        <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition" target="_blank">Tutorial CRUD Rust at qadrlabs.com</a>
    </div>
</body>
</html>
```

This view displays the title, slug, status badge, content, and timestamps, just like `show.blade.php`. Two lines are different:

- `{{ post.created_at.format("%b %d, %Y %H:%M UTC") }}` calls chrono's `format` method directly inside the template. Askama templates can call methods on any field. The result looks like "Nov 30, 2026 15:22 UTC".
- The content is placed on the same line as its `<div>`. Because the div uses `whitespace-pre-wrap`, any spaces or line breaks before the content would be displayed too.

The times are shown in UTC because SQLx sets the MySQL session time zone to UTC when it connects, so `TIMESTAMP` values arrive in UTC.

Save the template.

### Add the Show Handler

Open `src/handlers.rs`, add `Path` to the `extract` import and `ShowTemplate` to the templates import:

```rust
    extract::{Path, Query, State},
```

```rust
use crate::templates::{CreateTemplate, IndexTemplate, ShowTemplate};
```

Then add the `show` handler and the `find_post` helper:

```rust
// GET /posts/{id}
pub async fn show(
    State(pool): State<MySqlPool>,
    Path(id): Path<u64>,
) -> Result<Html<String>, AppError> {
    let post = find_post(&pool, id).await?;
    Ok(Html(ShowTemplate { post }.render()?))
}

// Load one post or fail with 404, like route model binding in Laravel.
async fn find_post(pool: &MySqlPool, id: u64) -> Result<Post, AppError> {
    sqlx::query_as("SELECT * FROM posts WHERE id = ?")
        .bind(id)
        .fetch_optional(pool)
        .await?
        .ok_or(AppError::NotFound)
}
```

`Path(id): Path<u64>` reads the `{id}` part of the URL and parses it as a number. `find_post` uses `fetch_optional`, which returns `Ok(None)` when no row matches, and `.ok_or(AppError::NotFound)` turns that `None` into our 404 error. This is the Rust version of route model binding: a handler that calls `find_post` either gets a real `Post` or stops with a 404. If the id is not a number at all, as in `/posts/abc`, Axum rejects the request with `400 Bad Request` before the handler runs.

Save the file.

### Register the Route

Open `src/main.rs` and add the route below `/posts/create`:

```rust
        .route("/posts/create", get(handlers::create))
        .route("/posts/{id}", get(handlers::show))
```

Axum 0.8 writes path parameters as `{id}`. The order of the two lines does not matter, because Axum always prefers the static segment `create` over the `{id}` parameter.

Save the file and restart the server. Click **View** on a post in the listing page to open its detail page.

## Step 7: Build the Update Post Feature {#step-7-build-update-post}

Now let's add editing. The edit form reuses most of the create form, and the update handler reuses the validation from Step 5 with one important difference in the slug check.

### Add the Edit Template Struct

Open `src/templates.rs` and add:

```rust
#[derive(Template)]
#[template(path = "posts/edit.html")]
pub struct EditTemplate {
    pub id: u64,
    pub form: PostForm,
    pub errors: Vec<String>,
}
```

The extra `id` field is needed for the form action URL, because `PostForm` only contains the editable fields.

Save the file.

### Create the Edit Template

Create `templates/posts/edit.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edit Post - {{ form.title }}</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans p-6">
    <div class="max-w-2xl mx-auto bg-white p-6 md:p-8 rounded-lg shadow-md">
        <div class="flex justify-between items-center mb-6">
            <h1 class="text-2xl font-bold text-gray-900">Edit Post</h1>
            <a href="/posts" class="text-gray-600 hover:text-gray-900 underline text-sm transition">Back to Manage Posts</a>
        </div>

        {% if !errors.is_empty() %}
            <div class="bg-red-50 border border-red-200 text-red-600 px-4 py-3 rounded mb-6">
                <ul class="list-disc list-inside text-sm">
                    {% for error in errors %}
                        <li>{{ error }}</li>
                    {% endfor %}
                </ul>
            </div>
        {% endif %}

        <form action="/posts/{{ id }}/update" method="POST" class="space-y-6">
            <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Title</label>
                <input type="text" id="title" name="title" value="{{ form.title }}" required
                    class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500 outline-none transition">
            </div>

            <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Content</label>
                <textarea name="content" rows="8" required
                    class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500 outline-none transition resize-y">{{ form.content }}</textarea>
            </div>

            <div>
                <label class="block text-sm font-medium text-gray-700 mb-1">Status</label>
                <select name="status" required
                    class="w-full px-4 py-2 border border-gray-300 rounded-md focus:ring-blue-500 focus:border-blue-500 outline-none bg-white transition">
                    <option value="draft" {% if form.status == "draft" %}selected{% endif %}>Draft</option>
                    <option value="publish" {% if form.status == "publish" %}selected{% endif %}>Publish</option>
                </select>
            </div>

            <div class="pt-2 flex justify-end">
                <button type="submit" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold py-2 px-6 rounded-md transition duration-200 shadow-sm">
                    Update Post
                </button>
            </div>
        </form>
    </div>

    <div class="mt-8 mb-6 text-center text-sm text-gray-500">
        <a href="https://qadrlabs.com" class="text-blue-600 hover:text-blue-800 hover:underline transition" target="_blank">Tutorial CRUD Rust at qadrlabs.com</a>
    </div>
</body>
</html>
```

This template is the create form with a different title, button, and action. The form posts to `/posts/{{ id }}/update`. In Laravel the edit form uses `@method('PUT')` so that a POST request is treated as PUT. HTML forms can only send GET and POST, so this tutorial uses explicit POST routes for update and delete instead of faking the method.

Save the template.

### Add the Edit and Update Handlers

Open `src/handlers.rs` and add `EditTemplate` to the templates import:

```rust
use crate::templates::{CreateTemplate, EditTemplate, IndexTemplate, ShowTemplate};
```

Then add the two handlers below `show`:

```rust
// GET /posts/{id}/edit
pub async fn edit(
    State(pool): State<MySqlPool>,
    Path(id): Path<u64>,
) -> Result<Html<String>, AppError> {
    let post = find_post(&pool, id).await?;
    let template = EditTemplate {
        id: post.id,
        // Pre-fill the form with the values from the database.
        form: PostForm {
            title: post.title,
            content: post.content,
            status: post.status,
        },
        errors: Vec::new(),
    };
    Ok(Html(template.render()?))
}

// POST /posts/{id}/update
pub async fn update(
    State(pool): State<MySqlPool>,
    Path(id): Path<u64>,
    jar: CookieJar,
    Form(form): Form<PostForm>,
) -> Result<Response, AppError> {
    let post = find_post(&pool, id).await?;

    let slug = slugify(&form.title);
    // Ignore this post itself when checking for a duplicate slug.
    let slug_taken = slug_exists(&pool, &slug, post.id).await?;

    let errors = validate(&form, &slug, slug_taken);
    if !errors.is_empty() {
        let html = EditTemplate {
            id: post.id,
            form,
            errors,
        }
        .render()?;
        return Ok((StatusCode::UNPROCESSABLE_ENTITY, Html(html)).into_response());
    }

    sqlx::query("UPDATE posts SET title = ?, slug = ?, content = ?, status = ? WHERE id = ?")
        .bind(form.title.trim())
        .bind(&slug)
        .bind(form.content.trim())
        .bind(&form.status)
        .bind(post.id)
        .execute(&pool)
        .await?;

    let jar = jar.add(flash_cookie("updated"));
    Ok((jar, Redirect::to("/posts")).into_response())
}
```

The `edit` handler loads the post and copies its values into a `PostForm`, so the form opens pre-filled. This is what `old('title', $post->title)` does in Blade: on the first visit the values come from the database, and after a failed submission they come from the submitted form.

The `update` handler mirrors `store` with one difference: `slug_exists(&pool, &slug, post.id)` ignores the current post when looking for duplicates. This is the same idea as the Laravel rule `unique:posts,slug,' . $post->id`. Without it, saving a post without changing its title would fail with "The slug has already been taken." because the post would collide with itself. The handler calls `find_post` first, so updating a post that does not exist returns a 404.

We do not set `updated_at` in the `UPDATE` statement. The `ON UPDATE CURRENT_TIMESTAMP` clause from the migration refreshes it automatically.

Save the file.

### Register the Routes

Open `src/main.rs`. The update route uses `post`, so import it next to `get`:

```rust
use axum::{
    Router,
    response::Redirect,
    routing::{get, post},
};
```

Then add the two routes:

```rust
        .route("/posts/{id}", get(handlers::show))
        .route("/posts/{id}/edit", get(handlers::edit))
        .route("/posts/{id}/update", post(handlers::update))
```

Save the file and restart the server. Click **Edit** on a post, change the content, and click **Update Post**.

## Step 8: Build the Delete Post Feature {#step-8-build-delete-post}

The last CRUD operation is deleting a post. The delete button in the index template already posts to `/posts/{id}/delete` and shows a JavaScript `confirm()` dialog first, so only the handler and the route are missing.

### Add the Destroy Handler

Open `src/handlers.rs` and add the `destroy` handler below `update`:

```rust
// POST /posts/{id}/delete
pub async fn destroy(
    State(pool): State<MySqlPool>,
    Path(id): Path<u64>,
    jar: CookieJar,
) -> Result<Response, AppError> {
    let post = find_post(&pool, id).await?;

    sqlx::query("DELETE FROM posts WHERE id = ?")
        .bind(post.id)
        .execute(&pool)
        .await?;

    let jar = jar.add(flash_cookie("deleted"));
    Ok((jar, Redirect::to("/posts")).into_response())
}
```

The handler loads the post first so that deleting a missing post returns a 404, runs the `DELETE` statement, and redirects to the listing page with the "deleted" flash message.

Save the file.

### Register the Route

Open `src/main.rs` and add the last route. The complete `main.rs` now looks like this:

```rust
mod error;
mod handlers;
mod models;
mod templates;

use axum::{
    Router,
    response::Redirect,
    routing::{get, post},
};
use sqlx::mysql::MySqlPoolOptions;

#[tokio::main]
async fn main() {
    // Read DATABASE_URL from the .env file.
    dotenvy::dotenv().ok();
    let database_url = std::env::var("DATABASE_URL").expect("DATABASE_URL must be set");

    // A pool keeps a few MySQL connections open and shares them between requests.
    let pool = MySqlPoolOptions::new()
        .max_connections(5)
        .connect(&database_url)
        .await
        .expect("failed to connect to MySQL");

    let app = Router::new()
        .route("/", get(|| async { Redirect::to("/posts") }))
        .route("/posts", get(handlers::index).post(handlers::store))
        .route("/posts/create", get(handlers::create))
        .route("/posts/{id}", get(handlers::show))
        .route("/posts/{id}/edit", get(handlers::edit))
        .route("/posts/{id}/update", post(handlers::update))
        .route("/posts/{id}/delete", post(handlers::destroy))
        .with_state(pool);

    let listener = tokio::net::TcpListener::bind("127.0.0.1:8000")
        .await
        .expect("port 8000 is already in use");
    println!("Server running on http://127.0.0.1:8000");
    axum::serve(listener, app).await.expect("server error");
}
```

Compare this list with the routes that `Route::resource('posts', PostController::class)` registers. All seven actions are here: `index`, `create`, `store`, `show`, `edit`, `update`, and `destroy`. The only differences are that each route is written out and that update and delete use POST.

Save the file and run `cargo build`. The build now finishes without any warnings: the `dead_code` warnings from Step 4 are gone, because every field and variant is used somewhere.

## Step 9: Try It Out {#step-9-try-it-out}

With all CRUD operations in place, start the server:

```bash
cargo run
```

```
Server running on http://127.0.0.1:8000
```

Open `http://127.0.0.1:8000` in your browser. The root URL redirects to `/posts`, where you should see the empty post table and the **Create New Post** button. The scenarios below use the browser first and then `curl` to show exactly what the server returns. Run the `curl` commands in a second terminal while the server is running.

### Test Creating a Post

Click **Create New Post**, fill in a title, content, and status, then click **Submit Post**. You are redirected to the listing page with a green success message, and the new post appears in the table with its generated slug.

The same request with `curl` shows the redirect and the flash cookie:

```bash
curl -si -X POST http://127.0.0.1:8000/posts -d "title=Hello Rust&content=My first post written with Axum.&status=publish"
```

```
HTTP/1.1 303 See Other
location: /posts
set-cookie: flash=created; HttpOnly; Path=/
content-length: 0
date: Mon, 30 Nov 2026 15:25:59 GMT
```

`303 See Other` tells the browser to load `/posts` with a GET request, and `set-cookie: flash=created` carries the success message to that page.

### Test Validation

Submit the form with an empty title and content. The form comes back with a red box listing the errors. To see the messages without a browser, send an empty title and content together with an invalid status:

```bash
curl -s -X POST http://127.0.0.1:8000/posts -d "title=&content=&status=archived" | grep "<li>"
```

```
                        <li>The title field is required.</li>
                        <li>The content field is required.</li>
                        <li>The selected status is invalid.</li>
```

Now try a title that produces the same slug as an existing post. "Hello, Rust!" becomes `hello-rust`, which already exists:

```bash
curl -s -X POST http://127.0.0.1:8000/posts -d "title=Hello, Rust!&content=Same slug.&status=draft" | grep "<li>"
```

```
                        <li>The slug has already been taken.</li>
```

In the browser, the title and content fields keep what you typed, so you only need to fix the title.

### Test Viewing a Post

Click **View** on a post. The detail page shows the title, slug, status badge, content, and the "Posted" time in UTC. Now request a post that does not exist:

```bash
curl -si http://127.0.0.1:8000/posts/99
```

```
HTTP/1.1 404 Not Found
content-type: text/plain; charset=utf-8
content-length: 20
date: Mon, 30 Nov 2026 15:25:59 GMT

404 | Post not found
```

`find_post` returned `AppError::NotFound`, and its `IntoResponse` implementation produced the 404.

### Test Editing a Post

Click **Edit** on a post. The form is pre-filled with the current values and the correct status is selected. Change only the content and keep the title, then click **Update Post**. The update succeeds because the slug check ignores the post itself:

```bash
curl -si -X POST http://127.0.0.1:8000/posts/1/update -d "title=Hello Rust&content=Edited without changing the title.&status=draft"
```

```
HTTP/1.1 303 See Other
location: /posts
set-cookie: flash=updated; HttpOnly; Path=/
content-length: 0
date: Mon, 30 Nov 2026 15:25:59 GMT
```

Open the post again. An "Updated" time now appears next to "Posted", because MySQL refreshed `updated_at`.

### Test Deleting a Post

Click **Delete** on a post. The browser asks "Are you sure you want to delete this post?". Click **OK**, and the post disappears with a "Post deleted successfully." message. With `curl` there is no dialog, so the request deletes immediately:

```bash
curl -si -X POST http://127.0.0.1:8000/posts/1/delete
```

```
HTTP/1.1 303 See Other
location: /posts
set-cookie: flash=deleted; HttpOnly; Path=/
content-length: 0
date: Mon, 30 Nov 2026 15:25:59 GMT
```

### Test Pagination

Create at least 11 posts. The first page shows posts 1 to 10 with a **Next** link and "Showing 1 to 10 of 11 results". Page 2 continues the numbering at 11 instead of starting again at 1, and shows a **Previous** link.

## Laravel vs Rust: How the Pieces Map {#laravel-vs-rust}

Both applications do the same job, but each piece of Laravel's toolbox has a different counterpart in Rust. This table summarises what replaced what:

| Laravel 13 | Rust version | Notes |
| --- | --- | --- |
| `composer create-project` | `cargo new` + `cargo add` | Each feature is a separate crate. |
| `.env` with `DB_*` keys | `.env` with `DATABASE_URL` | Loaded by `dotenvy`. |
| `php artisan make:model -m` / `migrate` | `sqlx migrate add -r` / `sqlx migrate run` | Migrations are plain SQL files. |
| Eloquent model + `#[Fillable]` | Struct with `#[derive(sqlx::FromRow)]` | Columns are listed explicitly in every query. |
| `Post::latest()->paginate(10)` | `COUNT(*)` + `LIMIT ? OFFSET ?` | Pagination is written by hand. |
| `Route::resource()` | `Router::new().route(...)` | Seven routes written out; update and delete use POST. |
| Controller methods | `async fn` handlers with extractors | `State`, `Path`, `Query`, `Form`, `CookieJar`. |
| Route model binding | `find_post()` returning `AppError::NotFound` | A missing post becomes a 404. |
| `$request->validate()` | `validate()` returning `Vec<String>` | Same rules and messages, written as code. |
| Blade views | Askama templates | Both escape output; Askama checks templates at compile time. |
| Session flash message | Short-lived `flash` cookie | Read once, then removed. |
| `php artisan serve` | `cargo run` | Restart after each change. |

The Rust version needs more code, mostly because Laravel provides pagination, validation, sessions, and CSRF protection out of the box. In exchange, the compiler checks a lot more: a misspelled template variable, a missing struct field, or a wrong column type in `FromRow` is caught before the server starts or reported as a clear error, and the final program is a single binary that does not need PHP installed on the server.

## Common Pitfalls {#common-pitfalls}

A few problems are easy to run into when porting a PHP application to Rust. These are the ones this project touches.

### TIMESTAMP Columns Need `DateTime<Utc>`

If the `Post` struct uses `chrono::NaiveDateTime` for `created_at`, the project compiles but the listing page fails with a 500 error, and the terminal shows:

```
database error: error occurred while decoding column "created_at": mismatched types; Rust type `chrono::naive::datetime::NaiveDateTime` (as SQL type `DATETIME`) is not compatible with SQL type `TIMESTAMP`
```

SQLx checks the column type when it decodes each row. `NaiveDateTime` matches `DATETIME`, while `TIMESTAMP` needs `DateTime<Utc>`[^6]. Either keep `DateTime<Utc>` in the struct, as this tutorial does, or change the columns to `DATETIME` in the migration.

### No CSRF Protection Out of the Box

Laravel rejects any POST form without a valid `@csrf` token. Axum has no built-in CSRF protection, so the forms in this tutorial accept a POST from any origin. That is acceptable for a local learning project, but a public application needs protection before it goes live, for example a CSRF token middleware or `SameSite` cookies combined with authentication. Add it together with login, because both depend on sessions.

### Restart the Server After Changes

`php artisan serve` picks up code changes on the next request. A Rust server is a compiled program, so changes only take effect after `cargo run` builds it again. Tools such as `cargo-watch` can rebuild automatically, but restarting by hand keeps the setup simple while learning.

## Conclusion {#conclusion}

In this tutorial, we rebuilt the Laravel 13 blog in Rust with the same features and the same look. We created the project with Cargo, wrote the `posts` table as a SQLx migration, mapped rows to a `Post` struct, and implemented the seven CRUD actions as Axum handlers rendered by Askama templates.

Here are the key takeaways:

- **Rust can build ordinary web applications.** Axum, SQLx, and Askama together cover routing, database access, and HTML templates, which is everything a CRUD application needs.
- **Laravel's conveniences become explicit code.** Pagination, validation, flash messages, and route model binding each became a few lines of plain Rust that you can read from top to bottom.
- **`FromRow` structs replace Eloquent models.** Every query names its columns, and a mismatched type is reported as a clear error instead of being converted silently.
- **`Result` and `IntoResponse` replace exceptions.** The `?` operator passes errors up to `AppError`, and one `IntoResponse` implementation decides which errors become a 404 and which become a 500.
- **Askama checks templates at compile time.** A typo in a template variable stops the build instead of breaking a page in production, and output is escaped by default just like Blade.
- **The slug check must ignore the current post on update.** Passing the post id to `slug_exists` is the Rust version of `unique:posts,slug,{id}` and prevents a post from colliding with itself.

If you want to go deeper, the [Learn Rust Web Development with MySQL](https://qadrlabs.com/course/learn-rust-web-development-with-mysql) course builds a larger to-do application with the same stack and adds categories, a shared layout, structured error pages, and automated tests with `#[sqlx::test]`. If Rust itself is still new, start with [Learn Rust for Beginners](https://qadrlabs.com/course/learn-rust-for-beginners).

## References {#references}

[^1]: axum - Rust @ [https://docs.rs/axum/0.8.9/axum/](https://docs.rs/axum/0.8.9/axum/)
[^2]: sqlx - Rust @ [https://docs.rs/sqlx/0.9.0/sqlx/](https://docs.rs/sqlx/0.9.0/sqlx/)
[^3]: Introduction - Askama @ [https://askama.readthedocs.io/en/stable/](https://askama.readthedocs.io/en/stable/)
[^4]: CookieJar in axum_extra::extract::cookie - Rust @ [https://docs.rs/axum-extra/0.12.6/axum_extra/extract/cookie/struct.CookieJar.html](https://docs.rs/axum-extra/0.12.6/axum_extra/extract/cookie/struct.CookieJar.html)
[^5]: sqlx/sqlx-cli/README.md @ [https://github.com/transact-rs/sqlx/blob/main/sqlx-cli/README.md](https://github.com/transact-rs/sqlx/blob/main/sqlx-cli/README.md)
[^6]: sqlx::mysql::types - Rust @ [https://docs.rs/sqlx/0.9.0/sqlx/mysql/types/index.html](https://docs.rs/sqlx/0.9.0/sqlx/mysql/types/index.html)
