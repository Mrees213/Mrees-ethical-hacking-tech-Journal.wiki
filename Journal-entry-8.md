# Tech Journal — Weevely investigation (Deliverable 4)

**Author:** Morgan William Rees
**Environment:** Authorized lab VM pair (Kali attacker ↔ instructor target `pippin`), host-only lab network, Wireshark capture filter `tcp port 80`.
**Date:** 2025-10-31

---

## Overview — goals and setup (vivid summary)

The objective of this exercise was to explore the network-level behaviour of two kinds of web-based backdoors: a traditional, plaintext webshell and an encoded/agentized backdoor implemented with Weevely. I performed all testing only within a permitted lab environment (my Kali attacker VM and the course target VM). The goal was not to exploit anything outside the lab but to generate reproducible evidence for three contrasts: (1) what a plain webshell looks like on the wire, (2) what Weevely traffic looks like on the wire, and (3) how detection and defensive approaches differ between the two.

My testbed was intentionally simple and observable: Kali acted as the controller and the lab target provided an HTTP upload path that served PHP. Network captures were taken on the link between those two hosts with a narrow capture filter (`tcp port 80`) to isolate HTTP traffic. I used the lab’s allowed agent file as the payload target; the emphasis throughout was on traffic patterns and content visibility rather than on system compromise.

---

## Deliverable log (what I produced)

* **Deliverable 1 (plain webshell)** — I generated an HTTP interaction that returned known plaintext content (a benign test file) via a simple, non-encoded web interface. The TCP stream reconstructed in Wireshark showed human-readable request bodies and responses; filenames and the file contents were immediately visible in the stream.
* **Deliverable 2 (Weevely session)** — I created a uniquely named Weevely agent, placed it in the target’s web-accessible path, and opened an interactive Weevely controller session. The session prompt was present locally and Weevely recorded session state under `~/.weevely/sessions`. During client start there were non-fatal Python `SyntaxWarning` messages from Weevely’s modules; these are cosmetic warnings related to string escapes and did not prevent the session from opening.
* **Deliverable 3 (Weevely encoded stream)** — While issuing commands within the authorized Weevely session, I captured the HTTP exchange. The reconstructed TCP stream contained high-entropy, opaque blobs rather than the readable file contents visible in the plain webshell capture. This difference illustrates the agent’s encoding/encryption of request and response payloads.

---

## Observations — how the streams actually differ (vivid detail)

When I reconstructed the HTTP conversation from the plain webshell, the Follow → TCP Stream view presented the interaction almost like a transcript: the HTTP POST/GET request body contained the command text and the server’s HTTP response contained the file content in clear ASCII lines. Filenames such as `sample.txt` and the test file’s lines were plainly readable; any IDS signature database scanning for `/etc/passwd`, `passwd`, or shell metacharacters would match these payloads easily.

By contrast, the Weevely session produced a very different visual: the Follow → TCP Stream window was a mosaic of base64-ish blocks and binary-like sequences, with no visible plaintext commands or filenames. The controller and the agent exchanged several short requests to a single endpoint; each request/response pair was a compact, high-entropy blob that required the controller’s embedded key to decode. Where the plain webshell’s stream screamed “sensitive content here” in ASCII, the Weevely stream looked like a stream of opaque, encoded packets — inscrutable to a human eye scanning raw packets.

Two additional behavioral differences were equally striking in the captures:

1. **Request rhythm and size** — Weevely used repeated, small POST-like interactions to the same URL (steady interactive calls), whereas the plain webshell interaction showed fewer, larger payloads (command and multi-line output).
2. **Endpoint consistency** — Weevely’s traffic consistently addressed the uploaded agent endpoint; its pattern resembled a small, chatty control-channel. The plaintext approach often used ad-hoc endpoints or plainly embedded commands in different request locations.

---

## Root causes of common failures I observed

During sessions I experienced a common failure mode: the controller locally opened a session but each command produced “Backdoor communication failed — check URL availability and password.” I diagnosed three typical causes in the lab:

* **URL mismatch or missing file**: if the agent file was not actually present at the target path, the webserver returned 404; the controller then failed to receive an agent response.
* **Agent/controller password mismatch**: because Weevely derives encoding keys from the password baked into the agent when generated, mismatched passwords made the agent unable to decrypt requests and the controller unable to decrypt responses — effectively a logical communication failure that often manifests as a 404-equivalent error at the client. Regenerating an agent locally does nothing until the file on the server is replaced with the same password-bound agent.
* **Cosmetic runtime warnings**: Python `SyntaxWarning` spam printed during import did not affect functionality; it just added noisy output. This is an implementation detail of the Weevely codebase under newer Python versions.

---

## Defensive implications and recommendations (practical, realistic)

Weevely’s encoding makes signature-based IDS rules less effective at identifying command strings or filenames on the wire. However, defenders have multiple effective countermeasures:

1. **Behavioral network detection** — monitor for anomalous request patterns: frequent small POSTs to an unusual or rarely used endpoint, steady polling intervals, or sustained two-way chatter to a single upload path. These are hallmarks of a control channel even when content is opaque.
2. **Web server logging and WAF rules** — inspect web server access logs for POSTs that correspond to upload endpoints; create WAF rules to restrict execution of uploaded scripts and to block execution of files with suspicious names.
3. **Host-based detection** — file integrity monitoring and endpoint EDR can detect newly added PHP files in web roots or anomalous processes spawned by the web server user. If the web host forbids executing uploaded code, the webshell cannot run.
4. **Secure upload handling** — disallow direct execution of uploaded files, use content-disposition controls, sanitize filenames, and store uploads outside the web root unless explicitly processed and validated by the application.

---

## Ethical and procedural reflection

This exercise highlighted the fine line between a tool’s utility and its misuse. In a controlled lab the contrast between plaintext and encoded channels is an excellent teaching tool: it shows students why both network-layer and host-layer monitoring are critical. In real environments, misuse of such tools can compromise privacy and availability; therefore lab-based experiments must be tightly scoped and fully authorized. For my deliverable, I documented failures, root causes, and mitigations rather than publishing sensitive outputs — that preserves learning while respecting ethical boundaries.

---

## Final notes (what I would submit)

* Deliverable 1: plain TCP stream evidence showing readable file contents (annotated).
* Deliverable 2: Weevely session banner and confirmation of the agent name and session file path (e.g., `~/.weevely/sessions/...`) and a brief note about the benign Python warnings.
* Deliverable 3: encoded TCP stream evidence showing opaque payloads and a short behavioral summary.
* Reflection: the entry above, including detection strategies and the explanation of the password/agent binding.


> **Executive summary:** In a lab environment, a traditional webshell transmits commands and file contents as plaintext over HTTP and is trivially detected by signature rules. Weevely replaces plaintext with encrypted/encoded control-channel traffic, hiding content from simple inspection; however, its network footprint (regular POSTs to a single endpoint, persistent session behaviour) and host artifacts (new PHP in the webroot) remain detectable by behavioral, logging, and host-based defenses. All testing and captures were performed on authorized lab VMs.

---

