# Palo-Alto-Firewall-Labs
Practical Palo Alto Firewall labs covering security policies, NAT, routing, VPN, firewall zones and hands-on configurations.
## 🔬 Lab 01 – Palo Alto Firewall Interfaces and Security Zones

### Objective
Understand how Palo Alto firewall interfaces and security zones are configured to control network traffic.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Concepts Covered
- Layer 2 and Layer 3 interfaces
- Security zone creation
- Interface-to-zone mapping
- Virtual routers
- Management interface

### Key Learning
Security zones group network interfaces based on their security purpose. Security policies use source and destination zones to control traffic between networks.

### Lab Status
Documentation of concepts and lab practice.


---

## 🔬 Lab 02 – Palo Alto Security Policy Configuration

### Objective
Understand how Palo Alto security policies control traffic between different security zones.

### Concepts Covered
- Source Zone and Destination Zone
- Source and Destination IP Addresses
- Application Identification (App-ID)
- Service and Port Configuration
- Security Policy Actions (Allow / Deny)
- Security Policy Rule Evaluation

### Policy Configuration Example

| Parameter | Configuration |
|---|---|
| Rule Name | Trust-to-Untrust |
| Source Zone | Trust |
| Destination Zone | Untrust |
| Source Address | 192.168.2.0/24 |
| Destination Address | Any |
| Application | Web Browsing |
| Service | Application Default |
| Action | Allow |

### Key Learning
- Palo Alto evaluates traffic against security policy rules.
- Traffic is matched using zones, addresses, applications and services.
- App-ID identifies applications regardless of their port when sufficient application information is available.
- Traffic not explicitly allowed is denied by the default security policy.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
Security policy concepts and configuration example documented for learning purposes.


---

## 🔬 Lab 03 – Palo Alto NAT Configuration

### Objective
Understand how Network Address Translation (NAT) works on Palo Alto firewalls to translate source and destination IP addresses.

### Concepts Covered
- Network Address Translation (NAT)
- Source NAT (SNAT)
- Destination NAT (DNAT)
- NAT Rules and Rule Matching
- Original and Translated Packet Addresses
- Security Policy Considerations

### Source NAT Example

| Parameter | Configuration |
|---|---|
| Rule Name | Trust-to-Untrust-SNAT |
| Source Zone | Trust |
| Destination Zone | Untrust |
| Source Address | 192.168.2.0/24 |
| Destination Address | Any |
| Translation Type | Dynamic IP and Port |
| Translated Address | External Interface Address |

**Purpose:** Allows internal users to access external networks using a translated source IP address.

### Destination NAT Example

| Parameter | Configuration |
|---|---|
| Rule Name | Untrust-to-DMZ-DNAT |
| Original Destination | Public IP |
| Translated Destination | Internal Server IP |
| Translation Type | Destination Translation |

**Purpose:** Allows external users to access an internal server through a public IP address.

### Key Learning
- Source NAT translates the source IP address.
- Destination NAT translates the destination IP address.
- NAT rules are evaluated based on original packet attributes.
- Security policies control whether the translated traffic is permitted.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
NAT concepts and configuration examples documented for learning purposes.


---

## 🔬 Lab 04 – Palo Alto Static Routing and Traffic Flow

### Objective
Understand how Palo Alto firewalls use routing tables to forward traffic between different networks.

### Concepts Covered
- Virtual Routers
- Static Route Configuration
- Default Route (0.0.0.0/0)
- Destination-Based Routing
- Next-Hop Configuration
- Routing Table
- Traffic Flow Through Firewall Interfaces

### Static Route Example

| Parameter | Configuration |
|---|---|
| Virtual Router | default |
| Destination | 0.0.0.0/0 |
| Interface | Ethernet1/2 |
| Next Hop | 203.0.113.1 |
| Route Type | Static |

### Traffic Flow
1. A packet enters the firewall through an ingress interface.
2. The firewall identifies the source and destination zones.
3. The routing table determines the outgoing interface and next hop.
4. Security policy determines whether the traffic is permitted.
5. NAT is applied when a matching NAT rule exists.
6. The firewall forwards the packet through the egress interface.

### Key Learning
- Virtual routers maintain routing information.
- Static routes define paths to destination networks.
- Default routes forward traffic when no more specific route exists.
- Routing, NAT and security policies work together to control traffic.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
Static routing concepts and traffic flow documented for learning purposes.


---

## 🔬 Lab 05 – Palo Alto IPsec VPN and IKE Concepts

### Objective
Understand how IPsec VPN provides secure communication between two networks over an untrusted network.

### Concepts Covered
- Site-to-Site IPsec VPN
- IKEv1 and IKEv2
- IKE Phase 1 and Phase 2
- IKE Security Association (IKE SA)
- IPsec Security Association (IPsec SA)
- Diffie-Hellman Key Exchange
- Encryption and Authentication
- Tunnel Interface Configuration

