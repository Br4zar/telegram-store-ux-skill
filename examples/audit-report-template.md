# UI/UX & Safety Audit Template

Use this structure when reporting Step 2 (Audit Before Editing).

## 1. Environment & Scope Checked
- Framework & version (e.g., `aiogram 3.x`)
- Verified via live Telegram chat (buyer + admin roles) vs. code inspection
- Payment modes inspected (Stars / USDT / Bank transfer)

## 2. Current Screen Maps
- **Buyer Map:** Table of `Screen | Forward Actions | Back/Cancel Behavior & Issues`
- **Admin Map:** Table of `Screen | Actions | State & Navigation Issues`

## 3. Prioritized Findings

| Priority & Evidence | Current Behavior | Proposed Fix |
| :--- | :--- | :--- |
| **P1** (`file:line` / live test) | *(e.g., Cancel button leaves FSM input active)* | *(Clear FSM state, invalidate stale buttons)* |
| **P1** (`file:line`) | *(e.g., Manual receipt immediately sets status to Paid)* | *(Split into `proof_received` -> `payment_confirmed`)* |
| **P2** (`file:line`) | *(e.g., 4 taps from `/start` to see price)* | *(Show final price & refund rules on product card)* |

## 4. Target Screen Structure
- Proposed buyer path (<= 3 taps to payment)
- Proposed admin path (filtered queues + preview before send)

## 5. Free E2E Mock Test Plan
- Mock mode config (`mock.db`, hard-blocked real API calls, `[TEST]` tags)
- Scenarios to run and metrics to compare before/after

*Status: No code or copy modified yet. Awaiting approval to proceed.*
