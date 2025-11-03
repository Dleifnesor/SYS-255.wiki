# Apache Web Server Setup and Active Directory Integration Lab

## Table of Contents
- [Lab Objectives](#lab-objectives)
- [Initial System Configuration](#initial-system-configuration)
- [SSH Security Hardening](#ssh-security-hardening)
- [Apache HTTP Server Installation](#apache-http-server-installation)
- [PHP Configuration](#php-configuration)
- [Active Directory Domain Join](#active-directory-domain-join)
- [Deliverables Checklist](#deliverables-checklist)

---

## Lab Objectives

This lab guides you through setting up a RHEL-based web server with the following configurations:

- **Server Name**: web01-yourname
- **IP Address**: 10.0.5.10
- **Domain**: DanielR.local
- **Domain Controller**: 10.0.5.6

**Key Tasks**:
- Configure Apache HTTP Server (httpd)
- Implement SSH security best practices
- Install and configure PHP
- Join Linux server to Windows Active Directory domain

---

## Initial System Configuration

### 1. Set Hostname

```bash
# Set the hostname
sudo hostnamectl set-hostname web01-yourname

# Verify the change
hostnamectl
```

### 2. Configure Network and DNS

```bash
# Edit /etc/hosts
sudo nano /etc/hosts
```

Add the following entries:
```
10.0.5.10    web01-yourname.DanielR.local    web01-yourname
10.0.5.6     ad02.DanielR.local              ad02
```

### 3. Configure DNS Resolution

```bash
# Edit DNS configuration
sudo nano /etc/resolv.conf
```

Add:
```
nameserver 10.0.5.6
search DanielR.local
```

### 4. Create Named Sudo User (if not already created)

```bash
# Create user (replace 'username' with your name)
sudo useradd -m username

# Set password
sudo passwd username

# Add to wheel group for sudo access
sudo usermod -aG wheel username
```

---

## SSH Security Hardening

### Disable Root Login via SSH

> **⚠️ Security Warning**: Red Hat-based Linux servers often ship with SSH enabled. A known "root" user with remote login capability presents a significant security vulnerability that must be addressed before the system is internet-accessible.

```bash
# Edit SSH daemon configuration
sudo nano /etc/ssh/sshd_config
```

Find and modify the following line:
```
PermitRootLogin no
```

If the line is commented out with `#`, remove the `#` and ensure it says `no`.

### Restart SSH Service

```bash
# Restart sshd to apply changes
sudo systemctl restart sshd
```

### Test Configuration

```bash
# Logout and login again as your named user
exit

# SSH back in as your named user
ssh username@10.0.5.10
```

---

## Deliverable 1: System Verification

**Requirements**: Screenshot showing:
1. Console login as named sudo user
2. Elevation to root
3. Hostname verification
4. DNS lookup
5. Network connectivity test

### Commands to Execute:

```bash
# Login as named user
ssh username@10.0.5.10

# Show current user and hostname
whoami
hostname

# Elevate to root
sudo su -

# Verify you're root
whoami
hostname

# DNS lookup
nslookup 10.0.5.10 | grep -i name

# Network connectivity test
ping -c 4 champlain.edu | grep packet
```

**Screenshot should display all output from these commands.**

---

## Apache HTTP Server Installation

### 1. Install Apache (httpd)

```bash
# Install httpd package
sudo dnf install httpd -y

# Or if using older RHEL/CentOS
sudo yum install httpd -y
```

### 2. Configure Firewall

```bash
# Add HTTP (port 80) to firewall permanently
sudo firewall-cmd --permanent --add-service=http

# Add HTTPS (port 443) to firewall permanently
sudo firewall-cmd --permanent --add-service=https

# Alternative: Add ports directly
# sudo firewall-cmd --permanent --add-port=80/tcp
# sudo firewall-cmd --permanent --add-port=443/tcp

# Reload firewall to apply changes
sudo firewall-cmd --reload
```

---

## Deliverable 2: Firewall Configuration

```bash
# Display firewall configuration
sudo firewall-cmd --list-all
```

**Expected output should show**:
```
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: eth0
  sources: 
  services: cockpit dhcpv6-client http https ssh
  ports: 
  protocols: 
  forward: yes
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules:
```

**Provide screenshot of this output.**

---

### 3. Enable and Start Apache

```bash
# Enable httpd to start on boot
sudo systemctl enable httpd

# Start httpd service
sudo systemctl start httpd

# Verify service is running
sudo systemctl status httpd
```

---

## Deliverable 3: Default Apache Page

**Task**: Browse to web01 by hostname from your workstation.

From Windows workstation:
1. Open web browser
2. Navigate to: `http://web01-yourname` or `http://web01-yourname.DanielR.local`
3. You should see the default Apache test page

**Provide screenshot showing the default Apache page with hostname in address bar.**

---

### 4. Create Custom Index Page

```bash
# Remove default welcome page
sudo rm -f /etc/httpd/conf.d/welcome.conf

# Create custom index.html
sudo nano /var/www/html/index.html
```

Add the following content:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Welcome to web01-yourname</title>
</head>
<body>
    <h1>Welcome to web01-yourname.DanielR.local</h1>
    <p>Apache HTTP Server is running successfully!</p>
    <p>Hostname: web01-yourname</p>
    <p>Domain: DanielR.local</p>
</body>
</html>
```

```bash
# Restart Apache to apply changes
sudo systemctl restart httpd
```

---

## Deliverable 4: Custom Welcome Page

**Task**: Browse to web01 by hostname and display custom page.

From Windows workstation:
1. Refresh browser at: `http://web01-yourname`
2. You should see your custom welcome message

**Provide screenshot showing:**
- Browser with hostname in address bar
- Your custom welcome page content
- VM name visible (if possible in screenshot)

---

## PHP Configuration

### 1. Install PHP

> **💡 Note**: Dynamic web applications are powered by scripting languages like PHP. Apache must be restarted after installing PHP.

```bash
# Install PHP and required modules
sudo dnf install php php-common php-cli -y

# Or for older systems
sudo yum install php php-common php-cli -y

# Restart Apache to load PHP module
sudo systemctl restart httpd
```

### 2. Create PHP Test Page

```bash
# Create PHP info page
sudo nano /var/www/html/info.php
```

Add the following PHP code:
```php
<?php
// Display PHP configuration information
phpinfo();
?>
```

**Or create a custom PHP page:**

```bash
sudo nano /var/www/html/test.php
```

```php
<!DOCTYPE html>
<html>
<head>
    <title>PHP Test - web01-yourname</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 50px auto;
            padding: 20px;
            background-color: #f4f4f4;
        }
        .info-box {
            background-color: white;
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        h1 { color: #333; }
        .detail { 
            margin: 10px 0;
            padding: 10px;
            background-color: #e9ecef;
            border-left: 4px solid #007bff;
        }
    </style>
</head>
<body>
    <div class="info-box">
        <h1>PHP Configuration Test</h1>
        <div class="detail">
            <strong>Hostname:</strong> <?php echo gethostname(); ?>
        </div>
        <div class="detail">
            <strong>PHP Version:</strong> <?php echo phpversion(); ?>
        </div>
        <div class="detail">
            <strong>Server Software:</strong> <?php echo $_SERVER['SERVER_SOFTWARE']; ?>
        </div>
        <div class="detail">
            <strong>Document Root:</strong> <?php echo $_SERVER['DOCUMENT_ROOT']; ?>
        </div>
        <div class="detail">
            <strong>Server IP:</strong> <?php echo $_SERVER['SERVER_ADDR']; ?>
        </div>
        <div class="detail">
            <strong>Current Time:</strong> <?php echo date('Y-m-d H:i:s'); ?>
        </div>
    </div>
</body>
</html>
```

### 3. Test PHP

```bash
# Set proper permissions
sudo chown apache:apache /var/www/html/*.php
sudo chmod 644 /var/www/html/*.php

# Verify Apache is running
sudo systemctl status httpd
```

---

## Deliverable 5: PHP Test Page

**Task**: Display PHP code and rendered output.

From Windows workstation:
1. Navigate to: `http://web01-yourname/test.php`
2. Verify PHP information is displayed correctly

**Provide screenshot showing:**
- Browser with hostname in address bar
- Rendered PHP page with system information
- Optionally: Show the PHP source code in a text editor alongside the browser

---

## Active Directory Domain Join

### Overview

> **💡 Important**: Joining a Linux system to Windows Active Directory enables centralized account management and security. This eliminates the need to maintain separate credential stores on each Linux system.

**Prerequisites**:
- Time synchronization between Linux and Windows servers
- DNS properly configured to resolve domain controller
- Domain administrator credentials

---

### 1. Install Required Packages

```bash
# Install realm and required dependencies
sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation -y

# Or for older systems
sudo yum install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation -y
```

### 2. Verify Time Synchronization

> **⚠️ Critical**: Time must be consistent across Windows and Linux systems. Kerberos authentication will fail if time drift exceeds 5 minutes.

```bash
# Check current time
date

# Install and configure NTP (if needed)
sudo dnf install chrony -y
sudo systemctl enable chronyd
sudo systemctl start chronyd

# Sync time with domain controller
sudo chronyc makestep

# Verify time is synchronized
timedatectl
```

### 3. Discover the Domain

```bash
# Discover the AD domain
sudo realm discover DanielR.local
```

**Expected output**:
```
DanielR.local
  type: kerberos
  realm-name: DANIELR.LOCAL
  domain-name: DanielR.local
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: oddjob
  required-package: oddjob-mkhomedir
  required-package: sssd
  required-package: adcli
  required-package: samba-common-tools
```

### 4. Join the Domain

```bash
# Join the domain (replace 'administrator' with your domain admin username)
sudo realm join --user=administrator@DanielR.local DanielR.local

# Enter the domain administrator password when prompted
```

**If successful, you should see**: No output means success!

### 5. Verify Domain Join

```bash
# List joined realms
sudo realm list
```

**Expected output**:
```
DanielR.local
  type: kerberos
  realm-name: DANIELR.LOCAL
  domain-name: DanielR.local
  configured: kerberos-member
  server-software: active-directory
  client-software: sssd
  required-package: oddjob
  required-package: oddjob-mkhomedir
  required-package: sssd
  required-package: adcli
  required-package: samba-common-tools
  login-formats: %U@DanielR.local
  login-policy: allow-realm-logins
```

### 6. Configure SSSD for Home Directory Creation

```bash
# Edit SSSD configuration
sudo nano /etc/sssd/sssd.conf
```

Ensure these settings are present:
```ini
[sssd]
domains = DanielR.local
config_file_version = 2
services = nss, pam

[domain/DanielR.local]
default_shell = /bin/bash
krb5_store_password_if_offline = True
cache_credentials = True
krb5_realm = DANIELR.LOCAL
realmd_tags = manages-system joined-with-adcli
id_provider = ad
fallback_homedir = /home/%u@%d
ad_domain = DanielR.local
use_fully_qualified_names = True
ldap_id_mapping = True
access_provider = ad
```

```bash
# Restart SSSD
sudo systemctl restart sssd

# Enable SSSD on boot
sudo systemctl enable sssd
```

### 7. Configure PAM for Home Directory Creation

```bash
# Enable automatic home directory creation
sudo authconfig --enablemkhomedir --update

# Or use authselect (on newer systems)
sudo authselect select sssd with-mkhomedir --force
```

### 8. Allow Domain Users SSH Access (Optional)

```bash
# Allow specific domain users or groups
sudo realm permit username@DanielR.local

# Or allow all domain users
sudo realm permit --all

# Or allow specific group
sudo realm permit -g 'Domain Admins@DanielR.local'
```

---

## Deliverable 6: Domain User Login

**Task**: Login via SSH as a domain user and verify identity.

```bash
# Logout from current session
exit

# SSH to web01 as domain user
ssh username@DanielR.local@10.0.5.10

# Or use fully qualified username
ssh 'username@DanielR.local'@web01-yourname.DanielR.local
```

**Once logged in, execute**:
```bash
# Display user ID information
id

# Display current username
whoami

# Display current directory
pwd
```

**Provide screenshot showing**:
- SSH login prompt with domain username
- Output of `id` command (showing domain groups)
- Output of `whoami` command (showing domain\username)
- Output of `pwd` command (showing /home/username@DanielR.local)

---

## Deliverable 7: Active Directory Verification

**Task**: Verify web01 appears in Active Directory Users and Computers.

**On Domain Controller (ad02)**:
1. Open **Active Directory Users and Computers** (dsa.msc)
2. Navigate to: **DanielR.local** → **Computers**
3. Locate **web01-yourname** in the computer list

**Provide screenshot showing**:
- Active Directory Users and Computers window
- Computers container expanded
- web01-yourname computer object visible
- Properties of web01-yourname (optional, showing DNS name)

---

## Deliverable 8: Tech Log - Linux Domain Join

**Task**: Create a comprehensive tech log entry documenting the Linux Active Directory domain join process.

**Suggested Wiki/Blog Structure**:

```markdown
# Linux Active Directory Domain Join - Technical Documentation

## Overview
Documentation of joining RHEL-based web server (web01-yourname) to Windows 
Active Directory domain (DanielR.local).

## Environment
- **Linux Server**: web01-yourname (10.0.5.10)
- **Domain**: DanielR.local
- **Domain Controller**: ad02 (10.0.5.6)
- **OS**: Red Hat Enterprise Linux 8/9 (or CentOS Stream)

## Prerequisites
1. DNS resolution configured to use domain controller
2. Time synchronization between Linux and Windows
3. Network connectivity to domain controller
4. Domain administrator credentials

## Implementation Steps

### 1. Package Installation
[List packages installed and commands used]

### 2. Time Synchronization
[Document time sync configuration]

### 3. Domain Discovery
[Show realm discover output]

### 4. Domain Join Process
[Document realm join command and output]

### 5. SSSD Configuration
[Show relevant SSSD configuration]

### 6. Testing and Verification
[Document login tests and verification steps]

## Troubleshooting
[Common issues encountered and solutions]

## References
- Red Hat documentation links
- Relevant man pages
- Additional resources
```

**Provide URL to your published tech log entry.**

---

## Deliverable 9: Tech Log - Apache Installation and Firewall

**Task**: Create a tech log entry on Apache installation and firewall-cmd configuration.

**Suggested Structure**:

```markdown
# Apache HTTP Server Installation and Configuration

## Overview
Step-by-step documentation of Apache (httpd) installation, configuration, 
and firewall setup on RHEL-based system.

## Environment
- **Server**: web01-yourname (10.0.5.10)
- **OS**: Red Hat Enterprise Linux 8/9
- **Web Server**: Apache HTTP Server (httpd)

## Installation Process

### 1. Apache Installation
```bash
sudo dnf install httpd -y
```

### 2. Firewall Configuration
```bash
# Add HTTP/HTTPS services
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload

# Verify configuration
sudo firewall-cmd --list-all
```

### 3. Service Management
```bash
# Enable and start Apache
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
```

### 4. Content Deployment
- Location: /var/www/html/
- Default page removal: /etc/httpd/conf.d/welcome.conf
- Custom index.html creation

### 5. PHP Integration
```bash
# Install PHP
sudo dnf install php php-common -y

# Restart Apache
sudo systemctl restart httpd
```

## Firewall Rules Explained

### Service-Based Rules
- `--add-service=http`: Opens port 80/tcp
- `--add-service=https`: Opens port 443/tcp
- `--permanent`: Makes rules persistent across reboots

### Port-Based Alternative
```bash
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --permanent --add-port=443/tcp
```

## Testing and Verification

### Local Testing
```bash
curl http://localhost
curl http://web01-yourname.DanielR.local
```

### Remote Testing
- Browser access from workstation
- Verify DNS resolution
- Confirm firewall rules applied

## Common Commands Reference

```bash
# Apache management
sudo systemctl {start|stop|restart|status} httpd
sudo systemctl reload httpd

# Firewall management
sudo firewall-cmd --list-all
sudo firewall-cmd --reload
sudo firewall-cmd --list-services

# Log review
sudo tail -f /var/log/httpd/access_log
sudo tail -f /var/log/httpd/error_log
```

## Troubleshooting

### Apache Won't Start
- Check SELinux: `sudo sestatus`
- Review logs: `/var/log/httpd/error_log`

### Firewall Issues
- Verify rules: `sudo firewall-cmd --list-all`
- Check if firewalld is running: `sudo systemctl status firewalld`

### Cannot Access from Network
- Verify firewall rules applied
- Check DNS resolution
- Confirm Apache is listening: `sudo ss -tulnp | grep httpd`

## References
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/)
- [RHEL Firewall Documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/using-and-configuring-firewalld_configuring-and-managing-networking)
```

**Provide URL to your published tech log entry.**

---

## Deliverables Checklist

- [ ] **Deliverable 1**: Screenshot of SSH login, sudo elevation, nslookup, and ping test
- [ ] **Deliverable 2**: Output of `firewall-cmd --list-all`
- [ ] **Deliverable 3**: Screenshot of browser accessing default Apache page by hostname
- [ ] **Deliverable 4**: Screenshot of browser displaying custom index.html by hostname
- [ ] **Deliverable 5**: Screenshot showing PHP code and rendered PHP test page
- [ ] **Deliverable 6**: Screenshot of domain user SSH login with id, whoami, pwd output
- [ ] **Deliverable 7**: Screenshot of web01 in Active Directory Users and Computers
- [ ] **Deliverable 8**: URL to tech log entry on Linux Domain Join
- [ ] **Deliverable 9**: URL to tech log entry on Apache installation and firewall-cmd

---

## Additional Resources

### Useful Commands

```bash
# System information
hostnamectl
ip addr show
cat /etc/resolv.conf

# Service management
sudo systemctl status httpd
sudo systemctl status sshd
sudo systemctl status sssd

# Log review
sudo journalctl -u httpd -f
sudo journalctl -u sssd -f
sudo tail -f /var/log/httpd/error_log

# Network testing
ping -c 4 ad02.DanielR.local
nslookup web01-yourname.DanielR.local
curl http://localhost

# Firewall management
sudo firewall-cmd --list-all
sudo firewall-cmd --list-services
sudo firewall-cmd --get-active-zones

# Domain troubleshooting
sudo realm list
sudo sssctl domain-status DanielR.local
id username@DanielR.local
```

### Configuration File Locations

```
/etc/ssh/sshd_config          # SSH daemon configuration
/etc/httpd/conf/httpd.conf    # Apache main configuration
/etc/httpd/conf.d/            # Apache additional configurations
/var/www/html/                # Web content directory
/etc/sssd/sssd.conf           # SSSD configuration
/etc/resolv.conf              # DNS resolver configuration
/etc/hosts                    # Local hostname resolution
/var/log/httpd/               # Apache logs
/var/log/messages             # System logs
```

### Troubleshooting Common Issues

#### DNS Resolution Problems
```bash
# Test DNS resolution
nslookup DanielR.local
nslookup ad02.DanielR.local

# Check DNS configuration
cat /etc/resolv.conf

# Test network connectivity to DC
ping 10.0.5.6
```

#### Time Synchronization Issues
```bash
# Check current time
date
timedatectl

# Force time sync
sudo chronyc makestep

# Check chrony status
sudo chronyc tracking
```

#### Domain Join Failures
```bash
# Clear SSSD cache
sudo sss_cache -E

# Check Kerberos tickets
klist

# Test domain connectivity
sudo realm discover DanielR.local -v

# Check SSSD logs
sudo tail -f /var/log/sssd/sssd_DanielR.local.log
```

#### Apache Not Accessible
```bash
# Check if Apache is listening
sudo ss -tulnp | grep httpd

# Verify firewall rules
sudo firewall-cmd --list-all

# Check SELinux status
sudo sestatus
sudo getsebool -a | grep httpd

# Review error logs
sudo tail -f /var/log/httpd/error_log
```

#### PHP Not Working
```bash
# Verify PHP module is loaded
httpd -M | grep php

# Check PHP installation
php --version

# Test PHP processing
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/phptest.php
curl http://localhost/phptest.php
```

---

## Security Best Practices

### 1. SSH Hardening
- Disable root login (PermitRootLogin no)
- Use key-based authentication instead of passwords
- Change default SSH port (optional)
- Use fail2ban to prevent brute force attacks

### 2. Apache Security
- Keep Apache updated
- Disable directory listing
- Hide Apache version information
- Configure appropriate file permissions
- Use HTTPS with SSL/TLS certificates

### 3. Firewall Configuration
- Use principle of least privilege
- Only open necessary ports
- Use specific services instead of port ranges
- Regularly review firewall rules
- Enable logging for monitoring

### 4. Active Directory Integration
- Use strong domain passwords
- Limit domain user permissions
- Enable audit logging
- Regular security audits
- Keep SSSD and Kerberos updated

---

## Notes

- Replace `yourname` with your actual name throughout the configuration
- Replace `username` with your actual username
- Ensure DNS is properly configured before attempting domain join
- Time synchronization is critical for Kerberos authentication
- Always test configurations after making changes
- Document any deviations from standard procedures in your tech logs
- Back up configuration files before making changes

---

## Quick Reference Commands

### One-Line Setup Commands

```bash
# Complete Apache setup
sudo dnf install httpd -y && sudo systemctl enable --now httpd && sudo firewall-cmd --permanent --add-service={http,https} && sudo firewall-cmd --reload

# Complete PHP setup
sudo dnf install php php-common -y && sudo systemctl restart httpd

# Complete domain join setup
sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation -y

# Quick status check
sudo systemctl status httpd sshd sssd firewalld
```

---

**Lab Completion**: Verify all deliverables are completed and submitted according to course requirements.

**Last Updated**: November 2025  
**Version**: 1.0
