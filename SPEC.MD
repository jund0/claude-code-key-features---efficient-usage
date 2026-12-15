# Note Taking Web Application: Technical Specification

- **Document Version:** 1.0
- **Status:** Initial Technical Specification
- **Technology:** Next.js, Bun, TypeScript, Tailwind CSS, Better Auth, TipTap, SQLite

---

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to define the technical and functional requirements for developing a web-based note-taking application.

The application will allow authenticated users to create, view, edit, search, manage, and delete personal notes through a rich text editor. Users will also be able to share individual notes publicly through unique URLs, allowing anyone with the URL to view the note without authentication.

This document serves as the technical foundation for application development and establishes the initial architecture, database design, API contracts, security requirements, and implementation strategy.

### 1.2 Project Objectives

The primary objectives are:

- Provide a simple and intuitive note-taking experience.
- Allow authenticated users to manage an unlimited number of notes.
- Provide a rich text editing experience using TipTap.
- Automatically persist changes without requiring manual saves.
- Support public, read-only note sharing.
- Provide secure authentication and authorization.
- Maintain a lightweight architecture using SQLite.
- Establish a modular, maintainable, and testable codebase.

### 1.3 Project Scope

#### In Scope

- User registration and authentication.
- Email verification.
- Password reset.
- Session management.
- Note creation, retrieval, updating, and deletion.
- Rich text editing.
- Automatic saving.
- Note searching.
- Public note sharing.
- Public sharing revocation.
- Public sharing URL regeneration.
- Light and dark themes.
- Shared-note management.
- Account deletion.

#### Out of Scope (Initial Release)

The following capabilities are intentionally excluded from the initial release:

- Real-time collaborative editing.
- Sharing notes with specific registered users.
- User roles and permissions beyond ownership.
- Folders and nested organization.
- Tags and categories.
- Note version history.
- Note restoration and trash management.
- File attachments and image uploads.
- Importing and exporting notes.
- Mobile native applications.
- OAuth authentication (Google, GitHub, etc.).

These features may be considered for future releases.

---

## 2. Technology Stack

### 2.1 Core Technologies

| Technology | Responsibility |
|---|---|
| Next.js | React application framework |
| Bun | JavaScript runtime and package manager |
| TypeScript | Application programming language |
| Tailwind CSS | Styling and responsive layouts |
| Better Auth | Authentication and session management |
| TipTap | Rich text editor |
| SQLite | Persistent application database |
| Bun SQLite | Native SQLite database client |
| Zod | Runtime validation and type-safe schemas |
| Vitest | Unit and integration testing |
| React Testing Library | Component testing |
| Playwright | End-to-end testing |

### 2.2 Architectural Principles

The application should follow these principles:

1. **Separation of concerns:** UI, business logic, authentication, and database operations must remain independent.
2. **Server-side security:** Database access and sensitive operations must execute exclusively on the server.
3. **Type safety:** TypeScript strict mode must be enabled.
4. **Validation:** All externally supplied data must be validated using Zod.
5. **Minimal dependencies:** Prefer native Bun and Next.js functionality over unnecessary third-party dependencies.
6. **Maintainability:** Business logic should be reusable and independently testable.
7. **Security by default:** Every private note operation must verify authentication and ownership.

### 2.3 Runtime and Deployment Considerations

The application will use Bun as its runtime and package manager.

SQLite requires persistent filesystem storage. The production environment must provide a persistent volume for the database file.

The application should not be deployed using ephemeral serverless storage unless a persistent database solution is introduced.

Recommended initial deployment architecture:

- Next.js application running in a persistent server environment.
- Bun runtime.
- SQLite database stored on a persistent volume.
- Automated database backups.
- HTTPS enforced for all application traffic.

SQLite should use WAL (Write-Ahead Logging) mode to improve concurrent read performance.

---

## 3. Functional Requirements

### 3.1 User Authentication

Authentication will be implemented using Better Auth.

#### Registration

Users must be able to:

- Register using an email address and password.
- Verify their email address.
- Sign in after successful email verification.

Email verification is mandatory before users can access authenticated application functionality.

#### Login

Users must be able to authenticate using their registered email and password.

#### Password Reset

Users must be able to request a password reset using their registered email address.

Password reset links must be time-limited and single-use.

#### Session Management

- Authenticated sessions must be managed by Better Auth.
- Sessions must be securely stored using HTTP-only cookies.
- Protected application routes must require an authenticated session.
- Users must be able to sign out.
- Expired sessions must require reauthentication.

#### Account Deletion

Authenticated users must be able to permanently delete their accounts.

Account deletion must also permanently delete all associated notes and invalidate all active sessions.

Account deletion is performed through Better Auth's user deletion feature, which must be explicitly enabled in the Better Auth configuration. Better Auth removes the `user`, `session` and `account` rows; the user's notes are removed by the `ON DELETE CASCADE` foreign key on `notes.user_id`. The user must confirm deletion by re-entering their password.

---

### 3.2 Note Management

Each note represents a user-created document containing a title and rich text content.

#### Create Note

Authenticated users can create new notes.

