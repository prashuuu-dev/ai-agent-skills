---
name: studio-config-option-lifecycle
description: Classify and wire Remotion Studio config options as either startup-fixed or reloadable while preventing mixed lifecycle behavior across consumers. Use when adding, changing, or reviewing a Config setter or CLI option consumed by Studio,…
---

# Studio Config Option Lifecycle

## Use for
Classify and wire Remotion Studio config options as either startup-fixed or reloadable while preventing mixed lifecycle behavior across consumers. Use when adding, changing, or reviewing a Config setter or CLI option consumed by Studio,…

## Best-version workflow
1. Inspect the existing product, audience and reference style before designing.
2. Choose one clear focal point, few elements, consistent spacing/type/color; avoid generic AI-looking decoration.
3. Make motion purposeful and visible immediately; respect reduced-motion preferences.
4. Verify on a real mobile viewport first: readability, tap targets, overflow and contrast.
5. Iterate from screenshots; remove clutter before adding anything.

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
