# AWS Day 31 — EBS Volumes, Snapshots & AMIs

Today’s practical focused on **EBS Volumes, Snapshots, AMIs/Images, encryption, copying, sharing, and lifecycle management**.

---

## 1. Images & EBS Sections

The practical covered:

```text
EC2
 │
 ├── Images
 │    ├── AMIs
 │    └── AMI Catalog
 │
 └── Elastic Block Store (EBS)
      ├── Volumes
      ├── Snapshots
      └── Lifecycle Manager
```

---

# 2. Create an Image from EC2

The practical:

```text
Windows EC2
    ↓
Login
    ↓
Create files / Install software
    ↓
Create Image
    ↓
AMI
```

The purpose is to create an image containing the configured EC2 environment.

---

# 3. Copy AMI to Another Region

The practical tested copying an AMI to another **Ireland Region**.

```text
Region A
   ↓
AMI
   ↓ Copy
Region B
   ↓
AMI
```

After verifying the copied AMI, the practical asks to **delete the original AMI** in the Ireland Region.

---

# 4. Encrypt an Image

The practical tested AMI encryption using the **Copy** option.

```text
AMI
 ↓
Copy
 ↓
Enable Encryption
 ↓
Create encrypted AMI
 ↓
Launch EC2
 ↓
Login / Verify
```

---

# 5. Copy Encrypted AMI

The practical also asked to test:

```text
Encrypted AMI
      ↓
Copy to same Region
      ↓
Copy to another Region
```

The instructor specifically marked this as a practical question to verify.

---

# 6. Copy Snapshot to Another Region

A snapshot can be copied to another Region.

```text
Snapshot
   ↓
Copy
   ↓
Another Region
   ↓
Snapshot
```

After verifying it, the practical asks to delete the copied snapshot.

---

# 7. Encrypt and Share Snapshot

The practical asks to test:

```text
Snapshot
   ↓
Encrypt
   ↓
Share with another AWS Account
```

This is to understand the interaction between **EBS encryption and cross-account sharing**.

---

# 8. Share AMI and Snapshot

The practical asks to try sharing:

```text
AMI       → Another AWS Account
Snapshot  → Another AWS Account
```

This demonstrates AWS resource sharing between accounts.

---

# 9. Create an Image from Snapshot

The practical also covered:

```text
Snapshot
    ↓
Create Image
    ↓
AMI
```

So an EBS snapshot can be used as the basis for creating an image.

---

# 10. Delete Snapshot First, Then AMI

The instructor asked to test:

```text
Snapshot
   ↓
Delete Snapshot
   ↓
Delete AMI
```

The purpose is to observe what happens when the underlying snapshot is deleted before the AMI.

---

# 11. Delete AMI First, Then Snapshot

The reverse scenario was also tested:

```text
AMI
 ↓
Delete AMI
 ↓
Delete Snapshot
```

This helps understand the relationship between an **AMI and its underlying snapshots**.

---

# 12. Archive Snapshot

The practical also covered **snapshot archiving**.

```text
Snapshot
   ↓
Archive
   ↓
Archived Snapshot
   ↓
Restore
   ↓
Snapshot
```

The purpose is to understand how an older snapshot can be archived and restored when needed.

---

# 13. EBS Lifecycle Manager

The class also mentioned **Lifecycle Manager**.

It can be used to automate the management of EBS snapshots.

```text
EBS Volume
    ↓
Lifecycle Manager
    ↓
Automatic Snapshots
    ↓
Retention / Lifecycle
```

This reduces the need to manually create and manage recurring snapshots.

---

# 14. AMI Catalog

The **AMI Catalog** section was also discussed as part of the Images section.

```text
Images
  ↓
AMI Catalog
  ↓
Available AMIs
  ↓
Select / Launch
```

---

# Day 31 — Key Points

- **EBS Volume** → Block storage attached to EC2.
- **Snapshot** → Point-in-time backup of an EBS volume.
- **AMI** → Image/template used to launch EC2.
- Create an **AMI from an EC2 instance**.
- Copy AMIs between **Regions**.
- Test **AMI encryption** using the Copy option.
- Copy snapshots to another Region.
- Test **AMI and Snapshot sharing** with another AWS account.
- Create an **AMI from a snapshot**.
- Test deleting **Snapshot → AMI** and **AMI → Snapshot**.
- **Snapshot Archive** → Archive and restore snapshots.
- **EBS Lifecycle Manager** → Automates snapshot lifecycle management.
- **AMI Catalog** → Browse available AMIs.