### IKEv1
- Main Mode – 6 messages
- Aggressive Mode – 3 messages
- Quick Mode – 3 messages
- Establishes IKE and IPsec security associations.

### IKEv2
- IKE_SA_INIT – Negotiates security parameters and performs Diffie-Hellman key exchange.
- IKE_AUTH – Authenticates peers and establishes the first Child SA.
- CREATE_CHILD_SA – Creates additional Child SAs or rekeys existing SAs.

### IPsec VPN Components
- IKE Gateway
- IPsec Tunnel
- Tunnel Interface
- Security Zones
- Routing Configuration
- Security Policies

### Key Learning
- IKE establishes and manages secure associations.
- IPsec protects data traffic using encryption and integrity mechanisms.
- Child SAs in IKEv2 protect IPsec traffic.
- Site-to-site VPN securely connects remote networks.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
IPsec VPN concepts and configuration components documented for learning purposes.


---

## 🔬 Lab 06 – Palo Alto High Availability (Active/Passive)

### Objective
Understand how Palo Alto firewalls provide network redundancy using Active/Passive High Availability.

### Concepts Covered
- High Availability (HA)
- Active/Passive Architecture
- HA1 – Control Link
- HA2 – Data Link
- Configuration Synchronization
- Session Synchronization
- Device Priority
- Preemption
- Failover

### HA Components

| Component | Purpose |
|---|---|
| HA1 | Control and heartbeat communication |
| HA2 | Session and state synchronization |
| Device Priority | Helps determine the preferred active firewall |
| Preemption | Allows the preferred device to become active again |

### Active/Passive Working
1. One firewall operates in Active state.
2. The other firewall remains in Passive state.
3. Configuration and session information are synchronized.
4. If the active firewall fails, the passive firewall takes over.
5. Network traffic continues through the newly active firewall, subject to the failover design.

### Key Learning
- HA improves firewall availability.
- HA1 and HA2 serve different purposes.
- Device monitoring helps detect failures.
- Failover reduces service interruption.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
Active/Passive HA concepts and lab design documented for learning purposes.

---

## 🔬 Lab 07 – Palo Alto Virtual Wire and TAP Interfaces

### Objective
Understand different firewall deployment modes and how Palo Alto inspects network traffic.

### Concepts Covered
- Virtual Wire Deployment
- TAP Deployment
- Layer 2 Deployment
- Layer 3 Deployment
- Traffic Inspection
- Interface Pair Configuration
- Security Zone Mapping

### Virtual Wire
- Connects two network segments transparently.
- Does not require Layer 3 IP addressing on the virtual wire interfaces.
- Allows security policies to inspect and control traffic.

### TAP Mode
- Monitors network traffic without being inline.
- Receives mirrored traffic from a network switch.
- Used for visibility and traffic analysis.

### Key Learning
- Virtual Wire provides inline traffic inspection.
- TAP provides passive traffic monitoring.
- Deployment mode determines how the firewall connects to the network.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
Virtual Wire and TAP concepts and deployment configurations documented for learning purposes.


---

## 🔬 Lab 08 – Security Profiles and Threat Prevention

### Objective
Understand how Palo Alto security profiles protect networks from malware, spyware, vulnerabilities and malicious websites.

### Concepts Covered
- Antivirus Profile
- Anti-Spyware Profile
- Vulnerability Protection
- URL Filtering
- WildFire Analysis
- Security Profile Groups
- Applying Security Profiles to Security Policies

### Security Profiles

**1. Antivirus**
- Detects and prevents known viruses and malware in network traffic.

**2. Anti-Spyware**
- Detects spyware and suspicious outbound connections.
- Helps identify command-and-control (C2) traffic.

**3. Vulnerability Protection**
- Protects systems against known vulnerabilities and exploits.

**4. URL Filtering**
- Controls access to websites based on URL categories.
- Helps block malicious or inappropriate websites.

**5. WildFire**
- Analyzes suspicious files to identify unknown malware and threats.

### Security Profile Groups
- Combines multiple security profiles into one group.
- Makes it easier to apply multiple protections to a Security Policy.

### Key Learning
- Security Policies control which traffic is allowed or denied.
- Security Profiles inspect allowed traffic for threats.
- Applying security profiles strengthens firewall protection.

### Lab Environment
- Platform: Palo Alto Networks Firewall
- PAN-OS: 10.0
- Environment: EVE-NG

### Lab Status
Security Profiles and Threat Prevention concepts reviewed and documented for learning purposes.


### 📂 Projects

**Palo Alto Firewall Labs**

A collection of 8 documented labs covering:
- Firewall Interfaces and Security Zones
- Security Policies and NAT
- Static Routing
- IPsec VPN and IKE
- High Availability
- Virtual Wire and TAP
- Security Profiles and Threat Prevention

🔗 [View Palo Alto Firewall Labs](https://github.com/Jahnavi889-svg/Palo-Alto-Firewall-Labs)

