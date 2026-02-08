# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A full-stack web application built on **Bun** with **React 19**, **TypeScript**, and **Tailwind CSS 4**. Uses Bun's built-in `Bun.serve()` with HTML imports — no Vite, Webpack, or Express needed.

## Commands

```bash
bun install          # Install dependencies
bun dev              # Development server with HMR (localhost:3000)
bun start            # Production server
bun run build        # Production build to dist/
bun test             # Run tests (bun:test)
```

## Architecture

**Backend** (`src/index.ts`): Bun HTTP server using `Bun.serve()` with route-based API endpoints and a catch-all route that serves the React frontend via HTML import.

**Frontend**: `src/index.html` → `src/frontend.tsx` (React bootstrap) → `src/App.tsx` (main component). Bun's bundler handles TSX transpilation and CSS bundling automatically from HTML imports.

**Path alias**: `@/*` maps to `./src/*` (configured in tsconfig.json).

## Bun-First Development

Always prefer Bun APIs over Node.js/third-party equivalents:

- `Bun.serve()` not Express — supports routes, WebSockets, HTTPS
- `bun:sqlite` not better-sqlite3
- `Bun.redis` not ioredis, `Bun.sql` not pg
- `Bun.file` over `node:fs` readFile/writeFile
- `Bun.$\`cmd\`` instead of execa
- Bun auto-loads `.env` — no dotenv needed
- `bun test` with `import { test, expect } from "bun:test"` — no Jest/Vitest
- `bunx` instead of `npx`

## Key Patterns

- HTML files import `.tsx`/`.jsx`/`.css` directly; Bun bundles them automatically
- Development mode uses `bun --hot` for server HMR and browser console forwarding
- Tailwind is integrated via `bun-plugin-tailwind` (configured in `bunfig.toml`)
