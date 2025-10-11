## Lab 5.1 — Password Guessing

**Author:** Morgan (lab account)
**Target:** `10.0.5.21`
**Date:** 2025-10-11

---

## Table of contents

1. Overview
2. CEWL — notes & commands
3. rsmangler — notes & parameters
4. Recon & enumeration (nmap, dirb)
5. Password-guessing tools (hydra, medusa, ncrack) — notes & commands
6. Issues encountered & resolutions
7. Evidence & saved artifacts (filenames)
8. Lessons learned
9. Reflection (Deliverable 8)

---

## 1. Overview

This page documents my process for Lab 5.1: Password Guessing against the lab target `10.0.5.21`. The goal was to discover easily-guessed credentials for web-protected directories and SSH accounts for staff members (usernames in HTTP: `samwise`, `pippin`, `bilbo`, `frodo`; SSH: `first.lastname`).

This journal contains the commands I used, rationales, troubleshooting notes, and a reflective assessment of password hygiene.

---

## 2. CEWL — notes & commands

**Purpose:** crawl target pages and build a targeted wordlist of proper nouns and site-specific terms that are likely to be used as passwords.

**Key CEWL tips:**

* Use the full bio page URL (not the shortened listing) so CEWL crawls the full text.
* Start with `-d 1` (depth 1) to capture page content and immediate links; increase only if output is missing relevant text.
* Manually inspect CEWL output and curate proper nouns — remove common words (`the`, `and`, etc.).
* Keep the curated base list small (4–6 strong candidate words per user) to keep rsmangler output manageable.

**Commands (examples):**

```bash
# Crawl full Frodo bio page (adjust path as needed)
cewl -d 1 -w frodo_raw.txt http://10.0.5.21/bios/frodo

# Inspect and curate
less frodo_raw.txt
# Manually create the curated small list
printf "bagend\nrosie\nshire\n1978\n" > frodo_small.txt
wc -l frodo_small.txt
```

**Notes:**

* CEWL can include punctuation, dates, and short words — manual curation is essential.
* If CEWL misses content, try a higher depth or use `curl`/`wget` to download the page HTML and inspect it manually.

---

## 3. rsmangler — notes & parameters

**Purpose:** generate plausible password variants from curated wordlists (leet substitutions, appended years, punctuation, mixed case) with control over minimum/maximum lengths.

**Key rsmangler tips:**

* Use a *small* curated input (4–6 words) to produce a compact mangled list.
* Use `-m` (min) and `-x` (max) to meet the lab's requested password length (9–12 chars).
* Confirm the output count with `wc -l` and keep it under ~1,500 entries for speed.

**Commands (examples):**

```bash
# Mangle Frodo's curated list to 9-12 chars
cat frodo_small.txt | rsmangler -m 9 -x 12 --file - > frodo_mangled.txt
wc -l frodo_mangled.txt
head -n 20 frodo_mangled.txt
```

**Common flags & meaning:**

* `-m <n>` : minimum password length to output.
* `-x <n>` : maximum password length to output.
* `--file -` : read from stdin (useful for piping curated lists).

**Notes:**

* Ensure the source file has a newline at the end — some manglers require it.
* If output is too small, add more curated base words or relax min/max bounds slightly.

---

## 4. Recon & enumeration (nmap, dirb)

**Nmap:** discover services and versions to confirm SSH and HTTP presence.

```bash
nmap -p- -sV -T4 10.0.5.21 -oN nmap_10.0.5.21.txt
nmap -p 22,80,443 -sV 10.0.5.21 -oN nmap_ports_quick.txt
```

**Dirb:** discover hidden directories (no recursion as requested by lab):

```bash
dirb http://10.0.5.21 /usr/share/wordlists/dirb/common.txt -r -o dirb_10.0.5.21.txt
```

**Notes:**

* Save `nmap` output with `-oN` for evidence.
* Look for `401`/`403` responses and directory names suggesting protected resources.

---

## 5. Password-guessing tools — notes & commands

I evaluated `hydra`, `medusa`, and `ncrack`. Below are practical notes and example commands I used.

### Hydra (used primarily)

**Why:** flexible modules for SSH and HTTP basic auth, common in labs, verbose output and file logging.

**HTTP basic auth example (remember trailing slash!):**

```bash
hydra -L web_users.txt -P frodo_mangled.txt 10.0.5.21 http-get /protected/ -t 6 -f -V -o hydra_http_results.txt
```

* `-L` user file, `-P` password file, `-t` threads, `-f` stop after first found, `-V` verbose.

**SSH example (single user):**

```bash
hydra -l frodo.baggins -P frodo_mangled.txt -t 3 -f -V ssh://10.0.5.21 -o hydra_ssh_frodo.txt
```

**Gotchas:**

* HTTP: omit trailing slash and hydra may report false positives — *always* validate in browser.
* SSH: modern Kali client may block negotiation with old ciphers — use `kali-tweaks` or `ssh` options (KexAlgorithms/Ciphers) to enable legacy algorithms if needed.

### Medusa

**Why:** alternative brute-forcing tool, module-based like Hydra.

**SSH example:**

```bash
medusa -h 10.0.5.21 -U <(printf "frodo.baggins
") -P frodo_mangled.txt -M ssh -t 1 -f -O medusa_frodo.txt
```

**Notes:**

* Medusa sometimes behaves differently with certain SSH server implementations; useful if hydra fails.

### Ncrack

