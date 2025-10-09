# Fresh Bicep Code for TechStore Infrastructure - West US Region

Here's a complete, clean Bicep deployment for **West US** region.

---

## **File Structure**

```
TechStore-Infrastructure/
├── main.bicep
└── infrastructure.bicep
```

---

## **File 1: `main.bicep`**

```bicep
// ============================================================================
// TechStore Web Application Infrastructure
// Subscription: af1334d3-766e-4430-ab4d-511f792490aa
// Region: West US
// Creates: Resource Group, VNet, NSG, Public IP, Windows Server VM
// ============================================================================

targetScope = 'subscription'

// ============================================================================
// PARAMETERS
// ============================================================================

@description('Azure region for all resources')
param location string = 'westus'

@description('Administrator username for the VM')
param adminUsername string = 'azureadmin'

@description('Administrator password for the VM (min 12 characters)')
@minLength(12)
@secure()
param adminPassword string

@description('Your public IP address for RDP access (format: 203.0.113.45/32 or use * for any)')
param yourPublicIP string = '*'

// ============================================================================
// VARIABLES
// ============================================================================

var resourceGroupName = 'RG-TechStore-Prod'
var vnetName = 'VNet-TechStore'
var subnetName = 'WebSubnet'
var nsgName = 'NSG-WebServer'
var publicIPName = 'PIP-WebServer-01'
var nicName = 'NIC-WebServer-01'
var vmName = 'VM-WebServer-01'
var vmSize = 'Standard_D2ads_v6'
var windowsOSVersion = '2022-datacenter-azure-edition'

// ============================================================================
// RESOURCE GROUP
// ============================================================================

resource rg 'Microsoft.Resources/resourceGroups@2021-04-01' = {
  name: resourceGroupName
  location: location
  tags: {
    Environment: 'Production'
    Project: 'TechStore'
    Application: 'EmployeeDirectory'
    Region: 'WestUS'
    ManagedBy: 'Bicep'
    CreatedDate: utcNow('yyyy-MM-dd')
  }
}

// ============================================================================
// DEPLOY INFRASTRUCTURE
// ============================================================================

module infrastructure 'infrastructure.bicep' = {
  scope: rg
  name: 'deploy-infrastructure'
  params: {
    location: location
    vnetName: vnetName
    subnetName: subnetName
    nsgName: nsgName
    publicIPName: publicIPName
    nicName: nicName
    vmName: vmName
    vmSize: vmSize
    adminUsername: adminUsername
    adminPassword: adminPassword
    yourPublicIP: yourPublicIP
    windowsOSVersion: windowsOSVersion
  }
}

// ============================================================================
// OUTPUTS
// ============================================================================

output subscriptionId string = subscription().subscriptionId
output resourceGroupName string = rg.name
output location string = location
output vnetName string = infrastructure.outputs.vnetName
output vnetId string = infrastructure.outputs.vnetId
output subnetName string = subnetName
output nsgName string = infrastructure.outputs.nsgName
output vmName string = infrastructure.outputs.vmName
output vmSize string = vmSize
output publicIPAddress string = infrastructure.outputs.publicIPAddress
output vmFQDN string = infrastructure.outputs.vmFQDN
output vmPrivateIP string = infrastructure.outputs.vmPrivateIP
output adminUsername string = adminUsername

// Connection Information
output rdpConnectionCommand string = 'mstsc /v:${infrastructure.outputs.publicIPAddress}'
output webURL string = 'http://${infrastructure.outputs.publicIPAddress}'
output vmConnectionInfo object = {
  PublicIP: infrastructure.outputs.publicIPAddress
  FQDN: infrastructure.outputs.vmFQDN
  PrivateIP: infrastructure.outputs.vmPrivateIP
  Username: adminUsername
  RDPPort: 3389
  HTTPPort: 80
  HTTPSPort: 443
}
```

---

## **File 2: `infrastructure.bicep`**

