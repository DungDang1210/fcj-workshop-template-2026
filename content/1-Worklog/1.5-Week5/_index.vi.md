---
title: "Worklog Tuần 5"
date: 2026-11-09
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### 1. Mục tiêu tuần 5

- Tìm hiểu Amazon EC2 và vai trò của dịch vụ trong việc triển khai Backend cho ứng dụng.
- Tìm hiểu cách lựa chọn loại Instance, hệ điều hành và cấu hình tài nguyên phù hợp.
- Tìm hiểu cách cấu hình Security Group để kiểm soát lưu lượng truy cập đến EC2 Instance.
- Tìm hiểu quy trình khởi tạo và quản lý EC2 Instance trên AWS.
- Tìm hiểu cách chuẩn bị môi trường Node.js để chạy Backend trên máy chủ EC2.
- Nắm được các bước cơ bản để triển khai và kiểm tra hoạt động của Backend trên EC2.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Tìm hiểu tổng quan về Amazon EC2 và vai trò của dịch vụ trong kiến trúc ứng dụng web.<br>- Tìm hiểu khái niệm EC2 Instance, Instance Type và các tùy chọn hệ điều hành.<br>- Tìm hiểu các yếu tố cần cân nhắc khi lựa chọn cấu hình máy chủ cho Backend. | 09/11/2026 | 09/11/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) |
| Thứ Ba | - Tìm hiểu quy trình khởi tạo EC2 Instance trên AWS Console.<br>- Tìm hiểu các thành phần cấu hình như AMI, Instance Type, Key Pair, Network Settings và Storage.<br>- Tìm hiểu cách lựa chọn cấu hình phù hợp với nhu cầu triển khai Backend của P.M.B. | 10/11/2026 | 10/11/2026 | [Launch an EC2 Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) |
| Thứ Tư | - Tìm hiểu cách cấu hình Security Group cho EC2 Instance.<br>- Phân biệt Inbound Rules và Outbound Rules trong quá trình kiểm soát lưu lượng mạng.<br>- Tìm hiểu cách giới hạn quyền truy cập vào các port cần thiết cho Backend, đồng thời hạn chế các kết nối không cần thiết. | 11/11/2026 | 11/11/2026 | [Amazon EC2 Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html) |
| Thứ Năm | - Tìm hiểu môi trường Amazon Linux và các thao tác quản lý máy chủ EC2 cơ bản.<br>- Tìm hiểu cách cài đặt và kiểm tra Node.js trên máy chủ.<br>- Tìm hiểu cách chuẩn bị môi trường để chạy ứng dụng Backend Node.js trên EC2. | 12/11/2026 | 12/11/2026 | [Amazon Linux 2023 User Guide](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html); [Node.js Documentation](https://nodejs.org/en/docs) |
| Thứ Sáu | - Tổng hợp quy trình triển khai Backend Node.js trên Amazon EC2.<br>- Tìm hiểu cách khởi chạy ứng dụng Backend và kiểm tra trạng thái hoạt động của dịch vụ.<br>- Ôn tập mối liên hệ giữa EC2, VPC, Subnet, Security Group và ứng dụng Backend trong kiến trúc P.M.B. | 13/11/2026 | 13/11/2026 | [Amazon EC2 Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html); [Node.js Documentation](https://nodejs.org/en/docs) |

### 3. Kết quả đạt được trong tuần 5

- Hiểu được vai trò của Amazon EC2 trong việc cung cấp môi trường máy chủ để triển khai Backend.
- Nắm được các khái niệm cơ bản về EC2 Instance, Instance Type và AMI.
- Hiểu được các thành phần cấu hình cần thiết khi khởi tạo EC2 Instance.
- Hiểu cách sử dụng Security Group để kiểm soát lưu lượng mạng đến và đi từ EC2.
- Nắm được các kiến thức cơ bản về môi trường Amazon Linux và Node.js trên máy chủ.
- Hiểu được quy trình tổng quan để chuẩn bị môi trường và triển khai Backend Node.js trên EC2.
- Củng cố kiến thức về mối liên hệ giữa EC2, VPC, Subnet và Security Group trong kiến trúc hạ tầng AWS.
- Có nền tảng để tiếp tục tìm hiểu cách quản lý EC2 từ xa và vận hành Backend trong các tuần tiếp theo.

### 4. References (Tài liệu tham khảo)

1. Amazon EC2 – Concepts: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html
2. Getting Started with Amazon EC2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
3. Amazon EC2 – Security Groups: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html
4. Amazon Linux 2023 – User Guide: https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html
5. Node.js Documentation: https://nodejs.org/en/docs