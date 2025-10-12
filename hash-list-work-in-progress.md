# Week 5–6 — Password Loot (Authorized Lab Target: bios.shire.local)

> **Sensitive data:** This file will contain plaintext passwords for lab grading. Keep private. If you push to a public repo, mask the `Password` column.

| Username   | Host               | Cracked? | Password     | Hash Type         | Salt                      | Rounds | Hash (truncated)                         | Tool   | Wordlist/Attack                     | Time    | Notes / Evidence (file)                                           | Screenshot |
|------------|--------------------|:--------:|--------------|-------------------|---------------------------|:------:|------------------------------------------|--------|-------------------------------------|---------|-------------------------------------------------------------------|------------|
| galadriel  | bios.shire.local   | No       |              | sha512crypt ($6)  | UNKNOWN (check shadow)    | 1000?  | (see /etc/shadow entry or unshadowed)   | john   | 10k-most-common / custom lists      | UNKNOWN | Shadow format and $6 indicator noted in uploaded lab doc. fileciteturn0file1 | screens/galadriel_john.png |
| gabriel    | bios.shire.local   | No       |              | sha512crypt ($6)  | poPWvLT/CfA/sxS/          | UNKNOWN| lHbu1oMqRV2aM18fkFPbJw25U2.POqhonS...   | unknown| rockyou / seclists recommended      | UNKNOWN | Salt and hashed value from uploaded lab notes. fileciteturn0file1 | screens/gabriel_attempt.png |
| boromir    | bios.shire.local   | No       |              | sha512crypt ($6)  | (copy from /etc/shadow)   | UNKNOWN| (shadow hash)                            | unknown| rockyou / trimmed lists             | UNKNOWN | Add shadow excerpt here and screenshot of `tail -n 3 /etc/shadow` | screens/boromir_attempt.png |
| gandalf    | bios.shire.local   | No       |              | sha512crypt ($6)  | (copy from /etc/shadow)   | UNKNOWN| (shadow hash)                            | python | python-crypt reproduction / john    | UNKNOWN | Example in lab notes references Gandalf/Boromir entries. fileciteturn0file1 | screens/gandalf_python.png |

---

## How to fill the missing fields (quick steps)
1. **Populate `Salt`/`Hash`**: open `TechJournal/week6/etc_shadow.txt` and paste the full shadow line for each username.  
2. **Crack with John (example)**:
   ```bash
   unshadow /etc/passwd /etc/shadow > unshadowed.txt
   john --wordlist=/usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt unshadowed.txt
   john --show unshadowed.txt
   ```
   Save screenshot `screens/<username>_john.png` and then put the plaintext into this `loot.md` Password column *locally* (do not push to public repos).
3. **Crack with Hashcat (example)**:
   - Hash type mapping: `$6$` (SHA-512 crypt) → hashcat `-m 1800`.
   - Example:
     ```bash
     echo '$6$poPWvLT/CfA/sxS$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/' > hash_to_crack.txt
     hashcat -m 1800 hash_to_crack.txt /usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt
     hashcat --show -m 1800 hash_to_crack.txt
     ```
   - Save screenshot `screens/<username>_hashcat.png` and record the cracked password locally.

4. **Record time & details**: when a crack finishes, note `Time` (wallclock) and the `Wordlist/Attack` used.

---

##