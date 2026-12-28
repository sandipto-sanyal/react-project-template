# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` — Vite dev server.
- `npm run build` — runs `tsc -b` (the only typecheck step in the project) then `vite build`. **The build writes to `ui_dist` and `emptyOutDir` clears that folder first.** Only run it when the user wants the Flask backend's UI assets replaced.
- `npm run lint` — oxlint. It does not typecheck. The current code reports warnings (e.g. fast-refresh exports, unused parameters), so treat warnings as pre-existing unless you touched that code.
- `npm run preview` — serves the built output.
- Typecheck alone: `npx tsc -b`.
- There is no test runner or test script in this repo, so there is no way to run a single test.
- Add shadcn components with `npx shadcn add <name>` (config in `components.json`).

## Architecture

**Two source roots.** The `@` alias points at the repo root (`vite.config.ts` and `tsconfig*.json` `paths`), not at `src/`. So `@/components/ui/button` resolves to root `components/ui/`, and `@/src/...` is needed to reach app code. `components/` and `lib/utils.ts` are shadcn output at the root (per `components.json`); app code lives in `src/`.

**Entry and routing.** `src/main.tsx` mounts `src/App.tsx`, which wraps everything in `BrowserRouter`, defines the routes, and renders the `NavLink` navigation. Pages are in `src/pages/`, and a page is wired up by adding it to `App.tsx`. There is no shared layout or state management beyond per-page React state.

**Backend coupling.** This frontend is one half of a pair. The Flask backend is a sibling project (`sample_flask_project`, outside this repo) and the frontend expects it at `VITE_API_BASE_URL` (`.env`, currently `http://127.0.0.1:5000`).
- HTTP: `src/lib/http/client.ts` exports a configured axios instance as the default export `api`. It sets `baseURL` from `VITE_API_BASE_URL`, `withCredentials: true`, and a default `Content-Type: application/json`. For multipart uploads, the JSON header must be overridden, since upload pages post through this instance.
- WebSocket: pages that need realtime messaging open `VITE_WS_BASE_URL` (`…/ws`), mapping `http` to `ws` in code. They send `{ message }` JSON and display the reply's `server_message` or `message` field. The server only accepts JSON objects.

**UI stack.** Tailwind v4 via `@tailwindcss/vite` (no tailwind config file), shadcn in the `base-nova` style, built on `@base-ui/react` primitives (not Radix), `lucide-react` icons, `cn` helper from `lib/utils.ts`, and the Geist font via `@fontsource-variable/geist`.

**TypeScript.** `tsconfig.app.json` covers `src/` only and enables `noUnusedLocals`, `noUnusedParameters`, and `verbatimModuleSyntax`. Type-only imports need `import type` (or the inline `type` modifier).

## Things that will mislead you

- The README's Axios section is stale. It shows `import { http, setAuthToken, ApiError } from "@/lib/http"`, which does not exist. The real export is the default `api` from `@/src/lib/http/client`.
- The README's "Expanding the Oxlint configuration" section describes type-aware linting, which is not enabled in `.oxlintrc.json`.
- `.env` is tracked in git. It currently holds only local URLs, but don't add secrets to it.

# Instruction while creating new Pages
- Always use ShadCn components. If not present install them
- Always use tailwind classes. No inline styling.