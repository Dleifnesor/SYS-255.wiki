# Server Core & Remote Administrator Tools - Commands Reference

**Environment**: DanielR.local domain  
**Server**: FS01-Daniel  
**IP**: 10.0.5.8

---

## Initial Server Configuration (FS01)

### Configure Network and Server Settings
```powershell
sconfig
```
**Reasoning**: The Server Configuration tool (`sconfig`) provides a text-based menu interface for configuring Server Core installations. Use this to set:
- Network settings (Option 8): Set static IP to 10.0.5.8, subnet mask, gateway, and DNS
- Computer name (Option 2): Change hostname to FS01-Daniel
- Windows Update settings (Option 5)
- Join domain (Option 1): Join to DanielR.local

### Set Static IP Address (Alternative Method)
```powershell
netsh interface ip set address "Ethernet" static 10.0.5.8 255.255.255.0 <gateway-ip>
netsh interface ip set dns "Ethernet" static <dns-ip>
```
**Reasoning**: Direct netsh commands allow scripted configuration of network interfaces without the sconfig menu.

### Join Active Directory Domain
```powershell
# Via sconfig - Option 1 (Domain/Workgroup)
# Provide domain name: DanielR.local
# Provide domain admin credentials when prompted
```
**Reasoning**: Server must be domain-joined before RSAT can manage it remotely. Requires reboot after joining.

### Login with Domain Admin Account
```
Other user > DanielR\daniel-adm
```
**Reasoning**: Use domain admin account (not local admin) for AD-integrated management tasks.

<img width="820" height="460" alt="image" src="https://github.com/user-attachments/assets/02bac1ec-53f4-415e-8c97-8cf36340c899" />

---

## RSAT Configuration (AD02)

### Install RSAT Features
```powershell
Install-WindowsFeature -Name RSAT-File-Services
Install-WindowsFeature -Name FS-Resource-Manager
```
**Reasoning**: RSAT tools allow remote management of file server roles. File Server Resource Manager provides advanced quota and screening capabilities.

### Add FS01 to Server Manager
```
Server Manager > All Servers > Add Servers > Find FS01-Daniel > Add
```
**Reasoning**: Registers FS01 in Server Manager's management scope for centralized administration.

---

## Active Directory Structure (AD02)

### Create Organizational Units
```powershell
New-ADOrganizationalUnit -Name "SYS255" -Path "DC=DanielR,DC=local"
New-ADOrganizationalUnit -Name "Users" -Path "OU=SYS255,DC=DanielR,DC=local"
New-ADOrganizationalUnit -Name "Groups" -Path "OU=SYS255,DC=DanielR,DC=local"
```
**Reasoning**: OUs provide organizational structure for users, groups, and GPO application.

### Create Security Group
```powershell
New-ADGroup -Name "Sales-Users" -GroupScope Global -GroupCategory Security -Path "OU=Groups,OU=SYS255,DC=DanielR,DC=local"
```
**Reasoning**: Global security groups are used for resource access permissions across the domain.

### Create Domain Users
```powershell
New-ADUser -Name "Bob" -SamAccountName "Bob" -UserPrincipalName "Bob@DanielR.local" -Path "OU=Users,OU=SYS255,DC=DanielR,DC=local" -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) -Enabled $true

New-ADUser -Name "Alice" -SamAccountName "Alice" -UserPrincipalName "Alice@DanielR.local" -Path "OU=Users,OU=SYS255,DC=DanielR,DC=local" -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) -Enabled $true
```
**Reasoning**: Standard domain user accounts for testing share permissions.

### Add User to Group
```powershell
Add-ADGroupMember -Identity "Sales-Users" -Members "Alice"
```
**Reasoning**: Alice needs Sales-Users membership to access the Sales share.

---

## File Server Role Installation (FS01 via RSAT)

### Configure Firewall for Remote Management
```powershell
# Run on FS01
netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes
```
**Reasoning**: Opens required firewall ports for File Server Resource Manager remote administration.

### Install File Services Role
```powershell
# From AD02, targeting FS01
Install-WindowsFeature -Name FS-FileServer -ComputerName FS01-Daniel
Install-WindowsFeature -Name FS-Resource-Manager -ComputerName FS01-Daniel -IncludeManagementTools
```
**Reasoning**: File Services role enables SMB share creation and management. FSRM provides quota, screening, and reporting capabilities.

