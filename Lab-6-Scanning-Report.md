# Lab 6 — Scanning and Vulnerability Analysis

**Name:** Natasha binti Nordin  
**Class / group:** L01-B03  
**Date performed:** 2–3 December 2026  
**Platform:** Kali Linux, Nessus Essentials Plus, Wireshark  

## Objective

Use Nmap to inspect a local Python web server and compare scan options; use Metasploit’s SYN port scanner against the same local service; and analyze the supplied Nessus scan and packet captures. Interpret service/version and TTL evidence while distinguishing observed results from possible vulnerabilities.

## Scope and authorization

The active Nmap and Metasploit target was the local Kali host, **localhost (127.0.0.1)**. The Python test server listened on TCP port 8000. Step 12 was completed as a continuation against that same localhost target. The VLE Nessus and PCAP files were analyzed offline or imported as existing results. No third-party website was scanned.

## Part A — Nmap

### Setup

Created the lab and HTTP server directories, wrote an index page, and started the Python HTTP server. The server terminal reported that it was serving on port 8000.

- Server command: **python3 -m http.server 8000**
- Server address shown by Python: **0.0.0.0:8000** (listening on interfaces)
- The earlier **sudo apt update** attempt displayed a temporary DNS resolution warning for http.kali.org; it did not prevent the local Nmap exercises.

### Scan commands and results

| Command | Purpose | Observed result |
|---|---|---|
| **nmap -p 8000 localhost** | Check the local web-server port | **8000/tcp open http-alt**; localhost resolved to 127.0.0.1. Nmap noted that ::1 was not scanned. |
| **nmap -sV -p 8000 localhost** | Detect service and version | **8000/tcp open http SimpleHTTPServer 0.6 (Python 3.13.7)**. |
| **nmap -v -p 8000 localhost** | Show verbose scan progress | Port 8000 remained open. Verbose output added scan progress and packet counts. |
| **nmap -sT -p 8000 localhost** | Use a TCP connect scan | **8000/tcp open http-alt**. |
| **nmap -p 1-100 localhost** | Scan ports 1 through 100 | **22/tcp open ssh**; the other 99 scanned TCP ports were closed (reset). |
| **nmap -p 1-1000 localhost** | Scan ports 1 through 1000 | **22/tcp open ssh**; the other 999 scanned TCP ports were closed (reset). |

The two range scans agree: SSH on TCP port 22 was the only open port in ports 1–1000. The Python server’s port 8000 is outside both ranges, so it is expected not to appear in those results. The separate port-8000 scans confirmed that the Python HTTP server was reachable. A DNS warning appeared during scans, but the scans completed.

### Comparison

All scans specifically checking port 8000 reported it open. Service detection (**-sV**) identified the Python server and version. Verbose mode (**-v**) added progress and packet details; it did not change the port state. The TCP connect scan (**-sT**) also found port 8000 open. The two broader range scans found port 22 because it is within their ranges and did not include port 8000.

## Part B — Metasploit SYN port scan

The module used was **auxiliary/scanner/portscan/syn**. It was configured with **RHOSTS 127.0.0.1**, **PORTS 8000**, and **THREADS 20**.

The first run failed with a packet-capture permission error on interface eth1. Metasploit was restarted with sudo, the interface was changed to **lo** (loopback), and the module was run again. The rerun reported **Scanned 1 of 1 hosts (100% complete)** and completed module execution, but it did not report port 8000 as open.

**Comparison:** Nmap reported port 8000 open while the Metasploit rerun completed without listing an open port. The results therefore did not match. The successful host-count message does not establish that Metasploit detected the open service; record the result as a discrepancy/inconclusive port result, rather than claiming both tools found the port.

## Part C — Supplied Nessus and packet-capture files

### Question 1 — packet1.pcap

Wireshark showed ICMP echo requests from 172.24.20.31 to 171.64.20.62 and replies in the reverse direction. The encoded payload observed in the capture was:

**U1VDVEYyMDIze2FpX2Nvb2x9**

Decoding this Base64 payload gives the flag:

**SUCTF2023{ai_is_cool}**

### Question 2 — packet2.pcap

The capture contained 794 packets. The TCP filter displayed 126 packets and the FTP filter displayed 24. The FTP conversation included an anonymous login and a request for **global_thermonuclear_war.gamerules.txt**. Wireshark’s FTP-DATA export showed that file as a 29-byte object from 171.64.20.62. Its contents were a TinyURL. The TinyURL preview led to a Google Doc titled “Club Tux” containing cipher symbols.

