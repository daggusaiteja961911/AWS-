# AWS Day 52 — VPC Part 2 & Practicals

Today’s class continued **VPC concepts** and covered **VPC Peering, VPN, and practical VPC configuration**.

## 1. VPC Peering

**VPC Peering** connects two VPCs so that resources in them can communicate privately.

```text
Mumbai VPC                    Ireland VPC
192.168.0.0/16                192.169.0.0/16
     │                              │
     └────── VPC Peering ──────────┘
```

The VPC CIDR ranges **must not overlap**.

---

## 2. Route Tables for VPC Peering

Creating the peering connection alone is not enough.

Routes must be added to the appropriate route tables.

Example:

```text
Mumbai Private RT
Destination: 192.169.0.0/16
Target: VPC Peering
```

And in the other VPC:

```text
Ireland Private RT
Destination: 192.168.0.0/16
Target: VPC Peering
```

---

## 3. Bastion Host

The diagram shows a **Bastion EC2** in the public subnet.

```text
Internet
   ↓
Bastion EC2
   ↓
Private EC2 / DB
```

The private server is not directly exposed to the internet.

---

## 4. NAT Gateway

The private subnet uses NAT for outbound internet access.

```text
Private EC2
    ↓
NAT Gateway
    ↓
Internet Gateway
    ↓
Internet
```

NAT does **not** provide direct inbound internet access to the private EC2.

---

## 5. VPN

The diagram also introduced connecting a **company/on-premises network to AWS VPC** through VPN.

```text
Company Network
      ↓
     VPN
      ↓
Virtual Private Gateway
      ↓
     VPC
```

**VGW (Virtual Private Gateway)** is attached to the VPC for a Site-to-Site VPN connection.

---

## 6. Practical VPC Work

The practicals included:

- Creating VPCs
- Creating public/private subnets
- Configuring IGW
- Configuring NAT Gateway
- Creating route tables
- Associating route tables with subnets
- Launching EC2 instances
- Configuring Bastion access
- Creating **VPC Peering**
- Adding peering routes
- Testing communication between VPCs
- Understanding VPN/VGW connectivity

### Day 52 — Key Points

- **VPC Peering** → Private communication between VPCs.
- VPC CIDRs must **not overlap** for peering.
- Peering requires appropriate **route-table entries**.
- **Bastion Host** → Access private resources through a public EC2.
- **NAT Gateway** → Outbound internet access for private subnet.
- **VGW + VPN** → Connect on-premises/company network to AWS VPC.
- Practiced complete **VPC networking configuration**.