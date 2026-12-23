# 02 - Azure Subscription & Resource Group Configuration

## Project Overview

The second phase of the Microsoft Azure Security Labs project focuses on configuring and managing Azure Resource Groups to establish an organized cloud infrastructure environment.

This lab involves creating a resource group, verifying its configuration, implementing resource classification through Azure tags, and examining administrative activity using Azure Activity Logs.

The purpose of this exercise is to develop practical experience with Azure resource management, cloud governance, and administrative activity monitoring while establishing a foundation for future cybersecurity labs.

## Learning Objectives

- Create and configure an Azure Resource Group within an active subscription.
- Understand the purpose of resource groups in organizing cloud infrastructure.
- Verify resource group deployment and configuration settings.
- Implement resource tags to support cloud governance and resource classification.
- Explore Azure role-based access control (RBAC) and administrative permissions.
- Analyze Azure Activity Logs to identify and verify resource management operations.
- Develop practical experience documenting cloud infrastructure configurations.

---

## 1. Resource Group Creation & Configuration

- Accessed the Microsoft Azure Portal and navigated to the **Resource Groups** management interface.
- Initiated the creation of a new resource group within the existing Azure subscription.
- Configured the resource group using the following settings:

| Configuration | Value |
|---|---|
| Subscription | Azure subscription 1 |
| Resource Group Name | RG-Security-Lab |
| Region | East US |
| Resource Type | Azure Resource Group |

- Reviewed the configuration settings before creating the resource group.
- Created the resource group to provide a centralized location for organizing future Azure cybersecurity lab resources.
![Resource Group Configuration](../Screenshots/02-Azure-Resource-Group-Configuration.png)
## 2. Resource Group Deployment Verification

- Navigated to the **Resource Groups** management interface following resource group creation.
- Located and accessed the newly created `RG-Security-Lab` resource group.
- Reviewed the resource group overview to verify the configured subscription and deployment region.
- Confirmed that the resource group was accessible through the Azure Portal.
- Examined the resource management interface in preparation for future virtual machine, networking, and security resource deployments.
![Resource Group Overview](../Screenshots/02-Azure-Resource-Group-Overview.png)
## 3. Resource Group Administration & Tags

- Accessed the **Tags** configuration section within the resource group.
- Implemented resource tags to establish a consistent classification structure for the Azure lab environment.
- Configured the following tags:

| Tag Name | Tag Value |
|---|---|
| Environment | Lab |
| Project | Azure-Security-Labs |
| Purpose | Cybersecurity-Training |

- Verified that the configured tags were associated with the resource group.
- Examined how resource tagging supports infrastructure organization, administrative management, and cloud governance.
- Established a standardized tagging structure that can be applied to future Azure resources.
![Resource Group Tags](../Screenshots/02-Azure-Resource-Group-Tags.png)
## 4. Azure Activity Log Analysis

- Navigated to the **Activity Log** within the `RG-Security-Lab` resource group.
- Reviewed administrative events associated with resource group management.
- Identified successful **Update resource group** and **Write tags** operations.
- Examined available event information, including operation names, timestamps, execution status, and initiating identity.
- Verified that Azure recorded the administrative changes performed during the configuration process.
- Developed familiarity with Azure Activity Logs and their role in supporting cloud security monitoring, auditing, and administrative accountability.
![Resource Group Log Analysis](../Screenshots/02-Azure-Resource-Group-Activity-Log.png)
## Key Takeaways

- Gained hands-on experience creating and configuring an Azure Resource Group within an active cloud subscription.
- Developed an understanding of how Azure Resource Groups provide centralized organization and management of cloud infrastructure.
- Implemented resource tagging to improve resource classification and support cloud governance practices.
- Explored Azure administrative interfaces and resource management capabilities.
- Analyzed Azure Activity Logs to identify successful administrative operations and understand their importance in security auditing.
- Established an organized cloud infrastructure environment to support future cybersecurity labs involving networking, identity management, and security monitoring.

---

## Conclusion

The Azure Resource Group Configuration lab successfully established a foundational resource management environment within Microsoft Azure.

Through resource group creation, configuration verification, resource tagging, and administrative activity log analysis, this exercise demonstrated essential cloud administration and governance concepts.

The configured resource group will serve as an organizational foundation for future Azure cybersecurity projects.

**Next Phase:** Azure Cost Management & Budget Configuration.
