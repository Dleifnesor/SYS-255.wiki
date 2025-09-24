# SSH Security: Disabling Root Access on Rocky Linux

## Overview

Remote root access via SSH is a significant security vulnerability that allows attackers to conduct brute-force dictionary attacks against the most privileged account on the system. This guide demonstrates how to disable SSH root access on a Rocky Linux system (dhcp01) and verify the security implementation.

## Security Risk Analysis

### Why Disabling Root SSH Access is Critical

- **Predictable Target**: Root account always exists on Unix/Linux systems
- **Maximum Privileges**: Root has complete system control
- **Brute Force Vulnerability**: Attackers can use password dictionaries against known account
- **Audit Trail**: Direct root logins make it harder to track which administrator performed actions

## Implementation Guide

### Step 1: Disable SSH Root Access

Edit the SSH daemon configuration file:

```bash
sudo nano /etc/ssh/sshd_config
```

Find and modify the following line:

```bash
# Change from:
#PermitRootLogin yes

# To:
PermitRootLogin no
```

**Alternative secure options:**
- `PermitRootLogin prohibit-password` - Allows key-based authentication only
- `PermitRootLogin forced-commands-only` - Only allows specific commands

### Step 2: Restart SSH Service

Apply the configuration changes:

```bash
sudo systemctl restart sshd
sudo systemctl status sshd  # Verify service is running
```

### Step 3: Test the Security Implementation

From Windows machine using PowerShell:

```powershell
ssh root@dhcp01
```

Expected result: Connection should be immediately refused.

From Windows using PuTTY:
1. Configure connection to dhcp01
2. Attempt login as root
3. Connection should fail immediately

## Deliverable 1: Log Analysis Screenshots

### Failed Login Attempts Are Logged In Two Locations:

#### Location 1: /var/log/btmp (Binary Format)
```bash
# View failed login attempts
sudo lastb | head -10

# Example output showing failed root attempts:
root     ssh:notty    192.168.1.100   Wed Sep 24 10:30 - 10:30  (00:00)
root     ssh:notty    192.168.1.100   Wed Sep 24 10:25 - 10:25  (00:00)
```

#### Location 2: systemd Journal (journalctl)
```bash
# View SSH service logs
sudo journalctl -u sshd -f

# Example log entries:
Sep 24 10:30:15 dhcp01 sshd[1234]: User root from 192.168.1.100 not allowed because not listed in AllowUsers
Sep 24 10:30:15 dhcp01 sshd[1234]: input_userauth_request: invalid user root [preauth]
Sep 24 10:30:15 dhcp01 sshd[1234]: Connection closed by 192.168.1.100 port 12345 [preauth]
```

**Screenshot Locations:**
- Screenshot 1: `sudo lastb` output showing failed root login attempts
- Screenshot 2: `sudo journalctl -u sshd | grep root` showing SSH daemon rejecting root connections

## Deliverable 2: Root UID Analysis

### Determining Root's UID

```bash
# Method 1: Check /etc/passwd
grep "^root:" /etc/passwd
# Output: root:x:0:0:root:/root:/bin/bash

# Method 2: Use id command
id root
# Output: uid=0(root) gid=0(root) groups=0(root)

# Method 3: Using getent
getent passwd root
# Output: root:x:0:0:root:/root:/bin/bash
```

### Answer: Root's UID is 0

### SSH Logic for Root Prevention

The SSH daemon prevents root login through multiple mechanisms:

1. **Configuration Check**: `PermitRootLogin no` directive in `/etc/ssh/sshd_config`
2. **UID Verification**: SSH checks if the target user has UID 0 (root)
3. **Policy Enforcement**: When `PermitRootLogin no` is set, any authentication attempt for UID 0 is immediately rejected
4. **Pre-authentication Rejection**: Connection is terminated before password prompt when root login is disabled


**Security Note**: Always ensure alternative administrative access (sudo-enabled user accounts) before disabling root SSH access to prevent system lockout.