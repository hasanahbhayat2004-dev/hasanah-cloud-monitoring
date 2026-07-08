# Monitoring, Load Testing and CloudWatch Alarms

## Aim

The aim of this exercise was to monitor an EC2 application instance using Amazon CloudWatch, perform load testing using ApacheBench, and configure a CloudWatch alarm to send an email notification when CPU utilisation exceeded a defined threshold.

---

# Worst to Best Monitoring and Responding to Load/Traffic

| Level | Description |
|--------|-------------|
| Worst | No monitoring. Problems are only identified when users report issues. |
| Better | Manually log into the server and check CPU and memory usage using Linux commands. |
| Good | Use a CloudWatch Dashboard to monitor metrics such as CPU utilisation and network traffic in real time. |
| Best | Use CloudWatch Dashboards together with CloudWatch Alarms and Amazon SNS to automatically notify engineers when thresholds are exceeded. |

---

# Setting up a CloudWatch Dashboard

1. Open AWS CloudWatch.
2. Select **Dashboards**.
3. Click **Create dashboard**.
4. Add **Line** widgets.
5. Select **EC2 → Per-Instance Metrics**.
6. Add the following metrics for the application instance:
   - CPUUtilization
   - NetworkIn
   - NetworkOut
7. Save the dashboard.

---

# Load Testing using ApacheBench

ApacheBench (`ab`) was used to simulate multiple users accessing the application simultaneously.

Command used:

```bash
ab -n 1000 -c 100 http://<PUBLIC-IP>:3000/
```

Where:

- `-n 1000` = 1000 requests
- `-c 100` = 100 concurrent users

ApacheBench generated traffic to the application while CloudWatch monitored the server metrics.


---

# How the Dashboard Helped

While ApacheBench generated traffic, the CloudWatch Dashboard displayed real-time performance metrics.

This allowed me to observe:

- CPU utilisation increasing
- Network traffic increasing
- Overall application performance under load

Using both tools together demonstrated how monitoring and load testing complement each other.

---

# Creating a CPU Usage Alarm

Steps:

1. Open CloudWatch.
2. Select **Alarms**.
3. Click **Create Alarm**.
4. Select:
   - EC2
   - Per-Instance Metrics
   - CPUUtilization
5. Set:
   - Statistic = Average
   - Period = 1 minute
6. Configure a static threshold (greater than 10% CPU utilisation).
7. Create an SNS Topic.
8. Subscribe using an email address.
9. Confirm the subscription.
10. Create the alarm.

---

# Email Notification

During load testing the CPU utilisation exceeded the configured threshold.

CloudWatch changed the alarm state to **ALARM**, which triggered Amazon SNS to send an email notification.

---

# Cleaning Up

To avoid unnecessary AWS charges, the following resources were deleted after completing the exercise:

- EC2 application instance
- CloudWatch Dashboard
- CloudWatch Alarm
- SNS Topic
- Any additional test instances created for load testing

---

# What I Learned

- How to monitor EC2 instances using Amazon CloudWatch.
- How to create CloudWatch Dashboards.
- How to perform load testing using ApacheBench.
- How CPU and network metrics change during high traffic.
- How to configure CloudWatch Alarms.
- How Amazon SNS sends email notifications when an alarm is triggered.
- Why monitoring and alerting are important for maintaining reliable cloud applications.