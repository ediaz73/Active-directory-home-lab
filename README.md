# Active Directory Home Lab

## Project Overview

This project demonstrates the deployment and administration of a Windows Server 2022 Active Directory environment in a virtualized home lab. The objective was to gain hands-on experience with Windows Server administration, identity and access management, DNS, Group Policy, and common IT help desk tasks.

The environment simulates a small organization with three departments: IT, Human Resources, and Finance.

## Technologies Used

- Windows Server 2022 Standard Evaluation (Desktop Experience)
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Active Directory Users and Computers (ADUC)
- Group Policy Management (GPMC)
- UTM Virtualization
- Windows Command Prompt
- macOS

## Lab Environment

| Component | Configuration |
|---|---|
| Host Platform | Apple Silicon Mac |
| Virtualization Software | UTM |
| Guest Operating System | Windows Server 2022 |
| Virtual CPU | 2 cores |
| RAM | 4 GB |
| Virtual Storage | 40 GB |
| Network Mode | Shared Network (NAT) |
| Server Hostname | DC01 |
| Domain Name | corp.example.test |
| NetBIOS Name | CORP |
| IP Configuration | Static IPv4 |

## 1. Windows Server Deployment

- Created a virtual machine using UTM.
- Installed Windows Server 2022 Standard Evaluation with Desktop Experience.
- Configured the local administrator account.
- Verified successful installation through Server Manager.
- 
### Windows Server Dashboard

![Windows Server Dashboard](screenshots/01-servermanagerdashboard.png)

## 2. Server and Network Configuration

- Renamed the server to DC01.
- Configured a static IPv4 address.
- Configured subnet mask, default gateway, and DNS settings.
- Verified network configuration using `ipconfig /all`.
- Tested connectivity to the virtual network gateway using `ping`.

### Static IP Configuration

![Static IP Configuration](screenshots/02-staticipconfiguration.png)

## 3. Active Directory and DNS

- Installed the Active Directory Domain Services role.
- Promoted DC01 to a domain controller.
- Created a new Active Directory forest named `corp.example.test`.
- Configured the integrated DNS service.
- Verified domain controller configuration through Server Manager.
- Successfully tested internal hostname resolution using `nslookup`.

### Domain Controller Verification

![Domain Controller Verification](screenshots/06-domain-controller-verification.png)

### DNS Resolution Verification

![DNS Resolution Verification](screenshots/07-dnsresolution-verification.png)

## 4. Organizational Units and User Management

Created three organizational units to simulate departmental organization within a business.

| Organizational Unit | User Accounts |
|---|---|
| IT | James Carter, Sarah Mitchell |
| HR | Emily Johnson, Michael Davis |
| Finance | Daniel Wilson, Olivia Brown |

All employee accounts are fictional and were created exclusively for this lab.

Configured six standard domain user accounts with temporary passwords and password changes required at the next logon.

### Organizational Unit Structure

![Organizational Unit Structure](screenshots/08-organizational-unit-structure.png)

## 5. Security Group Management

Created three Global Security groups and assigned users according to their departments.

| Security Group | Department | Members |
|---|---|---|
| IT_Employees | IT | 2 |
| HR_Employees | Human Resources | 2 |
| Finance_Employees | Finance | 2 |

Verified group membership through Active Directory Users and Computers.

### IT Security Group Membership

![IT Security Group Membership](screenshots/12-ITSecurity-groupmembers.png)

## 6. Group Policy Configuration

Created a Group Policy Object named `HR - Restrict Control Panel` and linked it to the HR organizational unit.

Policy configuration:

- Configuration Type: User Configuration
- Category: Administrative Templates
- Policy: Prohibit access to Control Panel and PC settings
- Policy State: Enabled
- Target OU: HR

Verified the configured policy through Group Policy Management.

The policy was configured and linked successfully. Client-side enforcement was not tested because the lab consisted of a single Windows Server virtual machine.

### Group Policy Configuration

![Group Policy Configuration](screenshots/15-grouppolicy-configuration.png)

## 7. Simulated IT Help Desk Tasks

Performed common account administration tasks to simulate an enterprise IT support environment.

| Ticket | Issue | Action | Status |
|---|---|---|---|
| HD-001 | Forgotten password | Reset password and required a change at next logon | Resolved |
| HD-002 | Temporary employee leave | Disabled and subsequently re-enabled the user account | Resolved |

Verified that the re-enabled employee retained their departmental security group membership.

### Password Reset

![Password Reset](screenshots/17-helpdesk-passwordreset.png)

### Account Management

![Account Re-enabled](screenshots/19-helpdesk-accountenabled.png)

## 8. Troubleshooting

### Windows Server Installation Error

During the initial installation of Windows Server 2022 in UTM, the following error occurred:

"Windows cannot find the Microsoft Software License Terms."

Troubleshooting steps:

1. Reviewed the virtual machine hardware configuration.
2. Increased allocated RAM from 4 GB to 6 GB.
3. Retested the installation, but the error persisted.
4. Restored the original 4 GB RAM configuration.
5. Inspected the attached virtual installation media.
6. Disconnected the additional UTM guest tools ISO.
7. Retried the Windows Server installation.

**Result:** The installation successfully proceeded to the license agreement and completed without further installation errors.

**Lesson learned:** Troubleshooting virtual machine installation issues requires evaluating hardware allocation, installation media, and virtual drive configurations rather than assuming the initial error message identifies the root cause.

### DNS Server Displayed as Unknown

During DNS verification, `nslookup` displayed the DNS server name as Unknown.

Despite this message, the domain controller hostname successfully resolved to IPv4 and IPv6 addresses. This demonstrated successful forward DNS resolution.

Reverse DNS configuration was outside the scope of this project.

## 9. Project Documentation

Screenshots were captured throughout the project to document installation, configuration, verification, and account administration.

The screenshots are organized in the `screenshots` directory.

Network identifiers and other potentially identifying information have been redacted for privacy.

[View all 19 project screenshots](screenshots/)

## 10. Skills Demonstrated

- Windows Server administration
- Virtual machine deployment and configuration
- IPv4 network configuration
- Active Directory Domain Services
- Domain controller deployment
- DNS configuration and troubleshooting
- Organizational unit management
- User account provisioning
- Security group administration
- Group Policy configuration
- Password resets
- Account disabling and re-enabling
- Technical troubleshooting
- IT help desk documentation

## Project Summary

| Component | Total |
|---|---:|
| Domain Controllers | 1 |
| Active Directory Forests | 1 |
| Organizational Units | 3 |
| Employee Accounts | 6 |
| Security Groups | 3 |
| Custom Group Policy Objects | 1 |
| Simulated Help Desk Tickets | 2 |
| Documentation Screenshots | 19 |

## Conclusion

This project provided hands-on experience with foundational enterprise IT administration and demonstrated the configuration and management of a small Active Directory environment.

The lab was designed to develop practical skills relevant to IT support, help desk, networking, and entry-level systems administration roles.

## Disclaimer

This project was completed in a local virtualized environment for educational and professional development purposes. All employee identities and organizational structures are fictional. No production systems or real employee accounts were involved.
