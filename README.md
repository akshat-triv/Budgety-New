# Budgety (Wealth Tracker)

Personal finance web app for tracking income and expenses, maintaining current / savings / investments balances, and viewing spending analytics.

**Live app:** [https://wealthtracker.akshattrivedi.dev/](https://wealthtracker.akshattrivedi.dev/)

## Features

- Email/password auth via Supabase
- Create, list, and delete transactions with category tags
- Current, savings, and investments balances (INR)
- Expense-ratio pie chart and monthly income/expenses bar chart
- Infinite-scroll transaction list, toast notifications, hide/show balances

## Stack

Vue 3 · TypeScript · Vite · Pinia · Vue Router · Supabase · Chart.js · Sass

## Getting started

```sh
npm install
npm run dev
```

Dev server runs on [http://localhost:3000](http://localhost:3000).

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite with HMR |
| `npm run build` | Type-check and production build |
| `npm run preview` | Preview the production build |
| `npm run type-check` | Run `vue-tsc` |
| `npm run lint` | ESLint |
| `npm run test:unit` | Vitest unit tests |
| `npm run test:e2e` | Cypress against the production preview |
| `npm run test:e2e:dev` | Cypress against the Vite dev server |

## Deployment

Built and published on push to `main` (base path `/`, live at https://wealthtracker.akshattrivedi.dev/). See `.github/workflows/deploy.yml`.

## Docs

| Doc | Purpose |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | Layers, routing, data flow |
| [docs/data-model.md](docs/data-model.md) | Types, tables, balance rules |
| [docs/components.md](docs/components.md) | Component map and UI conventions |
| [docs/development.md](docs/development.md) | Setup, env, deploy details |
| [AGENTS.md](AGENTS.md) | Guidance for contributors and AI agents |
