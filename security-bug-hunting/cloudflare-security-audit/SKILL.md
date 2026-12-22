---
name: cloudflare-security-audit
description: Cloudflare security-audit-skill — coding-agent skill for multi-phase security audits with independently verified, machine-readable findings. Use its method for the project's bot/dashboard audits; chat-only reports unless he asks for a page.
---

# Cloudflare Security Audit skill

## Use for
Cloudflare security-audit-skill — coding-agent skill for multi-phase security audits with independently verified, machine-readable findings. Use its method for the project's bot/dashboard audits; chat-only reports unless he asks for a page.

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
