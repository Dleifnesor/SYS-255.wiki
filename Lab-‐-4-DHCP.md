# Lab 04: DHCP Configuration Guide - DanielR.local

## Overview
Configure a Linux DHCP service on dhcp01.DanielR.local to automatically assign IP addresses to network clients.

---

## Prerequisites Setup

### SSH Connection from AD01 to DHCP01
1. **Disable IE Enhanced Security Configuration** on AD01
   - Open Server Manager
   - Click "Local Server" 
   - Click "IE Enhanced Security Configuration: On"
   - Set both Administrator and Users to "Off"

2. **Download and Install PuTTY** (Optional - can use PowerShell SSH)
   - Open Internet Explorer on AD01
   - Navigate to: https://www.putty.org/
   - Download and install PuTTY

3. **Connect to DHCP01**
   ```powershell
   # Option 1: PowerShell SSH
   ssh username@dhcp01.DanielR.local
   
   # Option 2: Use PuTTY with GUI interface
   ```

---

## Step 1: Install DHCP Services

```bash
# Update system packages first
sudo yum update -y

# Install DHCP server package
sudo yum install -y dhcp-server
```

**Command Breakdown:**
- `yum`: Package manager for Rocky Linux
- `install -y`: Install package with automatic "yes" to prompts
- `dhcp-server`: DHCP daemon package

---

## Step 2: Configure DHCP Services

### Backup Original Configuration

```bash
# Switch to root user
sudo -i

# Navigate to DHCP configuration directory
cd /etc/dhcp/

# Backup original configuration file
cp dhcpd.conf dhcpd.conf.bak

# Edit the configuration file
nano dhcpd.conf
```

### DHCP Configuration Content

Replace the contents of `/etc/dhcp/dhcpd.conf` with:

```bash
# DHCP configuration for DanielR.local domain
# Global parameters
option domain-name "DanielR.local";
option domain-name-servers 10.0.5.2;

default-lease-time 600;
max-lease-time 7200;

# Use this to enable / disable dynamic dns updates globally
ddns-update-style none;

# If this DHCP server is the official DHCP server for the local
# network, the authoritative directive should be uncommented.
authoritative;

# Use this to send dhcp log messages to a different log file
log-facility local7;

# Network subnet configuration
subnet 10.0.5.0 netmask 255.255.255.0 {
    range 10.0.5.10 10.0.5.50;
    option routers 10.0.5.1;
    option broadcast-address 10.0.5.255;
    option domain-name-servers 10.0.5.2;
    option domain-name "DanielR.local";
}
```

**Configuration Breakdown:**
- `option domain-name`: Sets domain to "DanielR.local"
- `option domain-name-servers`: DNS server IP (AD01)
- `default-lease-time 600`: Default lease time (10 minutes)
- `max-lease-time 7200`: Maximum lease time (2 hours)
- `authoritative`: This server is the official DHCP server
- `range 10.0.5.10 10.0.5.50`: IP address pool
- `option routers`: Default gateway
- `option broadcast-address`: Network broadcast address

### Save and Exit
- **For nano**: `Ctrl+X`, then `Y`, then `Enter`
- **For vi**: `Esc`, then `:wq`, then `Enter`

---

## Step 3: Start DHCP Services

```bash
# Start the DHCP daemon
systemctl start dhcpd

# Check service status
systemctl status dhcpd

# Enable service to start at boot
systemctl enable dhcpd

# Verify service is enabled
systemctl is-enabled dhcpd
```

**Command Breakdown:**
- `systemctl start`: Start the service immediately
- `systemctl status`: Check if service is running
- `systemctl enable`: Configure service to start at boot
- `systemctl is-enabled`: Verify boot startup configuration

**Expected Output:** Service should show "active (running)" and "enabled"

---

## Step 4: Configure Firewall

```bash
# Check current firewall rules
firewall-cmd --list-all

# Add DHCP service permanently
firewall-cmd --permanent --add-service=dhcp

# Reload firewall to apply changes
firewall-cmd --reload

# Verify DHCP service was added
firewall-cmd --list-all
```

**Command Breakdown:**
- `--permanent`: Makes changes persistent across reboots
- `--add-service=dhcp`: Adds DHCP service (ports 67/68)
- `--reload`: Applies the new configuration

**Expected Output:** DHCP should appear in the services list

### Exit Root Session
```bash
# Exit root session
exit

# Exit SSH session
exit
```

---

## Step 5: Configure Windows 10 Client (WKS01)

### Change to DHCP Configuration

1. **Open Network Settings**
   - Right-click Network icon in system tray
   - Select "Open Network & Internet settings"
   - Click "Change adapter options"

2. **Configure Ethernet Adapter**
   - Right-click "Ethernet" adapter
   - Select "Properties"
   - Double-click "Internet Protocol Version 4 (TCP/IPv4)"
   - Select "Obtain an IP address automatically"
   - Select "Obtain DNS server address automatically"
   - Click "OK" twice

3. **Release and Renew IP**
   ```cmd
   # Open Command Prompt as Administrator
   ipconfig /release
   ipconfig /renew
   ```

---

## Deliverable 1: Verify DHCP Client Configuration

```cmd
# Display detailed IP configuration
ipconfig /all
```

**Expected Results:**
- **DHCP Enabled:** Yes
- **DHCP Server:** 10.0.5.3
- **IP Address:** 10.0.5.10 (first in range)
- **Subnet Mask:** 255.255.255.0
- **Default Gateway:** 10.0.5.1
- **DNS Servers:** 10.0.5.2
- **Primary DNS Suffix:** DanielR.local

