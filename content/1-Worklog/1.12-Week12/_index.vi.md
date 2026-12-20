---
title: "Worklog Tuần 12"
date: 2026-12-15
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### 1. Mục tiêu tuần 12

- Tìm hiểu và đánh giá các phương pháp tối ưu chi phí khi sử dụng các dịch vụ AWS trong dự án P.M.B.
- Rà soát kiến trúc hệ thống và vai trò của từng dịch vụ AWS trong MVP.
- Kiểm tra các yếu tố có thể ảnh hưởng đến chi phí vận hành, bao gồm EC2, S3, CloudFront và CloudWatch.
- Tổng hợp tài liệu về kiến trúc, triển khai, bảo mật, kiểm thử và giám sát hệ thống.
- Chuẩn bị tài liệu tổng kết và đánh giá các giới hạn hiện tại của hệ thống.

### 2. Các công việc dự kiến thực hiện trong tuần

| Thứ | Công việc dự kiến thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | Tìm hiểu AWS Cost Explorer và AWS Budgets. Rà soát các yếu tố ảnh hưởng đến chi phí của EC2, EBS, S3 và CloudFront. Xem xét ngân sách và mức sử dụng tài nguyên AWS của dự án. | 28/12/2026 | 28/12/2026 | AWS Cost Explorer Documentation; AWS Budgets Documentation |
| Thứ Ba | Rà soát kiến trúc AWS của P.M.B, bao gồm Amazon CloudFront, Amazon S3, Amazon EC2, IAM và AWS Systems Manager. Kiểm tra luồng truy cập từ CloudFront đến S3 và các đường dẫn `/api/*`, `/socket.io/*` đến Backend trên EC2. | 29/12/2026 | 29/12/2026 | AWS Architecture Documentation; Amazon CloudFront Documentation; Amazon S3 Documentation |
| Thứ Tư | Đánh giá các yếu tố liên quan đến chi phí và bảo mật khi vận hành hệ thống. Tìm hiểu chi phí phát sinh từ CloudWatch Logs, Metrics và Alarms; rà soát phương án giám sát Backend trên EC2 mà không mở rộng quá mức phạm vi MVP. | 30/12/2026 | 30/12/2026 | Amazon CloudWatch Documentation; AWS Pricing Documentation; AWS Well-Architected Framework |
| Thứ Năm | Tổng hợp và hoàn thiện tài liệu dự án, bao gồm sơ đồ kiến trúc AWS, quy trình triển khai, cấu hình bảo mật, kết quả kiểm thử, phương án giám sát và các lưu ý về chi phí. Rà soát những giới hạn còn tồn tại trước khi tổng kết dự án. | 31/12/2026 | 31/12/2026 | AWS Documentation; Internal P.M.B Project Documentation (Confidential) |

### 3. Kết quả dự kiến

- Nắm được các yếu tố chính ảnh hưởng đến chi phí vận hành hệ thống P.M.B trên AWS.
- Tổng hợp được phương án theo dõi ngân sách và kiểm soát chi phí thông qua AWS Budgets và AWS Cost Explorer.
- Rà soát kiến trúc MVP sử dụng Amazon CloudFront, Amazon S3, Amazon EC2, IAM và AWS Systems Manager, kết hợp MongoDB Atlas.
- Xác định vai trò của Amazon CloudWatch trong phương án giám sát Backend và lưu ý các chi phí liên quan trước khi triển khai.
- Hoàn thiện tài liệu tổng kết về kiến trúc, triển khai, bảo mật, kiểm thử và các giới hạn của hệ thống.

### 4. References

1. Internal P.M.B Project Documentation (Confidential).
2. AWS Documentation: https://docs.aws.amazon.com/
3. AWS Cost Explorer: https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html
4. AWS Budgets: https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html
5. Amazon CloudWatch: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
6. AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
7. AWS Pricing: https://aws.amazon.com/pricing/

---

