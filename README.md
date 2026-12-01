# @halifage/mobile-money

Mobile money collections and payouts for Cameroon. Talks to Orange Money and MTN MoMo directly, or through pawaPay or CamPay,
and returns normalised outcomes. It stores nothing and settles nothing: your app persists the `ref`, confirms every payment with
`status()`, and settles.

Node 22+, ESM, no runtime dependencies.

```bash
npm install @halifage/mobile-money
```

## Usage

```ts
import { MobileMoneyError, orangeDirect, signCallbackUrl, verifyCallback } from '@halifage/mobile-money'

// one instance per process: it caches the provider token
const orange = orangeDirect({
  username: process.env.ORANGE_USERNAME!,
  password: process.env.ORANGE_PASSWORD!,
  authToken: process.env.ORANGE_AUTH_TOKEN!,
  merchantMsisdn: process.env.ORANGE_MERCHANT_MSISDN!,
  pin: process.env.ORANGE_PIN!,
})

// start a payment
try {
  const { ref } = await orange.collect({
    id: attempt.id, // your UUID, the idempotency key
    operator: 'orange',
    amount: 500,
    phone: '+237690000000',
    description: 'Order 42',
    callbackUrl: signCallbackUrl('https://app.example/api/momo/callback', attempt.id, process.env.CALLBACK_SECRET!),
  })
  // save ref on the attempt
} catch (error) {
  if (error instanceof MobileMoneyError && error.kind === 'uncertain') {
    // may have reached the provider: save error.ref when set and keep polling status()
  }
  // rejected: nothing moved, offer a retry with a new id
}

// callback route: the body is never trusted
export async function POST(request: Request) {
  const id = verifyCallback(request, process.env.CALLBACK_SECRET!)
  if (!id) return new Response(null, { status: 401 })
  const outcome = await orange.status(refForAttempt(id))
  // settle when outcome.status === 'completed'
  return new Response(null, { status: 204 })
}
```

`returnUrl` picks the collection flow. Set it and `collect` returns a `redirectUrl` to a hosted payment page; leave it
out and the payer approves a push on their phone. `pawaPay` and `camPay` do both, `orangeWebPay` is page only,
`orangeDirect` and `mtnDirect` are push only.

## Outcomes

| `status()` result | Meaning |
|---|---|
| `{ status: 'completed', amount, currency }` | Paid. Check `amount` against what you asked for. |
| `{ status: 'failed', reason, code? }` | Final. `reason`: `insufficient_funds`, `declined`, `expired`, `wrong_number`, `unavailable`, `unknown`. |
| `{ status: 'pending', code? }` | Not final yet, including any status string the SDK does not know. Poll again. pawaPay sets `code: 'NOT_FOUND'` while the payer has not pressed Pay. |

## Errors

`MobileMoneyError` has `kind`, `code` and, when known, `ref`.

| `kind` | When | What to do |
|---|---|---|
| `rejected` | `collect` refused or nothing was sent (`invalid_input`, `TOKEN_FAILED`, provider 4xx) | No money moved. Retry with a new `id`. |
| `uncertain` | `collect` may have reached the provider (timeout, network error, 5xx) | Save `ref` if set and poll `status()`. Without `ref`, reconcile by hand. |
| `unavailable` | `status()` lookup failed | Retry later. |

## Providers

| Factory | Operators | Config |
|---|---|---|
| `orangeDirect` | `orange` | `username`, `password`, `authToken` (X-AUTH-TOKEN), `merchantMsisdn`, `pin`, `baseUrl?` (default `https://api-s1.orange.cm`) |
| `orangeWebPay` | `orange` | `clientId`, `clientSecret`, `merchantKey`, `environment` (`dev` sandbox in test currency `OUV`, or `cm`), `baseUrl?` (default `https://api.orange.com`) |
| `mtnDirect` | `mtn` | `subscriptionKey`, `apiUser`, `apiKey`, `environment` (`sandbox` or `mtncameroon`), `baseUrl?` |
| `pawaPay` | `mtn`, `orange` | `token` (API token from the pawaPay dashboard), `environment` (`sandbox` or `production`), `baseUrl?` |
| `camPay` | `mtn`, `orange` | `token` (permanent app access token from the CamPay dashboard), `environment` (`demo` or `production`), `baseUrl?` |

