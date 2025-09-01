# SYS255 Tech Journal - Lab 01
Daniel Rosenfield

## Lab Overview: Virtual Firewall and Windows Client Configuration
Building foundation for small enterprise network using Proxmox platform with pfSense firewall and Windows workstation.

## Lab Deliverables

### Deliverable 1: Router Ping Test (3 points)
**Task**: Ping from fw01 to champlain.edu
- Select option 8 for shell access on fw01
- Execute: `ping -c 1 champlain.edu`

successful ping results
<img width="803" height="154" alt="image" src="https://github.com/user-attachments/assets/5dfc3ce2-68ca-4467-bed7-6b9f6fdbb49b" />



### Deliverable 2: PowerShell Commands on wks01 (2 points)
**Commands**:
```powershell
whoami
hostname  
ping -n 1 google.com
ipconfig
```
outputs in PowerShell on wks01
<img width="1207" height="406" alt="image" src="https://github.com/user-attachments/assets/7a73a281-f677-4be2-a2ae-805eff1751cf" />

### Deliverable 3: Web Navigation (2 points)
champlain.edu using Chrome on wks01
<img width="1460" height="635" alt="image" src="https://github.com/user-attachments/assets/a80eb059-291b-4e60-bedd-7ebd04ad44e1" />

### Deliverable 4: Traceroute Analysis (1 point)
- Command: `tracert -h 3 champlain.edu`
packet routing from private LAN to WAN 
<img width="1359" height="343" alt="image" src="https://github.com/user-attachments/assets/3c9ed43b-c494-4485-8b0f-6d0970d38db7" />

### Deliverable 5: Technical Reflection (1 point)
**Unfamiliar Terms/Concepts:**

1. **pfSense Firewall**: Open-source firewall/router software providing network security and routing between LAN/WAN segments.

2. **Interface Assignment**: Process of mapping physical network adapters to logical network roles (WAN/LAN) using MAC address identification.

3. **RFC1918 Networks**: Private IP address ranges (10.x.x.x, 192.168.x.x, 172.16-31.x.x) used for internal networks, normally blocked on WAN interfaces.

## Key Configuration Details

### fw01 pfSense Setup
- **WAN Interface**: Student-assigned IP (10.0.17.1XX/24)
- **WAN Gateway**: 10.0.17.2
- **LAN Interface**: 10.0.5.2/24 (standard for all students)
- **DNS**: 8.8.8.8
- **Hostname**: fw1-firstname.firstname.local

### wks01 Windows Client
- **Hostname**: wks01-firstname
- **Network**: Connected to student LAN segment
- **Admin Account**: Local administrator created for lab access

### Network Topology
```
[wks01] --> [fw01 LAN: 10.0.5.2] --> [fw01 WAN: 10.0.17.1XX] --> [Internet]
```

## Technical Terms Deep Dive

### 1. Default Gateway
**Definition**: Router interface forwarding traffic to other networks when no specific route exists.
**Importance**: Enables internet access from private networks; single point for inter-network communication.
**Lab Context**: fw01 serves as default gateway for wks01 workstation.

### 2. MAC Address Verification
**Purpose**: Ensures correct physical-to-logical interface mapping in virtualized environments.
**Process**: Match Proxmox network adapter MACs to pfSense interface MACs (vtnet0/vtnet1).
**Critical**: Incorrect mapping results in no network connectivity.

### 3. Subnet Masking (/24)
**Technical**: 255.255.255.0 netmask providing 254 usable host addresses.
**Network Design**: Separates student LANs while maintaining consistent addressing scheme.
**Security**: Isolates student networks from each other via firewall rules.

## Security Configurations
- HTTPS-only web interface access
- Private network blocking disabled on WAN (lab requirement)
- Root password protection
- Network segmentation between students

## Troubleshooting Notes
- Verify MAC address matching for interface assignment
- Confirm WAN IP assignment matches Canvas network sheet
- Ensure Chrome bypasses certificate warnings for fw01 GUI
- Check DNS resolution if internet access fails

---
**Course**: SYS255 - System Administration  
**Platform**: Proxmox with pfSense/Windows 10  
**Network**: 10.0.17.0/24 (WAN), 10.0.5.0/24 (LAN)