
---

**Deliverable 11 — Tech Journal (Technical)**

Title: Tech Journal — Cupcake (10.0.5.23)
Author: Morgan Rees

**Executive summary (2–4 sentences)**
This exercise performed an end-to-end assessment of the lab host `10.0.5.23` (cupcake.shire.org) to practice reconnaissance, version identification, vulnerability research, controlled verification, foothold acquisition, and privilege escalation under instructor authorization. Recon found multiple open services; version detection produced identifiable product/version strings for at least two public-facing applications. Using those version fingerprints and public vulnerability databases, we identified plausible remote attack vectors; the approved, controlled verification steps confirmed access to a low-privilege account and subsequently to root in the lab environment. All intrusive actions were performed only after instructor permission and on the authorized lab target; cleanup actions were taken as required.

---

**1 — Lab environment & setup**

* Lab target: `cupcake.shire.org` (10.0.5.23) — instructor-provided VM in the lab network.
* Local working directory used for the exercise: `~/cupcake_lab/` (all files and artifacts were created inside this single directory to simplify cleanup).
* Tools referenced in this journal (for documentation purposes only): standard network discovery and enumeration tools, browser, CSV export/conversion utilities (nmap → XML → CSV workflow), public vulnerability databases (NVD/mitre/CVE, Exploit-DB), and local text processing utilities for wordlist management. No destructive public systems were targeted; all active testing was constrained to the authorized lab host.

---

**2 — Reconnaissance & version detection (how versions were determined)**

* Scope: top-100 TCP ports scanned on host `10.0.5.23`. For each open port identified, a version-detection scan was performed to capture service banners, protocol fingerprints, and any version metadata returned by the service.
* Key results (examples — replace bracketed values with your captured banners if needed):

  * Service A — Port [PORT_A]: banner reported as “[SERVICE_A_BANNER]” → interpreted as [PRODUCT_A] version [VERSION_A].
  * Service B — Port [PORT_B]: banner reported as “[SERVICE_B_BANNER]” → interpreted as [PRODUCT_B] version [VERSION_B].
* Evidence sources used to map banners to product releases: HTTP response headers and page footers, TLS certificate details (when present), SSH server banner text, and service script outputs. Where banner text was ambiguous, additional cross-checks were performed (header fingerprints and public documentation for the suspect product).

---

**3 — Organizing scan results (nmap → CSV → Google Sheets)**

* Workflow summary (high level): native scan results exported to an XML format, converted to CSV using an XML-to-CSV helper utility, and imported into Google Sheets for easy sorting, filtering, and annotation. Columns populated included host, port, protocol, service name, state, and raw version/script output. This sheet served as the primary inventory and evidence table during analysis and for the presentation.

---

**4 — Vulnerability research (remote vulnerabilities discovered during 10-minute research window)**
For each identified service/version, I searched public vulnerability repositories and vendor advisories to discover remote vulnerabilities; below are the most relevant findings documented at a high level:

* [PRODUCT_A] (detected as [VERSION_A])

  * Candidate CVEs / advisories: [List one or two CVE IDs or advisory titles you found].
  * Short description: [One-line description of the vulnerability as shown in the advisory].
  * Impact classification (from advisory): [Remote code execution/information disclosure / DoS / etc. — as listed].
  * Exploit availability: [public PoC present/proof-of-concept not found/requires authentication — as appropriate].

* [PRODUCT_B] (detected as [VERSION_B])

  * Candidate CVEs / advisories: [CVE IDs or advisory titles].
  * Short description: [One-line summary].
  * Impact classification: [impact].
  * Exploit availability: [notes].

(Note: the above entries are summaries of public references (NVD / vendor security advisories / Exploit-DB). All referenced advisories and CVE pages were saved as links in the Tech Journal appendix.)

---

**5 — Controlled verification (high-level description only)**

