---
name: telegram-store-ux
description: >
  Product UX, conversion copywriting, payment state-machine safety, admin ops,
  retention loops, and mock E2E QA for Telegram digital goods and subscription
  store bots (aiogram, python-telegram-bot, grammY, Telegraf). Use when
  auditing, designing, or refactoring a Telegram seller bot's buyer funnel,
  pricing cards, UX copy, Stars/crypto/manual payment flows, operator admin
  panel, renewal reminders, analytics, or free mock test suite. Do NOT use for
  unrelated chat/utility bots or rewriting the bot framework.
---

# Telegram Store UX & Conversion Skill

Design, audit, and harden Telegram bots that sell digital subscriptions, keys,
or services. This skill complements framework skills (e.g., `aiogram` / `grammY`)
by governing **buyer conversion, trust, payment safety, admin ergonomics,
retention, and zero-cost E2E verification**.

Always write user-facing bot copy and audit reports in the target bot's language.

## Core Invariants (Non-Negotiable)

1. **Audit Before Editing:** On an existing repository, inspect handlers,
   keyboards, FSM states, and DB schema first. Deliver a prioritized audit
   (`P1` / `P2`) and proposed screen map; wait for confirmation before editing
   code.
2. **Preserve the Existing Stack:** Never migrate the bot to another framework
   (e.g., do not force `aiogram-dialog` onto a standard `aiogram` codebase)
   unless explicitly requested.
3. **3-Click Funnel & Transparent Pricing:** A buyer must see the final price
   (in the actual settlement currency), duration, and refund/guarantee rules
   within **1–2 taps** of `/start`, and reach payment within **3 taps**.
4. **Strict Payment State Boundaries:**
   - Never label an unverified manual receipt/TXID as "Paid". Separate
     `awaiting_proof` -> `proof_received` -> `payment_confirmed` -> `fulfilled`.
   - Enforce server-side guards: fulfillment is impossible before confirmed
     payment; refunds require a confirmation step with exact amount, idempotency
     key, and timeout reconciliation.
5. **Clean State & Single-Card UI:** Every `Back` / `Cancel` button must clear
   active FSM input states. Stale inline buttons must return the current order
   status without executing duplicate actions. Update a single order card in
   place instead of spamming chat history.
6. **Zero-Cost Safe Testing:** Never test payment or refund flows with real
   money by default. Use an isolated mock payment mode on a separate database
   that hard-blocks real `sendInvoice` / `refundStarPayment` calls, followed by
   Telegram Test Environment for native Stars verification.

## 5-Step Execution Workflow

1. **Map Both Roles:** Trace the full buyer path (`/start` -> catalog/product ->
   checkout -> payment -> status -> delivery -> support/refund) and the full
   admin path (`/admin` -> queue/filters -> order card -> verification ->
   preview -> delivery/rejection/refund).
2. **Audit Against Reference Modules:** Load only the reference files relevant
   to the current task (see map below). Classify findings as **P1** (financial
   risk, stuck FSM, broken proof/refund, dead-end checkout) or **P2** (extra
   clicks, jargon, spammy messages, clipped mobile buttons).
3. **Propose Target Screen Map & Copy:** Use `examples/audit-report-template.md`
   and `examples/screen-map-example.md` as structural baselines. Present the
   plan and pause for approval.
4. **Implement Safely:** Apply fixes without breaking existing production data.
   Keep banner support optional via cached `file_id` with automatic text
   fallback. Keep data-entry forms and admin screens text-only.
5. **Verify End-to-End in Mock Mode:** Run the full buyer + admin test matrix
   from `references/qa-mock-playbook.md` and report before/after click counts,
   response latency, and pass/fail status per scenario.

## Reference Modules (Load On Demand)

| File | Load When Working On |
| :--- | :--- |
| `references/01-funnel-and-ergonomics.md` | `/start`, navigation, 3-click funnel, deep-links, mobile button/caption limits, `editMessageMedia` transitions |
| `references/02-copywriting-and-trust.md` | Bot texts, buttons, error messages, pricing cards, objection handling, support de-escalation scripts |
| `references/03-payments-and-fsm.md` | Telegram Stars (`pre_checkout_query`, refunds), manual USDT/bank transfers, FSM cleanup, idempotency |
| `references/04-admin-ops-ux.md` | Operator panel, queues/filters, return-to-origin navigation, mandatory action previews, role isolation |
| `references/05-retention-and-analytics.md` | Renewal reminders, post-purchase check-ins, referral loops, 25% click-tests, SQLite/Postgres event tracking |
| `references/06-qa-mock-playbook.md` | Isolated mock payment mode, 10-scenario E2E test matrix, Telegram Test Environment handoff |
