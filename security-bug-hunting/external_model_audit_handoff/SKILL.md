---
name: external_model_audit_handoff
description: Run the external check yourself when you can reach the site or model, instead of handing the user a prepared prompt file to copy and paste. Ask only for the one step only the user can give, such as a sign in approval or a choice between…
---

# Run an external model audit and re-check with your own tools

## Use for
Run the external check yourself when you can reach the site or model, instead of handing the user a prepared prompt file to copy and paste. Ask only for the one step only the user can give, such as a sign in approval or a choice between…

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
