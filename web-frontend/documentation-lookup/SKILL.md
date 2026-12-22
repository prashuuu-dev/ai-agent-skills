---
name: documentation-lookup
description: Use up-to-date library and framework docs via Context7 MCP instead of training data. Activates for setup questions, API references, code examples, or when the user names a framework (e.g. React, Next.js, Prisma).
---

# Documentation Lookup (Context7)

## Use for
Use up-to-date library and framework docs via Context7 MCP instead of training data. Activates for setup questions, API references, code examples, or when the user names a framework (e.g. React, Next.js, Prisma).

## Best-version workflow
1. Inspect the existing project and constraints first; search by behaviour, not only names, to avoid duplicating what exists.
2. Plan the smallest correct change that fully solves the problem; preserve working features.
3. Implement cleanly with clear errors, no hard-coded secrets (environment variables only), and no unrequested scope creep.
4. Test the happy path, edge cases and failure paths; run regression checks and a secret scan before shipping.
5. Report what changed, what was tested, and what remains unverified.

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
