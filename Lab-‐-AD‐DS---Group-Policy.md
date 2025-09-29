## Prerequisites
- Lab 4 is complete and operational
- Domain: DanielR.local
- Network: 10.0.5.0/24

---

## Part 1: OU Structure Creation

1. **Open Active Directory Users and Computers**:
   - Server Manager → Tools → Active Directory Users and Computers

2. **Create OU structure**:
   - Right-click on `DanielR.local` domain
   - New → Organizational Unit → Name: `SYS255`

<img width="657" height="456" alt="image" src="https://github.com/user-attachments/assets/53123213-050a-41a3-8be3-2ea8aadcc128" />


   - Right-click on `SYS255` OU → New → Organizational Unit → Name: `Accounts`
   - Right-click on `SYS255` OU → New → Organizational Unit → Name: `Computers`  
   - Right-click on `SYS255` OU → New → Organizational Unit → Name: `Groups`

3. **Create Users in SYS255\Accounts**:
   - Right-click `SYS255\Accounts` OU → New → User
   - Create: Alice, Bob, Charlie (set passwords, uncheck "User must change password at next logon")

4. **Move WKS01 Computer**:
   - In left pane, expand `DanielR.local` → click `Computers` folder
   - Drag `WKS01` from `Computers` folder to `SYS255\Computers` OU

<img width="534" height="304" alt="image" src="https://github.com/user-attachments/assets/94aaa15f-e8bd-4276-a291-ff91d4ae4350" />


5. **Create Security Group in SYS255\Groups**:
   - Right-click `SYS255\Groups` OU → New → Group
   - Name: `custom-desktop`, Group scope: Global, Group type: Security
   - Right-click `custom-desktop` group → Properties → Members tab → Add → Alice, Bob (not Charlie)

---

## Part 2: User Policy - Remove Recycle Bin

1. **Open Group Policy Management**:
   - Server Manager → Tools → Group Policy Management

<img width="673" height="344" alt="image" src="https://github.com/user-attachments/assets/fc8e504b-5b47-48e8-9a33-559d8fe08ac4" />

2. **Create GPO**:
   - In left pane: Expand Forest → Domains → DanielR.local
   - Right-click `SYS255` OU → Create a GPO in this domain, and Link it here

<img width="411" height="237" alt="image" src="https://github.com/user-attachments/assets/0f0ed209-4da4-45d3-803a-8e6b0cf6360a" />

   - Name: `sys255-desktop` → OK

3. **Configure Security Filtering**:
   - In left pane: Click on `sys255-desktop` GPO (under SYS255)
   - In right pane bottom: **Security Filtering** section
   - Select `Authenticated Users` → Remove
   - Click Add → Type: `custom-desktop` → Check Names → OK
   - Click Add → Type: `Domain Computers` → Check Names → OK

<img width="724" height="479" alt="image" src="https://github.com/user-attachments/assets/012a9fda-aa95-43a2-84a0-5f84009a7e51" />

4. **Fix Computer Application**:
   - With `sys255-desktop` selected, click **Delegation** tab (top right)
   - Click **Advanced** button
   - Find `Domain Computers` → Double-click
   - **Uncheck** "Apply group policy" → OK

<img width="305" height="336" alt="image" src="https://github.com/user-attachments/assets/e4da34d7-fda0-4b49-8ae4-63e18ad57e46" />

5. **Edit Policy Settings**:
   - Right-click `sys255-desktop` → Edit (Group Policy Management Editor opens)
   - Navigate: User Configuration → Policies → Administrative Templates → Desktop
   - Double-click **Remove Recycle Bin icon from desktop**
   - Select **Enabled** → OK
   - Close Group Policy Management Editor

### Deliverable 1
Login to WKS01 as Alice. Screenshot showing:
- VM name
- No Recycle Bin on desktop  
- Output of `gpresult /r`

---

## Part 3: Computer Policy - Disable Last Login

1. **Create Computer GPO**:
   - In Group Policy Management, expand SYS255 → click on **Computers** OU
   - Right-click `Computers` OU → Create a GPO in this domain, and Link it here
   - Name: `DisableLastLogin` → OK

<img width="702" height="428" alt="image" src="https://github.com/user-attachments/assets/5af9bb69-d02f-4f88-b363-7655a4029386" />

2. **Configure Security Filtering**:
   - Click on `DisableLastLogin` GPO (under SYS255\Computers)
   - In Security Filtering section (bottom right):
   - Select `Authenticated Users` → Remove
   - Click Add → Type: `Domain Computers` → Check Names → OK

<img width="686" height="554" alt="image" src="https://github.com/user-attachments/assets/4dd7a3ad-3aab-4763-9835-eb101d8a6c55" />

3. **Edit Computer Policy**:
   - Right-click `DisableLastLogin` → Edit
   - Navigate: Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options
   - Double-click **Interactive logon: Do not display last user name**
   - Select **Enabled** → OK
   - Close Group Policy Management Editor

### Deliverable 2
On WKS01, run from elevated command prompt:
```cmd
gpupdate /force
gpresult /scope computer /r
```
Screenshot showing DisableLastLogin policy applied.

### Deliverable 3
Sign out of WKS01. Screenshot showing login screen without last user information.

---

## Part 4: Assessment Preparation

### Deliverable 4
Create network diagram showing:
- Device hostnames
- IP addresses (10.0.5.2 firewall, 10.0.5.3 DHCP, 10.0.5.5 DNS/AD, 10.0.5.100 WKS01)
- Services running on each device
- Network connections

---

## Troubleshooting Commands

```cmd
# Check group membership
whoami /groups

# Force policy update
gpupdate /force

# Check applied policies
gpresult /r
gpresult /scope computer /r
```

## Common Issues
- **Policy shows "Denied (Security)"**: Check user is in custom-desktop group
- **Computer policy not applying**: Verify Domain Computers in security filtering
- **Need elevated prompt**: Right-click Command Prompt → "Run as Administrator"