## Environment Details

- **Domain**: DanielR.local
- **Windows Server (GUI)**: 10.0.5.6
- **Windows Server Core**: 10.0.5.8

## Prerequisites

- Active Directory Domain Services installed and configured
- Administrative access to both servers
- Static IP addresses assigned to both servers
- Servers joined to the DanielR.local domain

---

## Part 1: Windows Server (GUI) - 10.0.5.6

### Installing DHCP Server Role

1. Open **Server Manager**
2. Click **Manage** → **Add Roles and Features**
3. Click **Next** through the "Before You Begin" page
4. Select **Role-based or feature-based installation**
5. Select your server (10.0.5.6) from the server pool
6. Check **DHCP Server** from the roles list
7. Click **Add Features** when prompted
8. Click **Next** through Features, then click **Next** on the DHCP Server page
9. Click **Install**
10. Wait for installation to complete, then click **Close**

### Post-Installation Configuration

1. In Server Manager, click the notification flag (top-right)
2. Click **Complete DHCP configuration**
3. In the DHCP Post-Install configuration wizard, click **Next**
4. Select **Use the following user's credentials** and ensure it shows your domain admin account
5. Click **Commit**
6. Click **Close**

### Authorizing DHCP Server in Active Directory

1. Open **DHCP Management Console** (dhcpmgmt.msc)
2. Right-click on the server name (10.0.5.6)
3. Select **Authorize**
4. Wait a moment, then press F5 to refresh
5. The server icon should now have a green checkmark

### Creating a DHCP Scope

1. In DHCP Management Console, expand the server node
2. Right-click **IPv4** → **New Scope**
3. Click **Next** on the welcome screen
4. Enter scope details:
   - **Name**: `DanielR-Primary-Scope` (or your preferred name)
   - **Description**: `Primary DHCP scope for DanielR.local domain`
5. Click **Next**
6. Configure IP Address Range:
   - **Start IP address**: `10.0.5.100`
   - **End IP address**: `10.0.5.200`
   - **Length**: `24`
   - **Subnet mask**: `255.255.255.0`
7. Click **Next**
8. Add exclusions if needed (e.g., 10.0.5.1-10.0.5.50 for static IPs), then click **Next**
9. Set lease duration (default is 8 days), click **Next**
10. Select **Yes, I want to configure these options now**, click **Next**
11. Configure Router (Default Gateway):
    - Enter: `10.0.5.2`
    - Click **Add**
12. Click **Next**
13. Configure DNS Servers:
    - Enter your DNS server IP (e.g., `10.0.5.6` if this server is also DNS)
    - Click **Add**
14. Enter **Parent domain**: `DanielR.local`
15. Click **Next**
16. Skip WINS servers (unless needed), click **Next**
17. Select **Yes, I want to activate this scope now**
18. Click **Next**, then **Finish**

### Configuring DHCP Options

1. In DHCP Console, expand **IPv4** → **Scope** → **Scope Options**
2. Right-click **Scope Options** → **Configure Options**
3. Common options to configure:
   - **003 Router**: Default gateway (10.0.5.2)
   - **006 DNS Servers**: Domain DNS servers
   - **015 DNS Domain Name**: DanielR.local
   - **044 WINS/NBNS Servers**: If using WINS
4. Click **OK**

---

## Part 2: Windows Server Core - 10.0.5.8

### Installing DHCP Server Role

1. Open PowerShell with administrative privileges
2. Install the DHCP Server role:

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
```

3. Wait for installation to complete

### Post-Installation Configuration

1. Create security groups for DHCP:

```powershell
netsh dhcp add securitygroups
```

2. Restart the DHCP service:

```powershell
Restart-Service DHCPServer
```

### Authorizing DHCP Server in Active Directory

1. Authorize the DHCP server in AD:

```powershell
Add-DhcpServerInDC -DnsName "CORE-SERVER.DanielR.local" -IPAddress 10.0.5.8
```

(Replace `CORE-SERVER` with your actual server hostname)

2. Verify authorization:

```powershell
Get-DhcpServerInDC
```

### Creating a DHCP Scope

1. Create a new scope:

```powershell
Add-DhcpServerv4Scope -Name "DanielR-Core-Scope" `
    -StartRange 10.0.5.201 `
    -EndRange 10.0.5.250 `
    -SubnetMask 255.255.255.0 `
    -LeaseDuration 8.00:00:00 `
    -Description "DHCP scope managed by Core server"
```

2. Set the default gateway (router):

```powershell
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 `
    -Router 10.0.5.2
```

3. Set DNS servers:

```powershell
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 `
    -DnsServer 10.0.5.6 `
    -DnsDomain "DanielR.local"
```

4. Activate the scope:

```powershell
Set-DhcpServerv4Scope -ScopeId 10.0.5.0 -State Active
```

### Adding Exclusion Ranges (Optional)

```powershell
Add-DhcpServerv4ExclusionRange -ScopeId 10.0.5.0 `
    -StartRange 10.0.5.201 `
    -EndRange 10.0.5.210
```

### Configuring Additional DHCP Options

```powershell
# Set WINS servers (if needed)
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 `
    -OptionId 44 `
    -Value 10.0.5.6

# Set NetBIOS node type
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 `
    -OptionId 46 `
    -Value 8
