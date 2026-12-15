# AWS Day 36 — CloudWatch Practicals

Today’s practical focused on **hands-on CloudWatch monitoring, alarms, events, and logs**.

## 1. EC2 Monitoring

Practiced monitoring EC2 metrics such as:

- CPU Utilization
- Network
- Disk
- Status Check

```text
EC2
 ↓
CloudWatch
 ↓
Metrics
```

## 2. Create CloudWatch Alarm

Created an alarm based on an EC2 metric.

Example:

```text
CPU > Threshold
      ↓
CloudWatch Alarm
      ↓
Action / Notification
```

Practiced checking the alarm states:

```text
OK
ALARM
INSUFFICIENT_DATA
```

## 3. CloudWatch Events / EventBridge

Practiced creating an event rule based on EC2 state changes.

```text
EC2 State Change
      ↓
Event Rule
      ↓
Target
```

Targets can include **SNS** or **Lambda**.

## 4. CloudWatch Logs

Practiced working with:

```text
CloudWatch Logs
 ├── Log Groups
 └── Log Streams
```

EC2/application logs can be sent to CloudWatch using the **CloudWatch Agent**.

## 5. CloudWatch Agent

The practical covered configuring the agent to send EC2/application information to CloudWatch.

```text
EC2
 ↓
CloudWatch Agent
 ↓
CloudWatch Logs
```

## 6. Scheduled Automation

Practiced the concept of scheduled actions using EventBridge rules.

```text
Schedule
   ↓
Event Rule
   ↓
Lambda
   ↓
Action
```

### Day 36 — Key Points

- EC2 → CloudWatch **Metrics**
- Metric → **Alarm**
- EC2 state change → **EventBridge Rule**
- Event → **SNS/Lambda**
- EC2 → **CloudWatch Agent → Logs**
- Logs → **Log Group → Log Stream**
- Scheduled rule → **Lambda → Automated action**