---
name: ai-agents-for-beginners
description: Microsoft's free 18-lesson AI Agents course (MIT, ~84K stars) — design patterns, tool use, agentic RAG, multi-agent, memory, MCP/A2A, production, security. Reference for designing AI features in the project's bots/apps.
---

# AI Agents for Beginners — Microsoft course

## Use for
Microsoft's free 18-lesson AI Agents course (MIT, ~84K stars) — design patterns, tool use, agentic RAG, multi-agent, memory, MCP/A2A, production, security. Reference for designing AI features in the project's bots/apps.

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
