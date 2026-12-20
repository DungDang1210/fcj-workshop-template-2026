---
title: "Week 10 Worklog"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### 1. Weekly Objectives

- Verify the operation of the AWS components in the P.M.B project architecture.
- Test Frontend accessibility and game asset delivery through Amazon CloudFront.
- Verify API request forwarding from CloudFront to the Node.js Backend hosted on EC2.
- Test real-time communication between the Client and Backend through Socket.IO.
- Verify the connection between the Node.js Backend and MongoDB Atlas.
- Analyze integration issues and explore appropriate troubleshooting methods.
- Summarize testing results in preparation for system monitoring and optimization.

### 2. Tasks Completed During the Week

| Day | Tasks Performed | Start Date | End Date | Learning Resources |
|---|---|---|---|---|
| Monday | - Review the P.M.B deployment architecture, including Amazon S3, CloudFront, EC2, and MongoDB Atlas.<br>- Review Origin and Cache Behavior configurations in CloudFront.<br>- Identify the main access flows that need to be tested between the Frontend and Backend. | 14/12/2026 | 14/12/2026 | Internal P.M.B Project Documentation (Confidential); AWS Documentation |
| Tuesday | - Test Frontend accessibility through CloudFront.<br>- Check HTTP responses from the homepage and selected game assets, such as character images and item images.<br>- Review potential issues related to asset paths and content delivery from S3. | 15/12/2026 | 15/12/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html); [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/) |
| Wednesday | - Test request forwarding from CloudFront to the EC2 Backend through the `/api/*` path.<br>- Check the API Health endpoint and Node.js Backend responses.<br>- Review potential issues related to Origins, HTTP responses, and Backend connectivity. | 16/12/2026 | 16/12/2026 | [CloudFront Cache Behaviors](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html); [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/) |
| Thursday | - Test Socket.IO connection forwarding through the `/socket.io/*` path.<br>- Explore the requirements for maintaining real-time communication between the Client and Backend.<br>- Check the connection between the Node.js Backend and MongoDB Atlas, and review logs when errors occur. | 17/12/2026 | 17/12/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/); [MongoDB Atlas Documentation](https://www.mongodb.com/docs/atlas/); [AWS Systems Manager Documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| Friday | - Summarize integration testing results for the Frontend, CloudFront, Backend, and Database.<br>- Record identified issues, their causes, and corresponding troubleshooting approaches.<br>- Review the overall communication flow of the P.M.B system.<br>- Identify components and metrics that need to be monitored using AWS CloudWatch. | 18/12/2026 | 18/12/2026 | Internal P.M.B Project Documentation (Confidential); [AWS CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/) |

### 3. Weekly Results

- Reviewed the relationships between Amazon S3, CloudFront, the EC2 Backend, and MongoDB Atlas in the P.M.B architecture.
- Verified Frontend accessibility and selected game asset delivery through CloudFront.
- Understood the API request forwarding flow from CloudFront to the EC2 Backend.
- Learned the configuration requirements for supporting Socket.IO connections through CloudFront.
- Identified the role of MongoDB Atlas in storing data and supporting Backend operations.
- Gained an approach to troubleshooting issues through HTTP responses, API Health checks, and Backend logs.
- Summarized the components and operations that need to be monitored in preparation for AWS CloudWatch integration.

### 4. References

1. Internal P.M.B Project Documentation (Confidential).
2. Amazon S3 Documentation: https://docs.aws.amazon.com/s3/
3. Amazon CloudFront Developer Guide: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
4. CloudFront Cache Behavior Settings: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html
5. Amazon EC2 Documentation: https://docs.aws.amazon.com/ec2/
6. Socket.IO Documentation: https://socket.io/docs/v4/
7. MongoDB Atlas Documentation: https://www.mongodb.com/docs/atlas/
8. AWS Systems Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
9. Amazon CloudWatch Documentation: https://docs.aws.amazon.com/cloudwatch/