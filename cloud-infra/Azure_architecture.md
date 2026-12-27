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

In addition to regular regions, Azure also has `sovereign regions` . Sovereign regions are instances of Azure that are isolated from the main instance of Azure. You may need to use a sovereign region for compliance or legal purposes.

## Azure Management infrastructure

The management infrastructure includes Azure resources and resource groups, subscriptions, and accounts.

A `resource` is the basic building block of Azure. Anything you create, provision, or deploy is a resource. VMs, virtual networks, databases, and Azure AI services are all examples of resources.

![Resource group rule](images/resource_group_rule.png)

![Azure Subscription](images/azure_subscription.png)

 `Resources go into resource groups, and resource groups go into subscriptions.`

Important facts about management groups:

A single directory supports up to 10, 000 management groups.
Each management group and subscription can have only one parent.

![Management group hierarchy](images/management_group_hierarchy.png)

## Assessment

1. How many resource groups can a resource be in at the same time? One

2. What happens to the resources within a resource group when an action or setting at the Resource Group level is applied? The setting is applied to current and future resources.

3. 3. What Azure feature replicates resources across regions that are at least 300 miles away from each other? Region pairs
# Azure compute services

## Azure virtual machines

With Azure Virtual Machines (VMs), you can run virtualized servers in Azure as infrastructure as a service (IaaS).

### Examples of when to use VMs

* Testing and development
* cloud application hosting
* datacenter extension
* disaster recovery
* lift and shift migration

### VM resources and sizing

When you provision a VM, you choose resources such as:

Size (purpose, number of processor cores, and amount of RAM)
Storage disks (hard disk drives, solid state drives, etc.)
Networking (virtual network, public IP address, and port configuration)

Family |	Typical focus |	Example use
------|---------------------|-----------
B-series |	Burstable, cost-efficient |	Dev/test workloads with occasional CPU spikes
D-series |	General purpose |	Web servers, small-to-medium app servers
E-series |	Memory optimized |	In-memory databases, analytics workloads
F-series |	Compute optimized |	CPU-intensive application tiers
M-series |	Large memory footprint |	Large enterprise databases
L-series |	Storage optimize |d	High-throughput storage and data processing
N-series |	GPU enabled |	AI training/inference and graphics workloads

Each VM also has options that you can customize based on your needs. You can adjust the number of virtual CPUs (vCPUs), the amount of RAM, and the storage disk configuration.

Some of the adjustments you can make are:

vCPU count: affects compute capacity for concurrent and CPU-bound workloads.
RAM: affects how much working data the VM can keep in memory.
Disk configuration: affects storage capacity, IOPS, and throughput.
Network throughput: affects data transfer performance in and out of the VM.
Premium SSD support: indicates whether the size supports premium managed disks.
Hardware generation: indicates platform generation and can affect baseline performance

![VM name read](images/vm_name_read.png)

* D: the VM family (general purpose in this case)
* 2: the number of vCPUs in this size
* s: supports Premium SSD storage
* v5: hardware generation for that family

## Azure virtual desktop

Use Azure Virtual Desktop when a team needs centralized desktop and app access across distributed users, contractors, or hybrid workers. For example, a support team can use standardized cloud-hosted desktops so each shift has the same tools, access policies, and security controls.

If you need a full desktop experience for many users with centralized management, Azure Virtual Desktop is often easier to operate than building separate VM-based desktop environments for each user group.

Key points
* It centralizes desktop and app delivery in Azure and integrates with Microsoft Entra ID for identity and access controls.
* It helps reduce data exposure on local devices because apps and data can remain in Azure-hosted sessions.
* It supports single-session and multi-session Windows experiences, depending on user and workload needs.

## Azure Containers

Containers are a virtualization environment. Much like running multiple virtual machines on a single physical host, you can run multiple containers on a single physical or virtual host.

### Azure Container Instances

Azure Container Instances offer the fastest and simplest way to run a container in Azure, without managing any virtual machines or adopting extra services. Azure Container Instances are a platform as a service (PaaS) offering. You upload your containers and the service runs them for you.

### Azure Container Apps

Azure Container Apps are similar in many ways to a container instance. Container Apps also include built-in load balancing and scaling, so your design can adapt to changing demand.

### Azure Kubernetes Service

Azure Kubernetes Service (AKS) is a container orchestration service. An orchestration service manages the lifecycle of containers. When you're deploying a fleet of containers, AKS can make fleet management simpler and more efficient.

#### Use containers in your solutions

