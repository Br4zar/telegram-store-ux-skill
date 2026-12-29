# Retention Loops, Behavioral Timing & Lean Analytics

In subscription stores, sustainable profit comes from **D30 / D90 renewals**,
not endlessly buying cold traffic into a leaky funnel. Always **remove
structural friction first** before adding discounts or referral incentives.

## 1. Post-Purchase & Renewal Habit Loop

Design the 30-day cycle around `Cue -> 1-2 Tap Routine -> Immediate Reward`,
relying on calm positive reinforcement rather than fear-of-loss threats.

### Core Touchpoints
1. **Peak-Satisfaction Opt-In (Immediately after delivery):**
   - Right after delivering access, offer a 1-tap toggle: `Remind me 3 days
     before expiry` (creates a clear user commitment while satisfaction is high).
2. **Zero-Anxiety Check-In (+10–15 minutes after activation):**
   - Short message: "Is everything working smoothly? If anything looks off,
     reply here or tap Support — we'll fix it fast."
   - Eliminates post-purchase buyer's remorse and catches activation issues
     before the customer leaves silently.
3. **Abandoned Checkout Recovery (Single Gentle Nudge):**
   - If a buyer creates an order and stops before paying, send **at most one**
     neutral reminder after 30–60 minutes with two buttons:
     - `[Resume order #42]` (jumps directly back to the saved checkout screen)
     - `[Remind me later]` with calm presets (`Tonight`, `Monday morning`)
4. **3-Day Renewal Cue (Day 27 of 30, calm daytime/evening slot):**
   - Frame around protecting workflow continuity, never panic:
     *"Your Pro Plan ends in 3 days. Renew in 2 taps to keep your account
     running without interruption."*
   - Button `[Renew 30 days — same method]` skips the catalog and pre-selects
     the buyer's previous plan and payment method.
   - Pair with an immediate micro-reward (instant confirmation + optional
     `+2 bonus days` or loyalty streak perk on consecutive renewals).
5. **No-Guilt Reactivation ("Fresh Start" Timing):**
   - Schedule win-back messages for churned users (14–30 days lapsed) and store
     promotions on natural calendar resets: **Monday morning, 1st of the month,
     or start of a season** — avoid random mid-week "placebo" dates.
   - Frame without guilt: *"New month, fresh start — reactivate your plan in
     one tap whenever you're ready."*
   - Offer new services at moments of routine transition (right at renewal or
     after a pause), framed as a low-commitment trial or small curated pick
     (1–2 options max to avoid decision fatigue).

## 2. Non-Spammy Referral Mechanics (Private-Chat Native)

People rarely share generic "invite 5 friends for $1" spam in public feeds, but
they readily recommend trusted tools in **1-on-1 and team chats** when it makes
them look helpful.

- **Give-Get Framing:** Trigger the referral offer only at peak satisfaction
  (right after fast delivery or a helpful support interaction). Give the buyer
  a shareable utility card/code: *"Gift a colleague 15% off their first month +
  get credit toward your next renewal."*
- **Team / Pair Context:** After a buyer's 2nd renewal, offer a simple
  `Add a teammate / friend` option with a shared discount.

## 3. Avoid Overbuilding: The 25% Click-Test Filter

Before coding a new product integration, complex loyalty program, or external
website:
1. Pre-register your success criterion *before* launching the test (prevents
   hindsight bias).
2. Run a lightweight **click-test** inside the bot (e.g., a menu button or
   post-purchase poll: *"Which service should we add next?"* or *"Gift a friend
   15% off"*).
3. **Decision Threshold:** Build full backend support only for features/SKUs
   that achieve **>= 25% click-through** among exposed active users. Drop or
   reframe anything that gets a lukewarm response.

## 4. Lightweight Event Analytics (No Heavy SaaS Required)

Add a single `events` table to SQLite/PostgreSQL:
```sql
CREATE TABLE IF NOT EXISTS events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER NOT NULL,
    event_name TEXT NOT NULL,
    payload_json TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Track These 8 Core Events
1. `bot_started` (`source` from deep-link)
2. `product_viewed` (`product_id`)
3. `checkout_started` (`product_id`, `price`, `currency`)
4. `payment_initiated` (`order_id`, `method`)
5. `payment_confirmed` (`order_id`, `method`, `amount`)
6. `order_fulfilled` (`order_id`, `fulfillment_seconds`)
7. `order_dropped` (`order_id`, `reason`: `cancelled` / `rejected` / `refunded`)
8. `retention_action` (`type`: `reminder_clicked` / `renewal_paid` / `click_test_hit`)

### Vanity Metrics vs. Actionable Metrics (`/stats` weekly summary)

| Ignore as Primary KPI (Vanity) | Track Weekly by Cohort (Actionable) |
| :--- | :--- |
| Total cumulative `/start` count | `Start -> Product View -> Payment Initiated -> Paid` step conversion |
| Channel subscriber count | Abandoned checkout rate broken down by payment method |
| Total messages sent | Median time from `payment_confirmed` to `order_fulfilled` (SLA) |
| Total orders ever | **D30 Renewal Rate** (% of last month's buyers who renewed) |
| Likes on promo posts | Click-test CTR (against the 25% build threshold) |
