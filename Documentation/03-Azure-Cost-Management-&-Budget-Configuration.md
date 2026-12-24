# 03 - Azure Cost Management & Budget Configuration

## Project Overview

The third phase of the Microsoft Azure Security Labs project focuses on implementing cloud cost management and budget monitoring controls within an Azure subscription.

This lab involves configuring a subscription-level budget, establishing automated spending alert thresholds, verifying budget settings, and exploring Azure Cost Alerts.

Additionally, the lab examines an issue encountered with Azure Cost Analysis, providing practical experience troubleshooting cloud management services.

The purpose of this exercise is to develop an understanding of cloud financial governance, resource consumption monitoring, and administrative cost management practices before deploying additional Azure infrastructure.

## Learning Objectives

- Configure and manage subscription-level budgets using Microsoft Azure Cost Management.
- Establish monthly spending targets to support cloud financial governance.
- Implement automated budget alerts based on predefined spending thresholds.
- Configure email notifications for budget monitoring.
- Verify successful budget creation and alert configurations.
- Explore Azure Cost Alerts and their role in monitoring resource consumption.
- Identify and document Azure Cost Management availability issues.

---

## 1. Azure Budget Creation & Configuration

- Accessed the Microsoft Azure Portal and navigated to **Subscriptions → Cost Management → Budgets**.
- Initiated the creation of a subscription-level budget to monitor expenses associated with future cybersecurity labs.
- Configured the budget with the following settings:

| Configuration | Value |
|---|---|
| Subscription | Azure subscription 1 |
| Budget Name | Azure-Security-Lab-Budget |
| Budget Amount | $10.00 USD |
| Reset Period | Monthly |
| Creation Date | December 1, 2026 |
| Expiration Date | December 30, 2027 |
| Budget Scope | Subscription Level |

- Established a $10 monthly spending target to support responsible resource consumption.
- Configured the budget to reset monthly throughout its designated monitoring period.
- Reviewed the configuration before proceeding to the alert settings.
![Budget Configuration](../Screenshots/03-Azure-Budget-Configuration.png)
## 2. Azure Budget Alert Configuration

- Navigated to the **Set Alerts** section of the Azure budget configuration interface.
- Established three spending thresholds to provide notifications as resource consumption approaches the monthly budget.
- Configured the following alert conditions:

| Alert Type | Threshold | Spending Amount |
|---|---|---|
| Actual Cost | 50% | $5.00 |
| Actual Cost | 75% | $7.50 |
| Actual Cost | 90% | $9.00 |

- Selected **Actual Cost** as the monitoring condition for each alert.
- Configured an email recipient to receive automated budget notifications.
- Reviewed the alert settings to ensure that each threshold corresponded to the intended percentage of the monthly budget.
- Established a notification structure to support proactive monitoring of Azure spending.
![Budget Alerts Configuration](../Screenshots/03-Azure-Budget-Alerts.png)
## 3. Azure Budget Verification

- Completed the budget configuration and accessed the saved budget through **Cost Management → Budgets**.
- Verified that the budget was successfully created under the designated Azure subscription.
- Confirmed that the monthly budget amount was configured as **$10.00 USD**.
- Reviewed the budget summary to verify the monitoring period, reset frequency, and expiration date.
- Confirmed that all three spending alert conditions were retained after saving the configuration.
- Verified that an email notification recipient was associated with the budget.
- Observed an evaluated spending amount of **$0.00 USD** at the time of verification.

The saved budget displayed the following information:

| Setting | Verified Result |
|---|---|
| Budget Name | Azure-Security-Lab-Budget |
| Monthly Budget | $10.00 USD |
| Evaluated Spending | $0.00 USD |
| Reset Period | Monthly |
| Alert Thresholds | 50%, 75%, 90% |
| Email Notifications | Configured |
| Budget Status | Successfully Created |

The saved budget overview displayed the 75% alert amount as $8, while the original configuration displayed $7.50. The percentage remained configured at 75%.
![Budget Overview](../Screenshots/03-Azure-Budget-Overview.png)
## 4. Azure Cost Alert Monitoring

- Navigated to **Subscriptions → Cost Management → Cost Alerts**.
- Accessed the subscription-level Cost Alerts management interface.
- Reviewed the available monitoring options for cost-related notifications.
- Observed that the dashboard displayed **No Alerts to Display**.
- Confirmed that no triggered cost alerts were visible at the time of inspection.
- Examined how Azure Cost Alerts can support cloud administrators in identifying spending thresholds and monitoring resource consumption.

The absence of triggered alerts was consistent with the budget overview displaying $0.00 in evaluated spending.
![Budget Cost Alerts](../Screenshots/03-Azure-Cost-Alerts.png)
## Key Takeaways

- Gained hands-on experience configuring subscription-level budgets using Microsoft Azure Cost Management.
- Established a monthly spending target to support responsible cloud resource management.
- Implemented automated spending alert thresholds to monitor resource consumption.
- Configured email notifications to support proactive cost monitoring.
- Verified successful budget creation and reviewed the saved configuration.
- Developed familiarity with the Azure Cost Alerts interface and its role in cloud financial governance.
- Established foundational cost monitoring controls before deploying additional Azure cybersecurity infrastructure.

---

## Conclusion

The Azure Cost Management & Budget Configuration lab successfully established a subscription-level budget and automated spending notification settings.

Through budget creation, alert configuration, verification, and cost monitoring exploration, this exercise demonstrated foundational cloud governance and administrative management practices.

Although Azure Cost Analysis remained unavailable during the initial configuration, the primary budget management objectives were successfully completed.

The configured budget provides a monitoring framework for future Azure cybersecurity labs involving virtual machines, networking, identity management, and security services.

**Next Phase:** Microsoft Entra ID Exploration & Identity Management.
