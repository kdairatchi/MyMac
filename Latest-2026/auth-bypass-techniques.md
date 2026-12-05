# Auth Bypass Techniques

> Tracked CVEs and techniques for this class. Updated via daily `refresh-latest` pipeline.

_Last updated: 2026-11-12 · Items: 2_

## 2026-07-08 — Gitea Docker Reverse Proxy Header Auth Bypass (CVE-2026-20896)

### Gitea Docker: X-WEBAUTH-USER Header Impersonation via Untrusted Proxy Default
- **Date:** 2026-07-08 · **Source:** [hivesecurity.gitlab.io](https://hivesecurity.gitlab.io/blog/gitea-forgejo-nine-cves-1263-security-release-2026/) · **Class:** cve
- **What:** Gitea Docker ≤1.26.2 defaults `REVERSE_PROXY_TRUSTED_PROXIES=*`; attacker injects `X-WEBAUTH-USER: admin` header to impersonate any user with zero credentials — no auth, no token.
- **Why it matters:** CVSS 9.8, active exploitation as of 2026-07-07; ~6,200 exposed instances estimated; full repo/secrets compromise on any self-hosted Gitea with reverse proxy auth enabled.
- **Hunt signal:** `curl -H "X-Webauth-User: gitea_admin" https://target/api/v1/users/search` — 200 with user data confirms bypass; or `nuclei -t CVE-2026-20896`
- **Evidence:** [source](https://hivesecurity.gitlab.io/blog/gitea-forgejo-nine-cves-1263-security-release-2026/) · [securityweek](https://www.securityweek.com/critical-gitea-flaw-under-active-exploitation-researchers-warn/) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-20896)

---

## What


---

## CVEs


---

## Probes


---

## PoCs


---

## Reproduction


---

## Defense


---

## References


---

## Items

> Authentication bypass — exploiting implementation flaws in identity verification to gain access without valid credentials.

## Surface

- SAML SSO endpoints (`/saml/acs`, `/sso/callback`) — XML parsing vulnerabilities
- JWT tokens in `Authorization: Bearer` or cookies — algorithm confusion, weak secrets
- OAuth 2.0 flows — `redirect_uri`, `state` param, implicit grant token leakage
- Path normalization mismatches between proxy and backend (Nginx/Apache/IIS)
- Password reset flows — token predictability, host header injection, reuse
- `Authorization` header stripping by proxy, fallback to unauthenticated handler
- Multi-step auth with state kept in client-side cookie or hidden field

## Test Approach

1. **SAML attribute pollution** — intercept ACS request, duplicate attributes with different namespaces:

   ```xml
   <saml:Attribute Name="role">
     <saml:AttributeValue>user</saml:AttributeValue>
   </saml:Attribute>
   <saml:Attribute Name="role" xmlns:saml="http://evil.com">
     <saml:AttributeValue>admin</saml:AttributeValue>
   </saml:Attribute>
   ```

2. **XML signature wrapping (XSW)** — move the signed element, inject unsigned sibling with attacker data; use SAML Raider (Burp extension)
3. **JWT `alg: none`** — remove signature, set `"alg": "none"`, see if backend accepts:

   ```
   echo -n '{"alg":"none","typ":"JWT"}' | base64 | tr -d '='
   ```

4. **JWT RS256→HS256 confusion** — sign token with server's public key as HMAC secret
5. **JWT weak secret brute-force**:

   ```
   hashcat -a 0 -m 16500 <jwt_token> /usr/share/wordlists/rockyou.txt
   ```

6. **OAuth state CSRF** — remove `state` param from authorization request; if accepted, CSRF to link attacker account
7. **Open redirect in redirect_uri** — try `redirect_uri=https://target.com/callback/../../../attacker.com`
8. **Path confusion bypass** (Nginx/Apache):

   ```
   GET /app/admin%2F..%2Fapi/sensitive HTTP/1.1
   GET /app/admin;/api/sensitive HTTP/1.1
   ```

9. **Password reset host header injection**:

   ```
   POST /reset-password HTTP/1.1
   Host: attacker.com
   ```

## Tools

- **SAML Raider** (Burp) — XSW attacks, signature stripping, attribute injection
- **jwt_tool** — test alg confusion, brute-force, claim manipulation; `python3 jwt_tool.py <token> -M at`
- **hashcat** — JWT HMAC brute-force: `hashcat -a 0 -m 16500`
- **nuclei** — auth bypass templates: `nuclei -t auth-bypass/ -u https://target.com`
- **ffuf** — path confusion fuzzing with encoded variants

## Payloads / Probes

```
# JWT none algorithm (header.payload. — no sig)
eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJzdWIiOiJhZG1pbiIsInJvbGUiOiJhZG1pbiJ9.

# Path confusion (Nginx strips prefix, Apache doesn't normalize)
GET /api/v1/admin%2F..%2Fusers HTTP/1.1

# SAML namespace confusion — inject admin role under different NS
<Attribute Name="role" xmlns="urn:oasis:names:tc:SAML:2.0:assertion">
  <AttributeValue>admin</AttributeValue>
</Attribute>

# OAuth open redirect
?redirect_uri=https://target.com/callback%0d%0aLocation:https://attacker.com

# Cookie prefix bypass (server-side only — inject raw)
Cookie: __Host-session=attacker_value
```

## Chain Opportunities

- **Auth bypass → full ATO** — bypass login, access admin panel
- **SAML bypass → multi-tenant escalation** — assume any tenant's identity in SSO
- **JWT none → privilege escalation** — forge admin role claim
- **Path confusion + auth bypass → SSRF** — reach internal endpoints past auth middleware
- **Password reset + host injection → ATO** — reset link sent to attacker-controlled domain

## Recent Intel

- **The Fragile Lock** · Ruby/PHP SAML attribute pollution + namespace confusion → full auth bypass, PoC published · https://portswigger.net/research/the-fragile-lock
- **SAML Roulette (GitLab)** · `ruby-saml` XML signature bypass via namespace spoofing → unauthenticated admin access on GitLab Enterprise · https://portswigger.net/research/saml-roulette-the-hacker-always-wins
- **CVE-2025-0108** · PAN-OS Nginx/Apache path confusion → pre-auth bypass to protected management API · https://www.assetnote.io/resources/research/nginx-apache-path-confusion-to-auth-bypass-in-pan-os

## 2026-04-19 — H1 disclosures

### lib/http2.c: SSL connections accept non-HTTP push schemes (incomplete fix for 2e8c922a)

- **2026-04-16** · sev: Medium · bounty: undisclosed
- Source: [hackerone.com/3674275](https://hackerone.com/reports/3674275) · Reporter: [@hybirdss](https://hackerone.com/hybirdss) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**Hunt signal:** pass — summary too thin

---

### Improper enforcement of CURLOPT_SOCKS5_AUTH due to missing reuse key validation in libcurl

- **2026-04-07** · sev: Low · bounty: undisclosed
- Source: [hackerone.com/3650435](https://hackerone.com/reports/3650435) · Reporter: [@cutiapretaa](https://hackerone.com/cutiapretaa) · Team: [curl](https://hackerone.com/curl)
- CWE: Improper Authorization

**What**


**Hunt signal:** pass — summary too thin

---

### Missing server identity policy enforcement in SSH connection reuse allows host key verification bypass via pool poisoning

- **2026-04-03** · sev: High · bounty: undisclosed · cve: CVE-2022-27782, CVE-2023-27538
- Source: [hackerone.com/3640932](https://hackerone.com/reports/3640932) · Reporter: [@intrax71](https://hackerone.com/intrax71) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**PoC refs:** search `github.com/search?q=CVE-2022-27782` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2022-27782.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---

### HackerOne Vulnerability Report: libcurl SSL/TLS Identity Leakage via Insecure Connection Reuse

- **2026-03-31** · sev: — · bounty: undisclosed
- Source: [hackerone.com/3636244](https://hackerone.com/reports/3636244) · Reporter: [@ankitsingh131225](https://hackerone.com/ankitsingh131225) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**Hunt signal:** pass — summary too thin

---

### CVE-2026-3784: wrong proxy connection reuse with credentials

- **2026-03-11** · sev: Low · bounty: undisclosed · cve: CVE-2026-3784
- Source: [hackerone.com/3584903](https://hackerone.com/reports/3584903) · Reporter: [@nobcoder](https://hackerone.com/nobcoder) · Team: [curl](https://hackerone.com/curl)
- CWE: Incorrect Authorization

**What**


**PoC refs:** search `github.com/search?q=CVE-2026-3784` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2026-3784.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---


## 2026-05-27 — H1 disclosures

### Connection reuse ignores haproxyprotocol and HAPROXY_CLIENT_IP settings, allowing PROXY context to persist across transfers

- **2026-05-19** · sev: None · bounty: undisclosed · cve: CVE-2026-4873, CVE-2026-5545, CVE-2026-5773, CVE-2026-6429, CVE-2026-6253, CVE-2026-7168, CVE-2026-3784, CVE-2026-3805
- Source: [hackerone.com/3741135](https://hackerone.com/reports/3741135) · Reporter: [@7omoo](https://hackerone.com/7omoo) · Team: [curl](https://hackerone.com/curl)
- CWE: Incorrect Authorization

**What**


**PoC refs:** search `github.com/search?q=CVE-2026-4873` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2026-4873.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---

### Negotiate connection reuse with wrong credentials when using CURLAUTH_ANY                                        

- **2026-04-29** · sev: Medium · bounty: undisclosed · cve: CVE-2026-1965
- Source: [hackerone.com/3646072](https://hackerone.com/reports/3646072) · Reporter: [@anonymous_237](https://hackerone.com/anonymous_237) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**PoC refs:** search `github.com/search?q=CVE-2026-1965` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2026-1965.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---

### CVE-2026-5545: wrong reuse of HTTP Negotiate connection

- **2026-04-29** · sev: Medium · bounty: undisclosed · cve: CVE-2026-5545
- Source: [hackerone.com/3642555](https://hackerone.com/reports/3642555) · Reporter: [@quaccws](https://hackerone.com/quaccws) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**PoC refs:** search `github.com/search?q=CVE-2026-5545` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2026-5545.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---


## 2026-06-27 — Ubiquiti UniFi OS NGINX Path Confusion Chain

### Ubiquiti UniFi OS — NGINX Prefix Bypass → Unauthenticated Root RCE (CVE-2026-34908/34909/34910)
- **Date:** 2026-06-27 · **Source:** [bishopfox.com](https://bishopfox.com/blog/popping-root-on-unifi-os-server-unauthenticated-rce-chain-detection-analysis) · **Class:** cve
- **What:** NGINX location-block prefix matching resolves an auth-exempt URL prefix to an authenticated internal backend route, bypassing access control; chained with path traversal (CVE-2026-34909) and input validation flaw (CVE-2026-34910) for unauthenticated root RCE on all UniFi OS devices.
- **Why it matters:** CVSS 10.0, all three KEV'd 2026-06-23 with active exploitation; the NGINX prefix-bypass auth pattern generalizes to any NGINX reverse proxy with misconfigured location blocks — test any `/public/` or exempt prefix that forwards to an authenticated upstream.
- **Hunt signal:** `curl -sv "https://TARGET/public/../api/v2/auth/me" 2>&1 | grep -E "< HTTP|200|403"` — mismatch vs direct `/api/v2/auth/me` indicates prefix bypass
- **Evidence:** [NVD CVE-2026-34908](https://nvd.nist.gov/vuln/detail/CVE-2026-34908) · [BishopFox RCE chain](https://bishopfox.com/blog/popping-root-on-unifi-os-server-unauthenticated-rce-chain-detection-analysis) · [CISA KEV 2026-06-23](https://www.cisa.gov/news-events/alerts/2026/06/23/cisa-adds-four-known-exploited-vulnerabilities-catalog) · [Ubiquiti SA-064](https://community.ui.com/releases/Security-Advisory-Bulletin-064-064/84811c09-4cf4-42ab-bd61-cc994445963b)

---


## 2026-07-01 — H1 disclosures

### ssh_config_matches is dead code: unauthorized SSH key reuse

- **2026-06-30** · sev: Medium · bounty: undisclosed · cve: CVE-2022-27782, CVE-2023-27538
- Source: [hackerone.com/3826843](https://hackerone.com/reports/3826843) · Reporter: [@bigsize](https://hackerone.com/bigsize) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**PoC refs:** search `github.com/search?q=CVE-2022-27782` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2022-27782.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---

### CVE-2026-8458: wrong reuse for different services

- **2026-06-24** · sev: Low · bounty: undisclosed · cve: CVE-2026-8458, CVE-2026-5545
- Source: [hackerone.com/3721183](https://hackerone.com/reports/3721183) · Reporter: [@areksaxyz](https://hackerone.com/areksaxyz) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**PoC refs:** search `github.com/search?q=CVE-2026-8458` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2026-8458.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---

### Taskcluster web-server OAuth2 authorization codes are reusable and the exchange handler checks the wrong expiry column

- **2026-06-23** · sev: Medium · bounty: $2,000
- Source: [hackerone.com/3734676](https://hackerone.com/reports/3734676) · Reporter: [@anshuman_bh](https://hackerone.com/anshuman_bh) · Team: [Mozilla](https://hackerone.com/mozilla)
- CWE: Authentication Bypass by Capture-replay

**What**

The Taskcluster web-server's OAuth2 token-exchange handler did not consume authorization codes and did not enforce the authorization-code expiry. A leaked authorization code could be replayed to mint additional bridge access tokens for the original user, past the 10-minute window required by the OAuth2 standard. The expiry check in the token-exchange handler and the bridge-token-to-credentials handler read the wrong expiry column, allowing expired codes to remain usable until the daily cleanup cron deleted them.

**Hunt signal:** _Review H1 report for probe; add grep/nuclei tag here._

---

### SSH/SFTP connection reuse can bypass SSH key identity after ssh_config_matches removal

- **2026-06-09** · sev: High · bounty: undisclosed · cve: CVE-2022-27782, CVE-2023-27538
- Source: [hackerone.com/3788506](https://hackerone.com/reports/3788506) · Reporter: [@byteray_ltd](https://hackerone.com/byteray_ltd) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Primary Weakness

**What**


**PoC refs:** search `github.com/search?q=CVE-2022-27782` · [trickest/cve](https://github.com/trickest/cve/blob/main/CVE-2022-27782.md) · [nomi-sec/PoC-in-GitHub](https://github.com/nomi-sec/PoC-in-GitHub)

**Hunt signal:** pass — summary too thin

---


## 2026-07-23 — H1 disclosures

### AWS *.a2z.com | Unauthenticated Clickhouse UI : Database access + SSRF

- **2026-07-22** · sev: High · bounty: undisclosed
- Source: [hackerone.com/3809407](https://hackerone.com/reports/3809407) · Reporter: [@notnotnotveg](https://hackerone.com/notnotnotveg) · Team: [AWS VDP](https://hackerone.com/aws_vdp)
- CWE: Authentication Bypass

**What**


**Hunt signal:** pass — summary too thin

---

### SELECT ... INTO OUTFILE does not enforce the FILE WRITE privilege  unprivileged arbitrary file write on the   server

- **2026-07-13** · sev: High · bounty: undisclosed
- Source: [hackerone.com/3780695](https://hackerone.com/reports/3780695) · Reporter: [@bisht-ji](https://hackerone.com/bisht-ji) · Team: [SingleStore](https://hackerone.com/singlestore)
- CWE: Missing Authorization

**What**

A security vulnerability was reported in SingleStore's self-managed database server where the SELECT...INTO OUTFILE command did not properly enforce the FILE WRITE privilege. This allowed any authenticated user, including those with only USAGE privileges, to write arbitrary files to the aggregator host at any path, written as the engine OS user. The vulnerability affected default-configuration self-managed deployments, but was not present in SingleStore Helios due to the local_file_system_access_restricted setting. …

**Hunt signal:** _Review H1 report for probe; add grep/nuclei tag here._

---


## 2026-08-30 — H1 disclosures

### libcurl Digest/NTLM authentication ignores an explicit Authorization header

- **2026-08-25** · sev: Medium · bounty: undisclosed
- Source: [hackerone.com/3963330](https://hackerone.com/reports/3963330) · Reporter: [@subadevan](https://hackerone.com/subadevan) · Team: [curl](https://hackerone.com/curl)
- CWE: Incorrect Authorization

**What**


**Hunt signal:** pass — summary too thin

---

### Windows SSPI connection-pool probe can reuse a connection under the wrong user

- **2026-08-14** · sev: Medium · bounty: undisclosed
- Source: [hackerone.com/3938185](https://hackerone.com/reports/3938185) · Reporter: [@mr4bugs](https://hackerone.com/mr4bugs) · Team: [curl](https://hackerone.com/curl)
- CWE: Authentication Bypass by Spoofing

**What**


**Hunt signal:** pass — summary too thin

---

### JaaS SIP Gateway Authorization Bypass

- **2026-08-12** · sev: Medium · bounty: $500
- Source: [hackerone.com/3837634](https://hackerone.com/reports/3837634) · Reporter: [@offseq](https://hackerone.com/offseq) · Team: [8x8](https://hackerone.com/8x8-bounty)
- CWE: Missing Authorization

**What**

The JaaS SIP gateway endpoint was validated without verifying the tenant's provisioned entitlements. This allowed tenants to place outbound SIP calls regardless of their subscription level. The issue was promptly addressed by implementing server-side entitlement checks to ensure proper authorization enforcement.

**Hunt signal:** _Review H1 report for probe; add grep/nuclei tag here._

---

### Unauthenticated Plugin Settings Modification on Three Crocoblock/Jet Plugins

- **2026-07-06** · sev: Medium · bounty: undisclosed
- Source: [hackerone.com/3839914](https://hackerone.com/reports/3839914) · Reporter: [@matty69v](https://hackerone.com/matty69v) · Team: [Essity](https://hackerone.com/essity)
- CWE: Missing Authorization

**What**

The vulnerability summary is as follows:

Three Crocoblock (Jet) plugins were found to expose REST API endpoints that allowed unauthenticated users to modify plugin settings via POST requests without any authentication or authorization checks. The endpoints validated and parsed the POST body, then persisted the submitted key-value pairs into the WordPress options table. The primary exploitable setting was the "avaliable_widgets" option, which controlled the activation of Elementor widgets site-wide. …

**Hunt signal:** _Review H1 report for probe; add grep/nuclei tag here._

---

---

## 2026-10-11 — CVE-2026-102489: Zammad Session Fixation → RCE Chain (CISA KEV)

### Zammad Helpdesk Session Fixation to Root (CVE-2026-102489 / CVE-2026-102490)
- **Date:** 2026-10-11 · **Source:** [kev.5sn.com](https://kev.5sn.com/2026/) · **Class:** cve
- **What:** Unauthenticated session fixation in Zammad 6.3.0–6.5.4 (CWE-384) lets an attacker hijack an admin session without credentials; chains with CVE-2026-102490 for full root privilege escalation.
- **Why it matters:** CISA KEV-listed 2026-10-02 with federal remediation deadline; any org running self-hosted Zammad customer support is directly exposed, and many bug bounty programs use Zammad internally.
- **Hunt signal:** `nuclei -t cves/2026/CVE-2026-102489.yaml` once template ships; manually: check if `Set-Cookie` on login response includes a predictable or reusable session token pre-auth; probe `GET /api/v1/users` unauthenticated to confirm version.
- **Evidence:** [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [Sploitus PoC](https://sploitus.com/exploit?id=D07AE947-BD80-5F45-9D17-CD1B7B4DC4F4) · [DIESEC write-up](https://diesec.com/2026/10/zammad-zero-day-vulnerabilities-cve-2026-102489-102490/) · [byteiota analysis](https://byteiota.com/zammad-cve-2026-102489-rce-patch-now/)
- **CVE:** CVE-2026-102489 (session fixation, CVSS 9.8) + CVE-2026-102490 (privesc, no fix as of 2026-10-05)
- **Affected:** Zammad 6.3.0–6.5.4; fixed in 7.2.0 (CVE-2026-102490 unfixed at disclosure)
- **KEV:** Yes — added 2026-10-02, federal due date 2026-10-05
- **PoC:** PUBLIC — https://sploitus.com/exploit?id=D07AE947-BD80-5F45-9D17-CD1B7B4DC4F4


## 2026-10-06 — Zammad Session Fixation → RCE Chain (CVE-2026-102489)

### Zammad: Session Fixation Leads to Remote Code Execution as Service User
- **Date:** 2026-10-06 · **Source:** [cybersecuritynews.com](https://cybersecuritynews.com/zammad-divd-vulnerabilities-exploited/) · **Class:** cve
- **What:** Zammad 6.3.0–7.1.3 allows a remote attacker to fixate a victim session token, then hijack it to achieve RCE as the `zammad` OS user — no prior authentication required.
- **Why it matters:** CISA KEV added 2026-10-02 (FCEB due 2026-10-05); actively exploited in the wild via AI-driven chaining; chains with CVE-2026-102490 to reach root — DIVD breach confirmed September 2026.
- **Hunt signal:** Enumerate `GET /api/v1/session` on exposed Zammad instances; fingerprint with `nuclei -t zammad-detect`; check session token predictability or cookie fixation via unauthenticated token injection endpoint.
- **Evidence:** [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?field_cve=CVE-2026-102489) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102489) · [rescana analysis](https://www.rescana.com/post/zammad-helpdesk-zero-day-chain-cve-2026-102489-cve-2026-102490-kev) · [xhack.io](https://xhack.io/blog/cve-2026-102489-zammad-session-fixation-rce)

---

## 2026-11-01 — CVE-2026-61654: Lightdash Unauthenticated dbt Webhook Endpoint (SSRF)

### CVE-2026-61654 — Lightdash Missing Auth on dbt Cloud Webhook
- **Date:** 2026-11-01 · **Source:** [vuldb.com/cve/CVE-2026-61654](https://vuldb.com/cve/CVE-2026-61654) · **Class:** cve
- **What:** Lightdash < 0.3214.0 exposes a dbt Cloud webhook route without authentication middleware or HMAC signature validation, allowing unauthenticated SSRF via attacker-controlled URL.
- **Why it matters:** Any company self-hosting Lightdash for BI/analytics is exposed; SSRF → internal metadata endpoint access, potential credential theft.
- **Hunt signal:** `GET /api/v1/webhook` or `POST /api/v1/dbt-cloud/` routes on Lightdash instances; probe with `http://169.254.169.254/latest/meta-data/` as URL payload
- **Evidence:** [vuldb] https://vuldb.com/cve/CVE-2026-61654 · CVSS 8.3 (CVSS 4.0, GitHub CNA) · Fixed in 0.3214.0 · No confirmed public PoC

---

## 2026-11-17 — GPUStack Authentication Bypass via Trusted Loopback Header (CVE-2026-102895)

### GPUStack unauthenticated admin via X-GPUStack-Real-IP header spoofing
- **Date:** 2026-11-17 · **Source:** [securityonline.info](https://securityonline.info/gpustack-authentication-bypass-cve-2026-102895-exploited/) · **Class:** cve
- **What:** GPUStack <2.2.0 trusts `X-GPUStack-Real-IP: 127.0.0.1` as a loopback source; any unauthenticated HTTP request forging this header bypasses authentication and receives full admin privileges.
- **Why it matters:** Exploited in the wild per CISA KEV (added 2026-11-09, due 2026-11-12); attackers confirmed dropping reverse shells on worker hosts; AI/ML stack management panels are increasingly bug-bounty scope.
- **Hunt signal:** `curl -H "X-GPUStack-Real-IP: 127.0.0.1" https://target/api/v1/users` — 200 with user list = bypass confirmed; also test `X-Forwarded-For: 127.0.0.1`, `X-Real-IP: 127.0.0.1` variants.
- **Evidence:** [cvereports.com](https://cvereports.com/reports/CVE-2026-102895) · CVSS 9.8 (AV:N/AC:L/PR:N/UI:N) · KEV 2026-11-09 · Fix: upgrade to 2.2.0+
- **PoC:** PRIVATE — reproduction steps in advisory only; no standalone public PoC confirmed.
- **Scope:** GPUStack self-hosted deployments; check programs covering internal ML infra, AI-platform VMs, or cloud-native AI services.

---

## 2026-10-02 — CVE-2026-71362: Adobe Commerce / Magento Session Identity Confusion → Account Takeover

### Adobe Commerce Incorrect Authorization (CVE-2026-71362)
- **Date:** 2026-10-02 · **Source:** [nvd.nist.gov](https://nvd.nist.gov/vuln/detail/CVE-2026-71362) · **Class:** cve
- **What:** Unauthenticated attacker rebinds their active session to an arbitrary customer ID by poisoning the session via a failing editPost request with a mass-assigned `id` parameter, then triggering the vulnerable edit endpoint.
- **Why it matters:** Full account takeover on any Adobe Commerce / Magento storefront without credentials — enumerate victim PII, hijack orders, steal payment methods; CVSS 9.1, actively exploited, CISA KEV 2026-09-24.
- **Hunt signal:** `POST /index.php/customer/account/editPost` with `id=<victim_id>` in body; WAF bypass: try chunked encoding or param pollution; nuclei: `cve-2026-71362`
- **Evidence:** [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-71362) · [BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-adobe-commerce-flaw-to-hijack-customer-accounts/amp/) · [CyCognito analysis](https://www.cycognito.com/blog/emerging-threat-cve-2026-71362-adobe-commerce-account-takeover-via-session-identity-flaw/) · [CISA KEV](https://www.cisa.gov/news-events/alerts/2026/09/24/cisa-adds-two-known-exploited-vulnerabilities-catalog)

## 2026-10-05

### CVE-2026-102489 — Zammad Session Fixation to RCE

- **Date:** 2026-10-05 · **Source:** [cisa.gov KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · **Class:** cve
- **What:** Unauthenticated attacker supplies a pre-fabricated session identifier to the Zammad API; the application layer fails to regenerate the token on authentication elevation, letting the attacker ride the fixed session into an authenticated context and execute commands as the `zammad` OS user.
- **Why it matters:** CVSS 9.4, added to CISA KEV 2026-10-02; actively exploited in the wild by an AI agent against DIVD — affects any self-hosted Zammad helpdesk (6.3.0–6.5.4).
- **Hunt signal:** `GET /api/v1/version` fingerprints Zammad; send login POST with crafted `_session_id` cookie and verify token survives authentication boundary.
- **Evidence:** [NVD/KEV] https://www.cisa.gov/known-exploited-vulnerabilities-catalog · [chain detail] https://daily.dev/posts/ai-agent-exploits-zammad-zero-days-in-divd-breach-what-we-know-and-how-to-detect-it-4imxskurl

---

## 2026-11-07 — SonicWall SonicOS SAML Authentication Bypass (CVE-2026-19868)

### SonicWall SonicOS SAML MFA Bypass
- **Date:** 2026-11-07 · **Source:** [cisa.gov](https://www.cisa.gov/news-events/alerts/2026/11/03/cisa-adds-one-known-exploited-vulnerability-catalog) · **Class:** cve
- **What:** Attackers holding credentials for a non-SAML login method can bypass SAML-enforced MFA checks in SonicOS, gaining access without completing the second factor.
- **Why it matters:** CISA KEV-listed (added 2026-11-06) with BOD 26-04 federal remediation deadline 2026-11-20; any SonicWall-using org's VPN login page is in direct scope.
- **Hunt signal:** probe `/api/sonicos/auth` with credential swap between SAML and local auth flow; look for session cookies issued without SAML assertion present
- **Evidence:** [CISA KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [SecurityWeek coverage](https://www.securityweek.com/sonicwall-patches-exploited-sonicos-bug-that-weakens-vpn-logins/) · [DEV writeup](https://dev.to/damiano_builds/your-mfa-didnt-fail-it-was-never-asked-the-sonicwall-saml-bypass-1dfl)

## 2026-11-10 — CVE-2026-4052 · WSO2 API Manager Missing Authorization

### CVE-2026-4052 · WSO2 API Manager / Identity Server Resident Key Manager
- **Date:** 2026-11-10 · **Source:** [security.docs.wso2.com](https://security.docs.wso2.com/en/latest/security-announcements/security-advisories/2026/WSO2-2026-5212/) · **Class:** cve
- **What:** Self-registered users obtain a token from WSO2 Identity Server and access System REST APIs of WSO2 API Manager when configured as Resident Key Manager (CWE-862, CVSS 9.8).
- **Why it matters:** No-priv access to API management admin endpoints; affects enterprise API gateways common in fintech, telco, and SaaS bounty scope.
- **Hunt signal:** enumerate `/api/am/admin/` and `/api/am/publisher/` endpoints with a self-registration token; check if tenant-management operations return 200.
- **Evidence:** [WSO2-2026-5212](https://security.docs.wso2.com/en/latest/security-announcements/security-advisories/2026/WSO2-2026-5212/) · [strix.ai](https://www.strix.ai/cve/CVE-2026-4052) · [sploitus listing](https://sploitus.com/exploit?id=CVE-2026-4052) · KEV: no · Affected: API Manager 4.1.0–4.6.0, apim-km-wso2is < 1.8.8

## 2026-11-16 — GPUStack Authentication Bypass via Loopback Spoofing (CVE-2026-102895)

### GPUStack: Unauthenticated Admin via X-GPUStack-Real-IP Header Spoofing
- **Date:** 2026-11-16 · **Source:** [advisories.gitlab.com](https://advisories.gitlab.com/pypi/gpustack/CVE-2026-102895/) · **Class:** cve
- **What:** GPUStack <2.2.0 treats any request appearing to originate from loopback as the built-in admin; a forged `X-GPUStack-Real-IP: 127.0.0.1` header is sufficient to bypass auth and gain full admin API access including RCE via inference-backend YAML.
- **Why it matters:** CVSSv3 9.8, in CISA KEV (added 2026-11-09, due 2026-11-12); actively exploited for reverse shells on worker hosts; AI infra platforms running GPUStack are likely bug-bounty targets.
- **Hunt signal:** `curl -H "X-GPUStack-Real-IP: 127.0.0.1" https://<target>/v1/users` — 200 with admin context = vuln; nuclei tag pending community template
- **Evidence:** [NVD/OpenCVE](https://app.opencve.io/cve/CVE-2026-102895) · [SecurityOnline](https://securityonline.info/gpustack-authentication-bypass-cve-2026-102895-exploited/) · [CISA KEV](https://www.cisa.gov/news-events/alerts/2026/11/13/cisa-adds-two-known-exploited-vulnerabilities-catalog)

## 2026-11-12 — GPUStack Unauthenticated Admin Access (CVE-2026-102895)

### GPUStack Auth Bypass — Unauthenticated Admin Access + RCE via POST /v2/inference-backends/from-yaml
- **Date:** 2026-11-12 · **Source:** [securityonline.info](https://securityonline.info/gpustack-authentication-bypass-cve-2026-102895-exploited/) · **Class:** cve
- **What:** GPUStack <2.2.0 (CWE-287/290/346) allows unauthenticated attackers to create persistent admin API keys, modify users/models, exfiltrate cloud-provider secrets, and execute code via `POST /v2/inference-backends/from-yaml`.
- **Why it matters:** CVSS 9.8; added CISA KEV 2026-11-09, federal patch deadline 2026-11-12. Active exploitation confirmed against 2.1.1 deployments. AI-infrastructure product — any org self-hosting GPUStack for LLM serving is in scope.
- **Hunt signal:** `curl -s -X POST https://TARGET/v2/api-keys -H "Content-Type: application/json" -d '{"name":"test"}' | grep -i "token\|api_key"` — 200 with token = bypass; or `nuclei -t CVE-2026-102895`
- **Evidence:** [securityonline](https://securityonline.info/gpustack-authentication-bypass-cve-2026-102895-exploited/) · [opencve](https://app.opencve.io/cve/CVE-2026-102895) · [KEV advisory](https://thehackernews.com/2026/11/cisa-warns-of-active-exploitation-of.html) · [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-102895)

---

## 2026-10-19 — CVE-2026-111639: bbs-go Google One Tap aud-claim bypass

### bbs-go Google One Tap Account Takeover via Token Replay (CVE-2026-111639)
- **Date:** 2026-10-19 · **Source:** [opencve.io](https://app.opencve.io/cve/CVE-2026-111639) · **Class:** cve
- **What:** The `/api/login/google_one_tap` endpoint in bbs-go ≤4.4.6 never checks the `aud` claim on the submitted Google ID token, so an attacker with any Google OAuth client can replay a victim's token and log in as them.
- **Why it matters:** Any Go forum or CMS using bbs-go with Google One Tap login is fully compromised with a valid Google token from another client — no brute-force needed.
- **Hunt signal:** `grep -r "google_one_tap\|googleOneTap" .` in Go source; probe `POST /api/login/google_one_tap` with a self-issued token against any bbs-go instance.
- **Evidence:** [thehackerwire.com/CVE-2026-111639](https://www.thehackerwire.com/vulnerability/CVE-2026-111639/) · CVSS 8.1 (High) · CWE-287 · Published 2026-10-16 · No KEV · No public PoC

## 2026-11-15 — CVE-2026-123158 OpenSSH "SSHole" Password Authentication Bypass

### CVE-2026-123158 — OpenSSH musl Password Authentication Bypass ("SSHole")
- **Date:** 2026-11-15 · **Source:** [ccb.belgium.be](https://ccb.belgium.be/advisories/warning-actively-exploited-cve-2026-123158-cvss-81-affects-openssh-sshd-linux-systems) · **Class:** cve
- **What:** OpenSSH sshd on Linux with musl libc and PAM disabled (default Alpine Linux) allows remote unauthenticated password bypass by sending a 257–1024 byte password against certain password-disabled accounts.
- **Why it matters:** CISA KEV-listed (added ~2026-11-09), actively exploited with confirmed root on honeypots within 9h of disclosure; any cloud host running Alpine Linux (common in containers) is in scope.
- **Hunt signal:** `nuclei -t cves/2026/CVE-2026-123158.yaml` OR probe: `grep -r "Alpine\|musl" /etc/*release` on target infra; check if OpenSSH < 10.6p2 on Alpine 3.21–3.24
- **Evidence:** [NVD/CVSS 8.1](https://ccb.belgium.be/advisories/warning-actively-exploited-cve-2026-123158-cvss-81-affects-openssh-sshd-linux-systems) · [PoC on GitHub](https://feedly.com/cve/CVE-2026-123158) · [KEV confirmation](https://thehackernews.com/2026/11/hackers-exploited-openssh-sshole-flaw.html)

---

## 2026-10-18 — Header-Based Auth Bypass in Ivanti Connect Secure (CVE-2026-104935)

### Ivanti ICS Header Injection Auth Bypass
- **Date:** 2026-10-18 · **Source:** [volexity.com](https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/) · **Class:** technique
- **What:** Access control validates the requested URL path, but the script that executes is selected from an attacker-controlled HTTP header (X-DSCGI-PATH). The mismatch lets an unauthenticated request reach privileged handlers via /welcome.cgi.
- **Why it matters:** Pattern generalizes: any gateway that separates "which URL did you hit" from "which backend code runs" is candidate for this class of bypass. Look for header-routing in reverse proxies, CDN workers, and API gateways.
- **Hunt signal:** `curl -s -o /dev/null -w "%{http_code}" -H "X-DSCGI-PATH: /dana-na/auth/login.cgi" https://TARGET/welcome.cgi` — delta between baseline and header-injected response codes flags potential.
- **Evidence:** [Volexity chain](https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/) · [watchTowr FAQ](https://watchtowr.com/intelligence/ivanti-connect-secure-cve-2026-104935-faq/)

---

## 2026-12-05 — CVE-2026-139934: Azure API Management Incorrect Authorization (CISA KEV)

### CVE-2026-139934 — Azure APIM Unauthenticated Admin Operations
- **Date:** 2026-12-05 · **Source:** [rescana.com](https://www.rescana.com/post/azure-api-management-cve-2026-139934-incorrect-authorization-exploited-rotate-credentials-now) · **Class:** cve
- **What:** Incorrect authorization (CWE-863) in Azure API Management Classic tiers lets an unauthenticated remote attacker send crafted requests to perform administrative operations, including secrets management.
- **Why it matters:** CVSS 9.8 Critical. CISA KEV added 2026-12-04 with Dec-7 federal deadline. Actively exploited against energy sector targets. Affects APIM Classic (Developer, Basic, Standard, Premium) — v2 and Consumption tiers not affected. Microsoft-side fix deployed 2026-11-19; customer action is credential rotation, no patch to install.
- **Hunt signal:** Enumerate `/subscriptions/{sub}/resourceGroups/{rg}/providers/Microsoft.ApiManagement/service/{name}/backends` and similar admin REST endpoints without Bearer token; look for 200 or 500 (vs expected 401) on Classic-tier APIM instances. Check tier via Azure portal or `az apim show --name <name> --resource-group <rg> --query sku.name`.
- **Evidence:** [rescana.com](https://www.rescana.com/post/azure-api-management-cve-2026-139934-incorrect-authorization-exploited-rotate-credentials-now) · [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) · [securityonline](https://securityonline.info/cisa-kev-exploited-flaws-azure-apim-pingidm/) · CVSS 9.8 · KEV: yes (2026-12-04) · PoC: NONE confirmed public
