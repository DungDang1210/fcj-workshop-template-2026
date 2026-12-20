---
title: "Event 1 - AI in Enterprise"
date: 2026-11-25
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AI in Enterprise

### Thông Tin Sự Kiện

- **Tên sự kiện:** AI in Enterprise
- **Ngày diễn ra:** 25/11/2026
- **Vai trò:** Người tham dự (Attendee)
- **Chủ đề chính:** AI trong doanh nghiệp, AWS Bedrock AgentCore, bảo mật AI và phát triển AI Agent.

### Mục Đích Của Sự Kiện

Sự kiện được tổ chức nhằm mang đến góc nhìn thực tế về cách ứng dụng Trí tuệ nhân tạo (AI) trong môi trường doanh nghiệp, thay vì chỉ sử dụng AI cho mục đích học tập hoặc thử nghiệm cá nhân.

Các mục tiêu chính bao gồm:

- Tìm hiểu sự khác biệt giữa ứng dụng AI trong môi trường học thuật và môi trường doanh nghiệp.
- Hiểu rõ các yêu cầu bảo mật khi tích hợp AI vào hệ thống kinh doanh.
- Tìm hiểu vai trò của điện toán đám mây trong việc phát triển và vận hành ứng dụng AI.
- Thảo luận về cách sử dụng AI một cách hợp lý và có trách nhiệm trong thực tế.
- Giới thiệu quy trình xây dựng và cấu hình AI Agent bằng AWS Bedrock AgentCore.

### Danh Sách Diễn Giả

Sự kiện có sự tham gia của ba diễn giả chia sẻ kiến thức và kinh nghiệm thực tế về AI trong doanh nghiệp:

- **Khang**
- **Hiếu**
- **Bảo**

### Nội Dung Nổi Bật

#### 1. Ứng Dụng AI Trong Môi Trường Doanh Nghiệp

Một trong những nội dung chính của sự kiện là cách các tổ chức và doanh nghiệp lớn ứng dụng AI Agent để giải quyết những vấn đề trong vận hành và cải thiện quy trình làm việc.

Thông qua các phần trình bày, có thể thấy rằng việc triển khai AI trong doanh nghiệp không chỉ đơn giản là kết nối ứng dụng với một mô hình ngôn ngữ. Hệ thống còn cần được thiết kế với hạ tầng phù hợp, cơ chế phân quyền, bảo vệ dữ liệu, giám sát và khả năng mở rộng.

#### 2. Giới Thiệu AWS Bedrock AgentCore

Một phần đáng chú ý của sự kiện tập trung vào AWS Bedrock AgentCore và vai trò của dịch vụ này trong quá trình xây dựng, triển khai và vận hành AI Agent.

Các thành phần và khái niệm quan trọng được giới thiệu bao gồm:

- **AgentCore Memory:** Quản lý thông tin mà Agent lưu giữ và truy xuất trong các lần tương tác.
- **AgentCore Observability:** Theo dõi hoạt động và kiểm tra cách Agent thực hiện các tác vụ.
- **Bedrock AgentCore Gateway Authorization:** Kiểm soát quyền truy cập vào các công cụ và tài nguyên được kết nối với Agent.
- **AgentCore Mapping:** Tìm hiểu cách tổ chức các thành phần và mối liên hệ trong môi trường Agent.
- **Inbound và Outbound Communication:** Tìm hiểu cách thông tin được tiếp nhận và gửi ra khỏi quy trình hoạt động của Agent.

Bên cạnh đó, phần trình diễn còn giới thiệu các bước cơ bản để cấu hình Agent, kiểm tra kết quả phản hồi và tìm nguyên nhân khi Agent hoạt động không như mong đợi.

#### 3. Những Thách Thức Trong Quản Lý Bộ Nhớ AI Agent

Sự kiện nhấn mạnh rằng quản lý bộ nhớ là một trong những vấn đề quan trọng khi xây dựng các hệ thống AI Agent.

Một số thách thức chính được đề cập gồm:

- **Storage Scalability:** Khả năng mở rộng khi lượng thông tin được lưu trữ ngày càng tăng.
- **Memory Refresh:** Cập nhật thông tin đã lưu để đảm bảo dữ liệu luôn phù hợp và có giá trị.
- **Integration Complexity:** Khó khăn khi kết nối hệ thống bộ nhớ với nhiều ứng dụng và dịch vụ khác nhau.
- **Privacy and Security:** Bảo vệ thông tin nhạy cảm và ngăn chặn truy cập trái phép.
- **Retrieval Accuracy:** Đảm bảo Agent truy xuất đúng thông tin cần thiết khi xử lý yêu cầu.
- **Observability:** Theo dõi và hiểu được cách bộ nhớ ảnh hưởng đến hành vi cũng như kết quả của Agent.

