- 1.0 Networking Concepts 23%
  - 1.3 Summarize cloud concepts and connectivity options.
  - 1.4 Explain common networking ports, protocols, services, and traffic types.
    - Protocols and Ports

    - Internet Protocol (IP) types
      - Traffic types
    - -- Integrated Acronyms --
    - ACL (Access Control List): Rules determining access rights to network
      resources.
    - API (Application Programming Interface): Code allowing software
      applications to communicate.
    - ARP (Address Resolution Protocol): Resolves IP addresses to MAC hardware
      addresses.

  - 1.5 Compare and contrast transmission media and transceivers.
    - Wireless
      - 802.11 standards: Wireless networking standards utilizing radio
        transmission.
      - Cellular: Wireless data transmission via mobile phone networks.
      - Satellite: Internet access via orbiting relay stations.
    - Wired
      - 802.3 standards: IEEE standards defining wired Ethernet specifications.
      - Single-mode fiber (SMF): Fiber carrying single light path long distance.
      - Multimode fiber (MMF): Fiber cable carrying multiple light paths.
      - Direct attach copper (DAC): Copper cable with integrated transceivers.
        - DAC (Direct Attach Copper): Copper cable with integrated transceivers.
        - Twinaxial cable: Copper cable with two inner conductors.
      - Coaxial cable: Cable with inner conductor and outer shield.
      - Cable speeds
      - Plenum cable: Fire-resistant cable for air handling spaces.
    - Transceivers
      - Protocol
        - Ethernet
        - Fibre Channel (FC)
      - Form factors
        - Small form-factor pluggable (SFP): Compact optical transceiver module
          supporting 1Gbps.
          - SFP (Small Form-factor Pluggable): Compact optical transceiver
            module.
        - Quad small form-factor pluggable (QSFP): High-speed fiber transceiver
          supporting 4 channels.
          - QSFP (Quad Small Form-factor Pluggable): High-speed fiber
            transceiver supporting 4 channels.
    - Connector types
      - Subscriber connector (SC): Push-pull square fiber optic connector.
        - SC (Subscriber Connector): Push-pull square fiber optic connector.
      - Local connector (LC): Small form-factor fiber optic connector.
        - LC (Local Connector): Small form-factor fiber optic connector.
      - Straight tip (ST): Bayonet-style twist-and-lock fiber connector.
        - ST (Straight Tip): Bayonet-style twist-and-lock fiber connector.
      - Multi-fiber push on (MPO): Fiber connector terminating multiple strands.
        - MPO (Multifiber Push On): Fiber connector terminating multiple
          strands.
      - RJ11:
        - RJ (Registered Jack): Standard connector interface (e.g., RJ45).
      - RJ45: Standard connector for twisted pair Ethernet.
      - F-type connector: Screw-on connector for coaxial cable.
      - Bayonet Neill–Concelman (BNC): Twist-lock connector for coaxial cables.
        - BNC (Bayonet Neill–Concelman): Twist-lock connector for coaxial
          cables.
    - -- Integrated Acronyms --
    - UPC/APC (Ultra/Angled Physical Contact): Fiber connector polish types.
  - 1.6 Compare and contrast network topologies, architectures, and types.
    - Mesh topology: Network where nodes connect to multiple others.
    - Hybrid topology: Network mixing multiple topology types.
    - Star/hub and spoke: Nodes connecting to central device.
    - Spine and leaf: Datacenter topology reducing latency between servers.
    - Point to point: Direct connection between two nodes.
    - Three-tier hierarchical model: Design separating Core, Distribution, and
      Access.
      - Core layer: High-speed backbone of network hierarchy.
      - Distribution layer: Layer connecting access switches to core.
      - Access layer: Network hierarchy tier connecting end-user devices.
    - Collapsed core: Topology merging core and distribution layers.
    - Traffic flows
      - North-south traffic: Data flow entering or leaving datacenter.
      - East-west traffic: Data flow between servers in datacenter.
    - -- Integrated Acronyms --
    - LAN (Local Area Network): Network within a limited geographic area.
    - WAN (Wide Area Network): Network spanning large geographic distances.
    - PAN (Personal Area Network): Very short range network (Bluetooth).
    - MAN (Metropolitan Area Network): Network spanning a city or campus.
    - MDF (Main Distribution Frame): Central point for network cabling
      termination.
    - IDF (Intermediate Distribution Frame): Cable rack connecting end devices
      to MDF.
    -
  - 1.7 Given a scenario, use appropriate IPv4 network addressing.
    - Public vs. Private
      - APIPA: Self-assigned fallback IP when DHCP fails.
        - APIPA (Automatic Private Internet Protocol Addressing): Self-assigned
          fallback IP when DHCP fails.
      - RFC1918: Standard defining private, non-routable IP ranges.
      - Loopback: IP directing traffic to the local host.
    - Subnetting
      - Variable Length Subnet Mask (VLSM): Subnetting using different mask
        lengths efficiently.
        - VLSM (Variable Length Subnet Mask): Subnetting using different mask
          lengths efficiently.
      - Classless Inter-domain Routing (CIDR): Flexible IP addressing using
        prefix notation.
        - CIDR (Classless Inter-domain Routing): Flexible IP addressing using
          prefix notation.
    - IPv4 address classes
      - Class A: Large network block (1.0.0.0 to 126.x.x.x).
      - Class B: Medium network block (128.0.0.0 to 191.x.x.x).
      - Class C: Small network block (192.0.0.0 to 223.x.x.x).
      - Class D: Address range reserved for multicast traffic.
      - Class E:
  - 1.8 Summarize evolving use cases for modern network environments.
    - Software-defined network (SDN) and Software-defined Wide Area Network
      (SD-WAN)
      - Software-defined network (SDN): Centralized software control of network
        hardware.
      - SD-WAN: Software-based management of WAN connections.
      - SDN (Software-defined Network): Centralized software control of network
        hardware.
      - SD-WAN (Software-defined Wide Area Network): Software-based management
        of WAN connections.
      - Applications aware
      - Zero-touch provisioning: Automated device setup without manual
        intervention.
      - Transport agnostic
      - Central policy management
    - VXLAN: Tunneling protocol extending VLANs over Layer 3.
      - VXLAN (Virtual Extensible LAN): Tunneling protocol extending VLANs over
        Layer 3.
      - Data center interconnect (DCI)
      - Layer 2 encapsualtion
    - Zero trust architecture (ZTA): Security model verifying every access
      request.
      - ZTA (Zero Trust Architecture): Security model verifying every access
        request.
      - Policy-based authentication
      - Authorization
      - Least privilege access
    - Secure Access Secure Edge (SASE)/Security Security Edge (SSE)
      - Secure Access Secure Edge (SASE): Converging WAN and security into cloud
        service.
      - SASE (Secure Access Service Edge): Converging WAN and security into
        cloud service.
    - Infrastructure as code (IaC): Managing infrastructure via definition
      files.
      - IaC (Infrastructure as Code): Managing infrastructure via definition
        files.
      - Automation: Scripting tasks to reduce manual intervention.
        - Playbooks/templates/reusable tasks
        - Upgrades
        - Configuration drift: Systems deviating from baseline settings over
          time.
          - configuration drift/compliance
        - Dynamic inventories
      - Source control
        - Version control
        - Central repository
        - Conflict identification
        - Branching
    - IPv6 addressing: 128-bit addressing system replacing IPv4.
      - Mitigating address exhaustion
      - Compatibility requirements
        - Tunneling
        - Dual stack: Running IPv4 and IPv6 simultaneously.
        - NAT64
