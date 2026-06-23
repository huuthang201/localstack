# Syllabus học AWS RDS bằng LocalStack

> Mục tiêu: học RDS ở góc nhìn backend developer. Lưu ý: LocalStack không thay thế hoàn toàn database engine thật; phần thực hành local nên dùng PostgreSQL/MySQL container, còn LocalStack dùng để hiểu API quản lý RDS.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học RDS để dùng trong các bài toán thực tế như:

- Chạy PostgreSQL/MySQL cho Spring Boot.
- Hiểu managed database trên AWS.
- Biết security group, subnet, backup, snapshot.
- Biết connection pool và migration.
- Chuẩn bị phỏng vấn backend có AWS database.

## 2. Prerequisites

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết SQL cơ bản.
- Biết Spring Boot Data JPA hoặc JDBC.

## 3. Kiến thức RDS cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| DB instance | Máy database managed bởi AWS |
| Engine | PostgreSQL, MySQL, MariaDB, SQL Server... |
| DB subnet group | Nhóm subnet nơi RDS chạy |
| Security group | Firewall kiểm soát inbound/outbound |
| Endpoint | Host app dùng để connect DB |
| Parameter group | Cấu hình database engine |
| Backup | Backup tự động theo retention |
| Snapshot | Bản chụp DB tại thời điểm cụ thể |
| Multi-AZ | High availability qua nhiều availability zones |
| Read replica | Bản đọc phụ để scale read workload |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    App[Spring Boot App] -->|JDBC| PG[(PostgreSQL Docker)]
    Dev[Developer] -->|awslocal rds| LS[LocalStack RDS API]
    LS -->|emulate management API| RDS[(RDS Metadata)]
```

Ý nghĩa:

- Để học app connect DB: dùng PostgreSQL/MySQL Docker thật.
- Để học API RDS: dùng LocalStack.
- Khi lên AWS thật, app connect tới RDS endpoint thay vì local Docker host.

## 5. Setup project học

File `docker-compose.yml` gợi ý cho app local:

```yaml
services:
  localstack:
    container_name: localstack
    image: localstack/localstack-pro:latest
    ports:
      - "127.0.0.1:4566:4566"
      - "127.0.0.1:4510-4559:4510-4559"
    environment:
      - LOCALSTACK_AUTH_TOKEN=${LOCALSTACK_AUTH_TOKEN}
      - AWS_DEFAULT_REGION=ap-southeast-1

  postgres:
    image: postgres:16
    container_name: postgres-local
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=file_service
      - POSTGRES_USER=app
      - POSTGRES_PASSWORD=secret
```

## 6. Syllabus 6 buổi

### Buổi 1 — RDS căn bản và managed database mindset

Mục tiêu:

- Hiểu RDS là managed relational database.
- Biết khác biệt giữa database tự cài trên EC2 và RDS.
- Biết engine, instance class, storage.

Bài tập:

- So sánh EC2 PostgreSQL vs RDS PostgreSQL.
- Liệt kê việc AWS quản lý giúp: backup, patching, failover, monitoring.

### Buổi 2 — PostgreSQL local cho Spring Boot

Mục tiêu:

- Chạy PostgreSQL bằng Docker.
- Connect Spring Boot bằng JDBC URL.
- Chạy migration bằng Flyway/Liquibase.

Cấu hình `application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/file_service
    username: app
    password: secret
  jpa:
    hibernate:
      ddl-auto: validate
```

Bài tập:

- Tạo table `file_metadata`.
- Insert/list metadata file.
- Thêm migration tạo index theo `object_key`.

### Buổi 3 — RDS API với LocalStack

Mục tiêu:

- Biết các API quản lý RDS cơ bản.
- Biết create/list/delete DB instance ở mức API.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal rds describe-db-instances

docker exec -it localstack awslocal rds create-db-instance \
  --db-instance-identifier demo-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username app \
  --master-user-password secret \
  --allocated-storage 20

docker exec -it localstack awslocal rds describe-db-instances \
  --db-instance-identifier demo-db
```

Bài tập:

