# Conversion Copywriting, Pricing Clarity & Trust

## 1. Plain-Language UX Writing Rules

Write like a calm, competent human — never like a server log or a pushy ad.

1. **Break the Curse of Knowledge:** Never expose internal codes, gateway
   errors, or crypto/billing jargon (`403`, `recurring token`, `3DS session`,
   `blockchain confirmation`). Explain what happened and the next step.
2. **Focus on Concrete Reality:** Describe what the buyer gets in plain terms
   instead of vague promises about "enhanced service levels".
3. **Kill Nominalizations ("Zombie Nouns"):** Replace heavy noun phrases with
   direct verbs (`Perform payment execution` -> `Pay 1,890 RUB`).
4. **Cut Abstract Filler Words:** Delete empty meta-words (`process`, `model`,
   `level`, `approach`, `framework`, `functionality`).
5. **Use Active Voice:** State clearly who did what (`We couldn't charge the
   card` instead of `The debiting of funds was not carried out`).
6. **Eliminate Hedging; State Concrete Consequences:** Replace vague legal
   disclaimers with exact outcomes (`If you cancel now, access ends on Jan 15`).
7. **One Short Sentence Over Two Long Ones:** Every extra word consumes mobile
   attention. Trim button labels to `Verb + Object` (`Extend 30 days`).
8. **Test on an Outsider:** If a first-time user pauses to ask "what do I tap
   here?", rewrite the screen before shipping.

## 2. Building Trust Without Hype

In Telegram commerce, the buyer's #1 fear is paying a stranger and getting
ghosted. Loud hype ("🔥 100% BEST GUARANTEE 🔥") triggers skepticism.

- **Name the Anxiety First:** Acknowledge upfront that paying a Telegram store
  can feel risky, and point to verifiable proof (an open-comments reviews
  channel, clear refund rules, a live human operator).
- **Show Human Accountability:** Admit realistic edge cases upfront (e.g.,
  "Activation usually takes 5–15 minutes; if a payment gateway slows down, we
  message you right away and stay in touch until it works").
- **Embed Objection Answers Directly in UI:**
  - *Fear of losing account:* On the email input screen, add 1 line explaining
    why the email is needed and that no password is required (or exact safe
    activation flow).
  - *Fear of mid-month drop:* Put a 1-line guarantee right under the price
    ("30-day warranty: we replace or refund the remainder if access drops").
  - *Confusion about Stars/USDT:* Add a 1–2 line plain explanation right on the
    payment picker ("Stars = built-in Telegram currency, card data stays in
    Telegram"; "USDT = digital dollar, we show exact amount and network").

## 3. Non-Manipulative Pricing & Tier Architecture

- **No Fake Urgency or Anchors:** Avoid fake crossed-out prices and resetting
  countdown timers — they destroy trust on repeat visits.
- **Dual-Currency Transparency:** Never show local fiat on the product card and
  surprise the buyer with a different Stars/USDT total at checkout. Always show
  the exact settlement amount upfront (e.g., `1,050 Stars (≈ $19)`), and lock
  crypto exchange rates per order for a stated window (e.g., 20 minutes).
- **Clean Tier Separation:**
  - 1 tier: open the card directly.
  - 2–3 tiers: differentiate by *use case* (e.g., "On your own account — keeps
    history" vs "Ready-made account — faster & cheaper"), not confusing specs.
  - Multi-month tiers: state savings in concrete currency (`Save $12`), not
    abstract percentages.

## 4. Bad -> Good Copy Matrix

| Screen | Bad (Jargon / Hype / Passive) | Good (Clear / Calm / Concrete) |
| :--- | :--- | :--- |
| `/start` | "Welcome to the #1 innovative digital platform! Click below to explore our service ecosystem." | "Digital subscriptions without a foreign card. Final price, activation time, and refund rules are shown upfront." |
| Product Card | "Premium Tier: extended access level within our unified service model. 100% guarantee!" | "Pro Plan — 30 days on your own account. Keeps all history. Final price: 1,050 Stars. Full refund if we can't activate." |
| Button | "Proceed to Subscription Renewal Execution" | "Renew for 30 days" |
| Payment Error | "Gateway auth failed: invalid payment token (err 403)." | "Payment didn't go through. Check your balance or try another method — your order is still saved." |
| Manual Proof | "Your order has been paid! Please await processing." | "Receipt received. Operator is verifying the transfer (usually 5–15 min). We'll update this card automatically." |
| Paused Payments | *(Shows 'Choose payment method' with only a 'Back' button)* | "Payments are temporarily paused for maintenance. Your existing orders still work; tap Support if you need help." |
| Renewal Reminder | "URGENT! Your access expires in 2 hours or you will lose everything!" | "Your Pro Plan ends in 3 days. Tap below to renew for 30 days without interrupting your work." |
| Order Cancellation | "Under certain conditions, cancellation may terminate access to features." | "Cancel order #42? No money was charged. You can re-order anytime from the catalog." |

## 5. Support De-Escalation Templates (Live Operator)

Keep operator replies direct, accountable, and free of defensive bureaucracy:
- **Activation delay:** "Hi! I see order #42 — the payment went through, and
  activation is taking ~15 min longer than usual on the provider side. I'm
  tracking it personally and will message you the moment it's live."
- **Subscription dropped early:** "Sorry about that — I checked order #42, your
  warranty is active. We can restore access within 20 minutes or refund the
  remaining days right now. Which do you prefer?"
- **Refund request:** "Got it, initiating the refund for order #42 (1,050
  Stars) now. I'll send confirmation here as soon as it settles."
