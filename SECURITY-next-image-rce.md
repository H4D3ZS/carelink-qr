# Security triage: Next.js image-optimization RCE (GHSA-2464-fhr4-w9xw, GHSA-2xp9-vwfh-vxw4)

Prepared by automated triage with independent verification (GHE-AI-OPS-03 §5), 2026-12-20.
**No dependency is changed by this branch.** It records verified analysis and an interim control.

## What is installed

`apps/web/package.json` declares `next: ^14.2.0`; `apps/web/pnpm-lock.yaml` resolves **next 14.2.35**.

## The advisories, and whether they apply here

| Advisory | Sev | CVSS | Vulnerable range | Patched | Applies here? |
| --- | --- | ---: | --- | --- | --- |
| GHSA-2464-fhr4-w9xw — RCE via Image Optimization (SVG) | critical | **9.5** | `>= 10.0.0, <= 15.5.27` | 15.5.28 | **YES** |
| GHSA-2xp9-vwfh-vxw4 — RCE via Image Optimization (AVIF) | critical | **9.5** | `>= 10.0.0, < 15.5.24` | 15.5.24 | **YES** |
| GHSA-p293-qw3h-jr36 — RCE on Windows-hosted servers | critical | 9.0 | `>= 13.4.0, < 15.5.24` | 15.5.24 | **No** — deployment is nginx on Linux (`nginx/nginx.conf`, `deploy.sh`) |
| GHSA-p3m5-59mp-jv5r — DoS in App Router Server Actions | high | 8.2 | `>= 13.0.0, <= 15.5.27` | 15.5.28 | **No** — zero `'use server'` directives in `apps/web` |
| GHSA-pc58-hwjq-p385 — cross-client response injection, self-hosted | medium | 6.3 | `<= 15.5.28` | 15.5.29 | **Likely** — self-hosted behind nginx |

### Why the two RCEs are reachable

`apps/web/next.config.js` sets:

```js
images: { domains: ['localhost'] },
```

Image optimization is **enabled** (there is no `unoptimized: true` and no `output: 'export'`), so the
`/_next/image` endpoint is served. Both critical advisories are unauthenticated RCEs in that endpoint's
SVG and AVIF handling. This is an internet-facing application. Treat as the highest priority in the
portfolio.

## There is no 14.x fix

Every patched version is in the **15.x** line — 15.5.24, 15.5.28, 15.5.29. No 14.x backport is listed in
any of the five advisories. The application declares `^14.2.0`, so clearing these requires a
**Next.js 14 → 15 major upgrade**, not a lockfile bump. That is a migration with real breaking changes
(async request APIs, caching defaults, React 19 alignment), and it needs its own plan and test pass.

The earlier automated proposal said "bump `next` to 15.5.29" without noting that this crosses a major
version from a `^14.2.0` declaration. That correction is the point of this branch.

## Interim mitigation — removes both RCE paths today, without the upgrade

Only **one** file in `apps/web` imports `next/image`. If the optimizer is not load-bearing, either
control below closes the two critical paths while the 15.x upgrade is planned:

**Option 1 — disable the optimizer in the app** (`apps/web/next.config.js`):

```js
  images: { domains: ['localhost'], unoptimized: true },
```

Images are then served as-is; no `/_next/image` processing, so neither the SVG nor the AVIF path runs.
Cost: no automatic resizing or format conversion for that one component.

**Option 2 — block the endpoint at the edge** (`nginx/nginx.conf`, in the site that proxies the app):

```nginx
        location /_next/image {
            return 404;
        }
```

Keeps the app untouched and is instantly revertible. Verify no page depends on `/_next/image` first.

Either option should be verified by requesting `/_next/image?url=...&w=64&q=75` and confirming it no
longer returns an optimized image.

## Also on this repository

`proxy-addr` **GHSA-jqcg-44mw-7w3h**, critical, `>= 1.1.0, < 2.0.8`, patched **2.0.8**, in
`backend/pnpm-lock.yaml` at **runtime** scope. It arrives through `express ^4.19.2`. This one *is* a
straightforward transitive bump and should be done in the same change window:

```
cd backend && pnpm update proxy-addr && pnpm why proxy-addr
```

## Verification status

Verified: advisory IDs, severities, CVSS scores, ranges and patched versions (GitHub Advisory
Database); the locked `next` version (`pnpm-lock.yaml`); image optimization enabled and Server Actions
absent (`next.config.js`, source scan); Linux hosting (`nginx/`, `deploy.sh`).

**Not verified:** no build, test or runtime check was executed against this repository. The interim
mitigation is reasoned from configuration, not from a running instance. A human must confirm that
`/_next/image` is not load-bearing before applying it.

**Do not merge as a fix.** This branch changes no dependency and no configuration.
