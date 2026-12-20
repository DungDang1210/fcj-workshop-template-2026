---
title: "Worklog Tuần 8"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### 1. Mục tiêu tuần 8

- Tìm hiểu Amazon S3 và vai trò của dịch vụ trong việc lưu trữ dữ liệu và nội dung Frontend.
- Nghiên cứu cách tạo và quản lý S3 Bucket, Objects và cấu trúc thư mục lưu trữ.
- Tìm hiểu cách lưu trữ các tệp Frontend và tài nguyên game như hình ảnh, âm thanh và các tệp build.
- Tìm hiểu các cơ chế bảo mật của Amazon S3, bao gồm Block Public Access và Bucket Policy.
- Nghiên cứu Origin Access Control (OAC) và cách sử dụng để cho phép CloudFront truy cập S3 Bucket riêng tư.
- Xác định vai trò của Amazon S3 trong kiến trúc triển khai Frontend của dự án P.M.B.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Tìm hiểu tổng quan về Amazon S3 và mô hình lưu trữ Object Storage.<br>- Nghiên cứu khái niệm Bucket, Object, Key và cách tổ chức dữ liệu trong S3.<br>- Phân tích nhu cầu lưu trữ mã nguồn Frontend sau khi build và các tài nguyên của game P.M.B. | 30/11/2026 | 30/11/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/) |
| Thứ Ba | - Tìm hiểu quy trình tạo S3 Bucket và các cấu hình cơ bản.<br>- Nghiên cứu cách upload, download và quản lý các đối tượng trong Bucket.<br>- Tìm hiểu cách tổ chức các tệp HTML, CSS, JavaScript và thư mục game assets khi triển khai Frontend. | 01/12/2026 | 01/12/2026 | [Creating a general purpose bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html); [Uploading objects](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) |
| Thứ Tư | - Nghiên cứu các cơ chế bảo mật của Amazon S3.<br>- Tìm hiểu Block Public Access và Bucket Policy để kiểm soát quyền truy cập dữ liệu.<br>- Phân tích sự khác biệt giữa việc công khai S3 Bucket và sử dụng Bucket riêng tư để lưu trữ Frontend. | 02/12/2026 | 02/12/2026 | [Blocking public access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html); [Bucket policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html) |
| Thứ Năm | - Tìm hiểu các phương án phân phối nội dung từ Amazon S3 đến người dùng.<br>- Nghiên cứu Origin Access Control (OAC) và vai trò của OAC trong việc cho phép CloudFront truy cập S3 Bucket riêng tư.<br>- Phân tích cách kết hợp S3 và CloudFront để phân phối nội dung Frontend an toàn. | 03/12/2026 | 03/12/2026 | [Restricting access to an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html); [Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Thứ Sáu | - Tổng hợp kiến thức về Amazon S3 và các phương án lưu trữ Frontend.<br>- Xác định vai trò của S3 trong việc lưu trữ mã nguồn đã build và game assets của P.M.B.<br>- Tổng hợp các yêu cầu bảo mật và chuẩn bị kiến thức cho giai đoạn nghiên cứu, cấu hình Amazon CloudFront. | 04/12/2026 | 04/12/2026 | [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/); [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### 3. Kết quả đạt được trong tuần 8

- Hiểu được mô hình Object Storage và vai trò của Amazon S3 trong việc lưu trữ dữ liệu.
- Nắm được các khái niệm Bucket, Object và cách tổ chức các tệp Frontend trong S3.
- Hiểu được cách lưu trữ các tệp build và tài nguyên game phục vụ quá trình triển khai Frontend.
- Nắm được vai trò của Block Public Access và Bucket Policy trong việc bảo vệ dữ liệu.
- Hiểu được lợi ích của việc sử dụng S3 Bucket riêng tư thay vì công khai trực tiếp nội dung lưu trữ.
- Tìm hiểu được vai trò của Origin Access Control trong việc kiểm soát quyền truy cập từ CloudFront đến S3.
- Xác định được Amazon S3 là thành phần lưu trữ Frontend trong kiến trúc MVP của P.M.B.
- Có cơ sở để tiếp tục nghiên cứu và triển khai Amazon CloudFront nhằm phân phối nội dung Frontend.

### 4. Tài liệu tham khảo

1. Amazon S3 Documentation: https://docs.aws.amazon.com/s3/
2. Creating a general purpose bucket: https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html
3. Uploading objects: https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html
4. Blocking public access: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
5. Bucket policies: https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-policies.html
6. Restricting access to an Amazon S3 origin: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/PrivateContent.html
7. Origin Access Control: https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html