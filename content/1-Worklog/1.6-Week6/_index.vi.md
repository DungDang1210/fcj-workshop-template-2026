---
title: "Worklog Tuần 6"
date: 2026-11-16
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### 1. Mục tiêu tuần 6

- Tìm hiểu tổng quan về AWS Systems Manager và vai trò của dịch vụ trong việc quản lý tài nguyên AWS.
- Tìm hiểu chức năng Session Manager trong việc truy cập và quản lý EC2 Instance từ xa.
- Tìm hiểu cách sử dụng IAM Role để cấp quyền cho EC2 Instance kết nối với Systems Manager.
- Tìm hiểu vai trò của SSM Agent và các điều kiện cần thiết để EC2 Instance được quản lý bởi Systems Manager.
- Tìm hiểu cách sử dụng Session Manager để quản lý máy chủ mà không cần mở cổng SSH trực tiếp.
- Nắm được các thao tác cơ bản để kiểm tra trạng thái và quản lý Backend trên EC2 thông qua phiên làm việc từ xa.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Tìm hiểu tổng quan về AWS Systems Manager và các chức năng quản lý tài nguyên AWS.<br>- Tìm hiểu vai trò của Systems Manager trong việc quản lý máy chủ EC2 từ xa.<br>- Tìm hiểu các lợi ích của việc quản lý máy chủ tập trung thông qua dịch vụ AWS. | 16/11/2026 | 16/11/2026 | [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| Thứ Ba | - Tìm hiểu Session Manager và cách sử dụng tính năng này để truy cập EC2 Instance.<br>- Tìm hiểu sự khác biệt giữa Session Manager và phương thức truy cập máy chủ truyền thống thông qua SSH.<br>- Tìm hiểu lợi ích bảo mật khi không cần mở cổng SSH inbound trực tiếp. | 17/11/2026 | 17/11/2026 | [AWS Systems Manager – Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |
| Thứ Tư | - Tìm hiểu IAM Role và quyền cần thiết để EC2 Instance sử dụng Systems Manager.<br>- Tìm hiểu vai trò của chính sách `AmazonSSMManagedInstanceCore` trong việc cấp quyền quản lý EC2.<br>- Tìm hiểu mối liên hệ giữa IAM Role, EC2 Instance Profile và SSM Agent. | 18/11/2026 | 18/11/2026 | [Systems Manager – IAM Permissions](https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html) |
| Thứ Năm | - Tìm hiểu SSM Agent và cách Agent hỗ trợ giao tiếp giữa EC2 Instance với Systems Manager.<br>- Tìm hiểu các điều kiện kết nối cần thiết để EC2 Instance có thể được quản lý thông qua Systems Manager.<br>- Tìm hiểu cách kiểm tra trạng thái Managed Node trên AWS Console. | 19/11/2026 | 19/11/2026 | [SSM Agent](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html) |
| Thứ Sáu | - Tổng hợp quy trình truy cập EC2 bằng Session Manager.<br>- Tìm hiểu các thao tác quản lý máy chủ cơ bản thông qua phiên Session Manager.<br>- Liên hệ cách sử dụng Systems Manager với nhu cầu quản lý EC2 và vận hành Backend Node.js của dự án P.M.B. | 20/11/2026 | 20/11/2026 | [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html); [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |

### 3. Kết quả đạt được trong tuần 6

- Hiểu được vai trò của AWS Systems Manager trong việc quản lý và vận hành tài nguyên AWS.
- Nắm được chức năng Session Manager và cách sử dụng để truy cập EC2 Instance từ xa.
- Hiểu được lợi ích bảo mật của việc quản lý EC2 mà không cần mở cổng SSH inbound trực tiếp.
- Hiểu được vai trò của IAM Role và chính sách `AmazonSSMManagedInstanceCore` trong việc cấp quyền cho EC2 sử dụng Systems Manager.
- Nắm được chức năng của SSM Agent và các điều kiện cơ bản để EC2 Instance trở thành Managed Node.
- Hiểu được quy trình tổng quan để truy cập và quản lý EC2 thông qua Session Manager.
- Có nền tảng để áp dụng Systems Manager vào quá trình quản lý máy chủ và vận hành Backend của dự án P.M.B.

### 4. References (Tài liệu tham khảo)

1. AWS Systems Manager – User Guide: https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
2. AWS Systems Manager – Session Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html
3. Systems Manager – Setting Up Instance Permissions: https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-instance-permissions.html
4. AWS Systems Manager – SSM Agent: https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html