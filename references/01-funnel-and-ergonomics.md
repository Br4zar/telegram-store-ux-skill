# Funnel Architecture & Mobile Ergonomics

## 1. The 3-Click Rule & Friction Math

Every unnecessary tap in a Telegram checkout flow drops a large share of
buyers; forcing a user out of Telegram to an external site or requiring extra
sign-ups causes the steepest drop-off.

**Target Buyer Path (<= 3 taps to payment):**
1. `/start` -> Show flagship product card immediately if the store has only 1
   active product/category (never show a redundant 1-item category menu).
2. Tap `Buy / Select Plan` -> Show final price, duration, guarantee/refund
   summary, and payment methods directly underneath.
3. Tap `Pay` -> Native invoice or exact payment instructions.

**Cut Ruthlessly From the First 3 Taps:**
- Forced channel subscription gates before viewing prices.
- Language or currency pickers when 90%+ of traffic uses one default (move to
  Settings).
- Collecting account email/username *before* the buyer has seen the price and
  decided to pay (collect only when strictly required, with a 1-line reason).
- Long welcome walls of text explaining terms and history on `/start`.

## 2. Familiar Navigation, Novel Packaging

Users manage attention defensively in messengers. Do not force them to learn a
custom UI grammar.

- **Keep 100% Familiar:** Main menu layout, standard labels (`Catalog`,
  `My Orders`, `Support`, `Back`, `Cancel`), exact service names and durations,
  and predictable checkout steps.
- **Put Novelty Here:** Curated use-case bundles (e.g., "Work + AI pack"),
  calm human microcopy, clean visual banners, and fast post-purchase care.

## 3. The "Zero-Context Reader" Test

Assume new buyers skim buttons and numbers without reading paragraphs.
- First screen must be readable in **under 3 seconds**: 1–2 short lines of value
  + primary action button.
- Show a lightweight progress cue on multi-step flows (`Step 2 of 3: Choose
  payment method`) to prevent abandonment from perceived complexity.
- Pre-fill everything the bot already knows (username, previously used email or
  payment method) with a 1-tap option to change it.

## 4. Deep-Linking for Ads & External Traffic

Never send ad traffic or landing-page clicks to a generic `/start` menu when
they clicked on a specific product.
- Use Telegram deep-links: `https://t.me/<bot>?start=p_<product_slug>__src_<campaign>`
- Parse the payload on `/start`: log `source` for attribution and open the
  exact product card immediately (1–2 taps to payment).

## 5. Mobile Telegram UI Limits & Media Rules

| Element | Hard Limit / Safe Target | Why |
| :--- | :--- | :--- |
| Photo `caption` | Max 1,024 chars (target **250–450 chars**) | Keeps banner + text + buttons above the fold on 360px screens |
| Text message | Max 4,096 chars (target **<= 600 chars**) | Prevents wall-of-text fatigue |
| Inline button (1 col) | **<= 24–28 chars** | Avoids `...` truncation on narrow phones |
| Inline button (2 col) | **<= 12–14 chars** | Prevents clipped words side-by-side |
| Screen banner ratio | **16:9** or **2:1** landscape | Square/vertical photos push buttons off-screen |

### Safe `editMessageMedia` Banner Pattern
- Cache Telegram `file_id` values in config/DB (e.g., `banners.json` with slots
  `menu`, `product`, `payment`, `access`, `help`). If a slot is empty, fall back
  cleanly to plain text.
- **Critical Bot API Constraint:** `editMessageMedia` can swap photo -> photo,
  but **cannot** convert a photo message into a text-only message (or vice
  versa).
- **Recommended Pattern:** Use banners on browse/status screens (`menu`,
  `product`, `payment`, `access`, `help`). Keep input forms (email, receipt
  upload, TXID) and all admin screens **text-only**. When entering a text form
  from a banner screen, send a clean prompt message (or delete/replace cleanly)
  and return to the updated single order card once input completes.
- Always call `answerCallbackQuery()` immediately on every button press so the
  loading spinner disappears.
