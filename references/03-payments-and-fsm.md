# Payment State Machines, FSM Safety & Bot API Guardrails

## 1. Strict Order State Machines

Never collapse proof submission, payment confirmation, and fulfillment into a
single boolean. Enforce transitions on the server/DB layer.

### A. Telegram Stars (Native Digital Goods)
```text
draft -> invoice_sent -> pre_checkout_approved -> paid -> in_progress -> fulfilled
                                                    |
                                                    +-> refund_requested -> refund_needs_reconcile -> refunded
```
- **`pre_checkout_query` 10-Second Rule:** Telegram requires `answerPreCheckoutQuery`
  within **10 seconds**. Perform only fast local DB checks (order exists, status
  is `invoice_sent`, payment method enabled, not already paid). Never run slow
  external HTTP calls inside `pre_checkout_query`.
- **Safe Refund Flow:**
  1. Never fire `refundStarPayment` on the first tap. Always show a confirmation
     screen with Order ID, buyer handle, and exact Stars amount.
  2. Persist `refund_requested` *before* calling `refundStarPayment` with the
     stored `telegram_payment_charge_id`.
  3. On network timeout/ambiguous error, mark `refund_needs_reconcile` (never
     silently assume failure or success) and expose a safe `Reconcile / Check`
     action.
  4. On duplicate tap, return the existing refund state — never issue a second
     refund call.
- **Compliance:** Implement `/paysupport` and link it clearly. Note that
  Telegram requires Stars for digital goods/subscriptions sold natively inside
  bots.

### B. Manual Crypto (e.g., USDT)
```text
draft -> awaiting_txid (fixed amount, network, address, expiry)
      -> proof_received (TXID stored, deduped globally)
      -> [clarification_requested -> proof_received]
      -> payment_confirmed (operator verified amount + network + destination)
      -> in_progress -> fulfilled
```
- Display exact fixed amount, network (e.g., BEP20/TRC20), and address on one
  screen. Clarify that rate calculation does not perform automatic exchange.
- Reject duplicate TXIDs already attached to another order.
- Validate basic format/network before accepting; on mismatch, tell the buyer
  exactly what to fix and keep the order open for resubmission.

### C. Manual Bank Transfer / Receipt Upload
```text
draft -> awaiting_receipt
      -> proof_received (actual file_id saved; unsupported types rejected)
      -> [clarification_requested -> proof_received]
      -> payment_confirmed -> in_progress -> fulfilled
```
- **Never store only a filename.** Save the Telegram `file_id` and media type
  (photo or PDF document) so the operator can open the actual receipt inside
  Telegram. Reject unsupported file types with a clear recovery hint.
- **Hard Server Guard:** Block `Start work` and `Fulfill` actions unless status
  is `payment_confirmed` (or `paid` for Stars).

## 2. Idempotency & Duplicate Protection

- **One Attempt = One Active Order/Invoice:** Clicking `Pay` twice (or double-
  tapping a slow button) must re-open the *same* active order/invoice rather
  than creating orphan orders.
- **Stale Button Handling:** Embed `order_id` and expected action in callback
  data. When a buyer or admin taps an outdated button from chat history, answer
  with a short toast (`Order #12 is already cancelled`) and refresh the card to
  its current state.
- **Status Text Over Emojis:** Never rely on color/emoji alone to convey status.
  Always pair concise text labels (`Awaiting payment`, `Under review`,
  `Access ready`, `Refunded`) and consistent currency formatting across all
  screens.
- **Clean Up Expiration Dates:** If an order is refunded or rejected, clear or
  hide `Active until` fields so cancelled orders never look active.

## 3. FSM Leak Prevention (Buyer & Admin)

A classic Telegram bot bug: the user taps `Cancel` or `Back` during text input
(email, TXID, fulfillment message, rejection reason), the screen changes, but
`state.clear()` was never called — so their next normal message is silently
captured as form input for the old order.

**Mandatory Rules:**
1. Every `Back`, `Cancel`, `/start`, and `/admin` handler must explicitly call
   `state.clear()` (or pop only the exact sub-state while clearing input wait).
2. Store `target_order_id` in FSM state data and verify the order is still in
   the expected status when the user submits text.
3. Never mix buyer and operator states; isolate admin handlers with a strict
   role filter/middleware so buyers hitting `/admin` or admin callbacks receive
   a clean refusal and zero data leakage.