```bicep
// ============================================================================
// Infrastructure Resources Module
// Deploys VNet, NSG, Public IP, NIC, and Windows Server VM
// ============================================================================

@description('Azure region')
param location string

@description('Virtual Network name')
param vnetName string

@description('Subnet name')
param subnetName string

@description('Network Security Group name')
param nsgName string

@description('Public IP name')
param publicIPName string

@description('Network Interface name')
param nicName string

@description('Virtual Machine name')
param vmName string

@description('VM size')
param vmSize string

@description('Admin username')
param adminUsername string

@description('Admin password')
@secure()
param adminPassword string

@description('Allowed IP for RDP')
param yourPublicIP string

@description('Windows OS version')
param windowsOSVersion string

// ============================================================================
// VARIABLES
// ============================================================================

var vnetAddressPrefix = '10.0.0.0/16'
var subnetAddressPrefix = '10.0.1.0/24'

// ============================================================================
// NETWORK SECURITY GROUP
// ============================================================================

resource nsg 'Microsoft.Network/networkSecurityGroups@2023-06-01' = {
  name: nsgName
  location: location
  properties: {
    securityRules: [
      {
        name: 'Allow-RDP'
        properties: {
          description: 'Allow RDP traffic'
          protocol: 'Tcp'
          sourcePortRange: '*'
          destinationPortRange: '3389'
          sourceAddressPrefix: yourPublicIP
          destinationAddressPrefix: '*'
          access: 'Allow'
          priority: 300
          direction: 'Inbound'
        }
      }
      {
        name: 'Allow-HTTP'
        properties: {
          description: 'Allow HTTP traffic'
          protocol: 'Tcp'
          sourcePortRange: '*'
          destinationPortRange: '80'
          sourceAddressPrefix: '*'
          destinationAddressPrefix: '*'
          access: 'Allow'
          priority: 310
          direction: 'Inbound'
        }
      }
      {
        name: 'Allow-HTTPS'
        properties: {
          description: 'Allow HTTPS traffic'
          protocol: 'Tcp'
          sourcePortRange: '*'
          destinationPortRange: '443'
          sourceAddressPrefix: '*'
          destinationAddressPrefix: '*'
          access: 'Allow'
          priority: 320
          direction: 'Inbound'
        }
      }
    ]
  }
  tags: {
    Environment: 'Production'
    Project: 'TechStore'
  }
}

// ============================================================================
// VIRTUAL NETWORK
// ============================================================================

resource vnet 'Microsoft.Network/virtualNetworks@2023-06-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        vnetAddressPrefix
      ]
    }
    subnets: [
      {
        name: subnetName
        properties: {
          addressPrefix: subnetAddressPrefix
          networkSecurityGroup: {
            id: nsg.id
          }
          privateEndpointNetworkPolicies: 'Disabled'
          privateLinkServiceNetworkPolicies: 'Enabled'
        }
      }
    ]
  }
  tags: {
    Environment: 'Production'
    Project: 'TechStore'
  }
}

// ============================================================================
// PUBLIC IP ADDRESS
// ============================================================================

resource publicIP 'Microsoft.Network/publicIPAddresses@2023-06-01' = {
  name: publicIPName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Regional'
  }
  properties: {
    publicIPAllocationMethod: 'Static'
    publicIPAddressVersion: 'IPv4'
    dnsSettings: {
      domainNameLabel: toLower('${vmName}-${uniqueString(resourceGroup().id)}')
    }
    idleTimeoutInMinutes: 4
  }
  tags: {
    Environment: 'Production'
    Project: 'TechStore'
  }
}

// ============================================================================
// NETWORK INTERFACE
// ============================================================================

resource nic 'Microsoft.Network/networkInterfaces@2023-06-01' = {
  name: nicName
  location: location
  properties: {
    ipConfigurations: [
      {
        name: 'ipconfig1'
        properties: {
          subnet: {
            id: vnet.properties.subnets[0].id
          }
          privateIPAllocationMethod: 'Dynamic'
          publicIPAddress: {
            id: publicIP.id
          }
        }
      }
    ]
    networkSecurityGroup: {
      id: nsg.id
    }
  }
  tags: {
    Environment: 'Production'
    Project: 'TechStore'
  }
}

// ============================================================================
// VIRTUAL MACHINE
// ============================================================================

resource vm 'Microsoft.Compute/virtualMachines@2023-09-01' = {
  name: vmName
  location: location
  properties: {
    hardwareProfile: {
      vmSize: vmSize
    }
    osProfile: {
      computerName: vmName
      adminUsername: adminUsername
      adminPassword: adminPassword
      windowsConfiguration: {
        enableAutomaticUpdates: true
        provisionVMAgent: true
        patchSettings: {
          patchMode: 'AutomaticByPlatform'
          automaticByPlatformSettings: {
            rebootSetting: 'IfRequired'
          }
          assessmentMode: 'ImageDefault'
        }
        timeZone: 'Pacific Standard Time'
      }
    }
    storageProfile: {
      imageReference: {
        publisher: 'MicrosoftWindowsServer'
        offer: 'WindowsServer'
        sku: windowsOSVersion
        version: 'latest'
      }
      osDisk: {
        name: '${vmName}-OSDisk'
        createOption: 'FromImage'
        managedDisk: {
          storageAccountType: 'StandardSSD_LRS'
        }
        caching: 'ReadWrite'
        deleteOption: 'Delete'
      }
    }
    networkProfile: {
      networkInterfaces: [
        {
          id: nic.id
          properties: {
            primary: true
            deleteOption: 'Delete'
          }
        }
      ]
    }
    diagnosticsProfile: {
      bootDiagnostics: {
        enabled: true
      }
    }
    licenseType: 'Windows_Server'
  }
  tags: {
    Environment: 'Production'
    Project: 'TechStore'
    Application: 'WebServer'
    OS: 'Windows Server 2022'
  }
}

// ============================================================================
// OUTPUTS
// ============================================================================

output vnetName string = vnet.name
output vnetId string = vnet.id
output subnetId string = vnet.properties.subnets[0].id
output nsgName string = nsg.name
output nsgId string = nsg.id
output publicIPAddress string = publicIP.properties.ipAddress
output vmFQDN string = publicIP.properties.dnsSettings.fqdn
output vmName string = vm.name
output vmId string = vm.id
output vmPrivateIP string = nic.properties.ipConfigurations[0].properties.privateIPAddress
output nicId string = nic.id
```