Each note must contain:

- Unique identifier.
- Owner identifier.
- Title.
- Rich text content.
- Creation timestamp.
- Last modification timestamp.

New notes should initially contain an empty title and an empty TipTap document.

#### View Note

Authenticated users can view their own notes.

Users must not be able to retrieve notes belonging to other users through private application endpoints.

#### Update Note

Users can modify the title and rich text content of their notes.

Changes must be automatically saved using a debounced autosave mechanism.

#### Delete Note

Users can permanently delete their notes.

Deleted notes cannot be recovered.

Deletion must verify ownership before executing the database operation.

#### Search Notes

Users must be able to search their notes.

Search functionality should support:

- Searching note titles.
- Searching note text content.
- Case-insensitive matching.
- Partial text matching.

Search results must be restricted to the authenticated user's notes.

The initial implementation may use SQLite `LIKE` queries. SQLite FTS5 can be introduced later if search performance becomes a concern.

#### Note Listing

The application must provide a flat list of notes.

The default ordering should be:

1. Most recently modified notes.
2. Oldest modified notes last.

No folders, tags, or hierarchical organization are required.

---

### 3.3 Autosave

The application must automatically save note changes without requiring users to click a Save button.

#### Expected Behavior

1. The user modifies the note title or content.
2. The application updates its local editor state immediately.
3. A debounce timer begins.
4. If no additional changes occur within approximately 700 milliseconds, the application submits the changes to the server.
5. The server validates and persists the changes.
6. The UI displays a successful save indicator.

#### Save States

The interface should support the following states:

- Unsaved changes.
- Saving.
- Saved.
- Save failed.

#### Important Considerations

- Multiple rapid editor changes should result in a single save operation.
- The latest content must be persisted.
- Failed saves should not silently discard user changes.
- The application should provide a retry mechanism.
- Navigation should warn users if unsaved changes cannot be persisted.
- The application must handle concurrent updates using optimistic concurrency control.

The server should return a conflict response when an update is based on an outdated note version rather than silently overwriting newer content.

---

## 4. Rich Text Editor

### 4.1 TipTap Configuration

TipTap will provide the rich text editing experience.

The editor should support the following formatting capabilities.

| Formatting | TipTap Extension |
|---|---|
| Bold | Bold |
| Italic | Italic |
| Heading 1 | Heading |
| Heading 2 | Heading |
| Heading 3 | Heading |
| Normal text | Paragraph |
| Inline code | Code |
| Code snippets | CodeBlock |
| Bullet lists | BulletList |
| Horizontal separator | HorizontalRule |

The StarterKit extension can provide most of these capabilities, with configuration to restrict heading levels to 1, 2, and 3.

The initial editor should not support additional formatting features unless explicitly approved.

### 4.2 Editor Toolbar

The editor should provide a formatting toolbar containing:

- Bold.
- Italic.
- Heading 1.
- Heading 2.
- Heading 3.
- Normal paragraph.
- Inline code.
- Code block.
- Bullet list.
- Horizontal rule.

Toolbar buttons should indicate their active formatting state.

### 4.3 Content Storage

TipTap content must be stored as JSON rather than HTML.

Example:

```json
{
  "type": "doc",
  "content": [
    {
      "type": "heading",
      "attrs": {
        "level": 1
      },
      "content": [
        {
          "type": "text",
          "text": "My First Note"
        }
      ]
    },
    {
      "type": "paragraph",
      "content": [
        {
          "type": "text",
          "text": "This is an example note."
        }
      ]
    }
  ]
}
```

The application must validate the document structure and supported nodes before persistence.

The server must not trust arbitrary client-provided HTML or TipTap JSON.

### 4.4 Public Rendering

Publicly shared notes must render TipTap content in read-only mode.

The public rendering component must:

- Disable editing.
- Disable formatting controls.
- Render supported formatting correctly.
- Reject unsupported document structures.
- Avoid rendering arbitrary HTML.

---

## 5. Public Note Sharing

### 5.1 Overview

Authenticated users can independently enable or disable public sharing for individual notes.

A publicly shared note can be accessed by anyone possessing its unique sharing URL.

Public visitors do not need to authenticate.

Public visitors have read-only access.

### 5.2 Sharing a Note

When a user enables public sharing:

1. The application generates a cryptographically secure random token.
2. The server stores a SHA-256 hash of the token in the database.
3. The application returns the corresponding public URL.
4. The user can copy and distribute the URL.

Example:

`https://example.com/share/{shareToken}`

The raw token must not be stored in the database.

Recommended token generation:

- Generate 32 cryptographically random bytes.
- Encode the token using URL-safe Base64 or hexadecimal.
- Hash the token using SHA-256 before storing it.

The raw token should only be returned when creating or regenerating the sharing URL.

### 5.3 Public Note Access

Unauthenticated visitors can access a note using its sharing URL.

The public endpoint must:

- Validate the sharing token.
- Locate the corresponding note.
- Confirm that public sharing is enabled.
- Return only the information required to render the note.

The response must not expose:

