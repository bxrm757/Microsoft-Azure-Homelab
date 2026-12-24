# 04 - Microsoft Entra ID Exploration & Identity Management

## Project Overview

The fourth phase of the Microsoft Azure Security Labs project focuses on identity and access management (IAM) using Microsoft Entra ID, formerly known as Azure Active Directory.

This lab explores the administration of cloud-based identities, including user account provisioning, password management, security group configuration, role-based access control (RBAC), and authentication monitoring.

The purpose of this exercise is to develop practical experience managing cloud identities while applying cybersecurity principles such as least-privilege access, centralized identity administration, and security auditing.

Additionally, this lab incorporates authentication troubleshooting and audit log analysis to demonstrate how Microsoft Entra ID records identity-related administrative activities.

## Learning Objectives

- Explore Microsoft Entra ID and its identity management capabilities.
- Create and manage cloud-based user accounts.
- Perform administrative password resets and verify account authentication.
- Configure security groups and manage user membership.
- Examine Microsoft Entra administrative roles and permissions.
- Explore Azure role-based access control (RBAC).
- Investigate authentication events using Microsoft Entra sign-in logs.
- Analyze directory audit logs to identify administrative changes.
- Apply identity security and least-privilege principles within a cloud environment.

---

## 1. Microsoft Entra ID Overview