---

## Share Creation and Permissions

### Create SMB Share via Server Manager

Server Manager > File and Storage Services > Shares > New Share

<img width="1267" height="456" alt="image" src="https://github.com/user-attachments/assets/33d9a31e-3b70-4194-83d2-9868b6cda8e5" />

```
- Profile: SMB Share - Quick
- Server: FS01-Daniel
- Share name: Sales
- Local path: C:\Shares\Sales
- Remote path: \\FS01-Daniel\Sales
```
**Reasoning**: SMB shares provide network file access. Quick profile simplifies basic share creation.

### Set Share Permissions (PowerShell Alternative)
```powershell
# Create directory
New-Item -Path "C:\Shares\Sales" -ItemType Directory

# Create SMB share
New-SmbShare -Name "Sales" -Path "C:\Shares\Sales" -FullAccess "DanielR\Sales-Users"

# Remove default Everyone permission
Revoke-SmbShareAccess -Name "Sales" -AccountName "Everyone" -Force

# Set NTFS permissions
$acl = Get-Acl "C:\Shares\Sales"
$rule = New-Object System.Security.AccessControl.FileSystemAccessRule("DanielR\Sales-Users","FullControl","ContainerInherit,ObjectInherit","None","Allow")
$acl.SetAccessRule($rule)
Set-Acl "C:\Shares\Sales" $acl
```
**Reasoning**: Share permissions control network access; NTFS permissions control local access. Most restrictive wins. Removing "Everyone" follows least privilege principle.

---

## Testing Share Access

### Access Share from WSK02
```
# As Alice (member of Sales-Users)
\\FS01-Daniel\Sales
# Should have full read/write access

# As Bob (not in Sales-Users)
\\FS01-Daniel\Sales
# Should be denied access
```
**Reasoning**: Validates that group-based permissions are working correctly.

---

## Group Policy for Drive Mapping

### Create GPO for Drive Mapping (ad)
```powershell
# Create new GPO
New-GPO -Name "Map Sales Drive" -Comment "Maps S: drive to Sales share for Sales-Users"

# Link to appropriate OU
New-GPLink -Name "Map Sales Drive" -Target "OU=SYS255,DC=DanielR,DC=local"
```
# Configure drive mapping (requires Group Policy Management Editor)

<img width="922" height="626" alt="image" src="https://github.com/user-attachments/assets/16be030a-d3e3-49db-83d6-58c578b8ae9b" />

# User Configuration > Preferences > Windows Settings > Drive Maps

<img width="429" height="512" alt="image" src="https://github.com/user-attachments/assets/b12bd2ea-b588-474e-a804-fe4b5779805b" />

# Action: Create

<img width="629" height="313" alt="image" src="https://github.com/user-attachments/assets/19e77af4-f9fb-4e7b-9a26-67729fd182f7" />

# Location: \\FS01-Daniel\Sales

<img width="395" height="447" alt="image" src="https://github.com/user-attachments/assets/e06d2105-1a03-440b-8dd5-7fb26cf85afa" />

# Drive Letter: S:

# Common tab > Item-level targeting > Add > Security Group > Sales-Users
<img width="242" height="118" alt="image" src="https://github.com/user-attachments/assets/60158b79-ba2d-4622-94e2-5e1c19fd2e34" />

<img width="853" height="479" alt="image" src="https://github.com/user-attachments/assets/5ac38e56-983c-4109-a302-b5ccbe47bd6b" />

**Reasoning**: GPO preferences allow dynamic drive mapping based on group membership. Item-level targeting ensures only Sales-Users receive the mapping.

### Force Group Policy Update
```powershell
# On client (WSK02)
gpupdate /force
```
**Reasoning**: Immediately applies new GPO settings without waiting for background refresh cycle.

### Verify GPO Application
```powershell
gpresult /r
# Or for detailed HTML report:
gpresult /h C:\gpreport.html
```
**Reasoning**: Confirms which GPOs are applied to the user and computer, useful for troubleshooting.

---

