# Nmap Wiki — Port Scanning 2 (SEC-335)


> **My lab network**
> - Kali: `10.0.17.KALI`
> - Windows 10 target: `10.0.17.WIN`
> - Interface for captures: `eth0` (not `wg0`)

---

## 0) Quick reference: discovery & scan modes

- `-sn` — **Ping sweep** (host discovery only, no port scan). On local LAN, Nmap uses **ARP pings** to find hosts even if ICMP is blocked.
- `-Pn` — **No host discovery** (assume target is up). Useful when all probes are filtered, or when you’re sure the host is up.
- `-sS` — **SYN (half‑open) scan**. Faster/stealthier; needs root.
- `-sT` — **TCP connect()** scan. Use when not root.
- `-sU` — **UDP** scan (slower; often needs `--top-ports`).
- `-p <ports>` — Port selection: single (`3389`), list (`135,139,445`), range (`1-6000`).
- `--top-ports <N>` — Scan N most common ports.
- `-T4` — Speed up scans (reasonable lab default).
- `-v`, `-vv` — Increase verbosity.
- `-oN file.txt` — Save normal output. Also: `-oA basename` (all formats).

**Service/OS/scripts**
- `-sV` — **Version detection** (banner/handshake probes).
- `-O` — **OS detection** (TCP/IP fingerprinting).
- `-sC` — **Default scripts** (equivalent to `--script default`).
- `-A` — Aggressive: **`-O -sV -sC` + traceroute**.

---

## 1) ICMP vs ARP; proving “host up” without ICMP

Windows 10 blocks inbound ICMP echo by default on many profiles.

**Wireshark capture filter** (to see ARP *and* traffic to the host):
```
arp or host 10.0.17.WIN
```

**Steps**
1) Find Windows IP: `ipconfig` → `10.0.17.WIN`  
2) From Kali, ping Windows → **fails**:
```
ping -c 2 10.0.17.WIN
```
3) From Windows, ping Kali → **works**:
```
ping 10.0.17.KALI
```
4) With Wireshark running on `eth0` (capture filter above), run an Nmap probe to a random port:
```
nmap -p 9999 10.0.17.WIN
```
**What you’ll see**: An **ARP who‑has** asking for `10.0.17.WIN`. Nmap will mark the host **up** based on ARP, while `9999/tcp` shows **filtered**.

---

## 2) Enable RDP and test

### Enable RDP (any one of the following)

**GUI**: *Settings → System → Remote Desktop → Enable Remote Desktop* (allow the firewall prompt). Ensure the **Network profile** is **Private**.

**PowerShell (Admin):**
```powershell
# Allow RDP connections
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name 'fDenyTSConnections' -Value 0
# Enforce NLA (recommended)
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' -Name 'UserAuthentication' -Value 1
# Open firewall for RDP
Enable-NetFirewallRule -DisplayGroup 'Remote Desktop'
```

### Scan RDP from Kali
```
sudo nmap -p 3389 10.0.17.WIN -T4 -oN rdp-basic.txt
```
**Expected**: `3389/tcp open ms-wbt-server`

### Connect from Kali (two options)
**xfreerdp** (CLI):
```
sudo apt update && sudo apt install -y freerdp2-x11
xfreerdp /v:10.0.17.WIN /u:Administrator /p:'YourPassword' /cert:ignore /dynamic-resolution
```
**Remmina** (GUI):
```
sudo apt install -y remmina remmina-plugin-rdp
remmina
```
Create a new RDP profile → Server `10.0.17.WIN`.

---

## 3) Version, OS, scripts

**Version detection (RDP):**
```
sudo nmap -sV -p 3389 10.0.17.WIN -T4 -oN rdp-sV.txt
```
Look for strings like `Microsoft Terminal Services` / RDP protocols.

**Aggressive scan (RDP):**
```
sudo nmap -A -p 3389 10.0.17.WIN -T4 -oN rdp-A.txt
```
This runs OS detection, default scripts (e.g., `rdp-ntlm-info`), and traceroute. OS guesses may be **inexact**—note that in your write‑up.

---

## 4) Wider scan (1–6000)

**Initial sweep:**
```
sudo nmap -sS -p 1-6000 10.0.17.WIN -T4 -oN ports-1-6000-initial.txt
```
Record open/filtered ports **before** enabling File & Printer Sharing.

