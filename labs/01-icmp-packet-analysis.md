# Lab 01 — ICMP Packet Analysis with Wireshark

## Goal
Capture and identify ICMP Echo Request and Echo Reply packets on your own lab network.

## Environment
- Kali Linux host
- OPNsense LAN address: `192.168.50.2`
- Capture interface: the Kali interface connected to the lab network (previously `vmnet2`)

## Procedure
1. Open Wireshark and select the lab-facing interface.
2. Start a capture.
3. Apply the display filter: `icmp`
4. In a terminal, run:

   ```bash
   ping -c 4 192.168.50.2
   ```

5. Stop the capture.

## Inspect
For one Echo Request and its matching Echo Reply, record:
- Source and destination IP addresses
- ICMP Type and Code
- Identifier and Sequence number
- TTL shown in the IP header
- Whether each request has a matching reply

## Questions
1. Which packet is the Echo Request, and which is the Echo Reply?
2. How do the source and destination addresses change between them?
3. Do the sequence numbers correspond?
4. What does a missing reply tell you—and what does it not prove?

## Important scope note
This test sends traffic from Kali to the OPNsense LAN interface itself. It verifies basic reachability and packet observation; it does **not** test traffic being forwarded through OPNsense or prove that a LAN firewall forwarding rule is working.

## Evidence to save
Attach or note the packet details for one request/reply pair and your answers to the four questions.

## References
- Wireshark User's Guide: https://www.wireshark.org/docs/wsug_html_chunked/
- Wireshark Display Filter Reference (ICMP): https://www.wireshark.org/docs/dfref/i/icmp.html
- Nmap Network Scanning — Host Discovery / ICMP background: https://nmap.org/book/host-discovery.html
