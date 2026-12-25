<div align="center">

# 🐾 VetClinic: Hệ thống Quản lý Phòng khám Thú y PawCare

**Đồ án tốt nghiệp: hệ thống microservices quản lý trọn quy trình của một phòng khám thú y**

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3.12-FF6600?logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)

[Chạy nhanh](#-chạy-nhanh) • [Kiến trúc](#-kiến-trúc) • [Chức năng](#-chức-năng) • [Kiểm thử](#-kiểm-thử) • [Báo cáo đồ án](docs/DATN_B22DCCN290-B22DCCN470-B22DCCN494.pdf)

</div>

---

## 📖 Giới thiệu

**VetClinic** số hóa toàn bộ quy trình của phòng khám thú y: chủ nuôi đặt lịch trực tuyến, lễ tân tiếp đón và thu phí, hệ thống phát số thứ tự, bác sĩ khám, phòng xét nghiệm và chẩn đoán hình ảnh làm cận lâm sàng, kê đơn, bán thuốc trừ kho và cuối cùng là báo cáo doanh thu.

### Điểm nổi bật

- **🎯 Sát nghiệp vụ thực tế**: thu tiền trước rồi mới phát số, ưu tiên ca cấp cứu, ghi công nợ khi khách bỏ về, giá được chốt tại thời điểm chỉ định
- **🧩 Kiến trúc microservices**: 6 service nghiệp vụ, API Gateway và Eureka; service nào có lưu trữ thì dùng cơ sở dữ liệu riêng
- **🔄 Nhất quán dữ liệu phân tán**: Transactional Outbox, consumer chống xử lý trùng, hàng đợi lỗi (DLQ), Circuit Breaker
- **⚡ Thời gian thực**: hàng đợi khám trên Redis, thông báo qua WebSocket và email
- **🐳 Chạy bằng một lệnh**: toàn bộ hệ thống đóng gói trong Docker Compose

---

## ✨ Chức năng

| Vai trò | Chức năng chính |
|---|---|
| **Chủ nuôi** | Đăng ký tài khoản; quản lý thú cưng; xem khung giờ trống, đặt, đổi, hủy lịch; xem lịch sử khám, kết quả xét nghiệm và đơn thuốc; nhận số thứ tự và thông báo |
| **Lễ tân** | Duyệt lịch hẹn; tiếp đón khách có hẹn, khách vãng lai và ca cấp cứu; phân công bác sĩ; thu phí khám, phí cận lâm sàng và hóa đơn cuối ca; bán thuốc theo đơn; in hóa đơn; lọc và xuất CSV các ca đã xử lý |
| **Bác sĩ** | Quản lý hàng đợi của mình và gọi số; ghi sinh hiệu, hồ sơ khám; chỉ định xét nghiệm, chẩn đoán hình ảnh, dịch vụ tại phòng; kết luận, kê và in đơn thuốc; chốt ca; xem lại các ca đã khám |
| **Kỹ thuật viên xét nghiệm / chẩn đoán hình ảnh** | Hàng đợi phòng; nhập chỉ số xét nghiệm (tự đánh giá Thấp / Bình thường / Cao); tải ảnh X-quang, siêu âm (JPEG, PNG, DICOM) |
| **Quản trị viên** | Tài khoản và nhân sự; danh mục loài, dịch vụ, bảng giá theo ngày hiệu lực; danh mục thuốc và kho; báo cáo doanh thu, hiệu suất bác sĩ, lượt khám; mở lại hồ sơ đã khóa |

### Quy tắc nghiệp vụ đáng chú ý

- **Thu trước, phát số sau.** Đóng phí khám xong mới vào hàng đợi bác sĩ; cận lâm sàng cũng phải thanh toán trước khi vào phòng.
- **Ca cấp cứu** được cấp số ngay, đứng đầu mọi hàng đợi và thu tiền sau.
- **Giá được chốt lúc chỉ định.** Thay đổi bảng giá không ảnh hưởng ca đang mở.
- **Chủ nuôi chỉ tự hủy hoặc đổi lịch** trước giờ hẹn ít nhất 2 giờ.
- **Thu tiền thuốc và trừ kho trong cùng một giao dịch.** Thiếu kho thì hủy toàn bộ; thu trùng một hóa đơn thì yêu cầu sau bị từ chối.

---

## 🧭 Kiến trúc

```mermaid
graph TB
    subgraph CLIENT["Người dùng"]
        WEB["Trình duyệt<br/>React SPA :3000"]
    end

    subgraph EDGE["Cổng vào"]
        GW["API Gateway :8080<br/>JWT, định tuyến, CORS"]
    end

    subgraph SERVICES["Service nghiệp vụ"]
        AUTH["auth :8081"]
        APPT["appointment :8082"]
        CLIN["clinical :8083"]
        BILL["billing-pharmacy :8084"]
        NOTI["notification :8085"]
        REPO["reporting :8086"]
    end

    subgraph INFRA["Hạ tầng"]
        DB[("MySQL<br/>5 cơ sở dữ liệu")]
        REDIS[("Redis<br/>hàng đợi khám")]
        MQ{{"RabbitMQ<br/>sự kiện"}}
        EUREKA["Eureka :8761"]
    end

    WEB -->|REST, WebSocket| GW
    GW --> AUTH & APPT & CLIN & BILL & NOTI & REPO

    AUTH & APPT & CLIN & BILL & REPO --> DB
    CLIN --> REDIS
    AUTH & APPT & CLIN & BILL -->|phát sự kiện| MQ
    MQ -->|nhận sự kiện| APPT & CLIN & BILL & NOTI & REPO
    SERVICES -.->|đăng ký| EUREKA
```

### Trách nhiệm của từng service

| Service | Cổng | Trách nhiệm | Cơ sở dữ liệu |
|---|---|---|---|
| `service-registry` | 8761 | Eureka, đăng ký và tìm kiếm service | – |
| `api-gateway` | 8080 | Cổng vào duy nhất: xác thực JWT, định tuyến, CORS, chặn API nội bộ | – |
| `auth-service` | 8081 | Đăng nhập, Access / Refresh Token, người dùng, nhân sự, hồ sơ bác sĩ | `pet_clinic_auth_db` |
| `appointment-service` | 8082 | Khung giờ, đặt lịch, tự đánh dấu khách không đến | `pet_clinic_appointment_db` |
| `clinical-service` | 8083 | Thú cưng, danh mục dịch vụ, đợt khám, hàng đợi, cận lâm sàng, hóa đơn dịch vụ, đơn thuốc | `pet_clinic_clinical_db` |
| `billing-pharmacy-service` | 8084 | Danh mục thuốc, giá, tồn kho, hóa đơn thuốc | `pet_clinic_billing_pharmacy_db` |
| `notification-service` | 8085 | Thông báo thời gian thực (WebSocket STOMP) và email | – |
| `reporting-service` | 8086 | Báo cáo theo mô hình CQRS, dựng từ sự kiện | `pet_clinic_reporting_db` |
| `common-library` | – | Mã dùng chung: phản hồi API, mã lỗi, bảo mật, Outbox, Feign | – |

### Giao tiếp và dữ liệu

- **Ghi giữa các service** chỉ qua sự kiện RabbitMQ. Sự kiện được lưu vào bảng `outbox_events` cùng giao dịch nghiệp vụ rồi mới gửi đi; phía nhận chống xử lý trùng bằng `processed_events`.
- **Đọc giữa các service** bằng OpenFeign, timeout 2 giây, có Circuit Breaker (Resilience4j).
- **Hàng đợi khám** dùng Redis (ZSET và script Lua nguyên tử), tự dựng lại từ MySQL khi Redis mất dữ liệu.
- **Xử lý đồng thời** bằng ràng buộc UNIQUE, khóa lạc quan `@Version`, khóa dòng và `GET_LOCK` của MySQL.
- **Khóa chính** nghiệp vụ dùng UUIDv7 (`BINARY(16)`); thời gian lưu theo UTC, ngày nghiệp vụ tính theo giờ Việt Nam.

---

## 🚀 Chạy nhanh

**Yêu cầu:** Docker Desktop (hoặc Docker Engine có Compose v2), còn trống khoảng 6 GB RAM.

```bash
# 1. Lấy mã nguồn
git clone https://github.com/napersau/vet-clinic-management.git
cd vet-clinic-management

# 2. Tạo file cấu hình, rồi điền JWT_SECRET (sinh bằng: openssl rand -hex 32)
cp .env.example .env

# 3. Build và chạy toàn bộ hệ thống (lần đầu khoảng 10 phút)
docker compose up -d --build

# 4. Chờ tất cả container ở trạng thái "healthy"
docker compose ps
```

| Địa chỉ | Dùng cho |
|---|---|
| http://localhost:3000 | Giao diện web |
| http://localhost:8080 | API Gateway |

Thêm `-f docker-compose.dev.yml` để mở RabbitMQ UI (`:15672`), Eureka (`:8761`) và Mailpit (`:8025`, hộp thư giả để xem email demo).

### Tài khoản mẫu

Mật khẩu chung là `Admin@123` (chỉ dùng cho môi trường demo).

| Vai trò | Tên đăng nhập |
|---|---|
| Quản trị viên | `admin` |
| Bác sĩ | `bs_tien` (P101), `bs_an` (P102), `bs_mai` (P103) |
| Lễ tân | `letan_hoa` |
| KTV xét nghiệm / chẩn đoán hình ảnh | `ktv_lab_minh` (P201) / `ktv_cdha_dung` (P202) |
| Chủ nuôi | `khach_lan` (thú cưng Lu, Milo), `khach_nam`, `khach_huong`, `khach_duc`, `khach_thao`, `khach_binh` |

### Gửi email thật (tùy chọn)

Mặc định email được gửi vào Mailpit. Muốn gửi qua Gmail, bỏ dấu `#` ở các dòng `MAIL_*` trong `.env` và điền [App Password](https://support.google.com/accounts/answer/185833) của Google. Không commit file `.env`.

### Lệnh thường dùng và xử lý sự cố

```bash
docker compose up -d --build clinical-service frontend   # chỉ build lại phần vừa sửa
docker compose down                                      # dừng, giữ dữ liệu
docker compose down -v                                   # dừng và XÓA dữ liệu (bắt buộc sau khi sửa file SQL trong docs/)
```

- Máy đã có MySQL chiếm cổng 3306: thêm `-f docker-compose.db.yml` (mở MySQL ra máy host ở cổng 3307, chỉ truy cập từ chính máy này).
- Docker Desktop không gắn được thư mục: thêm `-f docker-compose.nomount.yml`.

---

## 💻 Phát triển

```bash
# Backend (JDK 21, Maven)
cd vetclinic-backend
mvn clean install                                              # build và chạy unit test toàn bộ
mvn -pl common-library,clinical-service clean install          # chỉ module cần sửa

# Frontend
cd fe
cp .env.example .env                                           # REACT_APP_API_URL=http://localhost:8080
npm install
npm start                                                      # http://localhost:3000
```

Có thể chạy riêng hạ tầng bằng Docker và chạy từng service trong IDE:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mysql-server rabbitmq-broker redis mailpit service-registry
```

---

## 🧪 Kiểm thử

| Mức | Cách chạy | Nội dung |
|---|---|---|
| Unit test backend | `mvn clean install` trong `vetclinic-backend/` | Service, máy trạng thái, mã lỗi, Outbox, chống trùng sự kiện |
| Unit test frontend | `CI=true npm test` trong `fe/` | Lớp gọi API, định dạng, đọc số tiền bằng chữ, xuất CSV, kiểm tra dữ liệu |
| Kiểm tra từng service | `bash scripts/service_check.sh <module>` và các script trong `scripts/` | Chạy với MySQL, RabbitMQ, Redis thật |
| End-to-end | `docker compose down -v`, `docker compose up -d --build`, rồi `bash e2e/run_all.sh` | Luồng khám đầy đủ, thông báo, giao diện, ngoại lệ phân tán (tắt / bật RabbitMQ, Redis, service) |

Chi tiết các bộ kiểm thử đầu cuối: [e2e/README.md](e2e/README.md).

---

## 🧰 Công nghệ

**Backend**
- Java 21, Spring Boot 4.1.1, Spring Cloud 2025.1.3 (Gateway, Eureka, OpenFeign)
- Spring Security và JWT, Spring Data JPA, MapStruct, Lombok, Resilience4j

**Frontend**
- React 19 (Create React App), React Router 6, CSS thuần
- `fetch` cho REST, STOMP tự viết cho WebSocket

**Hạ tầng**
- MySQL 8.0, RabbitMQ 3.12, Redis 7
- Docker và Docker Compose, Nginx phục vụ giao diện

---

## 📁 Cấu trúc thư mục

```
.
├── vetclinic-backend/      Maven multi-module: các service và common-library
├── fe/                     Giao diện React
├── docs/                   Báo cáo đồ án (PDF), schema_init.sql, seed_demo_data.sql
├── e2e/                    Kiểm thử end-to-end trên hệ thống Docker
├── scripts/                Kiểm tra từng service với hạ tầng thật
├── docker-compose*.yml     Cấu hình chạy chính và các tùy chọn
└── .env.example            Mẫu biến môi trường
```

---

## 📚 Tài liệu

| Tài liệu | Nội dung |
|---|---|
| [Báo cáo đồ án](docs/DATN_B22DCCN290-B22DCCN470-B22DCCN494.pdf) | Khảo sát, phân tích yêu cầu, thiết kế, cài đặt và kiểm thử |
| [schema_init.sql](docs/schema_init.sql) | Lược đồ 5 cơ sở dữ liệu (52 bảng, 4 view) |
| [seed_demo_data.sql](docs/seed_demo_data.sql) | Dữ liệu demo |
| [fe/README.md](fe/README.md) | Ghi chú phần giao diện |
| [e2e/README.md](e2e/README.md) | Hướng dẫn kiểm thử đầu cuối |

---

## 👥 Thành viên

| Thành viên | Vai trò | Nhiệm vụ |
|---|---|---|
| **Lưu Minh Hiển** | Trưởng nhóm, Lập trình viên Backend | - Phân tích nghiệp vụ, tổng hợp yêu cầu chức năng, quy tắc nghiệp vụ và đặc tả Use Case (UC-01 – UC-06, UC-14, UC-15).<br>- Thiết kế cơ sở dữ liệu (ERD), biểu đồ lớp, biểu đồ tuần tự và đặc tả API cho các service phụ trách; tổng hợp quyết định kiến trúc (ADR).<br>- Xây dựng appointment-service, clinical-service (khám 2 giai đoạn, hóa đơn dịch vụ), billing-pharmacy-service và reporting-service.<br>- Cài đặt cơ chế Outbox/Idempotent, hàng đợi Redis (Lua), Circuit Breaker và kiểm thử đơn vị, tích hợp cho các phần phụ trách. |
| **Nguyễn Đức Khởi** | Backend, DevOps và tích hợp | - Khảo sát công nghệ, đặc tả Use Case (UC-07 – UC-13) và yêu cầu phi chức năng.<br>- Thiết kế kiến trúc Microservices, cơ sở dữ liệu (ERD), biểu đồ lớp, biểu đồ tuần tự và đặc tả API cho các service phụ trách; cấu hình RabbitMQ, OpenFeign và common-library.<br>- Dựng hạ tầng Docker Compose, Eureka, API Gateway (JWT, phân quyền) và dữ liệu mẫu.<br>- Xây dựng auth-service, phân hệ tiếp đón và cận lâm sàng (Xét nghiệm, CĐHA) trong clinical-service, notification-service và kiểm thử đơn vị, tích hợp liên dịch vụ. |
| **Vũ Hồng Linh** | UI/UX, Frontend | - Khảo sát trải nghiệm người dùng và thiết kế giao diện (Figma) cho Cổng khách hàng và màn hình 5 vai trò nhân viên.<br>- Phát triển toàn bộ ứng dụng Frontend (fe/ – React 19, JavaScript, CSS thuần) và đóng gói triển khai bằng Nginx.<br>- Tích hợp REST API qua API Gateway và thông báo thời gian thực qua WebSocket/STOMP.<br>- Thực hiện kiểm thử End-to-End trên giao diện người dùng, hoàn thiện trình bày báo cáo và kịch bản demo. |

---

## 🗺️ Hướng phát triển

- Gửi thông báo qua SMS
- Người dùng tự khôi phục mật khẩu
- Hoàn tiền hóa đơn thuốc
- Quản lý ca làm việc và nghỉ phép của bác sĩ
- Màn hình gọi số tại sảnh
- Giới hạn tần suất gọi API (Rate Limiting) ở Gateway

---

<div align="center">

**Đồ án tốt nghiệp của nhóm VetClinic**

[⬆ Về đầu trang](#-vetclinic-hệ-thống-quản-lý-phòng-khám-thú-y-pawcare)

</div>