- Owner email address.
- Owner authentication information.
- Internal user identifiers.
- Database identifiers beyond what is necessary.
- Private application metadata.

### 5.4 Revoking Public Access

Note owners must be able to disable public sharing.

When sharing is disabled:

- The sharing token hash must be removed from the database.
- The public URL must immediately stop working.
- Subsequent requests must return HTTP 404.
- The note must remain accessible to its authenticated owner.

### 5.5 Regenerating Sharing URLs

Note owners must be able to regenerate their sharing URLs.

Regeneration must:

1. Generate a new secure token.
2. Replace the existing token hash.
3. Invalidate the previous URL immediately.
4. Return the new URL to the owner.

Only one active public sharing token should exist per note.

### 5.6 Search Engine Indexing

Publicly shared notes must not be indexed by search engines.

The application must include:

- `noindex` and `nofollow` directives.
- Appropriate robots metadata.
- An `X-Robots-Tag` HTTP response header where appropriate.
- Exclusion of public note URLs from XML sitemaps.

Public sharing must be considered unlisted access, not confidential access. Anyone who obtains the URL can read the note.

---

## 6. User Interface and Navigation

### 6.1 Application Layout

The authenticated application will use a sidebar navigation layout.

The sidebar should contain:

- Application logo/name.
- My Notes.
- Shared Notes.
- Create Note action.
- User account/settings menu.
- Theme selection.

The main content area should display the selected page.

### 6.2 Application Pages

#### Public Pages

| Route | Description |
|---|---|
| `/login` | User login |
| `/register` | Account registration |
| `/forgot-password` | Password reset request |
| `/reset-password` | Password reset form |
| `/verify-email` | Email verification |
| `/share/[token]` | Public read-only note |

#### Authenticated Pages

| Route | Description |
|---|---|
| `/notes` | User's note list |
| `/notes/new` | Create a new note |
| `/notes/[id]` | View and edit a note |
| `/shared` | Manage publicly shared notes |
| `/settings` | User settings and account management |

### 6.3 My Notes

The My Notes page should display the authenticated user's notes.

Required functionality:

- List notes.
- Search notes.
- Create notes.
- Open notes.
- Delete notes.
- Display last modified timestamps.

### 6.4 Shared Notes

The Shared Notes page should display notes that currently have public sharing enabled.

Users should be able to:

- View shared notes.
- Copy public URLs.
- Disable public sharing.
- Regenerate public URLs.
- Open the associated note.

### 6.5 Theme Support

The application must support:

- Light mode.
- Dark mode.

The user's theme preference should persist across sessions.

A system-default theme option may also be provided.

---

## 7. Application Architecture

### 7.1 Architectural Overview

The application should follow a layered architecture.

```text
Presentation Layer
       |
       v
Next.js Application
       |
       v
Application / Business Logic
       |
       v
Validation Layer (Zod)
       |
       v
Data Access Layer
       |
       v
SQLite Database
```

Authentication is handled through Better Auth and integrated into protected application operations.

### 7.2 Architectural Responsibilities

#### Presentation Layer

Responsible for:

- React components.
- TipTap editor.
- Navigation.
- User interactions.
- Loading and error states.
- Theme management.

#### Application Layer

Responsible for:

- Note business logic.
- Ownership verification.
- Sharing logic.
- Autosave orchestration.
- Account management workflows.

#### Validation Layer

Responsible for:

- Request validation.
- Note title validation.
- TipTap document validation.
- Authentication-related input validation.
- API input constraints.

#### Data Access Layer

Responsible for:

- Executing SQL statements.
- Retrieving notes.
- Creating and updating records.
- Deleting records.
- Managing sharing tokens.
- Database transactions.

Database operations must not be implemented directly inside React components.

### 7.3 Next.js Server-Side Execution

All database operations must execute on the server.

The Bun SQLite client must never be imported into client-side components.

Use Next.js Route Handlers for the application's REST API.

Server Components may retrieve data directly through the application and data access layers where appropriate.

Server Actions may be used for selected internal operations, but the REST API should remain the primary documented application interface.

---

## 8. Database Design

### 8.1 Database Overview

SQLite will be the primary application database. A single database file holds two groups of tables:

| Group | Tables | Owned by | Schema managed by |
|---|---|---|---|
| Authentication | `user`, `session`, `account`, `verification` | Better Auth | Better Auth CLI |
| Application | `notes` | Application | Application migrations |

Better Auth tables must be created before application tables, because `notes.user_id` references `user.id`.

### 8.2 Authentication Tables

Better Auth requires four core tables: `user`, `session`, `account` and `verification`. It defines them itself; the application must not hand-write them.

#### Connecting Better Auth to SQLite

Better Auth's built-in Kysely adapter accepts a `bun:sqlite` `Database` instance directly as its `database` option. The application passes the shared connection from section 8.6:

```typescript
import { betterAuth } from "better-auth";
import { db } from "@/lib/db";

export const auth = betterAuth({
  database: db,
  // ... other options
});
```

#### Creating and migrating the tables

Because the project uses the built-in Kysely adapter, the Better Auth CLI can manage these tables directly:

