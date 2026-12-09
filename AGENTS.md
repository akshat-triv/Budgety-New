# AGENTS.md

Guidance for AI agents and contributors working in this repository.

## Project summary

**Budgety / Wealth Tracker** (`package.json` name: `my-transactions`) is a Vue 3 personal finance web app. Users sign up/log in, track credited/debited transactions with category tags, maintain current/savings/investments balances, and view expense analytics (pie + bar charts).

Stack: **Vue 3** (Composition API + `<script setup>`), **TypeScript**, **Vite**, **Pinia**, **Vue Router**, **Supabase** (auth + Postgres), **Chart.js** / **vue-chartjs**, **VueUse**, **Sass/SCSS**.

Deployed via Actions to **https://wealthtracker.akshattrivedi.dev/** (`base` path `/` in production).

## Existing functionality

- **Auth**: Email/password signup and login via Supabase Auth; session persisted in `localStorage` (`userSession`); route guard redirects unauthenticated users to `/signin`.
- **Profile**: Name + three balances (current, savings, investments) stored in Supabase `personal_info`; editable via header menu modal.
- **Transactions**: Create (typed tags + nanoid id), list with infinite scroll (10 per page), delete with confirm modal; persisted in Supabase `transactions` and mirrored in Pinia.
- **Balance updates**: Debits reduce current; Savings/Investments tags also bump those buckets; credits increase current.
- **Analytics**: Expense-ratio pie chart (by tag, date presets); expenses bar chart (income / expenses / savings / investments by month).
- **UX**: Toast notifications (`app` store), hide/show balances, category icons on cards, INR formatting (`en-IN`).

## Architecture (mental model)

```
Views (router) → Components → Pinia stores → Controllers → Supabase
                                      ↘ app store (toasts)
```

| Layer | Location | Role |
| --- | --- | --- |
| Entry | `src/main.ts`, `src/App.vue` | Pinia + router; global `NotificationContainer` |
| Routes | `src/router/index.ts` | Hash history; `dashboard` `/`, `signin` `/signin`; auth `beforeEach` |
| Views | `src/views/` | Page-level composition only |
| Components | `src/components/` (+ `icons/`) | UI; forms, charts, modals, header |
| Stores | `src/stores/` | Client state: `user`, `transactions`, `app` |
| Controllers | `src/*Controller.ts` | Supabase I/O; return `{ type, message, data? }` |
| Types | `src/types/` | Shared TS types |
| Styles | `src/assets/` | Design tokens (`--vt-c-*`), global layout |

Do **not** put Supabase calls in components when a controller already exists—extend the controller and call it from the store/view.

Deeper detail: [`docs/architecture.md`](docs/architecture.md), [`docs/data-model.md`](docs/data-model.md).

## Code style

- **Vue**: Prefer `<script setup lang="ts">` and Composition API. Props via `defineProps` / typed objects; events via `defineEmits`. Use `v-model` (`modelValue` + `update:modelValue`).
- **Imports**: Use `@/` alias for `src/` (configured in Vite + `tsconfig.app.json`).
- **Formatting**: Prettier — `singleQuote: true`, `endOfLine: "auto"`. ESLint: Vue 3 essential + TS + Prettier.
- **Styles**: Scoped SCSS on components; BEM-ish nested selectors (e.g. `.transaction-card { &-icon { ... } }`). Prefer CSS variables from `base.css` (`--vt-c-text-1`, `--vt-c-brand`, `--vt-shadow-*`). Root `html { font-size: 62.5% }` — sizes in `rem` assume **1rem ≈ 10px** at desktop.
- **Currency / locale**: Format money with `en-IN` / `INR` unless deliberately changing product locale.
- **Naming**: PascalCase Vue SFCs; Pinia stores `useXStore`; controllers export async functions; kebab-case in templates for multi-word components is fine (project mixes both).

## Patterns to follow

1. **Controller result shape** — Auth/DB helpers typically return `{ type: NotificationTypes, message: string, data?: ... }` (`success` | `error` | `info`). Callers push UX via `useAppStore().addNotification(message, type)`.
2. **Optimistic / local sync** — After a successful DB write, update Pinia (`addTransactions`, `deleteTransaction`, `setUser` / `updateUserInfo`). Do not leave UI depending only on a refetch unless intentional.
3. **Session** — `userStore.setUserSession` writes `localStorage`; `loadUserSessionAndDetails` checks `expires_at` then loads `personal_info`.
4. **Modals** — Confirm flow: ref + `defineExpose({ openModal })` returning a Promise (`AlertConfirmModal`). Profile modal: parent owns `modalActive`, child emits `close-modal`. Teleport to `#app` when needed.
5. **Charts** — Parent view computes `{ labels, data }`; presentational chart components only render Chart.js; date controls live in `CommonChartWrapper`.
6. **Icons** — One SFC per icon under `components/icons/`; map tags → icon components in `TransactionCard` (extend the map when adding tags).
7. **New tags** — Add to `AddNewTransaction` options list **and** icon mapping in `TransactionCard` (and chart aggregation will pick them up automatically for debits).

## Commands

```sh
npm install
npm run dev          # Vite on port 3000
npm run build        # type-check + production build
npm run type-check
npm run lint
npm run test:unit
```

## Agent do / don't

**Do**

- Match existing Composition API + Pinia + controller layering.
- Reuse `TxtNumInput`, `SelectInput`, `DateInput`, `CommonButton`, `CommonInputWrapper`.
- Keep secrets out of new code: prefer `import.meta.env` for Supabase URL/key (see docs); do not paste new credentials into the repo.
- Preserve hash routing and production `base` (`/`) unless deployment is intentionally changed.

**Don't**

- Dig through `node_modules/`, `cypress/` fixtures/videos, or `dist/` for product behavior—use `package.json` and `src/`.
- Introduce a second state library or replace Pinia without an explicit request.
- Add large markdown/docs beyond what was asked; prefer updating `AGENTS.md` / `docs/` in place.
- Bypass the auth guard or store session without going through `user` store helpers.

## Docs index

| Doc | Purpose |
| --- | --- |
| [`docs/architecture.md`](docs/architecture.md) | Layers, routing, data flow |
| [`docs/data-model.md`](docs/data-model.md) | Types, Supabase tables, balance rules |
| [`docs/components.md`](docs/components.md) | Component map and UI conventions |
| [`docs/development.md`](docs/development.md) | Setup, scripts, deploy, env |
