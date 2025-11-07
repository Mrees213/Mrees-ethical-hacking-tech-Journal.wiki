
---

### **Tech Journal Entry – Linux Permission Vulnerabilities (Deliverable 8)**

**Topic:** SUID and World-Writable File Hunting Techniques
**Course:** SEC-335 – Ethical Hacking & Penetration Testing
**Date:** 11/7/2025
**System Used:** Kali Linux (attacker), Rocky Linux 10.0.17.200 (target)

---

#### **Objective**

The goal of this exercise was to identify, analyze, and document permission-related vulnerabilities on Linux systems, focusing on **SUID** (Set User ID) programs and **world-writable** files. Both can be exploited for privilege escalation or unauthorized system modification if misconfigured.

---

#### **SUID File Hunting**

**Purpose:**
SUID (Set User ID) bits allow a program to run with the file owner’s privileges. When the owner is root, the binary executes with root permissions—potentially dangerous if the binary is misconfigured or exploitable.

**Technique Used:**
To locate all SUID programs across the system, I used the following command as a normal user to avoid privilege escalation bias:

```bash
find / -path /proc -prune -o -path /sys -prune -o \
-type f -perm -4000 -ls 2>/dev/null
```

To refine the search for the hidden file on the Rocky target (Deliverable 5), I filtered by files starting with the letter **‘b’**:

```bash
find / -path /proc -prune -o -path /sys -prune -o \
-type f -perm -4000 -name 'b*' -printf '%u %g %m %p\n' 2>/dev/null
```

This output displayed each file’s **owner**, **group**, **permissions (octal)**, and **path**.
The SUID binary was easily identifiable—its permissions began with a **4** in octal (e.g., 4755) and the filename started with **b**, as required.

---

#### **World-Writable File Hunting**

**Purpose:**
World-writable files (permission bit `2` for “others”) can be modified by any user, making them high-risk if located in sensitive directories such as `/etc` or `/usr/bin`.

**Technique Used:**

To find all world-writable files while excluding noisy system directories:

```bash
find / -path /proc -prune -o -path /sys -prune -o \
-type f -perm -0002 -ls 2>/dev/null
```

For the Rocky challenge (Deliverable 7), I searched specifically for files beginning with **‘s’**:

```bash
find / -path /proc -prune -o -path /sys -prune -o \
-type f -perm -0002 -name 's*' -printf '%u %g %m %p\n' 2>/dev/null
```

This efficiently revealed any file with public write permissions. The results confirmed one such world-writable file present on the target system.

---

#### **Analysis**

* **SUID Programs:** Legitimate ones (e.g., `/usr/bin/passwd`, `sudo`) are necessary for normal system function, but custom or misplaced SUID binaries can allow attackers to execute code as root.
* **World-Writable Files:** If found in configuration or service directories, these could be modified to insert malicious commands or scripts executed with higher privileges.
* Both search methods (`find … -perm`) are essential for privilege-escalation enumeration during penetration testing or system hardening.

---

#### **Conclusion**

Through this lab I verified how permission misconfigurations directly influence system security.
The **SUID** scan identified privileged binaries that warrant review, and the **world-writable** search confirmed potential weak points. Regular auditing with `find` and permission reviews should be part of every Linux security checklist.

**Commands mastered:**

* `find / -type f -perm -4000` – SUID search
* `find / -type f -perm -0002` – world-writable search
* `stat -c "%A %a %n"` – display file permissions in octal
* `ls -l` – confirm SUID (`s`) and write (`w`) bits visually

---



