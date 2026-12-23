# AWS Day 43 — AWS Access

Today’s class covered **AWS Access methods**, mainly **AWS Console, AWS CLI, Access Keys, and IAM Roles**.

## 1. AWS Access Methods

There are two main ways shown:

```text
AWS Access
├── Console (GUI)
│    └── Username + Password
│
└── Programmatic Access
     └── AWS CLI
          └── Access Key + Secret Access Key
```

---

## 2. AWS Management Console

The **AWS Console** is the web-based GUI.

```text
Browser
   ↓
AWS Console
   ↓
Username + Password
   ↓
AWS Resources
```

---

## 3. AWS CLI

**AWS CLI (Command Line Interface)** allows you to manage AWS resources using commands.

Example:

```bash
aws configure
```

It asks for:

```text
Access Key ID
Secret Access Key
Region
Output Format
```

Example output formats:

```text
table
json
xml
```

---

## 4. Installing AWS CLI

### Windows

Use the **AWS CLI MSI installer**.

### Linux

Install AWS CLI using the appropriate installation commands.

The same AWS CLI concepts apply to both Windows and Linux.

---

# 5. Bad Way — EC2 + Access Keys

The screenshot shows this as the **bad approach**:

```text
Launch EC2
   ↓
Install AWS CLI
   ↓
Configure Access Key + Secret Key
   ↓
Run AWS CLI commands
```

Why bad?

Because storing long-term access keys on an EC2 instance creates a security risk.

---

# 6. Good Way — IAM Role

The recommended approach shown is:

```text
EC2
 ↓
IAM Role
 ↓
Permissions
 ↓
AWS Services
```

Steps:

1. Launch EC2 instance.
2. Install AWS CLI.
3. Create an IAM Role.
4. Give the role required permissions.
5. Attach the role to EC2.
6. Login to EC2.
7. Run AWS CLI commands.

The EC2 instance can then obtain temporary credentials through the IAM role.

---

# 7. IAM Role Example

Suppose EC2 needs to access S3:

```text
EC2
 ↓
IAM Role
 ↓
S3 Permissions
 ↓
S3
```

Then from the EC2 instance:

```bash
aws s3 ls
```

The CLI can use the role's temporary credentials without manually configuring an access key and secret key.

---

# 8. AWS Access from Laptop

The screenshot also shows:

```text
Laptop
 ├── Browser → AWS Console
 └── CLI     → AWS APIs
```

So AWS resources can be managed from your local computer using either the **Console or CLI**.

---

## Day 43 — Key Points

- **AWS Console** → GUI access using username/password.
- **AWS CLI** → Command-line/programmatic access.
- CLI can use **Access Key + Secret Access Key**.
- `aws configure` configures CLI credentials/settings.
- Avoid storing long-term access keys on EC2.
- **IAM Role + EC2** is the recommended approach.
- IAM roles provide **temporary credentials** to EC2.
- EC2 can use the role to access services such as **S3**.s