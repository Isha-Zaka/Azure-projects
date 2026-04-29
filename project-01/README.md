# Azure Web App Architecture V1

## Project Goal
Build a secure Azure web app architecture using a public Load Balancer, private VMs, NAT Gateway, NSG, and Azure Bastion.

## Architecture
![Azure Architecture](architecture/v1.png)

## Services Used
- Resource Group
- Virtual Network
- Public Subnet
- Private Subnet
- AzureBastionSubnet
- Network Security Group
- NAT Gateway
- Public Load Balancer
- Virtual Machines
- Azure Bastion

## Traffic Flow

### Inbound
Internet → Public Load Balancer → Private VMs

### Outbound
Private VMs → NAT Gateway → Internet

### Admin Access
User → Azure Bastion → Private VMs

## Build Steps

## 1. Create Resource Group
Create one resource group to keep all project resources together.

## 2. Create Virtual Network
Create a VNet with CIDR range:  10.10.0.0/16  


## 3. Create Subnets  
public-subnet: 10.10.1.0/24  
private-subnet: 10.10.2.0/24  
AzureBastionSubnet: 10.10.10.0/26  


## 4. Create Network Security Group 
Attach the NSG to the private subnet  
Inbound rules:  
   Allow HTTP 80 from Internet/Load Balancer  
   Allow SSH 22 from AzureBastionSubnet  
   Deny all other inbound traffic  

Outbound rules:  
   Use default outbound rules  


## 5. Create NAT Gateway 
Create NAT Gateway with a dedicated public IP.  

Attach NAT Gateway to:  
    private-subnet  
Purpose:  
    Private VMs use NAT Gateway for outbound internet access.  

    
## 6. Create Public Load Balancer
Create a Standard Public Load Balancer.  

Configuration:  
  Frontend IP: Public IP  
  Backend Pool: backend-pool  
  Health Probe: HTTP, port 80, path /  
  Load Balancing Rule: TCP 80 → 80  
  Outbound Rules: None 


## 7. Create Private VMs  
Create two Ubuntu VMs.  

Configuration  
  Public IP: None  
  Subnet: private-subnet  
  NIC NSG: None  
  Load Balancer: Existing Load Balancer  
  Backend Pool: backend-pool  


## 8. Install Web Server   
Add custom data script while creating vms  

#!/bin/bash  
sudo apt update -y  
sudo apt install apache2 git -y  
sudo systemctl enable apache2  
sudo systemctl start apache2  
git clone https://github.com/Ironhack-Archive/online-clone-amazon.git  
sudo rm -rf /var/www/html/*  
sudo mv online-clone-amazon/* /var/www/html/  


## 9. Create Azure Bastion 
Create Azure Bastion in:  AzureBastionSubnet  


## Troubleshooting
See troubleshooting notes here: [Troubleshooting](notes/troubleshooting.md)