| Command | Purpose |
|---|---|
| `bunx --bun auth@latest migrate` | Creates missing tables and adds missing columns in the configured database |
| `bunx --bun auth@latest generate` | Writes the required schema as an SQL file, for review or version control |
| `bunx --bun auth@latest check schema` | Checks that the database matches what Better Auth expects |

The `--bun` flag is required so the CLI runs on Bun and can load `bun:sqlite`.

Where the CLI is not available, such as test setup or a deployment start-up step, migrations can be run programmatically with `getMigrations` from `better-auth/db/migration`. This only works with the built-in Kysely adapter, which this project uses:

```typescript
import { getMigrations } from "better-auth/db/migration";
import { auth } from "@/lib/auth";

const { runMigrations } = await getMigrations(auth.options);
await runMigrations();
```

The generated SQL from `generate` is committed to the repository so that schema changes to auth tables are reviewed like any other migration.

#### Schema validation

The first time the auth instance is used, Better Auth checks that the database has the tables and columns it needs. If they don't match, requests fail with an error explaining the fix. This runtime check must stay enabled (do not set `advanced.database.validateSchema` to `false`). CI should also run `check schema`.

#### Configuration decisions

| Option | Decision | Reason |
|---|---|---|
| Table and column names (`modelName`, `fields`) | Keep Better Auth defaults: singular table names, camelCase columns | `notes` references `user` by name. Renaming adds configuration with no functional benefit. Auth tables therefore use camelCase while `notes` uses snake_case; this is accepted |
| ID generation (`advanced.database.generateId`) | Keep the default (Better Auth generates string IDs) | Compatible with `notes.user_id TEXT`. Numeric (`serial`) IDs are not used |
| Additional fields (`additionalFields`) | None in the initial release | Better Auth only supports extending `user` and `session`; nothing is needed yet |
| Secondary storage (Redis or similar) | Not used | Sessions and verification records stay in SQLite, in line with the lightweight architecture |
| Database joins (`advanced.database.joins`) | Disabled (the default) | Can be enabled later if auth queries become a bottleneck |
| Plugins | None in the initial release | Any future plugin that adds tables or columns must be followed by `migrate` or `generate` |

#### Expected core schema

The column lists below describe the expected core schema for reference. The authoritative definition is the output of `bunx --bun auth@latest generate` for the installed Better Auth version. If the two differ, the generated schema wins and this section must be updated.

##### `user`

One row per registered user.

| Column | Type | Description |
|---|---|---|
| id | TEXT, primary key | User identifier. Referenced by `notes.user_id` |
| name | TEXT, not null | Display name. Required by Better Auth sign-up |
| email | TEXT, not null, unique | Login email address |
| emailVerified | INTEGER (boolean), not null | Must be true before private endpoints can be used |
| image | TEXT, nullable | Profile image URL. Unused in the initial release |
| createdAt | DATE | Creation timestamp |
| updatedAt | DATE | Last modification timestamp |

The `user` table does not store passwords. Password hashes are stored in `account`.

##### `session`

One row per active login session.

| Column | Type | Description |
|---|---|---|
| id | TEXT, primary key | Session identifier |
| userId | TEXT, not null | References `user.id`, cascade on delete |
| token | TEXT, not null, unique | Session token carried in the HTTP-only session cookie |
| expiresAt | DATE, not null | Session expiry |
| ipAddress | TEXT, nullable | Client IP address at sign-in |
| userAgent | TEXT, nullable | Client user agent at sign-in |
| createdAt | DATE | Creation timestamp |
| updatedAt | DATE | Last modification timestamp |

##### `account`

One row per authentication method linked to a user. In the initial release each user has exactly one account row, with `providerId = 'credential'` (email and password).

| Column | Type | Description |
|---|---|---|
| id | TEXT, primary key | Account identifier |
| userId | TEXT, not null | References `user.id`, cascade on delete |
| accountId | TEXT, not null | Provider-side identity. For credential accounts this is the linked user's `id` |
| providerId | TEXT, not null | `credential` for email and password |
| password | TEXT, nullable | Password hash (credential accounts only) |
| accessToken, refreshToken, idToken | TEXT, nullable | OAuth tokens. Unused until OAuth is introduced |
| accessTokenExpiresAt, refreshTokenExpiresAt | DATE, nullable | OAuth token expiry. Unused until OAuth is introduced |
| scope | TEXT, nullable | OAuth scope. Unused until OAuth is introduced |
| createdAt | DATE | Creation timestamp |
| updatedAt | DATE | Last modification timestamp |

Better Auth identifies the provider-side identity by the pair `providerId` + `accountId`. The `id` column identifies the local account row, and is the value to pass when a Better Auth account API asks for an "accountId".

Keeping the OAuth columns allows Google and GitHub sign-in to be added later without a schema redesign.

##### `verification`

Short-lived tokens for email verification and password reset.

| Column | Type | Description |
|---|---|---|
| id | TEXT, primary key | Verification identifier |
| identifier | TEXT, not null | What the token is for (for example, an email address) |
| value | TEXT, not null | Token value |
| expiresAt | DATE, not null | Token expiry. Enforces time-limited reset links |
| createdAt | DATE | Creation timestamp |
| updatedAt | DATE | Last modification timestamp |

