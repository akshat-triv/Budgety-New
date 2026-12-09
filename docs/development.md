# Development

## Prerequisites

- Node.js compatible with the repo’s Vite 7 / Vue 3 toolchain
- npm (lockfile present; note `.gitignore` currently ignores `package-lock.json`)

## Setup

```sh
npm install
npm run dev
```

Dev server: **port 3000** (`vite.config.ts`). App title in HTML: **Wealth Tracker**.

## Scripts (`package.json`)

| Script | What it does |
| --- | --- |
| `dev` | Vite HMR |
| `build` | `type-check` + `build-only` in parallel (`npm-run-all`) |
| `build-only` | `vite build` → `dist/` |
| `preview` | Preview production build |
| `type-check` | `vue-tsc` with `tsconfig.vitest.json` |
| `lint` | ESLint on Vue/TS/JS (respects `.gitignore`) |
| `test:unit` | Vitest, jsdom, root `src/` |
| `test:e2e` / `test:e2e:dev` | Cypress against preview or Vite on `:4173` |

Path alias: `@` → `src/` (Vite + `tsconfig.app.json`).

## Tooling config

- **ESLint**: `.eslintrc.cjs` — `plugin:vue/vue3-essential`, TS, Prettier; Cypress override for e2e files.
- **Prettier**: `.prettierrc.json` — single quotes.
- **TypeScript**: project references style (`tsconfig.json`, `tsconfig.app.json`, `tsconfig.config.json`, `tsconfig.vitest.json`).
- **Editor**: `.vscode/extensions.json` recommends Volar-oriented Vue tooling.

## Environment & Supabase

The Supabase URL and client key are currently **hardcoded** in `src/transactionsController.ts`. Prefer migrating to Vite env vars, for example:

```ts
const supabaseUrl = import.meta.env.VITE_SUPABASE_URL;
const supabaseKey = import.meta.env.VITE_SUPABASE_ANON_KEY;
```

Use a `.env.local` (gitignored via `*.local`) for local secrets. Only publishable/anon keys belong in a frontend app; never commit service-role keys.

Auth session persistence is entirely client-side (`localStorage`). Clearing site data signs the user out from the app’s perspective.

## Deployment

- Workflow: `.github/workflows/deploy.yml` on push to `main`.
- Build artifact: `./dist`.
- Host: GitHub Pages via `peaceiris/actions-gh-pages`.
- Production asset base: `/` (live at https://wealthtracker.akshattrivedi.dev/).

Because of hash history (`#/…`), deep links work without Pages SPA fallbacks.

## Scope notes for agents

- Product code lives under `src/`. Treat `node_modules/`, Cypress recordings, and build output as non-source.
- README is still largely the Vue + Vite template; prefer this `docs/` folder and root `AGENTS.md` for project-specific behavior.
- Package name (`my-transactions`) and UI brand (`Wealth Tracker`) / repo folder (`Budgety-New`) differ—use UI copy when changing user-facing strings.
