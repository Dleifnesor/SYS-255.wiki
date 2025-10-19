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

# Configure drive mapping (requires Group Policy Management Editor)
# User Configuration > Preferences > Windows Settings > Drive Maps
# Action: Create
# Location: \\FS01-Daniel\Sales
# Drive Letter: S:
# Common tab > Item-level targeting > Add > Security Group > Sales-Users
```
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
