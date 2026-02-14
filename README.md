# Azure Cloud Deployment Project

This project shows how we deployed and monitored a web application using Microsoft Azure.

Our goal was to practice working with both Infrastructure as a Service (IaaS) and Platform as a Service (PaaS), while setting up proper networking, storage, and security inside a custom virtual network.

---

## Project Demo Video

[![Watch the Demo](https://img.youtube.com/vi/TUpwH_36f2A/maxresdefault.jpg)](https://www.youtube.com/watch?v=TUpwH_36f2A)

Click the image above to watch the full deployment walkthrough.

---

## Project Overview

The setup includes two main parts:

1. **To-Do List Web Application**
   - Runs on an Azure Linux Virtual Machine
   - Containerized using Docker
   - Publicly accessible via a public IP

2. **Monitoring Application (Uptime Kuma)**
   - Deployed using Azure App Service
   - Used to monitor the web application
   - Stores logs using Azure File Share

Both services run inside the same Azure Virtual Network but are separated into different subnets for better organization and security.

---

## Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure App Service
- Docker
- Azure Virtual Network (VNet)
- Azure Managed Disks
- Azure File Share
- Network Security Groups (NSG)
- Ubuntu Linux

---

## Network Design

**VNet Address Space:** `10.0.0.0/16`

### Public Subnet – `10.0.1.0/24`
- Hosts the Web VM
- Ports 80 (HTTP) and 443 (HTTPS) open to the internet
- SSH (22) enabled for management
- Uses an attached Managed Disk for persistent data

### Monitor Subnet – `10.0.3.0/24`
- Hosts the monitoring web app
- Access limited to a trusted IP
- Connected to Azure File Share for logs

---

## Web Application Setup (IaaS)

- Created an Azure Linux VM
- Installed Docker manually
- Cloned the application from GitHub
- Built and ran the container
- Exposed the app on port 80

In this part, we handled the VM configuration, networking, and storage ourselves.

---

## Monitoring Setup (PaaS)

- Created an Azure App Service (Web App for Containers)
- Pulled the Uptime Kuma Docker image from Docker Hub
- Mounted Azure File Share for persistent monitoring data
- Configured monitors for:
  - HTTP
  - HTTPS
  - SSH

Azure manages the infrastructure for this layer, which reduces operational work compared to the VM setup.

---

## Storage

- **Managed Disk** attached to the Web VM for application data
- **Azure File Share** mounted to the monitoring app for logs and persistence

---

## Security

- Network Security Groups used to:
  - Allow only required inbound ports (22, 80, 443)
  - Restrict monitoring access to a specific IP
- Services communicate privately inside the VNet
- Only necessary services are exposed publicly

---

## Scalability

- Additional VMs can be added to scale the web tier
- Azure Load Balancer can be introduced for traffic distribution
- App Service scales automatically if needed
- Storage services support scaling without downtime

---

## Why We Built This

This project helped us practice:

- Designing cloud network architecture
- Working with both IaaS and PaaS in the same environment
- Deploying containerized applications
- Managing Azure storage and security rules
- Monitoring infrastructure in real time

---

## Authors

Ibrahim Albassam  
Rayan Alqarni
