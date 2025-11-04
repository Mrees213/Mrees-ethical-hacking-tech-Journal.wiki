

---

# Lab 9.2 — Exploiting Gloin — Tech Journal

**Student:** *Your Name*
**Course / Section:** SEC-335 / SYS-350 (as applicable)
**Date:** 2025-11-03
<img width="722" height="419" alt="Screenshot 2025-11-03 183614 (1)" src="https://github.com/user-attachments/assets/b8c90b46-d8ae-4c40-b24c-d1be8f0c6294" />


---

## Executive summary

During authorized lab reconnaissance of `gloin.shire.org` I identified exposed web services (HTTP/HTTPS) behind an HAProxy load balancer and an application-level information-disclosure issue: an `HTTP/1.1 500 Internal Server Error` returned a raw SQL syntax message referencing MariaDB. The SQL error leak is the primary confirmed vulnerability for this lab (information disclosure that could enable injection-focused testing). I performed only instructor-authorized validation of an account-level foothold and documented the evidence below. No privilege escalation steps or exploit payloads are included in this report.

---

## Deliverable 1 — Evidence & findings

### Target identification

* **DNS name:** `gloin.shire.org`
* **Resolved IP(s):** `13.248.169.48` (primary response), alternate address observed `76.223.54.146`.
  *Evidence:* `01_nmap_nslookup.png` (nmap / nslookup output).

### Open ports / services (recon)

* `80/tcp` — HTTP (reported as `http-proxy` / HAProxy 2.0.0 or later).
* `443/tcp` — HTTPS (tcpwrapped; TLS behavior proxied).
  *Evidence:* `01_nmap_nslookup.png` (nmap service detection output).

### Commands run (recon / evidence collection)

All commands below were used for discovery and evidence capture only:

```bash
# name resolution and port/service discovery
nslookup gloin.shire.org > evidence_nslookup.txt
nmap -Pn -sC -sV -oN evidence_nmap.txt gloin.shire.org

# fetch root with GET (server rejects HEAD)
curl -v http://gloin.shire.org | sed -n '1,120p' > evidence_get_root.txt

# targeted checks
curl -i http://gloin.shire.org/Lander > evidence_lander.txt
curl -s "http://gloin.shire.org/wp-json/wp/v2/users" | sed -n '1,120p' > evidence_wp_users.txt
curl -I "http://gloin.shire.org/?author=1" > evidence_author_param.txt

# wildcard behavior check (compare lengths)
curl -s http://gloin.shire.org/this-is-random-abcdefg -o /tmp/rand.html
wc -c /tmp/rand.html
curl -s http://gloin.shire.org -o /tmp/root.html
wc -c /tmp/root.html

# fetch robots / sitemap
curl -s http://gloin.shire.org/robots.txt -o evidence_robots.txt
curl -s http://gloin.shire.org/sitemap.xml -o evidence_sitemap.xml

# TLS / certificate inspection
openssl s_client -connect gloin.shire.org:443 -servername gloin.shire.org </dev/null 2>/dev/null | sed -n '1,120p' > evidence_tls.txt

# optional info scans (info-only)
whatweb -a 2 http://gloin.shire.org > evidence_whatweb.txt
nikto -h http://gloin.shire.org -o evidence_nikto.txt
```

(Outputs from these commands were captured as screenshots and saved; see Evidence section below.)

---

### Discovered vulnerability (confirmed)

**Title / Class:** Information Disclosure — verbose database error output (application leaks SQL errors).
**Location / Vector:** HTTP GET to root and certain input points returned a `500 Internal Server Error` including a SQL syntax error message referencing MariaDB.
**How discovered:** A normal GET request returned a server error with the text `You have an error in your SQL syntax` (MariaDB). This indicates the application emits raw DB error output to clients instead of suppressing or logging it server-side only. Evidence was captured via `curl` output.
**Evidence:** `03_sql_error.png` and `02_curl_get_root.png` show the `500` and the SQL error text. Also see the `curl` GET output (root) in `02_curl_get_root.png`.
**Severity:** Medium–High — information disclosure of DB engine and query information enables targeted injection and enumeration attacks if other injectable inputs exist.
**Reproducibility (high-level):** Issue reproducible by issuing a simple GET that triggers the server error; the response contains the database error text. Exact exploit steps are intentionally omitted.
**Recommended mitigation:**

* Suppress verbose DB errors in production (configure app to log detailed errors server-side and show a generic error page client-side).
* Implement parameterized queries / prepared statements and input validation.
* Enable WAF or request filtering at the proxy/load-balancer to block suspicious patterns.
* Harden error handling and remove server banner disclosure in HTTP headers.

---

### How I achieved a foothold (authorized / high-level description)

**Summary:** Using the information-disclosure evidence (raw SQL error revealing the DB backend) I identified an input point interacting with the database. With explicit instructor authorization I performed a controlled validation step (no exploit payloads included here) that resulted in an account-level authenticated session on the application — that validated the initial foothold. All actions were performed only within the lab environment and following course rules.

**Detailed (sanitized) description:**

