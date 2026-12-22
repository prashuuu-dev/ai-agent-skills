---
name: skill-creator
description: Anthropic's official skill for creating/improving agent skills — interview, draft SKILL.md, test with/without, tune description so it triggers. Also the reel use: feed best posts, build a skill in the user's voice. Use when saving new…
---

# Skill Creator (Anthropic)

## Use for
Anthropic's official skill for creating/improving agent skills — interview, draft SKILL.md, test with/without, tune description so it triggers. Also the reel use: feed best posts, build a skill in the user's voice. Use when saving new…

## Best-version workflow
1. Verify the audio node/service is connected before promising playback; surface one clear error when it is not.
2. Confirm track start before showing now-playing UI; edit one player message instead of flooding the channel.
3. Handle queue failures with a cap, preserve the queue, and reconnect automatically with backoff.
4. Test play/pause/skip/queue/loop/volume, empty voice channel and node-down cases.
5. Keep credentials in environment variables and monitor node health.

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
