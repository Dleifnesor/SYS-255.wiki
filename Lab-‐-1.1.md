# Lab 01 Tech Journal - Virtual Firewall and Windows Client Configuration

## Overview
This lab establishes the foundation for building a small enterprise network using Proxmox virtualization platform. The lab involves configuring a pfSense firewall to separate student LANs from the WAN and setting up a Windows workstation for internet connectivity.

## Environment Setup
- **Platform**: Proxmox VE
- **Remote Access**: https://viewportal.champlain.edu (off-campus)
- **Local Access**: https://prox01.cyber.local (on Champlain network)
- **Virtual Machines**: fw01 (pfSense), wks01 (Windows 10)

## Step 1: pfSense Firewall (fw01) Network Configuration

### 1.1 VM Network Adapter Assignment
1. **Access VM Settings** in Proxmox
2. **Configure First Network Adapter (net0)**:
   - Assign to class WAN (e.g., SYS-255-01-WAN)
   - Note the MAC address for interface verification
3. **Configure Second Network Adapter (net1)**:
   - Assign to personal LAN (e.g., SYS-255-01-LAN-yourname)
   - Note the MAC address for interface verification

### 1.2 Power On and Console Access
1. Power on fw01 VM
2. Open web console
3. Login using default pfSense credentials

### 1.3 Interface Assignment
1. Select **Option 1**: Assign Interfaces
2. **Verify MAC addresses** match Proxmox configuration
3. Configuration steps:
   - Do not configure VLANs
   - Assign WAN interface to vtnet0
   - Assign LAN interface to vtnet1
   - Skip optional interfaces (press ENTER)
4. Proceed when prompted

### 1.4 WAN Interface IP Configuration
1. Select **Option 2**: Set Interface IP Address
2. Select **1** for WAN interface
3. Configuration parameters:
   - **DHCP**: No
   - **IP Address**: Your assigned WAN IP (10.0.17.1XX from Canvas)
   - **Subnet Mask**: 24 bits (/24)
   - **Gateway**: 10.0.17.2
   - **DNS**: 10.0.17.2
   - **IPv6**: No
   - **DHCP Server**: No
   - **HTTP GUI**: No (use HTTPS)

### 1.5 LAN Interface IP Configuration
1. Select **Option 2** again
2. Select **2** for LAN interface
3. Configuration parameters:
   - **DHCP**: No
   - **IP Address**: 10.0.5.2 (standard for all students)
   - **Subnet Mask**: 24 bits (/24)
   - **Gateway**: None (press ENTER)
   - **IPv6**: No
   - **DHCP Server**: No
   - **HTTP Revert**: No

## Step 2: Windows Client (wks01) Configuration

### 2.1 Network Adapter Assignment
1. Access wks01 VM settings in Proxmox
2. Assign network adapter to your LAN segment

### 2.2 Hostname Configuration
1. Open **File Explorer**
2. Right-click **"This PC"** → **Properties**
3. Click **"Change Settings"**
4. Click **"Change"** next to computer name
5. Enter: `wks01-yourfirstname`
6. Restart when prompted

### 2.3 User Account Setup
1. Login with champuser (default password from Canvas)
2. Create new local administrator account
3. Switch to new admin account for remainder of lab

### 2.4 Network Configuration
Configure network settings to use pfSense firewall as gateway:
- **IP Address**: Static (in 10.0.5.x range)
- **Gateway**: 10.0.5.2 (pfSense LAN interface)
- **DNS**: 8.8.8.8

## Step 3: pfSense GUI Configuration

### 3.1 Web Interface Access
1. From wks01, navigate to https://10.0.5.2
2. Bypass certificate warnings
3. Login with pfSense credentials

### 3.2 System Wizard Configuration
**General Information**:
- **Hostname**: fw1-yourfirstname
- **Domain**: yourfirstname.local
- **Primary DNS**: 8.8.8.8

**WAN Interface Configuration**:
- **RFC1918 Networks**: Uncheck "Block private networks from entering via WAN"

**User Manager**:
- Set root password (remember it!)

## Step 4: Deliverables and Testing

### Deliverable 1: Firewall Connectivity Test
```bash
# From fw01 console, option 8 for shell
ping champlain.edu
exit
```

### Deliverable 2: Windows PowerShell Commands
```powershell
whoami
hostname
ping -n 1 google.com
ipconfig
```

### Deliverable 3: Web Browsing Test
Navigate to champlain.edu using Chrome browser from wks01.

### Deliverable 4: Network Routing Analysis
```cmd
tracert -h 3 champlain.edu
```

### Deliverable 5: Unfamiliar Technical Terms
Three technical concepts that required research:
1. **Default Gateway**: The router that forwards traffic from a local network to other networks/internet
2. **RFC1918 Networks**: Private IP address ranges (10.x.x.x, 172.16-31.x.x, 192.168.x.x) not routed on internet
3. **MAC Address Verification**: Ensuring physical network adapters match virtual interface assignments

## Network Architecture
```
Internet
    |
[WAN: 10.0.17.1XX]
    |
  fw01 (pfSense)
    |
[LAN: 10.0.5.2]
    |
  wks01 (Windows 10)
```

## Key Learning Outcomes
- Virtual network adapter configuration in Proxmox
- pfSense firewall interface assignment and IP configuration
- Windows hostname and user account management
- Network connectivity troubleshooting using ping and tracert
- Understanding of LAN/WAN separation in enterprise networks

## Troubleshooting Notes
- **MAC Address Mismatch**: Verify Proxmox network assignments match pfSense interface detection
- **No Internet Access**: Check WAN gateway (10.0.17.2) and DNS (8.8.8.8) configuration
- **Certificate Warnings**: Normal for self-signed certificates, safe to bypass for lab environment
- **Interface Assignment**: Ensure vtnet0 = WAN and vtnet1 = LAN based on MAC address verification

## Password Management
**Critical**: Document all passwords used during lab setup:
- pfSense admin password
- Windows local admin password
- Any additional service passwords

## Next Steps
This lab establishes the basic network infrastructure for future labs involving:
- Additional network services
- Advanced firewall rules
- Network monitoring and security tools