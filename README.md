Nmap & Scapy Network Security Analysis Lab
This repository documents a hands-on network security assessment conducted using Nmap and Scapy. The lab demonstrates how these two tools complement each other by combining high-level network scanning Nmap with low-level packet crafting and analysis Scapy. The goal is to model real-world penetration testing workflows, identify vulnerabilities, and understand network traffic behavior at different layers.
 
Overview
This project covers:
	Host discovery and enumeration
	Port and service scanning
	OS fingerprinting
	SMB/Samba share assessment
	Packet sniffing and inspection
	ICMP-based communication analysis
	Layer-by-layer packet dissection
Both tools were used to map the network, identify weaknesses, and gain detailed insight into traffic exchanges between hosts.

NMAP ANALYSIS
Ping Sweep (Host Discovery)
Command:
nmap -sn 10.6.6.0/24
Performed a ping sweep across the 10.6.6.0/24 subnet. Out of 256 possible IP addresses, seven active hosts were discovered along with their hostnames and latency values.

OS Detection & Detailed Host Scan
Command:
sudo nmap -O 10.6.6.23
This fingerprinting scan identified:
	Multiple open ports: 21 (FTP), 22 (SSH), 80 (HTTP), 445 (Microsoft-DS)
	Device running Linux kernel 4.X/5.X
	Useful for profiling target operating systems and services.

Service Version & Script Scan on FTP
Command:
nmap -p21 -sV -A -T4 10.6.6.23
Findings:
	FTP service running vsFTPD 3.0.3
	Anonymous login allowed (code 230)
	Confidential files visible (e.g., supersceretfile.txt)
This was flagged as a critical misconfiguration, exposing sensitive content to unauthenticated users.

SMB/Samba Analysis
Scanning revealed:
•	Open ports: 139/tcp, 445/tcp
•	Service: Samba smbd 4.9.5 (Debian)
•	SMB reported OS as Windows 6.1 (masqueraded)
•	SMB Signing disabled, risking MITM/relay attacks
•	Guest access enabled

SCAPY ANALYSIS
Exploring Protocols
	ls() lists Scapy’s known protocols and fields.
	ls(IP) reveals the full IPv4 packet structure, including TTL, proto, src, and dst fields—useful when crafting custom packets.

General Packet Capture
Command:
sniff()
Filtered ICMP Capture
Command:
sniff(iface="br-internal", filter="icmp", count=5)
Captured exactly 5 ICMP packets, stored in paro3.
These showed a successful two-way ping exchange between:
•	10.6.6.1
•	10.6.6.23
Alternate echo-request and echo-reply packets confirmed healthy host communication.
Packet Dissection
Command:
paro3[3]
Displayed a full breakdown of the ICMP echo-reply packet.
Layer Summary
	Ethernet Layer: Source & Destination MAC addresses
	IP Layer: Version 4, TTL 64, ID 10585, src 10.6.6.23, dst 10.6.6.1
	ICMP Layer: Type 0 (echo-reply), code 0, sequence 0x2
	Raw Layer: Payload data (hex + ASCII)
This provided deep visibility into the packet’s structure.
