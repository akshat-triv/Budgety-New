# Data model

## Client types

### `Transaction` (`src/types/transaction.types.ts`)

| Field | Type | Notes |
| --- | --- | --- |
| `type` | `'Credited' \| 'Debited'` | Income vs expense |
| `description` | `string` | Display name |
| `amount` | `number` | Absolute amount (sign via `type`) |
| `tag` | `string` | Category label (see tags below) |
| `date` | `string` | Date string used with `new Date(...)` |
| `transaction_id` | `string` | Client-generated via nanoid (13 chars, A–Z / 0–9) |
| `user_id` | `string` | Currently the user **email** |
| `id?` | `number` | Optional DB/serial style id |

`TransactionCard` defines a narrower local props type (no `transaction_id` / `user_id`) for display only.

### User (in `stores/user.ts`)

In-memory shape (not a shared types file):

```ts
{
  name: string;
  email: string;
  current: number;
  savings: number;
  investments: number;
} | null
```

Session: Supabase `Session` stored in Pinia and `localStorage` under `userSession`. Validity check uses `expires_at * 1000 > Date.now()`.

### Notifications (`src/types/application.types.ts`)

`NotificationTypes = 'success' | 'error' | 'info'` (UI also styles a `warning` class, unused by the type today).

## Supabase tables

Inferred from controller usage (no migrations live in this repo).

### `personal_info`

| Column (as used) | Role |
| --- | --- |
| `user_id` | Lookup key — **email** string |
| `user_name` | Display name |
| `current` | Liquid / current balance |
| `savings` | Savings bucket |
| `investments` | Investments / “Mutual Funds” in header UI |

Ops: `insert` on signup, `select * … eq('user_id').single()` on load/login, `update` partial or full profile.

### `transactions`

| Column (as used) | Role |
| --- | --- |
| Matches `Transaction` fields | Inserted as a whole object from the client |
| `created_at` | Used for `order(..., { ascending: false })` on fetch |
| `transaction_id` | Delete filter key |

`getAllTransactions` currently selects **all** rows ordered by `created_at` — there is no client-side `.eq('user_id', …)` filter. Multi-tenant correctness depends on Supabase RLS (or equivalent) being configured in the project dashboard; agents should not assume the client filters by user.

## Category tags

Defined in `AddNewTransaction.vue` options:

Housing, Food, Utilities, Transportation, Insurance, Debt Payments, Personal Care, Entertainment, Drinks & Ciggs, Clothing, Technology, Health Care, Child and Dependent Care, Gifts and Donations, Savings, Investments, Travel, Professional Services, Pet Care, Money.

Special tags for **balance logic** and **bar chart series**:

- **Savings** / **Investments** on a **Debited** transaction: decrease `current`, increase the matching bucket; also feed dedicated chart datasets (excluded from generic “expenses” series).
- Other debits: decrease `current` only; included in expense pie (by tag) and expenses bar series.
- **Credited**: increase `current`; feed income series on the bar chart.

## Balance update rules (create path)

Implemented in `AddNewTransaction.updateBalance` via `userStore.updateUserInfo` → `updateUserDetailsInDB`:

| Transaction | `current` | `savings` | `investments` |
| --- | --- | --- | --- |
| Debited + tag Savings | −amount | +amount | — |
| Debited + tag Investments | −amount | — | +amount |
| Debited + other tag | −amount | — | — |
| Credited | +amount | — | — |

Delete path does not undo these updates. Manual corrections use **Update Profile Details**.

## Currency

Display formatting uses `Intl` / `toLocaleString` with **`en-IN`** and **`INR`**. Stored amounts are plain numbers (no currency field).
