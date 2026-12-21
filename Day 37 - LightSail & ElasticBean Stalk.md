# AWS Day 37 — Lightsail & Elastic Beanstalk

Today’s class covered **Lightsail practicals** and **Elastic Beanstalk theory + architecture**.

---

## 1. Amazon Lightsail — Practicals

The class included hands-on practicals with **Amazon Lightsail**.

Lightsail is designed to provide a simpler way to create and manage cloud resources such as applications and servers.

---

# 2. Elastic Beanstalk

**Elastic Beanstalk** is used for **easy and quick deployment of applications**.

The class described it as:

```text
PaaS = Application + Data
```

You provide the application, while Elastic Beanstalk handles much of the underlying infrastructure configuration.

---

## 3. Application Deployment

Application code can be packaged and deployed, for example:

```text
Application
   ↓
.zip
   ↓
Elastic Beanstalk
   ↓
Application Environment
```

The screenshot mentions platforms such as:

- Java
- .NET
- Python
- Tomcat
- Node.js
- Go
- Docker

---

# 4. What Elastic Beanstalk Configures

The architecture can involve:

```text
Elastic Beanstalk
       │
       ├── VPC
       ├── AMI
       ├── Auto Scaling
       ├── ELB
       ├── Security Group
       ├── High Availability
       └── Platform
```

So instead of manually configuring every infrastructure component, Elastic Beanstalk manages the environment configuration.

---

# 5. Deployment Modes

The class showed two major deployment approaches:

### Single Instance

```text
Environment
     ↓
   EC2
     ↓
   APP
```

Used for:

- Development
- Testing
- QA

The screenshot represents:

```text
1 Environment = 1 EC2 Instance
```

### High Availability

```text
          ELB
        /  |  \
      EC2 EC2 EC2
```

Used for production environments where multiple instances are required.

---

# 6. Custom Preset

Elastic Beanstalk can also use custom configurations/presets.

The screenshot gives examples:

```text
My VPC
My SG
My KeyPair
My Stuff
```

This allows the environment to use customized infrastructure settings.

---

# 7. Elastic Beanstalk Architecture

### Single Instance Deployment

```text
Application
     │
     ├── Environment-URL (Salary)
     │       └── EC2 → APP
     │
     └── Environment-URL (Admin)
             └── EC2 → APP
```

Each environment can have its own application instance.

---

## 8. High Availability Deployment

For production:

```text
              Application
                  │
        ┌─────────┴─────────┐
        ↓                   ↓
   Environment          Environment
        │                   │
       ELB                 ELB
     / | \               / | \
   EC2 EC2 EC2         EC2 EC2 EC2
```

The screenshot shows multiple EC2 instances behind an ELB.

---

# 9. CI/CD with Elastic Beanstalk

The class also showed the deployment flow:

```text
Git
 ↓
Build
 ↓
Deploy
 ↓
Elastic Beanstalk
```

It mentioned:

- CLI
- Git
- Build
- CI/CD

This allows application changes to be deployed into the Elastic Beanstalk environment.

---

# 10. Deployment Options

The architecture slide mentioned these deployment options:

- **All at Once**
- **Rolling**
- **Rolling with additional batches**
- **Immutable**

These determine how application versions are deployed to the EC2 instances.

---

# Day 37 — Key Points

- **Lightsail** → Practical hands-on.
- **Elastic Beanstalk** → Easy and quick application deployment.
- Elastic Beanstalk → **PaaS**.
- Supports platforms such as **Java, .NET, Python, Tomcat, Node.js, Go, Docker**.
- Manages infrastructure such as **VPC, AMI, Auto Scaling, ELB, Security Groups and HA**.
- **Single Instance** → Mainly Dev/Test/QA.
- **High Availability** → Multiple EC2 instances behind ELB.
- Supports **Custom Presets**.
- CI/CD flow → **Git → Build → Deploy**.
- Deployment options → **All at Once, Rolling, Rolling with Additional Batches, Immutable**.