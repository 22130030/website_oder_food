# FoodStack – Nền tảng đặt món ăn trực tuyến
## Tổng quan dự án
FoodStack là website đặt món ăn trực tuyến được xây dựng theo mô hình full-stack với React ở phía frontend, Spring Boot ở phía backend và MySQL để lưu trữ dữ liệu. Hệ thống hỗ trợ toàn bộ quy trình từ tìm kiếm món ăn, quản lý giỏ hàng, áp dụng voucher, đặt món và thanh toán đến theo dõi trạng thái đơn hàng.

Khách hàng có thể đăng ký bằng email, đăng nhập bằng tài khoản thông thường hoặc Google/Facebook, tìm kiếm món bằng văn bản hoặc giọng nói, đánh giá món đã mua và trò chuyện trực tiếp với quản trị viên. Trang quản trị cung cấp công cụ quản lý món ăn, người dùng, đơn hàng, voucher, thống kê và nhật ký thao tác.
## Mục tiêu chính
-Xây dựng quy trình đặt món trực tuyến thuận tiện và dễ sử dụng.
-Hỗ trợ nhiều phương thức đăng nhập và thanh toán.
-Cung cấp công cụ quản trị tập trung cho món ăn, khách hàng và đơn hàng.
-Ứng dụng WebSocket/STOMP cho tính năng hỗ trợ khách hàng theo thời gian thực.
-Ghi nhận thao tác quản trị bằng Spring AOP để tăng khả năng theo dõi hệ thống.
## Điểm nổi bật
- Tìm kiếm món ăn theo từ khóa, danh mục, khoảng giá và tình trạng còn hàng.
- Sắp xếp theo giá, tên, số lượng đã bán hoặc điểm đánh giá.
- Tìm kiếm bằng giọng nói tiếng Việt thông qua Web Speech API.
- Giỏ hàng, ghi chú món ăn, voucher và tính phí giao hàng.
- Thanh toán bằng VNPay Sandbox hoặc thanh toán khi nhận hàng (COD).
- Đăng nhập bằng JWT, Google và Facebook; xác minh email và đặt lại mật khẩu.
- Chọn địa chỉ giao hàng trên bản đồ bằng React Leaflet và OpenStreetMap.
- Đánh giá món ăn sau khi đơn hàng hoàn tất.
- Chat hỗ trợ theo thời gian thực bằng WebSocket, STOMP và SockJS.
- Mã hóa nội dung tin nhắn văn bản bằng AES-256-GCM trước khi lưu vào MySQL.
- Quản lý món ăn, người dùng, đơn hàng, voucher, thống kê và hội thoại.
- Ghi nhật ký thao tác của quản trị viên bằng Spring AOP.
## Vai trò và chức năng
| Vai trò | Chức năng chính |
|---|---|
| **Khách** | Đăng ký, đăng nhập, xem thực đơn, tìm kiếm và lọc món ăn, xem chi tiết và đánh giá. |
| **Khách hàng** | Quản lý hồ sơ và giỏ hàng, áp dụng voucher, đặt món, thanh toán bằng COD/VNPay, theo dõi hoặc hủy đơn đủ điều kiện, đánh giá món và chat với quản trị viên. |
| **Quản trị viên** | Quản lý món ăn, người dùng, đơn hàng và voucher; xem thống kê, hỗ trợ khách hàng qua chat và kiểm tra nhật ký thao tác. |
## Kiến trúc hệ thống
```mermaid
flowchart TD
    UI["Ứng dụng React"] -->|"REST API / JSON"| API["Spring Boot API"]
    UI <-->|"WebSocket / STOMP & SOCKJS"| CHAT["Dịch vụ chat"]
    API --> DB[("Cơ sở dữ liệu MySQL")]
    CHAT --> DB
    API --> EXT["VNPay, Google, Facebook và SMTP"]
```
Frontend giao tiếp với backend qua REST API. Các yêu cầu cần xác thực gửi JWT trong Authorization: Bearer <token>. Spring Security kiểm tra token và phân quyền trước khi chuyển yêu cầu đến controller. Dữ liệu nghiệp vụ được quản lý bằng Spring Data JPA và Hibernate; riêng chat thời gian thực sử dụng WebSocket/STOMP.
## Công nghệ sử dụng
| Thành phần | Công nghệ |
|---|---|
| **Frontend** | React 19, React Router, Axios, React Toastify, HTML5, CSS3 |
| **Tìm kiếm giọng nói** | Web Speech API |
| **Bản đồ** | React Leaflet, Leaflet, OpenStreetMap, Nominatim |
| **Backend** | Java 21, Spring Boot 4.0.5, Spring Web MVC, Bean Validation |
| **Bảo mật** | Spring Security, JWT, BCrypt, Google Login, Facebook Login |
| **Truy cập dữ liệu** | Spring Data JPA, Hibernate ORM |
| **Cơ sở dữ liệu** | MySQL |
| **Chat thời gian thực** | WebSocket, STOMP, SockJS |
| **Mã hóa tin nhắn** | AES-256-GCM |
| **Ghi nhật ký thao tác** | Spring AOP, annotation tùy chỉnh |
| **Thanh toán** | VNPay Sandbox, COD |
| **Email** | Spring Mail, SMTP |
| **Công cụ xây dựng** | Maven Wrapper, npm, Create React App |
## Cấu trúc thư mục
```text
website_oder_food/
├── frontend/                         # Ứng dụng React
│   ├── public/                       # Tài nguyên công khai
│   └── src/
│       ├── components/               # Component dùng chung, khách hàng và quản trị
│       ├── context/                  # Trạng thái đăng nhập và giỏ hàng
│       ├── pages/                    # Các trang xác thực, khách hàng và quản trị
│       ├── routes/                   # Khai báo route của ứng dụng
│       └── services/                 # Hàm gọi REST API
└── backend/
    └── foodstack-backend/            # Ứng dụng Spring Boot
        └── src/main/
            ├── java/com/nlufoodstack/foodstackbackend/
            │   ├── annotation/       # Annotation ghi nhật ký quản trị
            │   ├── aspect/           # Spring AOP aspect
            │   ├── config/           # Security, CORS, WebSocket và VNPay
            │   ├── controller/       # REST API và WebSocket controller
            │   ├── dto/              # Dữ liệu yêu cầu và phản hồi
            │   ├── entity/           # JPA entity
            │   ├── repository/       # Spring Data repository
            │   ├── service/          # Xử lý nghiệp vụ
            │   └── util/             # JWT, VNPay và mã hóa chat
            └── resources/            # Cấu hình ứng dụng
```
## Các nhóm dữ liệu chính
| Nhóm dữ liệu | Entity |
|---|---|
| **Người dùng và xác thực** | `User`, `Role`, `EmailVerificationCode`, `PasswordResetCode` |
| **Thực đơn** | `Category`, `FoodItem`, `Review` |
| **Mua sắm** | `CartItem`, `Voucher` |
| **Đơn hàng và thanh toán** | `Order`, `OrderItem`, `PaymentTransaction` |
| **Trò chuyện** | `ChatMessage` |
| **Nhật ký quản trị** | `AdminLog` |

