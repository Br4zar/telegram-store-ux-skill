# Reference Target Screen Map (Digital Subscription Bot)

## Buyer Flow (3 Taps to Payment)

```text
/start (or deep-link ?start=p_pro__src_ad1)
  │
  ├─► [Banner: menu] Main Menu (skipped if only 1 active product)
  │     ├─► Catalog / Flagship Product
  │     ├─► My Orders
  │     └─► Support & FAQ
  │
  ├─► [Banner: product] Product Card (Tap 1)
  │     Shows: Plan name, duration, final price (settlement currency),
  │     guarantee & refund rule, SLA ("usually 5–15 min").
  │     Buttons: [Buy — 1,050 Stars] [Other methods] [Support]
  │
  ├─► [Text Form, only if needed] Input Account Email
  │     1-line reason why email is needed. [Skip / Use saved] [Cancel -> clears FSM]
  │
  ├─► [Banner: payment] Checkout & Payment (Tap 2 -> Tap 3)
  │     Shows: Order #ID, summary, payment method selector.
  │     - Stars -> Native Invoice (1 active invoice per attempt)
  │     - USDT -> Fixed amount + network + address -> [I sent transfer -> TXID form]
  │     - Bank -> Details -> [Upload receipt PDF/Photo]
  │     Buttons: [Pay] [Cancel order] [Ask about #ID]
  │
  └─► [Single Updating Card] Order Status
        awaiting_payment -> proof_received ("Under review") -> in_progress
        -> [Banner: access] "Access ready!" + instructions + [Remind in 27 days]
```

## Admin Flow (Safe Operations)

```text
/admin (strict admin_id filter)
  ├─► [Needs Verification (N)]   -> filtered list (proof_received)
  ├─► [Ready to Fulfill (N)]     -> filtered list (paid / payment_confirmed / in_progress)
  ├─► [Refunds & Issues (N)]     -> filtered list (refund_requested / reconcile)
  ├─► [All Orders]               -> paginated history
  └─► [Weekly Stats (/stats)]    -> funnel conversion, SLA, D30 retention, click-test CTR

Order Card (preserves origin list + page)
  ├─► If proof_received: [View file/TXID] [Confirm Payment] [Ask Clarification] [Reject -> Preview]
  ├─► If paid/confirmed: [Take in Work] [Fulfill -> Preview -> Send] [Refund Stars -> Confirm Amount]
  ├─► If closed:         [Details (cost/log)] only — destructive/fulfill actions hidden
  └─► [Back to List]     -> returns to exact origin tab & page
```
