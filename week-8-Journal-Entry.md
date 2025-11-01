# Technical Journal — Class Activity 8.2: Reverse Shells

**Author:** Morgan William Rees
**Course:** SEC-335 / SYS-350 — Reverse Shells Lab
**Date:** 2025-10-31
**Scope & Authorization:** All testing described in this journal was performed on instructor-provided lab VMs on an isolated lab network. I obtained written instructor authorization prior to tests and used snapshots to preserve baseline VM states.

---

## 1. Purpose

This lab explores *reverse shells* — how an attacker can cause a target system to initiate an outbound TCP connection to a listener controlled by the tester — and the defensive signals and telemetry generated during such activity. The learning objectives were to:

* Create and receive reverse shell connections using native target tools.
* Capture and analyze network traffic for these sessions with Wireshark/tcpdump.
* Observe host-based protection (Microsoft Defender) behavior on Windows when attempting remote shells.
* Reflect on detection, defense, and safe testing practice.

> Important: I do **not** include any content that would enable misuse outside a properly authorized lab. This journal documents methodology, observations, and analysis only.

---

## 2. Lab environment & baseline

* **Attacker VM (Kali):** `10.0.17.x` — used to host listeners and packet captures. Interface used: confirmed via `ip addr`.
* **Linux target (sec335-rocky):** `10.0.17.200` — Rocky 8.5 server, used for bash / python tests.
* **Web target (pippen):** course webserver containing an uploaded webshell for authorized experiments.
* **Windows target (SEC335-WAN):** Windows VM used to test PowerShell behaviors and Defender responses.
* **Network topology:** isolated host-only / internal lab network; no production machines involved.
* **Snapshots:** created pretest snapshots for all VMs. All changes reverted after the tests.

---

## 3. Methodology — what I did (high level, conceptual)

This section summarizes the actions taken for each deliverable without listing exploit payloads or steps that would facilitate misuse outside the course.

### Deliverable 1 — Bash reverse shell (sec335-rocky)

* Confirmed network interfaces on both Kali and Rocky (`ip addr`, `ip route`).
* Prepared Kali: started a TCP listener on a chosen port and started packet capture on the Kali interface (Wireshark / `tcpdump`) with a capture filter scoped to the chosen port and target host to reduce noise.
* On Rocky: used native utilities (shell features or interpreters already present on the system) to initiate an outbound connection back to the Kali listener. The connection, once established, was used to run basic commands (`whoami`, `id`, `pwd`) to verify shell interactivity and privilege context.
* Captured the TCP stream using Wireshark’s **Follow → TCP Stream** to view the interactive I/O and saved a short PCAP for analysis.

### Deliverable 2 — Pippen reverse via web interface

* Leveraged the authorized (instructor-provided) webshell on the Pippen host to invoke a server-side action that attempted to connect back to the Kali listener. Where the webshell could not directly spawn an interactive shell, I uploaded a small, benign script (authorized by the instructor) or used the web endpoint to invoke available local interpreters to generate outbound traffic.
* Caught the connection on the Kali listener and ran verification commands to record the identity/context of the remote process.
* Documented obstacles such as interpreter availability and webserver user privileges.

### Deliverable 3 — Windows PowerShell reverse (SEC335-WAN)

* Attempted to perform the authorized PowerShell test in `cmd.exe`/PowerShell to observe Defender behavior.
* The initial attempt failed; Defender (or endpoint protection) produced a block and logged the event. I captured:

  * The attempted command and the error visible in the user session.
  * The Defender Protection History entry and/or Event Viewer entry showing detection.
* Obtained written instructor authorization for a controlled test change (policy whitelist or temporary test VM with protections relaxed by the instructor). After instructor action, repeated the test to observe a successful connection — documented the interactive session (whoami/context) and network traces.
* All Defender/endpoint changes were reverted and the system snapshot restored post-test.

### Deliverable 4 — Python/PHP reverse attempts

* From the internet and lab resources (only in the lab context), I identified short, single-file snippets usable when a relevant interpreter exists on the target (python2/3, php). Where allowed, I tested one or two such snippets on the Rocky and other lab Linux targets to demonstrate connectivity and the resulting user context.
* For each successful run I recorded the full text of the command invoked on the target (kept internal to the lab) and the `id`/`whoami` output captured in the Kali listener session.

---

## 4. Network & host telemetry — what I captured and what it showed

### Network traces (Wireshark / tcpdump)

* **Capture filters used:** scoped captures to the test TCP port and host to minimize noise (e.g., `tcp port <PORT> and host <TARGET_IP>`).
* **Key observations from TCP flows:**

  * Standard TCP three-way handshake (SYN, SYN/ACK, ACK) precedes the shell I/O; the shell I/O appears as ASCII payload in subsequent packets.
  * When using interactive shells over raw TCP, prompt characters and newline characters appear in the TCP payloads; the payload contents can be viewed via **Follow TCP Stream**.
  * Timing and packet sizes provide clues about interactive typing vs. bulk data transfers (small packets when typing; larger packets when commands produce significant output).
* **Artifacts saved:** short PCAPs containing only the relevant exchange, plus a text log of the interactive session.

### Host logs (Windows)