- 2.0 Network Implementation 20%
  - 2.1 Explain characteristics of routing technologies.
    - Static routing: Manually configured routing entries by an administrator.
    - Dynamic routing: Routers automatically exchanging path information.
      - BGP: Protocol routing between internet autonomous systems.
        - BGP (Border Gateway Protocol): Protocol routing between internet
          autonomous systems.
      - EIGRP: Cisco routing protocol using bandwidth and delay.
        - EIGRP (Enhanced Interior Gateway Routing Protocol): Cisco routing
          protocol using bandwidth and delay.
      - OSPF: Link-state routing protocol using Dijkstra's algorithm.
        - OSPF (Open Shortest Path First): Link-state routing protocol using
          Dijkstra's algorithm.
    - Route Selection
      - Administrative distance: Metric rating the trustworthiness of routing
        sources.
      - Prefix length
      - Metric
    - Address Translation
      - NAT: Modifying IP addresses in packet headers.
        - NAT (Network Address Translation): Modifying IP addresses in packet
          headers.
      - PAT: Sharing one public IP via multiple ports.
        - PAT (Port Address Translation): Sharing one public IP via multiple
          ports.
    - FHRP: Provides failover for default gateways.
      - FHRP (First Hop Redundancy Protocol): Provides failover for default
        gateways.
    - Virtual IP (VIP): Shared IP address for cluster failover.
      - VIP (Virtual IP): Shared IP address for cluster failover.
    - Subinterfaces
    - -- Integrated Acronyms --
      - RIP (Routing Information Protocol): Distance-vector routing protocol
        using hop count.
  - 2.2 Given a scenario, configure switching technologies and features.
    - VLAN: Logical network segment on physical switch.
      - VLAN (Virtual Local Area Network): Logical network segment on physical
        switch.
      - VLAN database:
      - SVI: Logical layer 3 interface on switch.
        - SVI (Switch Virtual Interface): Logical layer 3 interface on switch.
    - Interface Configuration
      - Native VLAN: VLAN for untagged traffic on trunk ports.
      - Voice VLAN
      - 802.1Q tagging: Trunking protocol tagging frames for VLAN
        identification.
      - Link aggregation: Combining ports to increase bandwidth.
        - LACP (Link Aggregation Control Protocol): Protocol for bundling ports
          into single channel.
      - Speed
      - Duplex
    - Spanning tree: Protocol preventing layer 2 loops.
      - STP (Spanning Tree Protocol): Protocol preventing layer 2 loops.
      - RSTP (Rapid Spanning Tree Protocol): Faster convergence version of
        Spanning Tree Protocol.
    - MTU (Maximum Transmission Unit): Largest data packet size supported by
      interface.
      - Jumbo frames: Ethernet frame larger than standard 1500 bytes.
  - 2.3 Given a scenario, select and configure wireless devices and
    technologies.
    - Channels
      - Channel width: Frequency range used for data transmission.
      - Non-overlapping channels
      - Regulatory Impacts
        - 802.11h: Wi-Fi amendment preventing interference with radar.
    - Frequency Options
      - 2.4GHz
      - 5GHz
      - 6GHz
      - Band steering
    - SSID: Name identifying a wireless network.
      - SSID (Service Set Identifier): Name identifying a wireless network.
      - BSSID: MAC address of a wireless access point.
        - BSSID (Basic Service Set Identifier): MAC address of a wireless access
          point.
      - ESSID: Network name across multiple access points.
        - ESSID (Extended Service Set Identifier): Network name across multiple
          access points.
    - Network types
      - Mesh networks: Wireless nodes acting as repeaters.
      - Ad hoc
      - Point to point
      - Infrastructure
    - Encryption
      - WPA2: Standard Wi-Fi security using AES encryption.
      - WPA3: Latest Wi-Fi security with improved encryption.
      - WPA (Wi-Fi Protected Access): Security standard for wireless networks.
      - WPS (Wi-Fi Protected Setup): Insecure simplified wireless connection
        method.
    - Guest Networks
      - Captive portals: Webpage requiring interaction before network access.
    - Authentication
      - Pre-shared vs. enterprise
      - Pre-shared key (PSK): Password shared by all users for access.
      - PSK (Pre-shared Key): Password shared by all users for access.
    - Antennas
      - Omnidirectional vs. directional
      - Omnidirectional antenna: Antenna radiating signal in all directions
        equally.
    - autonomous vs. Lightweight access point
    -
  - 2.4 Explain important factors of physical installations.
    - Important Installation Implications
      - Locations
        - IDF: Cable rack connecting end devices to MDF.
          - IDF (Intermediate Distribution Frame): Cable rack connecting end
            devices to MDF.
        - MDF: Central point for network cabling termination.
          - MDF (Main Distribution Frame): Central point for network cabling
            termination.
      - Rack size: Standardized width and height units (U).
      - Port-side exhaust/intake
      - Cabling
        - Patch panel: Hardware assembly for organizing cable connections.
        - Fiber distribution panel
      - Lockable
      - Power
        - UPS: Battery backup for power outages.
          - UPS (Uninterruptible Power Supply): Battery backup for power
            outages.
        - PDU: Device distributing electric power to rack equipment.
          - PDU (Power Distribution Unit): Device distributing electric power to
            rack equipment.
        - Power load
        - Voltage
      - Environment Factors
        - Humidity
        - Fire Suppression
        - Temperature
