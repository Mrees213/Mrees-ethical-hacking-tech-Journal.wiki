

# 🧪 Host Discovery — Technical Notes (Lab 2.1)

**Date:** 2025-09-06
**Platform:** Kali Linux (VM)
**Interface:** `eth0`
**Target subnet:** `10.0.5.0/24`
**Known live (given):** `10.0.5.2`, `.21`, `.22`, `.23`

> All commands below were run in a Bash shell. Where `sudo` is used, files created by tools (e.g., `nmap`) may be owned by root; I adjusted perms when needed with `sudo chown $USER:$USER <file>`.

---

## 1) Single-Host Ping with Wireshark Capture

**Purpose:** Verify connectivity and confirm ICMP request/response on the wire.

**Wireshark:**

* Launched Wireshark → started capture on `eth0`.
* Display filter used:

  ```wireshark
  icmp && ip.addr == 10.0.5.21
  ```

**Command:**

```bash
ping -c 1 10.0.5.21
```

**Expected result:** One ICMP Echo Request from my host → `10.0.5.21`, and one Echo Reply back.

**Artifact:** *Screenshot*: ICMP request/reply visible in Wireshark (request Type 8, reply Type 0).

---

## 2) Ping-Based Sweeper (10.0.5.2–10.0.5.50)

**Goal:** Identify “up” hosts using only `ping`, saving responsive IPs to `sweep.txt`.

**One-liner used:**

```bash
rm -f sweep.txt
for i in {2..50}; do
  ping -c 1 -W 1 10.0.5.$i | grep -q "64 bytes" && echo "10.0.5.$i" >> sweep.txt
done
```

* `-c 1`: send one probe per host
* `-W 1`: 1s timeout to keep scan snappy
* `grep -q "64 bytes"`: matches a successful reply line in `ping` output

**Verification:**

```bash
cat sweep.txt

**Artifact:** *Screenshot*: terminal showing the one-liner and resulting `sweep.txt` contents.



## 3) fping Sweeper (10.0.5.2–10.0.5.50)

**Goal:** Faster ICMP sweeps with concise output.

**Command:**

```bash
fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep2.txt
```

* `-g`: generate the range
* `-a`: show only alive hosts
* `2>/dev/null`: suppresses “unreachable/ICMP” stderr noise

**Verification:**

```bash
cat sweep2.txt
```

**Artifact:** *Screenshot*: `fping` invocation and `sweep2.txt` containing responsive IPs.

---

## 4) Nmap Host Discovery (Single Host .21) + Capture

**Goal:** Use `nmap -sn` (no port scan) to confirm host is up and observe wire behavior vs. `ping/fping`.

**Wireshark:** capture on `eth0`, display filter:

`wireshark
(ip.addr == 10.0.5.21) && (arp || icmp || tcp || udp)
```

**Command:**

```bash
sudo nmap -sn 10.0.5.21
```

**Notes:**

* Ran with `sudo` to enable ARP and low-level probes as intended.
* Observed probes in Wireshark (details in Step 5).

**Artifact:** *Screenshot*: Wireshark showing nmap discovery packets.

---

## 5) Protocol & Port Observations (Comparison)

**Ping/fping:**

* Protocol: **ICMP** Echo Request/Reply.
* No TCP/UDP ports touched. Very simple, often filtered by firewalls.

**Nmap `-sn` (privileged):**

* On same L2 segment, **ARP** requests are common for host discovery.
* Depending on config, may also see **ICMP Echo** probes.
* If non-privileged, nmap may fall back to **TCP SYN** to common ports (e.g., 443) to infer host up (not used here since I ran with `sudo`).

**Takeaway:** nmap’s discovery is more adaptive; it doesn’t rely solely on ICMP. That can yield “up” detections even when ICMP is blocked but ARP/TCP is allowed on the local network.

---

## 6) Nmap Range Host Discovery (10.0.5.2–10.0.5.50)

**Goal:** Use `nmap -sn` over a range and extract only “Up” IPs to `sweep3.txt`.

**Command:**

```bash
sudo nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt
```

* `-oG -` prints “grepable” output to stdout
* `awk '/Up$/{print $2}'` selects only lines ending with “Up” and prints the IP field

**Verification:**

```bash
wc -l sweep3.txt
cat sweep3.txt
```

**Artifact:** *Screenshot*: execution and resulting `sweep3.txt`.

---

## 7) Scripts (Full, with Comments)

### 7.1 `ping_sweeper.sh`

```bash
#!/usr/bin/env bash
# Sweep 10.0.5.2–10.0.5.50 using ping and record alive hosts to sweep.txt

set -euo pipefail
: > sweep.txt   # truncate/create

for i in {2..50}; do
  ip="10.0.5.$i"
  # -c 1 (one probe), -W 1 (1s timeout)
  if ping -c 1 -W 1 "$ip" | grep -q "64 bytes"; then
    echo "$ip" >> sweep.txt
  fi
done

echo "[+] ping_sweeper complete. Results in sweep.txt"
```

**Run & verify:**

```bash
chmod +x ping_sweeper.sh
./ping_sweeper.sh
cat sweep.txt
```

---

### 7.2 `fping_sweeper.sh`

```bash
#!/usr/bin/env bash
# Sweep 10.0.5.2–10.0.5.50 using fping; alive hosts to sweep2.txt

set -euo pipefail
fping -a -g 10.0.5.2 10.0.5.50 2>/dev/null > sweep2.txt
echo "[+] fping_sweeper complete. Results in sweep2.txt"
```

**Run & verify:**

```bash
chmod +x fping_sweeper.sh
./fping_sweeper.sh
cat sweep2.txt
```

---

### 7.3 `nmap_sweeper.sh`

```bash
#!/usr/bin/env bash
# Sweep 10.0.5.2–10.0.5.50 with nmap host discovery; alive hosts to sweep3.txt
# NOTE: Requires sudo for best/expected behavior.

set -euo pipefail
sudo nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' > sweep3.txt
echo "[+] nmap_sweeper complete. Results in sweep3.txt (owned by root if run with sudo)"
```

**Run & verify:**

```bash
chmod +x nmap_sweeper.sh
./nmap_sweeper.sh
sudo chown "$USER:$USER" sweep3.txt  # if needed
cat sweep3.txt
```

---

## 8) File Manifest (Outputs)

* `sweep.txt` — ping-discovered live IPs
* `sweep2.txt` — fping-discovered live IPs
* `sweep3.txt` — nmap-discovered live IPs

---

## 9) Common Pitfalls & Fixes (Quick Notes)

* **Forgot `sudo` with nmap** → fewer/different probes; hosts may appear “down.”
* **Firewall/ICMP filtering** → `ping/fping` miss hosts; `nmap -sn` with ARP/TCP helps.
* **Ownership issues** (root-owned output) → fix with `sudo chown`.
* **Timeouts too long** → scans take forever; used `-W 1` for `ping`.

---

## 10) References (Tool Help)

```bash
man ping
man fping
man nmap
nmap --help
```

*(Nmap host discovery docs referenced in the assignment brief.)*

---

**End of Technical Section for Lab 2.1**

Reflection: The lab was semi-difficult to be fair because there were instcrutions I think I struggle  with which might have been why  I kept outputs but other then that it was pretty strigaht forward to do. 
