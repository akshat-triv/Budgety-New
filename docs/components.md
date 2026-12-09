# Components

All under `src/components/` unless noted. Prefer extending these primitives over inventing parallel form controls.

## App shell & feedback

| Component | Role |
| --- | --- |
| `GlobalHeader.vue` | Brand title, balance chips (masked until revealed), profile menu (update / logout) |
| `NotificationContainer.vue` | Renders `app` store toasts; dismiss manually or after timeout |
| `AlertConfirmModal.vue` | Imperative confirm/alert; `openModal(message, alert?)` → Promise\<number\> (`1` / `0`) |
| `UpdateUserDetails.vue` | Modal form to patch name + balances |

## Transactions

| Component | Role |
| --- | --- |
| `AddNewTransaction.vue` | Inline form: type, description, amount, tag, date; persists + updates balances |
| `TransactionCard.vue` | Row UI: tag icon, description, date, INR amount, type pill, delete |

Amount field: when focused, **Enter** runs `eval` on the amount string (expression calculator). Treat carefully when changing that behavior.

## Form primitives

| Component | Role |
| --- | --- |
| `CommonInputWrapper.vue` | Label + slot for control |
| `TxtNumInput.vue` | Text / number / password; number keys restricted; `v-model` |
| `SelectInput.vue` | Filterable custom select + `DropDownList`; `onClickOutside` |
| `DropDownList.vue` | Option list UI for select |
| `DateInput.vue` | Date control used in forms and chart filters |
| `CommonButton.vue` | Primary button with optional `loading` / `disable` |

Pattern: wrap native/control UI in `CommonInputWrapper`; emit `update:modelValue`.

## Charts

| Component | Role |
| --- | --- |
| `CommonChartWrapper.vue` | Title, preset select, from/to dates, default slot for chart |
| `PieChart.vue` | vue-chartjs Pie; expense-by-tag |
| `BarGraph.vue` | Grouped/multi-series bar for expenses / income / savings / investments |

Parents pass computed `labels` + `data`. Chart.js plugins registered inside each chart SFC.

## Icons (`components/icons/`)

Vue SFCs used as `<component :is="...">` or direct imports. `TransactionCard` maps `tag` → icon; unknown tags render no icon. When adding a category:

1. Add the string to `AddNewTransaction` `options-list`.
2. Add or reuse an icon SFC and extend the `TransactionIcon` computed map.
3. Optionally assign a pie chart color (pie uses a fixed palette by index).

## Styling conventions

- **Scoped SCSS** with nested BEM-like suffixes (`&-wrapper`, `&-icon`).
- Colors/shadows from `--vt-c-*` / `--vt-shadow-*` in `assets/base.css`.
- Brand accent is green (`--vt-c-brand`); success/error/info align with green/red/blue tokens.
- Global spinner utilities live in `assets/main.css`.
- Modal enter/leave: shared `.fade` / `.fade-scale` transitions (defined on `AlertConfirmModal`, reused by profile modal).

## Views (not under `components/`)

| View | Layout idea |
| --- | --- |
| `LoginSignupView` | Split screen: artwork (`MountainAnimation`) + form (“Wealth Tracker”) |
| `DashboardView` | Header + ~75% transaction column + analytics column |

Keep heavy aggregation logic in the view (or extract to composables) rather than inside chart SFCs.