#### Rate limit storage

Better Auth's rate limiter keeps counters in memory by default, which is sufficient for a single-instance deployment. If limits must survive restarts, database storage can be configured; Better Auth then needs an extra rate-limit table, which `migrate` creates. Confirm the details in the Better Auth rate-limit documentation before enabling it.

#### Rules for authentication tables

- **No direct writes.** Application code must not insert, update or delete rows in Better Auth tables. All changes go through the Better Auth API (sign-up, sign-in, sign-out, verification, password reset, user deletion).
- **Reading the current user.** The authenticated user is obtained from the server-side session through Better Auth. Application code does not query `user` or `session` directly.
- **Shared connection.** Better Auth must be configured with the same `bun:sqlite` connection the application uses, with `PRAGMA foreign_keys = ON`. Otherwise deleting a user through Better Auth will not cascade to `notes`.
- **Database hooks.** Better Auth database hooks (`databaseHooks.user.delete.before` / `after`) are not required for deleting notes, because the foreign key cascade handles it. They may be used for side effects such as logging. Side effects (emails, external calls) belong in `after` hooks, never `before` hooks.
- **No extra user columns.** The initial release adds no custom fields to `user`. Theme preference (section 6.5) is stored client-side (cookie or local storage), not in the database.
- **Timestamps.** Better Auth controls the storage format of its date columns, which may differ from the ISO 8601 text used by `notes`. Do not compare timestamps across the two groups as strings.

### 8.3 Notes Table

Proposed schema:

```sql
CREATE TABLE notes (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    title TEXT NOT NULL DEFAULT '',
    content TEXT NOT NULL,
    share_token_hash TEXT UNIQUE,
    version INTEGER NOT NULL DEFAULT 1,
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,

    FOREIGN KEY (user_id)
        REFERENCES "user"(id)
        ON DELETE CASCADE
);

CREATE INDEX idx_notes_user_id
ON notes(user_id);

CREATE INDEX idx_notes_user_updated
ON notes(user_id, updated_at DESC);
```

`notes.user_id` references the Better Auth `user` table (section 8.2). The table name is quoted because `user` is a reserved word in many SQL dialects; quoting keeps the schema portable to a future PostgreSQL migration.

### 8.4 Notes Column Definitions

| Column | Type | Description |
|---|---|---|
| id | TEXT | Unique note identifier (UUID) |
| user_id | TEXT | Owner's user identifier |
| title | TEXT | Note title |
| content | TEXT | TipTap JSON document |
| share_token_hash | TEXT | Hashed public sharing token; NULL when private |
| version | INTEGER | Optimistic concurrency version |
| created_at | TEXT | Creation timestamp |
| updated_at | TEXT | Last modification timestamp |

#### Sharing State

Sharing status can be derived from the `share_token_hash` column.

- NULL = Private.
- Non-NULL = Publicly shared.

A separate `is_public` column is unnecessary because it would duplicate information.

#### Content

The `content` column should contain serialized TipTap JSON.

#### Timestamps

Store timestamps consistently in UTC using ISO 8601 format.

Example:

`2026-12-15T19:30:00.000Z`

### 8.5 Database Constraints

The database must enforce:

- Unique note identifiers.
- Unique active sharing token hashes.
- Valid ownership relationships.
- Cascading deletion when a user is deleted: `user` → `session`, `account` (Better Auth) and `user` → `notes` (application).

SQLite foreign key enforcement must be enabled on every database connection, including the connection used by Better Auth.

### 8.6 Database Access

Use Bun's built-in SQLite implementation.

Example:

```typescript
import { Database } from "bun:sqlite";

const db = new Database("data/app.sqlite");

db.exec("PRAGMA foreign_keys = ON");
db.exec("PRAGMA journal_mode = WAL");
```

Use prepared statements for all SQL operations.

Never construct SQL statements by concatenating user-provided values.

---

## 9. API Design

### 9.1 API Conventions

The application will expose REST endpoints through Next.js Route Handlers.

Base path:

`/api`

All private endpoints require an authenticated, verified user session.

All request payloads must be validated using Zod.

### 9.2 Authentication Endpoints

Better Auth will provide its authentication endpoints.

Typical operations include:

| Operation | Description |
|---|---|
| Register | Create user account |
| Sign In | Authenticate user |
| Sign Out | Terminate session |
| Verify Email | Verify email address |
| Forgot Password | Request password reset |
| Reset Password | Update password |

The exact endpoint configuration should follow the installed Better Auth version.

### 9.3 Notes Endpoints

#### Create Note

`POST /api/notes`

Request:

```json
{
  "title": "",
  "content": {
    "type": "doc",
    "content": [
      {
        "type": "paragraph"
      }
    ]
  }
}
```

Response: `201 Created`

Returns the newly created note.

#### List Notes

`GET /api/notes`

Returns the authenticated user's notes.

Supports:

