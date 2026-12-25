---
author: Justin Bealer
date created: Saturday, September 12th 2026, 12:37:10 pm
date modified: Sunday, September 20th 2026, 10:44:46 pm
description:
tags:
  unsorted
  technology
  applied-science
---

Protocols: Rules governing data exchange between network devices.

Connection-Oriented: Establishes session before data transfer (Reliable).
Connectionless: Sends data without established session (Unreliable/Fast).
Stateful: Retains information about session status (e.g., TCP). Stateless: No
session information retained between requests (e.g., UDP, HTTP).

Ports: Logical endpoints for identifying specific processes.

Well-known Ports (0-1023): Reserved for system services (HTTP, FTP). Registered
Ports (1024-49151): Assigned to user processes/applications. Dynamic/Private
Ports (49152-65535): Ephemeral ports for client sessions.

File Transfer Protocol (FTP): Unencrypted file transfer using ports 20/21. File
Transfer Protocol (FTP) Port: 20/21 TCP FTP Port 21: is the control port FTP
Port 20: is used to transfer files. Secure File Transfer Protocol (SFTP): Secure
file transfer using SSH on port 22. Secure File Transfer Protocol (SFTP) Port:
22 TCP Secure Shell (SSH): Encrypted remote command-line access on port 22.
Secure Shell (SSH) Port: 22 TCP Telnet: Unencrypted remote command-line
communication on port 23. Telnet Port: 23 TCP Telnet replaced by: SSH for secure
remote access. Simple Mail Transfer Protocol (SMTP): Sends email messages using
port 25. Simple Mail Transfer Protocol (SMTP) Port: 25 TCP Domain Name System
(DNS): Resolves domain names to IP addresses (port 53). Domain Name System (DNS)
Port: 53 UDP Dynamic Host Configuration Protocol (DHCP): Automates IP address
assignment (ports 67/68). Dynamic Host Configuration Protocol (DHCP) Port: 67/68
Trivial File Transfer Protocol (TFTP): Simple file transfer without
authentication (port 69). Trivial File Transfer Protocol (TFTP) Port: 69 UDP
Hypertext Transfer Protocol (HTTP): Transmits unencrypted web data on port 80.
HyperText Transfer Protocol (HTTP) Port: 80 TCP Hypertext Transfer Protocol
Secure (HTTPS): Secure, encrypted web browsing on port 443. HyperText Transfer
Protocol Secure (HTTPS) Port: 443 TCP HTTPS Uses: to SSL/TLS to secure web
pages. Network Time Protocol (NTP): Synchronizes clocks on network devices (port
123). Network Time Protocol (NTP) Port: 123 UDP Simple Network Management
Protocol (SNMP): Monitors and manages network devices (ports 161/162). Simple
Network Management Protocol (SNMP) Port: 161/162 Lightweight Directory Access
Protocol (LDAP): Queries and manages distributed directory information (port
389). Lightweight Directory Access Protocol (LDAP) Port: 389 UDP Server Message
Block (SMB): Network file and printer sharing (port 445). Server Message Block
(SMB) Port: 445 Syslog: Standard protocol for system log messages (port 514).
Syslog Port: 514 Simple Mail Transfer Protocol Secure (SMTPS): Secure email
submission using port 587. Simple Mail Transfer Protocol Secure (SMTPS) Port:
587 TCP Lightweight Directory Access Protocol over SSL (LDAPS): Secure directory
access on port 636. Lightweight Directory Access Protocol over SSL (LDAPS) Port:
636 Structured Query Language (SQL Server): Microsoft database communication
using port 1433. Structured Query Language (SQL) Server Port: 1433 TCP Remote
Desktop Protocol (RDP): GUI-based remote access on port 3389. Remote Desktop
Protocol (RDP) Port: 3389 TCP RDP is proprietary: to Microsoft Windows Session
Initiation Protocol (SIP): Manages multimedia communication sessions (ports
5060/5061). Session Initiation Protocol (SIP) Port: 5060/5061 Session
Management: Setup, modification, and teardown of calls.
