# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps, generate Prisma client, run migrations
npm run dev          # Start dev server (Turbopack) at http://localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Vitest (watch mode)
npm run db:reset     # Reset SQLite database (destructive)
```

Run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Environment

The app runs without an API key using a mock provider that generates static component code. For real Claude:
```
ANTHROPIC_API_KEY=your-key
```

## Architecture

UIGen is an AI-powered React component generator. Users describe components in chat; Claude generates/edits code via tools; a live preview renders the result.

### Request flow

1. User sends a message in the chat UI (`/src/components/chat/`)
2. `ChatContext` (`/src/lib/contexts/chat-context.tsx`) calls `/api/chat`
3. `/src/app/api/chat/route.ts` invokes `streamText` from the Vercel AI SDK with two tools:
   - `str_replace_editor` (`/src/lib/tools/str-replace.ts`) — patch file contents
   - `file_manager` (`/src/lib/tools/file-manager.ts`) — create/delete files and folders
4. Claude streams tool calls back; the client applies them to the **virtual file system**
5. The preview iframe (`/src/components/preview/`) compiles the VFS with `@babel/standalone` and renders the result

### Virtual file system

`VirtualFileSystem` (`/src/lib/file-system.ts`) is an in-memory tree of nodes. It serializes to/from JSON for persistence. It is **not** the OS filesystem — all component files live only in memory during a session. `FileSystemContext` (`/src/lib/contexts/file-system-context.tsx`) holds the singleton and exposes it to the component tree.

### Persistence

Prisma + SQLite. Two models: `User` (email/password auth via `bcrypt`/`jose`) and `Project` (stores serialized messages and VFS as JSON strings). Anonymous sessions are tracked; users are prompted to sign in after substantial progress. Server actions in `/src/actions/` handle auth and project CRUD.

### AI provider

`/src/lib/provider.ts` returns either the real Anthropic model or a mock. The mock is used when `ANTHROPIC_API_KEY` is absent. System prompts live in `/src/lib/prompts/` and use Anthropic's ephemeral prompt caching.

### Path alias

`@/*` maps to `./src/*` throughout the codebase.

## Key conventions

- **shadcn/ui** (new-york style, Tailwind v4) for all UI primitives — add components via `npx shadcn add <component>`.
- Tests use Vitest + React Testing Library with jsdom; no mocking of the database (SQLite in-process).
- The app router is used exclusively; no `pages/` directory.
