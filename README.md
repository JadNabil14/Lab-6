# LAB 6: Scanning — Individual 

* **Name:** Jad Nabil Bin Jefri
* **Id:** 52215226019
* **Class:** L01-B01 

---

## Lab A: Network & Port Scanning with Nmap
### 1. Local HTTP Server Setup (`localhost`)
A local test web server was configured in Kali Linux using Python's built-in HTTP server module on port `8000.

<img width="955" height="197" alt="image" src="https://github.com/user-attachments/assets/adaa95bc-d6f0-4402-8ede-4ed57f07ac2a" />

### 2. Localhost Port Scanning & Flag Comparison 
#### A. Scans With Active HTTP Server on Port 8000
Once `python3 -m http.server 8000` was running, scans using `-sV`, `-v`, and `-sT` were executed against `localhost`

<img width="758" height="762" alt="image" src="https://github.com/user-attachments/assets/b4eff931-c182-4d6b-8b46-6a3678913395" />


#### Flag & Scan Behavior Analysis
* **`-sV` (Service & Version Detection):** Sends active application-layer probes (GET and POST requests visible in the server log) against open ports to fingerprint software banners and versions (SimpleHTTPServer 0.6 on Python 3.13.12), taking 7.13s rather than milliseconds because it waits on probe responses.

* **`-v` (Verbose):** Increases diagnostic output detail without changing how probes are sent—showing scan stages, live open-port discovery, timing metrics, and packet statistics (Raw packets sent: 1 (44B) | Rcvd: 2 (88B) when open).
  
* **`-sT` (TCP Connect):** Uses the operating system's connect() system call to complete full TCP three-way handshakes (SYN → SYN-ACK → ACK) rather than raw-packet SYN probing, producing the same 8000/tcp open result (0.09s).

### 3. Scanning Authorized External Target (`scanme.nmap.org`)
Port range scans (`1–100` and `1–1000`) and targeted version/timing scans (`-sV -T4`, selected after reviewing `nmap --help`) were run against `scanme.nmap.org` (`45.33.32.156`)

<img width="738" height="652" alt="image" src="https://github.com/user-attachments/assets/69549386-5e5a-4f32-9ac2-b39dcfce2b3b" />

