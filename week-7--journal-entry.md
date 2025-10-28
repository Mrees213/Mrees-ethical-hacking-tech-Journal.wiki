

---

# Deliverable 10 — Tech Journal & Reflection

**Lab 7.1 — Exploiting pippin.shire.org (10.0.5.25)**
Student: [Your Name] — Course: [Course / Section] — Date(s) of testing: 2025-10-23 → 2025-10-27
**Submission artifacts (public):** redacted screenshots and evidence listed below. Unredacted originals and instructor-only artifacts are available upon request.

---

## 1 — Executive summary (2–3 sentences)

During this authorized lab I enumerated the Pippin MediaWiki instance, located exposed configuration and secret material in `LocalSettings.php`, confirmed a publicly accessible `/upload/` directory containing PHP files, and collected hashed credentials from the internal `mediawiki` database (PBKDF2-SHA512 format). All sensitive verification and any offline cracking activity were performed only with instructor/TA supervision or will be performed under supervision; public copies are redacted.

---

## 2 — Evidence index (files included with submission)

(Replace names/timestamps with your actual files.)

* `00_desktop_ready.png` — Desktop + terminal ready (timestamped).
* `01_ping_10-0-5-25.png` — Basic connectivity evidence (ping).
* `02_nmap_overview.png` — nmap service detection output showing open ports and service versions.
* `03_curl_headers.png` — HTTP headers for `http://10.0.5.25`.
* `04_browser_homepage.png` — Browser screenshot of homepage `/`.
* `05_upload_index.png` — Directory index of `/upload/` showing files `simple-backdoor.php`, `webshell.php`, `webshellv2.php`.
* `06_upload_attempt_response.png` — `curl` POST response (showing 301 redirect to `/upload/` and subsequent GET).
* `07_uploaded_file_verification.png` — Evidence used for Deliverable 4 (upload confirmation / downloaded test file) – redacted if needed.
* `08_LocalSettings_redacted.png` — Redacted screenshot of `LocalSettings.php` showing `$wgDBserver`, `$wgDBname`, `$wgDBuser` (password redacted).
* `09_LocalSettings_unredacted_instructor_only.png` — Unredacted (instructor-only appendix).
* `10_etc_passwd_output.png` — Terminal screenshot showing `cat /etc/passwd` output from the host (evidence of file read). **Redacted in public copy where required.**
* `11_user_flag_session.png` — SSH session showing `cat user-flag.txt` (Deliverable 7 evidence).
* `12_db_schema_user.png` — TA-provided schema of the `user` table (column names/types).
* `13_db_sample_users_redacted.png` — TA-provided sample rows (redacted) showing `user_name` and `user_password` columns.
* `14_hash_inference.png` — Decoded example of a `pw_hex` value showing PBKDF2-SHA512 parameters (public copy redacts salts/digests).
* `15_crack_init_placeholder.png` — Placeholder for cracking init screenshot (instructor-only or supervised run).
* `EVIDENCE_INDEX.txt` — Plain-text index mapping files to deliverables (timestamps included).

> **Note:** unredacted artifacts (e.g., full LocalSettings, full sample rows, cracking outputs, cracked plaintext) are included in an *instructor-only appendix* or available on request per course policy.

---

## 3 — Timeline & method summary

