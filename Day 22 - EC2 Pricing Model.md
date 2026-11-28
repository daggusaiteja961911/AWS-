# AWS Day 22 — EC2, Pricing Models & Instance Types

Today’s class focused on **Amazon EC2**, its pricing models, instance types, scalability, tenancy, and burstable performance.

---

## 1. EC2 — Elastic Compute Cloud

**EC2 = Elastic Compute Cloud**

EC2 is an AWS web service that provides **resizable compute capacity in the cloud**.

```text
AWS
 ↓
EC2
 ↓
Virtual Servers (Instances)
```

### Important points

- EC2 is **Regional**.
- EC2 servers are called **Instances**.
- You can increase or decrease compute capacity according to your requirement.
- EC2 follows **pay-as-you-use** pricing.

---

# 2. EC2 Scalability

EC2 provides:

### Scale Up

Increase the capacity of an instance.

Example:

```text
t2.small
   ↓
t2.large
```

### Scale Down

Decrease the capacity of an instance.

```text
t2.large
   ↓
t2.small
```

The instance type can be changed when required.

---

# 3. EC2 Pricing Models

The class discussed these pricing models:

```text
EC2 Pricing
    │
    ├── On-Demand
    ├── Reserved
    ├── Spot
    ├── Savings Plans
    └── Dedicated Host
```

---

## 4. On-Demand Instances

You pay for the compute capacity you use.

Characteristics:

- Hourly pricing
- No long-term commitment
- No upfront payment
- Suitable when usage is unpredictable

```text
Start Instance
      ↓
Use Instance
      ↓
Pay for Usage
```

---

# 5. Reserved Instances

Reserved Instances are suitable when you have **predictable usage**.

The class mentioned:

- 1-year or 3-year commitment
- Upfront payment can be full or partial
- Around **75% discount** compared with the hourly price

### Types mentioned

**Standard RI**

- Around 75% discount

**Convertible RI**

- Allows changing the instance capacity/type during the reservation

**Scheduled RI**

- Reserve capacity for a specific schedule such as a day, week, or month.

---

# 6. Savings Plans

**Savings Plans** provide discounted pricing in exchange for a commitment to a certain amount of usage.

They are another option for reducing EC2 costs when usage is predictable.

---

# 7. Spot Instances

Spot Instances use AWS's available unused capacity.

The class described them as:

- Bidding/auctioning concept
- Huge capacity available at cheaper prices
- Up to around **90% discount**

Spot Instances are useful when workloads can tolerate interruption.

---

# 8. Dedicated Host

A **Dedicated Host** provides a physical server dedicated to a single customer.

```text
Shared:
Host Machine
 ├── EC2
 └── EC2

Dedicated:
Host Machine
 └── EC2
```

### Tenancy

**Shared tenancy**

Multiple customers can share the underlying physical host.

**Dedicated tenancy**

The physical host is dedicated to one customer.

---

# 9. EC2 Instance Families

Different applications require different types of resources.

### General Purpose

Balanced CPU, memory and networking.

```text
General Instances
→ General-purpose applications
```

### Memory Optimized

For applications requiring more memory.

```text
Memory Instances
→ More RAM
```

### Compute Optimized

For applications requiring more CPU.

```text
CPU Instances
→ More CPU
```

### Storage Optimized

For applications requiring high storage performance/capacity.

```text
Storage Instances
→ More storage
```

### GPU Instances

For graphics and heavy computational workloads.

```text
GPU Instances
→ Graphics / heavy processing
```

---

# 10. Instance Families and Types

The instructor used the **T2 family** as an example.

```text
t2.nano    → 0.5 GB RAM, 1 vCPU
t2.micro   → 1 GB RAM, 1 vCPU
t2.small   → 2 GB RAM, 2 vCPU
t2.medium  → 4 GB RAM, 4 vCPU
t2.large   → 8 GB RAM
t2.xlarge  → 16 GB RAM
```

The important idea is:

**An instance family contains different instance sizes/types.**

---

# 11. Changing Instance Type

Example:

```text
t2.small
   ↓
t2.large
```

Changing the instance type increases the available resources.

The class notes that you should **stop the EC2 instance before changing its instance type**.

The data stored on the instance is not lost merely because the instance type is changed.

---

# 12. Burstable Performance Instances

Some EC2 instances provide **burstable performance**.

Example:

```text
t2.micro
1 GB RAM
1 vCPU
```

They use **CPU Credits**.

```text
Normal usage
     ↓
CPU Credits accumulate
     ↓
CPU requirement increases
     ↓
Burst performance
```

This allows the instance to temporarily provide higher CPU performance.

The class specifically discussed **T2 and T3** as burstable-performance instance types.

---

# 13. CPU Credits

CPU credits are used by burstable instances when they need to temporarily use more CPU performance.

Example from the class:

```text
t2.micro
   ↓
1 GB RAM
1 vCPU
   ↓
CPU Credits
   ↓
Temporary higher CPU performance
```

The amount of CPU credit/performance depends on the instance type.

---

# 14. Important EC2 Billing Controls

The instructor highlighted:

```text
Launch  → Running → Bill
Stop    → No compute bill
Start   → Running again
Reboot  → Restart instance
Terminate → Destroy instance
```

### Important distinction

**Stop ≠ Terminate**

- **Stop** → Instance is shut down and can be started again.
- **Terminate** → Instance is deleted/destroyed.

---

# 15. Day 22 — Overall Picture

```text
                    EC2
                     │
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
   Pricing       Instance       Tenancy
   Models         Types
       │             │             │
       ├─ On-Demand  ├─ General    ├─ Shared
       ├─ Reserved   ├─ Memory     └─ Dedicated
       ├─ Spot       ├─ Compute
       └─ Savings    ├─ Storage
          Plans      └─ GPU
                     │
                     ↓
               Scalability
                     │
                Scale Up/Down
```

### Day 22 Key Points

- **EC2** → Virtual servers in AWS.
- **Instance** → A virtual server running on EC2.
- **On-Demand** → No long-term commitment.
- **Reserved** → Long-term commitment for discounted pricing.
- **Spot** → Cheaper unused AWS capacity.
- **Savings Plan** → Discount through usage commitment.
- **Dedicated Host** → Physical host dedicated to one customer.
- **Instance Family** → Defines the resource specialization.
- **Instance Type/Size** → Defines the capacity within a family.
- **CPU Credits** → Used by burstable instances for temporary higher CPU performance.
- **Stop** → Shut down temporarily.
- **Terminate** → Destroy the instance.