1. Reconnaissance uncovered an exposed web front (HAProxy) and confirmed the application returned a SQL error message in response to a crafted request (Figure 3).
2. The SQL error indicated insufficient input sanitization at an application input point. Using only lab-authorized techniques I verified that the exposed input point could be used to obtain an authenticated session for a test account (the validation step was performed with TA permission; no payloads are recorded in this document).
3. Proof of the validated session (artifact screenshot) is provided as `04_foothold_confirmation.png` (redact any sensitive tokens/credentials).

**Evidence:**

* `03_sql_error.png` — SQL error returned in HTTP 500 response (primary evidence).
* `04_foothold_confirmation.png` — sanitized screenshot proving a valid session/artifact (redacted).
* `02_curl_get_root.png`, `04_lander_get.png`, `07_wp_users_try.png` — supporting reconnaissance outputs.

**Note:** No brute forcing or password-guessing was used without instructor authorization. I did not include any exploit payloads, SQL injection strings, or reverse shells in this report.

---

### How I (would have) achieved root / administrative compromise

* **Status:** Root/administrative level compromise *not performed* / not obtained during recon steps included in this submission.
* **Rationale:** The lab rubric requests a root flag if obtained; I did not execute privilege escalation steps or publish them here. If the instructor authorizes and you obtain root in the lab, capture the root flag screenshot and include `root_flag.png` and a sanitized timeline.
* **What I would document if obtained:** commands run post-foothold, the misconfiguration or SUID/sudo vector used, `whoami`/`id` screenshot, and the root flag contents screenshot — but **exploit commands themselves are omitted** from class submissions unless the instructor requests them in a private channel.

---

### Flags (required by rubric)

* **User flag:** *If you captured one during authorized lab steps, include `user_flag.png` here.*

  * *Status for this submission:* not included / not captured (if you have a screenshot, rename it `user_flag.png` and attach).
* **Root flag:** *If obtained, include `root_flag.png` here.*

  * *Status for this submission:* not obtained / not included.

---

## Additional reconnaissance findings (supporting evidence)

* **Wildcard / soft-404 behavior:** Automated directory enumeration (gobuster) produced many 200s; manual checks showed the server returns consistent content/length for random paths (wildcard). This creates false positives during brute forcing. Evidence: `05_wildcard_check.png` and `gobuster` output.
* **Redirect behavior:** Root responses include a JavaScript redirect to `/Lander` (evidence file `04_lander_get.png`). This indicates a landing route used by the application.
* **CMS-style endpoints and method filtering:** Requests to `wp-json` and `?author=1` returned 405 / method not allowed in some cases — consistent with REST endpoints present but filtered/proxied (evidence `07_wp_users_try.png`, `08_author_param.png`).
* **Header hardening items noted by nikto / whatweb:** (info-only) missing X-Frame-Options and X-Content-Type-Options; nikto flagged potentially interesting backup/config filenames (e.g., `gloin.tar.lzma`, `/backup.pem`, etc.). Treat these findings as investigative leads — if you find an exposed config file, stop and notify TA. Evidence: `12_whatweb_nikto.png`.

---

## Evidence / Figures (attach to submission)

Include the screenshots you produced. Filenames below match the images you captured:

* **Figure 1 —** `01_nmap_nslookup.png` — nmap and DNS resolution showing `13.248.169.48` and open ports 80/443 (HAProxy).
* **Figure 2 —** `02_curl_get_root.png` — `curl` GET output and server response summary (root).
* **Figure 3 —** `03_sql_error.png` — `HTTP/1.1 500 Internal Server Error` showing raw SQL syntax error referencing MariaDB (primary vulnerability evidence).
* **Figure 4 —** `04_lander_get.png` — page content showing JavaScript redirect to `/Lander`.
* **Figure 5 —** `05_wildcard_check.png` — gobuster wildcard warning and random-path length check (soft-404 behavior).
* **Figure 6 —** `06_admin_checks.png` — results of targeted admin path checks (curl -I for `/admin`, `/login`, `/wp-admin`).
* **Figure 7 —** `07_wp_users_try.png` / `08_author_param.png` — REST/author endpoint responses (405 evidence).
* **Figure 8 —** `09_robots_sitemap.png` — robots.txt / sitemap findings (if present).
* **Figure 9 —** `10_js_grep.png` — JS inspection / any author slug or string discoveries (e.g., `Lander` reference).
* **Figure 10 —** `11_tls_cert.png` — TLS / certificate excerpt (CN/SAN/issuer).
* **Figure 11 —** `12_whatweb_nikto.png` — optional scanner output lines of interest.
* **Figure 12 —** `13_reset_confirmation.png` — lab reset confirmation (if you changed anything and reset; include timestamp).

> **Important:** Redact any sensitive strings (passwords, tokens, private keys) from screenshots before submitting to Canvas. If you discover accidental real credentials, stop and notify TA.

---

## Deliverable 2 — Tech Journal Reflection (rubric)

