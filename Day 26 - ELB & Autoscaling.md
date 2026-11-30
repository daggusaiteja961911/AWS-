# AWS Day 26 — ELB, Auto Scaling & Target Groups

Today’s class focused on **Elastic Load Balancer (ELB), Auto Scaling Groups (ASG), scaling types, health checks, and ALB routing**.

---

## 1. Elastic Load Balancer — ELB

**ELB** distributes incoming traffic across multiple EC2 instances.

```text
                 Users
                   ↓
                  ELB
              ↙    ↓    ↘
           EC2    EC2    EC2
```

### Important points

- ELB is **fully managed by AWS**.
- It distributes traffic across EC2 instances.
- It can distribute traffic across **multiple Availability Zones**.
- ELB is accessed using a **DNS name/URL**.
- You cannot log in to the ELB like an EC2 server.
- ELB has IP addresses, but they are **dynamic**.
- AWS recommends using the **ELB DNS name**, not its IP address.

Example:

```text
http://myelb....amazonaws.com
```

---

# 2. ELB Health Checks

ELB performs **health checks** on registered EC2 instances.

```text
              ELB
          ↙    ↓    ↘
       EC2    EC2    EC2
        ✓      ✓      ✗
```

If an instance is unhealthy, ELB stops sending traffic to that instance.

Example:

```text
HTTP Health Check
       ↓
      200
       ↓
    Healthy
```

---

# 3. Auto Scaling

**Auto Scaling** automatically adds or removes EC2 instances based on demand.

```text
Low Traffic
    ↓
Fewer EC2s

High Traffic
    ↓
More EC2s
```

### Scale Out

**Add EC2 instances**

```text
2 EC2
 ↓
4 EC2
 ↓
6 EC2
```

### Scale In

**Remove EC2 instances**

```text
6 EC2
 ↓
4 EC2
 ↓
2 EC2
```

---

# 4. Auto Scaling Group — ASG

An **ASG** manages the number of EC2 instances.

The class describes:

```text
ASG = ELB + EC2 Instances + Launch Configuration/Template + SNS
```

### ASG has 3 important values

#### Minimum

Minimum number of EC2 instances that should run.

Example:

```text
MIN = 2
```

ASG should maintain at least 2 instances.

#### Maximum

Maximum number of EC2 instances allowed.

```text
MAX = 6
```

ASG cannot scale beyond 6 instances.

#### Desired Capacity

The number of instances you currently want ASG to maintain.

```text
Desired Capacity = 4
```

Example:

```text
MIN = 2
Desired = 4
MAX = 6
```

So ASG can operate between **2 and 6 instances**, with 4 as the desired initial/current capacity.

---

# 5. Launch Configuration

Launch Configuration defines how new EC2 instances should be launched.

It can contain:

- AMI
- Instance type
- EBS volumes
- Security Group
- Key Pair
- Tags
- Other EC2 configuration

```text
Launch Configuration
        ↓
New EC2 Instance
```

---

# 6. Launch Template

**Launch Template** is the newer/recommended approach for defining EC2 launch parameters.

```text
Launch Template
       ↓
ASG
       ↓
EC2 Instances
```

It provides the configuration required whenever ASG launches a new EC2.

---

# 7. Three Types of Auto Scaling

The class discussed three scaling options:

### 1. Manual Scaling

You manually modify:

- Desired Capacity
- Minimum
- Maximum

Example:

```text
Desired: 2 → 4
```

---

### 2. Scheduled Scaling

Scaling happens according to a **predefined time/schedule**.

Example:

```text
9 AM → Scale Out
9 PM → Scale In
```

Useful when traffic follows a predictable pattern.

---

### 3. Dynamic Scaling

Scaling happens automatically based on **load/metrics**.

Possible metrics:

- CPU utilization
- Network traffic
- ELB request count

**CloudWatch** provides the monitoring/metrics used for dynamic scaling.

```text
EC2 Load
   ↓
CloudWatch
   ↓
ASG
   ↓
Scale Out / Scale In
```

---

# 8. ELB + ASG

A common AWS architecture:

```text
                    Users
                      ↓
                     ELB
                      ↓
              ┌───────┼───────┐
              ↓       ↓       ↓
             EC2     EC2     EC2
              └───────┼───────┘
                      ↓
                     ASG
                      ↓
              Scale Out / In
```

ELB handles **traffic distribution**.

ASG handles **number of EC2 instances**.

---

# 9. Load Balancer Types

