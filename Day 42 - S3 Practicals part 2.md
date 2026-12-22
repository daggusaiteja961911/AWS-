# AWS Day 42 — S3 Practicals (Part 2)

Today’s class continued **S3 practicals**, mainly covering **CORS and additional S3 access/configuration concepts**.

## 1. CORS

**CORS = Cross-Origin Resource Sharing**

It allows a web application from one origin to access resources from another origin.

```text
Browser / Web App
       ↓
     CORS
       ↓
      S3
       ↓
   Object
```

Example:

```text
Website A
   ↓
Requests image/file
   ↓
S3 Bucket
```

Without an appropriate CORS configuration, the browser may block the cross-origin request.

---

## 2. CORS Configuration

CORS rules can specify:

- Allowed origins
- Allowed methods
- Allowed headers
- Exposed headers
- Max age

Example:

```text
Allowed Origin → https://example.com
Allowed Method → GET
```

---

## 3. Public vs Private Access

Practiced accessing S3 objects with different configurations:

```text
Private Object
     ↓
Authorized User/Role
     ↓
Access

Public Object
     ↓
Internet
     ↓
Access
```

---

## 4. Bucket Policy

Practiced using **Bucket Policies** to control access to S3 resources.

```text
Bucket Policy
      ↓
S3 Bucket
      ↓
Objects
```

---

## 5. IAM-Based Access

Also practiced access through **IAM users/roles** with appropriate S3 permissions.

```text
IAM User/Role
      ↓
IAM Policy
      ↓
S3
```

---

## 6. S3 Object Access

Practiced different ways of accessing objects:

- AWS Console
- Object URL
- Authorized access
- Public access
- CORS-based browser access

---

### Day 42 — Key Points

- Continued **S3 practicals**.
- **CORS** allows controlled cross-origin browser access.
- CORS configuration can specify **origins, methods, headers**, etc.
- Practiced **public and private object access**.
- Practiced **Bucket Policies**.
- Practiced **IAM-based S3 access**.
- Understood how browser-based access to S3 differs from normal authorized S3 access.