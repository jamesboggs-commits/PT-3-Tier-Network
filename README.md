# Enterprise 3-Tier Network Infrastructure

## 📌 Project Overview
This project simulates a secure, three-tier enterprise network for a multi-floor county courthouse using Cisco Packet Tracer. \
It demonstrates hierarchical network architecture, redundancy, HSRP, VLANs, RADIUS, QoS, EtherChannel, NAT/PAT, DHCP, DNS, SNMP, and network device hardening. 

### Key Features & Technologies
* **Architecture:** Three-tier (Edge, Core, Distribution/Access)
* **Routing Protocols:** OSPF, HSRP, BGP
* **Segmentation:** 15+ Departmental VLANs with VLSM subnetting
* **Services:** Centralized DHCP , DNS, RADIUS, Web Server
* **Security & Control:** Port security, Native VLAN isolation, Passive interfaces, SSH management, SNMP, CDP, MAC address filtering, dynamic ARP inspection.

### Important Notes:
* Password "cisco" is used for every switch, router, firewall, and WAP in this demonstration.
* This will likely be my first and last project done in packet tracer.

---

## 📐 Network Diagrams

<details open>
<summary><b> Full Topology Overview</b></summary>
<br>
<img src="images/logical-topology.png" alt="Logical Topology Overview" width="100%">
</details>

<details>
<summary><b> Basement (ISPs, edge, core, distribution, and oem)</b></summary>
<br>
<img src="images/basement.png" alt="Basement" width="100%">
</details>

<details>
<summary><b> Floor 1 </b></summary>
<br>
<img src="images/floor1.png" alt="Floor 1" width="100%">
</details>

<details>
<summary><b> Floor 2 </b></summary>
<br>
<img src="images/floor2.png" alt="Floor 2" width="100%">
</details>

<details>
<summary><b> Floor 3 </b></summary>
<br>
<img src="images/floor3.png" alt="Floor 3" width="100%">
</details>

### Device Roles
* **`Edge-Firewall1`, `Edge-Firewall2`:** Enforce the outer firewall boundary with stateful inspection.
* **`Edge-Router1`, `Edge-Router2` (Edge / Core-Transit):** Handle WAN handoff, NAT, routing.
* **`L3Sw-Dist1`, `L3Sw-Dist2`:** Redundant distribution/backbone switches handling North-South traffic and server connections.
* **`Sw1-Basement`, `Sw2-Basement`, `Sw-Floor1`, `Sw-Floor2`, `Sw1-Floor3`, `Sw2-Floor3`:** Layer 2 access switches providing connectivity for workstations, VoIP phones, printers, IoT, and wireless access points.
* **`CyberObserver`:** Centralized monitoring/security appliance collecting SNMP traps, telemetry, and device logs across the network.
* **`NOC Workstation`:** Dedicated management terminal on the Management VLAN (`VLAN 99`) used for SNMP monitoring, SSH administration, and incident triage.


---

## 📊 VLAN & IP Subnetting Scheme

| VLAN ID | Department           | Subnet Address | Mask | CIDR | Usable Hosts | Usable Host Range | Default Gateway |
| :---:  | :---                  | :---           | :--- | :---: | :---:       | :---              | :--- |
| **10** | Emergency Management  | 10.10.10.0 | 255.255.255.224 | /27 | 30 | 10.10.10.1 - 10.10.10.30 | 10.10.10.1 |
| **20** | Assessor's Office     | 10.10.20.0 | 255.255.255.224 | /27 | 30 | 10.10.20.1 - 10.10.20.30 | 10.10.20.1 |
| **21** | Collector's Office    | 10.10.21.0 | 255.255.255.224 | /27 | 30 | 10.10.21.1 - 10.10.21.30 | 10.10.21.1 |
| **22** | Coroner's Office      | 10.10.22.0 | 255.255.255.240 | /28 | 14 | 10.10.22.1 - 10.10.22.14 | 10.10.22.1 |
| **23** | County Clerk's Office | 10.10.23.0 | 255.255.255.224 | /27 | 30 | 10.10.23.1 - 10.10.23.30 | 10.10.23.1 |
| **24** | Janitorial            | 10.10.24.0 | 255.255.255.240 | /28 | 14 | 10.10.24.1 - 10.10.24.14 | 10.10.24.1 |
| **30** | Circuit Clerk         | 10.10.30.0 | 255.255.255.224 | /27 | 30 | 10.10.30.1 - 10.10.30.30 | 10.10.30.1 |
| **31** | Juvenile Office       | 10.10.31.0 | 255.255.255.224 | /27 | 30 | 10.10.31.1 - 10.10.31.30 | 10.10.31.1 |
| **40** | Judge Chambers        | 10.10.40.0 | 255.255.255.240 | /28 | 14 | 10.10.40.1 - 10.10.40.14 | 10.10.40.1 |
| **41** | Judge Secretaries     | 10.10.41.0 | 255.255.255.240 | /28 | 14 | 10.10.41.1 - 10.10.41.14 | 10.10.41.1 |
| **42** | Courtrooms            | 10.10.42.0 | 255.255.255.224 | /27 | 30 | 10.10.42.1 - 10.10.42.30 | 10.10.42.1 |
| **43** | Prosecuting Attorney  | 10.10.43.0 | 255.255.255.224 | /27 | 30 | 10.10.43.1 - 10.10.43.30 | 10.10.43.1 |
| **50** | Servers               | 10.10.50.0 | 255.255.255.224 | /27 | 30 | 10.10.50.1 - 10.10.50.30 | 10.10.50.1 |
| **60** | Guest Wi-Fi           | 192.168.0.0 | 255.255.254.0  | /23 | 510 | 192.168.0.1 - 192.168.1.254 | 192.168.0.1 |
| **97** | Printers              | 10.10.97.0 | 255.255.255.224 | /27 | 30 | 10.10.97.1 - 10.10.97.30 | 10.10.97.1 |
| **98** | Voice VLAN (VoIP)     | 10.10.98.0 | 255.255.255.0   | /24 | 254 | 10.10.98.1 - 10.10.98.254 | 10.10.98.1 |
| **99** | Management VLAN       | 10.10.99.0 | 255.255.255.224 | /27 | 30 | 10.10.99.1 - 10.10.99.30 | 10.10.99.1 |

