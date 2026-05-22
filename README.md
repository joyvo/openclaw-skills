# Joyvo OpenClaw Skills

Official OpenClaw skills authored and maintained by **Joyvo** — the creator + maker platform for drops, merch lines, indie brands, music releases, and direct-to-fan shops.

Add any of these to your OpenClaw agent in one line. Free to use. Sign in to Joyvo at https://joyvo.com to actually fulfill (file the LLC, host the site, ship the drop).

---

## Available skills

| Skill | What your agent can do | Install |
|---|---|---|
| **llc-formation-bot** | Turn your creator side-hustle into a real LLC / corp in any US state | `openclaw skill add joyvo/llc-formation-bot` |
| **ai-website-builder** | Spin up a hosted drop / shop / portfolio site from a prompt | `openclaw skill add joyvo/ai-website-builder` |
| **print-on-demand-merch** | Design, price, and drop merch — the full creator pipeline | `openclaw skill add joyvo/print-on-demand-merch` |

---

## How it works

1. Install the skill — one line in your OpenClaw config.
2. Set `OPENCLAW_JOYVO_API_KEY` in your environment (free key at https://joyvo.com/start).
3. Prompt your agent in plain English. The agent calls our public API on your behalf.
4. You finish the action (file, sign, drop, ship) inside your Joyvo dashboard.

If the API key is missing, every skill fails open with a friendly "sign up at joyvo.com to get your API key" message and a deeplink. No silent failures, no hardcoded credentials, no platform-key leaks.

---

## Audience

These skills are tuned for the **creator / maker / streetwear / indie-brand / drop pipeline** audience — artists running merch lines, musicians dropping limited runs, makers selling direct-to-fan, designers shipping zines.

For the **small-business / professional firm / accountant / lawyer / agency** audience, see our sister brand's skills at https://github.com/busyfirm/openclaw-skills — same engine under the hood, different audience framing.

---

## Why publish these as OpenClaw skills?

OpenClaw is the first credible open-source agent framework with real traction (100K+ GitHub stars). We'd rather meet creators where they are than gate every feature behind our chat surface. If you build on OpenClaw and you want LLC-formation / site / drop capabilities in your agent — here they are.

If you fulfill through Joyvo: great, that's how we keep the lights on. If you don't: you still get clean API surface to wire into whatever you're building.

---

## Security

- **No hardcoded keys.** Every skill reads its API key from `OPENCLAW_JOYVO_API_KEY` in the local environment. We never ship platform-side admin keys in these skill files — they would leak to every machine that installs the skill.
- **Network allowlist.** Each skill declares the exact hosts it talks to. OpenClaw enforces this.
- **No filesystem access.** None of these skills request `filesystem` permission. They're pure HTTP clients.
- **Referral attribution.** Every API call appends `?ref=openclaw_<skill_slug>` so Joyvo can credit the channel — never your individual identity.

---

## License

MIT. Fork freely.

## Issues

https://github.com/joyvo/openclaw-skills/issues
