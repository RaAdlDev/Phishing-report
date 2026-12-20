# Phishing Takedown Report: `log-estafeta[.]ink`

- **Date:** December 19, 2026
- **Analyst:** Adl Rafael (`RaAdlDev`)
- **Target Brand Impersonated:** Estafeta (Mexican courier/logistics)
- **Status:** Mitigated — Cloudflare interstitial active; reported upstream to hosting provider
- **Classification:** Phishing / Brand Impersonation

---

## Executive Summary

On December 19, 2026, a suspected phishing site impersonating Estafeta was identified at `log-estafeta[.]ink`. Passive and active reconnaissance indicated a newly registered domain (NameSilo) proxied behind Cloudflare, serving an Nginx-hosted page containing Chinese-language HTML comments. The domain was reported to Cloudflare Trust & Safety, resulting in same-day access restriction via a **Suspected Phishing** warning interstitial and upstream escalation to the origin host (`TENCENT-NET-AP-CN`).

---

## Timeline

| Timestamp / Date | Event |
| :--- | :--- |
| `2026-12-19` | Domain `log-estafeta[.]ink` registered via NameSilo (registrant details redacted). |
| `2026-12-19` | Initial inspection performed (HTML review, `whois`, `nslookup`, `curl -I`, `gobuster`). |
| `2026-12-19` | Abuse report submitted to Cloudflare Trust & Safety (`abuse@notify.cloudflare.com`). |
| `2026-12-19 16:43 CST` | Cloudflare confirmed report receipt, forwarded abuse notice to the website owner and origin host (`abuse@tencent.com`), and restricted access to the reported URL(s). |

---

## Indicators of Compromise (IOCs)

- **Domain (defanged):** `log-estafeta[.]ink`
- **Registrar:** NameSilo (registered `2026-12-19`)
- **Edge / Proxy:** Cloudflare (IPv4/IPv6 edge addresses; standard Cloudflare Web Analytics RUM beacon observed)
- **Origin Hosting / ASN:** `TENCENT-NET-AP-CN` (`abuse@tencent.com`) — attributed via Cloudflare Trust & Safety notice
- **Server / Artifacts:**
  - `Nginx` web server
  - Chinese-language HTML comments embedded in page source
  - `curl -I`: `HTTP/2 200` with `last-modified: Tue, 21 Apr 2020` (behind Cloudflare)
  - Non-existent paths triggered `302` redirects to `https://www.google.com`

---

## Technical Analysis & Methodology

1. **Source Inspection:**
   - Reviewed the HTML markup of the cloned Estafeta page, identifying poorly constructed markup and embedded Chinese-language comments.
   - The code had anti-analysis code, when trying to review the code, the system response was slow.
   - Observed Cloudflare's minified Web Analytics / RUM beacon (`js: "2026.10.1"`, posting to `/cdn-cgi/rum`). Classified as benign infrastructure telemetry rather than a malicious payload, though the site token can serve as pivot metadata if needed.

2. **Network & DNS Reconnaissance (Kali Linux):**
   - `whois log-estafeta.ink`: Confirmed fresh registration (`2026-12-19`) through NameSilo with redacted registrant info.
   - `nslookup log-estafeta.ink`: Returned Cloudflare IPv4 and IPv6 proxy addresses, obscuring the origin IP.
   - `curl -I https://log-estafeta.ink`: Confirmed `HTTP/2 200` behind Cloudflare with an older `last-modified` header (`Tue, 21 Apr 2020`).
   - `gobuster` (`common.txt`): Non-existent paths returned `302` redirects to `https://www.google.com`, creating false positives that confirmed a catch-all redirect rule on missing routes.

---

## Remediation & Outcome

- **Cloudflare Trust & Safety** restricted access to the reported URL(s), displaying the **Suspected Phishing** warning interstitial to visitors.
<img width="1717" height="662" alt="image" src="https://github.com/user-attachments/assets/e395d21e-686a-4cfe-9792-150463663616" />
- Cloudflare sent me a response via email where they forwarded the report to the host provider:
  - The website owner
  - **Tencent (`TENCENT-NET-AP-CN`)** via `abuse@tencent.com`
<img width="960" height="451" alt="image" src="https://github.com/user-attachments/assets/61f753d9-cb02-4a81-a827-e0a3dbc79350" />




---

## Lessons Learned

- Catch-all `302` redirects (e.g., to `google.com`) are commonly used on phishing kits to frustrate automated directory busting (`gobuster`) and casual probing.
- Third-party telemetry scripts (such as Cloudflare Web Analytics `/cdn-cgi/rum`) should be triaged as benign noise when investigating proxied infrastructure.
- Freshly registered `.ink` domains paired with brand-spoofing keywords and CDN fronting are high-signal phishing indicators; rapid reporting to the edge provider can neutralize exposure within hours.