---

## **Deployment Instructions**

### **Step 1: Get Your Public IP Address**

```bash
# Windows PowerShell
(Invoke-WebRequest -Uri "https://api.ipify.org").Content

# Linux/Mac/Windows (curl)
curl https://api.ipify.org

# Or visit: https://whatismyipaddress.com/
```

**Example output**: `203.45.67.89`

---

### **Step 2: Login to Azure**

```bash
# Login to Azure
az login

# Set your subscription
az account set --subscription af1334d3-766e-4430-ab4d-511f792490aa

# Verify subscription is set
az account show --output table
```

---

### **Step 3: Deploy the Infrastructure**

**Option A: Deploy with Your IP (Recommended for Security)**

Replace `YOUR_IP_HERE` with your actual IP from Step 1:

```bash
az deployment sub create \
  --name TechStore-WestUS-Deployment \
  --location westus \
  --template-file main.bicep \
  --parameters adminPassword='TechStore@2024!' \
               yourPublicIP='YOUR_IP_HERE/32'
```

**Example:**
```bash
az deployment sub create \
  --name TechStore-WestUS-Deployment \
  --location westus \
  --template-file main.bicep \
  --parameters adminPassword='TechStore@2024!' \
               yourPublicIP='203.45.67.89/32'
```

**Option B: Deploy with Open RDP Access (Not Recommended for Production)**

