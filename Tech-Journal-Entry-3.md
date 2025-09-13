
---

# **Journal Entry - DNS Enumeration (Class Activity 3.1)**

## **Overview**

In this lab activity, I explored various methods for DNS enumeration, which involved scanning a `/24` subnet for DNS servers, performing reverse lookups, and even attempting zone transfers. DNS enumeration is crucial in penetration testing as it can reveal important information about a network, such as domain names, hostnames, IP addresses, and server configurations. This process allows attackers to gather intelligence that can help focus their attacks. I used a combination of Bash scripting, `nmap`, and other networking tools to gather this information.

## **Steps Taken**

### 1. **Bash DNS Port Scan**

I began by writing a Bash script to scan the network `10.0.5.0/24` for open DNS ports (port 53). The script loops through the IP addresses in the subnet and checks if port 53 is open using the `/dev/tcp/` method in Bash. If a port is open, it prints the IP address. This scan was helpful in identifying which machines in the subnet were running DNS services.

#### Code used:

```bash
prefix=10.0.5; port=53; for i in {1..254}; do ip="$prefix.$i"; \
timeout 0.5 bash -c ">/dev/tcp/$ip/$port" 2>/dev/null && echo "$ip OPEN" & \
done; wait
```

After running the scan, I obtained a list of IPs with open DNS ports, which gave me a starting point for further enumeration.

### 2. **Reverse DNS Lookup Script**

Next, I wrote a script to perform reverse DNS lookups for the IP addresses identified in the previous scan. I used `dig` to query a specific DNS server (10.0.5.22). The script attempts to resolve the reverse DNS for each IP address and outputs the results in CSV format with the IP and corresponding hostname.

#### Code used:

```bash
#!/usr/bin/env bash
prefix="${1:-}"; server="${2:-}"
if [[ -z "${prefix}" || -z "${server}" ]]; then
  echo "Usage: $0 <prefix like 10.0.5> <dns-server>" >&2; exit 1
fi
out="reverse_${prefix}_via_${server//./-}.csv"
echo "ip,hostname" > "${out}"
for i in {1..254}; do
  ip="${prefix}.${i}"
  name=$(dig -x "${ip}" @"${server}" +short | sed 's/\.$//')
  [[ -n "${name}" ]] && echo "${ip},${name}" | tee -a "${out}"
done
echo "Saved to ${out}"
```

I ran the script and obtained a CSV file listing the reverse DNS records for the network. This was helpful in identifying the hostnames associated with the IP addresses.

### 3. **Using Nmap for DNS Server Discovery**

For the next step, I used `nmap` to scan the subnet for DNS servers. The scan was performed with the `-Pn` flag (to skip host discovery), targeting only port 53. The `--open` flag was used to display only the open DNS ports, and I outputted the results in a grepable format (`-oG`).

#### Code used:

```bash
sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24
```

This produced a list of DNS servers in the subnet, which I parsed further to extract only the unique IPs that had open DNS ports.

### 4. **Reverse Lookup with Nmap**

I continued the process by using `nmap -sL` to list all targets and attempt reverse lookups for DNS. The command was modified to use `grep` and `awk` for parsing the output and formatting the results into a CSV format with IP addresses and hostnames.

#### Code used:

```bash
nmap -sL --dns-servers 10.0.5.22 10.0.5.0/24 \
| awk -F' for ' '/Nmap scan report/{s=$2;
  if (s ~ /\(.*\)/) { match(s,/^(.*) \((.*)\)$/,m); print m[2] "," m[1] }
  else { print s "," "-" }}'
```

This produced a nicely formatted list of IP addresses with their corresponding hostnames, if available.

### 5. **Zone Transfer Attempt**

Finally, I tried a zone transfer on the vulnerable DNS server (provided by the Digi.ninja site). This allowed me to test the vulnerability of a misconfigured DNS server and see how zone transfers can leak information about the entire domain. While the transfer failed on the secure DNS server (10.0.5.22), I was able to perform a successful zone transfer on a public test server.

#### Code used:

```bash
dig axfr zonetransfer.me @nsztm1.digi.ninja | tee zt.txt
```

This successfully retrieved a zone transfer file, which I then parsed to extract hostnames and IPs.

### 6. **Final Parsing and Results**

After completing all the steps, I wrote a script to parse the results of the zone transfer and extract hostnames and associated IP addresses. This was done using `awk` to clean up the output and store the results in a CSV file.

#### Code used:

```bash
awk '/\sIN\sA\s/ {gsub(/\.$/,"",$1); print $1","$5}' zt.txt | sort -u > zt_hosts.csv
```

### 7. **Reflection and Learning**

This activity allowed me to explore multiple techniques for gathering DNS-related information and reinforced the importance of DNS enumeration in penetration testing. I learned how to:

* Use `nmap` for more advanced network discovery.
* Write Bash scripts to automate scanning and parsing of DNS records.
* Perform reverse DNS lookups using `dig` and automate the process with scripting.
* Explore potential vulnerabilities like zone transfers and understand how misconfigured DNS servers can leak sensitive information.

This lab was an excellent hands-on experience for learning how to gather and analyze DNS data, which is vital for mapping out a network and identifying potential targets for further testing. It was painful because I had to deal with ssh and github set up which is not fun. 

---

*
---

