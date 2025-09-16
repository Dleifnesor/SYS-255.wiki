# Tech Journal - Lab03: Linux Configuration (RockyOS)

**Objective:** Configure RockyOS system (dhcp01) and integrate with existing Windows domain infrastructure  
**Environment:** Heterogeneous network with Windows and Linux systems

## Pre-Lab Setup
- **Prerequisites:** Lab02 completed (AD DS and DNS functional)
- **New System:** dhcp01 (RockyOS) 
- **Integration:** Linux system in Windows domain environment

## Initial System Configuration (dhcp01)

### VM Setup
- **System:** RockyOS (Open Source Linux Distribution)
- **VM Name:** dhcp01
- **Network:** Internal LAN segment
- **Snapshot:** Created before configuration changes

### Network Configuration
**Settings Applied:**
- **IP Address:** 10.0.5.3/24
- **Gateway:** 10.0.5.2
- **DNS:** 10.0.5.5 (pointing to ad01)
- **Search Domain:** DanielR.local
- **Hostname:** dhcp01-DanielR

**Configuration Method:**
- Used `nmtui` (Network Manager Text User Interface)
- Alternative: command-line network configuration

### User Management

#### Privileged User Creation
- **Username:** SSnape
- **Group:** wheel (Linux equivalent of Windows Administrators)
- **Purpose:** Administrative tasks without using root directly
- **Security Principle:** Named accounts for accountability

**Key Commands:**
```bash
# Add user to wheel group
usermod -aG wheel SSnape

# Verify group membership
groups SSnape
```

## Network Testing and Connectivity

### Connectivity Validation
**Test Commands:**
```bash
ping google.com      # External connectivity
ping ad01            # Domain controller
ping fw01            # Firewall/gateway
```

**Expected Results:**
- All pings should succeed
- Demonstrates proper network configuration
- Confirms DNS resolution working

## DNS Integration

### DNS Records on ad01
**Added Records:**
1. **A Record:** dhcp01-DanielR → 10.0.5.3
2. **PTR Record:** 10.0.5.3 → dhcp01-DanielR.DanielR.local

**Configuration Location:**
- **Forward Zone:** DanielR.local
- **Reverse Zone:** 5.0.10.in-addr.arpa

### DNS Testing
**From WKS01:**
```cmd
ping dhcp01          # Should resolve using short hostname
```

<img width="492" height="265" alt="image" src="https://github.com/user-attachments/assets/d0fed54b-17eb-43b7-a898-59c074879523" />

- Tests domain integration
- Verifies DNS search domain functionality

## Remote Access Configuration

### SSH Access
**Connection Method:**
- **From:** wks01 (Windows 10)
- **To:** dhcp01 (Linux)
- **Client:** Built-in Windows 10 SSH client
- **Protocol:** Secure Shell (SSH)

**Command:**
```cmd
ssh SSnape@dhcp01
```

<img width="893" height="219" alt="image" src="https://github.com/user-attachments/assets/e2a98f1c-167d-4602-a06c-910205041730" />

**Security Benefits:**
- Encrypted communication
- Remote system management
- Industry standard for Linux administration

## Linux Command Line Fundamentals

### Navigation Commands
```bash
pwd                   # Present Working Directory
cd /home             # Change to /home directory  
cd ..                # Navigate to parent directory (relative)
ls -l                # Long listing format
cd ~                 # Return to home directory (~/ shortcut)
mkdir sys255         # Create directory
cd sys255           # Navigate to created directory
```

### File System Hierarchy
```bash
man hier             # Manual page for file system hierarchy
```
**Key Directories:**
- `/` - Root directory
- `/home` - User home directories
- `/etc` - Configuration files
- `/var` - Variable data files
- `/usr` - User programs and utilities

### Privilege Management

#### Sudo Command Usage
```bash
# Attempt package installation (should fail as regular user)
dnf install tree

# Use sudo for single privileged command
sudo dnf install tree

# Check group membership
groups

# Become root for extended session
sudo -i
whoami               # Should show "root"
exit                 # Return to regular user
exit                 # Close SSH session
```

**Security Model:**
- **wheel group** = Linux administrator group
- **sudo** = temporary privilege escalation
- **sudo -i** = extended root session

## Command History and Security

### History Commands
```bash
history              # Display command history
history | head -10   # Show first 10 commands
```

### Hidden Files
```bash
ls                   # Normal file listing
ls -la              # List all files including hidden (. prefixed)
cat .bash_history   # View command history file
```

### History Security Implications

**Advantages (Pros):**
- **Audit Trail:** Track user activities
- **Troubleshooting:** Review previous commands
- **Efficiency:** Reuse complex commands
- **Learning:** See what others have done

**Disadvantages (Cons):**
- **Password Exposure:** Accidentally typed passwords stored
- **Sensitive Data:** Commands with confidential information
- **Attack Vector:** Malicious users can see previous activities
- **Privacy Concerns:** Complete command history visible

