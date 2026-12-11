# CleanHAR by ClearOps HQ

**100% client-side HAR sanitizer, diff tool, and HTTP/proxy root-cause inspector.**

- **Live App:** https://clearops-hq.github.io/cleanhar/
- **Zero-Upload Privacy:** Runs strictly in browser RAM using client-side JavaScript. Uploaded `.har` files never leave your machine (verify zero outbound requests in your browser DevTools Network tab).

## Why CleanHAR?
After high-profile support-ticket token leaks (Okta, BeyondTrust, Cloudflare), security teams strictly forbid pasting raw customer `.har` files into ChatGPT or external web analyzers. Support and QA engineers end up manually scrubbing 20MB JSON files in VS Code with `Ctrl+F`.

CleanHAR solves the full workflow locally in 1 second:
1. **Local Sanitization (Free):** Strips `Authorization`, `Cookie`, `Set-Cookie`, `X-API-Key`, `X-Auth-Token`, `Proxy-Authorization`, JWTs, `SAMLResponse` payloads, URL token query parameters, and JSON password/email fields.
2. **Instant Root-Cause Diagnostics:** Auto-flags HTTP `4xx`/`5xx` failures, corporate proxy headers (`Via`), and latency bottlenecks (`>2s`).
3. **Local HAR Diff:** Compare a **Working `.har`** vs. a **Broken `.har`** side-by-side in browser memory.
4. **Escalation Summary Preview:** Formats clean failure findings for Jira / Linear tickets.

## Disclaimer
Provided **"AS IS"** without warranty of any kind. Always visually inspect sanitized `.har` files before sharing them externally. Independent utility not affiliated with Atlassian, Linear, Cloudflare, OpenAI, or Google.

## License
MIT License — Copyright (c) 2026 ClearOps HQ