The symbols decode using the Club Penguin Tic-Tac-Toe cipher to:

**EX MACHINA AVA**

The decoded message is **EX MACHINA AVA**. Because the worksheet does not specify whether spaces belong inside the flag, both formatting variants are recorded: **SUCTF2023{EX MACHINA AVA}** (spaces preserved) and **SUCTF2023{EXMACHINAAVA}** (spaces removed). They represent the same decoded message.

### Question 3 — Interpret the supplied Nmap output

| Port | Service/version | What the exposure may allow / risk |
|---|---|---|
| 21/tcp | FTP, vsftpd 2.3.4 | FTP login and file-transfer exposure. A specific backdoored vsftpd 2.3.4 build is associated with CVE-2011-2523; the banner alone does not prove that the vulnerable build is present. |
| 22/tcp | SSH, OpenSSH 5.3p1 | Remote administration exposure. The version is old; exact vulnerabilities depend on the distribution’s patches and configuration. |
| 80/tcp | HTTP, Apache 2.2.8 | Website and web-server exposure. Apache 2.2 is end-of-life; specific vulnerabilities depend on modules, configuration, and patches. |
| 139/tcp | NetBIOS session service | May expose legacy Windows networking or share/session information. The output gives no software version for this port. |
| 445/tcp | Microsoft-DS, reported as Windows 7 Professional SP1 | SMB share/service exposure. Windows 7 SMBv1 may be affected by MS17-010 (including CVE-2017-0144) if enabled and unpatched. |

**Highest-risk candidate:** Port 21 is a strong candidate in this lab because the reported vsftpd 2.3.4 version is associated with a backdoored release that could permit remote access if the affected build is actually present. Port 445 is also high risk if SMBv1 is enabled and unpatched. A version banner alone cannot confirm either vulnerability, so both require validation.

**Possible attack path (hypothetical):** An attacker could identify exposed services, verify whether a vulnerable service is actually present, and attempt to gain unauthorized access. If access were obtained, they could then assess other exposed services and shares. The Nmap output does not prove an exploit succeeded or that all listed services belong to a single operating-system image; the Unix-like service banners and Windows SMB fingerprint should be validated.

**Remediation:** Disable FTP if it is unnecessary or replace it with a supported, trusted version and prefer SFTP. Upgrade Apache and OpenSSH to supported releases. Disable SMBv1, apply Windows security updates, and restrict ports 139/445 to trusted hosts. Close unused services and verify changes with scans that are within the authorized lab scope.

### Question 4 — OS fingerprinting using TTL

TTL values are clues, not definitive operating-system identification. Network hops reduce the observed TTL, and different systems can use similar initial values.

| Image | Observed TTL | Likely identification |
|---|---:|---|
| 1 | 64 | Linux/Unix-like system. The screenshot is a Linux shell pinging localhost. |
| 2 | 255 | Likely a router or other network device; some Unix-like systems may also use this initial TTL. The TTL alone cannot identify a specific vendor or OS. |
| 3 | 128 | Likely Windows. |

### Question 5 — Nessus Ghostcat finding

The supplied **Network_Scan.nessus** file was imported into Nessus and reviewed. Nessus showed one host and 72 vulnerability entries. The Ghostcat finding was titled **Apache Tomcat AJP Connector Request Injection (Ghostcat)**.

| Worksheet question | Finding |
|---|---|
| Affected port | **8009** |
| Protocol | **AJP (Apache JServ Protocol)** over **TCP** |
| CVSS score | **9.8 — Critical (CVSS v3.0 base score)** |
| Exploit related? | **Yes.** Nessus marked the issue as exploitable and its plugin output said it was able to exploit the issue during the scan represented by the supplied file. |
| CVE | **CVE-2020-1938** |

The plugin describes a file read/inclusion issue in the AJP connector and recommends restricting or disabling AJP when it is not needed, or upgrading Tomcat to a fixed supported version. This is an analysis of the supplied scan file, not a new scan performed for this report.

Other notable entries observed in the supplied report included an UnrealIRCd backdoor finding on TCP 6667, weak VNC authentication on TCP 5900, a bind shell on TCP 1524, an NFS share disclosure on UDP 2049, unsupported Ubuntu 8.04, weak OpenSSL random-number generation associated with CVE-2008-0166, legacy SSL versions, and older rsh/rlogin services. The Nessus file contains many more findings; this report highlights a subset relevant to the assignment and the screenshots reviewed.

## Discussion