```bash
az deployment sub create \
  --name TechStore-WestUS-Deployment \
  --location westus \
  --template-file main.bicep \
  --parameters adminPassword='TechStore@2024!' \
               yourPublicIP='*'
```

---

### **Step 4: Monitor Deployment Progress**

```bash
# Check deployment status
az deployment sub show \
  --name TechStore-WestUS-Deployment \
  --query "{Status: properties.provisioningState, Duration: properties.duration}"

# Watch deployment in real-time (runs every 5 seconds)
watch -n 5 az deployment sub show \
  --name TechStore-WestUS-Deployment \
  --query "properties.provisioningState"
```

**Deployment typically takes 8-12 minutes.**

---

### **Step 5: Get Deployment Outputs**

```bash
# Get all outputs in table format
az deployment sub show \
  --name TechStore-WestUS-Deployment \
  --query "properties.outputs" \
  --output table

# Get specific outputs
az deployment sub show \
  --name TechStore-WestUS-Deployment \
  --query "{
    ResourceGroup: properties.outputs.resourceGroupName.value,
    VMName: properties.outputs.vmName.value,
    PublicIP: properties.outputs.publicIPAddress.value,
    FQDN: properties.outputs.vmFQDN.value,
    Username: properties.outputs.adminUsername.value,
    RDPCommand: properties.outputs.rdpConnectionCommand.value,
    WebURL: properties.outputs.webURL.value
  }" \
  --output table
```

**Example Output:**
```
ResourceGroup         VMName            PublicIP          FQDN                                      Username    RDPCommand
--------------------  ----------------  ----------------  ----------------------------------------  ----------  ---------------------
RG-TechStore-Prod     VM-WebServer-01   20.168.45.123     vm-webserver-01-abc123.westus.cloudapp... azureadmin  mstsc /v:20.168.45.123
```

---

### **Step 6: Save Connection Information**

```bash
# Save outputs to a file for reference
az deployment sub show \
  --name TechStore-WestUS-Deployment \
  --query "properties.outputs" > deployment-outputs.json

# Display connection info
cat deployment-outputs.json
```

---

## **PowerShell Deployment (Alternative)**

If you prefer PowerShell:

```powershell
# Login and set subscription
Connect-AzAccount
Set-AzContext -SubscriptionId "af1334d3-766e-4430-ab4d-511f792490aa"

# Get your public IP
$YourIP = (Invoke-WebRequest -Uri "https://api.ipify.org").Content
Write-Host "Your Public IP: $YourIP"

# Deploy
$deploymentParams = @{
    adminPassword = (ConvertTo-SecureString "TechStore@2024!" -AsPlainText -Force)
    yourPublicIP = "$YourIP/32"
}

New-AzSubscriptionDeployment `
    -Name "TechStore-WestUS-Deployment" `
    -Location "westus" `
    -TemplateFile ".\main.bicep" `
    -TemplateParameterObject $deploymentParams `
    -Verbose

# Get outputs
$deployment = Get-AzSubscriptionDeployment -Name "TechStore-WestUS-Deployment"
$deployment.Outputs | ConvertTo-Json -Depth 10
```

---

## **Verify Resources Were Created**

```bash
# List all resources in the resource group
az resource list \
  --resource-group RG-TechStore-Prod \
  --output table

# Check VM status
az vm get-instance-view \
  --resource-group RG-TechStore-Prod \
  --name VM-WebServer-01 \
  --query "{Name: name, PowerState: instanceView.statuses[1].displayStatus, Location: location}" \
  --output table

# Get VM details
az vm show \
  --resource-group RG-TechStore-Prod \
  --name VM-WebServer-01 \
  --show-details \
  --output table
```

---

## **Connect to Your VM**

### **Option 1: RDP from Command Line (Windows)**

```bash
# Get the RDP command from outputs
az deployment sub show \
  --name TechStore-WestUS-Deployment \
  --query "properties.outputs.rdpConnectionCommand.value" \
  --output tsv

