# AWS Day 30 — EC2 Practical Tasks

Today’s practical focused on **connecting to EC2 instances, Public IP, Elastic IP, and Launch Templates**.

---

## 1. Launch Windows 2019 EC2

Launch a **Windows Server 2019 EC2 instance** using the EC2 launch steps.

### Security Group

Add a new rule:

```text
Protocol → RDP
Port     → 3389
```

Do **not** modify the default rule.

### Connect using Remote Desktop

```text
Windows EC2
     ↓
Remote Desktop (RDP)
     ↓
Username: Administrator
     ↓
Key Pair
     ↓
Connect
```

The practical was to verify connection to the Windows machine using RDP.

---

# 2. Launch Red Hat Linux EC2

Launch a **Red Hat Linux EC2 instance** and connect to it.

### Tools

- PuTTY
- PuTTYgen

### Convert PEM → PPK

```text
PEM file
   ↓
PuTTYgen
   ↓
Load PEM
   ↓
Save Private Key
   ↓
PPK file
```

### Security Group

Add a new rule:

```text
Protocol → SSH
Port     → 22
```

Do not modify the default rule.

### Connect using PuTTY

```text
PuTTY
  ↓
Hostname: Public IP
  ↓
SSH
  ↓
Auth
  ↓
Select .ppk file
  ↓
Connect
```

---

# 3. Stop, Start & Reboot EC2

The practical tested what happens to the **Public IP**.

```text
EC2
 │
 ├── Stop → Start
 │
 └── Reboot
```

The observation to make:

- **Stop → Start** → Check whether Public IP changes.
- **Reboot** → Check whether Public IP changes.

The practical demonstrates the difference between **rebooting** and **stopping/starting** an EC2 instance.

---

# 4. Assign Elastic IP

Assign an **Elastic IP (EIP)** to the EC2 instance.

Then:

```text
EC2
 ↓
Elastic IP
 ↓
Stop
 ↓
Start
 ↓
Check EIP
```

Verify whether the **Elastic IP changes**.

The purpose is to understand the difference between a normal Public IP and an EIP.

---

# 5. Disassociate and Release EIP

After completing the EIP practical:

```text
EC2
 ↓
Disassociate EIP
 ↓
Release EIP
 ↓
AWS
```

### Important

**Disassociate** → Removes the EIP from the instance.

**Release** → Returns the EIP to AWS.

---

# 6. Launch Template Practical

Create a **Launch Template** and use it to launch EC2 instances.

```text
Create Launch Template
        ↓
Configure EC2 settings
        ↓
Launch EC2 instances
        ↓
Verify instances
        ↓
Delete Launch Template
```

The purpose is to understand how a reusable EC2 configuration can be used to launch instances.

---

# Day 30 — Key Points

- **Windows EC2** → Connect using **RDP**.
- RDP → **Port 3389**.
- **Red Hat Linux EC2** → Connect using **SSH/PuTTY**.
- SSH → **Port 22**.
- **PuTTYgen** → Convert `.pem` to `.ppk`.
- **Public IP** → Check its behavior after Stop/Start and Reboot.
- **Elastic IP** → Static public IP associated with an EC2 instance.
- **Disassociate EIP** → Remove it from the instance.
- **Release EIP** → Return it to AWS.
- **Launch Template** → Reusable configuration for launching EC2 instances.