- Tạo RDS instance metadata `file-service-db`.
- Describe instance.
- Delete instance.

### Buổi 4 — Security, networking và connection pool

Mục tiêu:

- Hiểu RDS không nên public bừa bãi.
- Hiểu app nên connect DB trong private subnet.
- Biết connection pool tránh quá nhiều connection.

Checklist production:

```text
- RDS nằm private subnet?
- Security group chỉ cho app SG connect port 5432/3306?
- Username/password lưu ở Secrets Manager?
- HikariCP max pool size phù hợp?
- Migration chạy một lần khi deploy?
```

Bài tập:

- Giải thích vì sao không expose RDS public internet.
- Tính max connection nếu có 4 app instance, mỗi instance pool size 20.

### Buổi 5 — Backup, snapshot, restore

Mục tiêu:

- Hiểu automated backup và snapshot.
- Biết restore tạo DB mới từ snapshot.
- Biết backup không thay thế migration/versioning.

Lệnh thực hành concept:

```bash
docker exec -it localstack awslocal rds create-db-snapshot \
  --db-instance-identifier demo-db \
  --db-snapshot-identifier demo-db-snapshot-1

docker exec -it localstack awslocal rds describe-db-snapshots
```

Bài tập:

- Mô tả flow rollback khi deploy làm hỏng data.
- Phân biệt app rollback và database restore.

### Buổi 6 — Production operation mindset

Mục tiêu:

- Biết monitor CPU, memory, connection, slow query.
- Biết read replica cho đọc nhiều.
- Biết Multi-AZ cho availability.

Bài tập:

- Khi DB CPU 95%, bạn kiểm tra gì?
- Khi app báo timeout DB, bạn kiểm tra gì?
- Khi cần zero-downtime migration, cần lưu ý gì?

## 7. Project cuối khóa: Spring Boot RDS File Metadata Service

Chức năng cần có:

```text
POST /files/metadata
GET /files/{id}
GET /files?status=UPLOADED
PATCH /files/{id}/status
DELETE /files/{id}
```

Database:

```text
file_metadata
- id
- object_key
- original_filename
- content_type
- size
- status
- created_at
- updated_at
```

## 8. Cheat sheet lệnh RDS với LocalStack

```bash
# Describe DB instances
docker exec -it localstack awslocal rds describe-db-instances

# Create DB instance metadata
docker exec -it localstack awslocal rds create-db-instance \
  --db-instance-identifier demo-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username app \
  --master-user-password secret \
  --allocated-storage 20

# Create snapshot
docker exec -it localstack awslocal rds create-db-snapshot \
  --db-instance-identifier demo-db \
  --db-snapshot-identifier demo-db-snapshot-1

# Delete DB instance
docker exec -it localstack awslocal rds delete-db-instance \
  --db-instance-identifier demo-db \
  --skip-final-snapshot
```

## 9. Những lỗi thường gặp

### Lỗi 1: Tưởng LocalStack RDS thay thế database thật

Không nên. Dùng PostgreSQL/MySQL Docker để app thực sự query data.

### Lỗi 2: Public database ra internet

RDS production nên private, chỉ app được connect.

### Lỗi 3: Connection pool quá lớn

Nhiều app instance nhân với pool size có thể làm cạn connection DB.

## 10. Checklist hoàn thành khóa học

- Giải thích được RDS là managed DB.
- Connect Spring Boot với PostgreSQL local.
- Dùng migration tạo schema.
- Hiểu backup/snapshot/restore.
- Hiểu security group/private subnet.
- Biết connection pool và monitoring cơ bản.

## 11. Cách mô tả trong CV

```text
Built a Spring Boot metadata service backed by PostgreSQL and practiced AWS RDS operational concepts with LocalStack, including DB instance management, snapshots, connection pooling, and production database readiness.
```

## 12. Thứ tự học ngắn gọn

```text
Relational DB Basics
-> PostgreSQL Docker
-> Spring Boot JDBC/JPA
-> RDS API Concepts
-> Backup/Snapshot
-> Security/Connection Pool
```
