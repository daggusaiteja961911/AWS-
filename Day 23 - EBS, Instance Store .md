# AWS Day 23 — EBS Volumes, Instance Store & Snapshots

Today’s class focused on **EC2 storage**, mainly **EBS Volumes, Instance Store Volumes, Snapshots, and moving volumes between Availability Zones**.

---

## 1. EC2 Volumes

There are two main types discussed:

```text
Volumes
   │
   ├── EBS Volumes
   │
   └── Instance Store Volumes
```

---

# 2. EBS Volumes

**EBS = Elastic Block Store**

EBS provides **persistent storage** for EC2.

### Important points

- Persistent / permanent storage.
- If you **STOP and START** the EC2 instance → data is **not lost**.
- If you **reboot** → data is not lost.
- EBS is **chargeable**.
- Maximum size mentioned in class: **16 TB**.

```text
EC2
 │
 └── EBS Volume
       ↓
     Data
```

---

# 3. EBS Volume Types

| Type | Storage | Purpose |
|---|---|---|
| **gp2 / gp3** | SSD | General purpose |
| **io1 / io2** | SSD | High performance |
| **st1** | HDD | Frequently accessed data, cheaper |
| **sc1** | HDD | Infrequently accessed data, cheaper |
| **Magnetic (Standard)** | HDD | Previous generation |

### General Purpose — gp2 / gp3

- SSD
- General-purpose workloads
- Size mentioned: **1 GB – 16 TB**

### Provisioned IOPS — io1 / io2

- SSD
- High-performance workloads
- Size mentioned: **4 GB – 16 TB**
- More expensive
- IOPS can be configured.

**IOPS = Input/Output Operations Per Second**

### Throughput Optimized — st1

- HDD
- Frequently accessed data
- Size mentioned: **500 GB – 16 TB**

### Cold HDD — sc1

- HDD
- Infrequently accessed data
- Cheaper
- Size mentioned: **500 GB – 16 TB**

### Magnetic / Standard

- Previous-generation HDD
- Size mentioned: **1 GB – 1 TB**

---

# 4. IOPS

The class specifically discussed IOPS with EBS.

```text
IOPS
↓
Input / Output Operations Per Second
```

- **io1, io2, gp3** → IOPS can be configured.
- **gp2** → IOPS is based on the volume size and is not manually configurable in the same way.

The class notes the gp2 relationship as:

**1 GB : 3 IOPS**

---

# 5. Root Volume vs Additional Volume

An EC2 instance can have:

```text
EC2
 │
 ├── Root Volume
 │     └── OS
 │
 └── Additional Volume
       └── Application Data
```

### Root Volume

The class notes that root volumes support:

- gp2
- gp3
- io1
- io2
- Standard

Root volume does **not** support:

- st1
- sc1

### Additional Volumes

Additional volumes support **all the mentioned EBS types**.

---

# 6. Instance Store Volumes

Instance Store provides **temporary / ephemeral storage**.

Unlike EBS:

```text
Instance Store
↓
Temporary Storage
```

If the EC2 instance is **stopped and started**, the data is lost.

The class also notes that instance-store volumes are free.

---

# 7. EBS vs Instance Store

| Feature | EBS | Instance Store |
|---|---|---|
| Storage | Persistent | Temporary |
| Stop → Start | Data remains | Data lost |
| Reboot | Data remains | Data remains |
| Charge | Yes | Free |
| Storage type | EBS volume | Local instance storage |

### Simple diagram

```text
EBS:

EC2 ─────── EBS
             │
           Data
             │
        Stop + Start
             ↓
         Data remains


Instance Store:

EC2 ─── Instance Store
             │
           Data
             │
        Stop + Start
             ↓
          Data lost
```

---

# 8. EBS and Availability Zones

An important concept from the class:

**An EBS volume is associated with an Availability Zone.**

For example:

```text
AZ 1a                         AZ 1b

EC2                           EC2
 │                             │
EBS  ←────────── X ─────────→ EBS
```

You cannot directly move an EBS volume from one AZ to another.

You use a **Snapshot**.

---

# 9. Snapshots

A **Snapshot** is a point-in-time copy/backup of an EBS volume.

