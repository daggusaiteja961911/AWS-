# AWS Day 38 — Elastic Beanstalk Practicals & Deployment Strategies

Today’s class focused on **Elastic Beanstalk practicals**, **Blue-Green Deployment**, and different **deployment options**.

---

## 1. Elastic Beanstalk Practicals

Practiced deploying an application using **Elastic Beanstalk** and working with its environments.

Basic flow:

```text
Application Code
      ↓
Elastic Beanstalk
      ↓
Environment
      ↓
EC2 + ELB + Auto Scaling
```

---

# 2. Blue-Green Deployment

Blue-Green Deployment uses **two separate environments**.

```text
              Users
                ↓
             Blue
          Version 1
                ↓
             EC2s

             Green
          Version 2
                ↓
             EC2s
```

### Blue

The **current production version**.

### Green

The **new version** being tested/deployed.

After verifying Green:

```text
Users
  ↓
Green
  ↓
New Version
```

This reduces deployment risk and makes rollback easier.

---

# 3. All at Once

The new application version is deployed to **all instances at the same time**.

```text
Old Version
EC2  EC2  EC2
 ↓    ↓    ↓
      Update
 ↓    ↓    ↓
New Version
EC2  EC2  EC2
```

### Advantage
- Fast deployment.

### Disadvantage
- Application can have downtime during deployment.

---

# 4. Rolling Deployment

Instances are updated **in batches**.

```text
EC2 EC2 EC2 EC2
 ↓
Batch 1 → Update
 ↓
Batch 2 → Update
 ↓
Batch 3 → Update
```

Some instances continue serving the old version while others are updated.

---

# 5. Rolling with Additional Batches

Elastic Beanstalk launches **additional instances** for the deployment batches.

```text
Existing Instances
       ↓
Additional Instances
       ↓
Deploy New Version
       ↓
Replace / Update Existing
```

This helps maintain the required capacity during deployment.

---

# 6. Immutable Deployment

A new set of EC2 instances is created for the new application version.

```text
Old Environment
EC2 EC2 EC2
     ↓
New EC2 EC2 EC2
     ↓
Deploy New Version
     ↓
Verify
     ↓
Remove Old Instances
```

The existing instances remain unchanged during deployment.

---

# 7. Deployment Options — Comparison

| Option | Basic idea |
|---|---|
| **All at Once** | Update all instances together |
| **Rolling** | Update instances in batches |
| **Rolling with Additional Batches** | Use additional instances during batches |
| **Immutable** | Create a completely new set of instances |
| **Blue-Green** | Maintain separate environments and switch traffic |

---

## Day 38 — Key Points

- Practiced **Elastic Beanstalk deployment**.
- **Blue-Green** → Separate old and new environments.
- **All at Once** → Fast, but can cause downtime.
- **Rolling** → Update instances batch by batch.
- **Rolling with Additional Batches** → Maintains capacity using additional instances.
- **Immutable** → Creates new instances for the new version.
- Blue-Green provides a straightforward way to **test and switch to the new version and roll back if required**.