### Infrastructure, Transit & Loopbacks

| Link | Subnet | Mask | CIDR | Assigned IPs | Notes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Edge-Firewall1 to Edge-Router1** | 10.255.0.0 | 255.255.255.252 | /30 | `.1` (FW1), `.2` (R1) | Point-to-point routed link |
| **Edge-Firewall2 to Edge-Router2** | 10.255.0.4 | 255.255.255.252 | /30 | `.5` (FW2), `.6` (R2) | Point-to-point routed link |
| **Failover Edge-Firewall1 to Edge-Router2** | 10.255.0.8 | 255.255.255.252 | /30 | `.9` (FW1), `.10` (R2) | Diagonal failover path |
| **Failover Edge-Firewall2 to Edge-Router1** | 10.255.0.12 | 255.255.255.252 | /30 | `.13` (FW2), `.14` (R1) | Diagonal failover path |
| **Edge-Router1 to L3Sw-Dist1** | 10.255.0.16 | 255.255.255.252 | /30 | `.17` (R1), `.18` (Dist1) | Point-to-point routed link |
| **Edge-Router2 to L3Sw-Dist2** | 10.255.0.20 | 255.255.255.252 | /30 | `.21` (R2), `.22` (Dist2) | Point-to-point routed link |
| **Failover Edge-Router1 to L3Sw-Dist2** | 10.255.0.24 | 255.255.255.252 | /30 | `.25` (R1), `.26` (Dist2) | Diagonal failover path |
| **Failover Edge-Router2 to L3Sw-Dist1** | 10.255.0.28 | 255.255.255.252 | /30 | `.29` (R2), `.30` (Dist1) | Diagonal failover path |
| **Infrastructure Loopbacks** | 10.255.1.0 | 255.255.255.0 | /24 | `.1`–`.6` (`/32` per node) | OSPF router IDs and management/SNMP source anchors |

### Summarization, FHRP & WAN Notes

> **Addressing & Design Notes:** Departmental VLANs mirror their VLAN IDs in the third octet (`10.10.x.x`) for readability, trading off clean OSPF and WAN route summarization across noncontiguous gaps (10, 20-24, 30-31, 40-43, 50, and 97-99). Point to point transit links and loopbacks are isolated in `10.255.0.0/16` across the redundant firewall, router, and distribution switch pairs, including primary and diagonal failover `/30` links, so routing adjacencies stay out of user broadcast domains, while `VLAN 60` (`192.168.0.0/23`) remains segregated for guest and attorney Wi Fi.

## 🛠️ Configuration & Implementation

<details>
<summary><h3>Sw-Floor1 </h3></summary>
<br>
  
