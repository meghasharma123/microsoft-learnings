# Basics

![Azure services categories](images/azure_service_categories.png)

## Azure account scope level

![Azure account scope](images/azure_account.png)

Azure's core architectural components can be broken down into two main groupings: `the physical infrastructure and the management infrastructure.`

## Azure physical infrastructure

![Physical Infrastructure](images/physical_infrastructure.png)

![Availability Zone](images/availability_zone.png)

![Availability Zone Categories](images/availability_zone_cat.png)

Region pair for disaster recovery

Examples of region pairs in Azure are West US paired with East US and Southeast Asia paired with East Asia. Because the pair of regions is directly connected and far enough apart to be isolated from regional disasters, you can use them to provide reliable services and data redundancy.

![Region Pair](images/region_pairs.png)

In addition to regular regions, Azure also has `sovereign regions`. Sovereign regions are instances of Azure that are isolated from the main instance of Azure. You may need to use a sovereign region for compliance or legal purposes.

## Azure Management infrastructure

The management infrastructure includes Azure resources and resource groups, subscriptions, and accounts.

A `resource` is the basic building block of Azure. Anything you create, provision, or deploy is a resource. VMs, virtual networks, databases, and Azure AI services are all examples of resources.

![Resource group rule](images/resource_group_rule.png)

![Azure Subscription](images/azure_subscription.png)

`Resources go into resource groups, and resource groups go into subscriptions.`

Important facts about management groups:

A single directory supports up to 10,000 management groups.
Each management group and subscription can have only one parent.

![Management group hierarchy](images/management_group_hierarchy.png)

## Assessment

1. How many resource groups can a resource be in at the same time? One

2. What happens to the resources within a resource group when an action or setting at the Resource Group level is applied? The setting is applied to current and future resources.

3. 3. What Azure feature replicates resources across regions that are at least 300 miles away from each other? Region pairs

# Azure compute services

