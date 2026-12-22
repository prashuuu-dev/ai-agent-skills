---
name: wavelink-lavalink-client
description: Wavelink 3 Lavalink client for discord.py (MIT, Lavalink v4 REST, autoplay/recommendations, LavaSrc/SponsorBlock plugin support, typed). your projects Music already use Wavelink 3.5.2 in the project-venv. Check docs wavelink.dev before…
---

# Wavelink client

## Use for
Wavelink 3 Lavalink client for discord.py (MIT, Lavalink v4 REST, autoplay/recommendations, LavaSrc/SponsorBlock plugin support, typed). your projects Music already use Wavelink 3.5.2 in the project-venv. Check docs wavelink.dev before…

## Best-version workflow
1. Inspect existing commands, listeners, permissions and data model first; search by behaviour to avoid duplicate handlers.
2. Design for least privilege: role hierarchy, channel permissions and failure states are part of the feature.
3. Make interactions idempotent and restart-safe; defer long operations and handle expired interactions.
4. Test in a private guild with low-privilege and admin accounts, including missing-permission paths.
5. Document setup, permissions and recovery steps for server owners.

## Quality checklist
- [ ] Existing implementation checked before adding anything new
- [ ] Scope confirmed; no unrequested features, signups, spending or external sends
- [ ] Secrets only in environment variables / secure vaults — never in chat, files, zips or logs
- [ ] Failure and permission paths tested, not only the happy path
- [ ] Mobile/responsive behaviour verified where a UI is involved
- [ ] Results reported honestly: done, tested, and still unverified

## Cautions
- Verify current documentation, licence, pricing and limits for any tool named here before use.
- Do not run untrusted third-party code without reviewing it first.
- Security testing only on systems you own or are explicitly authorised to test.
