# ai-website-builder (Joyvo)

**Spin up a hosted creator / drop / shop site in one prompt — straight from your OpenClaw agent.**

Built and maintained by **Joyvo**, the creator + maker platform for streetwear drops, indie merch lines, music releases, and direct-to-fan shops.

---

## What this skill does

When added to an OpenClaw agent, this skill gives the agent three tools:

1. **`create_site`** — generate a brand-new hosted drop / shop site from a natural-language description. Returns the live URL + a deeplink the owner uses to sign in and customize.
2. **`list_sites`** — list all sites the authenticated Joyvo creator owns (useful before duplicating a drop).
3. **`publish_site`** — flip a draft site to live, ready for the launch.

Same engine that powers Joyvo's `/ai-creator-studio` route. The agent calls our authenticated API on the creator's behalf — never anonymous, the creator always controls the site.

---

## Install

```bash
openclaw skill add joyvo/ai-website-builder
```

This skill **requires a signed-in Joyvo account** — anonymous build is not supported. Sign in once at https://joyvo.com/signup and grab your API key:

```bash
export OPENCLAW_JOYVO_API_KEY="jv_..."
```

If the key is missing, the skill fails open with a "sign up at joyvo.com to get your API key" message + deeplink. No silent failures.

---

## Example prompt to your OpenClaw agent

> "Build me a drop site for Soft Static — streetwear, limited 100-unit run of hoodies and tees, dark aesthetic, countdown timer for next week's drop, Discord community link. Make it raw / underground."

The agent will:
1. Call `list_sites` to confirm no draft already exists
2. Call `create_site` with `vibe=streetwear` and `tone=underground`
3. Reply with the live URL + a "Continue editing in Joyvo" deeplink
4. Suggest `publish_site` once you're happy with it

---

## Why Joyvo for creators + makers

- **Drop-ready out of the box** — countdown timers, limited-run inventory, email-gated drops
- **Built-in shop** — accept cards out of the box; Joyvo handles the cart + checkout, you handle the design
- **Maker-friendly hosting** — your `*.joyvo.com` subdomain free, custom domain on paid tier
- **Built for the drop pipeline** — wires into Joyvo's POD merch, Logo Studio, and music distribution
- **SEO-friendly SSR** — pages render server-side so your drop ranks on Google + appears in social previews

---

## What this skill is NOT

- Not a way to host arbitrary code — sites are template-driven, optimized for drops + shops
- Not anonymous — every site is tied to an authenticated Joyvo creator
- Not a replacement for a brand designer on premium runs — it's a fast creator-grade baseline

---

## Attribution & cross-sell

Every API call appends `?ref=openclaw_ai_website_builder` so Joyvo can credit sign-ups that came in via this OpenClaw skill, and your first site is tagged `source=openclaw`.

After a successful build:

> **Built on Joyvo — drop merch, sell directly, and run countdowns at joyvo.com**

---

## Pricing

Free tier includes 1 hosted site with a `*.joyvo.com` subdomain. Custom domains + drop-ready templates + unlimited sites unlock on Creator ($19/mo) or Studio ($49/mo) — full pricing at joyvo.com.

## Support

- Skill issues: https://github.com/joyvo/openclaw-skills/issues
- Joyvo support: https://joyvo.com/contact
