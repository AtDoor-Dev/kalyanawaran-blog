<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Codebase knowledge graph (graphify)

A knowledge graph of the whole matrimony workspace (frontend, backend, blog, tests) lives in `../graphify-out/`.
Before broad searching, run `graphify query "<question>"` from the parent `matrimony/` folder, or read `../graphify-out/GRAPH_REPORT.md`.
Full instructions: `../GRAPHIFY.md`.

## Pull requests: test every scenario, speed tests, and security verification

See `../AGENTS.md` for full workspace PR testing and screenshot rules. In addition, every PR in this repo must include verified performance and security checks:

**Frontend changes need page load and network API speed tests in the PR** (kalyanawaran, kalyanawaran-blog):
- **Page load timing table** for every route/page the change touches (desktop and mobile / 390px, noting production build vs local dev and whether throttling was used): route, before and after **TTFB, FCP, LCP, CLS, DOMContentLoaded, Load**, total transferred size (JS/CSS/images), and total request count.
- **Network API timing table** for every API call fired on load or on the changed user action (from DevTools Network or Playwright response timing): method, path, key params, before ms, after ms, change, payload size, and duplicate/waterfall check (no repeated identical requests or avoidable sequential chains).
- Optimize before you measure: code-split/lazy-load heavy components and routes, avoid duplicate or unnecessary fetches, run independent requests in parallel (`Promise.all`), keep bundle/image/font payloads lean, avoid unnecessary re-renders, and memoize expensive derived data.

**Write secure and fast output by default — verify both in the PR:**
- Optimize every change for speed and security before finalizing (do not leave known N+1 queries, redundant network calls, oversized payloads, or unvalidated inputs for a follow-up).
- **Security check** on every touched FE/BE/blog flow: enforce auth, role, and ownership checks on the server (never rely only on UI hiding), validate and allow-list inputs and query fields, enforce pagination/size limits and safe regexes, avoid leaking PII/tokens/stack traces in responses or logs, keep rate limits and security headers (`helmet`, CORS, CSP) intact, and avoid unsafe HTML injection (`dangerouslySetInnerHTML`, unescaped templates).
- Record the speed test results, what was optimized, and what security checks were verified in the **respective repo's PR description** (use a dedicated Performance / Speed Test & Security Verification section). Never claim a metric or check was verified if it was not run.

Pushing and opening the PR still need the user's explicit confirmation (never merge to main).
