# AWS Day 35 — CloudWatch Theory

Today’s class covered **Amazon CloudWatch**, mainly **Metrics, Alarms, Events, Logs, and Monitoring**.

---

## 1. What is CloudWatch?

**CloudWatch** is used to **monitor AWS resources and applications**.

The class summarized CloudWatch as:

```text
CloudWatch
 ├── Metrics
 ├── Alarms
 ├── Events
 └── Logs
```

---

## 2. What Can CloudWatch Monitor?

CloudWatch can monitor:

- EC2
- AWS services
- Applications
- Microservices
- Docker
- Lambda
- Application endpoints

---

# 3. EC2 Host-Level Metrics

For EC2, CloudWatch can monitor host-level metrics such as:

```text
EC2
 ├── CPU
 ├── Network
 ├── Disk
 └── Status Check
```

These are **default metrics** provided by AWS.

---

# 4. Custom Metrics

CloudWatch can also monitor metrics that are not available by default.

Example:

```text
Custom Metric
     ↓
Memory Utilization
```

For example, **memory usage** can be collected using the CloudWatch Agent.

---

# 5. Basic Monitoring

The class mentioned:

**Basic Monitoring**

```text
5-minute interval
```

It provides metric data at 5-minute intervals and is free for the discussed EC2 metrics.

---

# 6. Detailed Monitoring

**Detailed Monitoring**

```text
1-minute interval
```

It provides more frequent metric data and is **chargeable**.

### Difference

| Monitoring | Interval |
|---|---:|
| Basic | 5 minutes |
| Detailed | 1 minute |

---

# 7. CloudWatch Alarms

A **CloudWatch Alarm** monitors a metric and performs an action when a defined condition is reached.

Example:

```text
EC2 CPU
   ↓
CPU > 90%
   ↓
CloudWatch Alarm
   ↓
Notification / Action
```

The screenshot shows **SNS** being used for notification.

---

# 8. Alarm Actions

According to the class, an alarm can perform actions such as:

- Send notification
- Terminate EC2
- Stop EC2
- Reboot EC2

Example:

```text
CPU > 90%
     ↓
CloudWatch Alarm
     ↓
SNS Notification
```

---

# 9. CloudWatch Alarm States

A CloudWatch alarm has **3 states**:

```text
1. OK
2. ALARM
3. INSUFFICIENT_DATA
```

### OK

Metric is within the configured threshold.

### ALARM

The configured threshold has been breached.

### INSUFFICIENT_DATA

There isn't enough data to determine the alarm state.

---

# 10. CloudWatch Events / EventBridge

The screenshot shows CloudWatch Events, now associated with **Amazon EventBridge**.

It can detect events such as EC2 state changes:

```text
EC2
 ↓
Running
Stopped
Pending
Shutting-down
Terminated
 ↓
Event
```

---

# 11. Event Rules

An event can match a configured **Rule**.

```text
EC2 Event
    ↓
Event Rule
    ↓
Target
```

The target can be:

- SNS Topic
- Lambda function
- Email notification through SNS

---

# 12. Example — EC2 State Change

The screenshot gives an example:

```text
EC2
 ↓
Stopped
 ↓
Event
 ↓
Rule
 ↓
SNS
 ↓
Notification
```

Another example:

```text
EC2
 ↓
State Change
 ↓
Event Rule
 ↓
Lambda
 ↓
Action
```

---

# 13. Scheduled Events / Cron Job

CloudWatch/EventBridge can also be used for scheduled actions.

The screenshot gives:

```text
9 AM → Start Lambda Function
9 PM → Stop Lambda Function
```

This can be used for scheduled automation.

---

# 14. CloudWatch Logs

**CloudWatch Logs** collects and stores logs from applications and resources.

The screenshot shows:

```text
EC2
 ├── Application Logs
 └── Agent
       ↓
CloudWatch Logs
```

Multiple EC2 instances can send their logs to CloudWatch.

---

# 15. Logs Groups and Log Streams

CloudWatch Logs is organized using:

```text
CloudWatch Logs
      │
      ├── Log Group
      │
      └── Log Stream
```

### Log Group

A logical group of logs.

### Log Stream

A sequence of log events from a particular source.

---

# 16. CloudWatch Agent

The screenshot shows an **Agent** running on EC2.

```text
EC2
 ↓
CloudWatch Agent
 ↓
CloudWatch Logs
 ↓
Developer
```

The agent can collect application/system information and send it to CloudWatch.

The EC2 instance requires the appropriate **CloudWatch permissions/role**.

---

# 17. Canary / Canaries

The class also mentioned **Canary/Canaries**.

Canaries can be used to monitor **application endpoints**.

```text
Canary
   ↓
Application Endpoint
   ↓
Check Application
```

This helps detect whether an application endpoint is working properly.

---

# 18. Complete CloudWatch Picture

```text
                         CloudWatch
                             │
          ┌──────────────────┼──────────────────┐
          ↓                  ↓                  ↓
       Metrics             Alarms              Logs
          │                  │                  │
      CPU/Network       Threshold          Log Groups
      Disk/Status           ↓              Log Streams
          │               Actions               │
          │                  │              CloudWatch
          │             ┌────┴────┐             Agent
          │             ↓         ↓              │
          │            SNS      Lambda            │
          │                                      │
          └──────────────────────────────────────┘
```

### Day 35 Key Points

- **CloudWatch** → AWS monitoring service.
- CloudWatch covers **Metrics, Alarms, Events, and Logs**.
- EC2 default metrics → CPU, Network, Disk, Status Check.
- **Custom Metrics** → Example: Memory.
- **Basic Monitoring** → 5-minute interval.
- **Detailed Monitoring** → 1-minute interval and chargeable.
- **Alarm states** → OK, ALARM, INSUFFICIENT_DATA.
- Alarms can trigger **SNS, Stop, Terminate, Reboot**, etc.
- **EventBridge** → Event-based automation.
- Events can trigger **SNS or Lambda**.
- **CloudWatch Logs** → Collects application/system logs.
- **Log Group** → Group of logs.
- **Log Stream** → Sequence of log events.
- **CloudWatch Agent** → Sends logs/metrics from EC2.
- **Canary** → Used to monitor application endpoints.