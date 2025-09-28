# Assignment - ADDS & Group Policy

## 1. In dealing with Group Policy, what are two commands and their use for verifying and troubleshooting group policies applied by a Domain Controller?

**gpupdate** - Forces an immediate refresh of Group Policy settings on the local computer. Use `gpupdate /force` to reapply all policy settings regardless of whether they've changed.

**gpresult** - Displays the Resultant Set of Policy (RSoP) information for a user or computer. Use `gpresult /r` for a summary or `gpresult /h filename.html` to generate a detailed HTML report showing which policies are applied and their sources.

## 2. When are COMPUTER group policy settings applied, and when are USER group policy settings applied?

**COMPUTER group policy settings** are applied during computer startup, before the user logon screen appears. They're also refreshed periodically in the background (every 90-120 minutes by default).

**USER group policy settings** are applied when a user logs on to the domain. Like computer settings, they're also refreshed periodically in the background during the user session.

## 3. Within a Windows Domain, why is it important that Domain Controllers replicate Active Directory information?

Domain Controllers must replicate Active Directory information to ensure:
- **Consistency** - All DCs have the same directory data
- **Fault tolerance** - If one DC fails, others can continue servicing requests
- **Load distribution** - Authentication and directory queries can be handled by any DC
- **Geographic accessibility** - Users can authenticate to the nearest DC regardless of location
- **Data integrity** - Changes made at one DC are propagated to all others, preventing conflicts

## 4. What is the purpose of an Organizational Unit?

Organizational Units serve to:
- **Organize objects** - Group users, computers, and other AD objects logically (by department, location, function, etc.)
- **Delegate administration** - Assign administrative rights to specific OUs without granting domain-wide access
- **Apply Group Policy** - Link policies to OUs for targeted application to specific groups of objects
- **Simplify management** - Create a hierarchical structure that mirrors organizational structure

## 5. You have a group policy setup and want to test it on a particular account or computer before making changes everywhere? How could you accomplish this?

Several approaches can accomplish this:

**Create a test OU** - Move the target user/computer accounts to a separate OU and link your test policy there before broader deployment.

**Use Security Filtering** - Configure the Group Policy's Security Filtering to apply only to specific users or security groups, allowing selective testing.

**WMI Filtering** - Create WMI filters to target specific computers based on hardware, software, or other criteria.

**Loopback Processing** - For computer-specific testing, enable loopback processing in User Configuration to apply computer-targeted user settings.

The test OU approach is generally the most straightforward and commonly used method for controlled policy testing.