# AWS Day 51 — VPC

Today’s class covered the **fundamentals of Amazon VPC (Virtual Private Cloud)**, including subnets, Internet Gateway, NAT Gateway, route tables, CIDR, and public/private subnet architecture.

## 1. What is VPC?

**VPC = Virtual Private Cloud**

It is a logically isolated network in AWS where you deploy resources such as EC2 instances.

```text
AWS Region
   ↓
VPC
 ├── Public Subnet
 └── Private Subnet
```

A VPC is **regional**. The class noted that a Region can have multiple VPCs.

---

## 2. CIDR

CIDR defines the IP address range of a VPC or subnet.

Example:

```text
VPC → 192.168.0.0/16
```

This provides a large private IP address range that can be divided into smaller subnets.

Common private IPv4 ranges:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

---

## 3. Subnets

A subnet is a smaller network inside a VPC.

Example:

```text
VPC: 192.168.0.0/16

├── Public Subnet
│   192.168.1.0/24
│
├── Private Subnet
│   192.168.2.0/24
│
└── Private Subnet
    192.168.3.0/24
```

A subnet belongs to **one Availability Zone**.

---

## 4. Public Subnet

A public subnet has a route to an **Internet Gateway**.

```text
Internet
   ↓
Internet Gateway
   ↓
Public Subnet
   ↓
EC2
```

Example: **Bastion/Jump Server**.

---

## 5. Private Subnet

A private subnet does not have a direct route to the Internet Gateway.

```text
Private Subnet
      ↓
   NAT Gateway
      ↓
Internet
```

Private resources can access the internet through NAT when required, without being directly reachable from the internet.

---

## 6. Internet Gateway — IGW

An **Internet Gateway** provides internet connectivity between a VPC and the internet.

```text
VPC
 ↓
Internet Gateway
 ↓
Internet
```

The IGW must be **attached to the VPC**.

---

## 7. NAT Gateway

A **NAT Gateway** allows resources in a private subnet to initiate outbound internet connections.

```text
Private EC2
    ↓
NAT Gateway
    ↓
Internet Gateway
    ↓
Internet
```

The NAT Gateway is placed in a **public subnet** and uses an **Elastic IP**.

---

## 8. Route Tables

Route tables determine where network traffic is sent.

### Public Route Table

```text
Destination       Target
0.0.0.0/0         Internet Gateway
```

Associated with the public subnet.

### Private Route Table

```text
Destination       Target
0.0.0.0/0         NAT Gateway
```

Associated with the private subnet.

---

## 9. Example VPC Architecture

```text
                 Internet
                    ↓
               Internet GW
                    ↓
        ┌─────────────────────┐
        │         VPC         │
        │                     │
        │ Public Subnet       │
        │   Bastion EC2       │
        │        ↓            │
        │   NAT Gateway       │
        │        ↓            │
        │ Private Subnet      │
        │   Private EC2       │
        │                     │
        └─────────────────────┘
```

The practical flow was:

1. Create VPC.
2. Create Internet Gateway.
3. Attach IGW to VPC.
4. Create public subnet.
5. Create private subnet.
6. Create NAT Gateway with Elastic IP.
7. Create public route table → IGW.
8. Create private route table → NAT Gateway.
9. Associate route tables with respective subnets.
10. Launch EC2 in public and private subnets.
11. Connect to the private EC2 through the **Bastion/Jump Server**.

---

## 10. VPC Endpoints

The class also introduced **VPC Endpoints**.

They allow private resources to access supported AWS services **without requiring NAT/internet access**.

```text
Private EC2
    ↓
VPC Endpoint
    ↓
AWS Service
```

Example: Private EC2 → S3 without going through the public internet.

---

## 11. Important Concepts

- **VPC** → Your AWS virtual network.
- **Subnet** → Smaller network inside VPC.
- **Public Subnet** → Route to IGW.
- **Private Subnet** → No direct route to IGW.
- **IGW** → Internet connectivity for VPC.
- **NAT Gateway** → Outbound internet access for private resources.
- **Route Table** → Controls traffic routing.
- **Bastion Host** → Used to access private resources.
- **CIDR** → Defines IP address ranges.
- **VPC Endpoint** → Private access to supported AWS services.