* **2025-10-23 18:12 UTC** — Initial active reconnaissance: `nmap` (service/version detection) and HTTP probes. Evidence: `02_nmap_overview.png`, `03_curl_headers.png`.
* **2025-10-23 22:16 UTC** — Observed `/upload/` directory indexing showing multiple PHP files. Evidence: `05_upload_index.png`.
* **2025-10-24 11:00 UTC** — Performed an authorized benign upload (text file) via the app upload form to confirm upload functionality. Captured request/response and verified file presence/download (Deliverable 4). Evidence: `06_upload_attempt_response.png`, `07_uploaded_file_verification.png`.
* **2025-10-24 11:50 UTC** — Inspected `LocalSettings.php` and discovered DB configuration and application secrets (DB host, DB name, DB user, DB password, `wgSecretKey`, `wgUpgradeKey`). Public evidence: `08_LocalSettings_redacted.png`. Unredacted version stored in instructor-only appendix.
* **2025-10-24 12:30 UTC** — With TA supervision, obtained read-only DB schema and redacted sample rows for the `user` table. Evidence: `12_db_schema_user.png`, `13_db_sample_users_redacted.png`.
* **2025-10-27 19:48 UTC** — Decoded hex `pw_hex` values from sample rows; found PBKDF2-SHA512 parameters (30,000 iterations, 64-byte key, salt and digest). Evidence: `14_hash_inference.png`.
* **Next steps (pending supervision or TA action):** offline password cracking against the PBKDF2 entries per course rules (Deliverable 9) — planned supervised run and evidence capture.

---

## 4 — Technical findings (detailed)

### A. Active Recon & services (Deliverables 1–3)

* `nmap` identified standard services (HTTP/HTTPS, SSH, possibly MySQL on localhost). (`02_nmap_overview.png`)
* `curl` and browser probes show a live MediaWiki instance; headers revealed `Apache/2.4.6 (CentOS) PHP/7.3.31`. (`03_curl_headers.png`)
* The web application hosts an `/upload/` endpoint. Directory listing is enabled and shows several PHP files (`simple-backdoor.php`, `webshell.php`, `webshellv2.php`) indicating an insecure uploads area. (`05_upload_index.png`)
  **Why interesting:** writable + executable web directory + directory indexing is a high-risk misconfiguration.

### B. Configuration leakage (Deliverable 8)

* `LocalSettings.php` contains:

  * `$wgDBtype = "mysql";`
  * `$wgDBserver = "localhost";`
  * `$wgDBname = "mediawiki";`
  * `$wgDBuser = "root";`
  * `$wgDBpassword = "1Tookie";` *(redacted in public copy)*
  * `$wgSecretKey` and `$wgUpgradeKey` (sensitive tokens).
* **Implications:** The application uses a local MySQL instance; credentials and secrets are stored in a web-reachable configuration file — a serious security control failure. Evidence: `08_LocalSettings_redacted.png`. Unredacted evidence placed in instructor-only appendix.

### C. Remote Read & Proof (Deliverables 4–7)

* Verified ability to upload benign content (Deliverable 4): `07_uploaded_file_verification.png`.
* Obtained `/etc/passwd` output and `user-flag.txt` (Deliverables 5 & 7): `10_etc_passwd_output.png`, `11_user_flag_session.png`. These show that the web/application misconfiguration allowed reading sensitive files (evidence that led to privilege/credential discovery). (All sensitive values redacted in public artifacts.)

### D. Internal data source enumeration (Deliverable 8)

* The `mediawiki` DB schema (TA-provided, read-only) includes a `user` table with fields indicative of stored credential material: `user_name`, `user_email`, `user_password` (the hash field), possibly a `salt` or equivalent. Evidence: `12_db_schema_user.png`, `13_db_sample_users_redacted.png`.
* One sample `pw_hex` column contained a hex-encoded PBKDF2 string; decoding produced a canonical PBKDF2 storage string (algorithm + iterations + salt + digest). Evidence: `14_hash_inference.png`.

### E. Hash analysis (Deliverable 9 prep)

* Decoded example: `:pbkdf2:sha512:30000:64:<salt_base64>:<digest_base64>` (values redacted).

  * **Algorithm:** PBKDF2-SHA512
  * **Iterations:** 30,000
  * **Derived key length:** 64 bytes
  * **Salt & digest:** present (base64).
* **Implication for cracking:** This is an offline-crackable format (algorithm + salt + digest provided), but PBKDF2@30k is deliberately slow; success depends on the candidate wordlist, rules, and compute resources. Instructor hint notes the password begins with a lowercase `p` and is present in `rockyou.txt` — that dramatically narrows the search space.

