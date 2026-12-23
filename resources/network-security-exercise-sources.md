# Network Security Exercise Sources

A curated index of practical, publicly documented learning resources. This page distinguishes verified course structure from individual lab pages whose full instructions or free access may require further checking.

## 1. Firewall Academy — OPNsense and firewall foundations

- Course: https://firmvision.github.io/firewall-academy/
- Source repository: https://github.com/firmvision/firewall-academy
- Focus: network and firewall foundations; OPNsense installation; rules, NAT and VPN; IDS/IPS, segmentation and traffic shaping; professional concepts.
- Extracted curriculum:
  1. How networks and firewalls work
  2. Installing OPNsense
  3. Rules, NAT and VPN
  4. IDS/IPS, segmentation and shaping
  5. From hobbyist to professional
- Course landing page currently describes five modules, 12 lessons and 51 quiz questions. Repository HTML metadata describes 13 lessons, so lesson count is inconsistent between the inspected versions; verify the live course before tracking completion.
- Progress is saved in the browser according to the course page.
- Suitability: strong companion for the existing OPNsense lab. It is a structured course, but not every topic is a full hands-on scenario.

## 2. LabEx — Wireshark and Nmap practice catalogue

- Cybersecurity catalogue: https://labex.io/learn/cybersecurity
- Access note: individual lab pages may show a hosted virtual machine. A public page or free catalogue listing does not prove that the complete hosted lab is free; check access requirements before relying on it.

### Wireshark labs identified
- Network Analysis with Wireshark: https://labex.io/labs/cybersecurity-network-analysis-with-wireshark-392055
- Filter Traffic in Wireshark: https://labex.io/labs/filter-traffic-in-wireshark-549939

### Nmap / reconnaissance labs identified
- Network Scanning with Nmap: https://labex.io/labs/cybersecurity-network-scanning-with-nmap-415959
- Kali reconnaissance with Nmap and DNS: https://labex.io/labs/kali-reconnaissance-with-nmap-and-dns-552298

### Other identified topics
- Netcat communication: https://labex.io/labs/linux-using-netcat-for-simple-network-communication-415961
- Basic networking tools in Kali: https://labex.io/labs/basic-networking-tools-in-kali-552191
- Firewall configuration with iptables: https://labex.io/labs/kali-firewall-configuration-with-iptables-552294
- Masscan: https://labex.io/labs/scan-ports-in-masscan-549946

Verification note: pages inspected for Network Scanning with Nmap and Network Analysis with Wireshark exposed the lab title and hosted-VM launch prompt, but not the complete exercise instructions in the extracted public page. Treat these as candidate labs, not confirmed fully free exercises. The Kali reconnaissance page did expose an introductory scenario: use prepared local DNS and HTTP services, resolve the assigned target, scan only assigned ports, identify services, and retain output for analysis. Keep all scanning within the assigned/authorized lab scope.

## 3. CERES NetSec — academic hands-on tutorials

- Paper: https://www.researchgate.net/publication/325695564_CERES_NetSec_Hands-on_Network_Security_Tutorials
- The 2018 paper describes a collection of eight free hands-on network-security tutorials. Topics listed in the paper include:
  - Encryption with OpenSSL
  - Firewall management
  - Network firewalls
  - Nmap and Netcat
  - Wireshark
  - Vulnerability scanning
  - Virtual networks
- The paper describes practical firewall-rule exercises, segmented network designs, scanning and packet-analysis tutorials.
- Availability caveat: the paper points to https://github.com/CEREStutorials/NetSec, but that repository URL returned 404 during this check and the organization page showed no public repositories. The paper is accessible, but the original tutorial files were not verified as currently downloadable. Do not mark the underlying labs as available until the files are recovered from an authoritative source.

## Suggested use with this learner's lab

- OPNsense and firewall concepts: start with Firewall Academy, then adapt only what matches the existing OPNsense topology.
- Packet analysis: use LabEx Wireshark entries as candidates; prefer locally runnable captures and official Wireshark documentation if hosted access is blocked.
- Reconnaissance: use only the LabEx assigned-target exercise or the learner's own isolated lab targets.
- CERES: retain as a bibliographic lead; do not depend on the missing GitHub repository.

## Verification policy

For every future exercise added to this repository, label it as one of:
1. **Source-published lab** — original source provides the actual exercise.
2. **Adapted from official documentation** — steps are adapted and the adaptation is explicitly stated.
3. **Assistant-designed lab** — original scenario, not falsely attributed to an external source.

Record the exact source URL, access/pricing caveat, prerequisites, authorized scope, steps, expected observations, and analysis questions. Never claim an exercise is free to complete merely because its landing page is publicly visible.