Containers are often used to create solutions that use a microservice architecture. In this architecture, you break solutions into smaller, independent pieces. For example, you might split a website into a container hosting your front end, another hosting your back end, and a third for storage. This split lets you maintain, scale, or update each part of your app independently.

Imagine your website back end reaches capacity, but the front end and storage aren't stressed. With containers, you can scale the back end separately to improve performance. You can also change the storage service or modify the front end without affecting the other components.

## Azure functions

Azure Functions runs your code when it's triggered and automatically deallocates resources when the function finishes. In this model, Azure charges you only for the CPU time used while your function runs.

Using Azure Functions is ideal when you're only concerned about the code running your service and not about the underlying platform or infrastructure. Functions are commonly used when you need to perform work in response to an event (often via a REST request), timer, or message from another Azure service, and when that work can be completed quickly, within seconds or less.

Functions can be either `stateless or stateful` . When they're stateless (the default), they behave as if they restart every time they respond to an event. When they're stateful (called Durable Functions), the runtime passes a context through the function to track prior activity.

Functions are a key component of serverless computing. They're also a general compute platform for running any type of code. If the needs of your app change, you can deploy the project in an environment that isn't serverless. This flexibility lets you manage scaling, run on virtual networks, and even completely isolate the functions.

## AI, machine learning, and IoT/Edge services in Azure

Azure AI services provides prebuilt capabilities for common AI scenarios, such as language, speech, vision, and document processing. These services are useful when you want to add intelligent features through APIs instead of training your own model first.

Azure OpenAI Service is another AI option in Azure that supports generative AI scenarios, such as chat and content generation, with built-in security and governance controls.

![Azure Scenario](images/azure_scenario.png)

* Use Azure AI services when you need prebuilt AI features exposed through APIs.
* Use Azure Machine Learning when you need custom model development and management.
* Use Azure IoT services when your solution centers on connected devices and telemetry.

## Azure app service

App Service lets you build and host web apps, background jobs, mobile back-ends, and RESTful APIs in the programming language of your choice without managing infrastructure. It offers automatic scaling and high availability. App Service supports Windows and Linux and supports automated deployments from GitHub, Azure DevOps, or any Git repo for continuous deployment.

With App Service, you can host most common app styles:

* Web apps
* API apps
* WebJobs
* Mobile apps

App Service handles most of the infrastructure decisions you deal with in hosting web-accessible apps:

* Deployment and management are integrated into the platform.
* Endpoints can be secured.
* Sites can be scaled quickly to handle high traffic loads.
* The built-in load balancing and traffic manager provide high availability.

### Web apps

App Service includes full support for hosting web apps by using ASP. NET, ASP. NET Core, Java, Ruby, Node.js, PHP, or Python. You can choose either Windows or Linux as the host operating system.

### API apps

Much like hosting a website, you can build REST-based web APIs by using your choice of language and framework. App Service provides full Swagger support and the ability to package and publish your API in Azure Marketplace. The published APIs can be consumed from any HTTP- or HTTPS-based client.

### WebJobs

You can use the WebJobs feature to run a program (.exe, Java, PHP, Python, or Node.js) or script (.cmd, .bat, PowerShell, or Bash) in the same context as a web app, API app, or mobile app. They can be scheduled or run by a trigger. WebJobs are often used to run background tasks as part of your application logic.

### Mobile apps

Use the Mobile Apps feature of App Service to quickly build a back end for iOS and Android apps. With just a few actions in the Azure portal, you can:

* Store mobile app data in a cloud-based SQL database.
* Authenticate customers against common social providers, such as MSA, Google, X, and Facebook.
* Send push notifications.
* Execute custom back-end logic in C# or Node.js.

On the mobile app side, there's SDK support for native iOS and Android, Xamarin, and React Native apps.

## Assessment

1. Which Azure Virtual Machine feature staggers updates across VMs based on their update domain and fault domain? Availability sets

2. Which Azure compute option is event-driven and serverless, so you can run code without managing virtual machines? Azure Functions

3. Which Azure service lets organizations host web apps and APIs without managing the underlying infrastructure? Azure App Service

4. Which Azure service category provides prebuilt APIs for capabilities like vision, speech, and language without training your own model from scratch? Azure AI services
# Azure storage services

## Azure storage account

![Azure storage account](images/azure_storage_account.png)

When you create your storage account, you’ll start by picking the storage account type. 

* Locally redundant storage (LRS)
* Geo-redundant storage (GRS)
* Read-access geo-redundant storage (RA-GRS)
* Zone-redundant storage (ZRS)
* Geo-zone-redundant storage (GZRS)
* Read-access geo-zone-redundant storage (RA-GZRS)

