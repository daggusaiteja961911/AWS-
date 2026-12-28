# AWS Day 50 — Route 53 Practicals

Today’s class focused on **hands-on practicals with Amazon Route 53**, mainly DNS configuration and routing.

## 1. What is Route 53?

**Amazon Route 53** is AWS's managed **DNS and domain service**.

```text
User
 ↓
Domain Name
 ↓
Route 53
 ↓
AWS Resource
```

Example:

```text
www.example.com
       ↓
   Route 53
       ↓
      EC2
```

## 2. Hosted Zone

A **Hosted Zone** contains DNS records for a domain.

Two types:

- **Public Hosted Zone** → Internet-facing DNS
- **Private Hosted Zone** → DNS within a VPC

## 3. DNS Records

Practiced creating DNS records such as:

- **A Record** → Domain → IPv4 address
- **AAAA Record** → Domain → IPv6 address
- **CNAME** → Domain → Another domain
- **Alias** → Domain → AWS resource

Example:

```text
www.example.com
       ↓
    A Record
       ↓
   EC2 Public IP
```

## 4. Route 53 with EC2

Practical flow:

```text
Domain
   ↓
Route 53
   ↓
A / Alias Record
   ↓
EC2
   ↓
Application
```

Instead of accessing an application using an IP address, users can access it using the domain name.

## 5. Route 53 with Load Balancer

Route 53 can point a domain to an **Application Load Balancer**.

```text
User
 ↓
Route 53
 ↓
ALB
 ↓
Target Group
 ↓
EC2 Instances
```

## 6. DNS Resolution

Basic flow:

```text
Browser
   ↓
DNS Query
   ↓
Route 53
   ↓
IP / AWS Resource
   ↓
Application
```

## Day 50 — Key Points

- **Route 53 → AWS managed DNS service.**
- Practiced creating **Hosted Zones**.
- Practiced creating **DNS records**.
- Learned **Public vs Private Hosted Zones**.
- Practiced **A, AAAA, CNAME and Alias records**.
- Connected domain names to **EC2/AWS resources**.
- Practiced Route 53 with **Load Balancer**.
- Understood the basic **DNS resolution flow**.