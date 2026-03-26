# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Happy Coder is a mobile and web client for Claude Code & Codex with end-to-end encryption. It's a TypeScript monorepo using Yarn 1.22 workspaces with 6 packages:

- **happy-app** — React Native (Expo SDK 55) mobile/web UI with Tauri desktop variant
- **happy-cli** — CLI wrapper around Claude Code/Codex with daemon management (published as `happy-coder` on npm)
- **happy-server** — Fastify 5 backend with PostgreSQL (Prisma ORM), Redis, Socket.IO
- **happy-agent** — Remote agent control CLI for creating/sending/monitoring sessions
- **happy-wire** (`@slopus/happy-wire`) — Shared Zod schemas for wire contracts between all packages
- **happy-app-logs** — Centralized log server

## Common Commands

### Setup & Install
```bash
yarn install          # Installs all packages; postinstall builds happy-wire and patches pglite-prisma
```

### Running Locally
```bash
yarn cli              # Run CLI via tsx (yarn workspace happy cli)
yarn web              # Run web app (yarn workspace happy-app web)
yarn app-logs         # Run log server
```

### Per-Package Commands

**happy-cli** (`packages/happy-cli`):
```bash
yarn build            # pkgroll bundle (ESM + CJS + types)
yarn dev              # Run with tsx
yarn test             # Build + vitest
yarn test:integration # Integration tests (make real API calls, no mocking)
```

**happy-server** (`packages/happy-server`):
```bash
yarn standalone:dev   # Recommended: local dev with PGlite (no Docker needed)
yarn dev              # Dev with external Postgres/Redis (requires .env)
yarn test             # vitest
yarn migrate          # Run Prisma migrations
yarn db               # Start local PostgreSQL via Docker
yarn redis            # Start Redis via Docker
```

**happy-app** (`packages/happy-app`):
```bash
yarn start            # Expo dev server
yarn ios              # iOS simulator
yarn android          # Android emulator
yarn web              # Web browser
yarn test             # vitest
yarn typecheck        # tsc validation
```

**happy-wire** (`packages/happy-wire`):
```bash
yarn build            # pkgroll bundle
yarn test             # Build + vitest
```

**happy-agent** (`packages/happy-agent`):
```bash
yarn build            # pkgroll bundle
yarn dev              # Run with tsx
yarn test             # Build + vitest
yarn test:integration # Integration tests
```

### Environment Management
```bash
yarn env:new          # Create new dev environment
yarn env:up           # Spin up environment (Docker containers)
yarn env:down         # Tear down environment
yarn env:server       # Run server in environment context
yarn env:web          # Run web in environment context
yarn env:cli          # Run CLI in environment context
```

### Release
```bash
yarn release          # Interactive release target selection (happy-cli, happy-server, happy-agent, happy-wire)
```

## Architecture

### Communication Flow

The system uses **Socket.IO** (`/v1/updates`) for real-time sync between all clients. Messages are **end-to-end encrypted** (TweetNaCl/libsodium) client-side before transmission — the server never sees plaintext code.

**Optimistic concurrency**: All versioned fields require `expectedVersion` to prevent overwrites. Remote control uses **RPC over WebSocket**, not REST.

### CLI Architecture

- Entry point: `packages/happy-cli/src/index.ts`
- The CLI spawns a **detached background daemon** for session management and remote control
- Daemon exposes a local HTTP control server on `127.0.0.1` only (endpoints: `/session-started`, `/list`, `/stop-session`, `/spawn-session`, `/stop`)
- Daemon state persisted in `daemon.state.json` (PID, port, version); version mismatch triggers auto-update
- Session resumption (`--resume`) creates a NEW session ID with complete history copy
- File-based logging in `~/.happy/logs/`

### Server Architecture

- Fastify API with Zod validation
- Auth: challenge-response with TweetNaCl signatures
- Database: PostgreSQL via Prisma ORM; supports PGlite for local dev
- Event bus: Redis pub-sub for presence and activity
- Blob storage: S3/MinIO for avatars and uploads
- Folder hierarchy: `sources/app` (API routes) → `sources/modules` (business logic) → `sources/services` (infrastructure) → `sources/utils`

### Wire Protocol (happy-wire)

Centralized package prevents schema drift. Key exports: `SessionMessageContentSchema`, `SessionMessageSchema`, `sessionEventSchema`, `sessionEnvelopeSchema`, `createEnvelope()`. All dependent packages use `^0.1.0` version constraint. **Must be built first** (handled by postinstall).

### App Architecture

- Expo Router for file-based routing (`sources/app/`)
- Unistyles for cross-platform theming
- Auth in `sources/auth/`, sync layer in `sources/sync/`
- i18n with `t()` function across 9 languages

## Code Style & Conventions

- **TypeScript strict mode** across all packages
- **happy-server uses 4-space indentation** (other packages use standard)
- All server imports use `@/` prefix aliased to `./sources/`
- happy-cli uses `@/*` → `./src/*`; happy-app uses `@/*` → `./sources/*`
- Test framework: **vitest** everywhere; test files are `*.test.ts` and `*.integration.test.ts`
- happy-cli integration tests make real API calls — no mocking
- Build tool for libraries: **pkgroll** (ESM + CJS + types output)

## Critical Rules (from package-level CLAUDE.md files)

**happy-app**:
- Always use `t(...)` for all user-visible strings
- Never use React Native `Alert`; use `@sources/modal/index.ts` instead
- Always apply layout width constraints from `@/components/layout`
- Use Unistyles, not inline styles for expo-image

**happy-server**:
- All operations must be **idempotent**
- Use `inTx()` for database transactions (auto-retries on serialization failure)
- Use `afterTx()` for event emission after commit
- Never create Prisma migrations manually

## CI

- **cli-smoke-test.yml**: Runs on `packages/happy-cli/**` changes; tests on Linux + Windows (Node 20, 24)
- **typecheck.yml**: Runs on `packages/happy-app/**` changes; `yarn workspace happy-app typecheck`
