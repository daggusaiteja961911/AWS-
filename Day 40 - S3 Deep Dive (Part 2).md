# AWS Day 40 — S3 Deep Dive (Part 2)

Today’s class continued the **deep dive into Amazon S3**, covering **Storage Classes, Lifecycle Management, Logs, CORS, Replication, Encryption, Pre-Signed URLs, and Data Consistency**.

---

# 1. S3 Storage Classes

While uploading an object to S3, a **Storage Class** can be selected.

### S3 Standard

Used for **frequently accessed data**.

- Default storage class
- General purpose
- No retrieval charges
- Availability: **99.99%**
- Durability: **11 9's**
- Minimum object size: **0 bytes**

---

### S3 Intelligent-Tiering

Used when **access patterns are unknown or changing**.

- Automatic movement between access tiers
- Availability: **99.9%**
- Durability: **11 9's**
- Minimum duration: **30 days**

---

### S3 Standard-IA

**IA = Infrequent Access**

Used for data that is accessed less frequently.

- Retrieval charges apply
- Rapid access
- Availability: **99.9%**
- Durability: **11 9's**
- Minimum object size: **128 KB**
- Minimum duration: **30 days**

---

### S3 One Zone-IA

Used for **infrequently accessed, non-critical data**.

- Stored in one Availability Zone
- Retrieval charges apply
- Cheaper than Standard-IA
- Minimum object size: **128 KB**
- Minimum duration: **30 days**

---

### S3 Glacier

Used mainly for **archiving purposes**.

Retrieval options discussed:

```text
Expedited → 1–5 minutes
Standard  → 3–5 hours
Bulk      → 5–12 hours
```

The class also covered:

```text
Vault
  ↓
Container of Archives

Archive
  ↓
Object / Archive
```

Minimum duration discussed: **90 days**.

---

### S3 Glacier Deep Archive

Used for long-term archival data.

Minimum duration discussed: **180 days**.

---

# 2. S3 Lifecycle Management

**Lifecycle Management** automatically moves objects between storage classes or deletes them based on rules.

```text
S3 Object
   ↓
Standard
   ↓
IA
   ↓
Glacier
   ↓
Delete
```

A lifecycle rule can be applied to:

- Entire bucket
- Specific prefix

Example from the class:

```text
Standard
   ↓ 30 days
IA
   ↓ 60 days
Glacier
   ↓
Delete after 365 days
```

Lifecycle rules can also apply to:

- Current versions
- Previous versions

---

# 3. S3 Object Lock

The class also discussed **Object Lock**.

It can be used to prevent objects from being permanently deleted or modified for a specified period.

```text
Object
  ↓
Object Lock
  ↓
Protected for certain period
```

---

# 4. S3 Logging

The class covered two approaches for monitoring/access logging.

### CloudTrail

Used for **object-level/API activity**.

```text
S3 Activity
    ↓
CloudTrail
    ↓
Logs
```

### Server Access Logs

Used to understand **who is accessing the bucket**.

Example:

```text
Movies Bucket
     ↓
Server Access Logs
     ↓
moviebktaccesslogs
```

The screenshot shows logs being stored in another bucket.

---

# 5. Athena

The class mentioned **Amazon Athena** for analyzing S3 logs.

```text
S3 Logs
   ↓
Athena
   ↓
Analyze logs directly
```

---

# 6. CORS

**CORS = Cross-Origin Resource Sharing**

The practical/theory showed a browser application accessing an S3 object from another origin.

```text
Browser
   ↓
Application
   ↓
S3
   ↓
Puppy.jpg
```

The class noted that **CORS is not enabled by default**.

CORS configuration allows controlled access to S3 resources from applications running on different origins.

---

# 7. Replication

S3 supports:

### CRR — Cross-Region Replication

Replicates objects between different AWS Regions.

```text
Mumbai
  ↓
CRR
  ↓
Tokyo
```

### SRR — Same-Region Replication

Replicates objects within the same AWS Region.

```text
Bucket A
   ↓
SRR
   ↓
Bucket B
```

The class covered that replication can also be performed **across AWS accounts**.

### Important

**Versioning is mandatory for S3 replication.**

Replication is configured at the **bucket level** using a replication rule.

---

# 8. S3 Encryption

Encryption was divided into two categories.

## Encryption in Transit

Data is encrypted while moving between systems.

```text
Client
  ↓
HTTPS
  ↓
S3
```

---

## Encryption at Rest

Data is encrypted while stored in S3.

The class discussed three Server-Side Encryption options:

### SSE-S3

Uses an **AWS-managed key**.

### SSE-KMS

Uses an **AWS KMS key**.

### SSE-C

Uses a **customer-provided key**.

```text
S3 Encryption
     │
     ├── SSE-S3
     ├── SSE-KMS
     └── SSE-C
```

---

# 9. Client-Side Encryption

With **Client-Side Encryption**, encryption is handled by the customer before the data is uploaded to S3.

```text
Client
 ↓
Encrypt
 ↓
S3
```

---

# 10. HTTPS & AWS Certificate Manager

The class mentioned **AWS Certificate Manager (ACM)** for generating/managing HTTPS certificates.

```text
ACM
 ↓
HTTPS Certificate
 ↓
Secure Application
```

---

# 11. Pre-Signed URL

A **Pre-Signed URL** provides temporary access to an S3 object.

```text
S3 Object
   ↓
Pre-Signed URL
   ↓
User
```

The URL is valid only for a **specified period of time**.

Useful when you want to give temporary access without making the object publicly accessible.

---

# 12. S3 Data Consistency

The class discussed two consistency models:

### Read-after-Write Consistency

For **PUTs of new objects**:

```text
PUT Object
    ↓
Immediately Read
    ↓
New Object
```

### Eventually Consistent Operations

The screenshot specifically mentioned:

- Overwrites of PUTs
- DELETEs

---

# Day 40 — Key Points

- **S3 Storage Classes** → Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier, Deep Archive.
- **Lifecycle Management** → Automatically transition or delete objects.
- Lifecycle rules can target the **whole bucket or a prefix**.
- **Object Lock** → Protect objects for a specified period.
- **CloudTrail** → Object/API activity logging.
- **Server Access Logs** → Track bucket access.
- **Athena** → Analyze S3 logs.
- **CORS** → Allows controlled cross-origin access.
- **CRR** → Cross-Region Replication.
- **SRR** → Same-Region Replication.
- Replication requires **Versioning**.
- Encryption → **In Transit** and **At Rest**.
- SSE → **SSE-S3, SSE-KMS, SSE-C**.
- **Pre-Signed URL** → Temporary access to an S3 object.
- **ACM** → HTTPS certificates.
- S3 consistency concepts → **Read-after-write** and **eventual consistency** as discussed in the class.