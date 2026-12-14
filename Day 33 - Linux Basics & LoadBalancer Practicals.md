# AWS Day 33 — Linux Basics & Load Balancer Practical

Today’s class covered **basic Linux concepts, shell commands, Apache HTTPD, User Data, and an Application Load Balancer (ALB) practical**.

---

## 1. Linux File System

The screenshot showed common Linux directories:

```text
/
├── /etc
├── /tmp
├── /bin
├── /home
├── /dev
├── /var
└── /root
```

Important directories:

- `/root` → Root user's home directory
- `/home` → Normal users' home directories
- `/etc` → Configuration files
- `/tmp` → Temporary files
- `/bin` → Essential commands
- `/dev` → Device files
- `/var` → Variable/application data

---

## 2. Linux Users

The screenshot showed:

```text
/home
 ├── /home/yakshaj
 ├── /home/ec2-user
 └── /home/santosh
```

Normal users generally have their home directories under `/home`.

The screenshot also showed:

```text
$ → Normal User
# → Root User
```

---

## 3. Linux Shell

The basic relationship shown was:

```text
Hardware
    ↓
OS
    ↓
Kernel
    ↓
Shell
    ↓
Commands
```

The shell provides an interface through which users can interact with the operating system.

Examples shown:

```text
/bin/sh
/bin/ksh
/bin/csh
/bin/bash
```

**Bash** → Bourne Again Shell.

---

## 4. Important Linux Commands

The screenshot covered commands such as:

```text
cd
pwd
ls
mkdir
cp
mv
rm
touch
cat
vi
find
grep
head
tail
clear
who
top
history
```

### File/Directory commands

- `pwd` → Current directory
- `ls` → List files/directories
- `cd` → Change directory
- `mkdir` → Create directory
- `touch` → Create file
- `cp` → Copy
- `mv` → Move/rename
- `rm` → Remove

### File viewing

- `cat` → Display file content
- `head` → Display beginning of file
- `tail` → Display end of file
- `vi` → Edit file

### Other commands

- `find` → Find files
- `grep` → Search text
- `who` → Show logged-in users
- `top` → Monitor processes
- `history` → Show command history
- `clear` → Clear terminal

---

# 5. Apache HTTPD

The screenshot showed installing and starting the **httpd service**.

```bash
yum install httpd
service httpd start
chkconfig httpd on
```

The web application directory shown was:

```text
/var/www/html
```

---

## 6. Creating a Web Page

The practical created an `index.html` file:

```bash
echo "Hey!! This is My First Website on EC2!" > /var/www/html/index.html
```

So the structure becomes:

```text
EC2
 ↓
httpd
 ↓
/var/www/html
 ↓
index.html
 ↓
Web Browser
```

---

# 7. User Data

The right side of the screenshot shows using **User Data (Shell Script)** to automatically configure two EC2 instances.

```text
Launch EC2
    ↓
User Data
    ↓
Install httpd
    ↓
Start httpd
    ↓
Create index.html
    ↓
Web Application Ready
```

This avoids manually configuring each EC2 instance.

---

# 8. Load Balancer Practical

The practical used **2 EC2 instances**.

```text
             ELB / ALB
                 ↓
        ┌────────┴────────┐
        ↓                 ↓
      EC2-1             EC2-2
   index.html         index.html
```

### Practical steps

1. Launch **2 EC2 instances**.
2. Use **User Data (Shell Script)**.
3. Create `index.html`.
4. Access each EC2 using its Public IP.
5. Verify the application works.
6. Create an **ELB/ALB**.
7. Create a **Target Group**.
8. Register both EC2 instances in the Target Group.
9. Access the application using the **ALB DNS Name**.

---

# 9. Target Group

The screenshot shows:

```text
AppServer-TG
    │
    ├── EC2-1
    │     └── index.html
    │
    └── EC2-2
          └── index.html
```

The Target Group contains the EC2 instances that receive traffic from the ALB.

---

# 10. Final Architecture

```text
                    User
                     ↓
                    ALB
                     ↓
              AppServer-TG
                 ↙     ↘
              EC2-1    EC2-2
                ↓        ↓
          index.html  index.html
```

The user accesses:

```text
ALB DNS Name
     ↓
   ALB
     ↓
Target Group
     ↓
EC2 Instance
     ↓
index.html
```

### Day 33 Key Points

- Linux filesystem basics: `/etc`, `/home`, `/var`, `/root`, `/tmp`, `/bin`.
- `$` → Normal user; `#` → Root user.
- **Shell** provides the interface for executing commands.
- **Bash** → Bourne Again Shell.
- Learned basic Linux commands.
- **httpd** → Apache web server service.
- `/var/www/html` → Web content directory used in the practical.
- **User Data** → Automatically configure EC2 during launch.
- **ALB** → Distributes requests to registered targets.
- **Target Group** → Contains the EC2 instances receiving traffic.
- **ALB DNS Name** → Used to access the application through the load balancer.