* **Defender Protection History:** contained a detection entry for the PowerShell invocation with date/time, detection name, and action. This is the canonical evidence that the endpoint blocked or quarantined the activity.
* **Event Viewer:** Windows Defender/Operational events recorded additional telemetry (Event IDs, process names, and hashes) which are useful for forensic reconstruction.

---

## 5. Findings & analysis

### 5.1 Reverse shells and egress filtering

* Reverse shells take advantage of permissive outbound rules (egress) on many networks. If an organization applies strict egress filtering (only approved ports/IPs), reverse shell connections are much harder to achieve.
* Network-based detection can be effective at spotting suspicious outbound connections to unusual destinations/ports; pairing this with host telemetry greatly increases confidence.

### 5.2 Native tool usage (living off the land)

* Using interpreters and built-in features (shell `/dev/tcp`, Python, PowerShell) makes payloads smaller and removes the need to upload binaries, but it also leaves different fingerprints (e.g., process names and script interpreters that can be monitored).
* On Linux targets without `nc` installed, native approaches (shell built-ins or python) provided a reliable outbound channel.

### 5.3 Host defenses (Windows Defender)

* Defender/EDR consistently detected and blocked the initial PowerShell attempts. The protection not only prevented a working shell but also produced logs that would allow defenders to follow up.
* Attempting to disable or bypass defender protections without explicit authorization is unsafe and unethical. In the lab, instructor-authorized whitelisting or a preconfigured test VM is the correct approach for demonstrating a successful connection.

### 5.4 Logging & forensic readiness

* Combining packet captures, host logs (Antivirus/EDR), and session screenshots provides a strong evidentiary chain: time-synchronized PCAP + host event log + user session screenshot = robust documentation of the test.
* For real operations, ensure time synchronization across systems (NTP) to make correlating events straightforward.

---

## 6. Artifacts produced (if instructor requests)

* Short PCAPs for each successful capture (contains only the test port and host).
* Terminal/log text of interactive commands and outputs (whoami/id).
* Screenshots showing: failed PowerShell attempt (error), Defender Protection History entry, successful listener session (post-authorization), and reversion confirmation.
* Event Viewer export(s) for Windows Defender entries.
* Written authorization email/copy from instructor.

> Note: per instructor policy, artifacts and raw reversible payloads are stored in the course LMS or local secure lab folder and not published externally.

---

## 7. Safety, ethics, and authorization

* All activity was performed strictly on instructor-provided VMs on an isolated lab network.
* I obtained written authorization prior to changing any system security posture.
* I created snapshots before tests and restored snapshots after tests to ensure a clean lab environment.
* I did not deploy or use any techniques on systems outside the authorized lab or on any live/production systems.

---

## 8. Lessons learned & reflections

* **Detection is effective when defense-in-depth is present.** The Windows Defender example illustrated how a host agent can block attempts even when the network would permit the connection.
* **Documentation matters.** The value of a lab like this is not only demonstrating a working reverse shell but showing how an incident would appear to defenders: packet traces, logs, and user session traces together tell the story.
* **Operational constraints are significant.** In many real incidents, attackers focus on persistence and stealth. For blue-teamers, practicing these lab exercises helps sharpen detection rules and response playbooks.
* **Further study:** I plan to explore encrypted C2 channels (e.g., TLS wrapping for shell I/O), behavior-based detection rules for interactive shells (e.g., typed keystroke patterns), and how EDR telemetry can be correlated with network flows to detect covert channels.

---

## 9. Next steps & recommended readings

* Re-run experiments with different egress restrictions in place (e.g., block all outbound except certain ports) to observe detection/failure modes.
* Explore host-based instrumentation (process creation logging, command line auditing) to see which artifacts are most helpful for detection.
* Readings:

  * Defensive writeups and detection guides from reputable sources (course reading list).
  * Vendor documentation for Windows Defender / EDR product telemetry (to understand what is available to defenders).

---

## 10. Appendix — safe operational commands & capture tips (documentation only)

> These are operational commands for monitoring and capture; they do **not** include reverse shell payloads.

* **Confirm interface & IP (Linux):**

  ```
  ip addr
  ip -4 addr
  ip route get <target-ip>
  ```
* **Start a scoped tcpdump on Kali to capture only relevant traffic (replace iface/port/host appropriately):**

  ```
  sudo tcpdump -i <kali-iface> tcp port <PORT> and host <TARGET_IP> -w D3_success_pcap_YYYYMMDD.pcap
  ```
* **Wireshark display hint:** after capture, right-click a TCP packet belonging to the session → **Follow → TCP Stream** to view the ASCII I/O of the interactive shell exchange.
* **Collect Windows Defender evidence:**

  * Windows Security → Virus & threat protection → Protection history (screenshot).
  * Event Viewer → Applications and Services Logs → Microsoft → Windows → Windows Defender → Operational (export or screenshot).
* **Terminal capture on Kali:** copy/paste or save terminal output; for `nc` or similar listeners, save the session transcript to a text file for later inclusion in the journal.

---

## 11. Closing statement

This lab exercise was a valuable, hands-on exploration of reverse shells and the defensive signals they generate. The exercises reinforced the need for both network controls and robust host-based detection, and they emphasized the ethical and procedural obligations required when testing endpoint protections. All testing was performed under instructor authorization and in an isolated lab environment; artifacts are stored in the secure course repository.

---

