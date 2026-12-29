# Zero-Cost QA & Mock E2E Testing Playbook

Never test a seller bot's checkout, delivery, or refund logic with real money
during development. Split verification into two clean stages.

## Stage 1: Isolated Mock Mode (Real Telegram UI, Zero Money)

Run the bot in a closed pilot (whitelisted test buyer + test operator accounts)
with `PAYMENT_MODE=mock` and a dedicated database (e.g., `mock.db`).

**Mandatory Safety Guards in Mock Mode:**
- Hard-block real `sendInvoice`, `refundStarPayment`, and real
  `answerPreCheckoutQuery` approvals *before* any HTTP request to Telegram API.
- Label every test screen, order, and notification clearly with `[TEST]`.
- Use obviously fictional bank/crypto details (e.g., `TEST-ONLY-DO-NOT-SEND`)
  so no tester can accidentally transfer real funds.
- Ensure strictly **one polling process per bot token**.

### 10-Scenario E2E Test Matrix

| # | Scenario | Pass Criteria |
| :--- | :--- | :--- |
| 1 | **Happy Path (Mock Stars)** | Buyer simulates payment -> order appears in admin queue -> admin takes in work -> previews delivery -> confirms -> buyer card updates to `Access ready`. |
| 2 | **Buyer Cancel & FSM Reset** | Buyer enters email/input step -> taps `Cancel` -> sends plain text message -> bot does NOT treat text as form input or reopen checkout. |
| 3 | **Admin Reject & FSM Reset** | Admin opens rejection form -> taps `Cancel` -> sends plain text -> bot ignores it; then admin submits reason -> sees preview -> confirms -> buyer receives reason + next action. |
| 4 | **Safe Refund & Timeout Reconcile** | Admin taps `Refund` -> sees confirmation with exact amount -> simulates timeout (`refund_needs_reconcile`) -> reconciles to `refunded` -> second tap returns existing result (no double refund). |
| 5 | **Double-Tap & Stale Buttons** | Rapid double-tap on `Pay` creates only 1 order; tapping an old button from chat history shows a toast and refreshes to current status without duplicating actions. |
| 6 | **Manual Bank Receipt (PDF/Photo)** | Buyer uploads test PDF -> status is `proof_received` (NOT `paid`) -> admin opens actual file -> `Fulfill` is blocked until admin taps `Confirm payment` -> reusing same receipt on another order is rejected. |
| 7 | **Manual Crypto (USDT)** | Wrong network or amount is rejected with clear fix hint -> valid test TXID enters `proof_received` -> admin can request clarification -> buyer resubmits -> admin confirms and fulfills. |
| 8 | **Payments Paused (No Dead End)** | Disable all payment methods -> product card clearly explains the pause, hides broken pay buttons, and keeps `My Orders` and `Support` accessible. |
| 9 | **Role Isolation & Queue Return** | Buyer sending `/admin` or admin callback gets clean refusal; admin opening an order from `All Orders` and tapping `Back to list` returns to `All Orders`, not the active queue. |
| 10 | **Banner + Mobile Ergonomics** | Test on a real smartphone (not only desktop/API): `editMessageMedia` transitions work cleanly, photo-to-text form transitions never crash, buttons are not clipped, and key info fits above the fold. |

### Benchmark Before & After
Record these numbers before and after refactoring:
- Taps from `/start` to seeing final price in settlement currency.
- Taps from `/start` to payment confirmation screen.
- Bot response latency per step (excluding human reading time).
- Number of chat messages generated per single order lifecycle.

## Stage 2: Telegram Test Environment (Native Stars Verification)

Before opening to public traffic with real Telegram Stars:
1. Create test accounts and a dedicated test bot in Telegram's Test Environment
   with its own token and clean database.
2. Verify native `sendInvoice`, `<10s` `pre_checkout_query` response,
   `successful_payment` webhook/update handling, and live `refundStarPayment`
   balance settlement.
3. Only after Stage 1 and Stage 2 pass: disable `mock` mode, switch to the
   clean production DB, set real `SUPPORT_USERNAME`, remove pilot whitelists,
   and rotate any bot token that was ever exposed in local archives.