Type |	Supported services	| Redundancy Options	| Usage
----|---------------|---------------|---------------
Standard general-purpose v2	| Blob Storage (including Data Lake Storage), Queue Storage, Table Storage, and Azure Files |	LRS, GRS, RA-GRS, ZRS, GZRS, RA-GZRS |	Standard storage account type for blobs, file shares, queues, and tables. Recommended for most scenarios using Azure Storage. If you want support for network file system (NFS) in Azure Files, use the premium file shares account type.
Premium block blobs |	Blob Storage (including Data Lake Storage) |	LRS, ZRS |	Premium storage account type for block blobs and append blobs. Recommended for scenarios with high transaction rates or that use smaller objects or require consistently low storage latency.
Premium file shares	| Azure Files |	LRS, ZRS |	Premium storage account type for file shares only. Recommended for high-scale or high-performance applications. Use this account type if you want a storage account that supports both Server Message Block (SMB) and NFS file shares.
Premium page blobs | 	Page blobs only |	LRS |	Premium storage account type for page blobs only.

![Storage endpoint](images/storage_endpoints.png)

## Azure storage redundancy

### Redundancy in the primary region

![Locally redundant storage](images/lrs.png)

For Availability Zone-enabled Regions, zone-redundant storage (ZRS) replicates your Azure Storage data synchronously across three Azure availability zones in the primary region.

![Zone redundant storage](images/zrs.png)

### Redundancy in a secondary region

Because data is replicated to the secondary region asynchronously, a failure that affects the primary region may result in data loss if the primary region can't be recovered. The interval between the most recent writes to the primary region and the last write to the secondary region is known as the recovery point objective (RPO). The RPO indicates the point in time to which data can be recovered. Azure Storage typically has an RPO of less than 15 minutes, although there's currently no SLA on how long it takes to replicate data to the secondary region.

![Geo redundant storage](images/grs.png)

GZRS combines zone-level resilience in the primary region with geo-replication to a secondary region. Data is copied across three availability zones in the primary region and replicated to the paired secondary region using LRS. Microsoft recommends GZRS for workloads that need maximum consistency, availability, and disaster recovery resilience.

![Geo zone redundant storage](images/gzrs.png)

## Azure storage services

![Azure storage services](images/azure_storage_services.png)

Blob storage is ideal for:

Serving images or documents directly to a browser.
Storing files for distributed access.
Streaming video and audio.
Storing data for backup and restore, disaster recovery, and archiving.
Storing data for analysis by an on-premises or Azure-hosted service.

![Blob Access Tiers](images/blob_access_tiers.png)

`Azure Files` offers fully managed file shares in the cloud that are accessible via the industry standard Server Message Block (SMB) or Network File System (NFS) protocols. Azure file shares can be mounted concurrently by cloud or on-premises deployments.

`Azure Queue` storage stores large numbers of messages for asynchronous processing. Queues are accessed by authenticated HTTP/HTTPS calls, can hold millions of messages, and support messages up to 64 KB. Queue storage is commonly paired with Azure Functions so messages trigger background actions.

`Azure Disk` storage (managed disks) provides block-level volumes for Azure VMs. They are virtualized and managed by Azure for improved resiliency and simpler operations.

`Azure Table` storage is a NoSQL store for large amounts of structured, non-relational data, accessible through authenticated calls from cloud and hybrid environments.

## Azure data migration options

![Azure Data Migration Option](images/azure_data_migration.png)

## Azure file movement options

![Azure file movement tools](images/file_movement_tools.png)

Synchronizing blobs or files with AzCopy is one-direction synchronization. When you synchronize, you designate the source and destination, and AzCopy will copy files or blobs in that direction. It doesn't synchronize bi-directionally based on timestamps or other metadata.

With Azure File Sync, you can:

- Use any protocol that's available on Windows Server to access your data locally, including SMB, NFS, and FTPS.
- Have as many caches as you need across the world.
- Replace a failed local server by installing Azure File Sync on a new server in the same datacenter.
- Configure cloud tiering so the most frequently accessed files are replicated locally, while infrequently accessed files are kept in the cloud until requested.

## Assessment

1. Which tool automatically keeps files between an on-premises Windows server and an Azure cloud environment updated? Azure File Sync

2. Which storage redundancy option provides the highest degree of durability, with 16 nines of durability? Geo-zone-redundant-storage

3. Which Azure Storage service supports big data analytics, as well as handling text and binary data types? Azure Blob
# Azure identity, access, and security

