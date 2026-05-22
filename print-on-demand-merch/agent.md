# print-on-demand-merch (Joyvo — the drop pipeline)

**Design, price, and drop merch — straight from your OpenClaw agent.**

This is the skill we built Joyvo for. Streetwear drops, indie maker launches, creator collabs, music merch — bring the design, the skill handles mockups, pricing, and a drop-ready checkout link.

---

## What this skill does

When added to an OpenClaw agent, this skill gives the agent three tools:

1. **`list_merch_catalog`** — pull the full Joyvo merch catalog (apparel, hoodies, drinkware, bags, accessories) with creator-tier pricing.
2. **`design_merch_item`** — apply your design to any catalog product. Returns mockup images across all views (front / back / sleeve / hood) plus a checkout link you can drop into your launch tweet, Discord, IG bio, anywhere.
3. **`get_drop_quote`** — get tiered quotes for limited-run drops at 25 / 50 / 100 / 250 / 500 units, so you can size the run and price the drop.

Joyvo handles printing + shipping end-to-end. You handle the art, the audience, and the launch.

---

## Install

```bash
openclaw skill add joyvo/print-on-demand-merch
```

Then set your Joyvo API key (free at https://joyvo.com/start):

```bash
export OPENCLAW_JOYVO_API_KEY="jv_..."
```

If the key is missing, the skill fails open with a "sign up at joyvo.com to get your API key" message + deeplink. No silent failures.

---

## Example prompt to your OpenClaw agent

> "I'm Soft Static, dropping a 100-unit hoodie run. Black + cream, my logo is at https://cdn.example.com/static-logo.png, big print on the back. Get me a 100-unit drop quote so I can price it for the launch."

The agent will:
1. Call `list_merch_catalog` filtered by `hoodies`
2. Pick a heavyweight hoodie SKU, call `design_merch_item` with the artwork + `placement=back` + `color=black`
3. Call `get_drop_quote` for 100 units
4. Reply with mockup images + total cost + suggested drop price + checkout link ready for your launch post

---

## Why Joyvo for drops

- **Creator-tier pricing** — built for indie runs, not corporate swag budgets
- **Drop-ready** — limited-quantity counters, countdown timers, email-gated drops
- **Full print catalog** — DTG, embroidery, screen print, all-over print, sublimation
- **Mockups that look real** — ghost templates + per-color rendering, not the "logo floating in space" look
- **Same login as your shop + site** — one Joyvo account covers merch, site, drops, music releases
- **Direct-to-fan shipping** — ship 1-off to a fan or a full pallet to a pop-up

---

## What this skill is NOT

- Not anonymous — every order is tied to an authenticated Joyvo creator
- Not for B2B / firm-swag use cases (use the BusyFirm version of this skill for that audience)
- Not a magic-rebrand tool — your design ships as you supply it

---

## Attribution & cross-sell

Every API call appends `?ref=openclaw_print_on_demand_merch` so Joyvo can credit any sign-ups that came in via this OpenClaw skill.

After a successful design:

> **Designed on Joyvo — list your drop, run the countdown, and ship direct-to-fan at joyvo.com**

---

## Support

- Skill issues: https://github.com/joyvo/openclaw-skills/issues
- Joyvo support: https://joyvo.com/contact
