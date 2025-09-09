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

### Role Installation Process
1. **Server Manager → Add Roles and Features**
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

### DNS Records Added
1. **Forward Lookup Zone:** [yourname].local
   - Created A record for fw01 → 10.0.5.2
   - Enabled PTR record creation

2. **Reverse Lookup Zone:** 5.0.10.in-addr.arpa
   - Network ID: 10.0.5
   - Created PTR records for fw01 and ad01

### DNS Manager Usage
- Accessed via Server Manager → DNS → AD01
- Verified hostname resolution capabilities
- Confirmed reverse DNS functionality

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
- ⚠️ Set hostname before domain controller promotion
- ⚠️ Use strong passwords for administrator accounts  
- ⚠️ Configure DNS properly on client systems
- ⚠️ Understand difference between local and domain accounts

## Troubleshooting Notes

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
- [ ] **Deliverable 2:** Screenshot of two new domain users
- [ ] **Deliverable 3:** Screenshot of nslookup and system commands
- [ ] **Deliverable 4:** Submission guidelines compliance
- [ ] **Deliverable 5:** Tech Journal entry (this document)

## Reflection

### What Went Well
- [Document your successes]

### Challenges Encountered  
- [Document any issues and how you resolved them]

### Skills Developed
- Windows Server 2019 configuration
- Active Directory Domain Services setup
- DNS server configuration and management
- Domain controller promotion process
- User account creation and management
- Network troubleshooting

## Next Steps
- Prepare for subsequent labs building on this AD infrastructure
- Review Group Policy concepts for future implementation
- Study additional DNS record types and configurations

---
**Lab Completion Date:** [Insert Date]  
**Total Time Invested:** [Insert Time]  
**Lab Status:** [Complete/In Progress/Pending Review]