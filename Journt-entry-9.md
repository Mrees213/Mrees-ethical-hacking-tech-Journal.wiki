
---

# 📓 **Tech Journal Entry – Lab 10.2: Exploiting Nancurunir**

**Student:** Morgan Rees
**Course:** SEC-335 – Ethical Hacking & Pen Testing
**Lab:** 10.2 – “Exploiting Nancurunir”
**Date:** *[Insert Date]*

---

# 🧭 **Objective**

The objective of this lab was to enumerate and exploit the target system **nancurunir.shire.org**, identify vulnerabilities, and obtain user/root flags if present.
This lab specifically focuses on DNS-based vulnerabilities and misconfigurations, rather than OS-level exploitation or privilege escalation.

---

# 🔍 **Target Information**

**Target Host:** nancurunir.shire.org
**IP Address:** 10.0.17.2
**Running Service:** PowerDNS Recursor 4.7.2
**Open Ports:**

* 53/UDP – DNS
* 53/TCP – DNS

No other ports or services were exposed.

---

# 🧪 **Tools & Techniques Used**

* **Nmap** for port scanning and version identification
* **dig** for DNS enumeration
* **CHAOS class queries** for DNS version fingerprinting
* **AXFR tests** for zone transfer attempts
* **ANY queries** for amplification testing
* Internal hostname probing
* Recursion verification

Commands used:

```
nmap -sC -sV 10.0.17.2
dig @10.0.17.2 google.com A
dig @10.0.17.2 facebook.com A
dig @10.0.17.2 chaos txt version.bind
dig @10.0.17.2 ANY shire.org
dig AXFR shire.org @10.0.17.2
dig @10.0.17.2 internal.shire.org A
```

---

# 📌 **Process & Findings**

### **1. Initial Recon**

Using Nmap, I discovered that only **port 53** was open. The host was running **PowerDNS Recursor 4.7.2**.
There were no other accessible services such as SSH, HTTP, SMB, or FTP.

### **2. DNS Recursion Tests**

I used `dig` to test recursion:

```
dig @10.0.17.2 google.com A
```

The query returned valid results, confirming unrestricted recursion.

### **3. Version Fingerprinting**

Using the CHAOS class:

```
dig @10.0.17.2 chaos txt version.bind
```

The server returned:

```
"PowerDNS Recursor 4.7.2"
```

This confirmed the software version and that the CHAOS class was active.

### **4. AXFR (Zone Transfer) Tests**

Zone transfers were attempted:

```
dig AXFR shire.org @10.0.17.2
```

All attempts correctly failed. This indicates AXFR was disabled, which is expected for a recursor.

### **5. ANY Query Tests**

ANY queries returned large responses, confirming potential for **DNS reflection/amplification attacks**.

### **6. Internal Hostname Probing**

I attempted to resolve various internal hostname patterns:

```
internal.shire.org
dev.shire.org
admin.shire.org
master.shire.org
```

All resolved to public shire.org IP addresses due to recursion, confirming this server does **not** host internal zones.

---

# ⚠️ **Discovered Vulnerabilities**

### **1. Open Recursive DNS Server (High Risk)**

The server allows recursion from any host.
This enables reflection/amplification attacks and cache poisoning.

### **2. DNS Reflection/Amplification**

ANY queries produce disproportionate responses, making the server usable in DDoS attacks.

### **3. Cache Poisoning Risk**

Since recursion is wide open and DNSSEC is not enforced, the server is vulnerable to Kaminsky-style poisoning.

---

# 🗝️ **Foothold**

A traditional foothold (reverse shell or code execution) **is not possible or intended** for this target.
The foothold is achieved by abusing the DNS server’s misconfiguration — specifically:

* Recursion abuse
* ANY responses
* Cache poisoning potential

This lab focuses on **network-layer exploitation**, not system compromise.

---

# 🧱 **Mitigations**

Recommended defenses include:

* Restrict recursion to trusted networks
* Enable DNSSEC validation
* Implement DNS Response Rate Limiting (RRL)
* Disable or restrict ANY responses
* Apply PowerDNS hardening guidelines
* Monitor DNS logs for abuse

---

# 🪞 **Reflection**

This target initially caused confusion because all DNS lookups resolved to public IP addresses, even for names that looked internal. My first assumption was that I was querying the wrong DNS server.
After verifying the CHAOS class response, I realized that **nancurunir only functions as a recursor** and does not host any authoritative internal zones. This clarified why zone transfers failed and why internal names resolved externally.

Another challenge was understanding how to “get a foothold” when no other services were exposed. The hints and discussion clarified that the **misconfiguration of the DNS service itself is the vulnerability**, not a missing shell exploit.

I learned a lot about DNS recursion, amplification vulnerabilities, and why open resolvers are considered high-risk assets. This lab strengthened my understanding that not every penetration test leads to gaining a shell — sometimes the vulnerability is at the network protocol level, and that alone can have severe consequences.

---
