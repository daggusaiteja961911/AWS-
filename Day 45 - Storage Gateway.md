# AWS Day 45 — Storage Gateway

Today’s class covered **AWS Storage Gateway** and practical implementation with **S3**.

## 1. What is Storage Gateway?

**AWS Storage Gateway** is a **hybrid cloud storage service** that connects **on-premises storage with AWS storage services**.

```text
On-Premises
     ↓
Storage Gateway
     ↓
AWS
 ├── S3
 ├── EBS
 └── Glacier
```

It allows on-premises applications to access AWS storage while maintaining a local gateway.

---

## 2. Types of Storage Gateway

### File Gateway

Provides file-based access using:

- **NFS**
- **SMB**

Data is stored in **Amazon S3**.

```text
On-Prem
   ↓ NFS / SMB
File Gateway
   ↓
S3
```

---

### Volume Gateway

Provides **block storage** to applications using **iSCSI**.

```text
Application
    ↓ iSCSI
Volume Gateway
    ↓
EBS / S3-backed storage
```

It also uses a local **cache** for frequently accessed data.

---

### Tape Gateway

Provides virtual tapes using **Virtual Tape Library (VTL)**.

```text
Backup Application
       ↓
Tape Gateway
       ↓
Glacier
```

---

## 3. Practical — File Gateway

The class practical followed approximately this flow:

```text
EC2
 ↓
Create Storage Gateway
 ↓
Choose File Gateway
 ↓
Configure Gateway
 ↓
Create S3 Bucket
 ↓
Create File Share
 ↓
Mount File Share from another EC2
 ↓
Create files
 ↓
Verify files in S3
```

---

## 4. Architecture from the Practical

```text
Linux EC2
    │
    │ NFS
    ↓
File Gateway
    │
    │
    ↓
S3 Bucket
```

Files created through the mounted file share are stored in the S3 bucket.

---

## 5. Cache Storage

The practical also configured additional storage as a **cache volume**.

```text
Application
    ↓
File Gateway
    ↓
Local Cache
    ↓
S3
```

Frequently accessed data can be served from the local cache.

---

## 6. Important Storage Mapping

| Gateway | Protocol | AWS Storage |
|---|---|---|
| **File Gateway** | NFS / SMB | S3 |
| **Volume Gateway** | iSCSI | AWS-backed block storage |
| **Tape Gateway** | iSCSI / VTL | S3 / Glacier |

### Day 45 — Key Points

- **Storage Gateway** → Hybrid storage between on-premises and AWS.
- **File Gateway** → File access → **S3**.
- **Volume Gateway** → Block storage → **iSCSI**.
- **Tape Gateway** → Virtual tapes → **Glacier**.
- File Gateway supports **NFS and SMB**.
- Practical: **EC2 → File Gateway → S3**.
- Created an S3 bucket and file share.
- Mounted the file share from Linux EC2.
- Created sample files and verified them in S3.
- **Cache volume** was configured for the gateway.