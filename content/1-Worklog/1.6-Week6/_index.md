---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### 1. Weekly Objectives

- Learn about AWS Systems Manager and its role in managing AWS resources.
- Understand the Session Manager feature for remotely accessing and managing EC2 instances.
- Learn how IAM Roles grant EC2 instances the permissions required to communicate with Systems Manager.
- Understand the role of the SSM Agent and the requirements for registering an EC2 instance as a managed node.
- Explore how Session Manager provides server access without requiring direct inbound SSH access.
- Understand basic operations for checking server status and managing a Backend application on EC2 through a remote session.

### 2. Tasks Completed During the Week

| Day | Tasks Performed | Start Date | End Date | Learning Resources |
|---|---|---|---|---|
| Monday | - Learn about AWS Systems Manager and its resource management capabilities.<br>- Understand how Systems Manager supports remote management of EC2 instances.<br>- Explore the benefits of centralized server management through AWS services. | 16/11/2026 | 16/11/2026 | [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| Tuesday | - Learn about Session Manager and how it provides access to EC2 instances.<br>- Explore the differences between Session Manager and traditional server access through SSH.<br>- Understand the security benefits of avoiding direct inbound SSH access. | 17/11/2026 | 17/11/2026 | [AWS Systems Manager – Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Wednesday | - Learn about IAM Roles and the permissions required for EC2 instances to use Systems Manager.<br>- Understand the purpose of the `AmazonSSMManagedInstanceCore` policy.<br>- Explore the relationship between IAM Roles, EC2 Instance Profiles, and the SSM Agent. | 18/11/2026 | 18/11/2026 | [Systems Manager – IAM Permissions](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html) |
| Thursday | - Learn about the SSM Agent and how it enables communication between EC2 instances and Systems Manager.<br>- Explore the connectivity requirements for managing EC2 instances through Systems Manager.<br>- Learn how to check the Managed Node status in the AWS Console. | 19/11/2026 | 19/11/2026 | [SSM Agent](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html) |
| Friday | - Review the process of accessing EC2 instances through Session Manager.<br>- Explore basic server management operations using a Session Manager session.<br>- Relate the use of Systems Manager to EC2 management and Node.js Backend operations in the P.M.B project. | 20/11/2026 | 20/11/2026 | [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html); [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |

### 3. Weekly Results

- Understood the role of AWS Systems Manager in managing and operating AWS resources.
- Learned about Session Manager and how it provides remote access to EC2 instances.
- Understood the security benefits of managing EC2 instances without requiring direct inbound SSH access.
- Learned how IAM Roles and the `AmazonSSMManagedInstanceCore` policy provide EC2 instances with the permissions required to use Systems Manager.
- Understood the function of the SSM Agent and the basic requirements for registering an EC2 instance as a Managed Node.
- Gained an understanding of the overall process for accessing and managing EC2 instances through Session Manager.
- Built a foundation for applying Systems Manager to server management and Backend operations in the P.M.B project.

### 4. References

1. AWS Systems Manager – User Guide: https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
2. AWS Systems Manager – Session Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html
3. Systems Manager – Setting Up Instance Permissions: https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html
4. AWS Systems Manager – SSM Agent: https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html