```text
EBS Volume
    ↓
 Snapshot
    ↓
EBS Volume
```

### Important points

- EBS snapshots are created from **EBS volumes**.
- You cannot directly attach a snapshot to EC2.
- First create an EBS volume from the snapshot.
- Then attach that volume to EC2.
- Snapshots are stored in **Amazon S3**.
- Snapshots are **regional**.
- Snapshots don't belong to a particular AZ.
- By default, snapshots are **private**.
- Snapshots can be copied to another region.
- Snapshots can be shared with another AWS account using its AWS Account ID.

---

# 10. Snapshot Incremental Backup

Snapshots are **incremental**.

Example:

```text
Volume
 └── abc

Snapshot 1
 └── abc

New data
 └── def

Snapshot 2
 └── abc + def
```

Only changed data needs to be backed up after the initial snapshot.

---

# 11. Snapshot → Volume

You cannot do:

```text
Snapshot ──X──> EC2
```

Instead:

```text
Snapshot
    ↓
Create EBS Volume
    ↓
Attach Volume
    ↓
EC2
```

---

# 12. Creating Snapshot While EC2 Is Running

The class specifically notes:

**You do not need to stop the EC2 instance to create an EBS snapshot.**

---

# 13. EBS Volume Encryption

The class notes:

```text
Not Encrypted → Not Encrypted
Encrypted     → Encrypted
Not Encrypted → Encrypted
```

An unencrypted volume can be copied as an encrypted volume using the appropriate **Copy** option.

Encryption keys are managed using:

**AWS KMS — Key Management Service**

```text
EBS
 ↓
Encryption
 ↓
KMS
 ↓
Encryption Keys
```

---

# 14. Moving EBS Volume from One AZ to Another

Example:

```text
AZ 1a                         AZ 1b

EC2                           EC2
 │                             │
EBS                            │
 │                             │
 ↓                             │
Snapshot                       │
 ↓                             │
Create Volume ─────────────────┘
        in AZ 1b
```

### Steps

```text
EBS Volume (AZ 1a)
       ↓
Create Snapshot
       ↓
Snapshot
       ↓
Create EBS Volume
       ↓
Select AZ 1b
       ↓
Attach Volume to EC2 in AZ 1b
```

This is how the class demonstrates moving a volume between Availability Zones.

---

# 15. Important EC2 Storage Behaviour

### EBS

```text
STOP + START → Data NOT LOST
REBOOT       → Data NOT LOST
TERMINATE    → Depends on "Delete on Termination"
```

### Instance Store

```text
STOP + START → Data LOST
REBOOT       → Data NOT LOST
```

---

# 16. Delete on Termination

When an EC2 instance is terminated, whether an EBS volume is deleted depends on the **Delete on Termination** setting.

### Root Volume

By default, the root volume generally has:

**Delete on Termination = enabled**

So terminating the EC2 instance deletes the root volume.

### Additional Volume

By default, the additional volume generally has:

**Delete on Termination = disabled**

So the additional volume remains after instance termination.

These settings can be changed according to the requirement.

---

## Day 23 — Complete Flow

```text
                    EC2 Storage
                         │
             ┌───────────┴───────────┐
             ↓                       ↓
          EBS Volume           Instance Store
             │                       │
        Persistent               Temporary
             │
     ┌───────┴────────┐
     ↓                ↓
  Root Volume     Additional Volume
     │
     ↓
   Snapshot
     │
     ├── Backup
     ├── Copy to another Region
     ├── Share with another account
     └── Create volume in another AZ
```

### Day 23 Key Points

- **EBS** → Persistent block storage.
- **Instance Store** → Temporary/ephemeral storage.
- **Snapshot** → Point-in-time backup of an EBS volume.
- **Snapshots are incremental.**
- Snapshot → **Create Volume → Attach to EC2**.
- EBS volume is tied to an **Availability Zone**.
- To move EBS between AZs → **Snapshot → New Volume in target AZ**.
- Snapshots are stored in **S3**.
- **KMS** manages encryption keys.
- **Delete on Termination** controls whether an EBS volume is deleted when EC2 is terminated.