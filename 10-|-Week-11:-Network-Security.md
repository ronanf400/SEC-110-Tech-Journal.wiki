# Why Network Security Matters:
* More devices = more vulnerabilities: Every connected device can be a target
* Security vs convenience: Easier access often means weaker protection
* Real-world impact 
  * Data breaches: personal info can be stolen or exposed
  * Financial losses: downtime and recovery can cost millions
  * Privacy violations: personal data can be exposed or misused
<img width="768" height="512" alt="image" src="https://github.com/user-attachments/assets/acf18d7a-a46b-4c29-87d2-33398866c1b9" />

# Common Network Threats:
Passive Attacks: (monitoring network traffic without changing it)
* Packet Sniffing: capturing data using tools like wireshark
* Traffic Analysis: Studying communication patterns to gather intel
* Man-in-the-middle attacks: intercepting and possibly altering private communications
Active Attacks:
* Denial of Service (DoS): Overwhelming network resources
* Distributed DoS (DDoS): Using multiple compromised systems
* IP spoofing: Faking an IP address to impersonate another device
* Session hijacking: Taking over someone else’s active login session
Social Engineering: (Tricking people into giving up sensitive info) 
* Phishing: Fake emails or sites steal login data
* Pretexting: Pretending to be someone trustworthy to get info

# Network Vulnerabilities:
* Unencrypted communications: (data sent in plaintext)
* Weak Authentication: (Default passwords, poor access controls)
* Unpatched systems: (known security flaws not fixed)
* Misconfigured devices: (routers, switches, firewalls set up incorrectly)
<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/70d201e7-9097-4d86-98fe-5ac08d2792fe" />

# Security at Each OSI Layer:
1. Physical Layer Security: Physical access controls (locked server rooms, cable protection), Wireless security concerns (signal interception, rogue access points), Cable tapping (direct access to network cables)
2. Data Link Layer Security: MAC address spoofing: Changing device identifiers, ARP poisoning: Corrupting address resolution tables, VLAN security: Isolating network segments
3. Network Layer Security: IP address spoofing: Faking packet source addresses, Routing attacks: Manipulating network paths, ICMP attacks: Using ping and traceroute maliciously
4. Transport Layer Security: Port scanning: Finding open services, TCP hijacking: Taking over connections, UDP flooding: Overwhelming connectionless services
5. Upper Layers (Layers 5-7): Application vulnerabilities: Web apps, email, file sharing, Exploitation: Taking advantage of design flaws, Malware delivery: Using legitimate protocols to spread threats

# Network Defense Strategies:
* Defense in Depth: Multiple security layers: No single point of failure, Redundant controls: Backup security measures, The security onion: Peeling back layers of protection
* Network Segmentation: DMZ (Demilitarized Zone): Separating public and private networks, VLANs: Virtual network isolation, Subnetting for security: Limiting broadcast domains and access
* Access Controls: Authentication: Proving identity (passwords, certificates, biometrics), Authorization: Determining permissions, Accounting: Logging and monitoring access
* Firewalls: Packet filtering: Examining individual packets, Stateful inspection: Tracking connection states, Application layer filtering: Deep packet inspection, Firewall rules: Allow, deny, and logging policies
* Intrusion Detection and Prevention: Network IDS: Monitoring for suspicious traffic patterns, Host-based IDS: Watching individual systems, Signature-based detection: Known attack patterns, Anomaly-based detection: Unusual behavior identification

# Encryption and Secure Protocols:
Cryptography Basics:
* Symmetric encryption: Same key for encrypt/decrypt
* Asymmetric encryption: Public/private key pairs
* Hashing: One-way data integrity verification
* Digital signatures: Proving authenticity and integrity

Secure Network Protocols:
* Replacing Insecure Protocols: 
  * HTTP → HTTPS (SSL/TLS encryption)
  * Telnet → SSH (Secure Shell)
  * FTP → SFTP/FTPS (Secure file transfer)
  * SMTP → SMTPS (Secure email)

VPNs (Virtual Private Networks):
* Site-to-site VPNs: Connecting office locations
* Remote access VPNs: Secure connections for remote workers
* Tunneling protocols: IPSec, L2TP, OpenVPN

WiFi Security:
* WEP weaknesses: Easily broken encryption
* WPA/WPA2: Stronger wireless protection
* WPA3: Latest wireless security standard
* Enterprise vs. Personal: Different authentication methods

# How to Nmap:
* Base Command is `sudo nmap [url/ip]`
<img width="671" height="255" alt="Screenshot 2026-04-01 183119" src="https://github.com/user-attachments/assets/1338d3f7-df56-4e92-aaf6-60ae408f0a1e" />

Basic Command-line Flags:
* -p selects the ports to scan (default is all open ports)
* -sS starts a SYN Stealth Scan (fastest way to scan ports of the most popular protocol (TCP))
* -v increases the verbosity level (causes Nmap to print more information about the scan in progress)
* -O causes Nmap to guess the Operating System
More commands here: [https://nmap.org/book/port-scanning-options.html](https://nmap.org/book/port-scanning-options.html)