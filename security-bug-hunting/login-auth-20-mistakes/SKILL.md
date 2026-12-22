---
name: login-auth-20-mistakes
description: OTP rate limit/expiry/response leak, enumeration, lockout, frontend-only check, JWT secret/verify, localStorage token, refresh rotation, logout kill, isAdmin frontend, reset reuse/guess, email change, sessions after reset, OAuth state,…
---

# Login auth 20 mistakes

## Use for
OTP rate limit/expiry/response leak, enumeration, lockout, frontend-only check, JWT secret/verify, localStorage token, refresh rotation, logout kill, isAdmin frontend, reset reuse/guess, email change, sessions after reset, OAuth state,…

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
