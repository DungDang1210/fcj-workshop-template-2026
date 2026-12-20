---
title: "Worklog Tuần 11"
date: 2026-12-15
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### 1. Mục tiêu tuần 11

- Tìm hiểu Amazon CloudWatch và vai trò của dịch vụ trong việc giám sát tài nguyên AWS.
- Nghiên cứu cách theo dõi các chỉ số hoạt động của EC2 Instance.
- Tìm hiểu CloudWatch Logs và cách thu thập, quản lý log từ Backend Node.js.
- Nghiên cứu CloudWatch Metrics, Alarms và cách thiết lập cảnh báo khi hệ thống phát sinh vấn đề.
- Xác định các chỉ số và log quan trọng cần theo dõi trong kiến trúc P.M.B.
- Tìm hiểu cách sử dụng CloudWatch để hỗ trợ phát hiện lỗi và theo dõi tình trạng hoạt động của Backend.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Tìm hiểu tổng quan về Amazon CloudWatch và vai trò của dịch vụ trong hệ sinh thái AWS.<br>- Nghiên cứu các thành phần chính như Metrics, Logs, Alarms và Dashboards.<br>- Phân tích nhu cầu giám sát tài nguyên EC2 và Backend của dự án P.M.B. | 21/12/2026 | 21/12/2026 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/) |
| Thứ Ba | - Tìm hiểu CloudWatch Metrics và các chỉ số giám sát cơ bản của EC2 Instance.<br>- Nghiên cứu các chỉ số như CPU Utilization, Network In/Out và trạng thái hoạt động của Instance.<br>- Xác định các chỉ số phù hợp để theo dõi máy chủ Backend P.M.B. | 22/12/2026 | 22/12/2026 | [EC2 CloudWatch Metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html) |
| Thứ Tư | - Tìm hiểu CloudWatch Logs và cách tổ chức dữ liệu log thông qua Log Groups và Log Streams.<br>- Nghiên cứu phương án thu thập log từ ứng dụng Backend Node.js trên EC2.<br>- Tìm hiểu vai trò của CloudWatch Agent trong việc thu thập log và các chỉ số hệ thống bổ sung. | 23/12/2026 | 23/12/2026 | [CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html); [CloudWatch Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) |
| Thứ Năm | - Tìm hiểu CloudWatch Alarms và cách thiết lập điều kiện cảnh báo dựa trên Metrics.<br>- Nghiên cứu cách sử dụng ngưỡng CPU Utilization để phát hiện tình trạng sử dụng tài nguyên bất thường.<br>- Tìm hiểu cách kết hợp CloudWatch Alarms với thông báo qua Amazon SNS khi cần thiết. | 24/12/2026 | 24/12/2026 | [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html); [Amazon SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html) |
| Thứ Sáu | - Tổng hợp các chỉ số, log và cảnh báo cần thiết để giám sát Backend P.M.B.<br>- Xác định các thành phần cần theo dõi trong kiến trúc gồm EC2 Instance, Backend Node.js và tình trạng kết nối dịch vụ liên quan.<br>- Rà soát phương án sử dụng CloudWatch để hỗ trợ phát hiện lỗi và vận hành hệ thống.<br>- Tổng hợp nội dung chuẩn bị cho giai đoạn hoàn thiện tài liệu và đánh giá kiến trúc. | 25/12/2026 | 25/12/2026 | [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/); Tài liệu nội bộ của dự án P.M.B (không công khai). |

### 3. Kết quả đạt được trong tuần 11

- Hiểu được vai trò của Amazon CloudWatch trong việc giám sát và vận hành tài nguyên AWS.
- Nắm được sự khác biệt và chức năng cơ bản của CloudWatch Metrics, Logs và Alarms.
- Xác định được các chỉ số quan trọng cần theo dõi trên EC2 Instance, bao gồm CPU Utilization và Network In/Out.
- Hiểu được cách tổ chức và quản lý log thông qua Log Groups và Log Streams.
- Nắm được vai trò của CloudWatch Agent trong việc thu thập log và các chỉ số hệ thống bổ sung.
- Hiểu được cách sử dụng CloudWatch Alarms để phát hiện các tình trạng hoạt động bất thường.
- Xác định được phương án giám sát Backend Node.js và EC2 trong kiến trúc MVP của P.M.B.
- Có cơ sở để tiếp tục hoàn thiện giải pháp monitoring và tài liệu vận hành cho dự án.

### 4. Tài liệu tham khảo

1. Amazon CloudWatch Documentation: https://docs.aws.amazon.com/cloudwatch/
2. Monitoring Amazon EC2: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring_ec2.html
3. EC2 CloudWatch Metrics: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html
4. CloudWatch Logs: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html
5. CloudWatch Agent: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html
6. CloudWatch Alarms: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html
7. Amazon SNS: https://docs.aws.amazon.com/sns/latest/dg/welcome.html
8. Internal P.M.B Project Documentation (Confidential).