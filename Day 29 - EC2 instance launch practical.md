# AWS Day 29 — EC2 Instance Launch Practical

Today’s practical focused on **launching an EC2 instance from the AWS Console** and understanding the options available during launch.

---

## 1. Launch EC2 Instance

Basic flow:

```text
EC2 Console
    ↓
Launch Instance
    ↓
Configure Instance
    ↓
Launch
    ↓
EC2 Instance
```

---

## 2. Name and Tags

Give the instance a meaningful name.

Example:

```text
Name = WebServer
```

Tags help identify and organize resources.

---

## 3. Choose AMI

Select the **AMI (Amazon Machine Image)**.

Examples:

- Amazon Linux
- Ubuntu
- Windows Server

```text
AMI
 ↓
Operating System + Base Configuration
```

---

## 4. Choose Instance Type

Select the required instance type based on CPU, memory and workload.

Example:

```text
t2.micro
t3.micro
t3.small
```

The choice depends on the application's requirements.

---

## 5. Key Pair

Select an existing **Key Pair** or create a new one.

```text
Key Pair
   ↓
Private Key (.pem)
   ↓
Secure EC2 access
```

**Important:** Keep the private key safely because AWS does not provide the same private key for download again.

---

## 6. Network Settings

Configure:

- VPC
- Subnet
- Auto-assign Public IP
- Security Group

Example:

```text
VPC
 ↓
Subnet
 ↓
EC2
 ↓
Security Group
```

---

## 7. Security Group

Create a new Security Group or select an existing one.

Example rules:

```text
SSH   → 22
HTTP  → 80
HTTPS → 443
```

Only open the ports actually required.

---

## 8. Configure Storage

Configure the EBS volume.

Example:

```text
Root Volume
   ↓
20 GB
gp3
```

You can configure:

- Volume size
- Volume type
- Encryption
- Delete on termination

---

## 9. Advanced Details

Additional configuration can include:

- IAM Role
- User Data
- Monitoring
- Termination protection
- Shutdown behavior
- Placement settings

### User Data

Used to automatically execute commands when the EC2 instance starts.

```text
Launch EC2
    ↓
User Data
    ↓
Install / Configure software
```

---

# 10. Launch Instance

After reviewing all configurations:

```text
AMI
 ↓
Instance Type
 ↓
Key Pair
 ↓
Network
 ↓
Security Group
 ↓
Storage
 ↓
Advanced Settings
 ↓
Launch Instance
```

AWS then creates the EC2 instance.

---

# 11. After Launch

The instance goes through states:

```text
Pending
   ↓
Running
   ↓
Stopping / Stopped
   ↓
Terminated
```

Once the instance is **Running**, you can connect to it using the appropriate method.

```text
Linux   → SSH
Windows → RDP
```

---

## Day 29 — Key Points

- **Launch Instance** → Creates an EC2 instance.
- **AMI** → Defines the base OS/image.
- **Instance Type** → Defines compute resources.
- **Key Pair** → Used for secure access.
- **VPC/Subnet** → Defines network placement.
- **Security Group** → Controls network traffic.
- **EBS** → Provides storage.
- **User Data** → Automates initial configuration.
- **Tags** → Identify and organize the instance.
- **Running** → Instance is actively running and compute charges apply.