#### External Scan Analysis
* **Timing & Retransmissions (-T4 vs Default:** Running nmap -p 1-1000 scanme.nmap.org without -T4 hit a retransmission cap of 10 and stalled for minutes due to dropped or rate-limited packets on filtered ports, whereas -T4 lowered the retransmission cap to 6 and completed in 69.12s.
* **Filter Port Variation:** Filtered ports and counts can shift slightly between runs over the internet due to packet drops, firewall rate-limiting, or transient network conditions.

## Lab B: Port Scanning with Metasploit
### 1. Commands & Execution
Metasploit was launched with `sudo msfconsole` so raw-packet SYN scanning (`CAP_NET_RAW`) could execute, and `auxiliary/scanner/portscan/syn` was run against `scanme.nmap.org`

msf > use auxiliary/scanner/portscan/syn

msf auxiliary(scanner/portscan/syn) > set RHOSTS scanme.nmap.org

msf auxiliary(scanner/portscan/syn) > set PORTS 22,80

msf auxiliary(scanner/portscan/syn) > set THREADS 20

msf auxiliary(scanner/portscan/syn) > run

<img width="911" height="707" alt="image" src="https://github.com/user-attachments/assets/f931f518-9f65-473c-a173-e27cddcf8c52" />

<img width="1018" height="292" alt="image" src="https://github.com/user-attachments/assets/bc84247e-2c0a-419f-b347-c3c4fb7fb131" />

### 2. Comparison With Nmap
* **Match:** Yes—both Nmap and Metasploit's SYN port scanner identified ports `22` and `80` as open on `45.33.32.156` (`scanme.nmap.org`).
* **Differences:** Nmap provides built-in service/version fingerprinting (`-sV`), OS hints, and cleaner summary tables, whereas Metasploit's SYN module requires root/raw-packet permissions (`sudo`) and integrates directly into an exploitation workflow.

## Lab C: Network Scan.nessus, packet1.pcap, packet2.pcap

## Question 1: Analyse 'packet1.pap' and Find the Flag

### Findings
***Protocols:** IMCP (Internet Message Control Protocols)
<img width="1916" height="987" alt="Screenshot 2026-11-30 130944" src="https://github.com/user-attachments/assets/ca68a4d9-e57e-4a35-9cc0-4e3dbd473b38" />

***Encoded Payload (Hex):** `55315644564559794d44497a6532467058326c7a58324e7662327839`
<img width="750" height="815" alt="Screenshot 2026-11-30 131114" src="https://github.com/user-attachments/assets/9f184edd-3a8f-4810-bc8a-26c4cdf86b7b" />

***Encoded Payload (Base64):** `U1VDVEYyMDIze2FpX2lzX2Nvb2x9`
<img width="1201" height="697" alt="image" src="https://github.com/user-attachments/assets/cfb14f73-708f-4465-9451-1014936189b7" />


***Decoded Flag:** `SUCTF2023{ai_is_cool}

---

## Question 2: Analyse `packet2.pcap` and Find the Flag

### Findings
* **FTP Session / Link Found:** Transfer of `global_thermonuclear_war.gamerules.txt` and URL `https://tinyurl.com/yr5zprz4`
  <img width="1917" height="927" alt="Screenshot 2026-11-30 221134" src="https://github.com/user-attachments/assets/6f9de1cc-6507-4a5f-b61a-57e57260a74d" />

  <img width="595" height="139" alt="image" src="https://github.com/user-attachments/assets/b8c529e7-deb5-4df1-8a5d-a3ac939b01a2" />

* **Linked Resource:** Google Doc titled **"Club Tux"** containing a Pigpen/Tic-Tac-Toe cipher symbol sequence
  <img width="1916" height="591" alt="Screenshot 2026-11-30 132211" src="https://github.com/user-attachments/assets/0e691f96-45e1-497e-96ae-e6aaab719ca3" />

* **Decoded Flag:** `SUCTF2023{EX MACHINA AVA}`

---

## Question 3: Interpret an Nmap Output

| Port / Protocol | State | Service | Version |
| :--- | :--- | :--- | :--- |
| `21/tcp` | open | ftp | `vsftpd 2.3.4` |
| `22/tcp` | open | ssh | `OpenSSH 5.3p1` |
| `80/tcp` | open | http | `Apache 2.2.8` |
| `139/tcp` | open | netbios-ssn | — |
| `445/tcp` | open | microsoft-ds | `Windows 7 Professional 7601 Service Pack 1`[cite: 1] |


### 1. What an Attacker Can Do With Each Port?
* **'21 tcp' ('ftp'):** Attempts anonymous or brute force authentication, enumerate/upload/download files or probe version-specific behaviour.

* **`22/tcp` (`ssh`):** Perform banner/version enumeration, brute force credentials, or target outdated SSH configuration.

* **`80/tcp` (`http`):** Enumerate web directories/files, probe web applications for vulnerabilities, or check for known web server flaws.

* **`139/tcp` (`netbios-ssn`) & `445/tcp` (`microsoft-ds`):** Enumerate SMB shares, user accounts, and system information, attempt authentication/relay attacks, or target vulnerable SMB services.

### 2. What vulnerabilities are likely present based on the version?
* **`vsftpd 2.3.4`:** Associated with the backdoor vulnerability **CVE-2011-2523** in compromised distributions.

* **`OpenSSH 5.3p1`:** Legacy release affected by historical vulnerabilities and outdated cryptographic/cipher defaults.

* **`Apache 2.2.8`:** End-of-life web server version with multiple historical flaws (such as **CVE-2011-3192** and other 2.2.x advisories).

**`Windows 7 Professional 7601 SP1` (`139/445/tcp`):** End-of-life operating system; unpatched SMB implementations are historically associated with high-impact remote code execution flaws such as **MS17-010 / CVE-2017-0144 (EternalBlue)**.

### 3. Which one is the highest risk and why?
* **`445/tcp` (`microsoft-ds` on Windows 7 SP1)** and **`21/tcp` (`vsftpd 2.3.4`)** pose the highest risk because unpatched SMB services on an end-of-life Windows host can enable unauthenticated Remote Code Execution (RCE) and lateral movement, while `vsftpd 2.3.4` is tied to a known backdoor scenario.

### 4. What attack path can be built from this?
* **Reconnaissance & Enumeration:** Confirm open ports (`21, 22, 80, 139, 445`), inspect SMB shares/HTTP content, and verify exact service and patch versions.
* **Initial Access:** Exploit or abuse an exposed, unpatched/weak service (such as SMB on `445/tcp`, FTP on `21/tcp`, HTTP on `80/tcp`, or SSH on `22/tcp`).
* **Privilege Escalation & Lateral Movement:** Escalate privileges (`SYSTEM` or `root`), collect credentials/tokens, and pivot laterally across reachable hosts.

### 5. What should be the remediation?
* **Upgrade / Decommission EOL Software:** Retire Windows 7 SP1 and upgrade `Apache 2.2.8`, `OpenSSH 5.3p1`, and `vsftpd 2.3.4` to supported, patched versions.
* **Apply Security Patches:** Install all relevant OS and service security updates.
* **Restrict Exposure & Harden Services:** Block `139/tcp`, `445/tcp`, and `21/tcp` from untrusted networks via firewall rules; disable SMBv1; use SFTP/SSH instead of cleartext FTP; enforce strong authentication and key-based SSH access.

## Question 4: Identify the OS (OS Fingerprinting) — TTL

| Sample / Output | Observed TTL | Likely OS / Device | Reasoning |
| :--- | :--- | :--- | :--- |
| **Image 1** | `64` | Linux / Unix-like | Matches standard `64` initial TTL (`0` hops on localhost) |
| **Image 2** | `255` | Network device (Cisco IOS router/switch) | Matches standard `255` initial TTL for network appliances |
| **Image 3** | `128` | Windows | Matches standard `128` initial TTL for Windows hosts |

## Question 5: Analyse the Nessus File (`Network_Scan.nessus`) — "Ghostcat"

| Field | Details |
| :--- | :--- |
| **Vulnerability** | Apache Tomcat AJP Connector Request Injection (Ghostcat) — Plugin `#134862` |
| **CVE** | `CVE-2020-1938` |
| **Port** | `8009/tcp` |
| **Protocol** | `AJP` (`ajp13` over TCP) |
| **CVSS Score** | `9.8` (Critical) |
| **Exploit Availability** | High exploit code maturity; public PoC scripts, vulnerability checkers, and Metasploit / Exploit-DB references exist (verified directly by Nessus plugin output) |

### Remediation
* Upgrade Apache Tomcat to a patched release (`7.0.100`, `8.5.51`, `9.0.31`, or later).
* Disable the AJP connector in `server.xml` if unused, or bind it to a trusted interface with `requiredSecret` configured and block `8009/tcp` at the firewall.

### Proof
<img width="1917" height="731" alt="Screenshot 2026-11-30 220725" src="https://github.com/user-attachments/assets/0182d414-633e-40f0-96f7-047e703794ac" />

<img width="1710" height="682" alt="image" src="https://github.com/user-attachments/assets/d4c948d4-901e-499a-aecd-7cb81c7683c0" />

