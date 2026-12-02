# AWS Day 28 — EC2 Practical

Today’s practical focused on different **EC2 management and configuration options**.

---

## 1. EC2 Global View

**EC2 Global View** allows you to view EC2 resources across **multiple AWS Regions** from one place.

Instead of opening each Region separately:

```text
EC2 Global View
      │
 ┌────┼────┬────┐
 ↓    ↓    ↓    ↓
US   India Europe Asia
EC2  EC2   EC2   EC2
```

You can get a centralized view of EC2 resources across Regions.

---

# 2. EC2 Events

EC2 **Events** show scheduled events that may affect your instances.

Examples include:

- Scheduled maintenance
- Instance retirement
- Reboot-related events
- Other AWS-scheduled actions

```text
AWS
 ↓
Scheduled Event
 ↓
EC2 Instance
 ↓
Notification / Action
```

You can check events from the EC2 console.

---

# 3. EC2 Tags

**Tags** are key-value pairs used to identify and organize AWS resources.

Example:

```text
Key        Value
----------------------
Name       WebServer
Environment Production
Team       Backend
Project    Ecommerce
```

```text
EC2
 ↓
Tags
 ├── Name = WebServer
 ├── Environment = Production
 └── Team = Backend
```

### Why Tags are useful

- Identify resources
- Organize resources
- Filter resources
- Track projects/environments
- Help with cost management

---

# 4. EC2 Limits

AWS places **service quotas/limits** on EC2 resources.

Examples can include limits related to:

- Number of EC2 instances
- Instance types
- Elastic IP addresses
- EBS resources
- Other EC2-related resources

You can view these limits from the EC2 console.

```text
EC2
 ↓
Limits / Service Quotas
 ↓
Current usage
 ↓
Maximum allowed
```

If you require a higher quota, you can request an increase where AWS allows it.

---

# 5. Instance Types

EC2 provides many **instance types**, designed for different workloads.

Main categories:

```text
EC2 Instance Types
       │
       ├── General Purpose
       ├── Compute Optimized
       ├── Memory Optimized
       ├── Storage Optimized
       └── Accelerated Computing
```

### General Purpose

Balanced:

```text
CPU + Memory + Networking
```

Used for general applications.

### Compute Optimized

More CPU performance.

Used for CPU-intensive applications.

### Memory Optimized

More memory.

Used for memory-intensive applications.

### Storage Optimized

Optimized for high storage performance.

### Accelerated Computing

Uses accelerators such as GPUs for specialized workloads.

---

# 6. Launch Templates

A **Launch Template** stores the configuration required to launch EC2 instances.

It can contain:

- AMI
- Instance type
- Key pair
- Security Groups
- EBS configuration
- Network configuration
- User Data
- Tags

```text
Launch Template
       │
       ├── AMI
       ├── Instance Type
       ├── Key Pair
       ├── Security Group
       ├── Storage
       ├── User Data
       └── Tags
                ↓
            EC2 Instance
```

### Why Launch Templates?

Instead of repeatedly entering the same EC2 configuration, you can reuse the template.

They are especially useful with **Auto Scaling Groups**.

```text
Launch Template
       ↓
      ASG
       ↓
 ┌─────┼─────┐
 EC2   EC2   EC2
```

---

# 7. AMI — Amazon Machine Image

An **AMI** is a template used to launch EC2 instances.

```text
AMI
 ↓
EC2
```

A custom AMI can contain:

- Operating System
- Installed applications
- Configurations
- EBS volume information

Example:

```text
EC2
 ├── Linux
 ├── Java
 ├── Tomcat
 └── Application
        ↓
    Create AMI
        ↓
   Custom AMI
        ↓
 ┌──────┼──────┐
 EC2    EC2    EC2
```

This allows you to launch multiple EC2 instances with the same configuration.

---

# 8. Launch Template vs AMI

These are different:

| AMI | Launch Template |
|---|---|
| Machine image/template | EC2 launch configuration |
| Contains OS/app/configuration image | Defines how EC2 should be launched |
| Used to create an EC2 base | Can reference an AMI |
| Example: Custom Linux + Java + Tomcat | AMI + instance type + SG + key + User Data |

### Together

```text
             Launch Template
                    │
          ┌─────────┴─────────┐
          │                   │
         AMI          Other Configuration
          │           Instance Type
          │           Security Group
          │           Key Pair
          │           User Data
          │
          └─────────┬─────────┘
                    ↓
                EC2 Instance
```

---

# Day 28 — Key Points

- **EC2 Global View** → View EC2 resources across multiple Regions.
- **Events** → View scheduled events affecting EC2.
- **Tags** → Key-value pairs for organizing and identifying resources.
- **Limits** → View EC2 resource/service quotas.
- **Instance Types** → Different compute configurations for different workloads.
- **Launch Template** → Reusable EC2 launch configuration.
- **AMI** → Image/template containing the base EC2 configuration.
- **Launch Template + AMI** → Used together to consistently launch EC2 instances.