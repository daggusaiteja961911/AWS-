# AWS Day 25 — Security Groups, NACLs & Active Directory

Today’s class focused on **EC2 security, Security Groups, NACLs, VPC/Subnets, Load Balancer security, and Active Directory**.

---

## 1. Security Group (SG)

A **Security Group** acts like a firewall for an EC2 instance.

```text
AWS
 ↓
Region
 ↓
VPC
 ↓
Subnet
 ↓
Security Group
 ↓
EC2
```

Security Group controls traffic to and from the EC2 instance.

### Two types of rules

- **Inbound** → Traffic coming **towards EC2**
- **Outbound** → Traffic going **outside EC2**

---

## 2. Security Group Rules

Example:

```text
Inbound:
HTTP → Port 80 → Allow
RDP  → Port 3389 → Allow
```

Other traffic is denied because it has no allow rule.

### Common protocols

| Protocol | Port | Purpose |
|---|---:|---|
| HTTP | 80 | Web application |
| HTTPS | 443 | Secure web application |
| SSH | 22 | Linux EC2 access |
| RDP | 3389 | Windows EC2 access |

---

## 3. Security Group Sources

When creating an inbound rule, the source can be:

### Custom

Specific network/security group source.

### Anywhere

```text
0.0.0.0/0
```

Means traffic can originate from anywhere.

### My IP

Allows access only from your current public IP.

---

# 4. Important Security Group Characteristics

### StateFul

Security Groups are **stateful**.

If inbound traffic is allowed, the response traffic is automatically allowed.

```text
Client
  ↓
Inbound → SG → EC2
  ↑
Response automatically allowed
```

You don't need to create a separate outbound rule for the response.

### Security Group is EC2-level

A Security Group is associated with **EC2 instances/network interfaces**.

```text
SG
 ↓
EC2
```

---

# 5. Multiple Security Groups

One EC2 can have multiple Security Groups.

```text
       SG-1
        ↓
       EC2
        ↑
       SG-2
```

Also, one Security Group can be attached to multiple EC2 instances.

```text
SG
 ├── EC2
 ├── EC2
 └── EC2
```

---

# 6. Default Security Group

AWS automatically provides a **default Security Group** for a VPC.

For a newly created Security Group:

- Inbound → Denied by default
- Outbound → Allowed by default

Security Groups support **ALLOW rules**; you don't create explicit DENY rules.

---

# 7. Load Balancer + Security Groups

The instructor showed a common architecture:

```text
Internet
    ↓
ELB / Load Balancer
    ↓
APP-SG
    ↓
Application EC2s
    ↓
DB-SG
    ↓
Database
```

Example:

```text
Internet
   ↓
ELB-SG
   ↓
HTTP/HTTPS
   ↓
Load Balancer
   ↓
APP-SG
   ↓
EC2 Application Servers
```

The source for the application Security Group can be the **Load Balancer Security Group** rather than allowing everyone.

This provides better security.

---

# 8. VPC and Subnets

The class showed:

```text
VPC
192.168.0.0/16
      │
 ┌────┴─────────┐
 ↓              ↓
Subnet 1       Subnet 2
192.168.1.0    192.168.2.0
   AZ 1a          AZ 1b
```

### Important

- A **VPC** can contain multiple subnets.
- A **subnet belongs to one Availability Zone**.
- One AZ can contain multiple subnets.
- One subnet **cannot span multiple AZs**.

---

# 9. NACL

**NACL = Network Access Control List**

It provides another layer of security for resources inside a VPC.

```text
VPC
 ↓
Subnet
 ↓
NACL
 ↓
EC2
 ↓
Security Group
```

### Key difference

**Security Group**

→ EC2/Network Interface level

**NACL**

→ Subnet level

---

# 10. NACL Rules

NACL has:

- Inbound rules
- Outbound rules

Unlike Security Groups, NACLs support:

- **ALLOW**
- **DENY**

Example:

```text
NACL
 ↓
SSH → DENY
```

Then SSH traffic is blocked before reaching the EC2 Security Group.

---

# 11. NACL is Stateless

NACLs are **stateless**.

If you allow inbound traffic, you must separately allow the corresponding outbound traffic.

```text
Inbound
ALLOW
  ↓
NACL
  ↓
EC2

Outbound
Must also be
explicitly ALLOWED
```

---

# 12. NACL vs Security Group

| Feature | Security Group | NACL |
|---|---|---|
| Level | EC2 | Subnet |
| Rules | Inbound + Outbound | Inbound + Outbound |
| Allow | Yes | Yes |
| Deny | No | Yes |
| Default | Inbound deny, outbound allow | Default allows |
| Stateful | **Yes** | **No** |
| Multiple | Multiple SGs per EC2 | One NACL per subnet |
| Processing | After NACL | Before SG |

### Traffic flow

```text
Internet
   ↓
NACL
   ↓
Security Group
   ↓
EC2
```

So, as the instructor noted:

**NACL hits first, then Security Group.**

---

# 13. NACL Association

The class notes:

```text
1 Subnet → 1 NACL
```

A single NACL can be associated with multiple subnets.

```text
NACL
 ├── Subnet 1
 ├── Subnet 2
 └── Subnet 3
```

But one subnet cannot be associated with multiple NACLs simultaneously.

---

# 14. Security Group vs NACL — Easy Memory Trick

```text
SG  → EC2 level
NACL → Subnet level
```

And:

```text
SG   → Stateful → Allow only
NACL → Stateless → Allow + Deny
```

---

# 15. Active Directory

The first image also introduced **Active Directory / Directory Services**.

The example showed:

```text
boom.com
    │
    ├── user1@boom.com
    ├── user2@boom.com
    ├── user3@boom.com
    ├── user4@boom.com
    └── user10@boom.com
```

This allows users to be centrally managed through a **domain/directory**.

AWS service mentioned:

**AWS Directory Service / Active Directory**

---

# 16. Joining EC2 to a Domain

EC2 instances can be joined to a domain/directory.

```text
EC2
 ↓
Join Domain
 ↓
boom.com
 ↓
Users / Authentication
```

Instead of separately managing users on every EC2, centralized directory authentication can be used.

---

# 17. Admin Credentials vs PEM

The instructor highlighted an important security practice:

```text
Admin username/password
        +
PEM private key
```

The **PEM file should be treated as sensitive**.

Do not share:

- Admin passwords
- Admin credentials
- Private PEM keys

---

# Day 25 — Complete Picture

```text
                         VPC
                          │
                       Subnets
                          │
                         NACL
                    (Subnet level)
                          │
                    Security Group
                     (EC2 level)
                          │
                         EC2
                          │
              ┌───────────┴───────────┐
              ↓                       ↓
        Application               Domain
                                  / AD
```

### Day 25 Key Points

- **Security Group** → Firewall at EC2 level.
- **Inbound** → Traffic coming to EC2.
- **Outbound** → Traffic leaving EC2.
- **Security Group is Stateful.**
- SG supports **ALLOW**, not explicit DENY.
- One EC2 can have multiple SGs.
- One SG can be attached to multiple EC2s.
- **NACL** → Security at subnet level.
- NACL supports **ALLOW + DENY**.
- **NACL is Stateless.**
- NACL is evaluated **before Security Group**.
- One subnet can have one NACL association.
- One NACL can be associated with multiple subnets.
- **Subnet belongs to one AZ.**
- **Active Directory** provides centralized user/domain management.
- Keep **admin passwords and PEM private keys secure**.