Hibernate tự động cập nhật lược đồ dựa trên các JPA entity khi spring.jpa.hibernate.ddl-auto=update.
## Tổng quan REST API
| Nhóm chức năng | Endpoint chính | Quyền truy cập |
|---|---|---|
| **Xác thực** | `/api/auth/register`<br>`/api/auth/verify-register-code`<br>`/api/auth/login`<br>`/api/auth/google`<br>`/api/auth/facebook`<br>Các endpoint đặt lại mật khẩu | Công khai |
| **Món ăn và danh mục** | `/api/foods`<br>`/api/foods/{id}`<br>`/api/categories` | Công khai khi đọc |
| **Giỏ hàng** | `/api/cart`<br>`/api/cart/add`<br>`/api/cart/{foodItemId}` | Theo thông tin người dùng trong yêu cầu |
| **Thanh toán** | `/api/user/checkout`<br>`/api/user/checkout/vnpay-return` | Khách hàng; URL trả về của VNPay được truy cập công khai |
| **Đơn hàng** | `/api/user/orders`<br>`/api/user/orders/{id}`<br>`/api/user/orders/{id}/cancel` | Khách hàng |
| **Đánh giá** | `/api/foods/{foodId}/reviews`<br>`/api/user/reviews` | Công khai khi đọc; khách hàng khi tạo |
| **Hồ sơ** | `/api/profile/{userId}`<br>`/api/profile/upload-avatar`<br>`/change-password` | Khách hàng |
| **Voucher** | `/api/user/vouchers/apply`<br>`/api/admin/vouchers/**` | Khách hàng áp dụng; quản trị viên quản lý |
| **Chat** | `/api/chat/**`<br>WebSocket: `/ws-chat`<br>Gửi tin nhắn: `/app/chat.send` | Khách hàng hoặc quản trị viên |
| **Quản trị** | `/api/admin/foods`<br>`/api/admin/users`<br>`/api/admin/orders`<br>`/api/admin/statistics`<br>`/api/admin/dashboard`<br>`/api/admin/logs` | Quản trị viên |
## Quy trình đặt hàng
1. Khách hàng chọn món và thêm vào giỏ hàng.
2. Hệ thống kiểm tra tình trạng món, số lượng và đơn giá hiện tại.
3. Khách hàng nhập thông tin nhận hàng, chọn địa chỉ trên bản đồ và có thể áp dụng voucher.
4. Hệ thống tính tạm tính, phí giao hàng, mức giảm giá và tổng thanh toán.
5. Khách hàng chọn COD hoặc VNPay.
6. Với COD, đơn được tạo ở trạng thái chờ xử lý và email xác nhận được gửi ngay.
7. Với VNPay, hệ thống tạo URL thanh toán, xác minh chữ ký HMAC-SHA512 khi VNPay trả kết quả rồi cập nhật trạng thái giao dịch và đơn hàng.
8. Quản trị viên tiếp nhận và cập nhật tiến trình đơn hàng; khách hàng theo dõi trong lịch sử mua hàng.
## Chat thời gian thực
- Frontend kết nối tới /ws-chat bằng SockJS và STOMP.
- Tin nhắn được gửi đến /app/chat.send và phát theo chủ đề /topic/chat/{customerId}.
- Nội dung tin nhắn văn bản được mã hóa AES-256-GCM trước khi lưu.
- Hệ thống hỗ trợ tin nhắn văn bản, hình ảnh, số lượng chưa đọc và đánh dấu đã đọc.
- Quản trị viên có thể xem danh sách hội thoại và hỗ trợ nhiều khách hàng.
## Bảo mật và nhật ký
- Xác thực stateless bằng JWT ký với HS256.
- Mật khẩu tài khoản được mã hóa bằng BCrypt.
- Phân quyền CUSTOMER và ADMIN bằng Spring Security.
- Xác minh email khi đăng ký và cấp mã đặt lại mật khẩu qua SMTP.
- Kiểm tra chữ ký phản hồi VNPay bằng HMAC-SHA512.
- Mã hóa nội dung chat văn bản bằng AES-256-GCM với IV ngẫu nhiên.
- Spring AOP ghi nhận các thao tác tạo, sửa, xóa và thay đổi trạng thái do quản trị viên thực hiện.
## Hướng dẫn cài đặt
### Yêu cầu hệ thống
- Git
- Java Development Kit 21
- Node.js 18 trở lên và npm
- MySQL 8 hoặc phiên bản tương thích
- Tài khoản thử nghiệm cho các tích hợp tùy chọn: VNPay Sandbox, Google, Facebook và dịch vụ SMTP
### 1. Sao chép repository

