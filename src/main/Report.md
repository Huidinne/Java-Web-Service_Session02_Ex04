# Phần 2 - Báo cáo phân tích kiến trúc

## Báo cáo đề xuất kiến trúc tích hợp Web Service

### Mục tiêu

Lựa chọn kiến trúc Web Service phù hợp cho hai hệ thống của công ty tài chính:

- Hệ thống Legacy Core Banking
- Hệ thống Microservices hiện đại

Mục tiêu là đảm bảo:

- Tính toàn vẹn dữ liệu
- Độ bảo mật cao
- Hiệu suất tốt
- Khả năng mở rộng linh hoạt
- Dễ dàng tích hợp và bảo trì trong dài hạn

---

## Đề xuất kiến trúc

### 1. Đối với hệ thống Legacy Core Banking

**Khuyến nghị: Sử dụng SOAP**

**Lý do lựa chọn**

- Hệ thống xử lý giao dịch tài chính yêu cầu tính chính xác tuyệt đối.
- SOAP hỗ trợ tiêu chuẩn bảo mật WS-Security:
    - Digital Signature (Chữ ký số)
    - Message Encryption (Mã hóa thông điệp)
    - Authentication (Xác thực)
- Hỗ trợ giao dịch phân tán thông qua:
    - WS-Transaction
    - WS-ReliableMessaging
- Có khả năng đảm bảo tính nhất quán và độ tin cậy của dữ liệu.

**Lợi ích**

- Độ bảo mật cao
- Tính ổn định tốt
- Phù hợp với môi trường doanh nghiệp lớn
- Tuân thủ các tiêu chuẩn tài chính quốc tế

**Hạn chế**

- XML có kích thước lớn
- Hiệu suất thấp hơn REST
- Triển khai và bảo trì phức tạp

---

### 2. Đối với hệ thống Microservices mới

**Khuyến nghị: Sử dụng REST**

**Lý do lựa chọn**

- Hệ thống web/mobile cần khả năng phản hồi nhanh.
- Cần triển khai liên tục các tính năng mới.
- Cần khả năng mở rộng linh hoạt theo lượng người dùng.

**Lợi ích**

- Sử dụng JSON nhẹ hơn XML
- Hiệu suất cao
- Dễ phát triển
- Dễ triển khai CI/CD
- Hỗ trợ Stateless giúp mở rộng hệ thống dễ dàng

**Hạn chế**

- Không hỗ trợ sẵn các chuẩn bảo mật doanh nghiệp như SOAP
- Cần tích hợp thêm:
    - HTTPS
    - JWT
    - OAuth2
    - API Gateway

---

## Kiến trúc tích hợp đề xuất

```text
Legacy Core Banking
        ↓
      SOAP
        ↓
 API Gateway / Adapter Layer
        ↓
      REST API
        ↓
Microservices
        ↓
Web / Mobile Applications
```

**Ý nghĩa của mô hình**

- Hệ thống cũ tiếp tục vận hành ổn định với SOAP.
- API Gateway đóng vai trò trung gian chuyển đổi dữ liệu.
- Hệ thống mới sử dụng REST để tăng tốc độ và khả năng mở rộng.
- Giảm rủi ro khi chuyển đổi toàn bộ hệ thống cùng lúc.

---

## Glossary

### SOAP (Simple Object Access Protocol)

- Là giao thức Web Service dựa trên XML.
- Hỗ trợ nhiều giao thức truyền tải:
    - HTTP
    - SMTP
    - FTP
- Có thể hoạt động theo Stateful hoặc Stateless.
- Hỗ trợ WS-Security.
- Phù hợp với hệ thống doanh nghiệp lớn.

---

### REST (Representational State Transfer)

- Là kiến trúc Web Service dựa trên tài nguyên.
- Sử dụng các HTTP Methods:
    - GET
    - POST
    - PUT
    - DELETE
- Thường sử dụng JSON.
- Hoạt động theo Stateless.
- Hiệu suất cao.
- Phù hợp với ứng dụng web và mobile hiện đại.

---

## Kết luận

Đề xuất cuối cùng:

- Legacy Core Banking → SOAP
- Microservices hiện đại → REST
- Mô hình triển khai → SOAP kết hợp REST thông qua API Gateway

Kiến trúc này giúp cân bằng giữa độ bảo mật, hiệu suất, khả năng mở rộng và chi phí phát triển lâu dài của doanh nghiệp.