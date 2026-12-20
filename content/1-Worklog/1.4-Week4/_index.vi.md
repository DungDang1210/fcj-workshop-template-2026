---
title: "Worklog Tuần 4"
date: 2026-11-02
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### 1. Mục tiêu tuần 4

- Tìm hiểu các cơ chế bảo mật và quản lý quyền truy cập trong môi trường AWS.
- Tìm hiểu vai trò của Security Group trong việc kiểm soát lưu lượng mạng ra vào các tài nguyên AWS.
- Tìm hiểu IAM Role và cách cấp quyền cho các dịch vụ AWS tương tác với nhau, mở rộng kiến thức IAM đã học trước đó.
- Tìm hiểu cách quản lý và truy cập máy chủ EC2 thông qua AWS Systems Manager (SSM).
- Tìm hiểu Amazon CloudWatch và chức năng theo dõi, giám sát tài nguyên AWS.
- Củng cố kiến thức về bảo mật, quản lý truy cập và vận hành hạ tầng AWS.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Ôn tập các khái niệm cơ bản về bảo mật và quản lý quyền truy cập trên AWS.<br>- Tìm hiểu mối liên hệ giữa bảo mật mạng và quản lý danh tính, quyền truy cập trong hệ thống AWS. | 02/11/2026 | 02/11/2026 | [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html); [Amazon VPC Workshop](https://000003.awsfcaj.com/) |
| Thứ Ba | - Tìm hiểu Security Group và vai trò trong việc kiểm soát lưu lượng mạng ra vào tài nguyên AWS.<br>- Tìm hiểu Inbound Rules và Outbound Rules.<br>- Làm quen với cách xác định giao thức, port và địa chỉ IP được phép truy cập. | 03/11/2026 | 03/11/2026 | [Amazon EC2 Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html) |
| Thứ Tư | - Tìm hiểu IAM Role và sự khác biệt giữa IAM User và IAM Role.<br>- Tìm hiểu cách sử dụng IAM Role để cấp quyền cho các dịch vụ AWS thay vì sử dụng thông tin đăng nhập trực tiếp.<br>- Tìm hiểu mối liên hệ giữa IAM Role, Trust Policy và EC2 Instance Profile. | 04/11/2026 | 04/11/2026 | [IAM Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) |
| Thứ Năm | - Tìm hiểu AWS Systems Manager (SSM) và chức năng Session Manager.<br>- Tìm hiểu cách quản lý và truy cập EC2 mà không cần sử dụng SSH trực tiếp.<br>- Tìm hiểu cách kết hợp IAM Role với Systems Manager để cho phép EC2 sử dụng dịch vụ quản lý này. | 05/11/2026 | 05/11/2026 | [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| Thứ Sáu | - Tìm hiểu Amazon CloudWatch và chức năng giám sát tài nguyên AWS.<br>- Tìm hiểu CloudWatch Metrics và CloudWatch Logs.<br>- Tìm hiểu cách theo dõi trạng thái hoạt động và log của máy chủ EC2. | 06/11/2026 | 06/11/2026 | [Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |

### 3. Kết quả đạt được trong tuần 4

- Hiểu được các khái niệm cơ bản về bảo mật và quản lý quyền truy cập trong môi trường AWS.
- Hiểu được vai trò của Security Group trong việc kiểm soát lưu lượng mạng và bảo vệ tài nguyên AWS.
- Phân biệt được Inbound Rules và Outbound Rules, đồng thời hiểu cách kiểm soát truy cập thông qua port và giao thức mạng.
- Mở rộng kiến thức IAM thông qua việc tìm hiểu IAM Role, Trust Policy và EC2 Instance Profile.
- Hiểu được cách cấp quyền cho EC2 Instance để sử dụng các dịch vụ AWS mà không cần lưu thông tin đăng nhập trực tiếp trên máy chủ.
- Nắm được chức năng của AWS Systems Manager và Session Manager trong việc quản lý máy chủ EC2.
- Hiểu được vai trò của Amazon CloudWatch trong việc theo dõi Metrics và Logs.
- Củng cố kiến thức về bảo mật, quản lý truy cập và giám sát máy chủ để chuẩn bị cho các bước tìm hiểu và triển khai hạ tầng AWS tiếp theo.

### 4. References (Tài liệu tham khảo)

1. AWS Identity and Access Management – Introduction: https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
2. Amazon EC2 – Security Groups: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html
3. AWS Identity and Access Management – IAM Roles: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
4. AWS Systems Manager – User Guide: https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
5. Amazon CloudWatch – User Guide: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html