```

---

## High Availability Configuration (Optional)

### Setting Up DHCP Failover Between Servers

This configuration allows both servers to provide DHCP services with automatic failover.

#### On Windows Server (GUI) - 10.0.5.6:

1. Open DHCP Management Console
2. Right-click **IPv4** → **Configure Failover**
3. Select the scope(s) to include in failover
4. Click **Next**
5. Click **Add Server** and enter: `10.0.5.8`
6. Configure failover settings:
   - **Relationship Name**: `DanielR-DHCP-Failover`
   - **Maximum Client Lead Time**: 1 hour
   - **Mode**: Load Balance or Hot Standby
   - **Load Balance Percentage**: 50/50 (if using Load Balance)
   - **State Switchover Interval**: Enable automatic state switchover
   - **Shared Secret**: Enter a secure password
7. Click **Next**, then **Finish**

#### On Windows Server Core - 10.0.5.8:

```powershell
Add-DhcpServerv4Failover -ComputerName "10.0.5.8" `
    -PartnerServer "10.0.5.6" `
    -Name "DanielR-DHCP-Failover" `
    -ScopeId 10.0.5.0 `
    -LoadBalancePercent 50 `
    -MaxClientLeadTime 01:00:00 `
    -AutoStateTransition $True `
    -StateSwitchInterval 00:30:00 `
    -SharedSecret "YourSecurePassword"
```

---

## Verification and Testing

### Verifying DHCP Server Status

**Windows Server (GUI):**
1. Open DHCP Console
2. Check for green checkmark on server icon
3. Right-click server → **All Tasks** → **Display Statistics**

**Windows Server Core:**

```powershell
# Check DHCP service status
Get-Service DHCPServer

# View scope statistics
Get-DhcpServerv4ScopeStatistics

# View active leases
Get-DhcpServerv4Lease -ScopeId 10.0.5.0

# Check authorization status
Get-DhcpServerInDC
```

### Testing DHCP Client Configuration

On a Windows client machine:

1. Set network adapter to obtain IP address automatically
2. Open Command Prompt as Administrator
3. Release current IP:
```cmd
ipconfig /release
```

4. Renew IP address:
```cmd
ipconfig /renew
```

5. Verify configuration:
```cmd
ipconfig /all
```

Check that:
- IP address is within the configured scope range
- Subnet mask matches (255.255.255.0)
- Default gateway is correct (10.0.5.2)
- DNS servers are configured correctly
- DNS suffix is DanielR.local

---

## Monitoring and Maintenance

### View DHCP Leases

**Windows Server (GUI):**
- DHCP Console → IPv4 → Scope → Address Leases

**Windows Server Core:**

```powershell
# View all leases
Get-DhcpServerv4Lease -ScopeId 10.0.5.0

# View specific lease
Get-DhcpServerv4Lease -ScopeId 10.0.5.0 -ClientId "00-15-5D-00-00-00"
```

### Backup DHCP Configuration

**Windows Server (GUI):**
1. DHCP Console → Right-click server
2. **Backup**
3. Choose backup location

**Windows Server Core:**

```powershell
Backup-DhcpServer -Path "C:\DHCPBackup" -ComputerName "10.0.5.8"
```

### Restore DHCP Configuration

**Windows Server Core:**

```powershell
Restore-DhcpServer -Path "C:\DHCPBackup" -ComputerName "10.0.5.8"
```

---

## Troubleshooting

### Common Issues and Solutions

**Issue: DHCP server not authorized**
- Solution: Ensure you're logged in as Domain Admin
- Re-run authorization commands
- Check Event Viewer for DHCP-Server logs

**Issue: Clients not receiving IP addresses**
- Verify scope is activated
- Check that DHCP Server service is running
- Verify firewall rules allow DHCP traffic (UDP ports 67, 68)
- Ensure sufficient available addresses in scope

**Issue: Conflict detection errors**
- Increase conflict detection attempts:
```powershell
Set-DhcpServerv4Scope -ScopeId 10.0.5.0 -ConflictDetectionAttempts 2
```

**Viewing DHCP Logs:**

Logs are located at: `C:\Windows\System32\DHCP\`

Enable detailed logging:

```powershell
Set-DhcpServerAuditLog -Enable $True -Path "C:\Windows\System32\DHCP\"
```

### Useful PowerShell Commands

```powershell
# View all scopes
Get-DhcpServerv4Scope

# View scope details
Get-DhcpServerv4Scope -ScopeId 10.0.5.0

# View scope options
Get-DhcpServerv4OptionValue -ScopeId 10.0.5.0

# View server options
Get-DhcpServerv4OptionValue

# Check failover status
Get-DhcpServerv4Failover

# View DHCP statistics
Get-DhcpServerv4Statistics
```

---

## Security Best Practices

1. **Authorize only trusted DHCP servers** in Active Directory
2. **Enable DHCP audit logging** for tracking changes
3. **Use DHCP Name Protection** to prevent name squatting:
```powershell
Set-DhcpServerv4DnsSetting -ComputerName "10.0.5.8" `
    -DynamicUpdates "Always" `
    -NameProtection $True
```
4. **Regularly backup DHCP configurations**
5. **Monitor DHCP server logs** for unauthorized devices
6. **Implement MAC address filtering** if required for specific scopes
7. **Use DHCP policies** for conditional IP assignment

---

## Additional Resources

- [Microsoft DHCP Documentation](https://docs.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-top)
- [DHCP PowerShell Cmdlets Reference](https://docs.microsoft.com/en-us/powershell/module/dhcpserver/)
- [DHCP Failover Configuration Guide](https://docs.microsoft.com/en-us/windows-server/networking/technologies/dhcp/dhcp-failover)

---
