# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install dependencies, generate Prisma client, and run migrations
npm run setup

# Start dev server (uses Turbopack + node-compat shim)
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Run a single test file
npx vitest src/components/chat/__tests__/ChatInterface.test.tsx

# Lint
npm run lint

# Reset database
npm run db:reset
```

## Environment Variables

```
ANTHROPIC_API_KEY=   # Optional; falls back to a mock static-code provider
JWT_SECRET=          # Defaults to "development-secret-key" if omitted
```

## Architecture

UIGen is an AI-powered React component generator. Users describe components in a chat interface; Claude Haiku generates or edits files in a virtual (in-memory) file system; a live preview renders the result inside a sandboxed iFrame.

### Data flow

1. **Chat** — `src/app/api/chat/route.ts` receives messages + the serialized VirtualFileSystem state. It calls Claude with a system prompt (`src/lib/prompts/generation.tsx`) and two tools:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/edit files via string-replace operations
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete files

2. **Virtual File System** — `src/lib/file-system.ts` is a pure in-memory tree. Nothing is written to disk. It serializes to/from JSON for database persistence and is shared via `src/lib/contexts/file-system-context.tsx`.

3. **Preview** — `src/components/preview/PreviewFrame.tsx` collects VFS files, transforms JSX with Babel standalone (`src/lib/transform/jsx-transformer.ts`), builds an import map pointing CDN dependencies to esm.sh, and renders the result in a sandboxed iFrame.

4. **Persistence** — Server actions in `src/actions/` save/load projects (chat history + serialized VFS) to SQLite via Prisma. Anonymous users are tracked in `src/lib/anon-work-tracker.ts`.

5. **Auth** — JWT (7-day, HttpOnly cookie), bcrypt passwords. `src/middleware.ts` guards protected routes. `src/lib/auth.ts` handles token generation/verification.

### Key directories

| Path | Purpose |
|---|---|
| `src/app/api/chat/route.ts` | Core AI endpoint |
| `src/lib/file-system.ts` | VirtualFileSystem class |
| `src/lib/contexts/` | React contexts for chat state and VFS |
| `src/lib/tools/` | AI tool implementations (file ops) |
| `src/lib/prompts/` | System prompt for Claude |
| `src/lib/transform/` | Babel JSX → JS transformation for preview |
| `src/lib/provider.ts` | `getLanguageModel()` — real Claude or mock fallback |
| `src/actions/` | Next.js Server Actions (auth, CRUD projects) |
| `src/components/chat/` | Chat UI |
| `src/components/editor/` | Monaco code editor + file tree |
| `src/components/preview/` | iFrame-based live preview |
| `prisma/` | Schema + migrations (SQLite) |

### Conventions

- `"use server"` for Server Actions; `"use client"` for interactive components — these boundaries matter because the VFS is client-only state.
- Path alias `@/*` maps to `src/*`.
- Components: `PascalCase.tsx`; utilities: `kebab-case.ts`; tests: `__tests__/*.test.tsx` co-located with the component.
- The `node-compat.cjs` shim is `--require`d before Next.js to patch Node built-ins that Turbopack does not polyfill.
- Tailwind v4 is used — class-based styling only, no inline styles.
- shadcn/ui components live in `src/components/ui/`; do not modify them directly; add new ones with `npx shadcn@latest add <component>`.

### Database

- SQLite at `prisma/dev.db` (generated, not committed).
- Two models: `User` (email/password) and `Project` (messages JSON, data JSON, optional userId).
- After schema changes: `npx prisma migrate dev --name <description>` then `npx prisma generate`.