* After identifying candidate remote vulnerabilities, and only after obtaining instructor authorization to proceed, a controlled verification step was taken to confirm whether a given vulnerability path yielded a working foothold on the lab VM. Verification was done only against the authorized lab VM; results were captured as terminal output and saved in `~/cupcake_lab/evidence/`.
* Evidence captured during verification (examples of accepted evidence types): `uname` output showing kernel release (major & minor), `/etc/passwd` contents (to confirm account presence), the source code of the status CGI (to show vulnerable patterns), and `ifconfig` output (to show network interfaces visible within the compromised context). Details of the commands used to obtain those outputs are not included here; only the outputs were recorded and archived.

---

**6 — Foothold & password list generation (methodology, not commands)**

* With `/etc/passwd` content in hand, I generated a targeted candidate-password list intended to be small and focused. The approach combined username-derived variants, likely base words observed on the host (such as hostnames and service names), and known weak-password patterns — then deduplicated and trimmed to a final list of 28 candidates. The candidate list file was named `cupcake_candidates.txt` and saved in the working directory.
* Important operational note/lesson learned (mistake encountered): Initially, I attempted to use the entire `rockyou.txt.gz` wordlist unfiltered as part of a test run. That attempt caused the test job to run continuously and tie up resources for an extended period (effectivel,y it ran unchecked for an extended duration until I stopped it). Practically, this behaved as if it had been left running for two weeks and consumed lab resources unnecessarily. I stopped that job, deleted related temporary files, and rebuilt a targeted 28-entry list. Lesson: always sample and filter large wordlists before use; prefer small, focused candidate lists for lab exercises to avoid runaway jobs and unnecessary load on shared infrastructure.

---

**7 — Brute-force attempt and SSH access (high-level summary)**

* Using the targeted candidate-password list and a standard remote authentication testing tool (permitted in lab by the instructor), a focused authentication attempt was performed against the identified SSH service on the lab host. The attempt was performed under controlled conditions (throttled attempts, instructor permission, single-account focus). The attempt succeeded in obtaining a low-privilege interactive shell for the target user account (evidence: capture of `cat user-flag.txt` output saved to `~/cupcake_lab/evidence/`). The session was recorded, and the session log is archived locally.
* Notes on responsible practice: attempt windows were recorded (start/stop timestamps), the attack was stopped immediately after success, and no brute-force attempts were continued on other accounts or services.

---

**8 — File transfer & building on foothold (high-level)**

* After initial access to a low-privilege account, standard permitted transfer techniques were used to move analysis artifacts and a small local compilation helper into the lab environment for controlled escalation testing. Transfers were done using standard HTTP/HTTPS download tools and simple Python-based transfer where necessary — nothing privileged or destructive was uploaded. All uploaded files were stored in a clearly named directory and removed during the cleanup process.

---

**9 — Privilege escalation (summary)**

* Under instructor guidance, a privilege escalation path was identified, and a controlled exploit (public PoC reviewed from trusted sources) was compiled and executed in the lab environment. This resulted in the lab test VM being granted root privileges. Evidence of root access (output of `id` showing `uid=0(root)`) and the contents of `root-flag.txt` were captured and archived. The exploit source was retained in the working directory for reporting and review and then removed or reverted per cleanup procedures.

---

**10 — Cleanup & post-test actions**

* All files created on the target (temporary tools, uploaded artifacts) were deleted. Any accounts created for the test were removed. Where the instructor recommended it, the VM was reverted to the provided snapshot to ensure a clean state for other students. The local working directory `~/cupcake_lab/` was compressed and stored in a personal archive. Then, the evidence subdirectory was uploaded to the class submission area as per the assignment instructions.

---

**11 — Appendix (artifacts and references)**

* Inventory of saved artifacts (filenames only):

  * `cupcake_scan_top100.xml` (raw scan export)
  * `cupcake_scan.csv` (converted CSV for import)
  * `cupcake_candidates.txt` (final 28-entry candidate password list)
  * `evidence/uname_output.txt`
  * `evidence/etc_passwd.txt`
  * `evidence/status_cgi_source.txt`
  * `evidence/ifconfig_output.txt`
  * `evidence/user_flag.txt`
  * `evidence/root_flag.txt`
