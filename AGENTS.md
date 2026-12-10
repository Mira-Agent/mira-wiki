# Mira wiki: instructions for writers and AI agents

## About this project

- Public help site for Mira (@mira), an AI assistant in Telegram. Live at [https://wiki.mira.tg](https://wiki.mira.tg).
- Pages are MDX files with YAML frontmatter. Configuration and navigation live in `docs.json`.
- Readers are Mira users, not developers. Write for someone who uses Telegram and has never seen the code.

## Terminology

- The currency inside Mira is **tokens** (🪙). Never write "credits" or "coins".
- Plans: **Free plan**, **Mira Pro**, **Mira Pro Max**. Never mention internal tiers (talk, tier-1, tier-2, tier-3).
- Telegram Stars (⭐) is how users pay.
- Walt is the trading section of @wallet. Mira trades through Walt.
- The mini-app opens with the button at the bottom of the chat with Mira. `/credits` shows the balance; it doesn't open the mini-app.

## Style

- Plain, human English. Short sentences, one idea each. Second person ("you"), active voice.
- Give real example requests in quotes, the way a user would write them to Mira.
- No marketing words, no hype, no em dashes.
- Sentence case for headings. Bold for buttons and UI labels.
- Every page starts with a line `Last updated: <Month D, YYYY>` right after the frontmatter. Update it when you change the page.

## Content rules

- Every fact must match the current product. Prices, limits and features change: check them before you publish.
- Prices only in tokens (🪙) and Stars (⭐). Never show dollar amounts for plans or limits.
- Don't document beta features, features behind disabled flags, or internal tools.
- Don't promise privacy that the product doesn't give. Link to [https://mira.tg/privacy](https://mira.tg/privacy) and [https://mira.tg/terms-of-use](https://mira.tg/terms-of-use).
- Trading: say plainly that it uses real money and can lose the whole trade amount. Don't promise results.
- Don't write bare @usernames in text. Name the bot and put the link in it: [Mira](https://t.me/mira), [Mira support](https://t.me/mira_support_team), [Wallet](https://t.me/wallet). Keep `@mira` only where the user must type it, for example a mention in a group.
- Lay out lists of examples in `<Columns cols={2}>` with cards, not as one long text.
