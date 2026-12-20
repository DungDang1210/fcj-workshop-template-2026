---
title: "Worklog Tuần 9"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### 1. Mục tiêu tuần 9

- Tìm hiểu Amazon CloudFront và vai trò của dịch vụ trong việc phân phối nội dung Frontend.
- Nghiên cứu cách tạo CloudFront Distribution và cấu hình Origin.
- Tìm hiểu cách kết nối CloudFront với Amazon S3 thông qua Origin Access Control (OAC).
- Nghiên cứu Cache Behavior và cách định tuyến các yêu cầu đến những Origin khác nhau.
- Phân tích cách sử dụng CloudFront để phân phối nội dung Frontend từ S3 và chuyển tiếp các yêu cầu API, Socket.IO đến Backend trên EC2.
- Tìm hiểu các cấu hình bảo mật, HTTPS và caching phù hợp với hệ thống P.M.B.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Tìm hiểu tổng quan về Amazon CloudFront và mô hình Content Delivery Network (CDN).<br>- Nghiên cứu vai trò của Edge Locations trong việc phân phối nội dung đến người dùng.<br>- Phân tích lợi ích của CloudFront khi kết hợp với Amazon S3 để phân phối Frontend của P.M.B. | 07/12/2026 | 07/12/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| Thứ Ba | - Tìm hiểu cấu trúc CloudFront Distribution và khái niệm Origin.<br>- Nghiên cứu cách cấu hình S3 làm Origin để phân phối các tệp Frontend.<br>- Tìm hiểu Origin Access Control (OAC) nhằm giới hạn quyền truy cập trực tiếp vào S3 Bucket riêng tư. | 08/12/2026 | 08/12/2026 | [CloudFront Origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html); [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Thứ Tư | - Tìm hiểu Cache Behavior và cách CloudFront lựa chọn Origin dựa trên URL Path Pattern.<br>- Nghiên cứu cách sử dụng Default Behavior để phân phối Frontend từ S3.<br>- Phân tích cách cấu hình các Behavior riêng cho những đường dẫn API và Socket.IO để chuyển tiếp yêu cầu đến Backend trên EC2. | 09/12/2026 | 09/12/2026 | [Cache Behavior Settings](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) |
| Thứ Năm | - Tìm hiểu cách cấu hình HTTPS và các chính sách bảo mật khi phân phối nội dung qua CloudFront.<br>- Nghiên cứu Cache Policy và Origin Request Policy.<br>- Phân tích lý do cần tắt hoặc hạn chế caching đối với các yêu cầu API và kết nối Socket.IO nhằm đảm bảo dữ liệu động được xử lý phù hợp. | 10/12/2026 | 10/12/2026 | [CloudFront Security](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html); [Cache Policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html) |
| Thứ Sáu | - Tổng hợp cấu trúc phân phối nội dung của P.M.B thông qua CloudFront.<br>- Rà soát mối liên hệ giữa CloudFront, S3 và EC2 Backend.<br>- Kiểm tra các đường dẫn truy cập Frontend và tài nguyên tĩnh thông qua CloudFront.<br>- Tổng hợp các cấu hình cần thiết cho việc phân phối Frontend và chuyển tiếp yêu cầu đến Backend. | 11/12/2026 | 11/12/2026 | [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html); Tài liệu nội bộ của dự án P.M.B (không công khai). |

### 3. Kết quả đạt được trong tuần 9

- Hiểu được vai trò của Amazon CloudFront trong việc phân phối nội dung thông qua mạng lưới CDN.
- Nắm được các thành phần cơ bản của CloudFront Distribution, bao gồm Origin và Cache Behavior.
- Hiểu được cách CloudFront kết nối với S3 Bucket riêng tư thông qua Origin Access Control (OAC).
- Phân tích được cách sử dụng Default Behavior để phân phối Frontend và các Path Pattern riêng để định tuyến yêu cầu đến Backend.
- Hiểu được cách tổ chức định tuyến cho các đường dẫn `/api/*` và `/socket.io/*` trong hệ thống P.M.B.
- Nắm được vai trò của Cache Policy và Origin Request Policy trong việc kiểm soát caching và chuyển tiếp request.
- Xác định được CloudFront là điểm truy cập chung để phân phối Frontend và chuyển tiếp các yêu cầu đến Backend trong kiến trúc MVP của P.M.B.
- Có cơ sở để tiếp tục kiểm thử tích hợp giữa Frontend, CloudFront và Backend EC2.

### 4. Tài liệu tham khảo

1. Amazon CloudFront Developer Guide: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html
2. CloudFront Origins: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html
3. Origin Access Control: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html
4. Cache Behavior Settings: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html
5. Controlling the Cache Key: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html
6. Internal P.M.B Project Documentation (Confidential).