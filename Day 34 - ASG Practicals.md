# AWS Day 34 — Auto Scaling Group (ASG) Practicals

Today’s practical focused on **Auto Scaling Groups (ASG)** and automatically managing EC2 instances.

> **Note:** ASG means **Auto Scaling Group**, not Amazon Security Group.

---

## 1. Create Auto Scaling Group

Basic flow:

```text
Launch Template
       ↓
Auto Scaling Group
       ↓
EC2 Instances
```

The ASG uses the **Launch Template** to create EC2 instances.

---

## 2. Configure ASG

Important settings:

```text
Minimum Capacity  → Minimum EC2 instances
Desired Capacity  → Required/current EC2 instances
Maximum Capacity  → Maximum EC2 instances
```

Example:

```text
Minimum  = 2
Desired  = 2
Maximum  = 4
```

---

## 3. Availability Zones

Configure the ASG to use subnets from multiple AZs.

```text
             ASG
          /       \
       AZ-1       AZ-2
        ↓           ↓
       EC2         EC2
```

This improves availability.

---

## 4. Attach Load Balancer

The ASG can be associated with the **Target Group** used by the ALB.

```text
             ALB
              ↓
        Target Group
              ↓
             ASG
          ↙       ↘
       EC2-1     EC2-2
```

When ASG launches a new instance, it can automatically become part of the load-balanced application.

---

## 5. Health Check

ASG can monitor instance health.

```text
EC2
 ↓
Health Check
 ↓
Unhealthy
 ↓
ASG terminates instance
 ↓
Launches replacement EC2
```

This helps maintain the desired number of healthy instances.

---

## 6. Manual Scaling

Change the desired capacity manually.

Example:

```text
Desired = 2
     ↓
Change to 4
     ↓
ASG launches 2 more EC2s
```

---

## 7. Scale Out / Scale In

### Scale Out

```text
2 EC2
 ↓
4 EC2
```

Adds instances when more capacity is required.

### Scale In

```text
4 EC2
 ↓
2 EC2
```

Removes instances when capacity is no longer required.

---

## 8. Final Architecture

```text
                  Users
                    ↓
                   ALB
                    ↓
              Target Group
                    ↓
                   ASG
              ↙           ↘
           EC2-1         EC2-2
              ↘           ↙
               Launch Template
```

### Day 34 Key Points

- **ASG = Auto Scaling Group**.
- ASG automatically manages EC2 instances.
- **Launch Template** defines how new EC2 instances are launched.
- **Minimum** → Minimum number of instances.
- **Desired** → Desired number of instances.
- **Maximum** → Maximum number of instances.
- ASG can work with **ALB + Target Group**.
- ASG can replace unhealthy EC2 instances.
- **Scale Out** → Add EC2 instances.
- **Scale In** → Remove EC2 instances.
- Multiple AZs can be used for better availability.