The class discussed:

```text
Load Balancers
      │
      ├── ALB
      ├── NLB
      ├── CLB
      └── GLB
```

---

## 10. Application Load Balancer — ALB

**ALB = Application Load Balancer**

- Latest generation
- Works at the **application layer**
- Supports **HTTP and HTTPS**
- Best suited for web applications
- Suitable for **microservices**
- Supports advanced routing

### Routing features

- **Host-based routing**
- **Path-based routing**

The class notes that **ALB is the default choice** for typical web applications.

---

# 11. Host-Based Routing

Traffic is routed based on the **hostname/domain**.

Example:

```text
http://rahul.com
        ↓
       ALB
        ↓
Target Group: RAHUL-TG
```

And:

```text
http://web.rahul.com
        ↓
       ALB
        ↓
Target Group: WEB-TG
```

### Diagram

```text
                    ALB
                     │
          ┌──────────┼──────────┐
          ↓          ↓          ↓
     rahul.com   web.rahul.com  ...
          ↓          ↓
      RAHUL-TG     WEB-TG
```

---

# 12. Path-Based Routing

Traffic is routed based on the **URL path**.

Example:

```text
http://rahul.com/admin
              ↓
             ALB
              ↓
          /admin rule
              ↓
          ADMIN-TG
```

Another request:

```text
http://rahul.com/
          ↓
         ALB
          ↓
      Main Target Group
```

### Common example

```text
/          → Main Application
/admin     → Admin Application
/api       → API Application
```

---

# 13. Target Groups

A **Target Group** contains the targets to which the load balancer sends traffic.

Targets can be EC2 instances.

Example:

```text
ALB
 ↓
Target Group
 ├── EC2
 ├── EC2
 └── EC2
```

The diagram shows:

```text
RAHUL-TG
WEB-TG
ADMIN-TG
```

Each target group can contain different EC2 instances.

---

# 14. Network Load Balancer — NLB

**NLB = Network Load Balancer**

The class notes:

- Latest generation
- Works at the **network level**
- Uses **TCP**
- Extremely high performance
- Supports **static IPs**

Suitable when very high network performance and low-level traffic handling are required.

---

# 15. Classic Load Balancer — CLB

**CLB = Classic Load Balancer**

The class describes it as:

- Previous generation
- Supports HTTP
- HTTPS
- TCP

It is the older generation compared with ALB/NLB.

---

# 16. Gateway Load Balancer — GLB

**GLB = Gateway Load Balancer**

The class mentions:

- Latest generation
- Security-related use cases

It is designed for deploying and scaling **network/security appliances**.

---

# 17. ALB vs NLB vs CLB

| Feature | ALB | NLB | CLB |
|---|---|---|---|
| Generation | Latest | Latest | Previous |
| Layer | Application | Network | Older/general |
| Main protocols | HTTP/HTTPS | TCP | HTTP/HTTPS/TCP |
| Routing | Host/Path | Network-level | Limited |
| Static IP | — | Yes | — |
| Microservices | Excellent | Suitable | Older |

---

# 18. Complete Day 26 Architecture

```text
                         Internet
                            ↓
                           ELB
                            ↓
                    Target Group
                            ↓
             ┌──────────────┼──────────────┐
             ↓              ↓              ↓
            EC2            EC2            EC2
             └──────────────┼──────────────┘
                            ↓
                           ASG
                            ↓
                 CloudWatch Metrics
                            ↓
                  Scale Out / Scale In
```

### Day 26 Key Points

- **ELB** → Distributes traffic across EC2 instances.
- **Health Check** → Detects healthy/unhealthy instances.
- **ASG** → Automatically adds/removes EC2 instances.
- **Scale Out** → Add instances.
- **Scale In** → Remove instances.
- **MIN** → Minimum instances.
- **MAX** → Maximum instances.
- **Desired Capacity** → Desired number of instances.
- **Manual Scaling** → Manually change capacity.
- **Scheduled Scaling** → Scale according to time.
- **Dynamic Scaling** → Scale according to load/metrics.
- **CloudWatch** → Provides monitoring metrics.
- **ALB** → HTTP/HTTPS, application-level routing.
- **NLB** → TCP, high performance, static IPs.
- **CLB** → Previous-generation load balancer.
- **GLB** → Security/network appliance use cases.
- **Target Group** → Group of targets receiving traffic.
- **Host-based routing** → Route based on hostname.
- **Path-based routing** → Route based on URL path.