- 3.0 Network Operations 19%
  - 3.1 Explain the purpose of organizational processes and procedures.
    - -- Glossary --
    - Asset inventory: Detailed list of hardware, software, and licenses.
    - IP address management (IPAM): Software tracking IP address allocation
      network-wide.
    - Service-level agreement (SLA): Contract defining expected service
      performance standards.
    - Wireless heat map: Visualizing wireless signal strength and coverage.
    - End-of-life (EOL): Vendor stops selling or marketing a product.
    - End-of-support (EOS): Vendor stops providing updates or technical
      assistance.
    - Decommissioning: Removing assets from service and secure disposal.
    - Change management: Formal process for approving system modifications.
    - -- Integrated Acronyms --
    - AUP (Acceptable Use Policy): Policy defining acceptable use of resources.
    - EOL (End-of-life): Vendor stops selling or marketing a product.
    - EOS (End-of-support): Vendor stops providing updates or technical
      assistance.
    - IPAM (Internet Protocol Address Management): Software tracking IP address
      allocation network-wide.
    - SLA (Service-level Agreement): Contract defining expected service
      performance standards.
  - 3.2 Given a scenario, use network monitoring technologies.
    - -- Glossary --
    - SNMP: Protocol monitoring and managing network devices.
    - Trap (SNMP): Unsolicited alert sent by device to manager.
    - MIB: Database of variables managed by SNMP.
    - Flow data: Statistics on network traffic patterns (NetFlow).
    - Syslog collector: Server gathering log messages from network devices.
    - SIEM: Real-time analysis of security logs/alerts.
    - Port mirroring: Copying switch traffic to monitor port.
    - Network discovery: Identifying devices present on a network.
    - -- Integrated Acronyms --
    - MIB (Management Information Base): Database of variables managed by SNMP.
    - SIEM (Security Information and Event Management): Real-time analysis of
      security logs/alerts.
    - SNMP (Simple Network Management Protocol): Protocol monitoring and
      managing network devices.
  - 3.3 Explain disaster recovery (DR) concepts.
    - -- Glossary --
    - RPO: Max data loss tolerable after disaster.
    - RTO: Max time allowed to restore services.
    - MTTR: Average time to fix a failed device.
    - MTBF: Average time before a component fails.
    - Cold site: Empty backup facility needing equipment setup.
    - Warm site: Partially equipped backup site, not fully active.
    - Hot site: Fully operational backup site ready immediately.
    - -- Integrated Acronyms --
    - DR (Disaster Recovery): Procedures for restoring systems after failure.
    - MTBF (Mean Time Between Failure): Average time before a component fails.
    - MTTR (Mean Time To Repair): Average time to fix a failed device.
    - RPO (Recovery Point Objective): Max data loss tolerable after disaster.
    - RTO (Recovery Time Objective): Max time allowed to restore services.
  - 3.4 Given a scenario, implement IPv4 and IPv6 network services.
    - -- Glossary --
    - DHCP Reservation: Assigning specific IP to specific MAC permanently.
    - Scope: Range of IPs available for DHCP distribution.
    - Relay/IP helper: Forwarding DHCP requests across subnets.
    - SLAAC: IPv6 hosts generating own addresses automatically.
    - DNSSEC: Cryptographic authentication for DNS records.
    - A record: Maps hostname to IPv4 address.
    - AAAA record: Maps hostname to IPv6 address.
    - CNAME record: Alias mapping one hostname to another.
    - MX record: Directs email to domain's mail server.
    - PTR record: Maps IP address to hostname (reverse DNS).
    - Zone transfer: Replicating DNS records between servers.
    - Recursive lookup: DNS server querying others to resolve name.
    - -- Integrated Acronyms --
    - A (Address): DNS record mapping hostname to IPv4 address.
    - CNAME (Canonical Name): Alias mapping one hostname to another.
    - DHCP (Dynamic Host Configuration Protocol): Automates IP address
      assignment to network clients.
    - DNS (Domain Name System): Resolves domain names to IP addresses.
    - DNSSEC (Domain Name System Security Extensions): Cryptographic
      authentication for DNS records.
    - DoH (DNS over HTTPS): Encrypting DNS queries via HTTPS protocol.
    - DoT (DNS over TLS): Encrypting DNS queries via TLS protocol.
    - MX (Mail Exchange): Directs email to domain's mail server.
    - NS (Name Server): Designates authoritative name servers for domain.
    - PTR (Pointer): Maps IP address to hostname (reverse DNS).
    - SLAAC (Stateless Address Autoconfiguration): IPv6 hosts generating own
      addresses automatically.
    - SOA (Start of Authority): DNS record identifying zone's authoritative
      source.
    - TXT (Text): DNS record holding arbitrary text information.
  - 3.5 Compare and contrast network access and management methods.
    - -- Glossary --
    - Site-to-site VPN: Connecting two entire networks securely.
    - Client-to-site VPN: Remote user connecting securely to corporate network.
    - Split tunnel: Routing only specific traffic through VPN.
    - Full tunnel: Routing all traffic through VPN gateway.
    - Jump box/host: Hardened intermediary for accessing sensitive zones.
    - Out-of-band management: Admin traffic using dedicated, separate network
      path.
    - -- Integrated Acronyms --
    - RDP (Remote Desktop Protocol): GUI remote access protocol for Windows.
    - SSH (Secure Shell): Encrypted remote command-line access.
    - VPN (Virtual Private Network): Encrypted tunnel over a public network.
