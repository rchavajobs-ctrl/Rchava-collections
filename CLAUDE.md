# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies, generate Prisma client, run DB migrations
npm run setup

# Start dev server (Turbopack) — must run via bash, not cmd.exe
NODE_OPTIONS='--require ./node-compat.cjs' npx next dev --turbopack

# Background dev server with log output to logs.txt
npm run dev:daemon

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset the SQLite database
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Run a new migration after schema changes
npx prisma migrate dev --name <migration-name>
```

> **Windows note:** The `npm run dev` script uses Unix env var syntax and fails in cmd.exe. Always run via bash or use the `NODE_OPTIONS=...` form directly.

## Architecture

### What this app does
Users describe React components in a chat interface. Claude generates and iteratively edits them using AI tools, with a live preview and code editor alongside the chat.

### Request flow
1. User submits a message → `ChatContext` (`src/lib/contexts/chat-context.tsx`) calls `POST /api/chat`
2. `/api/chat/route.ts` streams a response using Vercel AI SDK (`streamText`) with two tools: `str_replace_editor` and `file_manager`
3. Tool calls are processed client-side via `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`), which mutates an in-memory `VirtualFileSystem`
4. The virtual FS is serialized and sent back with each request so the server always has current file state
5. On completion, the project (messages + file state) is saved to SQLite via Prisma if the user is authenticated

### Virtual File System
`src/lib/file-system.ts` — `VirtualFileSystem` class manages an in-memory tree of files/directories. It is serialized to JSON for API requests and persisted in the `Project.data` column. The AI always targets `/App.jsx` as the entry point; all files use `@/` import aliases.

### AI provider
`src/lib/provider.ts` — uses `claude-haiku-4-5` via `@ai-sdk/anthropic`. If `ANTHROPIC_API_KEY` is absent, falls back to `MockLanguageModel` which produces 4 hardcoded generation steps. The system prompt lives in `src/lib/prompts/generation.tsx`.

### AI tools
- `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view, create, str_replace, insert, undo_edit operations on the virtual FS
- `file_manager` (`src/lib/tools/file-manager.ts`) — rename and delete files

### Auth
JWT sessions via `jose` (`src/lib/auth.ts`). Cookie name: `auth-token`, 7-day expiry. Passwords hashed with `bcrypt`. No third-party auth provider.

### Database
Prisma + SQLite (`prisma/dev.db`). Two models:
- `User` — email + password
- `Project` — stores `messages` (JSON) and `data` (serialized virtual FS as JSON), optional userId

### Key contexts
Both are provided in `main-content.tsx` and used throughout:
- `FileSystemContext` — owns the virtual FS instance and exposes file CRUD + `handleToolCall`
- `ChatContext` — owns chat messages, input state, and `handleSubmit` which calls `/api/chat`

### Layout
`src/app/main-content.tsx` — resizable two-panel layout. Left: `ChatInterface`. Right: tabs between `PreviewFrame` (live iframe rendering) and `CodeEditor` + `FileTree`.

### node-compat.cjs
Strips `globalThis.localStorage` and `sessionStorage` during SSR to fix a Node.js 25+ incompatibility. Must be loaded via `NODE_OPTIONS=--require ./node-compat.cjs` before Next.js starts.

## Environment
```
ANTHROPIC_API_KEY=   # Optional. If omitted, MockLanguageModel is used.
```

## Testing
Vitest with jsdom. Test files are co-located in `__tests__/` subdirectories next to the components they test.