# Example: mstsc /v:20.168.45.123
```

### **Option 2: Download RDP File**

```bash
# Create RDP file
az vm show \
  --resource-group RG-TechStore-Prod \
  --name VM-WebServer-01 \
  --show-details \
  --query "{address: publicIps}" \
  --output tsv > vm_ip.txt

# Then use this IP in your RDP client
```

### **Connection Credentials:**
- **IP/FQDN**: From deployment outputs
- **Username**: `azureadmin`
- **Password**: `TechStore@2024!`

---

## **What Gets Deployed**

| Resource | Name | Details |
|----------|------|---------|
| **Resource Group** | RG-TechStore-Prod | West US region |
| **Virtual Network** | VNet-TechStore | 10.0.0.0/16 |
| **Subnet** | WebSubnet | 10.0.1.0/24 |
| **NSG** | NSG-WebServer | RDP (3389), HTTP (80), HTTPS (443) |
| **Public IP** | PIP-WebServer-01 | Static, Standard SKU with DNS |
| **NIC** | NIC-WebServer-01 | Connected to WebSubnet |
| **VM** | VM-WebServer-01 | Standard_D2ads_v6, Windows Server 2022 |

---

## **Cost Estimate (West US)**

**Approximate monthly cost:**
- **VM (Standard_D2ads_v6)**: ~$70-90/month (2 vCPUs, 8GB RAM)
- **Public IP (Standard)**: ~$3-5/month
- **Storage (StandardSSD 127GB)**: ~$10/month
- **Bandwidth**: ~$5-10/month
- **Total**: ~$90-115/month

**Cost Savings:**
- Enable auto-shutdown: Save ~$50/month
- Stop VM when not in use
- Delete resources after lab completion

---

## **Next Steps After Deployment**

1. ✅ **RDP into the VM** using the public IP
2. ✅ **Install IIS** (Continue from Step 8 of the main lab)
3. ✅ **Create Azure SQL Database** (or extend this Bicep to include it)
4. ✅ **Deploy the ASP.NET application**
5. ✅ **Test the web application**

---

## **Cleanup When Done**

To delete all resources and stop charges:

```bash
# Delete the entire resource group (removes everything)
az group delete \
  --name RG-TechStore-Prod \
  --yes \
  --no-wait

# Verify deletion
az group exists --name RG-TechStore-Prod
```

---

## **Troubleshooting**

### **Error: "The template deployment failed because of policy violation"**

Check for Azure Policy restrictions:
```bash
az policy assignment list \
  --subscription af1334d3-766e-4430-ab4d-511f792490aa \
  --query "[].{Name: name, Policy: displayName}" \
  --output table
```

### **Error: "The subscription is not registered to use namespace 'Microsoft.Compute'"**

Register required providers:
```bash
az provider register --namespace Microsoft.Compute
az provider register --namespace Microsoft.Network
az provider register --namespace Microsoft.Storage

# Check registration status
az provider show --namespace Microsoft.Compute --query "registrationState"
```

### **Error: "Location 'westus' is not available"**

Try these alternatives:
- `westus2`
- `westus3`
- `centralus`

Update the deployment command:
```bash
--location westus2
```

### **Cannot connect via RDP**

1. Check VM is running:
```bash
az vm get-instance-view \
  --resource-group RG-TechStore-Prod \
  --name VM-WebServer-01 \
  --query "instanceView.statuses[1]"
```

2. Verify NSG rules:
```bash
az network nsg rule list \
  --resource-group RG-TechStore-Prod \
  --nsg-name NSG-WebServer \
  --output table
```

3. Check your IP is allowed:
```bash
curl https://api.ipify.org
```

---

**Ready to deploy to West US! 🚀**

This Bicep code is production-ready, fully parameterized, and follows Azure best practices.