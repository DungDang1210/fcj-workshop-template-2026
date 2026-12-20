---
title: "Worklog Tuần 7"
date: 2026-11-23
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### 1. Mục tiêu tuần 7

- Tìm hiểu cách xây dựng Backend cho dự án P.M.B bằng Node.js.
- Tìm hiểu vai trò của Express.js trong việc xây dựng REST API.
- Tìm hiểu Socket.IO và nhu cầu giao tiếp thời gian thực trong game multiplayer.
- Nghiên cứu MongoDB Atlas và cách tổ chức dữ liệu cho người chơi, phòng chơi và trạng thái trận đấu.
- Phân tích cách Backend xử lý yêu cầu từ Client, quản lý dữ liệu và đồng bộ trạng thái giữa những người chơi.
- Xác định mối liên hệ giữa Backend Node.js, Socket.IO và MongoDB Atlas trong kiến trúc hệ thống P.M.B.

### 2. Các công việc đã thực hiện trong tuần

| Thứ | Công việc đã thực hiện | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| Thứ Hai | - Tìm hiểu tổng quan về Node.js và vai trò của Node.js trong việc xây dựng Backend cho ứng dụng web.<br>- Nghiên cứu cấu trúc cơ bản của một Backend project và cách quản lý các module, package bằng npm.<br>- Liên hệ nhu cầu xử lý các yêu cầu từ Client trong dự án P.M.B. | 23/11/2026 | 23/11/2026 | [Node.js Documentation](https://nodejs.org/en/docs); [npm Documentation](https://docs.npmjs.com/) |
| Thứ Ba | - Tìm hiểu Express.js và cách xây dựng REST API bằng Node.js.<br>- Nghiên cứu cách tổ chức các endpoint để xử lý những chức năng như đăng nhập, tạo phòng và tham gia phòng.<br>- Phân tích luồng trao đổi dữ liệu giữa Frontend và Backend thông qua HTTP request và response. | 24/11/2026 | 24/11/2026 | [Express.js Documentation](https://expressjs.com/) |
| Thứ Tư | - Tìm hiểu Socket.IO và cơ chế giao tiếp hai chiều giữa Client và Server.<br>- Nghiên cứu cách sử dụng Events để trao đổi dữ liệu trong môi trường multiplayer.<br>- Phân tích nhu cầu đồng bộ thông tin người chơi, trạng thái phòng và tiến trình trận đấu trong P.M.B. | 25/11/2026 | 25/11/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/) |
| Thứ Năm | - Tìm hiểu MongoDB Atlas và mô hình lưu trữ dữ liệu dạng document.<br>- Nghiên cứu cách tổ chức dữ liệu liên quan đến người chơi, phòng chơi và kết quả trận đấu.<br>- Tìm hiểu cách Backend Node.js kết nối và trao đổi dữ liệu với MongoDB Atlas. | 26/11/2026 | 26/11/2026 | [MongoDB Atlas Documentation](https://www.mongodb.com/docs/atlas/); [MongoDB Node.js Driver](https://www.mongodb.com/docs/drivers/node/current/) |
| Thứ Sáu | - Tổng hợp vai trò của Node.js, Express.js, Socket.IO và MongoDB Atlas trong hệ thống Backend.<br>- Phân tích luồng xử lý từ Client đến Backend và cơ sở dữ liệu.<br>- Làm rõ các thành phần Backend cần thiết để hỗ trợ quản lý phòng và giao tiếp thời gian thực trong P.M.B. | 27/11/2026 | 27/11/2026 | [Node.js Documentation](https://nodejs.org/en/docs); [Socket.IO Documentation](https://socket.io/docs/v4/); [MongoDB Atlas Documentation](https://www.mongodb.com/docs/atlas/) |

### 3. Kết quả đạt được trong tuần 7

- Hiểu được vai trò của Node.js trong việc xây dựng Backend cho ứng dụng web.
- Nắm được cách Express.js hỗ trợ xây dựng REST API và xử lý các yêu cầu từ Client.
- Hiểu được cơ chế giao tiếp hai chiều của Socket.IO và tầm quan trọng của việc đồng bộ dữ liệu trong game multiplayer.
- Nắm được cách MongoDB Atlas tổ chức và lưu trữ dữ liệu theo mô hình document.
- Xác định được các nhóm dữ liệu chính cần quản lý trong P.M.B, bao gồm thông tin người chơi, phòng chơi và trạng thái trận đấu.
- Hiểu được mối liên hệ giữa Client, Backend Node.js, Socket.IO và MongoDB Atlas.
- Có cơ sở để tiếp tục nghiên cứu và triển khai Backend cho dự án P.M.B trong các tuần tiếp theo.

### 4. Tài liệu tham khảo

1. Node.js Documentation: https://nodejs.org/en/docs
2. npm Documentation: https://docs.npmjs.com/
3. Express.js Documentation: https://expressjs.com/
4. Socket.IO Documentation: https://socket.io/docs/v4/
5. MongoDB Atlas Documentation: https://www.mongodb.com/docs/atlas/
6. MongoDB Node.js Driver: https://www.mongodb.com/docs/drivers/node/current/