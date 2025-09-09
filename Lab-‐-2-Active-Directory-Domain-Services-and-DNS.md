## Pre-Lab Setup
- **Prerequisite:** Lab01 completed successfully
- **Network:** WKS01 can ping champlain.edu via gateway fw01 (10.0.5.2)
- **Environment:** Virtual machines on 10.0.5.0/24 network

## Server Configuration (ad01)

### Initial Setup
- **VM:** Windows Server 2019 (ad01)
- **Network Configuration:**
  - IP Address: 10.0.5.5
  - Netmask: 255.255.255.0
  - Gateway: 10.0.5.2
  - DNS: 10.0.5.2
- **Hostname:** ad01-DanielR
- **Time Zone:** UTC-5:00 Eastern Time (US & Canada)

### Key Configuration Steps
1. **Network Adapter Configuration**
   - Configured static IP addressing
   - Set discoverable option for LAN systems

2. **Administrator Password**
   - ⚠️ **Critical Note:** Local Administrator password becomes Domain Administrator password
   - Used strong password for security

## Active Directory Domain Services Installation

<img width="1023" height="727" alt="image" src="https://github.com/user-attachments/assets/7015c6ff-e9ab-45f7-8715-855224b914f2" />

### Role Installation Process
1. **Server Manager → Add Roles and Features**

<img width="1022" height="344" alt="image" src="https://github.com/user-attachments/assets/c25ef8e7-0f24-4d54-aa6f-b7a5c6668260" />

2. **Selected:** Active Directory Domain Services
3. **Added Features:** Automatically included dependencies
4. **Restart:** Selected restart destination server option

### Domain Controller Promotion
- **Forest Type:** New forest
- **Domain Name:** DanielR.local
- **DSRM Password:** Set for directory recovery
- **DNS Error:** Acknowledged .local TLD warning (acceptable for internal domain)

### Post-Installation Changes
- DNS server automatically changed to 127.0.0.1 (loopback)
- Login now uses Domain Administrator credentials
- System rebooted as domain controller

## DNS Configuration

<img width="727" height="505" alt="image" src="https://github.com/user-attachments/assets/d3277f93-2275-48cc-937a-9adc6b9f1ffd" />

### DNS Records Added
1. **Forward Lookup Zone:** [yourname].local
   - Created A record for fw01 → 10.0.5.2

<img width="759" height="400" alt="image" src="https://github.com/user-attachments/assets/a2ad46c4-3020-49da-ba80-9b88a042711b" />

   - Enabled PTR record creation


2. **Reverse Lookup Zone:** 5.0.10.in-addr.arpa
   - Network ID: 10.0.5
   - Created PTR records for fw01 and ad01

<img width="752" height="408" alt="image" src="https://github.com/user-attachments/assets/f60e7cb6-3165-4721-b7f1-c37bfe616e6d" />

### DNS Manager Usage
- Accessed via Server Manager → DNS → AD01
- Verified hostname resolution capabilities
- Confirmed reverse DNS functionality

<img width="1911" height="674" alt="image" src="https://github.com/user-attachments/assets/b2a03b40-974b-41ae-9532-8896620f4654" />

## User Account Creation

### Domain Administrator Account
- **Username:** [first.lastname]-adm
- **Group:** Domain Admins
- **Purpose:** Administrative tasks with accountability
- **Settings:** Unchecked "user must change password at next login"

### Regular Domain User Account
- **Username:** [first.lastname]
- **Group:** Domain Users (default)
- **Purpose:** Standard user access
- **Principle:** Non-privileged daily use account

## Workstation Configuration (wks01)

### DNS Configuration
- **Changed DNS:** From 10.0.5.2 to 10.0.5.5 (ad01)
- **Reason:** Domain systems must use domain DNS server
- **Hostname:** wks01-[yourname]

### Domain Join Process
1. **System Properties → Change**

<img width="392" height="213" alt="image" src="https://github.com/user-attachments/assets/67806143-da8e-4c72-9c92-4f86a0fcabe0" />


<img width="417" height="469" alt="image" src="https://github.com/user-attachments/assets/f6e9bacd-1dba-47d4-9eee-9d896eb53644" />

2. **Domain:** [yourname].local
3. **Credentials:** Domain administrator account
4. **Result:** Successfully welcomed to domain
5. **Restart:** Required for domain membership

## Testing and Validation

### Network Connectivity Tests
```cmd
nslookup 10.0.5.2        # Reverse DNS query
nslookup fw01-yourname   # Forward DNS by hostname  
nslookup yourname.local  # Domain DNS server query
whoami                   # Current user context
hostname                 # Workstation name
```

### Expected Results
- Reverse DNS resolves 10.0.5.2 to fw01.[yourname].local
- Forward DNS resolves fw01-[yourname] to 10.0.5.2
- Domain query returns ad01.[yourname].local
- whoami shows DOMAIN\username
- hostname shows wks01-[yourname]

## Key Learning Points

### Important Concepts
1. **DNS Dependency:** Domain-joined systems must use domain DNS
2. **Account Types:** 
   - Local Administrator vs Domain Administrator
   - Privileged (-adm) vs standard user accounts
3. **Naming Convention:** .local domains for internal use
4. **Security:** Avoid shared accounts, use named accounts for accountability

### Common Pitfalls Avoided
-  Set hostname before domain controller promotion
- Use strong passwords for administrator accounts  
-  Configure DNS properly on client systems
-  Understand difference between local and domain accounts

## Troubleshooting Notes

**USE THE RIGHT PROXMOX NETWORK ADAPTERS!!!!!!!!!!!!!!!!!!!**

### DNS Issues
- If hostname resolution fails, verify DNS server settings
- Check both forward and reverse lookup zones
- Ensure PTR records are created with A records

### Domain Join Issues
- Verify client DNS points to domain controller
- Confirm domain controller is accessible
- Check administrator credentials are correct

## Lab Deliverables Status

- [ ] **Deliverable 1:** Screenshot of WKS01 in AD Users and Computers

<img width="969" height="602" alt="image" src="https://github.com/user-attachments/assets/a34ce1e8-4f21-4d98-8b24-607e37dbbe85" />

- [ ] **Deliverable 2:** Screenshot of two new domain users

<img width="817" height="439" alt="image" src="https://github.com/user-attachments/assets/5a5b433a-5833-4f4a-9ba2-09eb880ca28c" />

- [ ] **Deliverable 3:** Screenshot of nslookup and system commands

<img width="480" height="474" alt="image" src="https://github.com/user-attachments/assets/223d790c-c807-4236-a8fd-1e7ab39ad89c" />
