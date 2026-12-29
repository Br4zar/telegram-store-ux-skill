# Admin & Operator UX Guidelines

An error-prone admin panel costs real money (sending wrong credentials,
accidentally refunding, or missing paid orders). Design the operator interface
for **speed with guardrails**.

## 1. Queue Structure & Navigation

- **Separate Queues with Filters:** Do not lump unverified manual receipts,
  paid orders awaiting fulfillment, and completed history into one flat list.
  Provide clear filter tabs:
  - `Needs Verification` (`proof_received`)
  - `Ready to Fulfill` (`paid` / `payment_confirmed` / `in_progress`)
  - `Refunds / Issues` (`refund_requested` / `refund_needs_reconcile`)
  - `All Orders` (paginated)
- **Return-to-Origin Navigation:** Encode the originating list filter and page
  in the order-card context (e.g., `admin:list:all:p2`). Clicking `Back to list`
  from an order opened via `All Orders` must return to `All Orders` (same page),
  never dump the operator into an empty working queue.
- **Scannable List Rows:** Show `#ID · Short Product · Plain Status` without
  mid-word truncation and without relying solely on emojis.

## 2. Mandatory Preview Before High-Impact Actions

Never execute customer-facing or financial actions immediately after text input
or on a single tap.

| Admin Action | Required Flow |
| :--- | :--- |
| **Manual Fulfillment** | Enter access text/credentials -> **Preview screen** (Order #ID, buyer, exact text buyer will receive) -> `[Confirm & Send]` / `[Edit]` / `[Cancel]` |
| **Order Rejection** | Enter rejection reason -> **Preview screen** (Order #ID, reason) -> `[Confirm Reject]` / `[Cancel]` |
| **Clarification Request** | Enter what is missing (e.g., wrong network/unclear receipt) -> **Preview** -> `[Send to Buyer]` (keeps order open) |
| **Stars Refund** | Tap `Refund Stars` -> **Confirmation screen** (Order #ID, exact Stars amount) -> `[Confirm Refund]` / `[Cancel]` |

## 3. Contextual Actions Only

Hide irrelevant buttons based on order state:
- **Cancelled / Rejected / Refunded orders:** Hide `Fulfill`, `Take in work`,
  `Edit cost`, and `Message buyer` (or move accounting fields into a secondary
  `Details` submenu).
- **Unpaid / `proof_received` orders:** Show `Open receipt / TXID`,
  `Confirm payment`, `Request clarification`, and `Reject`. Hide `Fulfill`
  until payment is confirmed.
- **Fulfilled orders:** Show delivery summary, `Refund` (if eligible), and
  `Details`.

## 4. Role Isolation & Support Routing

- Enforce `admin_id` checks on every admin command **and** every `admin:*`
  callback query.
- Keep the support contact configurable via environment variable
  (`SUPPORT_USERNAME`) so staging/pilot tests never route a test buyer to
  themselves.
- Include order context when a buyer taps `Contact Support` from an order card
  (e.g., pre-formatted order number `#42` or deep-link text) so the operator
  does not waste time asking "what did you buy?".