## Key Concepts

**NTFS vs Share Permissions**:
- **NTFS Permissions**: Apply locally and remotely; control access to files/folders on the file system
- **Share Permissions**: Apply only to network access via SMB shares
- **Rule**: Most restrictive permission wins when both are configured

**Server Core Benefits**:
- Reduced attack surface
- Lower resource consumption
- Fewer updates required
- Managed remotely via RSAT

**RSAT (Remote Server Administration Tools)**:
- Allows management of remote servers from a workstation or another server
- Includes Server Manager, AD tools, DNS/DHCP management, and role-specific tools


### Deliverable 1: sconfig Configuration Screenshot
**Requirement**: Show the sconfig command after setting the network, computer name, update settings, and joining the AD domain.

**What to capture**:
- Run `sconfig` on FS01-Daniel
- Screenshot should show:
  - Computer name: FS01-Daniel
  - Domain: DanielR.local
  - Network settings: Static IP 10.0.5.8
  - DNS configuration
  - Windows Update settings

---

### Deliverable 2: Server Manager - All Servers View
**Requirement**: Provide a screenshot that shows from AD02, you have access to FS01 and AD02.

**What to capture**:
- Open Server Manager on AD02
- Navigate to All Servers
- Screenshot should display both:
  - AD02
  - FS01-Daniel
- Both servers should show as manageable/connected

---

### Deliverable 3: File Server Resource Manager Connection
**Requirement**: Take a screenshot of the FSRM and VM banner.

**What to capture**:
- From AD02, open File Server Resource Manager
- Connect to FS01-Daniel
- Navigate to Files and Storage Services > Servers
- Screenshot should show:
  - FSRM interface with FS01-Daniel connected
  - VM banner visible in the screenshot

---

### Deliverable 4: Share Access Testing
**Requirement**: Test access to `\\FS01-Daniel\Sales` while alternately logged into WSK02 as Bob and as Alice. Provide screenshots showing that Alice can write and read from `\\FS01-Daniel\Sales` and that Bob cannot.

**What to capture - Alice Test**:
```
1. Login to WSK02 as DanielR\Alice
2. Open File Explorer
3. Navigate to \\FS01-Daniel\Sales
4. Create a test file (e.g., "Alice_Test.txt")
5. Screenshot showing successful file creation
```

**What to capture - Bob Test**:
```
1. Logout and login to WSK02 as DanielR\Bob
2. Open File Explorer
3. Attempt to navigate to \\FS01-Daniel\Sales
4. Screenshot showing "Access Denied" or permission error
```

**Why this works**:
- Alice is member of Sales-Users group → Has Full Control
- Bob is NOT member of Sales-Users group → Access Denied
- Verify with: `Get-ADGroupMember -Identity "Sales-Users"`

---

### Deliverable 5: Group Policy Drive Mapping
**Requirement**: Research and create a Group Policy to map the S:\ drive to the `\\FS01-Daniel\Sales` share for all users in the Sales-Users group, and then document this process in your tech-journal.

**Part A: gpresults Screenshot**
```powershell
# Login to WSK02 as Alice
gpupdate /force
gpresult /h C:\gpreport.html
# Open gpreport.html in browser
```
**What to capture**:
- Screenshot of gpresult showing "Map Sales Drive" GPO applied
- Should show under "Applied Group Policy Objects"

**Part B: Mapped Drive Screenshot**
**What to capture**:
- File Explorer showing S: drive mapped to `\\FS01-Daniel\Sales`
- Can be captured from This PC view
- Should show as Alice (Sales-Users member)

**GPO Configuration Summary**:
```
Group Policy Management Console:
1. Create new GPO: "Map Sales Drive"
2. Edit GPO
3. User Configuration > Preferences > Windows Settings > Drive Maps
4. New > Mapped Drive
   - Action: Create
   - Location: \\FS01-Daniel\Sales
   - Label as: Sales Share
   - Drive Letter: S:
   - Common tab:
     - Item-level targeting: Checked
     - Targeting > New Item > Security Group
     - Group: DanielR\Sales-Users
5. Link GPO to OU=SYS255,DC=DanielR,DC=local
6. Verify with gpupdate /force and gpresult
```