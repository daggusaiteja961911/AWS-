# AWS Day 39 — S3 Deep Dive (Part 1)

Today’s class covered **Amazon S3 fundamentals and Versioning**.

## 1. What is S3?

**S3 = Simple Storage Service**

S3 is **object-based storage**.

```text
S3
 └── Bucket
      └── Object (File)
```

- **Bucket** → Container for objects.
- **Object** → File stored in S3.
- **Key** → Name of the object.

---

## 2. Important S3 Concepts

- You can upload, download and access files from S3.
- Files stored in S3 **cannot be executed**.
- You cannot install an OS or database in S3.
- S3 cannot be attached to an EC2 instance like an EBS volume; EC2 can access S3 through appropriate permissions/tools.
- S3 supports **static website hosting**.
- S3 is **serverless**.
- S3 provides effectively unlimited storage.

---

## 3. S3 is Global, Buckets are Regional

S3 is a global service, but every bucket is created in a specific AWS Region.

Example:

```text
Bucket 1 → Mumbai
Bucket 2 → Ireland
```

### Bucket names

- Bucket names must be **globally unique**.
- You can create buckets in different Regions.
- Buckets cannot be nested inside other buckets.
- Objects can be organized using prefixes such as folders/sub-folders.

---

## 4. S3 Object Structure

Example:

```text
Photos/Puppy.jpg
```

Here:

```text
Photos/       → Prefix / folder-like structure
Puppy.jpg     → Object
```

The screenshot also showed the S3 URL structure containing:

```text
Bucket name + Region + Object
```

---

# 5. S3 WORM Model

S3 follows the concept of:

**WORM = Write Once, Read Many**

```text
Write
  ↓
Store
  ↓
Read many times
```

---

# 6. S3 Versioning

**Versioning** keeps multiple versions of an object in the same bucket.

Example:

```text
Puppy.jpg
   │
   ├── v1
   ├── v2
   └── v3  ← Latest
```

If you upload/update the same object again, S3 can maintain its previous versions.

---

## 7. Version ID

Each version has a **unique Version ID**.

```text
Puppy.jpg
 ├── v1
 ├── v2
 └── v3
```

Versioning is enabled at the **bucket level**, while versions are associated with individual objects.

---

# 8. Versioning as a Backup/Recovery Mechanism

Versioning can help recover previous versions of objects.

Example:

```text
v1 → v2 → v3
          ↓
       Latest
```

If the latest version is unwanted, an earlier version can be restored by making it the current object version.

---

# 9. Delete Marker

When versioning is enabled and you delete an object, S3 creates a **Delete Marker** instead of permanently removing the existing versions.

```text
Puppy.jpg
 ├── v1
 ├── v2
 └── Delete Marker
```

The object appears deleted, but previous versions remain.

### Restore

Remove the **Delete Marker**:

```text
Delete Marker
      ↓
   Remove
      ↓
Previous object becomes accessible
```

---

# 10. Versioning States

The screenshot covered:

```text
Enabled
   ↓
Suspended
```

### Enabled

New versions are created when objects are updated.

### Suspended

Versioning stops creating new versions for subsequent updates, but **existing versions remain**.

The existing version history is not automatically deleted.

---

# 11. Important Versioning Points

- Versioning is **not enabled by default**.
- Once enabled, you cannot return the bucket to an unversioned state; you can only **suspend** versioning.
- Version IDs are unique.
- Versioned objects can be downloaded individually.
- Versioning can increase storage usage and therefore cost.
- A Delete Marker can be removed to restore an object.
- A Delete Marker itself cannot be downloaded as an object version.

---

# 12. S3 Object Size

The class also covered S3 object-size concepts:

```text
Minimum object size → 0 bytes
Maximum object size → 5 TB
```

You can store an effectively unlimited number of objects.

For a **single PUT upload**, the screenshot mentions a maximum of **5 GB**.

For larger objects, use **Multipart Upload (MPU)**.

```text
Large File
    ↓
Multipart Upload
 ┌──┬──┬──┬──┐
 ↓  ↓  ↓  ↓
Part Part Part Part
 └──┴──┴──┴──┘
       ↓
     S3 Object
```

The class noted AWS recommends Multipart Upload when objects are **over 100 MB**.

---

## Day 39 — Key Points

- **S3 = Simple Storage Service**
- S3 is **object-based storage**.
- **Bucket → Object → Key**
- Buckets are **regional** and bucket names are globally unique.
- S3 supports **static website hosting**.
- S3 follows the **WORM** concept.
- **Versioning** maintains multiple object versions.
- Versioning is **bucket-level**.
- **Delete Marker** makes a versioned object appear deleted.
- Removing the Delete Marker can restore the object.
- Versioning can be **Enabled** or **Suspended**.
- Existing versions remain when versioning is suspended.
- S3 object maximum size → **5 TB**.
- Large uploads can use **Multipart Upload**.