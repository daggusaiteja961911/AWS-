# AWS Day 46 — Amazon RDS

Today’s class covered **Amazon RDS (Relational Database Service)**, including **Read Replicas, Multi-AZ, Backups, Storage, and scaling**.

## 1. What is RDS?

**Amazon RDS** is a managed service for running relational databases on AWS.

It supports engines such as:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server
- Aurora

AWS manages much of the underlying infrastructure.

---

## 2. RDS Endpoint

Applications connect to an RDS database using:

```text
Hostname / Endpoint
Username
Password
Port Number
```

```text
Application
     ↓
RDS Endpoint
     ↓
Database
```

---

# 3. Read Replica

A **Read Replica** is a copy of the primary database used mainly for **read operations**.

```text
                 Reads
Application ───────────────→ Read Replica
                  │
                  │
                  ↓
             Primary DB
                  │
             Async Replication
                  ↓
             Read Replica
```

- Replication from primary to replica is **asynchronous**.
- Read replicas have their **own endpoints**.
- Applications should use the replica endpoint for read traffic.
- Writes are performed on the primary database.

Read replicas can be used to **increase read performance**.

---

## 4. Read Replica Locations

A Read Replica can be created:

- In another Availability Zone
- In another Region
- Across AWS accounts in supported configurations

The screenshot demonstrated a primary in **Mumbai** with replicas in other locations.

---

## 5. Promoting a Read Replica

A Read Replica can be promoted to become a **standalone database**.

```text
Read Replica
     ↓
Promote
     ↓
Standalone DB
```

---

# 6. Multi-AZ

**Multi-AZ** is primarily used for **High Availability**.

```text
             Primary
                │
          Synchronous
          Replication
                ↓
           Standby DB
```

If the primary fails:

```text
Primary Failure
      ↓
   Failover
      ↓
Standby becomes Primary
```

### Important

- Multi-AZ uses **synchronous replication**.
- It is designed for **availability**, not read scaling.
- The database endpoint remains the same after failover.
- Multi-AZ is generally more expensive.

---

# 7. Read Replica vs Multi-AZ

| Read Replica | Multi-AZ |
|---|---|
| Performance / read scaling | High availability |
| Asynchronous replication | Synchronous replication |
| Has separate endpoint | Same application endpoint after failover |
| Can serve read traffic | Standby is not used for normal reads |
| Can be promoted | Automatic failover |

---

# 8. RDS Backups

RDS supports:

### Automated Backups

Can be scheduled automatically.

### Manual Snapshots

Created manually when required.

```text
RDS
 ↓
Snapshot
 ↓
Backup / Restore
```

The screenshot notes that the default retention period is **7 days**, with a maximum of **35 days** for automated backups.

Manual snapshots don't use the automated-backup retention period and must be deleted manually.

---

# 9. RDS Encryption

RDS supports **encryption at rest**.

Encryption can cover:

- Database storage
- Automated backups
- Read replicas
- Snapshots

---

# 10. RDS Storage

RDS supports different storage types, such as:

```text
gp2
io1
```

Storage can also be configured with **storage autoscaling**.

Example:

```text
100 GB
  ↓
Automatically increase when required
  ↓
Maximum 1000 GB
```

---

# 11. Scaling RDS

### Scale Up

Increase the DB instance type/resources.

```text
t2.micro
   ↓
t2.large
```

The screenshot notes that changing the DB instance class may require the DB instance to be stopped/restarted depending on the operation.

### Storage Scaling

Storage can be increased automatically when configured for **storage autoscaling**.

---

# 12. RDS Networking & Security

RDS can be configured with:

- **VPC**
- **Subnets**
- **Security Groups**
- DB subnet groups

RDS instances are accessed through their database endpoint rather than direct OS-level access.

**RDP/SSH access to the RDS database instance itself is not available.**

---

# 13. Parameter Groups

**Parameter Groups** are used to configure database engine parameters.

```text
RDS
 ↓
Parameter Group
 ↓
Database Configuration
```

---

## Day 46 — Key Points

- **RDS** → Managed relational database service.
- Applications connect using **Endpoint + Username + Password + Port**.
- **Read Replica** → Read scaling/performance.
- Read Replica replication → **Asynchronous**.
- Read Replica has its **own endpoint**.
- Read Replica can be **promoted** to standalone DB.
- **Multi-AZ** → High availability.
- Multi-AZ replication → **Synchronous**.
- Multi-AZ provides **automatic failover**.
- Multi-AZ and Read Replica serve different purposes.
- RDS supports **automated backups and manual snapshots**.
- Automated backup retention → **1–35 days**.
- RDS supports **encryption, VPC, Security Groups, subnets, storage autoscaling and parameter groups**.