- 4.0 Network Security 14%
  - 4.1 Explain the importance of basic network security concepts.
    - -- Glossary --
    - Encryption: Scrambling data to prevent unauthorized access.
    - PKI: Framework managing digital certificates and keys.
    - IAM: Managing user identities and resource access.
    - MFA: Authentication requiring two or more credential types.
    - SSO: Logging in once to access multiple systems.
    - RADIUS: Server handling authentication for network access.
    - TACACS+: Protocol for AAA services, typically device admin.
    - Least privilege: Granting only minimum necessary access rights.
    - RBAC: Access rights based on user job function.
    - Honeypot: Decoy system luring attackers to detect threats.
    - Risk: Probability of threat exploiting vulnerability.
    - Vulnerability: Security weakness susceptible to exploit.
    - CIA triad: Security model: Confidentiality, Integrity, Availability.
    - -- Integrated Acronyms --
    - CIA (Confidentiality, Integrity, and Availability): Security model.
    - IAM (Identity and Access Management): Managing user identities and
      resource access.
    - MFA (Multifactor Authentication): Authentication requiring two or more
      credential types.
    - PKI (Public Key Infrastructure): Framework managing digital certificates
      and keys.
    - RADIUS (Remote Authentication Dial-in User Service): Server handling
      authentication for network access.
    - RBAC (Role-based Access Control): Access rights based on user job
      function.
    - SAML (Security Assertion Markup Language): XML format exchanging
      authentication data.
    - SSO (Single Sign-on): Logging in once to access multiple systems.
    - TACACS+ (Terminal Access Controller Access Control System Plus): AAA
      protocol.
  - 4.2 Summarize various types of attacks and their impact to the network.
    - -- Glossary --
    - DoS: Attack preventing legitimate access to resources.
    - DDoS: DoS attack from multiple sources simultaneously.
    - VLAN hopping: Attacking by moving between VLANs.
    - ARP poisoning: Corrupting ARP cache to map attacker's MAC.
    - DNS poisoning: Injecting fake DNS records to redirect traffic.
    - Rogue access point: Unauthorized wireless access point on network.
    - Evil twin: Fake access point mimicking a legitimate one.
    - Phishing: Fraudulent emails tricking users into revealing info.
    - Malware: Malicious software harming systems or data.
    - -- Integrated Acronyms --
    - DDoS (Distributed Denial-of-service): DoS attack from multiple sources
      simultaneously.
    - DoS (Denial-of-service): Attack preventing legitimate access to resources.
    - ARP (Address Resolution Protocol): Protocol often targeted for poisoning
      attacks.
    -
  - 4.3 Given a scenario, apply network security features, defense techniques,
    and solutions.
    - -- Glossary --
    - Device hardening: Securing a system by reducing attack surface.
    - NAC: Controlling device admission to the network.
    - Port security: Limiting port access by MAC address.
    - 802.1X: Port-based network access control and authentication.
    - ACL: Rules determining access rights to network resources.
    - Screened subnet: Semi-public zone separating internet and LAN.
    - -- Integrated Acronyms --
    - ACL (Access Control List): Rules determining access rights to network
      resources.
    - NAC (Network Access Control): Controlling device admission to the network.
    - UTM (Unified Threat Management): All-in-one security appliance.
    -
