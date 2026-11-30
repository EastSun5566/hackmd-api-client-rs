# HackMD Rust API Client

[![crates.io](https://img.shields.io/crates/v/hackmd-api-client-rs.svg?style=for-the-badge)](https://crates.io/crates/hackmd-api-client-rs)
[![docs](https://img.shields.io/docsrs/hackmd-api-client-rs?style=for-the-badge)](https://docs.rs/hackmd-api-client-rs)

> 🦀📝 A Rust client library for the [HackMD API](https://hackmd.io/@docs/HackMD_API_Book).

You can sign up for an account at [hackmd.io](https://hackmd.io/), and then create access tokens by following the [developer portal](https://hackmd.io/@hackmd-api/developer-portal).

## Features

- ✅ Generated from HackMD's [OpenAPI spec](https://api.hackmd.io/v1/docs/swagger.json): all 62 v1 operations (profile, notes, folders, teams, trash, versions, comments, webhooks, image upload)
- ✅ Async/await support with `tokio`
- ✅ Retry mechanism with exponential backoff
- ✅ Comprehensive error handling & Type-safe request/response
- ✅ Low-level generated client available as an escape hatch (`client.raw()`)

## Installation

```bash
cargo add hackmd-api-client-rs
```

Set `HACKMD_ACCESS_TOKEN` before running the examples or your own binaries:

```bash
export HACKMD_ACCESS_TOKEN=<YOUR_ACCESS_TOKEN>
```

## Quick Start

```rust
use hackmd_api_client_rs::{ApiClient, CreateNoteOptions};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let access_token = std::env::var("HACKMD_ACCESS_TOKEN")?;
    let client = ApiClient::new(&access_token)?;

    let user = client.get_me().await?;
    println!("User: {} ({})", user.name, user.email.unwrap_or_default());

    let note = client
        .create_note(&CreateNoteOptions {
            title: Some("My First Note".to_string()),
            content: Some("# Hello World\n\nThis is my first note!".to_string()),
            tags: Some(vec!["rust".to_string()]),
            ..Default::default()
        })
        .await?
        .into_note();

    println!("Created note: {} (ID: {})", note.title, note.id);

    Ok(())
}
```

## Configuration

You can customize the client behavior with `ApiClientOptions`:

```rust
use hackmd_api_client_rs::{ApiClient, ApiClientOptions, RetryOptions};
use std::time::Duration;

let options = ApiClientOptions {
    wrap_response_errors: true,
    timeout: Some(Duration::from_secs(30)),
    retry_options: Some(RetryOptions {
        max_retries: 3,
        base_delay: Duration::from_millis(100),
    }),
};

let access_token = std::env::var("HACKMD_ACCESS_TOKEN")?;
let client = ApiClient::with_options(&access_token, None, Some(options))?;
```

- `wrap_response_errors`: when `true`, the client converts non-2xx responses into
    custom `ApiError` variants such as `TooManyRequests` and `InternalServer`.
- `timeout`: applies a per-request timeout to the underlying `reqwest` client.
- `retry_options`: retries connection/time-out failures plus HTTP `429` and `5xx`
    responses using exponential backoff.

Use `with_base_url()` when targeting a self-hosted HackMD deployment. A trailing slash is optional:

```rust
let access_token = std::env::var("HACKMD_ACCESS_TOKEN")?;
let client = ApiClient::with_base_url(&access_token, "https://your-hackmd.example/api/v1")?;
```

## API Methods

Path parameters are validated (empty values return `ApiError::MissingRequiredArgument`
without sending a request) and percent-encoded.

### User

- `get_me()` - Get current user information
- `get_history(limit)` - Get user's note history (`limit` is `Option<u32>`)

### Notes

- `get_note_list()` - Get user's notes
- `get_note(note_id)` - Get a specific note
- `create_note(options)` - Create a new note
- `create_note_content(content)` - Create a new note by sending a Markdown string as the request body
- `update_note(note_id, options)` - Update a note
- `update_note_content(note_id, content)` - Update note content only
- `delete_note(note_id)` - Delete a note
- `upload_note_image(note_id, image_bytes, file_name, mime_type)` - Upload an image for a note

`create_note` / `create_team_note` return a `CreateNoteResult`. HackMD answers
`207 Multi-Status` when the note was created but some options (such as the
permalink) could not be applied:

```rust
let result = client.create_note(&options).await?;
if let Some(reason) = result.partial_error() {
    eprintln!("created with warnings: {reason}");
}
let note = result.into_note();
```

### Folders

- `get_folders()` - Get the current user's folders
- `create_folder(options)` - Create a folder in the current user's workspace
- `get_folder(folder_id)` - Get a specific folder
- `update_folder(folder_id, options)` - Update a folder
- `delete_folder(folder_id)` - Delete a folder
- `get_folder_order()` - Get personal folder ordering for the current workspace
- `update_folder_order(options)` - Replace personal folder ordering for the current workspace
- `add_notes_to_folder(folder_id, body)` - Move notes into a folder

### Teams

- `get_teams()` - Get user's teams
- `get_team_notes(team_path)` - Get team's notes
- `get_team_note(team_path, note_id)` - Get a specific team note
- `create_team_note(team_path, options)` - Create a team note
- `create_team_note_content(team_path, content)` - Create a team note by sending a Markdown string as the request body
- `update_team_note(team_path, note_id, options)` - Update a team note
- `update_team_note_content(team_path, note_id, content)` - Update team note content
- `delete_team_note(team_path, note_id)` - Delete a team note
- `get_team_folders(team_path)` - Get folders in a team workspace
- `create_team_folder(team_path, options)` - Create a folder in a team workspace
- `get_team_folder(team_path, folder_id)` - Get a specific team folder
- `update_team_folder(team_path, folder_id, options)` - Update a team folder
- `delete_team_folder(team_path, folder_id)` - Delete a team folder
- `get_team_folder_order(team_path)` - Get personal folder ordering for a team workspace
- `update_team_folder_order(team_path, options)` - Replace personal folder ordering for a team workspace
- `add_notes_to_team_folder(team_path, folder_id, body)` - Move notes into a team folder
- `list_team_trash(team_path)` - List notes in a team's trash (team admins only)

### Trash

- `list_trash()` - List notes in the trash
- `get_trash_note(note_id)` - Get a trashed note with its content
- `restore_note(note_id)` - Restore a note
- `batch_restore(body)` - Restore several notes

### Versions

- `list_versions(note_id, options)` - List versions (`ListVersionsOptions` for filters and paging)
- `create_version(note_id, body)` - Create a named version from live content or a saved version
- `update_version(note_id, body)` - Update a named version's metadata
- `compare_versions(note_id, base, target)` - Diff two versions (`note_content` or `version:{id}`)
- `get_version(note_id, version_id)` - Get a version

### Comments

- `list_note_comments(note_id, options)` - List comments (`ListNoteCommentsOptions`)
- `get_note_comment(note_id, comment_id)` - Get one comment or reply
- `resolve_note_comment(note_id, comment_id)` / `unresolve_note_comment(note_id, comment_id)`

### Webhooks

Each method has a team variant taking `team_path` first (`list_team_webhooks`, `create_team_webhook`, ...).

- `list_webhooks()` / `create_webhook(body)` / `get_webhook(hook_id)` / `update_webhook(hook_id, body)` / `delete_webhook(hook_id)`
- `ping_webhook(hook_id)` - Send a test delivery
- `list_webhook_deliveries(hook_id, page)` / `get_webhook_delivery(hook_id, delivery_id)`
- `export_webhook_deliveries(hook_id)` - All deliveries as newline-delimited JSON (`String`)

### Low-level client

`client.raw()` returns the generated client. It shares authentication, base URL
and timeout, but not retries or error mapping, and exposes every parameter in
the spec:

```rust
let teams = client.raw().list_teams().await?.into_inner();
```

## Error Handling

The client provides comprehensive error handling with custom error types:

```rust
use hackmd_api_client_rs::error::ApiError;

match client.get_me().await {
    Ok(user) => println!("User: {}", user.name),
    Err(ApiError::TooManyRequests(err)) => {
        println!(
            "Rate limited: {}/{} requests remaining",
            err.user_remaining, err.user_limit
        );
    }
    Err(ApiError::InternalServer(err)) => {
        println!("Server error: {}", err.message);
    }
    Err(err) => println!("Other error: {}", err),
}
```

## Examples

The examples read `HACKMD_ACCESS_TOKEN` from the environment. A `.env.example` template is included if you prefer to keep a local placeholder file.

Run the basic usage example:

```bash
cargo run --example basic_usage
```

Advanced usage example:

```bash
cargo run --example advanced_usage
```

## Types

Request and response types are generated from the OpenAPI spec and re-exported
at the crate root (and under `hackmd_api_client_rs::raw::types`). Field names
follow the spec in `snake_case`; nullable fields are `Option`s. A few notes:

- Timestamps are `Timestamp`, which dereferences to `chrono::DateTime<Utc>`.
- `UpdateNoteOptions` and `UpdateFolderOptions` are handwritten so that clearing
  a field is possible: `None` leaves it unchanged, `Some(None)` sends `null`,
  `Some(Some(value))` sets it.
- `Folder`, `FolderOrder`, `NoteFeatures` and `UpdateFolderOrderOptions` remain as
  aliases of `ApiFolder`, `ApiFolderOrder`, `ApiNoteFeatures` and `UpdateFolderOrderBody`.
- Unknown response fields are ignored, so new server fields do not break deserialization.

## Migrating from 0.3

- `SingleNote` is flat: `note.note.title` → `note.title`.
- `create_note*` / `create_team_note*` return `CreateNoteResult`; call `.into_note()`
  (or `.note()`) to get the `SingleNote`.
- `UpdateNoteOptions::description` and `parent_folder_id` are `Option<Option<String>>`.
- `NoteFeatures` is now the typed `ApiNoteFeatures` struct instead of a map.
- Timestamp fields are `Timestamp` (use `*ts` or `ts.into_inner()` for `DateTime<Utc>`).
- Nullable fields follow the spec, e.g. `Team::owner_id` is `Option<String>`.
- `reqwest` is 0.13 (relevant if you match on `ApiError::Reqwest`); MSRV is Rust 1.88.

## Development

The generated code lives in `src/generated/` and is committed. To update it:

```bash
just spec-pull   # download the latest spec into spec/hackmd-openapi.json
just codegen     # regenerate src/generated/mod.rs
```

Codegen uses [progenitor](https://github.com/oxidecomputer/progenitor) from the
`xtask` crate. Before generating, `xtask/src/patches.rs` adjusts the spec for
things progenitor cannot express (multiple error schemas, `207` responses,
`multipart` uploads, nullable-vs-absent fields). Each patch fails loudly if the
spec no longer matches it. CI regenerates the code and fails if it differs from
what is committed.

## Release

```bash
just preview X.Y.Z
just prep X.Y.Z
just commit X.Y.Z
just push
```