---

## 5) File & Printer Sharing (SMB/NetBIOS)

Enable File & Printer Sharing and make sure the network is **Private**.

**GUI**: *Control Panel → Network and Sharing Center → Advanced sharing settings → turn on Network discovery + File and printer sharing.*

**PowerShell (Admin):**
```powershell
# Enable Windows File and Printer Sharing firewall group
Set-NetFirewallRule -DisplayGroup 'File and Printer Sharing' -Enabled True
# Optional: ensure SMBv1 is disabled (modern Windows uses SMBv2/3)
Disable-WindowsOptionalFeature -Online -FeatureName SMB1Protocol -NoRestart | Out-Null
```

**Rescan ports 1–6000:**
```
sudo nmap -sS -p 1-6000 10.0.17.WIN -T4 -oN ports-1-6000-after-fps.txt
```
**Expected “new” open ports** (typical):  
- `135/tcp` — **msrpc** (RPC endpoint mapper)  
- `139/tcp` — **netbios-ssn** (if NetBIOS over TCP/IP is enabled)  
- `445/tcp` — **microsoft-ds** (SMB)

(Your baseline may already show `135`; document deltas.)

**Version scan on just the new ports:**
```
sudo nmap -sV -p 135,139,445 10.0.17.WIN -T4 -oN smb-sV.txt
```

**Aggressive scan on just the new ports:**
```
sudo nmap -A -p 135,139,445 10.0.17.WIN -T4 -oN smb-A.txt
```
Look for `smb-os-discovery`, `smb2-security-mode`, `nbstat`, and msrpc details.

---

## 6) Wireshark tips (for screenshots)

- **Interface**: `eth0` (not `wg0`)
- **Capture filter**: `arp or host 10.0.17.WIN`
- **Display filters**:
  - `arp` (to show ARP who‑has / is‑at)
  - `tcp.port == 3389` (RDP)
  - `tcp.port in {135,139,445}` (SMB/NetBIOS/RPC)

Screenshot: include the filter bar and a few relevant frames with packet details pane expanded.

---

## 7) Common pitfalls to mention

- ICMP blocked by Windows firewall ≠ host is down. On a LAN, **ARP** still reveals live hosts.
- `filtered` does **not** mean open; it means “no response / can’t determine.”
- OS detection (`-O` / `-A`) is **heuristic**—treat as estimates.
- Use `-sS` with `sudo` for faster results; otherwise `-sT` is used.
- Set the Windows **network profile to Private** so the firewall permits RDP/SMB rules.

---

## 8) commands 

```
# D1 – show filtered tcp/9999 + ARP discovery
nmap -p 9999 10.0.17.WIN

# D2 – RDP open
sudo nmap -p 3389 10.0.17.WIN -T4

# D3 – xfreerdp (or use Remmina GUI)
xfreerdp /v:10.0.17.WIN /u:Administrator /p:'YourPassword' /cert:ignore /dynamic-resolution

# D4 – Version on RDP
sudo nmap -sV -p 3389 10.0.17.WIN -T4

# D5 – Aggressive on RDP
sudo nmap -A -p 3389 10.0.17.WIN -T4

# D6 – Ports 1–6000 (baseline)
sudo nmap -sS -p 1-6000 10.0.17.WIN -T4

# D7 – After enabling File & Printer Sharing
sudo nmap -sS -p 1-6000 10.0.17.WIN -T4

# D8 – Version only on new ports
sudo nmap -sV -p 135,139,445 10.0.17.WIN -T4

# D9 – Aggressive only on new ports
sudo nmap -A -p 135,139,445 10.0.17.WIN -T4
```

---

## 9) References to cite 
- Nmap Reference Guide (nmap.org/book/man.html)
- Fyodor, *Nmap Network Scanning* (nmap.org/book)
- Microsoft Docs: “Enable Remote Desktop” and Windows Defender Firewall groups


Reflection: This was very diffcult because I had some issue with tryign to figure out if xfreedpt was downlad and what version it was and I had navitage the remote desktop features and gettting the RDPconnection to work which was very frustating and too 2 hours. So needless to say this was very difcult to say poltiely. 