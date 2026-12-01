# AWS Day 27 — IP Addresses, Instance Metadata, User Data & Global Accelerator

Today’s class covered **Public IP, Private IP, Elastic IP, Instance Metadata, User Data, EC2 configuration, and AWS Global Accelerator**.

---

## 1. Types of IP Addresses

There are three important IP types discussed:

```text
IP Addresses
     │
     ├── Public IP
     ├── Private IP
     └── Elastic IP
```

---

# 2. Public IP

A **Public IP** can be accessed from the Internet.

### Characteristics

- Public IP is **optional** for an EC2 instance.
- Public IP is **dynamic**.
- If you **STOP and START** the EC2 instance, the public IP can change.
- AWS assigns the public IP to the instance.

```text
Internet
    ↓
Public IP
    ↓
EC2
```

---

# 3. Private IP

A **Private IP** is used inside the VPC.

### Characteristics

- Private IP is **mandatory** for an EC2 instance.
- It is used for communication within the VPC/private network.
- It cannot be directly accessed from the public Internet.

```text
EC2 ───── Private IP ───── EC2
          inside VPC
```

---

# 4. Elastic IP — EIP

An **Elastic IP** is a **static public IPv4 address**.

```text
Public IP → Dynamic
Elastic IP → Static
```

If the EC2 instance is stopped and started:

```text
Normal Public IP → Can change
Elastic IP       → Does not change
```

### Important points from the class

- EIP is optional.
- EIP must be **associated with an EC2 instance**.
- Idle/unassociated EIPs are **charged**.
- The class notes that **5 EIPs are free** under the discussed limit.

### Simple comparison

| IP | Static? | Internet accessible? |
|---|---|---|
| Private IP | Yes | No |
| Public IP | No | Yes |
| Elastic IP | Yes | Yes |

---

# 5. Possible EC2 IP Combinations

The class showed these combinations:

```text
Private IP
Private IP + Public IP
Private IP + EIP
```

The combination shown as not allowed in the class:

```text
Private IP + Public IP + EIP
```

---

# 6. Instance Metadata

**Instance Metadata** provides information **about the EC2 instance itself**.

The class showed the metadata endpoint:

```text
http://169.254.169.254/latest/meta-data/
```

It can be accessed from inside the EC2 instance.

Example:

```text
EC2
 ↓
169.254.169.254
 ↓
Instance Metadata
```

The AWS console can also show instance metadata information from the instance's description/details.

---

# 7. User Data

**User Data** is used for **bootstrapping an EC2 instance**.

The script provided during EC2 launch runs when the instance boots.

```text
Launch EC2
    ↓
User Data
    ↓
Boot-time Script
    ↓
Install / Configure Software
```

### Linux

Use:

**Shell Script**

### Windows

Use:

**PowerShell**

---

# 8. Example — User Data

Instead of manually logging into EC2 and installing software:

```text
EC2 Launch
    ↓
User Data
    ↓
Install Tomcat
    ↓
Install HTTPD
    ↓
Apply patches
    ↓
Install packages
```

This is useful for automatically configuring new EC2 instances.

---

# 9. EC2 Launch Configuration Flow

The class showed the EC2 launch process:

```text
1. AMI
     ↓
2. Instance Type
     ↓
3. Configure Instance
     ↓
   User Data
     ↓
4. Storage
     ↓
5. Security Group
     ↓
6. Tags
     ↓
7. Review / Key Pair
     ↓
   EC2
```

User Data is entered during the **Configure Instance** stage.

---

# 10. Global Accelerator

**AWS Global Accelerator** improves the performance of applications for users distributed around the world.

The class showed:

```text
Customer
   ↓
Global Accelerator
   ↓
AWS Internal Network
   ↓
ELB
   ↓
EC2
```

The key idea is that Global Accelerator uses the **AWS global network** instead of keeping the request on the public Internet for the entire journey.

---

# 11. Global Accelerator — Static IPs

Global Accelerator provides **static IP addresses**.

The class diagram shows:

```text
Global Accelerator
       ↓
   2 Static IPs
       ↓
      ELB
       ↓
     EC2s
```

This is one of its important differences from a normal ELB endpoint.

---

# 12. CDN vs Global Accelerator

The class specifically compared **CDN** and **Global Accelerator**.

### CDN

```text
Customer
   ↓
CDN
   ↓
ELB
```

CDN is primarily used for **caching content** closer to users.

### Global Accelerator

```text
Customer
   ↓
Global Accelerator
   ↓
AWS Internal Network
   ↓
ELB
```

Global Accelerator:

- **Does not cache content**
- Provides **static IP addresses**
- Uses AWS's global network
- Helps reduce latency

---

# 13. CDN + Global Accelerator

The class also showed that both can be used together:

```text
Customer
    ↓
   CDN
    ↓
Global Accelerator
    ↓
   ELB
    ↓
   EC2
```

Or:

```text
Customer
    ↓
Global Accelerator
    ↓
   ELB
```

---

# 14. Latency Concept

Without using AWS's global network:

```text
Customer
   ↓
Internet
   ↓
AWS Region
```

This can result in higher latency.

With Global Accelerator:

```text
Customer
   ↓
Global Accelerator
   ↓
AWS Internal Network
   ↓
AWS Region
```

The AWS internal network is used for the long-distance portion after entering the AWS network.

---

# 15. CDN vs Global Accelerator — Easy Memory

```text
CDN
 ↓
Cache content
```

```text
Global Accelerator
 ↓
Static IP
 ↓
AWS Global Network
 ↓
Lower latency
```

### Most important difference

**CDN → Caching**

**Global Accelerator → Networking + static IPs + performance**

---

# Day 27 — Complete Picture

```text
                         EC2
                          │
          ┌───────────────┼────────────────┐
          ↓               ↓                ↓
       IP Types        Metadata          User Data
          │               │                │
    ┌─────┼─────┐         ↓                ↓
    ↓     ↓     ↓      Instance        Boot-time
 Private Public  EIP    Information       Script
    IP     IP
```

And for global access:

```text
Customer
    ↓
 ┌───────────────┐
 │      CDN       │  → Cache
 └───────────────┘
          ↓
 ┌───────────────────┐
 │ Global Accelerator│  → Static IP + AWS Network
 └───────────────────┘
          ↓
         ELB
          ↓
        EC2
```

### Day 27 Key Points

- **Private IP** → Mandatory, used inside VPC.
- **Public IP** → Optional, dynamic, Internet accessible.
- **Elastic IP** → Static public IP.
- Public IP can change after **Stop → Start**.
- EIP remains associated/static after Stop → Start.
- **Instance Metadata** → Information about the EC2 instance.
- Metadata endpoint → `169.254.169.254/latest/meta-data/`
- **User Data** → Boot-time configuration script.
- Linux → **Shell Script**.
- Windows → **PowerShell**.
- **Global Accelerator** → Uses AWS global network for improved performance.
- Global Accelerator provides **static IP addresses**.
- **CDN → Cache**.
- **Global Accelerator → Static IP + AWS global network; does not cache**.