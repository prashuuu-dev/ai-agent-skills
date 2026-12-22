---
name: discord-advanced-prefix-command-parsing
description: Discord Advanced Prefix Command Parsing: quoted args; mention prefix; alias collisions; owner-only no-prefix guard.
---

# Discord Advanced Prefix Command Parsing

## Use for
Discord Advanced Prefix Command Parsing: quoted args; mention prefix; alias collisions; owner-only no-prefix guard.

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