- 5.0 Network Troubleshooting 24%
  - 5.1 Explain the troubleshooting methodology.
    - -- Glossary --
    - Identify the problem: Gather information, symptoms, and changes.
    - Establish a theory: Brainstorm probable causes starting with the obvious.
    - Test the theory: Confirm the cause or escalate if incorrect.
    - Plan of action: Determine steps to fix and assess impact.
    - Implement the solution: Execute the fix or escalate if needed.
    - Verify functionality: Confirm system works and prevent recurrence.
    - Document findings: Record actions, outcomes, and lessons learned.
  - 5.2 Given a scenario, troubleshoot common cabling and physical interface
    issues.
    - -- Glossary --
    - Crosstalk: Signal bleeding between adjacent wires.
    - Interference: External signals disrupting network transmission (EMI/RFI).
    - Attenuation: Loss of signal strength over distance.
    - CRC: Error-detecting code indicating corrupted frames.
    - Runts: Ethernet frame smaller than permitted minimum.
    - Drops: Packets discarded due to congestion or errors.
    - Error disabled: Port disabled by switch due to error condition.
  - 5.3 Given a scenario, troubleshoot common issues with network services.
    - -- Glossary --
    - Network loop: Traffic circulating endlessly between switches.
    - Root bridge selection: Electing main switch in Spanning Tree.
    - Address pool exhaustion: No available IP addresses in DHCP scope.
    - Duplicate IP address: Two devices assigned same IP, causing conflict.
  - 5.4 Given a scenario, troubleshoot common performance issues.
    - -- Glossary --
    - Bottlenecking: Point of congestion limiting overall performance.
    - Throughput capacity: Actual data transfer rate supported by link.
    - Latency: Time delay for data to reach destination.
    - Jitter: Variation in packet arrival time.
    - Channel overlap: Wireless frequencies interfering with each other.
  - 5.5 Given a scenario, use the appropriate tool or protocol to solve
    networking issues.
    - -- Glossary --
    - Protocol analyzer: Tool decoding and displaying network traffic
      (Wireshark).
    - ping: Tool checking network reachability via ICMP.
    - traceroute: Tool showing path packets take to host.
    - nslookup: Tool for querying DNS records.
    - netstat: Tool displaying active network connections.
    - ip/ifconfig: Tool displaying network interface configuration.
    - nmap: Tool for network discovery and vulnerability scanning.
    - Cable tester: Device verifying continuity of copper cabling.
    - Wi-Fi analyzer: Tool visualizing wireless signal strength and channels.
  -
