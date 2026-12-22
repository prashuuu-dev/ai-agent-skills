---
name: replica-brand
description: Names and rebrands an app clone so it is the user's own: name candidates with the trademark, domain, store and handle checks to run, a new palette checked for contrast, a logo brief, a voice guide, and a sweep tool that finds anything…
---

# replica-brand

## Use for
Names and rebrands an app clone so it is the user's own: name candidates with the trademark, domain, store and handle checks to run, a new palette checked for contrast, a logo brief, a voice guide, and a sweep tool that finds anything…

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
