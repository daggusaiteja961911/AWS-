# AWS Day 44 — EFS Practicals

Today’s class focused on **Amazon EFS (Elastic File System)** practicals.

## 1. What is EFS?

**EFS** is a managed, elastic file system that can be mounted and shared across multiple EC2 instances.

```text
              EFS
            /     \
         EC2-1   EC2-2
```

Multiple EC2 instances can access the same files.

---

## 2. EFS vs EBS

| EFS | EBS |
|---|---|
| Shared file system | Block storage |
| Multiple EC2s can access it | Normally attached to one EC2 at a time |
| Uses NFS | Block device |
| Automatically grows/shrinks | Provisioned volume |
| Can span multiple AZs | Volume belongs to an AZ |

---

## 3. EFS Mounting

Basic practical flow:

```text
Create EFS
   ↓
Configure Network / Mount Targets
   ↓
Launch EC2
   ↓
Install EFS utilities
   ↓
Mount EFS
   ↓
Access shared files
```

---

## 4. Shared Storage Practical

Example:

```text
EC2-1 ─────┐
           ↓
          EFS
           ↑
EC2-2 ─────┘
```

If EC2-1 creates:

```text
/test/file.txt
```

EC2-2 can access the same file through the mounted EFS.

---

## 5. Security

EFS access is controlled using:

- **Security Groups**
- **IAM**
- **EFS file-system policies**

The EFS mount requires appropriate network connectivity and permissions.

### Day 44 — Key Points

- **EFS = Elastic File System**.
- Managed **shared file storage**.
- Multiple EC2 instances can mount the same EFS.
- EFS uses **NFS**.
- EFS can be accessed across multiple AZs.
- Storage automatically scales according to usage.
- Main practical: **Create → Configure → Mount → Share files between EC2 instances**.