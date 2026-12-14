# AWS Day 32 — EBS Volumes & More Practical Tasks

Today’s practical continued with **EBS volumes, root volumes, additional volumes, snapshots, cross-region volumes, and Data Lifecycle Manager**.

---

## 1. Cross Task — Root & Additional Volumes

Work with both:

- **Root Volume**
- **Additional Volumes**

The practical involved working with volumes across different **Availability Zones**.

```text
EC2
 ├── Root Volume
 └── Additional Volume
```

---

## 2. Increase Root Volume Size

Increase the size of an existing **root EBS volume**.

```text
Existing Root Volume
        ↓
   Increase Size
        ↓
Larger Root Volume
```

---

## 3. Add Additional Volume

Create an additional EBS volume and attach it to an EC2 instance.

```text
EC2
 ├── Root Volume
 └── Additional EBS Volume
```

The practical also included making the additional volume available to the user.

---

## 4. Attach & Detach Volumes

The practical covered attaching and detaching both **root and additional volumes**.

Example:

```text
EC2-A
  │
  └── Root Volume
          ↓ Detach
          ↓
       EC2-B
          ↓
     Attach as Root
```

It also tested:

```text
EC2-A Root Volume
       ↓ Detach
       ↓
EC2-B
       ↓
Attach as Additional Volume
```

The practical specifically mentions doing this within the **same AZ**.

---

## 5. Lost PEM File Scenario

The practical asked:

> If the PEM file is lost, how do we login to the EC2?

The exercise uses the **root-volume detach/attach approach** to access and modify the required instance configuration.

```text
Original EC2
     ↓
Root Volume
     ↓ Detach
     ↓
New EC2
     ↓
Attach Volume
     ↓
Modify required configuration
```

---

## 6. Snapshot → Another Region → Volume

The practical also covered cross-region snapshot usage:

```text
Snapshot
  Mumbai Region
       ↓
     Copy
       ↓
Ireland Region
       ↓
Create Volume
       ↓
Attach to EC2
```

This demonstrates creating an EBS volume in another Region from a copied snapshot.

---

## 7. Extend Existing Linux Volume

Increase the size of an existing EBS volume attached to a **Linux EC2**.

```text
Existing Volume
      ↓
Increase Size
      ↓
Larger Volume
```

The practical was specifically to perform this on Linux.

---

## 8. Create New Additional Volume for Linux

Create a new EBS volume and attach it to the Linux EC2.

```text
Linux EC2
 ├── Root Volume
 └── New Additional Volume
```

---

## 9. Data Lifecycle Manager

Create a **Data Lifecycle Manager (DLM) policy** and verify whether snapshots are automatically created.

The practical specifically asks to:

- Check the **UTC time**
- Create a lifecycle policy
- Wait/check whether the snapshot is created
- Tag volumes properly
- Delete the policy afterward

```text
EBS Volume
     ↓
DLM Policy
     ↓
Automatic Snapshot
```

---

## 10. EC2 Image Builder

This was marked as **optional**.

The practical involved creating a **Golden AMI** using EC2 Image Builder.

```text
EC2 Image Builder
       ↓
   Components
       ↓
    Recipe
       ↓
   Pipeline
       ↓
  Golden AMI
```

After completing the exercise, the instructions say to delete the complete:

- Pipeline
- Recipes
- Configurations

---

# Day 32 — Tasks Covered

1. Cross-task with **root + additional volumes** across different AZs.
2. Increase **root volume size**.
3. Add an **additional EBS volume**.
4. Attach/detach root and additional volumes.
5. Practice the **lost PEM file** scenario.
6. Copy a **Mumbai snapshot → Ireland → create volume**.
7. Extend an existing **Linux volume**.
8. Create a new additional volume for Linux.
9. Create and test a **Data Lifecycle Manager policy**.
10. Terminate EC2 instances.
11. Delete additional volumes and lifecycle policies.
12. Optional: Create a **Golden AMI using EC2 Image Builder**.