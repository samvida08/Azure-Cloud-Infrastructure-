# Azure Cloud Infrastructure, Governance and Cost Optimization

## Project Overview

This project demonstrates the design and configuration of cloud infrastructure using Microsoft Azure, focusing on infrastructure management, network security, identity and access management, governance, monitoring, and cost optimization.

The project follows practical cloud administration and infrastructure management practices using the Azure Portal.

## Project Objectives

- Deploy and manage Azure infrastructure resources.
- Configure virtual networking and network security.
- Implement identity management and Role-Based Access Control (RBAC).
- Apply Azure Policy for governance and compliance.
- Configure monitoring and metric-based alerts.
- Implement budget monitoring and cost optimization.

## Azure Services Used

| Category | Azure Services |
|---|---|
| Infrastructure | Resource Groups, Virtual Machines, Managed Disks |
| Networking | Virtual Network, Subnets, NSG, Load Balancer, Public IP |
| Identity | Microsoft Entra ID, RBAC |
| Governance | Azure Policy, Resource Tags |
| Monitoring | Azure Monitor, Metric Alerts, Action Groups |
| Cost Management | Azure Budgets, Azure Advisor |

## Infrastructure Configuration

### 1. Resource Management

- Created a dedicated Resource Group.
- Configured resource tags for project organization.
- Deployed an Ubuntu Linux Virtual Machine.

### 2. Networking and Security

- Created an Azure Virtual Network and subnet.
- Configured Network Security Group rules.
- Configured SSH access restrictions.
- Created and configured an Azure Load Balancer.
- Configured public IP resources.

### 3. Identity and Access Management

- Configured Microsoft Entra ID.
- Created a security group for project readers.
- Assigned the Reader role using Azure RBAC at Resource Group scope.

### 4. Governance and Compliance

- Implemented the Inherit a Tag from the Resource Group Azure Policy.
- Created a policy assignment.
- Performed policy compliance evaluation and remediation.
- Achieved 100% compliance (11 out of 11 resources) for the project Resource Group policy assignment.

### 5. Monitoring and Alerts

- Configured Azure Monitor.
- Created a CPU metric alert for the Linux Virtual Machine.
- Configured the alert condition to trigger when CPU utilization exceeds 80%.
- Configured an Action Group for alert notifications.

### 6. Cost Optimization

- Created a monthly Azure budget of ₹3,000.
- Reviewed subscription spending through Cost Management.
- Reviewed Azure Advisor cost recommendations.

## Compliance and Monitoring Results

- Resource Group policy compliance: 100% (11/11 resources).
- CPU metric alert: Enabled.
- Budget: Configured with a ₹3,000 monthly limit.
- Azure Advisor: Cost recommendations reviewed.

## Project Architecture

```text
Resource Group
      |
      v
Virtual Network and Subnet
      |
      v
Network Security Group
      |
      v
Linux Virtual Machine
      |
      v
Azure Load Balancer

Governance: Azure Policy and RBAC
Monitoring: Azure Monitor and Action Groups
Cost Management: Azure Budgets and Advisor
```

## Screenshots

Screenshots of the Azure infrastructure, networking, governance, monitoring, and cost management configurations will be added in the `screenshots/` directory.

## Key Learnings

- Azure infrastructure deployment and management.
- Virtual networking and network security configuration.
- Linux Virtual Machine administration.
- Microsoft Entra ID and Azure RBAC.
- Azure Policy assignment and compliance evaluation.
- Azure Monitor and metric alert configuration.
- Cloud cost monitoring and optimization.

## Tools and Technologies

- Microsoft Azure
- Azure Portal
- Microsoft Entra ID
- Azure CLI
- Linux (Ubuntu)
- GitHub

## Project Status

Infrastructure deployment and major configuration tasks completed. Documentation and screenshots are being finalized.

## Author

Samvida S

Cloud Infrastructure | Azure | AWS | Linux | DevOps
