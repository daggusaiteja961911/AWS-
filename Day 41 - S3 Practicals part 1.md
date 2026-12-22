# AWS Day 41 — S3 Practicals (Part 1)

Today’s class focused on **hands-on S3 practicals**, especially understanding **public, private, and different access configurations**.

---

## 1. Create an S3 Bucket

Basic flow:

```text
S3
 ↓
Create Bucket
 ↓
Choose Region
 ↓
Configure Access
 ↓
Create Bucket
```

---

## 2. Private Bucket

By default, S3 buckets are **private**.

```text
User
  X
  ↓
S3 Bucket
```

Only users/services with appropriate permissions can access the objects.

---

## 3. Public Bucket

A bucket/object can be configured for public access when required.

```text
Internet
   ↓
Public S3 Object
```

The practical demonstrated the difference between accessing a **private object** and a **public object**.

### Private

Without appropriate permission:

```text
Access → Denied
```

### Public

With public-read access:

```text
Internet
   ↓
Object
   ↓
Access Allowed
```

---

## 4. Block Public Access

S3 provides **Block Public Access** settings to prevent unintended public exposure.

```text
Block Public Access
        ↓
Prevent public access
```

The practical demonstrated how changing these settings affects whether an object can be accessed publicly.

---

## 5. Bucket Policy

A **Bucket Policy** is a resource-based policy attached to an S3 bucket.

It can control:

- Who can access the bucket
- What actions are allowed
- Which resources can be accessed

Example concept:

```text
User / Internet
       ↓
Bucket Policy
       ↓
S3 Bucket
```

---

## 6. IAM Permission vs Bucket Policy

Two important ways of controlling S3 access:

```text
IAM Policy
    ↓
IAM User / Role
    ↓
S3

Bucket Policy
    ↓
S3 Bucket
    ↓
Defines access
```

The practical compared different access scenarios using these permissions.

---

## 7. Object-Level Access

Access can also be considered at the **object level**.

```text
Bucket
 ├── file1.txt
 ├── file2.jpg
 └── file3.pdf
```

Different access policies can determine who can access particular objects.

---

## 8. S3 Access Difference

The practical demonstrated the basic difference:

| Access Type | Who can access? |
|---|---|
| **Private** | Authorized users/services |
| **Public** | Anyone allowed by the public configuration |
| **IAM-based access** | IAM user/role with required permissions |
| **Bucket Policy** | Access controlled through bucket resource policy |

---

## Day 41 — Key Points

- Created and configured **S3 buckets**.
- Practiced **Private vs Public** access.
- Tested **Block Public Access**.
- Practiced **Bucket Policies**.
- Compared **IAM permissions and Bucket Policies**.
- Tested access to **S3 objects** under different configurations.
- Understood how incorrect public settings can expose S3 data.