### 1. Naming & Security Implementation
```ciscolike
hostname Sw-Floor1
banner login # Warning! Authorized personnel only!" #
service password-encryption
enable secret cisco
line con 0
password cisco
login
line vty 0 15
password cisco
login
exit

spanning-tree portfast bpduguard default
int range fa0/1-24, g0/1-2
spanning-tree portfast
exit

username cisco privilege 15 secret cisco
crypto key generate rsa label SSH-KEY
2048


```
### 2. Create VLANs and Assign Ports
```ciscolike
vlan 20
name Assessor
vlan 21
name Collector
vlan 22
name Coroner
vlan 23
name County Clerk
vlan 24
name Janitorial
vlan 60
name GuestWiFi
vlan 97
name Printers
vlan 98
name Voice
vlan 99
name Management

int range fa0/1-2, fa0/4-8, fa0/10-14, fa0/16-18, fa0/19, fa0/21
switchport voice vlan 98
int range fa0/1-2, fa0/4-6
switchport access vlan 20
int range fa0/7-8, fa0/10-12
switchport access vlan 22
int range fa0/13-14, fa0/16-18
int range fa0/3, fa0/9, fa0/15
switchport access vlan 97
int range fa0/23-24
switchport access vlan 60

int vlan 99
ip address 10.10.99.1 255.255.255.224
exit

int range fa0/1-24, g0/1-2
no shut
exit

```
### 3. Configure Trunking
```ciscolike
int range g0/1-2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 20,21,22,23,24,60,98,99,999
switchport nonegotiate
```
### 4. Configure Port Security
Note: By default, every switchport is in dynamic mode. If a switchport is in dynamic mode, the first command throws an error. This means we do these commands after we've set every port to either access or trunk mode.
```ciscolike
int range fa0/1-24, g0/1-2
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
```
</details>


## 💭 Thoughts & Considerations

### 1. Office of Emergency Management access & redundancy
When designing this section of the topology, I assumed that this office conducts emergency operations and that it needs to be connected to the outside world at all times. 
The devices in this office are split between two access switches. If one switch goes down, half the phones and computers stay up. \
I might have used Cisco StackWise in a real-world implementation to simplify management, but Cisco Packet Tracer does not support this feature. \
(Note: I could have totally done this for every floor, but this is a county courthouse. It doesn't get implemented due to budget constraints LOL.)

### 1.1 Floor 3 access & redundancy
While finalizing the amount of devices that would be on floor 3, I realized there would be too many to stuff onto one access switch. I figured if I have two switches on this floor, I may as well split devices evenly across them for redundancy.

### 2. Patch panels and wall mounts
Another failing of Cisco Packet Tracer is that it does not allow the option for a single port wall mount. \
For this project, we will pretend that all of the wall mounts in the Juvenile office space, Prosecuting Attorney office space, Judge Secretaries, and Judges' Chambers are all single port wall mounts. I make this decision because these are rooms where only one person will be working with no future expansion, and a patch panel with few empty patches just looks cleaner. 

### 3. Naming convention
It might look a little jank in the way that I've named my devices, but here's a small explanation \
A = Assessor \
Col = Collector \
CoC = County Clerk \
CiC = Circuit Clerk \
Cor = Coroner \
Jan = Janitor \
J = Juvenile \
Ju = Judge \
Sec = Judge Secretary \
PA = Prosecuting Attorney

### 4. IoT
I wanted to have an IoT VLAN specifically for things like cameras, keycards, smart thermostats, and auto-locking doors, which would be super cool, but there is none of that in packet tracer. Maybe I'll do that in another project. 

### 5. Criminal Justice Information Systems (CJIS) Compliance Note
This Packet Tracer lab models logical network segmentation (VLANs, Layer 3 routing, ACLs, port security, basic SSH/management controls, and syslog/SNMP paths) for the third-floor court environment, but it does not constitute CJIS compliance. Real-world CJIS security requires validated cryptography (such as FIPS 140-3 / AES-256), MFA and identity governance, centralized audit logging and retention, endpoint protections, physical/media security, and formal CJIS Systems Agency (CSA) authorization and auditing.

### 6. SSH configuration
When I started this project, I had no idea how nitty gritty ssh configuration can get. Most of this information is brand new to me. I will be doing some troubleshooting to figure out which commands of this sample production ssh configuration actually work in my version of packet tracer.
```ciscolike
ip domain name courthouse.local
crypto key generate rsa general-keys label SSH-KEY modulus 4096

ip ssh version 2
ip ssh rsa keypair-name SSH-KEY
ip ssh dh min size 4096
ip ssh time-out 60
ip ssh authentication-retries 3
ip ssh source-interface Loopback0
ip ssh logging events

ip ssh server algorithm encryption aes256-ctr
ip ssh server algorithm mac hmac-sha2-512 hmac-sha2-256
ip ssh server algorithm kex diffie-hellman-group16-sha512
ip ssh server algorithm hostkey rsa-sha2-512 rsa-sha2-256
ip ssh server algorithm publickey rsa-sha2-512 rsa-sha2-256

line vty 0 15
 transport input ssh
 transport output none
 exec-timeout 5 0
 exit
```

### 6. Court TV limitation
Packet Tracer TV's have only coaxial connections, so regular PC's are being used as a stand-in.
Packet Tracer's built-in TV only supports a coaxial connection, so Ethernet PCs are used as stand-ins for modern AV-over-IP endpoints (which in a real courthouse would also have IGMP snooping enabled on the switch for multicast video).