- Search query.
- Pagination.
- Sorting.

Example:

`GET /api/notes?q=project&page=1&limit=20`

#### Retrieve Note

`GET /api/notes/{id}`

Returns the requested note if it belongs to the authenticated user.

#### Update Note

`PATCH /api/notes/{id}`

Request:

```json
{
  "title": "Updated Note",
  "content": {
    "type": "doc",
    "content": []
  },
  "version": 1
}
```

The version field supports optimistic concurrency control.

Successful updates increment the version.

A stale version returns `409 Conflict`.

#### Delete Note

`DELETE /api/notes/{id}`

Permanently deletes the note.

Response: `204 No Content`.

### 9.4 Public Sharing Endpoints

#### Enable Sharing

`POST /api/notes/{id}/share`

Generates a new sharing token and returns the public URL.

#### Disable Sharing

`DELETE /api/notes/{id}/share`

Invalidates the current sharing token.

#### Regenerate Sharing URL

`POST /api/notes/{id}/share/regenerate`

Replaces the existing token and returns the new URL.

#### List Shared Notes

`GET /api/notes/shared`

Returns all notes owned by the authenticated user that currently have active public sharing.

#### Retrieve Public Note

`GET /api/public/notes/{token}`

Does not require authentication.

Returns the note only if the token is valid and sharing is active.

The response must contain only public note information.

### 9.5 API Error Responses

Use a consistent error response structure.

```json
{
  "error": {
    "code": "NOTE_NOT_FOUND",
    "message": "The requested note could not be found."
  }
}
```

Recommended HTTP status codes:

| Status | Description |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful deletion |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Authenticated but not permitted |
| 404 | Resource not found |
| 409 | Concurrent modification conflict |
| 422 | Validation failure |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

For private notes, return 404 when the resource does not exist or does not belong to the authenticated user. This avoids disclosing resource existence.

---

## 10. Authentication and Authorization

### 10.1 Authentication

Better Auth will manage:

- User registration.
- Password hashing.
- Email verification.
- Login and logout.
- Session creation.
- Session validation.
- Password reset.

### 10.2 Authorization

Every private note operation must verify that:

1. The user has an active authenticated session.
2. The user's email is verified.
3. The requested note belongs to the authenticated user.

Ownership checks must occur server-side.

Example:

```sql
SELECT *
FROM notes
WHERE id = ?
AND user_id = ?;
```

The authenticated user identifier must come from the verified server-side session, never from the request body.

### 10.3 Public Access

Public note access is the only exception to the authentication requirement.

The public endpoint must validate the sharing token and confirm that sharing is active.

Public access does not grant permission to modify or delete the note.

---

## 11. Security Requirements

Security must be considered throughout the application architecture.

### 11.1 Authentication Security

- Use Better Auth's secure password hashing implementation.
- Use HTTP-only session cookies.
- Enforce HTTPS in production.
- Implement email verification.
- Protect password reset workflows.
- Rate-limit authentication endpoints.
- Invalidate sessions after account deletion.

### 11.2 Database Security

- Use parameterized SQL statements.
- Enable foreign key constraints.
- Restrict database access to server-side code.
- Never expose database credentials or internal connection details.
- Perform regular backups.

### 11.3 XSS Prevention

Rich text content introduces potential cross-site scripting risks.

The application must:

- Store structured TipTap JSON rather than arbitrary HTML.
- Validate supported TipTap nodes and marks.
- Render content through TipTap's React rendering functionality.
- Avoid unsafe HTML injection.
- Sanitize any future HTML export functionality.

### 11.4 Public Sharing Security

- Use cryptographically secure random tokens.
- Store only token hashes.
- Never expose private note metadata.
- Invalidate tokens immediately when sharing is disabled.
- Rate-limit public note requests.
- Avoid logging raw sharing tokens.
- Ensure sharing operations verify note ownership.

### 11.5 API Security

All private API endpoints must enforce authentication and authorization.

Zod validation must be applied to:

- URL parameters.
- Query parameters.
- Request bodies.

The application should also implement appropriate CSRF protection for cookie-authenticated state-changing requests, following the framework and Better Auth security configuration.

---

## 12. Project Structure

Proposed directory structure:

```text
src/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   ├── register/
│   │   ├── forgot-password/
│   │   └── reset-password/
│   │
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── notes/
│   │   │   ├── page.tsx
│   │   │   ├── new/
│   │   │   └── [id]/
│   │   ├── shared/
│   │   └── settings/
│   │
│   ├── share/
│   │   └── [token]/
│   │
│   └── api/
│       ├── auth/
│       │   └── [...all]/
│       ├── notes/
│       │   ├── route.ts
│       │   ├── [id]/
│       │   ├── shared/
│       │   └── [id]/share/
│       └── public/
│           └── notes/
│
├── components/
│   ├── ui/
│   ├── layout/
│   ├── navigation/
│   ├── notes/
│   ├── editor/
│   └── sharing/
│
├── features/
│   ├── auth/
│   ├── notes/
│   ├── sharing/
│   └── settings/
│
├── lib/
│   ├── auth/
│   ├── db/
│   ├── validations/
│   ├── utils/
│   └── security/
│
├── repositories/
│   └── notes.repository.ts
│
├── services/
│   ├── notes.service.ts
│   ├── sharing.service.ts
│   └── account.service.ts
│
└── types/
    ├── note.ts
    └── api.ts

tests/
├── unit/
├── integration/
└── e2e/

data/
└── app.sqlite
```