Những nội dung này giúp làm rõ lý do cần xem xét việc quản lý bộ nhớ ngay từ giai đoạn thiết kế kiến trúc AI Agent.

#### 4. Human-in-the-Loop và Điều Phối AI Agent

Một khái niệm quan trọng khác được giới thiệu là Human-in-the-Loop, tức đưa con người tham gia giám sát và kiểm soát quy trình hoạt động của AI.

Quy trình có thể được hiểu thông qua ba giai đoạn:

- **Request:** Agent tiếp nhận yêu cầu hoặc nhiệm vụ.
- **Proposal:** Agent phân tích và đưa ra đề xuất thực hiện.
- **Approval Gate:** Con người kiểm tra và phê duyệt đề xuất trước khi hệ thống thực hiện, khi cần thiết.

Ngoài ra, sự kiện còn giới thiệu một số công cụ hỗ trợ:

- **Strands:** Framework hỗ trợ xây dựng và kiểm soát quá trình điều phối các Agent.
- **Langfuse:** Nền tảng quan sát hoạt động AI, hỗ trợ theo dõi quy trình thực thi, các bước xử lý và lời gọi công cụ của Agent.

Các công cụ này cho thấy tầm quan trọng của việc duy trì khả năng kiểm soát và quan sát trong quá trình vận hành AI Agent.

#### 5. Góc Nhìn Kỹ Thuật: Bảo Mật AI và Bảo Vệ Dữ Liệu

Các nội dung kỹ thuật nhấn mạnh rằng bảo mật cần được xem là yêu cầu nền tảng khi thiết kế hệ thống AI trong doanh nghiệp.

Một số vấn đề quan trọng bao gồm:

- Bảo vệ AI trước các đầu vào độc hại và những yêu cầu có khả năng khai thác hệ thống.
- Tách biệt dữ liệu huấn luyện với thông tin riêng tư của người dùng.
- Ngăn chặn truy cập trái phép vào những dữ liệu nhạy cảm như email, địa chỉ thanh toán và thông tin cá nhân.
- Thiết kế hệ thống bộ nhớ có khả năng mở rộng mà không tạo ra điểm nghẽn hiệu năng.
- Duy trì cơ chế kiểm soát quyền truy cập khi Agent tương tác với công cụ và dịch vụ bên ngoài.

### Những Kiến Thức Và Bài Học Rút Ra

#### 1. Hiểu Rõ Hơn Về Enterprise AI

Sự kiện giúp phân biệt rõ hơn giữa việc thử nghiệm AI và triển khai AI trong môi trường doanh nghiệp.

Một giải pháp AI có thể vận hành trong thực tế cần xem xét nhiều yếu tố bên cạnh hiệu suất của mô hình:

- **Reliability:** Đảm bảo hệ thống hoạt động ổn định và cung cấp kết quả đáng tin cậy.
- **Cost Management:** Kiểm soát chi phí hạ tầng và việc sử dụng mô hình AI.
- **Security:** Bảo vệ hệ thống và thông tin nhạy cảm của doanh nghiệp.
- **Scalability:** Đáp ứng nhu cầu khi số lượng người dùng và khối lượng công việc tăng lên.
- **Data Pipelines:** Quản lý quá trình thu thập, xử lý và truy xuất dữ liệu.
- **Monitoring:** Theo dõi hoạt động và phát hiện những vấn đề phát sinh.

Qua đó, có thể nhận thấy một hệ thống Enterprise AI hiệu quả phụ thuộc vào toàn bộ kiến trúc hỗ trợ chứ không chỉ riêng mô hình AI.

#### 2. Tư Duy Thiết Kế Hướng Đến Bảo Mật

Một bài học quan trọng khác là cần bảo vệ thông tin trong toàn bộ vòng đời của ứng dụng AI.

Dữ liệu cá nhân và dữ liệu doanh nghiệp cần được quản lý tách biệt với dữ liệu huấn luyện mô hình, đồng thời phải có ranh giới truy cập rõ ràng.

Hệ thống bộ nhớ cũng cần được thiết kế cẩn thận nhằm hạn chế việc lưu trữ dữ liệu không cần thiết, giảm thiểu rủi ro về quyền riêng tư và tránh các vấn đề khi mở rộng quy mô.

