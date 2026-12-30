# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

A note-taking web app (Next.js 16 App Router, React 19, Bun, TypeScript strict, Tailwind v4, Better Auth, TipTap, `bun:sqlite`, Zod). The repo is still the `create-next-app` scaffold; implementation follows `SPEC.MD`, the authoritative technical specification. Read the relevant section of `SPEC.MD` before implementing a feature. `initial-prompt.txt` is the original product brief.

## Commands

Bun is the package manager (`bun.lock`). Use `bun add` / `bun install`, not npm. A stale `package-lock.json` also exists.

```bash
bun install
bun dev            # next dev on http://localhost:3000
bun run build
bun run lint       # eslint (flat config: next core-web-vitals + typescript)
```

- `bun:sqlite` only exists in the Bun runtime. Plain `next dev` / `next build` run under Node, so any code importing `bun:sqlite` needs `bun --bun next dev` (and the same for `build`/`start`). Update the `package.json` scripts once the DB layer lands.
- Better Auth schema: `bunx --bun auth@latest migrate` | `generate` (commit the SQL it writes) | `check schema`. The `--bun` flag is required.
- No test runner is configured yet. The spec calls for Vitest + React Testing Library (unit, component, integration on an isolated test DB) and Playwright (e2e), under `tests/{unit,integration,e2e}`.
- Env vars (see `.env.example`): `BETTER_AUTH_SECRET` (32+ chars), `DB_PATH`.

## Architecture (as specified)

Layered: Route Handlers / Server Components → services (business logic, ownership checks) → Zod validation → repositories (raw SQL) → SQLite. The spec's proposed layout is `src/{app,components,features,lib,repositories,services,types}`. The scaffold currently has `app/` at the root and `@/*` maps to `./*`. If you move to `src/`, update the tsconfig path alias.

Key cross-cutting rules from `SPEC.MD`:

- **One shared DB connection.** A single `bun:sqlite` `Database` (with `PRAGMA foreign_keys = ON` and `journal_mode = WAL`) is passed straight to `betterAuth({ database: db })`. Without the shared FK-enabled connection, deleting a user won't cascade to `notes`.
- **Server-only DB.** Never import the DB, repositories, or `bun:sqlite` into client components. Use prepared statements only and never concatenate SQL.
- **Auth tables are Better Auth's.** `user`, `session`, `account`, `verification` are created by the Better Auth CLI and are never written or queried directly by app code. Get the current user from the server session. There is no users repository. Auth tables use camelCase columns; `notes` uses snake_case. Don't string-compare timestamps across the two.
- **Migration order.** Better Auth migrations run first, then app migrations, because `notes.user_id` references `"user"(id)` with `ON DELETE CASCADE`.
- **Authorization.** Every private operation requires a session with a verified email, and filters by `WHERE id = ? AND user_id = ?`. `user_id` comes from the session, never from the request. Return 404 (not 403) for notes the user doesn't own.
- **Notes.** `content` holds TipTap JSON (never HTML) and is validated server-side against the allowed nodes and marks: bold, italic, heading 1–3, paragraph, code, codeBlock, bulletList, horizontalRule (StarterKit restricted to these). A `version` column provides optimistic concurrency: `PATCH` sends `version`, and a stale one returns 409.
- **Sharing.** Generate a random 32-byte token and store only its SHA-256 in `notes.share_token_hash`; NULL means private (no `is_public` column). The raw token is returned only on create/regenerate. Public pages/API (`/share/[token]`, `/api/public/notes/[token]`) expose no owner or internal metadata, send `noindex`/`X-Robots-Tag`, and never log raw tokens.
- **API.** REST under `/api`, Zod-validated params, query and body. Errors use the shape `{ "error": { "code", "message" } }`.
- **Autosave.** Lives in a `useNoteAutosave()` hook (debounced ~700ms), not in the editor component. It must ignore out-of-order responses, keep content on failure, and offer retry.
- Theme preference is stored client-side, not in the DB.
