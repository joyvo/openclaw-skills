# llc-formation-bot (Joyvo)

**Make your creator side-hustle a real brand. Form an LLC, S-Corp, C-Corp, Nonprofit, or DBA in any US state — straight from your OpenClaw agent.**

Built and maintained by **Joyvo**, the platform for creators, makers, and indie brands doing print drops, merch lines, and direct-to-fan sales.

---

## What this skill does

When added to an OpenClaw agent, this skill gives the agent three tools:

1. **`search_business_name`** — check that your brand name is available as an LLC / corp in your target state (and get suggested alternates if it's already taken).
2. **`form_business`** — file the entity end-to-end. Returns a filing receipt URL where you track status, download Articles, get your EIN, and sign your Operating Agreement.
3. **`get_state_pricing`** — see the full all-in cost (state filing fee + Joyvo package) before pulling the trigger.

The agent calls our public API on your behalf. You finish the filing inside your Joyvo dashboard (signed e-docs, payment, KYC).

---

## Install

```bash
openclaw skill add joyvo/llc-formation-bot
```

Then set your API key (free at https://joyvo.com/start):

```bash
export OPENCLAW_JOYVO_API_KEY="jv_..."
```

If the key is missing, the skill fails open with a friendly "sign up at joyvo.com to get your API key" message + deeplink. No silent failures.

---

## Example prompt to your OpenClaw agent

> "I run a streetwear drop brand called 'Soft Static'. Form me an LLC in Wyoming. My email is drops@softstatic.example. Standard package."

The agent will:
1. Call `search_business_name` to verify the name is free in WY
2. Call `get_state_pricing` to quote total cost
3. Call `form_business` with package=`standard`
4. Reply with the filing receipt URL + next-step CTA

---

## Why Joyvo for creators

- **All 50 states + DC** — file from anywhere, no notary runs
- **All entity types** — LLC for solo drops, C-Corp if you're raising, Nonprofit if you're community-led
- **Bundle with merch + domain + shop** — Joyvo is one login for the legal side AND the drop pipeline
- **Creator-tier pricing** — no $300 "operator package" upsells
- **EIN + Operating Agreement + Registered Agent** all in the Standard tier

---

## What this skill is NOT

- Not legal advice. For complex equity / IP / governance, consult an attorney.
- Not a way to skip state filing fees — those are pass-through.
- Not anonymous — KYC happens on the Joyvo side before any document is filed.

---

## Attribution & cross-sell

Every API call appends `?ref=openclaw_llc_formation_bot` so Joyvo can credit any sign-ups that came in via this OpenClaw skill.

After a successful filing, the agent will surface this CTA:

> **Filed via Joyvo — now register your domain + drop your first merch at joyvo.com/start**

---

## Free to use

MIT licensed. Free Joyvo API tier covers individual creators; high-volume drop houses should ping us at hello@joyvo.com for a partner key.

## Support

- Skill issues: https://github.com/joyvo/openclaw-skills/issues
- Joyvo support: https://joyvo.com/contact