The directory structure is a starting point and can evolve as implementation progresses.

Database migrations and Better Auth schema management should be maintained separately from application business logic.

There is no users repository: authentication tables are accessed only through Better Auth (section 8.2).

---

## 13. State Management and Client-Side Behavior

### 13.1 Editor State

TipTap will manage the rich text editor's internal document state.

The application should track:

- Current note title.
- Current editor document.
- Last successfully saved version.
- Current save status.
- Pending changes.

### 13.2 Autosave State

Autosave logic should be implemented in a dedicated hook or service rather than embedded directly in the editor component.

Suggested hook:

`useNoteAutosave()`

Responsibilities:

- Detect title and content changes.
- Debounce update requests.
- Track save status.
- Handle failed requests.
- Handle concurrent modifications.
- Retry failed requests where appropriate.

The implementation must prevent older asynchronous save responses from incorrectly overwriting newer client state.

### 13.3 Navigation State

The sidebar should display the current navigation selection.

When a user switches notes, pending changes must be handled before changing the active note.

---

## 14. Non-Functional Requirements

### 14.1 Performance

- Application pages should render efficiently.
- Note lists should support pagination.
- Search should be indexed or optimized as the dataset grows.
- Autosave should avoid unnecessary database writes.
- Public note pages should avoid loading authenticated application dependencies.

### 14.2 Reliability

- Failed database operations must return appropriate errors.
- Failed saves must preserve the user's unsaved content.
- Database backups must be scheduled.
- Database migrations must be repeatable and version-controlled.

### 14.3 Scalability

The application initially targets a lightweight single-application deployment using SQLite.

SQLite is sufficient for the initial requirements, but deployment and database architecture should allow a future migration to PostgreSQL if concurrent write volume or hosting requirements justify it.

### 14.4 Accessibility

- Keyboard navigation must be supported.
- Toolbar buttons must have accessible labels.
- Form inputs must have appropriate labels.
- Color contrast must meet WCAG AA guidelines.
- The editor should support keyboard-based formatting where supported by TipTap.

---

## 15. Testing Strategy

### 15.1 Unit Testing

Use Vitest to test individual functions and business logic.

Examples:

- Note validation.
- TipTap document validation.
- Sharing token generation.
- Sharing token hashing.
- Ownership checks.
- Search query construction.
- Autosave debounce logic.

### 15.2 Component Testing

Use React Testing Library.

Examples:

- Note list rendering.
- Editor toolbar behavior.
- Save status indicators.
- Search input.
- Sharing controls.
- Light/dark theme switching.

### 15.3 Integration Testing

Test interactions between:

- Application services.
- Data access layer.
- SQLite database.
- Better Auth session validation.
- Public sharing functionality.

Use an isolated test database.

### 15.4 End-to-End Testing

Use Playwright to test complete user workflows.

Required scenarios:

1. Register a new account.
2. Verify an email address.
3. Log in.
4. Create a note.
5. Edit note title and content.
6. Verify autosave.
7. Search for a note.
8. Delete a note.
9. Enable public sharing.
10. Access a shared note without authentication.
11. Verify that a visitor cannot edit the note.
12. Revoke public sharing.
13. Confirm the old URL no longer works.
14. Regenerate a sharing URL.
15. Confirm the old URL is invalid.
16. Reset a password.
17. Delete an account.
18. Verify associated notes and sessions are deleted.

---

## 16. Implementation Roadmap

Development should proceed in incremental phases.

### Phase 1: Project Initialization

- Initialize Next.js application.
- Configure Bun.
- Configure TypeScript strict mode.
- Install and configure Tailwind CSS.
- Configure ESLint and Prettier.
- Configure Vitest and Playwright.
- Establish the project directory structure.

**Deliverable:** Working application foundation.

### Phase 2: Database and Authentication

- Configure SQLite.
- Initialize Better Auth on the shared `bun:sqlite` connection.
- Generate and apply Better Auth tables (`user`, `session`, `account`, `verification`) with `bunx --bun auth@latest generate` and `migrate`; commit the generated SQL.
- Add `bunx --bun auth@latest check schema` to CI.
- Configure application migrations, run after Better Auth migrations.
- Implement registration.
- Implement login and logout.
- Implement email verification.
- Implement password reset.
- Implement protected routes.
- Implement account deletion.

**Deliverable:** Secure authenticated application.

### Phase 3: Note Management

- Implement notes database schema.
- Implement repository layer.
- Implement note service.
- Implement create, retrieve, update, and delete endpoints.
- Implement note listing.
- Implement search functionality.
- Build sidebar navigation.

**Deliverable:** Functional CRUD note management.

### Phase 4: Rich Text Editor

