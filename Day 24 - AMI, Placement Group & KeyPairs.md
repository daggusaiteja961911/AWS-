# AWS Day 24 — AMI, Placement Groups & Key Pairs

Today’s class covered **AMI, Placement Groups, EC2 Key Pairs, and what happens when the PEM file is lost**.

---

## 1. AMI — Amazon Machine Image

An **AMI** is a template/image used to launch EC2 instances.

```text
Existing EC2
    ↓
   AMI
    ↓
New EC2 Instance
```

An AMI can contain the configuration of the original EC2 instance.

### Snapshot vs AMI

**Snapshot**

→ Copy/backup of an **EBS volume**.

**AMI**

→ Image/template of an **entire EC2 instance**, including its volumes.

```text
Snapshot → Volume

AMI → EC2 Instance
      ├── Root Volume
      └── Additional Volume
```

---

# 2. What does an AMI contain?

An AMI can contain:

- Operating System
- Installed applications
- Configurations
- EC2 volume information

Example:

```text
EC2
 ├── Linux
 ├── Tomcat
 └── Custom Configuration
       ↓
    Custom AMI
```

When another EC2 is launched from that AMI, the configuration is reused.

---

# 3. AMI Reusability

One AMI can be used multiple times to launch multiple EC2 instances.

```text
             AMI
          /   |   \
         ↓    ↓    ↓
       EC2   EC2   EC2
```

AMI does **not** belong to an Availability Zone.

---

# 4. AMI Region

AMI is **Regional**.

An AMI can be copied from one AWS Region to another.

```text
Region A
   ↓
  AMI
   ↓ Copy
Region B
   ↓
  AMI
```

AMI can also be shared with another AWS account.

By default, an AMI is **private**.

It can be made **public** if required.

---

# 5. AMI Storage

The class notes that AMIs are stored in **Amazon S3**.

An AMI can be backed by:

- EBS
- Instance Store

```text
AMI
 │
 ├── EBS-backed
 │
 └── Instance-store-backed
```

---

# 6. Creating an AMI

You can create an AMI from an existing EC2 instance.

```text
EC2 Instance
     ↓
Create Image
     ↓
AMI
```

The class notes that **you don't need to stop the EC2 instance to create an image**.

When an AMI is created from an EC2 with multiple EBS volumes, the image includes the volume information.

Example:

```text
EC2
 ├── Root Volume
 └── Additional Volume
          ↓
         AMI
          ↓
     2 Snapshots
```

---

# 7. Custom AMI / Golden AMI

Suppose you start with a plain OS:

```text
Linux
   ↓
Install Application
   ↓
Configure Application
   ↓
Create AMI
```

This becomes a **Custom AMI / Golden AMI**.

Instead of manually configuring every new EC2 instance, you can launch them from the custom AMI.

### Ways mentioned

**Manually**

Create and configure the EC2, then create an AMI.

**Automatically**

Use **EC2 Image Builder** / pipeline-based image creation.

---

# 8. Cluster Networking Instances

The class introduced **Placement Groups**.

A Placement Group is a logical grouping of EC2 instances.

There are three types discussed:

```text
Placement Groups
      │
      ├── Cluster
      ├── Spread
      └── Partition
```

---

# 9. Cluster Placement Group

Instances are grouped closely together.

```text
EC2 ─── EC2
 │ ╲   ╱ │
 │  ╲ ╱  │
EC2 ─── EC2
```

According to the class:

- Same AZ
- Same/similar underlying hardware
- High network performance
- Low latency
- Low availability compared with Spread

The image mentions **20 Gbps** networking.

### Suitable for

High-performance applications where network speed is important.

---

# 10. Spread Placement Group

Instances are spread across different underlying hardware/AZs.

```text
EC2       EC2
 │         │
Hardware  Hardware
 │         │
EC2       EC2
```

### Main goal

**High Availability**

Suitable for **critical applications**.

The class notes:

**Maximum 7 instances per AZ.**

---

# 11. Partition Placement Group

Instances are divided into separate **partitions**.

```text
Partition 1
 ├── EC2
 ├── EC2
 └── EC2

Partition 2
 ├── EC2
 ├── EC2
 └── EC2
```

