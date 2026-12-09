# Architecture

## Overview

Wealth Tracker is a client-rendered SPA. There is no custom backend: the browser talks to **Supabase** for authentication and Postgres tables. Vue owns UI and client state; controller modules wrap Supabase SDK calls.

## Boot sequence

1. `index.html` mounts `#app` and loads `src/main.ts`.
2. `createApp(App)` registers **Pinia** and **Vue Router**, imports global CSS (`assets/main.css` → `base.css`).
3. `App.vue` renders `<RouterView />` plus a global `NotificationContainer`.
4. On every navigation, `router.beforeEach` calls `userStore.loadUserSessionAndDetails()`:
   - No valid session → force `signin` (unless already there).
   - Valid session on `signin` → force `dashboard`.

## Routing

Router uses **`createWebHashHistory`** so static hosting works without server rewrite rules. Production Vite `base` is `/` (https://wealthtracker.akshattrivedi.dev/).

| Name | Path | Component |
| --- | --- | --- |
| `dashboard` | `/` | `views/DashboardView.vue` (eager) |
| `signin` | `/signin` | `views/LoginSignupView.vue` (lazy) |

## Layer responsibilities

### Views

Orchestrate page behavior: wire stores, controllers, and child components; own chart date-range state and aggregation; open modals / handle logout.

- **LoginSignupView** — login vs signup mode; calls `userController`; sets user + session; navigates to dashboard.
- **DashboardView** — loads transactions when `user` is set; infinite scroll list; pie/bar analytics; delete + profile modals.

### Components

Presentational and reusable controls. Prefer emitting events and using `v-model` over reaching into Pinia unless the component is clearly app-shell level (e.g. notifications).

### Pinia stores

| Store | File | State / API |
| --- | --- | --- |
| `user` | `stores/user.ts` | `user`, `userSession`; load/signout/update balances |
| `transactions` | `stores/transactions.ts` | list, pagination slice, date filter helper, add/delete |
| `app` | `stores/app.ts` | toast queue; auto-dismiss after 5s |

Stores may call controllers and `appStore.addNotification`. The transactions store also writes a `localStorage` key `transactions` on some mutations (primary source of truth for the list after login is still Supabase load).

### Controllers

| Module | Concerns |
| --- | --- |
| `transactionsController.ts` | Supabase client singleton; CRUD on `transactions` |
| `userController.ts` | Auth signup/login/signout; CRUD on `personal_info` |

`userController` imports the shared `supabase` client from `transactionsController`.

Controllers catch errors, `console.log` a short message, and return a notification-friendly result (or `null` / `[]` for read helpers).

## Typical data flows

### Login

```
LoginSignupView → loginExistingUser → getUserDetailsFromDB
  → userStore.setUser + setUserSession → router.push(dashboard)
  → guard / watch loads getAllTransactions → transactionStore.addTransactions(..., true)
```

### Add transaction

```
AddNewTransaction → saveNewTransactionInDB
  → notification → updateUserInfo (balances) → transactionStore.addTransactions([row])
```

### Delete transaction

```
DashboardView → AlertConfirmModal.openModal (Promise)
  → deleteTransactionFromDB → notification → transactionStore.deleteTransaction
```

Note: delete currently does **not** reverse balance adjustments; only create path updates balances.

## Cross-cutting UI

- **Notifications**: any layer can call `useAppStore().addNotification`; `NotificationContainer` is mounted once in `App.vue`.
- **Confirm / alert**: imperative API via component ref + `defineExpose`.
- **VueUse**: `useInfiniteScroll` (dashboard list), `onClickOutside` (dropdowns / profile), `useFocusWithin` (amount field Enter-to-eval).

## Build & deploy shape

GitHub Actions (`.github/workflows/deploy.yml`) on `main`: `npm install` → `npm run build` → upload `dist` → `peaceiris/actions-gh-pages`. Hash router + `base` path keep static hosting simple.