- Accessed Microsoft Entra ID through the Microsoft Azure Portal.
- Navigated to the directory overview to examine the existing identity management environment.
- Verified that the directory was operating under the **Microsoft Entra ID Free** license.
- Reviewed available administrative features, including users, groups, roles, applications, and authentication monitoring.
- Examined the relationship between Microsoft Entra ID and Azure cloud infrastructure.
- Established familiarity with the identity administration interface before creating test accounts.
![Entra ID Admin Interface](../
## 2. User Account Creation & Configuration

- Navigated to **Microsoft Entra ID → Users → All users**.
- Initiated the creation of a new test user account for identity management exercises.
- Configured the account using the following settings:

| Configuration | Value |
|---|---|
| Display Name | Security Lab User |
| Username | security.labuser |
| User Type | Member |
| Account Status | Enabled |
| Administrative Role | None |
| Account Purpose | Cybersecurity Lab Testing |

- Reviewed the account configuration before completing user provisioning.
- Created the test identity to support authentication, security group management, and administrative monitoring exercises.
- Avoided assigning unnecessary administrative privileges to the test account.
![User Creation Configuration](../Screenshots/04-Azure-User-Configuration.png)
## 3. User Account Verification

- Navigated to the **All users** management interface following account creation.
- Located the newly created test account within the directory.
- Accessed the account overview to examine its configuration.
- Reviewed available user management properties, including account status, identity information, group membership, and assigned roles.
- Confirmed that the test account was available for subsequent identity management and authentication exercises.
![Newly Created Account](../Screenshots/04-Azure-User-Overview.png)
## 4. User Password Reset & Authentication Verification

During the initial user provisioning process, the test account's generated password was not available for retrieval.

To resolve this issue, an administrative password reset was performed to establish valid credentials and verify successful account authentication.

### Administrative Password Reset

- Accessed **Microsoft Entra ID → Users → All users**.
- Located and selected the previously created test account.
- Initiated an administrative password reset after the original password was unavailable.
- Successfully completed the password reset procedure.
- Established updated credentials for the test account.
- Verified that the account remained accessible following the password reset.

### Authentication Verification

- Attempted authentication using the updated test account credentials.
- Successfully signed in to the Microsoft environment.
- Confirmed that the administrative password reset resolved the initial account access issue.
- Demonstrated practical troubleshooting of cloud-based identity authentication.

### Password Management Audit Log Analysis

- Navigated to **Microsoft Entra ID → Monitoring & health → Audit logs**.
- Reviewed administrative events associated with password management.
- Identified successful password reset and modification operations.
- Examined available event timestamps, activity names, and execution statuses.
- Verified that Microsoft Entra ID recorded the password management operations.

The following audit events were observed:

| Audit Event | Status | Description |
|---|---|---|
| Reset password (by admin) | Success | Administrator-initiated password reset |
| ResetPassword | Success | Password reset operation |
| Change user password | Success | User password modification |
| Change password (self-service) | Success | User-initiated password change |
| Update PasswordProfile | Success | Password-related account update |

![Audit Logs & Password Reset](../Screenshots/04-Azure-Audit-Logs.png)
## 5. Microsoft Entra Security Group Configuration

**Documentation Status:** Pending configuration verification.

This section focuses on creating a security group to organize cloud identities and support centralized access management.

### Planned Configuration

| Configuration | Value |
|---|---|
| Group Type | Security |
| Group Name | SG-Azure-Security-Lab |
| Membership Type | Assigned |
| Description | Security group for Azure cybersecurity lab users |

### Implementation Objectives

- Navigate to **Microsoft Entra ID → Groups → All groups**.
- Create a security group for the cybersecurity lab environment.
- Configure assigned membership to support manual user administration.
- Review group properties and available administrative settings.
- Verify successful group creation.
![Security Group Configuration](../Screenshots/04-Azure-New-Group-Configuration.png)
## 6. Security Group Membership Management

**Documentation Status:** Pending verification.

This section demonstrates how user accounts can be organized through security group membership.

### Implementation Objectives

- Access the previously created `SG-Azure-Security-Lab` security group.
- Navigate to the group's **Members** management interface.
- Add the Security Lab User account.
- Review the updated membership list.
- Verify that the test account appears as an assigned group member.
- Examine how group membership supports centralized identity administration.
![Security Group Membership Interface](../Screenshots/04-Azure-User-Group-Membership.png)
## 7. Microsoft Entra Administrative Roles & Permissions

**Documentation Status:** Pending verification.

This section examines administrative permissions and the principle of least privilege within Microsoft Entra ID.

### Implementation Objectives

- Navigate to **Microsoft Entra ID → Roles and administrators**.
- Review available administrative roles and their associated responsibilities.
- Examine the differences between privileged and read-only administrative permissions.
- Identify how role assignments determine administrative capabilities.
- Review the importance of limiting elevated permissions to authorized accounts.

### Administrative Roles

| Role | Primary Responsibility |
|---|---|
| Global Administrator | Broad administrative control over Microsoft Entra ID |
| User Administrator | User account administration |
| Groups Administrator | Group administration |
| Security Reader | Read-only access to security information |
| Reports Reader | Read-only access to reporting information |

The test account should remain without elevated administrative privileges unless a future exercise specifically requires them.
![Admin Roles & Interface](../Screenshots/04-Azure-Admin-Roles.png)
## 8. Azure Role-Based Access Control Exploration
This section examines Azure RBAC and its role in controlling access to cloud infrastructure.

Unlike Microsoft Entra administrative roles, which govern directory-related permissions, Azure RBAC controls access to Azure resources such as resource groups, virtual machines, and storage services.

### Implementation Objectives

- Navigate to **Azure Portal → Resource Groups**.
- Select the previously configured `RG-Security-Lab` resource group.
- Open **Access control (IAM)**.
- Review available Azure role assignments.
- Examine the permissions associated with common Azure RBAC roles.
- Identify how resource-level permissions support least-privilege access management.

### Azure RBAC Roles

| Role | Description |
|---|---|
| Owner | Full resource management and access assignment |
| Contributor | Resource management without Azure RBAC role assignment privileges |
| Reader | Read-only access to Azure resources |

![Azure IAM interface](../Screenshots/04-Azure-IAM-Interface.png)
## 9. Microsoft Entra Authentication Log Analysis

**Documentation Status:** Successful test authentication reported; sign-in log verification pending.

This section focuses on examining authentication events recorded by Microsoft Entra ID.

### Investigation Objectives

- Navigate to **Microsoft Entra ID → Monitoring & health → Sign-in logs**.
- Locate authentication activity associated with the test account.
- Review available authentication timestamps, applications, and sign-in statuses.
- Identify successful and unsuccessful authentication attempts when available.
- Examine how sign-in logs support identity security monitoring and incident investigation.

### Authentication Monitoring

Microsoft Entra sign-in logs provide visibility into authentication activity and can help security analysts investigate suspicious account access.

This monitoring capability complements previous Windows authentication analysis exercises performed using Splunk.
![Entra ID Sign In Logs](../Screenshots/04-Azure-Sign-In-Logs.png)
## 10. Microsoft Entra Directory Audit Log Analysis

- Accessed the Microsoft Entra ID audit log management interface.
- Reviewed recorded administrative and identity management activities.
- Identified successful password reset and password modification operations.
- Examined activity timestamps, categories, and execution statuses.
- Observed how Microsoft Entra ID records administrative changes for auditing and investigation.
- Developed familiarity with using directory audit logs to validate identity management operations.

### Audit Log Monitoring

Directory audit logs provide evidence of administrative actions affecting user accounts, groups, applications, and other identity resources.

These records support accountability, troubleshooting, and security investigations.

The password management events documented in Section 4 provided the primary audit evidence for this lab.

---

## Key Takeaways

- Developed practical experience navigating Microsoft Entra ID and exploring cloud identity administration.
- Created and verified a dedicated test user account for cybersecurity exercises.
- Successfully performed an administrative password reset to resolve an account access issue.
- Verified successful authentication using updated test account credentials.
- Examined Microsoft Entra audit logs to identify successful password management operations.
- Strengthened understanding of identity lifecycle management and authentication troubleshooting.
- Explored the importance of security groups, administrative roles, and least-privilege access principles.
- Established a foundation for additional hands-on exercises involving cloud authentication monitoring and identity security.

---

## Conclusion

The Microsoft Entra ID Exploration & Identity Management lab introduced foundational cloud identity administration and security monitoring concepts.

The completed exercises demonstrated user account provisioning, administrative password management, successful authentication, and directory audit log analysis.

The password reset troubleshooting process provided additional experience identifying and resolving account access issues while verifying the associated administrative activity.

Security group configuration, role-based access control exploration, and detailed sign-in log analysis remain available as additional exercises to complete and document.

These activities support continued development of practical cybersecurity skills in identity administration, cloud security, and security operations.

**Next Phase:** Azure Network Security Groups & Access Control.
