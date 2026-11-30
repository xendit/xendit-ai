# Migrating to the latest integration stack

## When to use this guide

Use it when the user has an existing integration on a legacy Xendit API and wants to move it to the current stack, or when you find legacy endpoints in their codebase.

Legacy APIs still work, but new channels, regions and features only ship on the current stack. Never use a legacy API for new work. Migrate legacy usage only when the user asks for it or agrees to it.

## Important Rules

IMPORTANT: A migration is not a field rename. Object models, webhook event names and payloads, and ID prefixes all change. Restructure the code, and delete logic that has no equivalent (for example anything built on `payment_method.expired`).

IMPORTANT: Migrate in test mode first. Test and live resources are separate, so nothing created in test mode carries over to live mode.

IMPORTANT: Cut over webhooks deliberately. Keep handlers for legacy events running until all in-flight legacy payments have settled, and register the new handlers before you switch creation calls to the new API. Remember that events can be duplicated, out of order or late.

IMPORTANT: Before writing migration code, fetch the remote guide for the product being migrated (links below, with the `.md` extension). They hold the full field mappings. This file only holds the decision map and the traps.

IMPORTANT: Amounts are not in minor units for the Payments and Sessions APIs. Do not "fix" amounts while migrating.

## Find the right migration

Search the codebase for the legacy endpoints and pick the matching row.