### History Management
```bash
history -c           # Clear current session history
> ~/.bash_history    # Clear history file
unset HISTFILE       # Disable history for session
```

## New Linux Commands Explored

### Command 1: `tree`
```bash
man tree
tree                 # Display directory structure as tree
tree -L 2            # Limit depth to 2 levels
tree -a              # Show hidden files
```
**Purpose:** Visual directory structure display

### Command 2: `systemctl`
```bash
man systemctl
systemctl status sshd        # Check SSH service status
systemctl list-units        # List all active units
systemctl --failed           # Show failed services
```
**Purpose:** System and service management (systemd)

### Command 3: `journalctl`
```bash
man journalctl
journalctl -u sshd          # View SSH service logs
journalctl -f               # Follow logs in real-time
journalctl --since today    # Today's logs
```
**Purpose:** Query systemd journal logs

## Key Learning Points

### Linux vs Windows Concepts
| Linux | Windows | Purpose |
|-------|---------|---------|
| wheel group | Administrators | Local admin rights |
| sudo | Run as Administrator | Privilege escalation |
| SSH | RDP/PSRemoting | Remote access |
| man pages | Help system | Documentation |

### Security Best Practices
1. **Named Accounts:** Avoid using root directly
2. **Sudo Usage:** Temporary privilege escalation
3. **History Management:** Be aware of command logging
4. **SSH Keys:** Consider key-based authentication (future)

### File System Understanding
- **Absolute Paths:** Start with `/`
- **Relative Paths:** Based on current location
- **Home Directory:** `~` shortcut
- **Hidden Files:** Start with `.`

## Integration with Windows Environment

### Heterogeneous Benefits
- **DNS Integration:** Linux system resolves via Windows DNS
- **Remote Management:** SSH from Windows clients
- **Network Services:** DHCP service (future lab preparation)
- **Mixed Authentication:** Potential domain integration
- **Domain Environment:** DanielR.local domain with mixed OS infrastructure

## Lab Deliverables Status

- [ ] **Deliverable 1:** Screenshot of successful pings (google.com, ad01, fw01)

<img width="851" height="477" alt="image" src="https://github.com/user-attachments/assets/f7436b0f-4c5b-4fe2-80e0-4a99e21949c9" />

- [ ] **Deliverable 2:** Screenshot of ping to dhcp01 using short hostname from WKS01

<img width="583" height="274" alt="image" src="https://github.com/user-attachments/assets/f31b461c-dfc2-4b5d-b280-c6bcbe5c0639" />


- [ ] **Deliverable 3:** Screenshot of successful SSH session from WKS01

<img width="718" height="203" alt="image" src="https://github.com/user-attachments/assets/1119926e-c352-4228-a1ac-e6a803403aa5" />


- [ ] **Deliverable 4:** First 10 commands from history output

<img width="371" height="176" alt="image" src="https://github.com/user-attachments/assets/82b9d72d-8cc0-472b-8f67-f928e66d5436" />


- [ ] **Deliverable 5:** Bash history security analysis (pro/con + clear command)

one benefit is the ability to see which user accessed the terminal, but improper permissions could allow an actor to see the exact commands used on a system.

- [ ] **Deliverable 6:** Submission guidelines compliance

- [ ] **Deliverable 7:** Tech Journal entry with 3 new commands

## Troubleshooting Notes

### Common Issues
- **Network:** Ensure DNS points to ad01 for domain resolution
- **SSH:** Verify sshd service is running on dhcp01
- **sudo:** User must be in wheel group for privilege escalation
- **History:** May need to logout/login for .bash_history to appear

### Verification Commands
```bash
# Network troubleshooting
ip addr show         # Show IP configuration
ping -c 4 8.8.8.8   # Test external connectivity
nslookup ad01        # Test DNS resolution

# SSH troubleshooting  
systemctl status sshd    # Check SSH service
ss -tlnp | grep :22     # Verify SSH port listening

# User/permissions troubleshooting
id                      # Show user ID and groups
sudo -l                 # List sudo privileges
```

## Reflection

### What Went Well
- [Document your successes]
- [Note any particularly smooth configurations]

### Challenges Encountered
- [Document any issues and resolutions]
- [Note learning curve items]

### Skills Developed
- Linux system configuration
- Network integration (heterogeneous environment)
- SSH remote access setup
- Command line navigation
- User and privilege management
- DNS record management (integration with Windows)
- Security awareness (command history)

## Next Steps
- DHCP service configuration (upcoming labs)
- Advanced Linux administration
- Shell scripting introduction
- Log file analysis and monitoring
- Service management with systemd

---
**Lab Completion Date:** [Insert Date]  
**Total Time Invested:** [Insert Time]  
**Lab Status:** [Complete/In Progress/Pending Review]  
**Integration Status:** Linux system successfully integrated with Windows infrastructure