```bash
git clone https://github.com/22130030/website_oder_food.git
cd website_oder_food
```

### 2. Tạo cơ sở dữ liệu MySQL

Mở MySQL và chạy câu lệnh:

```sql
CREATE DATABASE nlu_foodstack
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 3. Cấu hình backend

Mở file:

```text
backend/foodstack-backend/src/main/resources/application.properties
```

Thay các giá trị mẫu bằng thông tin cấu hình trên máy của bạn:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/nlu_foodstack
spring.datasource.username=YOUR_DB_USERNAME
spring.datasource.password=YOUR_DB_PASSWORD

spring.jpa.hibernate.ddl-auto=update

# Khóa Base64 tối thiểu 256 bit và thời hạn token tính bằng mili giây
app.jwt.secret=YOUR_BASE64_JWT_SECRET
app.jwt.expiration=86400000

# Thư mục lưu ảnh tải lên
app.upload.dir=uploads

# Đăng nhập mạng xã hội
google.client-id=YOUR_GOOGLE_CLIENT_ID
facebook.app-id=YOUR_FACEBOOK_APP_ID
facebook.app-secret=YOUR_FACEBOOK_APP_SECRET

# Đúng 32 ký tự để sử dụng AES-256
chat.encryption.secret=YOUR_32_CHARACTER_CHAT_SECRET

# VNPay Sandbox
vnpay.tmn-code=YOUR_VNPAY_TMN_CODE
vnpay.hash-secret=YOUR_VNPAY_HASH_SECRET
vnpay.pay-url=https://sandbox.vnpayment.vn/paymentv2/vpcpay.html
vnpay.return-url=http://localhost:3000/vnpay-return

# SMTP
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=YOUR_EMAIL
spring.mail.password=YOUR_APP_PASSWORD
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

Có thể tạo khóa JWT Base64 cho môi trường phát triển bằng lệnh:

```bash
openssl rand -base64 32
```

> **Lưu ý:** Không đưa mật khẩu, App Secret, khóa JWT hoặc thông tin xác thực thật lên GitHub.

### 4. Cấu hình frontend

Tạo file `frontend/.env` với nội dung:

```env
REACT_APP_FACEBOOK_APP_ID=YOUR_FACEBOOK_APP_ID
```

Google Client ID hiện được khai báo trong file:

```text
frontend/src/index.js
```

Hãy thay giá trị hiện tại bằng Client ID của ứng dụng Google OAuth của bạn.

Khi triển khai thực tế, nên chuyển cả Google Client ID sang biến môi trường.

### 5. Chạy backend

#### Trên Windows PowerShell hoặc Command Prompt

```powershell
cd backend\foodstack-backend
mvnw.cmd spring-boot:run
```

API mặc định chạy tại:

```text
http://localhost:8080
```

### 6. Chạy frontend

Mở một terminal khác tại thư mục gốc của repository và chạy:

```bash
cd frontend
npm ci
npm start
```

Ứng dụng mặc định chạy tại:

```text
http://localhost:3000
```

### 7. Tạo tài khoản quản trị cho môi trường phát triển

Sau khi đăng ký và xác minh tài khoản, có thể cấp quyền quản trị trực tiếp trong MySQL:

```sql
UPDATE users
SET role = 'ADMIN'
WHERE email = 'your-admin@example.com';
```

Đăng xuất rồi đăng nhập lại để JWT mới chứa quyền `ADMIN`.

## Kiểm thử và đóng gói

### Kiểm thử backend

```bash
cd backend/foodstack-backend
bash ./mvnw test
```

### Đóng gói backend

```bash
bash ./mvnw clean package
```

### Kiểm thử frontend

```bash
cd frontend
npm test -- --watchAll=false
```

### Build frontend

```bash
npm run build
```

## Hướng phát triển

- Chuyển toàn bộ thông tin cấu hình nhạy cảm sang biến môi trường và bổ sung file cấu hình mẫu an toàn.
- Thêm `.gitignore` để loại bỏ `node_modules`, `target`, tệp nén mã nguồn và ảnh tải lên phát sinh khi chạy.
- Bổ sung Docker Compose cho frontend, backend và MySQL.
- Sử dụng Flyway hoặc Liquibase để quản lý phiên bản cơ sở dữ liệu và dữ liệu mẫu.
- Bổ sung OpenAPI/Swagger cho tài liệu API.
- Tăng phạm vi kiểm thử đơn vị, kiểm thử tích hợp và kiểm thử đầu cuối.
- Tách URL backend và Google Client ID ở frontend thành biến môi trường.
- Lưu ảnh trên dịch vụ object storage thay vì hệ thống tệp cục bộ.
- Bổ sung giới hạn tần suất yêu cầu, log tập trung và công cụ giám sát khi triển khai production.
# Thành viên:
+ 22130030 - Lê Minh Công
+ 22130018 - Hồ Quốc Bảo
