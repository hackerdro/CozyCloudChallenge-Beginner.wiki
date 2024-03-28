# Cozy Cloud Challenge Day 3-4

For Day 3 and Day 4 of the Cozy Cloud Challenge, we will be learning about Azure Virtual Machines (VMs). We will be going over the types, pricing, and use cases for virtual machines. We will also go over the Regions and Availability zones that we can deploy virtual machines in.

<p align="center">
  <img src="https://github.com/hackerdro/CozyCloudChallenge-Beginner/assets/55811075/7a8bea99-3e33-4b60-a8a0-aceaa6d9ca22" />
</p>

&nbsp;

### What are Azure Virtual Machines?

Virtual machines are systems created using software to emulate the functionality of a physical computer. Azure virtual machines create this possibility of virtualization on the cloud without users having to buy or maintain the physical hardware that would normally come with it. Although that is the case, the user is still responsible for updating, configuring, patching, and installing software on the virtual machine as needed.

### What types of Virtual Machines are there?

Azure virtual machines have multiple factors that can distinguish one virtual machine to another. Here are some of the different qualities that may be present in an Azure Virtual Machine instance:

- Location where the VM is stored
    - Regions
    - Availability Zones
- Size of the VM
    - Processor cores
    - Amount of RAM on the system
- Operating System
    - Windows
    - Linux
- Related resources the VM needs to fulfill it's function
    - Storage Disks (HDD, SSD, etc.)
    - Networking (virtual network, Public IP / Private IP, port configuration)


### What are Regions and Availability Zones on Azure?

Regions in Azure are areas that contain at least one datacenter that can be used to host cloud environments. Regions are able to have multiple datacenters that are networked together as well. Azure allows users to select what region they would like their resource(s) to be deployed in. Azure has regions in all around the world to allow hosting within a reasonable vicinity of any location. 

Availability zones are physical datacenters that are within the same Azure region. This is only prevalent in regions that contain multiple datacenters and each availability zone contains at least one datacenter that is individually powered, cooled and networked away from the other availability zones. This is made so that if one zone in the region happens to go down, the other availability zones will still be working. This is a part of how Azure maintains it's high availability. They are mainly made for VMs, managed disks, load balancers, and SQL databases.


### How does pricing work on Azure?

Azure has flexible pricing structures that made to satisfy a wide range of customers based on their needs. The pricing on Azure may vary based on the services being used, the pricing models, usage, region, and service-level agreements. Prices also may change depending on the region the resource(s) are being deployed to due to network traffic, and other factors that make it more or less expensive to host / manage.

- **Pay-as-you-go** - The primary pricing model of azure where customers pay for the services the use on an hourly or minutely basis. This is mostly beneficial to customers that have fluctuating workloads and would rather avoid overpaying in the case they don't use all the data or storage that is being paid for
- **Subscription-based** - This pricing model provides a monthly cost for customers who prefer predicting the amount of services, data, and storage that will be used. There are also discounts for certain subscription scenarios
- **Service categories** \- Different pricing models with price ranges and conditions for Compute, Storage, Networking, and Database services.
- **Discounts** \- Azure offers discounts for certain scenarios such as Reserved Instances, Azure Hybrid Benefit, Azure Cost Management, and Budgets
- **Free Tier and Trials** - Azure offers a free trial period allows customers to explore and test Azure services whether it is for learning purposes or for testing. Verifiable students also get a free $100 credit to use on Azure services they would like to try