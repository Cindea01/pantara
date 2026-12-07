# PANTARA WRATI — Security Architecture & Checklist v1.1.0

## Architecture and trust boundaries
Public read-only static app: HTML/CSS/JS and public research JSON. No accounts, writes, uploads, admin endpoints, private visitor data, or custom backend API. Authentication/authorization are intentionally absent because there are no protected actions or private resources.

## API keys and secrets
- Current map providers are used through public tile URLs; no application API key or secret is embedded.
- A browser-visible key is public by definition. If a future provider requires one, use provider-supported domain/referrer restrictions and quotas. Privileged secrets belong only in a server-side service or hosting secret store.
- Never commit `.env`, tokens, service-role keys, private credentials, or secrets in HTML/JS/JSON/source maps/Git history.

## Authentication and authorization
- No login or role model in this public read-only release.
- Do not add client-side “admin” controls. If future editing is needed, add server-side authentication, authorization, audit logs, CSRF protections where cookie sessions are used, and approval workflows.

## Input validation and XSS
- Parameter and provenance filters use fixed enumerations. Site IDs are checked against `^TS(10|[1-9])$`.
- Data strings inserted into HTML templates are HTML-escaped; source links are accepted only when HTTPS. Do not add free-text HTML or untrusted rich text without sanitization. Prefer DOM `textContent` for future user-generated content.
- Validate each new dataset release: schema, unique record IDs, finite coordinate ranges, expected units, allowed statuses, source IDs, null behavior and provenance.

## Rate limits and abuse
- No custom API endpoint exists; application-level rate limiting is not applicable. Use hosting/CDN edge protections if abuse becomes material. Respect basemap provider fair-use, attribution and caching policies.

## Dependencies and supply chain
- Pinned CDN versions: Leaflet 1.9.4 and Chart.js 4.4.7; Google Fonts are external.
- Before production, self-host reviewed assets or add SRI hashes and `crossorigin=anonymous`; review licenses, update advisories and dependency audit results. Do not use floating `latest` URLs.

## Hosting headers
Netlify `_headers` includes CSP, `nosniff`, Referrer-Policy, X-Frame-Options, Permissions-Policy and HSTS. Confirm HTTPS and all subdomains before retaining HSTS `includeSubDomains`. Test CSP against actual deployment and tile/font origins.

## Privacy
- No browser geolocation, analytics, contact form, account, or collection of name/email.
- All dataset contents are public and downloadable by design; do not add confidential information.

## Verification status
- [x] No application secret or custom API credential in source.
- [x] Read-only static architecture; no write endpoints or authentication bypass surface.
- [x] Allow-listed parameter/provenance values and validated site IDs.
- [x] HTML-escaped dataset values and HTTPS-only source links.
- [x] No visitor geolocation or personal data collection.
- [x] Static data includes record IDs, provenance and per-record SHA-256.
- [ ] Confirm image asset licenses and source pages before public launch.
- [ ] Run dependency audit and add SRI or self-host dependencies.
- [ ] Test CSP/headers on production host and run passive security scan (e.g. OWASP ZAP).
- [ ] Confirm basemap provider terms, quota and attribution for intended traffic.
- [ ] Review Git history for accidentally committed secrets before public repository.

This checklist is a design/static review, not a penetration test, certification or guarantee of security.
