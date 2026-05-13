# Azure IaC with ARM Templates - VM Deployment

## Overview
This project deploys a Virtual Machine and its associated networking components on Microsoft Azure using an ARM (Azure Resource Manager) template.

## Resources Deployed
- Virtual Network (VNet)
- Subnet
- Network Security Group (NSG) with RDP rule
- Public IP Address
- Network Interface Card (NIC)
- Windows Server 2019 Virtual Machine

## Azure CLI Commands Used

### 1. Create Resource Group
```bash
az group create --name Edah --location southafricanorth
```

### 2. Deploy ARM Template
```bash
az deployment group create \
  --resource-group Edah \
  --template-file azuredeploy.json \
  --parameters adminUsername=azureuser adminPassword=Azure@12345678
```

### 3. Get Public IP Address
```bash
az vm show -g Edah -n myVM --show-details --query publicIps -o tsv
```

## Deployment Result
- Public IP Address: 20.164.203.141
- VM Name: myVM
- Location: South Africa North
- VM Size: Standard_D2s_v3
- OS: Windows Server 2019 Datacenter

## Verification
Successfully connected to the VM via RDP using the public IP address 20.164.203.141.
