# AWS Day 49 — DynamoDB

Today’s class covered **Amazon DynamoDB** and practicals, including **primary keys, sort keys, TTL, consistency, indexes, and capacity units**.

## 1. What is DynamoDB?

**DynamoDB** is a fully managed, **NoSQL key-value/document database**.

```text
DynamoDB
   ↓
Table
   ↓
Items (Rows)
   ↓
Attributes (Columns)
```

DynamoDB stores data in a **JSON-like document format**.

---

## 2. Table, Items & Attributes

Example:

```text
EmployeeTable

EmpNo | Name  | Phone      | Salary | Dept
1000  | Raja  | 978686787  | 30L    | IT
1001  | Rahul | 876867867  | 40L    | DevOps
```

- **Table** → EmployeeTable
- **Item** → Individual record
- **Attributes** → EmpNo, Name, Phone, Salary, Dept

---

## 3. Primary Key

Every DynamoDB table must have a **Primary Key**.

The primary key must uniquely identify an item.

### Partition Key

A single partition key can be used:

```text
EmpNo → Partition Key
```

Duplicate partition-key values are **not allowed** for a simple primary key.

---

## 4. Composite Primary Key

A composite key contains:

```text
Partition Key + Sort Key
```

Example:

```text
EmpNo → Partition Key
Phone → Sort Key
```

The **combination** of partition key + sort key must be unique.

Duplicate partition-key values can therefore exist when the sort-key values are different.

---

## 5. Sort Key

The **Sort Key is optional**.

```text
Simple Primary Key
= Partition Key

Composite Primary Key
= Partition Key + Sort Key
```

---

# 6. TTL — Time to Live

**TTL** automatically expires and removes items after a specified time.

Example:

```text
TTL = 25 days
       ↓
Item expires
       ↓
DynamoDB removes it
```

Useful for temporary/session data.

---

# 7. Consistency Models

DynamoDB provides two read consistency models.

### Eventually Consistent Read — ECR

This is the **default** read consistency.

Changes may take a short time to become visible across all copies.

### Strongly Consistent Read — SCR

Returns the most up-to-date data available after a successful write.

```text
Read
├── Eventually Consistent Read
└── Strongly Consistent Read
```

---

# 8. DynamoDB Streams

**DynamoDB Streams** captures changes made to items.

```text
DynamoDB
    ↓
DynamoDB Streams
    ↓
Change Record
    ↓
Lambda
```

It can capture:

- Old item
- New item
- Both old and new
- Keys only

A common use case is triggering a **Lambda function** when DynamoDB data changes.

---

# 9. LSI — Local Secondary Index

**LSI = Local Secondary Index**

Structure:

```text
Same Partition Key
+
Different Sort Key
```

Example:

```text
Primary:
EmpNo = Partition Key
Phone = Sort Key

LSI:
EmpNo = Partition Key
Salary = Sort Key
```

### Important

- LSI must be created **when the table is created**.
- It cannot later be added or removed.

---

# 10. GSI — Global Secondary Index

**GSI = Global Secondary Index**

Allows you to choose a different partition key and sort key.

```text
GSI
├── Different Partition Key
└── Different Sort Key
```

### Important

- GSI can be created after the table is created.
- GSI can be modified or deleted later.

---

# 11. LSI vs GSI

| LSI | GSI |
|---|---|
| Same partition key | Can have different partition key |
| Different sort key | Can have different sort key |
| Created with table | Can be created later |
| Cannot be deleted/modified later | Can be modified/deleted |

Indexes improve **query performance and data retrieval flexibility**.

---

# 12. Provisioned Capacity

The screenshot covered:

### RCU — Read Capacity Unit

Controls read capacity.

### WCU — Write Capacity Unit

Controls write capacity.

```text
Provisioned Capacity
├── RCU → Read
└── WCU → Write
```

The class notes:

```text
1 RCU = 1 strongly consistent read/sec for 4 KB
1 WCU = 1 write/sec for 1 KB
```

For eventually consistent reads, **1 RCU provides 2 reads/sec for 4 KB**.

---

## Day 49 — Key Points

- **DynamoDB** → Managed NoSQL database.
- Data is stored as **tables → items → attributes**.
- **Partition Key** → Mandatory.
- **Sort Key** → Optional.
- **Composite Key** → Partition Key + Sort Key.
- **TTL** → Automatically expires items.
- **ECR** → Eventually Consistent Read.
- **SCR** → Strongly Consistent Read.
- **DynamoDB Streams** → Captures item changes.
- **LSI** → Same partition key + different sort key.
- **GSI** → Can use different partition and sort keys.
- **LSI** must be created with the table.
- **GSI** can be created/modified/deleted later.
- **RCU** → Read Capacity Unit.
- **WCU** → Write Capacity Unit.