#### 3. Phát Triển AI Có Trách Nhiệm

Phương pháp Human-in-the-Loop cho thấy không phải mọi hành động do AI đề xuất đều nên được thực hiện tự động.

Đối với các thao tác nhạy cảm, việc có con người kiểm tra và phê duyệt sẽ tạo thêm một lớp kiểm soát, đồng thời hạn chế tác động của những quyết định sai lệch từ AI.

### Trải Nghiệm Khi Tham Gia Sự Kiện

Tham gia sự kiện **AI in Enterprise** là một trải nghiệm bổ ích, giúp mở rộng góc nhìn về cách các hệ thống AI được thiết kế và vận hành trong môi trường doanh nghiệp thực tế.

#### 1. Học Hỏi Từ Các Diễn Giả

Các diễn giả đã giới thiệu nhiều khái niệm kỹ thuật thông qua những phần giải thích và trình diễn thực tế.

Qua đó, có thêm hiểu biết về kiến trúc phía sau AI Agent, đặc biệt là cách bộ nhớ, phân quyền, giám sát và điều phối hoạt động kết hợp với nhau.

Những nội dung này cũng giúp thay đổi góc nhìn về AI: không chỉ dừng lại ở việc sử dụng các công cụ có sẵn mà còn tìm hiểu cách xây dựng và quản lý những hệ thống thông minh.

#### 2. Khám Phá Quá Trình Phát Triển AI Agent

Các phần trình diễn AWS Bedrock AgentCore giúp làm quen hơn với quy trình cấu hình Agent và kiểm tra kết quả hoạt động.

Việc tìm hiểu về debugging, quản lý bộ nhớ và cơ chế phân quyền mang lại nhiều ý tưởng hữu ích cho quá trình tự nghiên cứu và thử nghiệm phát triển AI trong tương lai.

#### 3. Hoạt Động Tương Tác Và Kết Nối

Sự kiện còn có các hoạt động mini-game tạo nên không khí học tập sôi nổi và tăng tính tương tác giữa những người tham dự.

Bên cạnh đó, cơ hội trò chuyện với các thành viên có kinh nghiệm và những người tham dự khác giúp trao đổi thêm nhiều góc nhìn, học hỏi từ những trải nghiệm thực tế và mở rộng các mối quan hệ trong lĩnh vực công nghệ.

#### 4. Động Lực Cá Nhân Và Định Hướng Trong Tương Lai

Một trong những giá trị đáng nhớ nhất sau sự kiện là có thêm động lực tìm hiểu sâu hơn về quá trình phát triển AI thay vì chỉ sử dụng các dịch vụ AI trực tuyến có sẵn.

Sự kiện khơi gợi sự quan tâm đến việc thử nghiệm các mô hình AI chạy cục bộ (Local AI), đồng thời tìm hiểu cách quản lý dữ liệu, bộ nhớ và bảo mật cho những hệ thống này.

Ngoài ra, những kiến thức được chia sẻ cũng giúp hình thành tư duy chú trọng hơn đến thiết kế AI có trách nhiệm và hạ tầng cần thiết để vận hành ứng dụng AI một cách ổn định.

### Hình Ảnh Sự Kiện

Hình ảnh dưới đây ghi lại một khoảnh khắc trong quá trình tham gia sự kiện AI in Enterprise.

<img width="2048" height="1536" alt="Hình ảnh tham gia sự kiện AI in Enterprise" src="https://github.com/user-attachments/assets/b8867e27-e214-455e-af50-2942e764c1ac" />

### Kết Luận

Sự kiện AI in Enterprise mang đến nhiều kiến thức hữu ích về kiến trúc AI trong doanh nghiệp, AWS Bedrock AgentCore, quản lý bộ nhớ Agent, bảo mật và khả năng giám sát hệ thống.

Bên cạnh kiến thức kỹ thuật, sự kiện còn giúp hình thành cách tiếp cận có trách nhiệm và có hệ thống hơn trong phát triển AI. Một ứng dụng AI thực sự hữu ích cần được xem xét đồng thời về bảo vệ dữ liệu, khả năng mở rộng, chi phí và sự giám sát của con người.

Nhìn chung, trải nghiệm này giúp củng cố sự quan tâm đối với lĩnh vực AI Engineering và tạo thêm động lực để tiếp tục tìm hiểu cách xây dựng, phát triển và vận hành AI Agent cũng như các mô hình Local AI một cách hiệu quả.