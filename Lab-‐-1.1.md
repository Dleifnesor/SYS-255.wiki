# SYS255 Tech Journal

## Lab 1.1

### Deliverable 1: Router Ping Test (3 points)
- **Task**: Ping from fw01 to champlain.edu
- **Steps**: 
  1. Select option 8 for shell access
  2. Execute ping command to champlain.edu
  3. Screenshot successful ping results
  4. Type `exit` to leave command shell

### Deliverable 2: PowerShell Commands on wks01 (2 points)
- **Required Commands**:
  - `whoami` - displays current user
  - `hostname` - shows computer name
  - `ping -n 1 google.com` - single ping to Google
  - `ipconfig` - displays network configuration
- **Task**: Screenshot showing all command outputs in PowerShell

### Deliverable 3: Web Navigation (2 points)
- **Task**: Navigate to champlain.edu using Chrome on wks01
- **Requirements**: Screenshot must include Virtual Machine Name banner

### Deliverable 4: Traceroute Analysis (1 point)
- **Command**: `tracert champlain.edu -h 3`
- **Purpose**: Show packet routing from private LAN to WAN
- **Output**: Screenshot displaying hops 1-3 only

### Deliverable 5: Technical Reflection (1 point)
**Unfamiliar Terms/Concepts:**

1. **Default Gateway**: The router interface that serves as the forwarding host to other networks when no other route specification matches the destination IP address. Critical for inter-network communication.

2. **Traceroute/Tracert**: Network diagnostic tool that displays the path packets take from source to destination, showing each hop (router) along the route and response times.

3. **PowerShell vs Command Prompt**: PowerShell is an advanced command-line shell and scripting language built on .NET, offering more powerful cmdlets compared to traditional Windows Command Prompt.

### Deliverable 6: Specification Compliance (1 point)
- All deliverables completed according to specifications
- Screenshots include required elements
- Commands executed as instructed

## Technical Terms Deep Dive

### 1. Default Gateway
**Background**: Acts as an access point or IP router that a networked computer uses to send information to a computer in another network or the internet.

**Importance**: 
- Enables communication between different network segments
- Critical for internet access from private networks
- Single point of failure if not properly configured

**Source**: [Cisco Networking Basics](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13769-5.html)

### 2. Network Address Translation (NAT)
**Background**: Allows private IP networks to connect to the internet by translating private addresses to public ones.

**Pros**:
- Conserves public IP addresses
- Provides security through address hiding
- Enables multiple devices to share single public IP

**Cons**:
- Can complicate certain applications
- Adds processing overhead
- May interfere with end-to-end connectivity

**Source**: [RFC 1631 - NAT Specification](https://tools.ietf.org/html/rfc1631)

### 3. ICMP (Internet Control Message Protocol)
**Background**: Network layer protocol used for diagnostic and error reporting (ping, traceroute use ICMP).

**Features**:
- Error reporting for undeliverable packets
- Network diagnostic capabilities
- No data transfer - purely informational

**Security Considerations**:
- Often blocked by firewalls
- Can be used for reconnaissance attacks
- Essential for network troubleshooting

**Source**: [RFC 792 - ICMP Specification](https://tools.ietf.org/html/rfc792)

## Network Configuration Notes

### fw01 Router Configuration
- Configured as default gateway for internal network
- NAT enabled for outbound internet access
- ICMP responses enabled for diagnostic purposes

### wks01 Workstation Setup
- Windows-based system with PowerShell access
- Chrome browser installed for web testing
- Network configured to use fw01 as gateway

### Key Network Topology
```
[wks01] --> [fw01 Router] --> [Internet] --> [champlain.edu]
Private LAN    Gateway         WAN           Destination
```

---
*Last Updated: [Current Date]*
*Course: SYS255 - System Administration*