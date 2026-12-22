---
name: agent-testers
description: Clean-room rebuild inspired by pierridotite/mobile-agent-testers (MIT). No code or text copied; the idea only: many AI testers, each playing one persona on its own "phone", reporting bugs like real users. Brain = the project +…
---

# the project Agent Testers — persona testers, the project style

## Use for
Clean-room rebuild inspired by pierridotite/mobile-agent-testers (MIT). No code or text copied; the idea only: many AI testers, each playing one persona on its own "phone", reporting bugs like real users. Brain = the project +…

## Best-version workflow
1. Confirm scope and authorization in writing; test only systems you own or are explicitly allowed to test.
2. Map assets, trust boundaries, authentication and data flows before probing.
3. Reproduce each finding with the smallest safe proof; separate confirmed issues from hypotheses.
4. Fix root cause, add a regression test, then retest the original path and nearby variants.
5. Report severity, impact, evidence (redacted), fix and residual risk.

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