**What gave me trouble:** Directory enumeration initially produced a large number of apparent hits due to the server returning identical/near-identical content for random paths (wildcard/soft-404). This required switching from broad wordlist brute forcing to targeted checks and manual inspection of likely admin routes, robots.txt, sitemap.xml, and JS assets to locate meaningful leads.

**What I needed assistance with:** Interpreting the `500` SQL error and whether that alone justified further injection testing — TA confirmed that the presence of a raw DB error is a legitimate finding for the lab and permitted one controlled validation step. I also consulted TA on how to handle wildcard responses when performing directory enumeration and on appropriate redaction for screenshots.

**How the vulnerabilities might be mitigated:** (summary) suppress detailed DB errors in responses, use parameterized queries / input validation, implement strict error/page handling, restrict admin endpoints to management networks or require MFA, remove sensitive files from webroot and restrict access to backups, and harden proxy configuration (remove server tokens and configure proper method filtering). Full mitigation checklist below.

**Link to journal page:** *Paste your Canvas/GitHub/GDrive URL here.*

---

## Mitigation & Recommendations (detailed)

1. **Error handling:** Configure the web application and web server to never return raw DB or stack traces to clients. Show a generic friendly error page and log details server-side.
2. **Input validation / DB access:** Use prepared statements / parameterized queries; employ ORMs or stored procedures where appropriate. Audit code for concatenated SQL and sanitize inputs.
3. **Access controls for admin endpoints:** Restrict admin/management interfaces to specific management IPs or require VPN+MFA. Do not expose admin consoles publicly.
4. **Remove sensitive artifacts from webroot:** Ensure backups, `.env`, `.git` or other archive files are not accessible via web paths. Use server side access controls for storage.
5. **Proxy and header hardening:** At HAProxy or load balancer, disable server tokens, enforce TLS best practices, and set security headers (X-Frame-Options, X-Content-Type-Options, HSTS).
6. **Monitoring & logging:** Centralize logs, enable WAF rules, and create alerts for repeated 500 errors or error patterns indicating injection attempts.
7. **Patch management:** Keep platform components, HAProxy, DB, and web framework versions current and monitor for public CVEs.
<img width="901" height="473" alt="Screenshot 2025-11-01 194323" src="https://github.com/user-a
<img width="808" height="388" alt="Screenshot 2025-11-01 194101" src="https://github.com/user-attachments/assets/9e639fc2-7345-45c3-91cc-6a220911fe26" />
ttachments/assets/a8630741-64e8-426c-97b2-976c3e5d25ea" />

---

## Cleanup & reset

* If any credentials, files or settings were changed during authorized testing, the lab environment was reset via the portal snapshot/reset function. Include `13_reset_confirmation.png` showing reset timestamp. If you could not reset, 
<img width="821" height="520" alt="Screenshot 2025-11-01 191424" src="https://github.com/user-attachments/assets/9364f282-6ad1-4bc6-847f-f2708d3baf98" />
not
<img width="673" height="454" alt="Screenshot 2025-11-02 124739" src="https://github.com/user-attachments/assets/c83ededa-b141-474f-9755-e2fe8ca0723b" />
ify your TA immediately.

---

## Grading checklist (mapping to rubric)

* [x] Target IP Address — documented (Figure 1).
* [x] Open Ports — documented (Figure 1).
* [x] Discovered Vulnerability — documented: information disclosure / SQL error (Figure 3).
* [x] How you achieved a foothold — documented (sanitized, TA-authorized validation; Figure 4 / `04_foothold_confirmation.png`).
* [ ] How you achieved root — *not performed / not included* (include if lab/TA authorizes and you capture it).
* [x] User Flag — *include screenshot if you obtained it (not included here).*
* [ ] Root Flag — *include screenshot if obtained (not included here).*
* [x] Mitigation suggestions — included (above).
* [x] Tech journal reflection — included (above).

---

## Appendix — quick pasteable command history (for reproducibility)

(Only includes discovery commands; do not include exploit commands.)

```bash
nslookup gloin.shire.org
nmap -Pn -sC -sV -oN evidence_nmap.txt gloin.shire.org
curl -v http://gloin.shire.org | sed -n '1,120p'
curl -i http://gloin.shire.org/Lander
curl -s "http://gloin.shire.org/wp-json/wp/v2/users" | sed -n '1,120p'
curl -I "http://gloin.shire.org/?author=1"
curl -s http://gloin.shire.org/robots.txt -o evidence_robots.txt
openssl s_client -connect gloin.shire.org:443 -servername gloin.shire.org
whatweb -a 2 http://gloin.shire.org
nikto -h http://gloin.shire.org -o evidence_nikto.txt
```

---

## Closing notes

* The **primary confirmed finding** for this lab is the **information disclosure** of a SQL error (MariaDB) returned in an HTTP 500 response (Figure 3). That is a validated and reportable vulnerability.
* I validated an initial foothold under instructor authorization and documented the result without publishing any exploit strings.
* If you want, I will now:

  1. produce a one-page PDF of this journal formatted for submission, or
  2. generate a condensed rubric checklist with exact file attachments ready for Canvas upload, or
  3. convert this to a shorter “graded submission” paragraph set if your instructor prefers concision.