According to the class:

- Can span multiple AZs
- Maximum **7 partitions**
- One partition can contain **hundreds of EC2 instances**

Useful for large distributed workloads.

---

# 12. Placement Group — Important

The class recommends using **homogeneous/similar instance types** within a placement group.

Instances can be **added to a placement group later**.

---

# 13. EC2 Key Pair

A **Key Pair** is used to securely access an EC2 instance.

It consists of:

```text
Key Pair
   │
   ├── Public Key → AWS
   │
   └── Private Key → Customer (.pem)
```

The private key is normally downloaded as a **`.pem` file**.

---

# 14. Why is Key Pair Required?

When launching an EC2 instance, AWS asks you to select/create a key pair.

The key pair is used to authenticate when connecting to the instance.

### Linux

```text
Linux EC2
   ↓
ec2-user
   ↓
SSH
   ↓
.pem
```

### Windows

```text
Windows EC2
   ↓
Administrator
   ↓
RDP
   ↓
.pem
```

---

# 15. Key Pair Reusability

You can create multiple key pairs.

One key pair can be associated with multiple EC2 instances.

```text
devops.pem
    ↓
 ┌──┼──┐
EC2 EC2 EC2
```

An EC2 instance can have **one key pair attached at a time**, according to the class.

---

# 16. PEM File

The private key is downloaded as:

```text
devops.pem
```

Important:

**Keep the PEM file safe and secure.**

If you lose the private key, you cannot simply download the same private key again from AWS.

---

# 17. Windows vs Linux EC2 Access

| EC2 | Username | Protocol | Key |
|---|---|---|---|
| Windows | Administrator | RDP | PEM |
| Linux | ec2-user | SSH | PEM |

For Windows:

**Remote Desktop Protocol (RDP)**

For Linux:

**Secure Shell (SSH)**

---

# 18. PuTTY and PEM

The class notes that **PuTTY does not directly support the PEM file**.

You can use **PuTTYgen** to convert:

```text
.pem
 ↓
.ppk
```

Then use the `.ppk` file with PuTTY.

```text
PEM
 ↓
PuTTYgen
 ↓
PPK
 ↓
PuTTY
 ↓
Linux EC2
```

---

# 19. What If PEM Is Lost?

The class demonstrated a recovery approach using EBS volumes.

Basic idea:

```text
EC2-A
  ↓
Root Volume
  ↓
Detach
  ↓
Attach to EC2-B as Additional Volume
  ↓
Modify required property/configuration
  ↓
Detach from EC2-B
  ↓
Attach back to EC2-A as Root Volume
```

This is a recovery technique when access to the original instance is lost because of the key/credential problem.

The important concept is that **the root EBS volume can be detached and worked with from another EC2 instance**, subject to AWS attachment requirements.

---

# Day 24 — Complete Picture

```text
                         EC2
                          │
          ┌───────────────┼───────────────┐
          ↓               ↓               ↓
         AMI        Placement Groups    Key Pair
          │               │               │
          ↓          ┌────┼────┐           ↓
   Custom/Golden    Cluster Spread     .pem
       AMI          Partition             │
          │                              ├── Linux → SSH
          ↓                              └── Windows → RDP
   Multiple EC2
```

### Day 24 Key Points

- **AMI** → Template/image used to launch EC2 instances.
- **Snapshot** → Copy of an EBS volume.
- **AMI** → Can contain the configuration of an EC2 and its volumes.
- AMIs are **regional** and reusable.
- AMIs can be **copied across Regions** and shared with other AWS accounts.
- **Custom/Golden AMI** → Preconfigured image for repeatedly launching EC2.
- **Placement Group** → Logical grouping of EC2 instances.
- **Cluster** → High performance/low latency.
- **Spread** → High availability.
- **Partition** → Large distributed workloads.
- **Key Pair** → Secure EC2 authentication.
- **PEM** → Private key file.
- **Linux** → SSH + `ec2-user`.
- **Windows** → RDP + `Administrator`.
- **PuTTYgen** → Converts `.pem` to `.ppk` for PuTTY.