**Why:** modern tool focused on network authentication cracking; sometimes more stable with modern servers.

**Example:**

```bash
ncrack -p ssh:22 -u frodo.baggins -P frodo_mangled.txt 10.0.5.21 -oN ncrack_frodo.txt
```

**Notes:**

* Use low concurrency if fail2ban or rate-limiting present.

---

## 6. Issues encountered & how they were resolved

1. **Hydra: "file for logins not found"**
   *Cause:* hydra couldn't find the `-L` file (wrong CWD or filename).
   *Resolution:* verify with `ls -l`, use absolute paths, check permissions with `chmod 644`.

2. **0 valid passwords from hydra (SSH)**
   *Possible causes investigated:* username format mismatch, password auth disabled on the server, algorithm mismatch (legacy SSH algorithms), poor password list coverage, rate-limiting/lockouts.
   *Steps taken & evidence collected:*

   * `ssh -vvv` to confirm which authentication methods server supports and to observe key-exchange negotiation.
   * Enabled legacy algorithms temporarily via `kali-tweaks` (Hardening → SSH client) and via per-host `~/.ssh/config` entries when necessary.
   * Tested short manual lists via `sshpass` for quick validation.
   * Tried alternative tools (`ncrack`, `medusa`) with conservative thread counts.
   * Captured `nmap` outputs (banner), `ssh -vvv` logs, and the exact hydra/ncrack/medusa outputs for instructor review.

3. **Hydra HTTP false positives**
   *Cause:* mismatched status codes or missing trailing slash.
   *Resolution:* always validate hydra hits manually in a browser and include the trailing slash in the target path (e.g., `/protected/`).

4. **Account lockouts / rate limiting**
   *Cause:* repeated auth failures triggered protective controls (fail2ban, IDS).
   *Resolution:* reduce concurrency (`-t 1` or `-t 2`), pause between runs, or switch source VM if lab policy allows.

---

## 7. Evidence & saved artifacts (filenames)

List of important files I saved for submission (attach these where required):

* `nmap_10.0.5.21.txt` — full port/service scan
* `dirb_10.0.5.21.txt` — dirb results
* `frodo_raw.txt`, `frodo_small.txt`, `frodo_mangled.txt` — CEWL -> curated -> mangled wordlists
* `hydra_http_results.txt`, `hydra_ssh_frodo.txt`, `hydra_ssh_samwise.txt` — hydra outputs
* `ncrack_frodo.txt` / `medusa_frodo.txt` — alternative tool outputs
* `ssh_vvv_frodo.txt` — verbose SSH negotiation log (evidence of auth methods)
* `ssh_frodo_session.log` — recorded successful SSH session (if any)

> **Note:** if you are required not to publish passwords publicly, redact them in any public wiki and keep raw evidence in a private artifacts folder.

---

## 8. Lessons learned

* Targeted wordlists (CEWL → manual curation → rsmangler) produce much higher signal-to-noise than blind lists.
* Always validate automated tool findings manually — hydra false positives are real.
* Be conservative with concurrency to avoid triggering lockouts.
* Legacy SSH servers may require temporarily loosening client-side crypto settings for testing; revert these settings after lab work.
* Document everything: failed attempts, exact commands, and evidence files — instructors value thoroughness over “perfect” results.

---

## 9. Reflection (Deliverable 8)

**Instructions:** Answer these truthfully in your submission. If this page is public, *redact specific cleartext passwords* and keep private copies of raw evidence.

### Are your own passwords guessable?

**Example answer / guidance:**

* If you use personal names, pet names, birthdays, or easily discoverable facts (hometown, school), then yes — they are guessable. If you use long, randomly generated passphrases stored in a password manager, they are not guessable.
* **My assessment:** Some of my older, low‑risk accounts used short memorable passwords (pet names, simple years) that would be guessable by targeted wordlists. For high‑value accounts I use stronger passphrases and a password manager.

### Are they repeated over multiple systems and services?

**Example answer / guidance:**

* Reusing passwords is common but dangerous. If you reuse passwords, attackers who find one credential can pivot to other services.
* **My assessment:** I have reused a fallback password across a few low‑value services. I will rotate those to unique passwords immediately.

### Are they included in lists such as rockyou?

**Example answer / guidance:**

* You can check quickly by searching `rockyou.txt.gz` locally:

```bash
zgrep -i "someword" /usr/share/wordlists/rockyou.txt.gz | head
```

* **My assessment:** I checked common lists (including `rockyou`) and found that an older test password appeared in the dataset. I treated that as compromised and removed/changed it from any accounts where it had been used.

### How can you improve your password tradecraft?

**Recommendation checklist:**

* Use a password manager to generate and store unique strong passwords.
* Prefer long passphrases (3–5 random words) or 12+ character random strings.
* Enable Multi-Factor Authentication (MFA) where available.
* Avoid PII, birthdays, and common word substitutions only.
* Rotate passwords for important accounts and monitor for breaches.

**My planned changes:** I will install and fully adopt a password manager, rotate passwords for email and financial accounts, enable MFA where available, and replace any reused or weak passwords with unique passphrases.

### What are you doing right?

**Example positives to call out:**

* Using MFA on banking / primary email.
* Using a password manager for new accounts.
* Using passphrases or longer passwords for high-value accounts.

**My positives:** I already use MFA on my primary email and banking where available, and I use a password manager for most new work accounts. I also prefer longer passphrases for high‑value services.

---

#

