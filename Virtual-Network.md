# **VNET Planning**

1. **Naming**:
   - Use a consistent naming convention to identify resources easily.
   - Include key details like resource type, environment (e.g., dev, prod), and region (e.g., `vnet-prod-eastus`).
   - Avoid special characters and keep names concise.

2. **Region**:
   - Deploy VNets in regions close to the users or workloads to minimize latency.
   - Consider compliance, data residency, and disaster recovery requirements when selecting regions.

3. **Address Space**:
   - Define a non-overlapping private IP address range using CIDR (e.g., `10.0.0.0/16`).
   - Plan for future scalability by reserving additional address space.

4. **Subnet**:
   - Divide the VNet into subnets to segment workloads (e.g., `10.0.1.0/24` for web, `10.0.2.0/24` for databases).
   - Assign Network Security Groups (NSGs) to subnets for traffic control.

5. **Traffic Filtering**:
   - Use NSGs to allow or deny traffic based on IP, port, and protocol.
   - Implement Application Security Groups (ASGs) for dynamic grouping of resources.

6. **Traffic Routing**:
   - Use system routes for default traffic routing within the VNet.
   - Add custom routes for specific traffic flows, such as directing traffic through a firewall.

7. **Name Resolution**:
   - Use Azure-provided DNS for basic name resolution within the VNet.
   - For advanced scenarios, configure Azure Private DNS zones or custom DNS servers.

8. **Peering**:
   - Connect VNets using VNet Peering for low-latency, high-bandwidth communication.
   - Use global VNet Peering for VNets in different regions.

9. **VPN Gateway**:
   - Deploy a VPN Gateway for secure connectivity between on-premises networks and Azure.
   - Use it for site-to-site, point-to-site, or VNet-to-VNet connections.

10. **Permissions**:
    - Assign RBAC (Role-Based Access Control) roles to manage access to VNets.
    - Use least privilege principles to restrict access to only what is necessary.


### What is Virtual Network

An Azure Virtual Network (VNet) is a fundamental building block for your private network in Azure. It enables secure communication between Azure resources, the internet, and on-premises networks.

![image](https://github.com/user-attachments/assets/a4bca041-a5fe-491d-a08f-aa8781e36fc1)


## How to communicate within Azure Resources

We can communicate with Azure resources by:

1. Azure Virtual Networks

2. VNet Peering

3. Azure Network service endpoints

## How to communicate with On-Premises

We can communicate with On-premises:

1. Points-to-Site VPN

2. Site-to-Site VPN

3. Azure Express Route

## Vnet Peering

![image](https://github.com/user-attachments/assets/2506cbd8-3340-45d0-9c42-4b8384a18bef)

Global Peering: Connecting with the resources from one region to other.

Regional peering: Connecting with the resources within the same region.

## Create Vnets in Azure

Step 1: Select resource group, Subscription, Give VNET name and Region

![image](https://github.com/user-attachments/assets/3b7d9e69-6b02-43f9-a6cb-d951fccd8ba6)

Step 2: Specify IP address, Subnet and CIDR blocks

![image](https://github.com/user-attachments/assets/36e39078-4b17-47e0-8922-9465eff64233)

Step 3: Specift tags

![image](https://github.com/user-attachments/assets/6b3c2dd6-4be6-4847-b2ba-d99a8858cd67)


Step 4: Review + Create


# Connecting VMs on Vnets between 2 regions

1. Step 1: Create VM

![image](https://github.com/user-attachments/assets/08d94600-36c0-40b8-be38-cfdab96e9796)

![image](https://github.com/user-attachments/assets/f3fe8e63-c30d-4f61-b1fc-4b982e4ed90e)

![image](https://github.com/user-attachments/assets/b79fe76e-f1e4-4931-a6cf-33a502a88c6d)

![image](https://github.com/user-attachments/assets/2e1016bb-56a7-4b9d-828f-24e5eb28e633)


2. Review + Create then Deploy

![image](https://github.com/user-attachments/assets/d675916b-aa68-4be4-835c-548a420c5c40)

# VNET PEERING (Demo)

Once the VMS are created check if the VMS are able to respond to each other

1. Login to RDP using public IP

2. Start+R -> mstsc -> VM name -> VM not found

![image](https://github.com/user-attachments/assets/8206c87c-0bf0-4ffc-bd81-1f9cd3091e33)

3. We need to configure peering

* Go to Virtual Networks -> Open {VNET} -> Settings -> Peering -> Add Peering

![image](https://github.com/user-attachments/assets/02b266c6-5f9c-4e94-8b90-766a936b2be8)

* VNET Peering is created

![image](https://github.com/user-attachments/assets/271542c2-8e3c-4151-852f-2113d413573a)

* Now login to VM1 and put VM2 private IP

![image](https://github.com/user-attachments/assets/ddadb6be-4ca0-4824-b06a-93b20df20e2f)

* VNET Peering is done!! YAY

# ExpressRoute

Azure ExpressRoute is a service that enables private, dedicated connections between on-premises networks and Microsoft cloud services, bypassing the public internet. This enhances security, reliability, and performance for enterprise workloads. 
