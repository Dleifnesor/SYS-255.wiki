
## Path, Shortcuts, Command Completion and History

You will find that many of your Linux bash shortcuts and commands will work in PowerShell. The PowerShell designers have created "aliases" so that commands like `ls`, `pwd`, `cd ~`, and `history` will all work on Windows. 

PowerShell is an object-oriented scripting language. To access the path string from the environment object, note the first command in the illustration:

```powershell
$env:Path
```

---

## Looping

The following code sequence shows assignment of the `$env:Path` string to the `$mypath` variable, followed by the conversion of that path to an array using the split operator. Once we have the array, we loop through it using the `Foreach` method. Give this a try:

```powershell
$mypath = $env:Path
$pathArray = $mypath.Split(';')
foreach ($path in $pathArray) {
    Write-Host $path
}
```

---

## Aliasing and Get-ChildItem

The following further illustrates the object-oriented nature of PowerShell. The legacy `dir` and `ls` commands really point to a PowerShell "cmdlet" called `Get-ChildItem`. If the object contains other objects, it can be enumerated.

```powershell
Get-Alias ls
Get-Alias dir
Get-ChildItem
```

### Create Your Own Alias

Here's a common alias used in Windows by those who grew up with Linux. Note the error when the Linux admin types in `ifconfig`. Setting the alias this way only lasts for the current session. If you want one to be persistent, you need to research PowerShell profiles.

```powershell
Set-Alias -Name ifconfig -Value ipconfig
```

### **Deliverable 1**

Create and demonstrate your own alias other than `ifconfig`. Provide a screenshot of the alias creation syntax and execution.
i
**Example:**
```powershell
Set-Alias -Name <your-alias> -Value <actual-command>
<your-alias>
```

---

## Creating a Script

Take the list of servers (`servers.txt`), and PowerShell file (`servers.ps1`). You may wish to have Windows Explorer show file extensions.

You will notice right away when executing the script via `./servers.ps1` that there is an error. You have to configure Windows to allow PowerShell scripting.

### Setting Execution Policy

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

The `Set-ExecutionPolicy` command shown above allows current users to run local scripts and digitally signed remote scripts. This is analogous to `chmod +x` on Linux for all the user's PowerShell scripts.

### **Deliverable 2**

Extend this script to ping each server in the list one time. Provide a screenshot showing the syntax and output of your script.

**Example `servers.ps1`:**
```powershell
$servers = Get-Content -Path "servers.txt"
foreach ($server in $servers) {
    Write-Host "Pinging $server..."
    Test-Connection -ComputerName $server -Count 1
}
```

---

## Parameters

The script, as created, has a flaw in that the path and file name of the `servers.txt` file are "hard-coded", as opposed to being dynamically passed in as a parameter. Extend `servers.ps1` to accept a file path as a parameter.

**Example with parameters:**
```powershell
param(
    [string]$FilePath
)

$servers = Get-Content -Path $FilePath
foreach ($server in $servers) {
    Write-Host "Processing $server..."
}
```

### DNS Resolution Commands

Consider the following set of DNS Resolution Commands:

```powershell
Resolve-DnsName -Name server01.DanielR.local -Type A
Resolve-DnsName -Name server01.DanielR.local -Type MX
```

### **Deliverable 3**

Write a script that takes two parameters that include the DNS response Type and a file with a list of hosts. Your output should look similar to the following. You may need to conduct some research to see how to pass more than one parameter. Provide a screenshot of your syntax and execution output.

**Example script:**
```powershell
param(
    [string]$FilePath,
    [string]$RecordType = "A"
)

$hosts = Get-Content -Path $FilePath
foreach ($host in $hosts) {
    Write-Host "Resolving $host - Type: $RecordType"
    Resolve-DnsName -Name $host -Type $RecordType
}
```

**Execution:**
```powershell
.\dns-lookup.ps1 -FilePath "hosts.txt" -RecordType "A"
```

---

## Remote PowerShell

