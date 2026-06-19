Phần 1 - Phân tích logic
1. Session-based Authentication
   Ưu điểm

1. Dễ triển khai

Spring Security hỗ trợ Session rất tốt.

Login
↓
Server tạo Session
↓
Lưu vào RAM/Redis
↓
Trả SessionID cho client

2. Thu hồi quyền dễ dàng

Nếu muốn ép user logout:

Xóa Session trên server

là xong.

JWT khó làm điều này hơn vì token vẫn còn hiệu lực đến khi hết hạn.

Nhược điểm

1. Khả năng mở rộng kém

Mỗi user đăng nhập đều có Session:

User 1 -> Session A
User 2 -> Session B
User 3 -> Session C
...

Hàng triệu user:

RAM tăng mạnh

2. Khó trong môi trường phân tán

Ví dụ có:

Load Balancer
↓
┌────┴────┐
Server A  Server B

User login ở:

Server A

Session nằm ở:

Server A

Request tiếp theo đi sang:

Server B

thì Session không tồn tại.

Giải pháp:

Sticky Session
hoặc
Redis Session Store

=> tăng độ phức tạp.

2. JWT Authentication
   Ưu điểm

1. Stateless

Server không lưu trạng thái đăng nhập.

JWT chứa thông tin user

Mỗi request:

Bearer Token

được gửi lên.

Server chỉ:

Verify Signature

không cần tra Session.

2. Scale tốt cho hàng triệu người dùng

Vì không lưu Session:

RAM gần như không tăng theo số user

Rất phù hợp cho:

Blockchain Explorer

với lượng truy cập cực lớn.

3. Hỗ trợ Mobile/API tốt

Mobile App:

Authorization: Bearer xxx

Web:

Authorization: Bearer xxx

Microservice:

Service A -> JWT -> Service B

rất thuận tiện.

Nhược điểm

1. Khó thu hồi token

Ví dụ token còn:

2 giờ

thì user vẫn dùng được tới khi hết hạn.

Muốn thu hồi ngay cần:

Blacklist Token

hoặc

Refresh Token

2. Triển khai phức tạp hơn

Cần xử lý:

JWT Generation
JWT Validation
JWT Filter
Refresh Token
Role Claims
Expiration

phức tạp hơn Session.

Kết luận

Đối với Blockchain Explorer:

Yêu cầu
 Hàng triệu người dùng
 Mobile App
 API
 Microservices
 Phân tán toàn cầu

JWT đáp ứng tốt hơn Session.

Session phù hợp:

Website nội bộ
ERP
CRM nhỏ
Admin Portal

JWT phù hợp:

Blockchain Explorer
E-commerce lớn
Fintech
Microservices
Mobile App

Vì vậy giải pháp đề xuất là:

JWT Authentication

kết hợp:

Access Token + Refresh Token

để vừa mở rộng tốt vừa đảm bảo bảo mật.