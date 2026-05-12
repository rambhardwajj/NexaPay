# NexaPay

> **Crypto rails. Fiat experience.**
> Send money to anyone, anywhere — in 8 countries across 17 payment rails — powered by Solana under the hood and Dodo Payments for fiat top-ups & subscriptions.

Submitted to **Solana Colosseum Hackathon**.

---

## 🌟 At a glance

NexaPay is a mobile-first payments app that uses **Solana for instant on-chain settlement** and translates it into clean fiat for recipients. The sender pays in SOL / USDC / USDT (one-time Phantom wallet connect — no seed-phrase wrangling required), and the recipient gets the equivalent in their local currency — credited to their NexaPay wallet (if they're on the app) or paid out to their bank via real-world rails (UPI, IMPS, NEFT, ACH, Wire, Zelle, SEPA, Faster Payments, Osko, NPP, Interac, EFT, Zengin, PayNow, FAST, plus generic bank transfer).

For collection-side flows (wallet top-up + premium subscription), the app integrates **Dodo Payments** with full Standard-Webhooks signature verification, idempotent ledger entries, and a return-URL deep-link flow for seamless re-entry into the app.

|                       |                                                                        |
| --------------------- | ---------------------------------------------------------------------- |
| **Mobile app**        | React Native (Expo SDK 54) · NativeWind · Expo Router · React Query    |
| **Wallet**            | Phantom (deep-link / dApp encryption) on Solana devnet                 |
| **Backend**           | Bun · Express · Prisma · PostgreSQL · Redis                            |
| **Settlement**        | Solana on-chain (Helius webhooks for confirmation)                     |
| **Fiat collection**   | Dodo Payments (hosted checkout for top-ups & subscriptions)            |
| **Fiat disbursement** | Mock provider (architecturally swappable to Razorpay / Wise / etc.)    |
| **Auth**              | Phone + OTP (Twilio) · JWT RS256 · device-aware refresh-token rotation |
| **Notifications**     | In-app + scheduled local notifications via expo-notifications          |

---

## 🧩 The problem we set out to solve

Cross-border and small-amount payments today are still painful:

- **Crypto** is fast and global but UX-hostile — seed phrases, gas, wallet apps.
- **Banks** are familiar but slow, expensive (SWIFT fees, FX markup), and country-locked.
- **Fintechs** like Wise, Revolut, etc. cover the gap but only between their supported corridors, and pricing is opaque.

NexaPay's bet: **use crypto as the rails, hide it from everyone except the sender, and let the recipient stay 100% in their local fiat world.**

- Sender taps "Send" → quote shown in their currency → signs a Solana tx in Phantom → done in ~10 seconds.
- Recipient gets fiat in their NexaPay wallet (in-app users) or via UPI/IMPS/NEFT/ACH/etc. (anyone else, identified by phone number).
- Real-time rates from CoinGecko + Frankfurter. Flat 1.5% platform fee. No FX markup, no hidden spread.

---

## ✨ Core features

### 1. Two send-money flows from one entry point

- **Platform transfer** (recipient is a NexaPay user) — look up by username, instant wallet credit.
- **External bank transfer** (recipient is anyone with a phone number) — auto-detect country, surface the right rails (UPI for India, ACH/Zelle for US, SEPA for EU, etc.), collect encrypted bank details, settle via provider.

### 2. Solana-native sender experience

- One-time Phantom wallet connection via deep-link (`onConnect` flow with NaCl-encrypted shared secret).
- Sender signs SPL token / native SOL transaction to NexaPay's custody wallet.
- **Helius webhook** confirms the on-chain payment with HMAC-signed payload, then triggers the off-chain payout pipeline.
- Quote validation with **0.5% tolerance** + in-memory **rate cache** so fresh quotes don't fail validation due to upstream FX drift.

### 3. Wallet top-up via Dodo hosted checkout

- User taps "Add Money" → amount keypad → backend creates Dodo one-time payment → app opens checkout in `WebBrowser.openAuthSessionAsync`.
- User pays with card / UPI on Dodo's hosted page.
- Dodo fires `payment.succeeded` webhook → our handler verifies the Standard-Webhooks HMAC signature, looks up the user via `metadata.userId`, and credits the wallet through the existing `creditWallet` helper (idempotent via `referenceType + referenceId`).
- App refreshes user → new balance shows up immediately.

### 4. NexaPay Premium — recurring subscription via Dodo

- ₹199 / 30 days. Higher daily send limit (₹10,000 in India / $2,000 international), priority processing, no top-up fees.
- Uses Dodo's **POST /subscriptions** API (separate SKU from one-time products) with proper recurring billing.
- Premium tier activated by **three converging paths** to handle any webhook delay:
  1. Webhook (`subscription.active` / `subscription.renewed`) — primary
  2. Verify endpoint (`POST /subscriptions/verify`) — fetches from Dodo directly when user returns
  3. Status polling — UI loop until status flips
- Authoritative expiry is Dodo's `next_billing_date`, written to `User.subscriptionExpiresAt`.

### 5. Withdraw to bank

- User picks a saved withdrawal account → enters amount → confirms.
- Wallet is debited atomically with row-level `SELECT FOR UPDATE` locking, then the payout is submitted via the provider abstraction.
- Worker polls completion based on `mockCompletesAt` (simulating real-world settlement times: UPI 10s, IMPS 30s, NEFT 120s, etc.).
- Withdrawal history with status badges, fee breakdown, ETA.

### 6. Multi-currency, multi-rail

8 countries, 17 payment methods, each with country-aware validation:

| Country            | Rails                               |
| ------------------ | ----------------------------------- |
| 🇮🇳 India (INR)     | UPI · IMPS · NEFT · Bank Transfer   |
| 🇺🇸 US (USD)        | ACH · Wire · Zelle · Bank Transfer  |
| 🇬🇧 UK (GBP)        | Faster Payments · Bank Transfer     |
| 🇪🇺 Eurozone (EUR)  | SEPA · SEPA Instant · Bank Transfer |
| 🇯🇵 Japan (JPY)     | Zengin · Bank Transfer              |
| 🇸🇬 Singapore (SGD) | PayNow · FAST · Bank Transfer       |
| 🇦🇺 Australia (AUD) | Osko · NPP · Bank Transfer          |
| 🇨🇦 Canada (CAD)    | Interac · EFT · Bank Transfer       |

### 7. Production-quality infra

- **Double-entry ledger** — every credit has a matching debit, runtime invariant check via `assertLedgerBalanced`.
- **Token refresh with single-flight** — concurrent 401s share one refresh promise.
- **Webhook idempotency** everywhere (Helius retries, Dodo retries, worker retries all safely handled).
- **Standard Webhooks signature verification** with replay protection (5-min timestamp tolerance).
- **Encrypted bank details** — AES-256 at rest for `ExternalRecipient.encryptedDetails`.
- **Phone-based country detection** via libphonenumber-js — no manual country dropdowns at send time.

---

## 🏗 Architecture overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                          MOBILE APP (Expo)                          │
│                                                                     │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────┐ │
│  │   Send   │  │ Add Money│  │ Withdraw │  │  Premium │  │ More │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┘ │
│       │             │              │              │                 │
│       │   ┌─────────┴────────┐     │     ┌────────┴───────┐         │
│       │   │ expo-web-browser │     │     │ expo-web-browser│        │
│       │   │  (Dodo Checkout) │     │     │ (Dodo Checkout) │        │
│       │   └────────┬─────────┘     │     └────────┬───────┘         │
│       ▼            │               ▼              │                 │
│  ┌─────────┐  ┌────▼─────┐                  ┌─────▼──────┐          │
│  │ Phantom │  │  Top-up  │                  │ Subscribe  │          │
│  │ (Solana)│  │ webhook  │                  │  webhook   │          │
│  └────┬────┘  └────┬─────┘                  └─────┬──────┘          │
└───────┼────────────┼──────────────────────────────┼────────────────-┘
        │            │                              │
        ▼            ▼                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       NEXAPAY BACKEND (Bun + Express)               │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │  /auth · /users · /payments · /wallet · /subscriptions ·    │    │
│  │  /withdrawals · /withdrawal-accounts · /notifications       │    │
│  └────────────────────┬────────────────────────────────────────┘    │
│                       │                                             │
│  ┌──────────┐  ┌──────▼──────┐  ┌─────────────┐  ┌──────────────┐   │
│  │ Helius   │  │   Prisma    │  │   PayoutProvider Abstraction │   │
│  │ webhook  │  │  (Postgres) │  │   mock | dodo | razorpay | …  │   │
│  └──────────┘  └─────────────┘  └─────────────┘  └──────────────┘   │
│                       │                                             │
│  ┌────────────────────┴───────────────────────────────────────┐    │
│  │  Webhooks: /webhooks/helius · /webhooks/dodo               │    │
│  │  Workers:  withdrawal · expiry · swap                      │    │
│  └────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
        │                              │
        ▼                              ▼
┌─────────────────────┐      ┌────────────────────────────────────┐
│   Solana Devnet     │      │       External Services            │
│   ─────────────     │      │       ─────────────────            │
│   • Helius RPC      │      │  • Dodo Payments (collection)      │
│   • Helius Webhooks │      │  • CoinGecko (crypto rates)        │
│   • Phantom Mobile  │      │  • Frankfurter (FX rates)          │
│                     │      │  • Twilio (OTP SMS)                │
└─────────────────────┘      └────────────────────────────────────┘
```

---

## 🔄 Flow walkthroughs

### Flow A — Platform transfer (NexaPay user → NexaPay user)

```
1. SENDER opens /send-choice → /search-user → /send (keypad) → /payment-confirm

2. /payments/quote                      → backend fetches crypto+fiat rates (cached 30s)
3. POST /payments/initiate
     recipientType: 'platform'          → server validates recipient + recomputes
     recipientUsername, amounts, rates    quote within 0.5% tolerance, locks rates,
                                          builds unsigned Solana tx → returns intent

4. setPendingPayment(paymentId, ..., 'platform')
5. signTransactionWithPhantom(intent.transaction, session, sharedSecret)
   → app backgrounds to Phantom; user approves
   → Phantom redirects to myapp://onSignTransaction?data=...&nonce=...

6. _layout.tsx processUrl:
     - decrypt signed-tx payload from Phantom
     - broadcast: connection.sendRawTransaction()  → txHash
     - router.replace('/payment-success', { paymentId, txHash, ... })

7. Helius observes the on-chain tx → POSTs /webhooks/helius
     - HMAC-validated, parsed via Zod, memo-matched to paymentId
     - markPaymentCompleted in prisma.$transaction
     - convertAndCredit(receiver): lockWalletRow + creditWallet + LedgerEntry
     - WalletTransaction + LedgerEntry (double-entry: platform → receiver)
     - Platform fee LedgerEntry (debit/credit same platform wallet)

8. App polls GET /payments/{id} every 2s → status: completed → success UI
   Push + SMS notifications fire (Twilio, expo-notifications)
```

### Flow B — External bank transfer (NexaPay user → anyone's bank)

```
1. SENDER opens /send-choice → /send-external-recipient
   Selects country (auto-derived from phone) → method (UPI/IMPS/NEFT/etc.)
   Fills method-specific fields (validated by client-side regex from paymentRails.ts)

2. → /send-external (amount) → /external-payment-confirm

3. /payments/quote?receiverPhone=...      → country auto-detected from phone
                                          → rail config → receiver currency

4. POST /payments/initiate
     recipientType: 'external'
     receiverPhone, receiverPaymentMethod,
     receiverPaymentDetails (encrypted on save)

   Backend:
     - detectCountryFromPhone()  → CountryCode
     - getPaymentRail(country)   → currency + supported methods
     - getProvider('mock').validateAccount(method, details)
     - encryptAccountDetails()   → AES-256 → ExternalRecipient.encryptedDetails
     - Same quote-validation + tx-build as Flow A

5. Same Phantom signing + Solana broadcast as Flow A

6. Helius webhook fires:
     - markPaymentCompleted (atomic)
     - For external: processExternalPayout() fire-and-forget
         - getProvider(rail.providers[method])
         - provider.submitPayout({ amount, currency, method, ... })
         - Withdrawal record created with status='processing',
           providerName='mock', providerReference, mockCompletesAt
     - Send SMS to receiver phone via Twilio

7. Worker picks up the Withdrawal at mockCompletesAt → status='completed'
   Sender's /external-payment-success polls /payments/{id} → success UI
```

### Flow C — Wallet top-up via Dodo

```
1. User taps "Add Money" on home → /add-money
2. Enter amount → POST /wallet/top-up { amount, currency }

3. Backend creates a Dodo one-time payment:
     POST https://test.dodopayments.com/payments
       Authorization: Bearer DODO_API_KEY
       product_cart: [{ product_id: DODO_TOPUP_PRODUCT_ID, quantity: 1,
                        amount: 50000 /* paise */ }]
       customer: { email, name, phone }
       billing: { country: 'IN' }
       metadata: { userId, purpose: 'wallet_topup', currency: 'INR' }
       payment_link: true

4. Dodo returns { payment_id, payment_link } → backend forwards { checkoutUrl, paymentId }
5. App opens checkoutUrl in WebBrowser.openBrowserAsync
6. User pays with sandbox card → Dodo charges → fires webhook

7. POST /webhooks/dodo
     - Headers: webhook-id, webhook-timestamp, webhook-signature
     - HMAC-SHA256(secret, `${id}.${ts}.${rawBody}`) base64-compared
     - Replay protection: |now - ts| ≤ 300s
     - event.type === 'payment.succeeded'
     - metadata.purpose === 'wallet_topup' → credit wallet:
         prisma.$transaction(creditWallet({
           userId, amount, reason: 'admin_credit',
           referenceType: 'dodo_topup', referenceId: paymentId  // idempotent
         }))

8. App refreshes user → balance now reflects the top-up
```

### Flow D — NexaPay Premium subscription via Dodo

```
1. User → /profile → "Upgrade to Premium" row → /subscription
2. Subscribe button → POST /subscriptions/init { returnUrl: 'myapp://subscription-success' }

3. Backend → POST https://test.dodopayments.com/subscriptions
      product_id: DODO_SUBSCRIPTION_PRODUCT_ID (recurring SKU)
      metadata: { userId, purpose: 'subscription', durationDays: '30' }
      return_url, payment_link: true

4. App opens checkoutUrl in WebBrowser.openAuthSessionAsync(url, returnUrl)
5. User pays → Dodo charges → redirects to myapp://subscription-success
   → openAuthSessionAsync intercepts redirect, closes browser
6. Three converging activation paths fire in order:
     a. Refresh user + subscription status   (webhook may have fired already)
     b. POST /subscriptions/verify { subscriptionId }
        → GET /subscriptions/{id} from Dodo → if active, write
          User.subscriptionExpiresAt = next_billing_date
     c. Poll getStatus() up to 4 times in 6s
   First path that returns isActive=true wins.

Meanwhile, Dodo fires subscription.active webhook:
   - HMAC-verified at /webhooks/dodo
   - handleSubscriptionLifecycle: read metadata.userId + next_billing_date
   - Update User.subscriptionExpiresAt
   - Idempotent (overwrite with same authoritative value)

On subsequent monthly renewals → Dodo fires subscription.renewed → same handler extends.
On cancel/expired/failed → log only; user keeps access until paid period ends.
```

### Flow E — Withdraw from wallet to bank

```
1. User → /profile → "Withdraw Funds" → /withdraw
2. Picks a saved withdrawal account → /withdraw-amount → /withdraw-confirm
3. POST /withdrawals { accountId, amount }

   Backend (initiateWithdrawal):
   - daily-limit check (per-currency from env)
   - prisma.$transaction:
       - debitWallet (lock row, validate balance ≥ amount, write
                      WalletTransaction debit + LedgerEntry)
       - Withdrawal record created with status='pending'
   - provider.submitPayout → providerReference, mockCompletesAt
   - Withdrawal status → 'processing'

4. Worker (every 3s) checks all 'processing' withdrawals:
   - mockCompletesAt elapsed? → status='completed' + creditEntry to bank ledger
   - On failure → refundWallet (mirror credit, status='failed')

5. App: useCreateWithdrawal.onSettled invalidates ["withdrawals"] +
        refreshUser (so wallet balance updates regardless of success/failure)
```

---

## 🗃 Database schema (highlights)

Postgres via Prisma. Key models:

```prisma
User                       Wallet                     Payment
----                       ------                     -------
id, username, name,         id, userId (unique)        id, senderId, recipientUserId,
phoneNumber (unique), email balance, reservedBalance,  externalRecipientId, recipientType,
solanaPublicKey,            currency, status            cryptoType, cryptoAmount, totalCryptoAmount,
subscriptionExpiresAt ←──── (premium tracking)        platformFeeAmount, platformFeePercent,
                                                       senderCurrency, senderCurrencyAmount,
ExternalRecipient                                      receiverCurrency, receiverCurrencyAmount,
-----------------                                      cryptoToSenderRate, senderToReceiverRate,
id, phoneNumber, countryCode,                          rateSource, rateSnapshotAt,
method, encryptedDetails ← AES-256                     status, txHash (unique), expiresAt

WithdrawalAccount          Withdrawal                 WalletTransaction
-----------------          ----------                 -----------------
id, userId, method,        id, userId, walletId,      id, walletId, type (credit/debit),
encryptedDetails,          accountId / externalPaymentId,  amount, balanceBefore, balanceAfter,
displayName, providerName  amount, status, method,    status, reason (payment_received /
                           providerReference,         withdrawal_initiated / admin_credit / …),
                           providerResponse, isMocked,referenceType, referenceId  ← idempotency
                           mockCompletesAt

LedgerEntry                                           PushToken
-----------                                           ---------
id, debitWalletId, creditWalletId, amount,            id, userId, token, platform,
currency, reason, walletTransactionId,                deviceId, deviceName
referenceType, referenceId  ← double-entry +
                              idempotency check
```

**Double-entry invariant:** every credit creates a matching debit in `LedgerEntry`. The platform's float wallet acts as the counterparty for every user-facing transaction. A runtime checker (`assertLedgerBalanced`) sums per-wallet debits and credits and warns on any imbalance.

---

## 🛠 Tech stack

### Mobile

- **Expo SDK 54** with new architecture enabled
- **React Native 0.81** + TypeScript
- **NativeWind v4** (Tailwind for React Native) — design tokens match across screens
- **Expo Router 6** — file-based routing with deep-link handling for Phantom + Dodo callbacks
- **@tanstack/react-query** — server-state with cache invalidation tied to mutations
- **react-native-reanimated 4** — physics-based screen transitions
- **react-native-otp-entry** for OTP UI
- **@solana/web3.js** + **bs58** + **tweetnacl** for Phantom encryption / tx signing
- **expo-secure-store** for tokens (OS keychain)
- **expo-notifications** for local channels & foreground listeners
- **expo-web-browser** for Dodo hosted checkout
- **react-native-qrcode-svg** + share-to-pay QR codes

### Backend

- **Bun 1.x** runtime (with `--watch` for dev hot reload)
- **Express 4** + **TypeScript** strict mode
- **Prisma 7** ORM with **Prisma Accelerate**
- **PostgreSQL** (via Prisma Cloud)
- **Redis** (for rate-limiting & future caching)
- **envalid** for typed env config
- **jsonwebtoken** (RS256) for access + refresh tokens
- **bcrypt** for password hashing (optional password flow)
- **libphonenumber-js** for phone parsing & country detection
- **decimal.js** for money math (never floats)
- **winston** for structured logging
- **express-rate-limit** for endpoint throttling

### Integrations

- **Helius** — Solana RPC + transaction webhooks (HMAC auth)
- **Dodo Payments** — fiat collection (one-time + subscription), Standard Webhooks
- **Jupiter** — quote source (optional, currently CoinGecko-first)
- **CoinGecko** — crypto-fiat rates
- **Frankfurter** — fiat-fiat FX rates
- **Twilio** — OTP SMS + payment SMS notifications
- **Phantom** — mobile wallet (deep-link protocol)

---

## 📂 Repository structure

```
fronteir/
├── Nexio-Backend/            ← Bun + Express API
│   ├── src/
│   │   ├── controllers/      ← Request handlers per resource
│   │   ├── routers/          ← Express route definitions
│   │   ├── services/         ← Business logic
│   │   │   ├── providers/    ← PayoutProvider interface + MockProvider
│   │   │   ├── payment.service.ts        ← createPayment + quote
│   │   │   ├── wallet.service.ts         ← debitWallet + creditWallet + ledger
│   │   │   ├── withdrawal.service.ts     ← initiateWithdrawal + worker logic
│   │   │   ├── dodoPayment.service.ts    ← Dodo /payments + /subscriptions
│   │   │   ├── auth.service.ts           ← OTP, JWT, refresh rotation
│   │   │   └── …
│   │   ├── webhooks/
│   │   │   ├── helius.webhook.ts         ← on-chain payment confirmations
│   │   │   └── dodo.webhook.ts           ← Standard Webhooks + lifecycle dispatcher
│   │   ├── workers/
│   │   │   ├── withdrawal.worker.ts      ← polls processing → completed
│   │   │   ├── expiry.worker.ts          ← auto-expires stale Payments
│   │   │   └── swap.worker.ts            ← treasury crypto-to-stable swap (Jupiter)
│   │   ├── middlewares/      ← auth, rate-limit, zod validation, error handler
│   │   ├── config/           ← env, prisma, redis, payment-rails, logger
│   │   ├── utils/            ← encryption (AES-GCM), countryDetect, solana helpers
│   │   ├── zodSchema/        ← request validators
│   │   ├── types/            ← TypeScript shared types
│   │   ├── app.ts            ← Express app composition
│   │   ├── server.ts         ← lifecycle (workers, shutdown)
│   │   └── index.ts
│   ├── prisma/schema.prisma  ← User · Wallet · Payment · ExternalRecipient ·
│   │                            Withdrawal · WalletTransaction · LedgerEntry ·
│   │                            WithdrawalAccount · PushToken · RefreshToken
│   ├── package.json
│   └── .env                  ← (gitignored) keys, DB, webhook secrets, fee config
│
├── client/                   ← Expo React Native app
│   ├── app/                  ← file-based routes
│   │   ├── index.tsx                     ← landing
│   │   ├── authentication.tsx            ← login (password / OTP path picker)
│   │   ├── signup.tsx · otp.tsx · otp-login.tsx · success-card.tsx
│   │   ├── home.tsx                      ← balance card + transactions + send drawer
│   │   ├── send-choice.tsx               ← Send to User vs Send to Bank
│   │   ├── search-user.tsx · send.tsx · payment-confirm.tsx · payment-success.tsx
│   │   ├── send-external-recipient.tsx · send-external.tsx ·
│   │   │   external-payment-confirm.tsx · external-payment-success.tsx
│   │   ├── add-money.tsx                 ← wallet top-up keypad → Dodo
│   │   ├── withdraw.tsx · withdraw-amount.tsx · withdraw-confirm.tsx · withdraw-success.tsx
│   │   ├── add-withdrawal-account.tsx · add-account-form.tsx · withdrawal-history.tsx
│   │   ├── subscription.tsx              ← Premium upsell + status
│   │   ├── subscription-success.tsx      ← Dodo return-URL stub
│   │   ├── activity.tsx · transaction-detail.tsx
│   │   ├── profile.tsx · notifications.tsx · notification-settings.tsx
│   │   ├── onConnect.tsx · onSignTransaction.tsx  ← Phantom deep-link stubs
│   │   └── _layout.tsx                   ← root Stack, auth guard, Linking listener
│   ├── components/
│   │   ├── home/             ← BalanceCard, SendDrawer, RecentsSection, WalletSection,
│   │   │                       TransactionsSection, NoWalletSection, HomeHeader, PasswordModal
│   │   ├── ProfileQRModal.tsx · QRScannerModal.tsx · WalletQRCode.tsx
│   │   ├── SlideToConfirm.tsx · FloatingNav.tsx · SigninCard.tsx · SignupCard.tsx
│   ├── services/             ← api client, auth, payment, wallet, subscription,
│   │                            withdrawal, balance, notification, storage
│   ├── hooks/                ← useBalances, useTransactions, useInfiniteTransactions,
│   │                            useWithdrawals, useSearchUsers, useNotifications
│   ├── contexts/             ← AuthContext, NotificationContext
│   ├── store/                ← walletStore, pendingPaymentStore
│   ├── config/               ← api.config, paymentRails (client mirror of backend)
│   ├── utils/                ← explorer (Solana Explorer URL builder)
│   ├── lib/                  ← phantom (encrypted dApp protocol)
│   ├── assets/               ← icons, backgrounds, dodo.png
│   ├── android/ · ios/       ← native projects (Expo prebuild output)
│   └── app.json · package.json · tsconfig.json
│
└── README.md                 ← (this file)
```

---

## 🚀 Getting started

### Prerequisites

|                     |                              |
| ------------------- | ---------------------------- |
| Bun                 | `≥ 1.0`                      |
| Node.js             | `≥ 20` (for Expo CLI)        |
| Postgres            | `≥ 14` (or use Prisma Cloud) |
| Redis               | `≥ 6`                        |
| Expo Dev Client     | EAS or local builds          |
| Android SDK / Xcode | for native builds            |

### 1. Backend

```bash
cd Nexio-Backend
bun install
cp .env.example .env       # fill in the values below (or use Prisma Cloud)
bunx prisma migrate dev    # creates schema, runs all migrations
bun run dev                # boots at http://localhost:3000
```

Required env vars (see [Nexio-Backend/.env.example](./Nexio-Backend/.env.example)):

```bash
# Database
DATABASE_URL=postgres://...
POSTGRES_DATABASE_URL=...

# Redis
REDIS_URL=redis://localhost:6379

# JWT (RS256 PEM keys — generate with: openssl genrsa / openssl rsa -pubout)
JWT_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n..."
JWT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----\n..."
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY_DAYS=30

# Twilio (OTP + payment SMS)
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=+1...

# Solana / Helius
HELIUS_API_KEY=...
HELIUS_RPC_URL=https://mainnet.helius-rpc.com/?api-key=...
HELIUS_DEVNET_RPC_URL=https://devnet.helius-rpc.com/?api-key=...
HELIUS_WEBHOOK_SECRET=...
SOLANA_NETWORK=devnet
NEXIO_WALLET=<your Solana custody pubkey>
NEXIO_PRIVATE_KEY=[1,2,3,…]   # JSON array of 64 bytes

# Token mint addresses (devnet)
USDT_MINT_ADDRESS=...
USDC_MINT_ADDRESS=...
LINK_MINT_ADDRESS=...

# Dodo Payments
DODO_API_KEY=sk_test_...
DODO_API_BASE_URL=https://test.dodopayments.com
DODO_WEBHOOK_KEY=whsec_...
DODO_TOPUP_PRODUCT_ID=pdt_...           # one-time SKU
DODO_SUBSCRIPTION_PRODUCT_ID=pdt_...    # recurring SKU
DODO_WEBHOOK_TOLERANCE_SECONDS=300

# Subscription pricing
SUBSCRIPTION_PRICE=199
SUBSCRIPTION_CURRENCY=INR
SUBSCRIPTION_DURATION_DAYS=30

# Wallet encryption (32-byte hex)
WALLET_ENCRYPTION_KEY=<openssl rand -hex 32>

# Platform
PLATFORM_FEE_PERCENT=1.5
QUOTE_EXPIRES_IN_SECONDS=30
PAYMENT_EXPIRES_IN_MINUTES=5
PLATFORM_USER_ID=00000000-0000-0000-0000-000000000001
ACCEPT_OVERPAYMENT=true

# Withdrawal fees + limits (per currency) — see .env.example for full list
WITHDRAWAL_DAILY_LIMIT_INR=100000
WITHDRAWAL_DAILY_LIMIT_USD=1000
WITHDRAWAL_WORKER_INTERVAL_MS=3000
```

### 2. Mobile app

```bash
cd client
npm install
npx expo prebuild --clean     # required after install (native modules need linking)
npx expo run:android          # builds + installs the dev client on a connected device
# or: npx expo run:ios
```

Set the API base URL in [client/config/api.config.ts](./client/config/api.config.ts) to your backend (use `ngrok` / `devtunnels` for local dev so phones can hit it).

### 3. Webhook setup

| Provider          | Endpoint                                     | Auth                                                                                     |
| ----------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Helius**        | `POST https://<host>/api/v1/webhooks/helius` | `HELIUS_WEBHOOK_SECRET` header                                                           |
| **Dodo Payments** | `POST https://<host>/api/v1/webhooks/dodo`   | `webhook-id` + `webhook-timestamp` + `webhook-signature` (Standard Webhooks HMAC-SHA256) |

In the Dodo dashboard → Developer → Webhooks, register your tunnel URL and subscribe to: `payment.succeeded`, `payment.failed`, `subscription.active`, `subscription.renewed`, `subscription.cancelled`, `subscription.expired`, `subscription.failed`, `subscription.on_hold`.

---

## 🔐 Security

| Concern                         | Mitigation                                                                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Bank/account detail leakage     | AES-256-GCM at rest; never serialized into logs                                                                                            |
| Crypto wallet compromise        | Non-custodial — Phantom keeps the private key; backend never sees it                                                                       |
| Replay of stolen webhooks       | 300s timestamp tolerance + HMAC signature (Standard Webhooks + Helius's helius-auth-token)                                                 |
| Token theft                     | Access tokens 15-min TTL · refresh tokens are bcrypt-hashed in DB · single-flight refresh on 401                                           |
| Endpoint abuse                  | express-rate-limit per IP + per user on payment / withdrawal endpoints                                                                     |
| Quote manipulation by client    | Backend recomputes every amount with `Decimal.js` from authoritative live rates within 0.5% tolerance                                      |
| Double-spend on webhook retries | `WalletTransaction.referenceType + referenceId` uniqueness; `creditWallet`/`debitWallet` return existing row instead of creating duplicate |
| Account takeover via OTP        | OTP attempt limits + per-device refresh token rotation                                                                                     |
| Subscription forgery            | `/subscriptions/verify` checks `metadata.userId` against caller JWT before activating                                                      |

---

## 🏆 What we built for Colosseum

Going into the hackathon, the goal was to prove a thesis: **you can hide all the crypto from the end-user and still get crypto's settlement speed and global reach.** What we shipped:

1. **End-to-end working payments**: a real Solana transaction confirms a real fiat credit (or fiat payout) for the recipient, in real time, with a clean mobile UI.
2. **Webhook-driven event architecture**: Helius → backend → state machine → notifications. Idempotent at every layer. Signature-verified at every boundary.
3. **Provider-agnostic disbursement layer**: a `PayoutProvider` interface that lets any future real provider (Razorpay, Wise, Cashfree, Stripe Treasury) be added with zero changes to the rest of the codebase — just one new file + one rails config flip.
4. **Dodo Payments deep integration**:
   - One-time hosted checkout for wallet top-ups (`POST /payments`)
   - Recurring billing for the premium subscription (`POST /subscriptions`)
   - Full Standard Webhooks signature verification with replay protection
   - Three-path activation (webhook + verify + poll) so the user is never stuck waiting
5. **Multi-rail global reach by design**: rails config drives both the client UI (which fields to show) and the server validation. Adding a new country is a config-only change.
6. **Double-entry ledger from day one**: every transaction has a matching debit and credit; periodic invariant check catches any drift.

The codebase is **~25k LOC** with **TypeScript strict-mode** end-to-end on both backend and mobile, and zero TypeScript errors in any of the changed files at the time of submission.

---

## 📜 License

MIT — see [LICENSE](./LICENSE).

---

> If you're a judge reading this — thanks for taking the time. The [Flow walkthroughs](#-flow-walkthroughs) section is the fastest way to grok the architecture in 5 minutes. The Dodo top-up + subscription flows (Flows C and D) are the cleanest demo paths since they need zero Solana setup on your side; the Phantom flows (A and B) need a Phantom wallet with devnet SOL.