- Orange wants a 9-digit local payer number; the SDK strips `+237`.
- `orangeWebPay` is redirect-based: pass `returnUrl`, then send the payer to the `redirectUrl` that `collect` returns,
  where they confirm with an Orange Money OTP. Its `ref` is opaque base64url (it carries the pay token, order id and
  amount the status call needs). No merchant PIN is involved. A lost `collect` reply is `rejected`: without the
  payment page the payer cannot pay.
- MTN requires `id` to be a UUID and uses it as the `ref`. Sandbox works in EUR and accepts MTN's test numbers.
- MTN `status()` returns `failed` with code `NOT_FOUND` for a payment MTN never received. After an `uncertain`
  collect, wait a few minutes before treating `NOT_FOUND` as final.

- `pawaPay` with `returnUrl` collects through its hosted Payment Page: send the payer to `redirectUrl`. Without
  `returnUrl` it is a direct deposit for your own UI: no `redirectUrl`, the payer approves the prompt on their phone.
  `description` is shown to the payer only if 4–22 letters, digits or spaces. A direct deposit's network error, 5xx
  or `UNKNOWN_ERROR` is `uncertain` with `ref`: poll `status`, or re-send the same `id` (pawaPay answers
  `DUPLICATE_IGNORED`). `id` must be a UUID and is the `ref`; on the hosted page the payer's number is fixed. A deposit stays `pending` with code `NOT_FOUND`
  until the payer presses Pay; the page expires after 15 minutes without a callback, so the caller decides when a
  long `NOT_FOUND` is dead. `callbackUrl` is ignored: pawaPay posts callbacks to the URLs set in its dashboard.

- `camPay`: `returnUrl` picks the mode. Without it, `collect` sends a USSD push to the payer's phone (`/collect/`);
  with it, `collect` returns a hosted payment link (`redirectUrl`, mobile money only) that sends the payer back to
  `returnUrl` on success or failure. `id` must be a UUID (sent as `external_reference`); the `ref` is CamPay's
  `reference`. A lost USSD push reply is `uncertain` without `ref`: re-send `collect` with the same `id` to get it
  once it settles (before that CamPay answers `DUPLICATE_ATTEMPT`, also `uncertain` without `ref`).
  A lost payment link reply is `rejected`. A link stays `pending` with code `NOT_FOUND` until the payer acts.
  `callbackUrl` is ignored and `signCallbackUrl` does not apply: CamPay calls the one URL set per app in its
  dashboard; verify it with `parseCamPayCallback`.

### Payouts

`pawaPay()` also implements `MobileMoneyPayouts`:

```ts
const { ref } = await provider.payout({ id: uuid, operator: 'orange', amount: 20000, phone: '+237693456789', message: 'Ecolage versement' })
await provider.payoutStatus(ref) // completed | failed (reason 'unknown', code = pawaPay failureCode) | pending
```

The recipient gets exactly `amount`; pawaPay takes its fee from your wallet. `message` (4–22 chars) is shown to the
recipient, else omitted. Re-sending the same `id` is safe (pawaPay answers `DUPLICATE_IGNORED`). `rejected` means
nothing was sent; `uncertain` (network error, 5xx, `UNKNOWN_ERROR`) carries `ref`: poll `payoutStatus`. A payout
pawaPay never received is `failed` with code `NOT_FOUND`.

### Refunds

`pawaPay()` also implements `MobileMoneyRefunds`: send money back to the payer of a completed deposit.

```ts
const { ref } = await provider.refund({ id: uuid, depositId, amount: 10 })
await provider.refundStatus(ref) // completed | failed (reason 'unknown', code = pawaPay failureCode) | pending
```

