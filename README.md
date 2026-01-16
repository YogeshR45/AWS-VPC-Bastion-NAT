# VPC Bastion Host and NAT Gateway Setup

**Author:** Yogesh R  
**Project:** AWS VPC with Public and Private Subnets, Bastion Host, and NAT Gateway  
**Purpose:** Demonstrate secure access to private instances and enable outbound internet from private subnets.

---

## Table of Contents
1. [Overview](#overview)
2. [Architecture Diagram](#architecture-diagram)
3. [Components](#components)
4. [Setup Instructions](#setup-instructions)
5. [Testing the Setup](#testing-the-setup)
6. [Key Commands](#key-commands)
7. [References](#references)

---

## Overview
This project sets up a **VPC with a public and a private subnet**:

- **Public Subnet**: Hosts the **Bastion Host** (EC2 with public IP) and **NAT Gateway**.
- **Private Subnet**: Hosts **private EC2 instances** with no public IP.
- **Purpose**: Securely access private instances via Bastion, while allowing them outbound internet access using NAT.

Key principles:
- Public and private subnets **can communicate internally** without gateways.
- NAT Gateway **enables outbound internet** from private subnets using a fixed Elastic IP.
- Bastion Host **enables inbound SSH** without exposing private instances.

---

## Architecture Diagram

<p align="center">
  <img src="img/bastion_architecture.png"  width="700"/>
</p>

**Flow Summary:**

1. Public EC2 (Bastion) accessible from internet.
2. Private EC2 only accessible via Bastion.
3. Private EC2 internet requests → NAT Gateway → IGW → Internet → NAT → Private EC2.

---

## Components

| Component | Subnet | Description |
|-----------|--------|-------------|
| Bastion Host (EC2) | Public | Jump server for accessing private instances |
| Private EC2 | Private | Instance without public IP, accessed via Bastion |
| NAT Gateway | Public | Enables private instances to reach internet |
| Internet Gateway | Public | Connects VPC to internet |
| Route Tables | Public / Private | Direct outbound traffic to IGW/NAT appropriately |
| Security Groups | Public / Private | Restrict access (SSH, ICMP, HTTP) |

---

## Setup Instructions

1. **Create VPC**
   - CIDR: `10.0.0.0/16`
   - Tag: `VPC-Bastion-NAT`
<p align="center">
  <img src="img/vpc.png" width="700"/>
</p>

2. **Create Subnets**
   - **Public Subnet:** `10.0.1.0/24`
   - **Private Subnet:** `10.0.2.0/24`
<p align="center">
  <img src="img/public-sn.png"  width="700"/>
</p>
<p align="center">
  <img src="img/pvt-sn.png"  width="700"/>
</p>

3. **Create Internet Gateway**
   - Attach to VPC
<p align="center">
  <img src="img/igw-vpc-association-success.png"  width="700"/>
</p>

4. **Create NAT Gateway**
   - Subnet: Public
   - Allocate Elastic IP (mandatory)
   - Note: NAT does **not** receive inbound traffic, only handles private → internet
<p align="center">
  <img src="img/nat-creation.png"  width="700"/>
</p>

5. **Create and Configure Route Tables**
   - **Public RT**: `0.0.0.0/0 → IGW`, associate with Public Subnet
<p align="center">
  <img src="img/public-rt.png"  width="700"/>
</p>
<p align="center">
  <img src="img/public-rt-igw-route-success.png"  width="700"/>
</p>
<p align="center">
  <img src="img/public-sn-rt-association.png"  width="700"/>
</p>
   - **Private RT**: `0.0.0.0/0 → NAT Gateway`, associate with Private Subnet
<p align="center">
  <img src="img/nat-pvt-rt-association.png"  width="700"/>
</p>
<p align="center">
  <img src="img/nat-pvt-rt-association-success.png"  width="700"/>
</p>
<p align="center">
  <img src="img/pvt-rt-sn-association.png"  width="700"/>
</p>

6. **Launch EC2 Instances**
   - **Bastion Host**: Public Subnet, public IP
   - **Private EC2**: Private Subnet, no public IP
<p align="center">
  <img src="img/public-instance-creation.png"  width="700"/>
</p>
<p align="center">
  <img src="img/pvt-instance-creation.png"  width="700"/>
</p>

7. **Configure Security Groups**
   - Bastion SG: SSH inbound from your IP
   - Private SG: SSH inbound from Bastion SG; allow required ports
   - Add ICMP (ping) for testing

---

## Testing the Setup

### 1. Log into the Public Instance (Bastion)

1. From your local machine, SSH into the public instance (Bastion Host) using your key:

bash
ssh -i key.pem ubuntu@<Public_Instance_Public_IP>
Now you are inside the public instance.

This instance is in the public subnet and has internet access via IGW.

2. Test Private Instance Internet Access Before NAT
From the public instance, SSH into the private instance using the same key and port forwarding (if required via Pageant or standard SSH):
<p align="center"> <img src="img/ssh-to-pvt.png" alt="Login to Private Instance" width="600"/> </p>

bash
Copy code
ssh -i key.pem ubuntu@<Private_Instance_Private_IP>
Once logged into the private instance, try accessing the internet:

bash
Copy code
ping google.com
curl http://example.com
Expected Result: No response, because private subnet currently has no route to internet.

<p align="center"> <img src="img/pvt-instance-fails.png" width="600"/> </p>
Explanation:
Private EC2 has no public IP and its private route table does not point to NAT yet, so outbound internet fails.

3. Attach NAT Gateway to Private Route Table
Go to VPC → Route Tables → Private-RT
<p align="center"> <img src="img/nat-pvt-rt-association.png" width="600"/> </p>
<p align="center"> <img src="img/nat-pvt-rt-association-success.png" width="600"/> </p>

Edit routes:

Destination: 0.0.0.0/0

Target: NAT Gateway in public subnet

Save changes.

Ensure the private subnet is associated with Private-RT.
<p align="center"> <img src="img/pvt-rt-sn-association.png" width="600"/> </p>

4. Test Private Instance Internet Access After NAT
SSH again from the public instance into the private instance (if you logged out):

bash
Copy code
ssh -i key.pem ubuntu@<Private_Instance_Private_IP>
Test internet access:

bash
Copy code
ping google.com
curl http://example.com
Expected Result: Works. The private instance can now reach the internet via NAT.

<p align="center"> <img src="img/pvt-instance-success.png" alt="Private Instance Internet Access After NAT" width="600"/> </p>
Explanation:

NAT Gateway in public subnet replaces the private IP with its Elastic IP for outbound requests.

Responses from the internet go back to the NAT, which forwards them to the private instance.

5. Test Connectivity Between Public and Private Instances
From the public instance (bastion), test connectivity to private instance:

bash
Copy code
ping <Private_Instance_Private_IP>
curl http://<Private_Instance_Private_IP>:80
Both before and after NAT, this internal connectivity should work because subnets in the same VPC communicate via the local route.

6. Summary of Observations
Step	Test	Result
Before NAT	Private instance tries to ping google.com	Fails
Attach NAT to Private RT	Private instance tries to ping google.com	Works
Public → Private connectivity	Ping/curl	Works both before and after NAT

Key Commands
Find Private IP of instance:

bash
Copy code
curl http://169.254.169.254/latest/meta-data/local-ipv4
Find Public IP (for bastion):

bash
Copy code
curl http://169.254.169.254/latest/meta-data/public-ipv4
Test internal connectivity from public to private:

bash
Copy code
ping <Private_IP>
curl http://<Private_IP>
Test internet from private instance (after NAT):

bash
Copy code
ping google.com
curl http://example.com
References
AWS VPC Documentation

Bastion Host Setup Guide

NAT Gateway Guide

Author: Yogesh R
Date: January 2026