- Install and configure TipTap.
- Implement supported formatting extensions.
- Build formatting toolbar.
- Implement JSON document persistence.
- Integrate editor with note management.
- Implement debounced autosave.
- Implement save status indicators.
- Implement optimistic concurrency control.

**Deliverable:** Fully functional rich text note editor.

### Phase 5: Public Sharing

- Implement secure token generation.
- Implement token hashing.
- Implement sharing endpoints.
- Implement public note rendering.
- Implement sharing revocation.
- Implement URL regeneration.
- Implement shared notes management page.
- Configure search engine exclusion.

**Deliverable:** Secure public read-only note sharing.

### Phase 6: UI/UX Refinement

- Complete application layout.
- Implement responsive design.
- Implement light and dark themes.
- Improve loading and error states.
- Implement accessibility improvements.
- Refine user experience.

**Deliverable:** Production-ready application interface.

### Phase 7: Testing and Deployment

- Complete unit tests.
- Complete component tests.
- Complete integration tests.
- Complete Playwright workflows.
- Perform security review.
- Configure production environment.
- Configure persistent SQLite storage.
- Configure automated backups.
- Deploy application.

**Deliverable:** Tested and deployed application.

---

## 17. Acceptance Criteria

The initial release will be considered complete when the following requirements are satisfied.

#### Authentication

- [ ] Users can register with email and password.
- [ ] Users must verify their email addresses.
- [ ] Users can log in and log out.
- [ ] Users can reset passwords.
- [ ] Users can permanently delete their accounts.

#### Notes

- [ ] Authenticated users can create unlimited notes, subject to operational storage limits.
- [ ] Notes have separate titles and rich text content.
- [ ] Users can view and edit their notes.
- [ ] Changes are automatically saved.
- [ ] Users can search their notes.
- [ ] Users can permanently delete notes.
- [ ] Users cannot access another user's private notes.

#### Rich Text

- [ ] Bold formatting works.
- [ ] Italic formatting works.
- [ ] Heading levels 1, 2, and 3 work.
- [ ] Normal paragraph formatting works.
- [ ] Inline code works.
- [ ] Code blocks work.
- [ ] Bullet lists work.
- [ ] Horizontal separators work.
- [ ] TipTap JSON is persisted correctly.

#### Public Sharing

- [ ] Users can publicly share individual notes.
- [ ] Public notes are accessible without authentication.
- [ ] Public visitors have read-only access.
- [ ] Public URLs use unique, secure tokens.
- [ ] Users can revoke public access.
- [ ] Revoked URLs immediately become inaccessible.
- [ ] Users can regenerate sharing URLs.
- [ ] Previously generated URLs become invalid after regeneration.
- [ ] Public notes are excluded from search engine indexing.

#### User Experience

- [ ] Sidebar navigation works.
- [ ] Notes are displayed in a flat list.
- [ ] Shared notes have a dedicated management page.
- [ ] Light mode works.
- [ ] Dark mode works.
- [ ] Theme preferences persist.

#### Technical Quality

- [ ] TypeScript strict mode is enabled.
- [ ] Zod validation is implemented.
- [ ] Raw SQL uses prepared statements.
- [ ] Database access is restricted to server-side code.
- [ ] Unit tests pass.
- [ ] Component tests pass.
- [ ] Integration tests pass.
- [ ] End-to-end tests pass.
- [ ] Production database storage is persistent and backed up.

---

## 18. Future Enhancements

The architecture should allow future implementation of:

- Google and GitHub OAuth.
- Folders and tags.
- Note version history.
- Markdown import/export.
- PDF export.
- File and image attachments.
- Note collaboration.
- Sharing with specific users.
- Rich text links and additional formatting.
- Full-text search using SQLite FTS5.
- Note archiving.
- PostgreSQL migration.
- Mobile-friendly enhancements.

These features should not delay the initial release.

---

## 19. Final Architecture Decisions

The following decisions establish the initial implementation baseline:

| Area | Decision |
|---|---|
| Framework | Next.js |
| Runtime | Bun |
| Language | TypeScript (strict) |
| Styling | Tailwind CSS |
| Authentication | Better Auth |
| Authentication Method | Email/password |
| Email Verification | Mandatory |
| Rich Text Editor | TipTap |
| Content Format | TipTap JSON |
| Database | SQLite |
| Database Client | Bun SQLite |
| Database Access | Raw SQL |
| Data Access | Separate repository layer |
| Validation | Zod |
| API Architecture | Next.js Route Handlers |
| Note Organization | Flat list |
| Note Persistence | Debounced autosave |
| Public Sharing | Secure token-based URLs |
| Public Permissions | Read-only |
| Theme | Light and dark |
| Unit Testing | Vitest |
| Component Testing | React Testing Library |
| E2E Testing | Playwright |

### Conclusion

This specification defines the initial architecture and functional scope for the Note Taking application.

The implementation should prioritize secure authentication, reliable note persistence, a responsive rich text editing experience, and secure public sharing.

The application should remain intentionally lightweight, modular, and easy to extend as additional capabilities are introduced.