Move over to your AD Server (Windows Server) and open up a PowerShell prompt. Though Windows does not natively support SSH for remote access, PowerShell can be invoked remotely using PSSession.

### Interactive Remote Session

```powershell
Enter-PSSession -ComputerName FS01.DanielR.local
```

### **Deliverable 4**

Provide a screenshot that shows a remote PS-Session and the command of your choice on FS01.

**Example commands in remote session:**
```powershell
[FS01.DanielR.local]: PS> Get-Service
[FS01.DanielR.local]: PS> Get-Process
[FS01.DanielR.local]: PS> Get-ComputerInfo
```

Exit the session:
```powershell
[FS01.DanielR.local]: PS> Exit-PSSession
```

### Remote Command Execution

The following command shows how one can just launch a command remotely without having an interactive session.

```powershell
Invoke-Command -ComputerName FS01.DanielR.local -ScriptBlock { Get-Service }
```

### **Deliverable 5**

Explore the `-ScriptBlock` option and provide a screenshot showing your own command launched on FS01.

**Examples:**
```powershell
Invoke-Command -ComputerName FS01.DanielR.local -ScriptBlock { Get-EventLog -LogName System -Newest 5 }
Invoke-Command -ComputerName FS01.DanielR.local -ScriptBlock { Get-Disk }
Invoke-Command -ComputerName FS01.DanielR.local -ScriptBlock { Get-NetIPAddress }
```

---

## Active Directory Management

### **Deliverable 6**

Using PowerShell on AD, figure out how to add a single user to Active Directory, and then how to add that user to a domain group that you create. Provide a screenshot that shows the command syntax and execution with response.

**Creating a new user:**
```powershell
New-ADUser -Name "John Doe" -GivenName "John" -Surname "Doe" -SamAccountName "jdoe" -UserPrincipalName "jdoe@DanielR.local" -Path "OU=Users,DC=DanielR,DC=local" -AccountPassword (ConvertTo-SecureString "P@ssw0rd123" -AsPlainText -Force) -Enabled $true
```

**Creating a new group:**
```powershell
New-ADGroup -Name "IT Department" -GroupScope Global -GroupCategory Security -Path "OU=Groups,DC=DanielR,DC=local"
```

**Adding user to group:**
```powershell
Add-ADGroupMember -Identity "IT Department" -Members "jdoe"
```

**Verify membership:**
```powershell
Get-ADGroupMember -Identity "IT Department"
```

---

## Workstation Remote Access

### **Deliverable 7**

If you try the PS-Remoting commands against your workstation, it may fail due to firewall and other issues. Research the problem and see if you can resolve them. Take a screenshot of remote command invocation from AD to your workstation.

**Common troubleshooting steps on the workstation:**

1. **Enable PSRemoting:**
```powershell
Enable-PSRemoting -Force
```

2. **Configure TrustedHosts (if not in domain):**
```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "AD01.DanielR.local" -Force
```

3. **Check Windows Firewall:**
```powershell
Get-NetFirewallRule -Name "WINRM-HTTP-In-TCP" | Select-Object Name, Enabled
Enable-NetFirewallRule -Name "WINRM-HTTP-In-TCP"
```

4. **Verify WinRM service:**
```powershell
Get-Service WinRM
Start-Service WinRM
Set-Service WinRM -StartupType Automatic
```

**Test from AD server:**
```powershell
Test-WSMan -ComputerName WKS01.DanielR.local
Invoke-Command -ComputerName WKS01.DanielR.local -ScriptBlock { Get-ComputerInfo }
```

---

## Optional: Fixing Restrictive UAC on a Workstation

This tweak is configured by opening the registry editor on the Windows workstation (`regedit` command), navigating to the registry key below, and setting its value.

**Registry Path:**
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System
```

**Registry Key:**
- Name: `LocalAccountTokenFilterPolicy`
- Type: `DWORD (32-bit)`
- Value: `1`

**PowerShell method:**
```powershell
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "LocalAccountTokenFilterPolicy" -Value 1 -PropertyType DWORD -Force
```

**Note:** A system restart may be required for this change to take effect.