1. The local Nmap scans found the Python HTTP server open on TCP 8000 and identified its service/version with **-sV**. Range scans on ports 1–100 and 1–1000 found SSH on port 22; port 8000 was outside those ranges.
2. The scan options changed the information displayed: **-sV** added service/version detection, **-v** added progress/packet details, and **-sT** used a TCP connect scan. All scans aimed at port 8000 reported it open.
3. Metasploit first failed due to capture permissions. After rerunning with sudo on loopback, it completed for one host but did not report port 8000 open, unlike Nmap.
4. The Nessus report provided vulnerability findings and severity details. The PCAPs showed ICMP and FTP activity and a cipher clue leading to the phrase “EX MACHINA AVA.”
5. Limitations included the DNS resolution warning, IPv6 loopback not being scanned, port 8000 being outside the two specified ranges, a Metasploit/Nmap discrepancy, version fingerprints that do not prove exploitability, and TTL values that only suggest an OS family.

## Conclusion

The lab demonstrated that Nmap options and port ranges affect the information reported, and that a completed scan is not always proof that a specific port was detected. The packet captures revealed ICMP and FTP activity and a hidden message; the supplied Nessus file contained a critical Ghostcat finding on TCP port 8009. Findings based on banners, TTL values, and imported scan data should be reported with their evidence and limitations.

## Evidence

### Part A — Nmap

**Python HTTP server setup**

![Python HTTP server listening on port 8000](evidence/server-start.png)

**Nmap port 8000 scan**

![Nmap detected port 8000 open](evidence/nmap-port-8000.png)

**Service/version detection**

![Nmap service and version detection](evidence/nmap-service-version.png)

**Verbose scan**

![Nmap verbose scan output](evidence/nmap-verbose.png)

**TCP connect scan**

![Nmap TCP connect scan output](evidence/nmap-tcp-connect.png)

**Ports 1–100**

![Nmap scan of ports 1 through 100](evidence/nmap-ports-1-100.png)

**Ports 1–1000**

![Nmap scan of ports 1 through 1000](evidence/nmap-ports-1-1000.png)

### Part B — Metasploit

**Initial packet-capture permission error**

![Metasploit permission error before using the loopback interface](evidence/metasploit-permission-error.png)

**Loopback interface setting**

![Metasploit configured to use interface lo](evidence/metasploit-loopback-interface.png)

**Loopback scan result**

![Metasploit completed the one-host scan](evidence/metasploit-loopback-result.png)

### Part C — Packet captures

**packet1.pcap ICMP traffic**

![Wireshark view of ICMP traffic in packet1.pcap](evidence/packet1-wireshark.png)

**packet2.pcap FTP exchange**

![Wireshark FTP filter showing the retrieved file](evidence/packet2-ftp-filter.png)

**Exported FTP object**

![Exported FTP object filename and size](evidence/ftp-exported-object.png)

**TinyURL preview**

![TinyURL preview showing its redirect destination](evidence/tinyurl-preview.png)

**Cipher message**

![Cipher symbols from the Club Tux document](evidence/club-tux-cipher.png)

### Part C — Nessus

**Imported scan summary**

![Nessus imported scan summary](evidence/nessus-imported-summary.png)

**Ghostcat finding in the Nessus XML**

![Ghostcat XML entry showing port, protocol, CVE, CVSS, and exploit fields](evidence/nessus-ghostcat-xml.png)

**Ghostcat finding details in Nessus**

![Nessus Ghostcat plugin details and CVSS score](evidence/nessus-ghostcat-details.png)

**Nessus plugin output**

![Nessus plugin output for the Ghostcat finding](evidence/nessus-ghostcat-output.png)

### Question 4 — TTL examples

![Three TTL examples from the worksheet](evidence/ttl-examples.png)
## References

- Lab 6 Scanning assignment sheet and TASK W6/W7 worksheet supplied in the VLE.
- [NVD: CVE-2011-2523 (vsftpd 2.3.4 backdoor)](https://nvd.nist.gov/vuln/detail/CVE-2011-2523).
- [NVD: CVE-2017-0144 (Windows SMB remote code execution)](https://nvd.nist.gov/vuln/detail/CVE-2017-0144).
- [Apache HTTP Server 2.2 vulnerabilities and end-of-life notice](https://httpd.apache.org/security/vulnerabilities_22).
- [NVD: CVE-2020-1938 (Apache Tomcat AJP / Ghostcat)](https://nvd.nist.gov/vuln/detail/CVE-2020-1938).