📸 **Take screenshot of ipconfig /all output**

---

## Deliverable 2: Check DHCP Server Logs

### SSH back to DHCP01

```bash
# Search for DHCP logs related to WKS01
sudo cat /var/log/messages | grep wks01-DanielR

# Alternative: Check systemd journal
sudo journalctl -u dhcpd | grep -i discover
sudo journalctl -u dhcpd | grep -i offer
sudo journalctl -u dhcpd | grep -i request
sudo journalctl -u dhcpd | grep -i ack
```

**Command Breakdown:**
- `cat /var/log/messages`: Display system log file
- `|`: Pipe operator - sends output to next command
- `grep wks01-DanielR`: Filter for workstation-specific entries
- `journalctl -u dhcpd`: Show logs for DHCP daemon

**Expected Log Entries:**
- DHCPDISCOVER from client MAC address
- DHCPOFFER to client IP
- DHCPREQUEST from client
- DHCPACK confirming lease

📸 **Take screenshot of DHCP log entries showing the 4-way handshake**

---

## Deliverable 3: Wireshark DHCP Capture

### Setup Wireshark Capture on WKS01

1. **Start Wireshark**
   - Open Wireshark as Administrator
   - Select "Ethernet0" interface
   - Start capture

2. **Generate DHCP Traffic**
   ```cmd
   # In Command Prompt as Administrator
   ipconfig /release
   ipconfig /renew
   ```

3. **Apply Wireshark Filter**
   ```
   udp.port == 67 or udp.port == 68
   ```

4. **Analyze the Four DHCP Messages:**
   - **DHCP Discover** (Client → Server, Port 68 → 67)
   - **DHCP Offer** (Server → Client, Port 67 → 68)  
   - **DHCP Request** (Client → Server, Port 68 → 67)
   - **DHCP ACK** (Server → Client, Port 67 → 68)

📸 **Take screenshot showing all 4 DHCP messages in Wireshark**

---

## Deliverable 4: Modify Lease Times

### Update DHCP Configuration

```bash
# SSH to DHCP01 and edit config
sudo nano /etc/dhcp/dhcpd.conf
```

**Change these lines:**
```bash
# Change from:
default-lease-time 600;
max-lease-time 7200;

# Change to:
default-lease-time 3600;    # 1 hour (3600 seconds)
max-lease-time 14400;       # 4 hours (14400 seconds)
```

### Restart DHCP Service

```bash
# Restart DHCP to apply changes
sudo systemctl restart dhcpd

# Verify service is still running
sudo systemctl status dhcpd
```

### Verify Changes on Client

```cmd
# Release and renew to get new lease
ipconfig /release
ipconfig /renew

# Check new lease time
ipconfig /all
```

📸 **Take screenshot of:**
1. Updated dhcpd.conf configuration
2. ipconfig /all showing new lease time

---

## Deliverable 5: Tech Journal - Additional DHCP Exploration

### Three Additional DHCP Features to Explore:

#### 1. DHCP Reservations (Static Assignments)
```bash
# Add to dhcpd.conf
host wks01-DanielR {
    hardware ethernet 00:0c:29:xx:xx:xx;  # Client MAC address
    fixed-address 10.0.5.100;             # Reserved IP
}
```

#### 2. Multiple Subnets/VLANs
```bash
# Add additional subnet
subnet 10.0.6.0 netmask 255.255.255.0 {
    range 10.0.6.10 10.0.6.50;
    option routers 10.0.6.1;
    option domain-name-servers 10.0.5.2;
    option domain-name "DanielR.local";
}
```

#### 3. DHCP Options (NTP, Boot Server)
```bash
# Add custom DHCP options
option ntp-servers 10.0.5.2;
option tftp-server-name "10.0.5.4";
option bootfile-name "pxeboot.bin";
```

### Wireshark Analysis for Each Feature:
- Capture DHCP packets when implementing each feature
- Analyze Option fields in DHCP packets
- Document how different options appear in packet details

📝 **Document findings in tech journal with screenshots**

---

## Troubleshooting Common Issues

### DHCP Service Won't Start
```bash
# Check configuration syntax
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# Check logs for errors
sudo journalctl -u dhcpd -f
```

### Client Not Getting IP
```bash
# Verify firewall allows DHCP
sudo firewall-cmd --list-services | grep dhcp

# Check DHCP service status
sudo systemctl status dhcpd

# Monitor DHCP logs in real-time
sudo tail -f /var/log/messages | grep dhcp
```

### Network Connectivity Issues
```bash
# Verify network interface is up
ip addr show

# Check routing table
ip route show

# Test connectivity to client subnet
ping 10.0.5.1
```

---

## Summary of Files and Services

| Component | Location/Service | Description |
|-----------|------------------|-------------|
| DHCP Config | `/etc/dhcp/dhcpd.conf` | Main DHCP configuration file |
| DHCP Service | `dhcpd` | DHCP daemon service |
| Logs | `/var/log/messages` | System log containing DHCP entries |
| Firewall | `firewall-cmd` | Controls access to DHCP ports 67/68 |
| Client Config | Network adapter properties | Windows DHCP client settings |

**Key Ports:**
- **67/UDP**: DHCP Server port
- **68/UDP**: DHCP Client port

This lab demonstrates the core DHCP process and how it simplifies network management by automatically configuring client network settings!