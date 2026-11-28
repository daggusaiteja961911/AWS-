# AWS Day 21 — DevOps, CI/CD, Deployment & Containers

Today’s topic connects **AWS services with the DevOps CI/CD process**, and explains different ways of running applications: **VMs, Containers, and Kubernetes**.

---

## 1. Source Code Management (SCM)

Developers write code and push it to a **central repository**.

Examples:

- Git
- GitHub
- GitLab
- Bitbucket

```text
Dev1 ── Push ──┐
Dev2 ── Push ──┼──> Central Repository
Dev3 ── Push ──┘
```

Developers can work with:

- Branches
- Commits
- Pull
- Push
- Code reviews

---

# 2. Build

After source code is available, the application needs to be built.

Tools shown:

- Maven
- ANT
- Gradle
- Jenkins

AWS service:

**CodeBuild**

```text
Source Code
     ↓
   Build
     ↓
Passed / Failed
```

If the build fails → process stops.

If the build passes → continue to testing.

---

# 3. Testing

Testing is performed after a successful build.

Tools shown:

- Selenium
- JUnit

```text
Build
 ↓
Testing
 ↓
Passed
```

---

# 4. Artifacts

After successful build and testing, the generated application package becomes an **artifact**.

Examples:

- `.zip`
- `.war`
- `.jar`

Artifact repositories/services shown:

- JFrog
- Nexus
- S3
- AWS CodeArtifact

```text
Build
  ↓
Testing
  ↓
Artifact
  ↓
S3 / CodeArtifact / JFrog / Nexus
```

---

# 5. Deployment

The artifact is then deployed to the target environment.

Deployment tools shown:

- Jenkins
- Bamboo
- TeamCity
- CircleCI
- AWS CodeDeploy

```text
Artifact
   ↓
Deployment
   ↓
Application
```

AWS service:

**CodeDeploy**

---

# 6. Infrastructure as Code — IaC

Infrastructure can be created and managed using code instead of manually creating resources.

Tools shown:

- Terraform
- CloudFormation

```text
IaC
 ↓
Infrastructure
 ↓
AWS Resources
```

---

# 7. Configuration Management

Configuration Management tools shown:

- Ansible
- Chef
- Puppet

For example, **Ansible Playbooks** can be used to configure multiple servers.

---

# 8. AWS CodePipeline

The image shows:

**CodePipeline**

combining different stages:

```text
CodeCommit
    ↓
CodeBuild
    ↓
Artifacts
    ↓
CodeDeploy
    ↓
EC2 / Docker / Kubernetes
```

This represents the **CI/CD Pipeline**.

### CI/CD

**CI — Continuous Integration**

Code is continuously integrated, built and tested.

**CD — Continuous Delivery/Deployment**

The tested application is delivered/deployed to the target environment.

---

# 9. EC2 Deployment

An application can be deployed on multiple EC2 instances.

```text
       Application
            ↓
   ┌────────┼────────┐
   ↓        ↓        ↓
 EC2 v1   EC2 v1   EC2 v1
```

The same application can run on multiple EC2 instances.

---

# 10. Physical Server → Virtual Machines

Traditional physical server:

```text
Application
OS
Hardware
```

With virtualization:

```text
      Host Machine
          ↓
      Hypervisor
    ┌─────┼─────┐
    ↓     ↓     ↓
   VM    VM    VM
   ↓     ↓     ↓
  App   App   App
```

A **hypervisor** allows multiple virtual machines to run on the same physical hardware.

---

# 11. Containers

Containers provide another way of packaging and running applications.

The image shows:

```text
        Containers
   ┌──────┬──────┬──────┐
   │ App  │ App  │ App  │
   └──────┴──────┴──────┘
          ↓
     Hardware
    (Physical/VM)
```

The image specifically contrasts containers with VMs by showing **"without OS"**.

### Docker

**Docker** is used for containerization.

Instead of running a complete VM for every application, applications can run inside containers.

---

# 12. Microservices

Containers are commonly used for **microservices**.

```text
Application
 ├── Service 1 → Container
 ├── Service 2 → Container
 └── Service 3 → Container
```

Each service can run independently.

---

# 13. Docker Swarm

**Docker Swarm** is used for managing Docker containers in a cluster.

```text
Docker Containers
       ↓
Docker Swarm
       ↓
Cluster
```

---

# 14. Amazon ECS

**ECS = Elastic Container Service**

It is an AWS service for running and managing containers.

```text
Docker Container
       ↓
      ECS
       ↓
    AWS
```

---

# 15. Kubernetes / K8s

**Kubernetes (K8s)** is used for managing containers and container clusters.

The image shows:

```text
Kubernetes / K8s
       ↓
Docker Containers
       ↓
Clusters / Pods
```

AWS managed Kubernetes service:

**EKS = Elastic Kubernetes Service**

```text
Kubernetes
    ↓
   EKS
    ↓
   AWS
```

---

# 16. Application Deployment Options

The main idea from today's diagram:

```text
                 Application
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
         EC2       Containers     K8s
                      │           │
                    Docker       EKS
                      │
                     ECS
```

The image also mentions **Elastic Beanstalk** as another way to deploy applications.

---

## 17. Overall CI/CD Flow

The complete flow shown in today's class:

```text
Developers
    ↓
Git / GitHub / GitLab / Bitbucket
    ↓
Build
(Maven / ANT / Gradle / Jenkins)
    ↓
Testing
(Selenium / JUnit)
    ↓
Artifacts
(S3 / CodeArtifact / JFrog / Nexus)
    ↓
Deployment
(Jenkins / CodeDeploy / etc.)
    ↓
Application
    ↓
EC2 / Docker / Kubernetes
```

### AWS services mentioned today

| Purpose | AWS Service |
|---|---|
| Source code | CodeCommit |
| Build | CodeBuild |
| Artifacts | S3 / CodeArtifact |
| Deployment | CodeDeploy |
| CI/CD pipeline | CodePipeline |
| Virtual machines | EC2 |
| Containers | ECS |
| Kubernetes | EKS |
| IaC | CloudFormation |