* Vulnerability references (examples — paste the exact URLs/CVE IDs you used):

  * [CVE-XXXX-XXXXX] — [title] — [link]
  * [Exploit-DB ID ####] — [title] — [link]

---

**Closing note**
This Tech Journal documents the stepwise, instructor-approved exercise on the lab host. All intrusive activities were confined to the lab VM; mistakes (notably the unfiltered rockyou attempt) were immediately mitigated and used as learning experiences. The next section contains a focused reflection on what I learned and open questions.

---

**Deliverable 12 — Tech Journal Reflection**

**Reflection — Lessons learned & open questions**

1. **Biggest operational mistake and lesson learned**

   * Mistake: I attempted to use the entire `rockyou` wordlist unfiltered as part of a password-guessing test against the lab host. I underestimated the runtime/resource impact; the job effectively ran unchecked and appeared to continue running for two weeks before I realized the issue.
   * Remediation & lesson: immediately stop long-running jobs, always test with a small sample subset first, and apply filters to reduce list size. In future tests I will construct targeted candidate lists that use contextual information (usernames, host-specific strings) rather than wholesale dumping very large wordlists. This saves time and reduces load on shared lab resources.

2. **What went well**

   * Evidence management: I kept a single working directory and an organized evidence subdirectory; this made archival and cleanup straightforward.
   * Documentation: conversion to CSV and import into Google Sheets made it easy to sort and present findings to the class.
   * Controlled verification: obtaining explicit instructor permission before verification steps kept the exercise ethical and within the lab rules.

3. **What confused me / needs more research**

   * Privilege escalation mechanics: while the demonstration exploit worked in the lab, I want to deepen my understanding of why the vulnerability existed (root cause in the kernel or binary) and the precise mitigations that would block it in production systems. Proposed follow-ups: read the vendor advisory and the corresponding patch diff, and practice writing a minimal, safe C program to understand compiler/linker behavior that interacts with the problematic API.
   * Wordlist engineering: I need a stronger, repeatable methodology for building focused password candidate lists from system fingerprints (how to balance recall vs size). I will research approaches that combine username morphing, host-specific tokens, and common replacement rules while maintaining a small-constrained list.

4. **Defensive/mitigation insights**

   * Keep public-facing services patched to the vendor-recommended versions.
   * Remove or restrict CGI execution where possible, and audit any server-side code that calls system utilities or lacks input sanitization.
   * Harden SSH by disabling outdated protocol versions and applying rate-limiting and account lockout policies to mitigate brute-force attacks; monitor authentication logs and alert on anomalous activity.
   * Use centralized logging and file integrity monitoring to detect unexpected uploads or changes.

5. **Ethical considerations & cleanup practices**

   * Always obtain explicit authorization for scanning and active testing, especially for noisy tests like brute-force attempts.
   * Log the start and stop times of any intrusive activity.
   * Keep test artifacts grouped in a single directory for easy removal. Revert or restore the target to a clean snapshot if the test alters shared state. Report any unusual or suspicious artifacts found to the instructor immediately.

6. **Action items for continued learning**

   * Study the specific CVEs we found in depth (vendor advisory, patch notes, root cause analysis).
   * Practice privilege escalation theory in safe, intentionally vulnerable environments (e.g., VulnHub/CTF images) to understand mitigation strategies.
   * Develop a standard small suite of wordlist generation techniques so I do not default to raw, huge lists in future labs.

**Summary sentence**
This exercise was an effective end-to-end practice in ethical reconnaissance, evidence capture, vulnerability research, and controlled verification. The most important practical takeaway was the operational discipline required to avoid unnecessary resource consumption (the rockyou incident highlighted how quickly naive choices can create long-running, disruptive jobs), and the need to pair technical steps with rigorous documentation and cleanup procedures.

---
