# AWS Day 47 — RDS Practicals

Today’s class focused on **complete hands-on practicals with Amazon RDS**.

## 1. Create RDS Database

Practiced creating an RDS database by configuring:

- Database engine
- DB instance class
- Storage
- VPC
- Subnet group
- Security Group
- Username & password

```text id="b0j1qz"
AWS Console
    ↓
RDS
    ↓
Create Database
    ↓
Configure
    ↓
RDS Instance
```

## 2. Connect to RDS

Used the **RDS endpoint** to connect the database from a client/application.

```text id="d7x9cq"
Client / EC2
      ↓
RDS Endpoint
      ↓
Database
```

## 3. Security Group

Configured the RDS Security Group to allow the required database port.

Example:

```text id="6kw3qh"
EC2
 ↓
Security Group
 ↓
RDS Security Group
 ↓
Database Port
```

Only required sources should be allowed.

## 4. Backup & Snapshot

Practiced:

- Automated backups
- Manual DB snapshots
- Restoring a database from a snapshot

```text id="0efm26"
RDS
 ↓
Snapshot
 ↓
Restore
 ↓
New RDS Instance
```

## 5. Read Replica

Created and tested a **Read Replica**.

```text id="5z1j1c"
Primary RDS
     │
     │ Async Replication
     ↓
Read Replica
```

Used the replica for read operations.

## 6. Multi-AZ

Practiced/configured **Multi-AZ** for high availability.

```text id="9b3b2s"
Primary DB
    │
    │ Synchronous
    ↓
Standby DB
```

Tested the concept of **failover**.

## 7. RDS Scaling

Practiced changing:

- DB instance class
- Storage configuration
- Storage autoscaling

```text id="6f0n1h"
Small Instance
      ↓
Larger Instance
```

## 8. RDS Configuration

Also worked with:

- Parameter Groups
- Option Groups
- Monitoring
- Database settings
- Endpoint
- Subnet Groups

### Day 47 — Key Points

- Created and configured an **RDS database**.
- Connected to RDS using its **endpoint**.
- Configured **Security Groups**.
- Practiced **backup and snapshot restore**.
- Created and tested **Read Replica**.
- Practiced **Multi-AZ and failover**.
- Practiced **RDS scaling and storage configuration**.
- Worked with **Parameter Groups, Option Groups and monitoring**.