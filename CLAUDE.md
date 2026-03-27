# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install deps + Prisma generate + run migrations (first-time setup)
npm run dev          # Start dev server with Turbopack on localhost:3000
npm run dev:daemon   # Same, but runs in background writing logs to logs.txt
npm run build        # Production build
npm run start        # Start production server
npm run test         # Run Vitest test suite
npm run lint         # ESLint (Next.js rules)
npm run db:reset     # Reset and re-migrate the SQLite database
```

Run a single test file:
```bash
npx vitest run src/lib/transform/jsx-transformer.test.ts
```

Environment: create `.env` and set `ANTHROPIC_API_KEY`. Without it, the app falls back to a built-in mock LLM (maxSteps is capped at 4 to prevent mock response repetition).

**Node.js compatibility:** All scripts require `node-compat.cjs` (via `NODE_OPTIONS`). This patches Node 25+'s experimental Web Storage globals (`localStorage`/`sessionStorage`) that break SSR — do not remove this requirement.

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in chat; the AI generates code using tool calls; the result is rendered live in an iframe sandbox.

### Key Data Flow

1. User message → `ChatInterface` → POST `/api/chat` (`src/app/api/chat/route.ts`)
2. Route streams a response from Anthropic (or mock) using Vercel AI SDK
3. AI uses two tools to write files: `str_replace_editor` (patch existing content) and `file_manager` (create/delete/list)
4. Tool calls update the **virtual file system** (in-memory, never written to disk during a session)
5. File changes trigger hot-reload in `PreviewFrame` via `jsx-transformer.ts` (Babel standalone)
6. Project state (files + messages) is persisted to SQLite via Prisma

### Core Modules

- **`src/app/api/chat/route.ts`** — Chat endpoint. Wires together the AI provider, tool definitions, system prompt, and streaming.
- **`src/lib/provider.ts`** — Returns an Anthropic Claude model or a mock; controlled by `ANTHROPIC_API_KEY`.
- **`src/lib/prompts/generation.tsx`** — System prompt that instructs the AI to produce React components.
- **`src/lib/tools/`** — Zod-validated tool schemas (`str_replace_editor`, `file_manager`) and their execution logic.
- **`src/lib/file-system.ts`** — `VirtualFileSystem` class; holds all project files in memory and notifies subscribers on change.
- **`src/lib/contexts/file-system-context.tsx`** — React context wrapping `VirtualFileSystem`; shared across editor and preview.
- **`src/lib/contexts/chat-context.tsx`** — Manages message list, streams from `/api/chat`, applies tool-call results to the file system.
- **`src/lib/transform/jsx-transformer.ts`** — Transforms JSX source to executable JS in the browser using `@babel/standalone`. Also resolves imports against the virtual file system.
- **`src/components/preview/PreviewFrame.tsx`** — Sandboxed iframe that re-executes transformed component code on file changes.
- **`src/components/editor/`** — Monaco-based code editor + file tree for manual editing.
- **`src/actions/`** — Next.js server actions for auth (login/signup) and project CRUD.

### Database

Prisma with SQLite (`prisma/schema.prisma`). Two models:
- `User` — email + bcrypt-hashed password
- `Project` — belongs to a user; stores serialized virtual file system and chat messages as JSON

Generated client lives in `src/generated/` (not `node_modules`).

### Authentication

JWT-based via `jose`. Tokens are set as HttpOnly cookies. `src/lib/auth.ts` handles token creation/verification. Server actions and the `[projectId]` route verify the token and redirect unauthenticated users to `/`.