`id` and `depositId` are UUIDs; `amount` is required. pawaPay takes the recipient (and `customerMessage`) from the
deposit. Re-sending the same `id` is safe (`DUPLICATE_IGNORED`). A deposit already refunded is `rejected` with code
`INVALID_STATE`; `uncertain` (network error, 5xx, `UNKNOWN_ERROR`) carries `ref`: poll `refundStatus`. A refund
pawaPay never received is `failed` with code `NOT_FOUND`. Refunds work on accounts where payouts are not enabled.

`camPay()` implements it too: `payout` sends a withdrawal (enable withdrawals in the app settings), `message` is its
description. `rejected` (4xx, `ER301` insufficient balance) means nothing was sent; `uncertain` (network error, 5xx)
has no `ref`: re-send with the same `id`.

### Callbacks

`parsePawaPayCallback(rawBody)` returns `{ kind: 'deposit' | 'payout' | 'refund', ref }` or `null`. It never returns a
status: call `status(ref)`, `payoutStatus(ref)` or `refundStatus(ref)`. Without callbacks configured, polling alone works.

`parseCamPayCallback(fields, webhookKey)` takes the callback's fields (GET query: `Object.fromEntries(url.searchParams)`,
or the POST JSON body), checks `signature` (HS256 JWT signed with the app's webhook key) and returns
`{ kind: 'collect' | 'payout', ref }` or `null`. CamPay sends each callback once, no retry: keep polling.

Your app picks the provider per operator. To add another aggregator, implement
`MobileMoneyProvider` and run `describeProviderContract` from `test/contract.ts` against it.

## Checkout UI

A React checkout for the payer, at `@halifage/mobile-money/checkout`. It renders from a provider-neutral status your
app owns; it never calls a provider, polls or stores anything. French by default, English included, no Tailwind needed.

```bash
npm install @halifage/mobile-money react react-dom   # react >= 19, optional peer: only the checkout needs it
```

```tsx
import { Checkout, type CheckoutStatus } from '@halifage/mobile-money/checkout'
import '@halifage/mobile-money/checkout.css'

<Checkout
  amount={20100}                        // XAF, whole units
  payee="Collège La Réussite"
  status={status}                       // CheckoutStatus, from your app
  onPay={({ operator, phone }) => start(operator, phone)} // phone: '237' + 9 digits
/>
```

The root import `@halifage/mobile-money` stays React-free.

| Prop | |
|---|---|
| `amount`, `payee` | Shown on every step. |
| `status` | `CheckoutStatus` below. |
| `onPay({ operator, phone })` | Called by Payer and by Réessayer, once per tap until `status` changes. |
| `defaultOperator`, `defaultPhone` | Prefill, e.g. after a reload in a failed state. Any common phone format. |
| `summary` | Extra lines under the amount. |
| `actions` | Shown on success, e.g. a receipt link. |
| `locale` | `'fr'` (default) or `'en'`. |
| `messages` | Per-string overrides, e.g. `{ payButton: 'Régler {amount}' }`. |

| `status` | Shows |
|---|---|
| `{ status: 'idle' }` | Amount, operator tiles (follow the number's prefix), number field, Payer |
| `{ status: 'initiated' }` | Same form, disabled, spinner |
| `{ status: 'awaiting_customer', nextAction: { kind: 'approve_on_phone', operator } }` | 3 steps to approve on the phone, folded "Pas reçu la demande ?" help (MTN: dial `*126#`) |
| `{ status: 'awaiting_customer', nextAction: { kind: 'redirect', url } }` | "Redirection…", then `window.location.assign(url)` once |
| `{ status: 'pending_confirmation' }` | "Nous vérifions votre paiement" |
| `{ status: 'succeeded', reference, paidAt }` | Receipt rows, then `actions` |
| `{ status: 'failed', reason }` / `{ status: 'expired' }` | Reason message, one-tap retry to the same number, "Changer de numéro ou d'opérateur" |

The component keeps the operator and number itself; "Changer…" shows the form again until the next `onPay`. An error
before anything reached the operator is `failed` with reason `unknown`. Mapping a `collect()` result to `NextAction`:

```ts
const { ref, redirectUrl } = await provider.collect(request)
const nextAction: NextAction = redirectUrl
  ? { kind: 'redirect', url: redirectUrl }
  : { kind: 'approve_on_phone', operator: request.operator }
```

Theming: override these on `.mm-checkout` (classes are prefixed `mm-`). From 600 px of its own width the component
splits into two columns, summary left.

| Variable | Default |
|---|---|
| `--mm-accent` | `#0a6b3b` (active step, selected tile, main button) |
| `--mm-danger` | `#b3261e` |
| `--mm-fg` / `--mm-muted` | `#222` / `#6b6b6b` |
| `--mm-bg` / `--mm-border` | `#fff` / `#ddd` |
| `--mm-radius` | `12px` |
| `--mm-font` | `inherit` |

![Checkout at 375 px](docs/checkout/checkout-375.png)

Logos: [MTN 2022 logo](https://commons.wikimedia.org/wiki/File:MTN_2022_logo.svg) and the
[Orange Money arrow mark](https://commons.wikimedia.org/wiki/File:Logo_Orange_Money.svg), both from Wikimedia Commons.
MTN, MoMo, Orange and Orange Money are trademarks of their owners. Swap in your merchant-kit files if you have them.

## Observed provider behaviour

- Orange (live, 2026-10-14): token, `mp/init` and TLS verification work as documented. `mp/pay` rejects an
  `orderId` over 20 characters with HTTP 422, so the SDK sends `id` without dashes, cut to 20. Status spellings:
  documented `PENDING` and `SUCCESSFULL`, plus `FAILED` seen in `data.status`. A wrong merchant PIN returns HTTP 417
  with `inittxnstatus` `00036` and **blocks the merchant account** (unblock with `#150*1#` from the merchant SIM), so
  check the PIN before going live. A completed (approved) payment has not been observed yet.

- Orange Web Payment: sandbox path `dev/v1` with currency `OUV`, production `cm/v1` with `XAF` (per open-source
  integrations; official reference is gated). Token path (`/oauth/v3/token`), `order_id` limits and status spellings
  are unconfirmed until a sandbox run.

- pawaPay sandbox (2026-10-18), all as mocked in the unit tests: `POST /v2/paymentpage` answers 201 with
  `redirectUrl` and accepts `phoneNumber` + `amountDetails` for CMR. The page shows the fixed number but still asks
  the payer to pick MTN or Orange. Deposit status is `NOT_FOUND` until Pay is pressed, then `FOUND` with `COMPLETED`
  or `FAILED` (`PAYMENT_NOT_APPROVED`, `INSUFFICIENT_BALANCE`) within seconds; amounts come back as `"100.00"`.
  Payouts answer `ACCEPTED` and settle within 5 s to `COMPLETED` or `FAILED` (`RECIPIENT_NOT_FOUND`,
  `WALLET_LIMIT_REACHED`). Callbacks were not exercised (none configured): polling only. A non-https `returnUrl`
  (`http://localhost`) is rejected with HTTP 400 `INVALID_PARAMETER`; 4xx errors carry `failureReason.failureCode`.

- pawaPay production, Orange (2026-11-27): a 10 XAF deposit on `ORANGE_CMR` went `NOT_FOUND` → `COMPLETED` about
  30 s after Pay, with `providerTransactionId` (Orange's `MP…` id) in `data`. Another stayed `PROCESSING` for over 15
  minutes when the payer did not approve the Orange prompt (SDK: `pending`), then ended `FAILED` with `failureCode`
  `PAYMENT_NOT_APPROVED` (SDK: `failed`, `declined`) on provider timeout. Approving after that timeout moves no money.
  An Orange payout on an account not enabled for it answers HTTP 403 with `status: "REJECTED"` and `failureCode`
  `PAYOUTS_NOT_ALLOWED` (SDK: `rejected`, nothing sent). Orange payouts need enabling per account in pawaPay.

- pawaPay production, refunds (2026-12-01): `GET /v2/active-conf?operationType=PAYOUT` answered `countries: []`
  (payouts not enabled on the account); `operationType=REFUND&country=CMR` listed `MTN_MOMO_CMR` and `ORANGE_CMR`.
  A 10 XAF `ORANGE_CMR` deposit went `PROCESSING` → `COMPLETED` in about 60 s. `POST /v2/refunds` answered HTTP 200
  `{refundId, status: "ACCEPTED", created}`; about 7 s later `GET /v2/refunds/{id}` gave `FOUND` with `COMPLETED`,
  `amount: "10.00"`, `currency`, `country`, `providerTransactionId`, and `recipient` and `customerMessage` copied
  from the deposit. Refunding the same deposit again answered HTTP 200 `status: "REJECTED"` with `failureCode`
  `INVALID_STATE` ("Requested deposit has been already refunded"), not the guide's `DEPOSIT_ALREADY_REFUNDED`.
  Re-run through `live-pawapay.mjs refund` the same day: `ACCEPTED` → `PROCESSING` → `COMPLETED` in about 11 s,
  `refundStatus` returned `{ status: 'completed', amount: 10, currency: 'XAF' }`. That run's deposit stayed
  `PROCESSING` for the script's whole 2-minute poll while the Orange prompt waited for approval; polled again after
  the refund, it was `COMPLETED` with `providerTransactionId` `MP261201.2007.C60215`.

- CamPay demo (2026-11-27), all as mocked in the unit tests: `/collect/` answers 200 with `reference`, `ussd_code`,
  `operator`; test numbers settle `PENDING` → `SUCCESSFUL`/`FAILED` in about 25 s, `FAILED` with `reason` `"TESTING"`
  (`"None"` otherwise). Re-sending an `external_reference` while it is pending answers HTTP 429
  `error_code: "DUPLICATE_ATTEMPT"`; after it settles, 200 with the first `reference` and `status`. Errors are
  `{ message, error_code }` (`ER101` bad phone, `ER201` decimal amount, HTTP 400). Unknown or not-yet-paid link
  references answer 404 `{"message":"Not found"}`. The payment link page ignores `from`: the payer types the number.
  **Every demo transaction reports `amount: "0.00"`** (also `app_amount`, `/history/` and the dashboard), so
  `status()` turns a demo `SUCCESSFUL` into `unavailable` `BAD_AMOUNT`; production amounts not yet observed.
  Status bodies carry a `signature` JWT (`{alg: HS256, app, typ}`, payload `iat/nbf/exp/source`) that
  `parseCamPayCallback` verifies with the webhook key. Withdrawals answer 401
  `API WITHDRAWALS UNAUTHORIZED` (`rejected`) until API withdrawals are enabled on the app; then `/withdraw/` answers
  200 `{reference, status: "PENDING"}` and goes `SUCCESSFUL` in about 25 s (`endpoint: "withdraw"`, amount `"0.00"`),
  even with a 0 XAF demo balance. Its callback has the same shape as a collection's, with `endpoint=withdraw`;
  `parseCamPayCallback` returns `kind: 'payout'`. The callback came as a GET to the dashboard URL as is (no path
  added), within a second of `SUCCESSFUL`, with the status body as query fields; `parseCamPayCallback` verified it.

- pawaPay sandbox, direct deposit (2026-11-27): `POST /v2/deposits` answers HTTP 200 (not 201) with
  `status: "ACCEPTED"` and `nextStep: "FINAL_STATUS"` for both `MTN_MOMO_CMR` and `ORANGE_CMR`, so neither needs
  `preAuthorisationCode`. The test numbers went `COMPLETED` within 5 s, `amount: "100.00"`, with
  `providerTransactionId` and the `customerMessage` echoed in `data`. A token for the wrong environment answers
  HTTP 401 with `status: "REJECTED"` and `failureCode` `AUTHENTICATION_ERROR` (SDK: `rejected`).

- MTN MoMo sandbox (2026-11-03): token, `requesttopay` (202, empty body) and status polling work as documented,
  currency `EUR`. Status spellings: `CREATED` (pending), `SUCCESSFUL` (with `financialTransactionId`) and `FAILED`
  with a `reason`: `APPROVAL_REJECTED`, `INTERNAL_PROCESSING_ERROR`, `PAYER_NOT_FOUND`, `INVALID_CURRENCY`. The documented
  test numbers are unreliable: `46733123451` rejects and `…454` stays pending, but `…450`/`…461`/`…455`/`…460` fail
  with the reasons above; `237670000000` succeeds. `POST /v1_0/apiuser` returned 500 for every request on 2026-10-14.

## Development

```bash
npm test          # vitest
npm run type-check
npm run lint      # biome
npm run build     # dist/
npm run smoke     # pack, install, import
npm run demo      # demo/index.html: every checkout state, static
```

Release: GitHub → Actions → **release** → Run workflow, pick the bump (`patch`/`minor`/`major`) and the branch. It
runs the checks, commits `chore: release X.Y.Z`, tags `vX.Y.Z`, pushes, publishes to npm with provenance and creates a
GitHub Release with generated notes. Picking `main` first fast-forwards `main` to `dev`; both end on the release
commit. If `dev` or `main` moves during the run, the push is rejected and nothing is published. npm auth is trusted
publishing, no token: once, on npmjs.com → package → Settings → Trusted publisher, add GitHub Actions with owner
`halifage`, repository `mobile-money`, workflow `release.yml`.

Live Orange test (moves real money): copy `.env.example` to `.env.live` (all `.env*` files except the example are
gitignored), fill in the Orange credentials, then:

```bash
cp .env.example .env.live
npm run build && node --env-file=.env.live scripts/live-orange.mjs 6XXXXXXXX 10
```

It prints every raw provider response with secrets redacted and polls `status()` for up to 3 minutes.

Orange Web Payment sandbox (no real money with `ORANGE_WEBPAY_ENVIRONMENT=dev`): fill the `ORANGE_WEBPAY_*` values in
`.env.live`, then open the printed payment URL and pay:

```bash
npm run build && node --env-file=.env.live scripts/live-orange-webpay.mjs 10
```

pawaPay sandbox (no real money): put `PAWAPAY_TOKEN` in `.env.live` (sandbox test numbers: docs.pawapay.io), then:

```bash
npm run build && node --env-file=.env.live scripts/live-pawapay.mjs collect 237653456789 100   # open the URL, pay
node --env-file=.env.live scripts/live-pawapay.mjs deposit 237653456789 100   # direct: approve on the phone
node --env-file=.env.live scripts/live-pawapay.mjs payout 237693456789 100
node --env-file=.env.live scripts/live-pawapay.mjs refund <depositId> 100                       # completed deposit
node --env-file=.env.live scripts/live-pawapay.mjs listen 8787                                  # callback bodies
```

CamPay demo (no real money; test numbers `237677777777` MTN ok, `…770` MTN fail, `237699999999` Orange ok, `…990`
Orange fail): put `CAMPAY_TOKEN` and `CAMPAY_WEBHOOK_KEY` in `.env.live`, then:

```bash
npm run build && node --env-file=.env.live scripts/live-campay.mjs collect 237677777777 100   # USSD push
node --env-file=.env.live scripts/live-campay.mjs page 237699999999 100                       # open the link, pay
node --env-file=.env.live scripts/live-campay.mjs payout 237677777777 100
node --env-file=.env.live scripts/live-campay.mjs listen 8787                                  # callbacks
```

MTN MoMo sandbox (EUR, no real money): put the Collections primary key in `.env.live` as `MTN_SUBSCRIPTION_KEY`,
create a sandbox API user and key once (appended to `.env.live`), then run against a sandbox test number
(`237670000000` successful, `46733123451` rejected, `…454` pending; other `4673312345x` numbers mostly fail):

```bash
node --env-file=.env.live scripts/mtn-sandbox-user.mjs >> .env.live
```

```bash
npm run build && node --env-file=.env.live scripts/live-mtn.mjs 237670000000 10
```