| If the code uses...                                                                                                                       | Move to                                                                        | Remote guide                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `/ewallets`, `/qr_codes`, `/callback_virtual_accounts`, `/direct_debits`, `/fixed_payment_code`, `/payment_codes`, `/credit_card_charges` | Payments API (`/v3/payment_requests`, `/v3/payment_tokens`)                    | [Direct per-method APIs → Payments API](https://docs.xendit.co/docs/migrate-direct-per-method-apis-to-v3.md)    |
| Payment API v2 (`/payment_requests`, `/v2/payment_methods`)                                                                               | Payments API (`/v3/payment_requests`, `/v3/payment_tokens`)                    | [Payment API v2 → Payments API](https://docs.xendit.co/docs/migrate-payment-api-v2-to-v3.md)                    |
| Invoices / Payment Links (`/v2/invoices`)                                                                                                 | Payment Sessions (`/sessions`, `mode: PAYMENT_LINK`)                           | [Invoices → Payment Sessions](https://docs.xendit.co/docs/migrate-to-payment-session.md)                        |
| Subscriptions v1 (`/recurring/plans` with `api-version: 2022-04-10`)                                                                      | Subscriptions `api-version: 2026-01-01`, plus Sessions for new payment methods | [Subscriptions v1 → v2](https://docs.xendit.co/docs/migrate-from-legacy-subscriptions-to-new-subscriptions.md)  |
| Cards client SDK (`xendit.js`)                                                                                                            | Xendit Components (Sessions `mode: COMPONENTS`)                                | [Components overview](https://docs.xendit.co/docs/components-overview.md)                                       |
| XenPlatform `POST /v2/accounts`                                                                                                           | Accounts API v3 (`POST /v3/accounts`)                                          | [Accounts API V3 migration](https://docs.xendit.co/docs/xenplatform-v3-api-migration-guide.md)                  |
| XenPlatform `OWNED` sub-accounts, or sub-accounts used as your own branches                                                               | Re-onboarding or standalone accounts (business decision, not just code)        | [XenPlatform migration guide](https://docs.xendit.co/docs/xp-migration-guide.md)                                |

The full index of migration pages is at `https://docs.xendit.co/docs/migrating-to-xendit-s-latest-payments-stack.md`. It does not list a Payouts migration. If the user asks about one, tell them there is no published guide and use `./payouts.md` for the current API.

## Payments: direct per-method APIs and Payment API v2 → Payments API

In v3 a Payment Request stands alone. You pass a top-level `channel_code` and `channel_properties`, and declare intent with `type`. A Payment Token is optional and is only created when you need to save a payment method.

### `type` replaces implicit intent

| Intent                                                                             | v3 call                                                               |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| One-time payment                                                                   | `POST /v3/payment_requests` with `type: "PAY"`                        |
| Pay and save the payment method                                                    | `POST /v3/payment_requests` with `type: "PAY_AND_SAVE"`               |
| Charge a saved method                                                              | `POST /v3/payment_requests` with `type: "PAY"` and `payment_token_id` |
| Open code that accepts multiple payments (static QR, open VA, retail outlet code)  | `POST /v3/payment_requests` with `type: "REUSABLE_PAYMENT_CODE"`      |
| Link or save a method with no charge                                               | `POST /v3/payment_tokens`                                             |

IMPORTANT: The v2 `type` field lived on the nested `payment_method` and meant the channel family (`EWALLET`, `CARD`). The v3 `type` is on the Payment Request and means intent. They are unrelated.

### Common field changes

| Legacy                                                               | v3                                                                      |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `external_id`                                                        | `reference_id`                                                          |
| `amount`                                                             | `request_amount` (confirm against the Create Payment Request reference) |
| Nested `payment_method.<family>.channel_code` / `channel_properties` | Top-level `channel_code` and `channel_properties`                       |
| `payment_method_id` (`pm-`)                                          | `payment_token_id` (`pt-`)                                              |
| Per-request `callback_url`                                           | Removed. Webhook URLs are set on the dashboard.                         |
| `success_redirect_url` / `failure_redirect_url`                      | `channel_properties.success_return_url` / `failure_return_url`          |
| Channel code with country prefix (`ID_DANA`)                         | Channel code without it (`DANA`). Look it up, do not guess.             |
| Not present                                                          | `country` (required)                                                    |

Look up valid `channel_code` values and their `channel_properties` in the [channel data finder](https://doc-widget.xendit.co/channel-data-finder/) or the channel data reference in `./payments.md`. Do not invent them.

### Actions

Legacy per-channel response fields (`qr_string`, `virtual_account_number`, `mobile_web_checkout_url`, `url_type`, `action`) become the standard `actions` array. Follow the action handling rules in `./payments.md`.

| v3 action type        | Meaning                                                    |
| --------------------- | ---------------------------------------------------------- |
| `REDIRECT_CUSTOMER`   | Send the customer to a URL to authenticate                 |
| `PRESENT_TO_CUSTOMER` | Show a value to the customer (QR, VA number, payment code) |

### IDs and saved methods

- Existing saved payment methods can be reused as tokens by swapping the prefix `pm-` for `pt-`, keeping the rest of the ID. Update stored references (database columns, customer profiles, recurring schedules) before switching charge calls to `payment_token_id`.
- Direct per-method charge IDs change prefix, for example `ewc-`, `qr_`, `ddpy-` → `py-`. Payment Requests use `pr-`. Do not assume a legacy ID can be fetched from a v3 endpoint.
- Legacy card `token_id` values must be migrated to `payment_token_id`. Tell the user to contact Xendit support (`help@xendit.co`) for existing card tokens.

### Statuses

| v2                 | v3                                                                     |
| ------------------ | ---------------------------------------------------------------------- |
| `REQUIRES_ACTION`  | `REQUIRES_ACTION`, or `ACCEPTING_PAYMENTS` for `REUSABLE_PAYMENT_CODE` |
| `AWAITING_CAPTURE` | `AUTHORIZED`                                                           |
| Not present        | `CANCELED`, `EXPIRED`                                                  |

### Webhooks

| Legacy                     | v3                                                                            |
| -------------------------- | ----------------------------------------------------------------------------- |
| `payment.succeeded`        | `payment.capture`                                                             |
| `payment.failed`           | `payment.failure`                                                             |
| Not present                | `payment.authorization` (cards with manual capture), `payment_request.expiry` |
| `payment_method.activated` | `payment_token.activation`                                                    |
| `payment_method.failed`    | `payment_token.failure`                                                       |
| `payment_method.expired`   | `payment_token.expiry`. No equivalent for one-time payments.                  |

IMPORTANT: In v2, `payment_method.expired` fired right after every successful one-time payment because the one-time method was retired. It was not an error. v3 does not create a token for `type: "PAY"`, so delete any alerting, retry or reconciliation logic built on that event. Use the `payment.*` events as the source of truth for the outcome.

IMPORTANT: v3 requires the `api-version` header (see `./payments.md` for the value).

### Per-channel notes

- **eWallets**: closest to v3. `checkout_method: ONE_TIME_PAYMENT` → `PAY`, `TOKENIZED_PAYMENT` → `PAY_AND_SAVE`.
- **QR codes**: `DYNAMIC` → `PAY`. `STATIC` → `REUSABLE_PAYMENT_CODE` (omit the amount).
- **Virtual accounts**: closed or single-use → `PAY`. Open VA → `REUSABLE_PAYMENT_CODE`. `bank_code` → `channel_code`, `name` → `channel_properties.display_name`. The VA number comes back in `actions`.
- **Retail outlets**: use `REUSABLE_PAYMENT_CODE` for both ID and PH, even for legacy single-use codes, because the code accepts payment until expiry. The payment code comes back in `actions` as `PRESENT_TO_CUSTOMER`.
- **Direct debit**: the three legacy calls (`/linked_account_tokens`, `/payment_methods`, `/direct_debits`) collapse into `POST /v3/payment_tokens` to link, then `POST /v3/payment_requests` with `payment_token_id` to charge. OTP is handled through `actions`, not `validate_otp`.
- **Cards**: the largest change.
  - Browser tokenization with `xendit.js` → Xendit Components through a Session. See `./components.md`.
  - Merchants with full PAN handling can send `channel_properties.card_details` directly on the Payment Request.
  - Authorize-then-capture (two calls) → `capture_method: "MANUAL"` plus `POST /v3/payments/{id}/capture`.
  - Zero-amount card verification → a Payment Request with `type: "VERIFY_PAYMENT_METHOD"`. Check the card verification guide for details.
  - `should_authenticate` → `channel_properties.skip_three_ds`, with the boolean inverted.
  - Recurring flags move into `channel_properties` as `card_on_file_type`, `transaction_sequence` and `network_transaction_id`.

## Invoices / Payment Links → Payment Sessions

Use `POST /sessions` with `mode: "PAYMENT_LINK"`. This is the drop-in hosted-page replacement. Use `mode: "COMPONENTS"` instead if the user wants their own embedded checkout. See `./sessions.md`.

| Legacy invoice                                  | Payment Session                                                  |
| ----------------------------------------------- | ---------------------------------------------------------------- |
| `POST /v2/invoices`                             | `POST /sessions`                                                 |
| `GET /v2/invoices/{id}`                         | `GET /sessions/{payment_session_id}`                             |
| `external_id`                                   | `reference_id`                                                   |
| `id`                                            | `payment_session_id` (prefix `ps-`)                              |
| `payer_email` / `customer`                      | `customer` object or `customer_id`                               |
| `invoice_duration` (seconds)                    | `expires_at` (ISO 8601 timestamp)                                |
| `payment_methods`                               | `allowed_payment_channels` (omit to show all activated channels) |
| `fees`                                          | `items` entries with `type: FEE`                                 |
| `success_redirect_url` / `failure_redirect_url` | `success_return_url` / `cancel_return_url`                       |
| `mid_label`                                     | `channel_properties.cards.mid_label`                             |
| `should_authenticate_credit_card`               | `channel_properties.cards.skip_three_ds`                         |
| Not present                                     | `session_type` (required): `PAY`, `SAVE` or `SUBSCRIPTION`       |
| Not present                                     | `mode` (required): `PAYMENT_LINK` or `COMPONENTS`                |

| Invoice status    | Session status |
| ----------------- | -------------- |
| `PENDING`         | `ACTIVE`       |
| `PAID`, `SETTLED` | `COMPLETED`    |
| `EXPIRED`         | `EXPIRED`      |
| Not present       | `CANCELED`     |

Traps:

- `amount` must be greater than zero for `PAY` and `SUBSCRIPTION`, and exactly zero for `SAVE`. Copying a `PAY` payload into a `SAVE` request fails with `INVALID_AMOUNT`.
- `customer` or `customer_id` is required for `SAVE`, `SUBSCRIPTION`, and `allow_save_payment_method` of `OPTIONAL` or `FORCED`. Legacy invoices did not require it, so plan to collect it.
- Webhooks change from `invoice paid` / `invoice expired` to `payment_session.completed` / `payment_session.expired`. Also subscribe to `payment.capture` and `payment.failure`. Invoices never reported failed attempts, but Sessions do through `payment.failure`.
- Fulfil orders on `payment.capture`, not on the session event. The session status says whether checkout finished. The Payment status says whether money moved.

## Subscriptions v1 → v2

There are two paths. Pick by whether the customer already has a Payment Token.

| Situation                                                                               | Do this                                                                                                                |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| New customer, no saved payment method                                                   | `POST /sessions` with `session_type: "SUBSCRIPTION"`. Xendit collects the method and creates the plan after linking.   |
| Customer already has a valid token (`pt-`, or a legacy `pm-` ID with the prefix swapped) | `POST /recurring/plans` with `api-version: 2026-01-01` and the `payment_tokens` parameter.                             |

Changes:

- Set `api-version: 2026-01-01`. v1 used `2022-04-10`. The versions are not compatible, and a subscription must be managed with the version it was created with. Track the version per subscription during the migration. See `./subscriptions.md`.
- `payment_methods` → `payment_tokens` (`[{ "payment_token_id": "pt-...", "rank": 1 }]`).
- `actions.url` is removed. The hosted page or Components key comes back from the Session as `payment_link_url` or `components_sdk_key`.
- `recurring_action` is removed. Behavior defaults to payment. Delete code that sets or reads it for any other purpose.
- `notification_config.recurring_created`, `recurring_succeeded` and `recurring_failed` collapse into one `notification_channels` array. If the user sends different channels per event, confirm the new behavior with them before cutting over.
- `immediate_action_type` is removed. For an initial payment, either set `immediate_payment: true` on the plan, or use a `PAY_AND_SAVE` flow to take the first payment and create the token, then create the plan from that token.
- Webhooks: `recurring.plan.*` and `recurring.cycle.*` keep their names but the payloads differ. Add `payment.capture` and `payment.failure` for the payment itself. Treat `recurring.*` as the subscription lifecycle and `payment.*` as the transaction outcome.

## Cards client SDK (`xendit.js`) → Components

Card tokenization in the browser moves to Xendit Components. The server creates a Session with the flow it wants (`PAY` or `PAY_AND_SAVE` for cards), passes `components_sdk_key` to the client, and the client initializes the Components UI. Do not carry over `xendit.js` token handling. See `./sessions.md` and `./components.md`.

## XenPlatform

Two separate migrations. Identify which one applies before touching code.

### Accounts API v2 → v3 (code change)

| v2                                                         | v3                                                                             |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `POST /v2/accounts`                                        | `POST /v3/accounts`                                                            |
| `type: OWNED \| MANAGED`                                   | Removed                                                                        |
| `public_profile.business_name`                             | `name`                                                                         |
| `email` (optional)                                         | `email` (required)                                                             |
| Not present                                                | `identity.country_of_incorporation` and `identity.entity_type` (both required) |
| `configurations`                                           | `configuration` with `users.send_email_invite` and `webhooks.recipient`        |
| Webhook recipient `MASTER` / `SUB`                         | `MASTER_ACCOUNT` / `SUB_ACCOUNT`                                               |
| Account webhooks `account.registered`, `account.activated` | `account.verification` with `kyc.status`                                       |
| `POST /account_verification`                               | Removed. Verification is done on the Xendit Dashboard.                         |

Behavior changes to handle:

- Webhooks for the sub-account go to the master account's URLs unless `webhooks.recipient` is `SUB_ACCOUNT`. Set it explicitly.
- No invitation email is sent unless `users.send_email_invite` is `true`.
- A new sub-account starts at `REGISTERED`. Only route live payments once `kyc.status` is `PASSED`. Handle `AWAITING_RESUBMISSION` (with `kyc.failure_reasons`) and `FAILED`.
- `account.verification` is not resent. Poll the retrieve account verification API as a fallback.
- Sub-accounts do not inherit payment methods. Activate channels per sub-account.
- In-house transfers between accounts are paused from 1 February 2027. Use split rules at payment time instead.
- Split rules must be re-created for any re-onboarded sub-account, because it gets a new business ID.
- `entity_type` must be valid for the country, otherwise `400 INVALID_DATA_PROVIDED`. In test mode it must be `CORPORATION`. See `./xenplatform.md`.

### Legacy XenPlatform offering (business decision)

From 1 February 2027 XenPlatform supports only managed sub-accounts created through the Accounts API. Do not decide the path for the user. Ask which applies, and point them to their account manager or `help@xendit.co` if unsure.

| Current setup                                                       | Path                                                                                                                                                  |
| ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sub-accounts are the user's own branches, outlets or business lines | Standalone Xendit accounts. XenPlatform APIs stop working, so there is no code to migrate.                                                            |
| Platform with `OWNED` sub-merchants (with or without `MANAGED`)     | Accounts API, and re-onboard the `OWNED` ones. They get new business IDs and API keys, complete verification themselves, and lose transaction history. |
| Platform with only `MANAGED` sub-merchants                          | Accounts API only.                                                                                                                                    |

Xendit does not migrate sub-accounts automatically. Remaining balances on `OWNED` sub-accounts must be withdrawn before they are closed. The platform must also handle the account verification, account suspension and split payment status webhooks.

## Suggested migration workflow

1. Search the codebase for legacy endpoints and webhook event names, and list what is in use.
2. Match each to a row in "Find the right migration". Ask the user to confirm the scope.
3. Fetch the matching remote guide for the exact field mappings.
4. Add the new webhook handlers first, then change creation calls. Keep the legacy handlers until legacy payments have settled.
5. Migrate stored IDs (`pm-` → `pt-`) before switching charge calls over.
6. Test every flow in test mode, using the simulate endpoints where available.
7. Roll out gradually in live mode. Do not move all traffic at once.
