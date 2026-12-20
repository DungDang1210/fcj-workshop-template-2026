---
title: "Week 11 Worklog"
date: 2026-12-15
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### 1. Weekly Objectives

- Learn about Amazon CloudWatch and its role in monitoring AWS resources.
- Study how to monitor EC2 Instance performance metrics.
- Understand CloudWatch Logs and how to collect and manage logs from the Node.js Backend.
- Explore CloudWatch Metrics and Alarms and how to configure alerts when system issues occur.
- Identify important metrics and logs that need to be monitored in the P.M.B architecture.
- Understand how CloudWatch supports error detection and Backend operational monitoring.

### 2. Tasks Completed During the Week

| Day | Tasks Performed | Start Date | End Date | Learning Resources |
|---|---|---|---|---|
| Monday | - Learn about Amazon CloudWatch and its role in the AWS ecosystem.<br>- Study its main components, including Metrics, Logs, Alarms, and Dashboards.<br>- Analyze the monitoring requirements for EC2 resources and the P.M.B Backend. | 21/12/2026 | 21/12/2026 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/) |
| Tuesday | - Learn about CloudWatch Metrics and basic monitoring metrics for EC2 instances.<br>- Study metrics such as CPU Utilization, Network In/Out, and Instance status.<br>- Identify suitable metrics for monitoring the P.M.B Backend server. | 22/12/2026 | 22/12/2026 | [EC2 CloudWatch Metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html) |
| Wednesday | - Learn about CloudWatch Logs and how log data is organized through Log Groups and Log Streams.<br>- Explore methods for collecting logs from the Node.js Backend application running on EC2.<br>- Understand the role of the CloudWatch Agent in collecting logs and additional system metrics. | 23/12/2026 | 23/12/2026 | [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html); [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) |
| Thursday | - Learn about CloudWatch Alarms and how to configure alert conditions based on Metrics.<br>- Study how CPU Utilization thresholds can help detect abnormal resource usage.<br>- Explore how CloudWatch Alarms can be integrated with Amazon SNS for notifications when required. | 24/12/2026 | 24/12/2026 | [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html); [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Friday | - Summarize the metrics, logs, and alarms required for monitoring the P.M.B Backend.<br>- Identify the components that need to be monitored, including the EC2 Instance, Node.js Backend, and related service connectivity.<br>- Review how CloudWatch can support error detection and system operations.<br>- Prepare monitoring information for the final documentation and architecture review stage. | 25/12/2026 | 25/12/2026 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/); Internal P.M.B Project Documentation (Confidential). |

### 3. Weekly Results

- Understood the role of Amazon CloudWatch in monitoring and operating AWS resources.
- Learned the basic functions and differences between CloudWatch Metrics, Logs, and Alarms.
- Identified important EC2 Instance metrics to monitor, including CPU Utilization and Network In/Out.
- Understood how logs are organized and managed through Log Groups and Log Streams.
- Learned the role of the CloudWatch Agent in collecting logs and additional system metrics.
- Understood how CloudWatch Alarms can be used to detect abnormal operating conditions.
- Identified a monitoring approach for the Node.js Backend and EC2 in the P.M.B MVP architecture.
- Established a foundation for completing the monitoring solution and operational documentation for the project.

### 4. References

1. Amazon CloudWatch Documentation: https://docs.aws.amazon.com/cloudwatch/
2. Monitoring Amazon EC2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring_ec2.html
3. EC2 CloudWatch Metrics: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html
4. CloudWatch Logs: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html
5. CloudWatch Agent: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html
6. CloudWatch Alarms: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html
7. Amazon SNS: https://docs.aws.amazon.com/sns/latest/dg/welcome.html
8. Internal P.M.B Project Documentation (Confidential).