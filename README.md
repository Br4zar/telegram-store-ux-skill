# Telegram Store UX Skill (`telegram-store-ux`)

> **Русская версия:** [README.ru.md](./README.ru.md)

An Agent Skill (`SKILL.md`) for auditing, designing, and hardening **Telegram digital goods & subscription store bots** (`aiogram`, `python-telegram-bot`, `grammY`, `Telegraf`).

While framework skills teach coding agents *how to write handlers and keyboards*, this skill teaches them **product UX, conversion copywriting, payment state-machine safety, operator ergonomics, retention loops, and zero-cost E2E QA** — built from real-world audits and behavioral UX principles.

## What This Skill Solves

- **Leaky Funnels:** Cuts `/start -> price -> payment` down to **<= 3 taps**, removes dead ends when payments are paused, and adds deep-link attribution.
- **Dangerous Payment & FSM Bugs:** Enforces strict state boundaries (`proof_received != paid`), prevents FSM state leaks on `Cancel`/`Back`, protects `pre_checkout_query` 10-second timeouts, adds confirmation + timeout reconciliation for Telegram Stars refunds, and blocks duplicate orders/receipts.
- **Low-Trust Bot Copy:** Replaces server jargon, passive voice, and pushy hype with calm, plain-language UX writing that addresses buyer anxiety upfront.
- **Clumsy Admin Panels:** Adds filtered queues, return-to-origin navigation, and mandatory preview screens before sending credentials, rejections, or refunds.
- **One-Off Buyers:** Designs non-spammy 30-day renewal loops, post-purchase check-ins, contextual referrals, 25% click-tests before building new features, and lightweight SQLite/Postgres event analytics.
- **Unsafe Testing:** Provides a 10-scenario E2E mock QA playbook that tests both buyer and admin roles in Telegram without spending real money.

## Repository Structure

Uses progressive disclosure so your coding agent keeps a lean context window and loads deep modules only when needed:

```text
telegram-store-ux-skill/
├── SKILL.md                                  # Main dispatcher, invariants & 5-step workflow
├── README.md                                 # English documentation
├── README.ru.md                              # Russian documentation
├── LICENSE                                   # MIT License
├── references/
│   ├── 01-funnel-and-ergonomics.md           # 3-click funnel, deep-links, mobile UI limits, editMessageMedia
│   ├── 02-copywriting-and-trust.md           # Plain UX copy, pricing clarity, Bad->Good matrix, support scripts
│   ├── 03-payments-and-fsm.md                # Stars/USDT/bank state machines, FSM cleanup, idempotency
│   ├── 04-admin-ops-ux.md                    # Filtered queues, preview-before-send, role isolation
│   ├── 05-retention-and-analytics.md         # Renewal loops, Fresh Start timing, 25% click-tests, event SQL
│   └── 06-qa-mock-playbook.md                # Isolated mock mode & 10-scenario E2E QA matrix
└── examples/
    ├── audit-report-template.md              # Standard output format for pre-edit audits
    └── screen-map-example.md                 # Reference buyer & admin screen map
```

## Installation

Clone into your project's `.agents/skills/` directory (compatible with Codex, Claude Code, Antigravity, Cursor, and other Agent Skills-compatible tools):

```bash
git clone https://github.com/Br4zar/telegram-store-ux-skill.git .agents/skills/telegram-store-ux
```

*(Inspect `SKILL.md` and `references/` before use — this repository contains pure Markdown guidelines with zero executable scripts.)*

## Recommended First Prompt

Run an audit **before** letting the agent modify code:

```text
Using the telegram-store-ux skill, run a full UX, copywriting, payment-safety, and admin-ops audit of this Telegram store bot without modifying code yet.

1. Map the full buyer flow and admin flow based on the actual handlers, keyboards, FSM states, and DB schema.
2. List all P1 (financial/FSM/dead-end/proof risks) and P2 (friction/copy/mobile UI) issues with exact file:line references.
3. Propose an updated <=3-click screen map and a free isolated mock E2E test plan.

Stop after presenting the audit and wait for my approval before editing any files.
```

## License

MIT — see [LICENSE](./LICENSE).
