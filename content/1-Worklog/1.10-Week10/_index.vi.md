---
title: "Worklog Tuần 10"
date: 2026-12-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### 1. Mục tiêu tuần 10

- Kiểm tra khả năng hoạt động của các thành phần trong kiến trúc AWS của dự án P.M.B.
- Kiểm tra khả năng truy cập Frontend và các tài nguyên game thông qua Amazon CloudFront.
- Kiểm tra luồng chuyển tiếp yêu cầu API từ CloudFront đến Backend Node.js trên EC2.
- Kiểm tra kết nối thời gian thực giữa Client và Backend thông qua Socket.IO.
- Kiểm tra khả năng kết nối giữa Backend Node.js và MongoDB Atlas.
- Phân tích lỗi phát sinh trong quá trình tích hợp và tìm hiểu các phương pháp khắc phục.
- Tổng hợp kết quả kiểm thử để chuẩn bị cho giai đoạn giám sát và tối ưu hệ thống.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Rà soát kiến trúc triển khai P.M.B gồm Amazon S3, CloudFront, EC2 và MongoDB Atlas.<br>- Kiểm tra cấu hình các Origin và Cache Behavior trên CloudFront.<br>- Xác định các luồng truy cập chính cần kiểm thử giữa Frontend và Backend. | 14/12/2026 | 14/12/2026 | Tài liệu nội bộ của dự án P.M.B (không công khai); AWS Documentation |
| Thứ Ba | - Kiểm tra khả năng truy cập Frontend thông qua CloudFront.<br>- Kiểm tra phản hồi HTTP của trang chủ và một số tài nguyên game như hình ảnh nhân vật, hình ảnh vật phẩm.<br>- Rà soát các lỗi liên quan đến đường dẫn tài nguyên và quá trình phân phối nội dung từ S3. | 15/12/2026 | 15/12/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html); [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/) |
| Thứ Tư | - Kiểm tra luồng chuyển tiếp yêu cầu từ CloudFront đến Backend EC2 thông qua đường dẫn `/api/*`.<br>- Kiểm tra API Health và khả năng phản hồi của Backend Node.js.<br>- Rà soát các lỗi liên quan đến Origin, HTTP response và cấu hình kết nối Backend. | 16/12/2026 | 16/12/2026 | [CloudFront Cache Behaviors](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html); [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/) |
| Thứ Năm | - Kiểm tra cấu hình chuyển tiếp kết nối Socket.IO thông qua đường dẫn `/socket.io/*`.<br>- Tìm hiểu các yêu cầu cần thiết để duy trì kết nối thời gian thực giữa Client và Backend.<br>- Kiểm tra kết nối giữa Backend Node.js và MongoDB Atlas, đồng thời rà soát log khi phát sinh lỗi. | 17/12/2026 | 17/12/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/); [MongoDB Atlas Documentation](https://www.mongodb.com/docs/atlas/); [AWS Systems Manager Documentation](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) |
| Thứ Sáu | - Tổng hợp kết quả kiểm thử các thành phần Frontend, CloudFront, Backend và Database.<br>- Ghi nhận các lỗi đã phát hiện, nguyên nhân và hướng xử lý tương ứng.<br>- Rà soát lại luồng giao tiếp tổng thể của hệ thống P.M.B.<br>- Xác định các nội dung cần theo dõi trong giai đoạn giám sát bằng AWS CloudWatch. | 18/12/2026 | 18/12/2026 | Tài liệu nội bộ của dự án P.M.B (không công khai); [AWS CloudWatch Documentation](https://docs.aws.amazon.com/cloudwatch/) |

### 3. Kết quả đạt được trong tuần

- Rà soát được mối liên hệ giữa Amazon S3, CloudFront, EC2 Backend và MongoDB Atlas trong kiến trúc P.M.B.
- Kiểm tra được khả năng truy cập Frontend và một số tài nguyên game thông qua CloudFront.
- Hiểu được luồng chuyển tiếp yêu cầu API từ CloudFront đến Backend EC2.
- Nắm được các yêu cầu cấu hình cần thiết để hỗ trợ kết nối Socket.IO thông qua CloudFront.
- Xác định được vai trò của MongoDB Atlas trong việc lưu trữ dữ liệu và hỗ trợ hoạt động của Backend.
- Có phương pháp kiểm tra và phân tích lỗi thông qua HTTP response, API Health và log của Backend.
- Tổng hợp được các nội dung cần theo dõi để chuẩn bị tích hợp AWS CloudWatch vào hệ thống.

### 4. Tài liệu tham khảo

1. Internal P.M.B Project Documentation (Confidential).
2. Amazon S3 Documentation: https://docs.aws.amazon.com/s3/
3. Amazon CloudFront Developer Guide: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
4. CloudFront Cache Behavior Settings: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html
5. Amazon EC2 Documentation: https://docs.aws.amazon.com/ec2/
6. Socket.IO Documentation: https://socket.io/docs/v4/
7. MongoDB Atlas Documentation: https://www.mongodb.com/docs/atlas/
8. AWS Systems Manager: https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html
9. Amazon CloudWatch Documentation: https://docs.aws.amazon.com/cloudwatch/