---

## 5 — Deliverable 9 (password cracking) — approach & ethics

**Approach (high level, non-actionable):**

* Use a standard offline password-recovery tool with `rockyou.txt` as the dictionary, biasing the search to entries starting with `p`, and using the PBKDF2-SHA512 parameters decoded from the sample.
* Capture: tool init (wordlist, hash format), run progress (speed, elapsed), and success evidence (redacted for public; full result in instructor-only appendix).

**Ethical constraints followed:**

* No unauthorised credential testing was performed without TA/instructor supervision.
* Plaintext passwords and unredacted secrets are only in the instructor-only appendix.
* All public submission files are redacted.

**Planned deliverables for cracking evidence (to be added once supervised run completes):**

* `15_crack_init.png` — tool init (wordlist + mode).
* `16_crack_progress.png` — progress/stats.
* `17_crack_success_instructor_only.png` — success screenshot (instructor-only).
* Include runtime, hardware, and total candidates tried.

---

## 6 — Root cause analysis & remediation recommendations

### Root causes

1. **Secrets in web-accessible configuration** — `LocalSettings.php` contains DB password and secret keys in plaintext and was readable.
2. **Uploads in executable webroot with directory listing** — uploads are stored/served from a location where server executes PHP and indexes files.
3. **Use of high-privilege DB account by app** — the app uses the DB `root` account instead of a least-privilege application user.
4. **Insecure operational hygiene** — presence of example webshells/backdoor files indicates weak environment control.

### Concrete remediation (copy/paste into report)

* Move all secrets out of webroot; store them in environment variables or a secrets manager. Restrict `LocalSettings.php` to appropriate file ownership and permissions (e.g., `chmod 640`, owned by root/www-data). Rotate any exposed keys/passwords.
* Disable directory listing for upload directories; place uploads outside the executable webroot and ensure uploaded files are not served as executable code. Serve user-uploaded content via a proxy that enforces content types, or sanitize/convert images on upload.
* Create a least-privilege database account for the application with only required privileges (no `root` use).
* Audit and remove leftover test/backdoor files from webroot and enforce deployment controls (CI checks, code reviews).
* Implement monitoring/alerting for new files in upload directories and for unusual POST behavior.
* Enforce strong password policy and multi-factor authentication for admin accounts; increase PBKDF2 iteration/work factor as appropriate (and consider modern KDFs like Argon2 if feasible).

---

## 7 — Lessons learned & personal reflection

* **What went well:** I followed an evidence-first approach (recording timestamps, session logs, and screenshots) and kept a strict chain-of-custody for sensitive artifacts (public redaction + instructor-only unredacted copies). I learned to map configuration artifacts (`LocalSettings.php`) to DB enumeration targets.
* **What I’d do differently:** I would coordinate earlier with the TA to schedule supervised cracking windows to avoid delays for Deliverable 9. I would also run more focused validation after uploads (check for sanitized filenames, server response body) to capture immediate server-side renaming/sanitization.
* **Security takeaway:** Even with strong password hashing (PBKDF2), poor secrets management (storing DB root password) and insecure upload handling can make compromise significantly easier. Defense-in-depth is necessary.

---

## 8 — Appendix (instructor-only)

* Unredacted `LocalSettings.php` (path: `/var/www/.../LocalSettings.php`) — `LocalSettings_unredacted.png`.
* Unredacted `user` table sample rows (full hashes, salts) — `db_sample_users_unredacted.txt`.
* Full cracking results / plaintext passwords (if cracking is performed) — `crack_success_full.txt`.
* Session transcript (`lab71_session.txt`) showing all commands executed during authorized sessions.

> **Access procedure:** Instructor/TA may request the archive `lab71_unredacted_archive.zip` containing the above artifacts. Public submission redacts these items.

---

## 9 — Action items for instructor / TA (if you need them to run supervised steps)

