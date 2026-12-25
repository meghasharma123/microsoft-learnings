# Basics

Azure can be used in multiple ways like below.

![Azure Services](images/azure_services.png)

AZ-900 Domain Area | Weight
-----------------|--------------
Describe cloud concepts | 25-30%
Describe Azure architecture and services | 35-40%
Describe Azure management and governance | 30-35%

## Cloud Computing

Cloud computing is the on-demand delivery of IT resources—servers, storage, databases, networking, software, and AI tools—over the internet.

### Shared responsibility model

![Shared Responsibility](./images/shared_res.png)

### Cloud models

![Cloud deployment models](images/cloud_model.png)

- `Azure Arc` is a set of technologies that helps manage your cloud environment.
- What if you're already established with VMware in a private cloud environment but want to migrate to a public or hybrid cloud? `Azure VMware` Solution lets you run your VMware workloads in Azure with seamless integration and scalability.

### Consumption based model

- `CapEx` (capital expenditure) refers to up-front spending on physical infrastructure like servers, network hardware, and datacenter space.
- `OpEx` (operational expenditure) refers to ongoing spending on services over time. Because you pay for cloud services as you consume them, cloud computing is classified as an operational expense.

![Capacity Planning](images/capacity_plan.png)

## Assessment

1. What is cloud computing? Delivery of computing services over the internet.
2. Which cloud model uses some datacenters focused on providing cloud services to anyone that wants them, and some data centers that are focused on a single customer? Hybrid Cloud
3. According to the shared responsibility model, which cloud service type places the most responsibility on the customer? IaaS(infrastructure as a service)

# Benefits of using cloud services

## High availibility and scalability

![High Availability](images/high_availability.png)

Service-level agreements (SLAs).

![Scalability](images/scalability.png)

## Reliability and predictability

![Reliability](images/reliability.png)

![Predictability](images/predictability.png)

## Security and governance

![Security and governance](images/security_governance.png)

Distributed denial of service (DDoS).

## Manageability

![Management of the cloud](images/manage_of_cloud.png)

![Management in the cloud](images/manage_in_cloud.png)

## Sustainability

![Right-size, automate, optimize, monitor](images/sustainability.png)

## Assessment

1. Which type of scaling involves adding or removing resources (such as virtual machines or containers) to meet demand? Horizontal Scaling

2. What is characterized as the ability of a system to recover from failures and continue to function? Reliability

3. Which cloud practice most directly supports sustainability by reducing unnecessary resource use? Automatically scaling down resources when demand drops

# Cloud service types

## Infrastructure as a Service

In IaaS, the cloud provider is responsible for the physical infrastructure and internet connectivity. You manage most of the workload stack, including operating systems, patching, configuration, and many security controls. This model gives you maximum flexibility and the largest operational responsibility.

![IaaS](images/iaas.png)

## Platform as a Service

In PaaS, the cloud provider manages the physical infrastructure and platform components such as operating systems, middleware, and managed runtimes. You focus on your application code, data, and access controls. Depending on service configuration, some networking and application security settings are shared.

![PaaS](images/paas.png)

## Software as a Service

In SaaS, the cloud provider manages almost all of the application stack, including infrastructure, platform, and application maintenance. You primarily manage your data, identity and access settings, and device access posture. SaaS has the lowest operational overhead for customers.

![SaaS](images/saas.png)

## Assessment

1. Which cloud service type is most suited to a lift and shift migration from an on-premises datacenter to a cloud deployment? IaaS
2. What type of cloud service type would a Finance and Expense tracking solution typically be in? SaaS