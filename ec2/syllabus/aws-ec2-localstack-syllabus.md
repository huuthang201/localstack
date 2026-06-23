# Syllabus học AWS EC2 bằng LocalStack

> Mục tiêu: học EC2 ở góc nhìn backend developer: compute instance, networking, security group, SSH, user data, image, scaling mindset. LocalStack hỗ trợ học API EC2; phần chạy VM thật cần AWS thật hoặc lab riêng.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học EC2 để dùng trong các bài toán thực tế như:

- Hiểu server chạy app trên cloud.
- Biết instance, AMI, key pair, security group.
- Deploy app đơn giản lên máy Linux.
- Hiểu network cơ bản trước khi học ECS/RDS.
- Chuẩn bị phỏng vấn AWS compute cơ bản.

## 2. Prerequisites

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết terminal Linux cơ bản.
- Biết HTTP port, SSH port.

## 3. Kiến thức EC2 cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| Instance | Máy ảo chạy trên AWS |
| AMI | Image dùng để tạo instance |
| Instance type | Cấu hình CPU/RAM/network, ví dụ `t3.micro` |
| Key pair | SSH key để login Linux instance |
| Security group | Firewall cấp instance/network interface |
| User data | Script chạy lúc instance boot lần đầu |
| EBS volume | Disk gắn với EC2 |
| Elastic IP | IP public tĩnh |
| Auto Scaling Group | Nhóm instance tự scale/heal |
| Load Balancer | Phân phối traffic tới nhiều instance |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    Dev[Developer] -->|awslocal ec2| LS[LocalStack EC2 API]
    LS -->|emulate API| EC2[(EC2 Metadata)]
    User[User] -->|HTTP| App[App on EC2 concept]
    App -->|connect| RDS[(RDS/PostgreSQL)]
```

Ý nghĩa:

- LocalStack giúp học API và resource model EC2.
- Để thực hành SSH/deploy máy ảo thật, cần AWS thật hoặc VM local.
- EC2 là nền tảng để hiểu networking trước khi học ECS.

## 5. Setup project học

Endpoint LocalStack:

```text
http://localhost:4566
```

## 6. Syllabus 6 buổi

### Buổi 1 — EC2 căn bản: instance, AMI, instance type

Mục tiêu:

- Hiểu EC2 là máy ảo cloud.
- Biết AMI và instance type.
- Biết lifecycle instance: pending, running, stopped, terminated.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal ec2 describe-instances

docker exec -it localstack awslocal ec2 run-instances \
  --image-id ami-12345678 \
  --instance-type t3.micro \
  --min-count 1 \
  --max-count 1

docker exec -it localstack awslocal ec2 describe-instances
```

Bài tập:

- Tạo một instance metadata local.
- Describe instance và tìm `InstanceId`.
- Terminate instance.

### Buổi 2 — Key pair, SSH và Linux server mindset

Mục tiêu:

- Hiểu key pair dùng để SSH.
- Biết port 22 là SSH, port 80/443 là web.
- Biết không nên expose SSH rộng rãi.

Lệnh thực hành API:

```bash
docker exec -it localstack awslocal ec2 create-key-pair \
  --key-name demo-key

docker exec -it localstack awslocal ec2 describe-key-pairs
```

Bài tập:

- Giải thích private key nằm ở đâu và vì sao không commit lên Git.
- Giải thích inbound rule SSH nên giới hạn IP như thế nào.

### Buổi 3 — Security group và networking căn bản

Mục tiêu:

- Hiểu security group là firewall stateful.
- Biết inbound/outbound rule.
- Biết mở port cho app backend.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal ec2 create-security-group \
  --group-name file-service-sg \
  --description "Security group for file service"

docker exec -it localstack awslocal ec2 authorize-security-group-ingress \
  --group-name file-service-sg \
  --protocol tcp \
  --port 8080 \
  --cidr 0.0.0.0/0

docker exec -it localstack awslocal ec2 describe-security-groups
```

Bài tập:

- Tạo SG cho app port 8080.
- Tạo SG cho database port 5432 chỉ cho app SG connect.
- Giải thích vì sao không mở DB port ra internet.

### Buổi 4 — User data và bootstrapping app

Mục tiêu:

- Hiểu user data là script chạy khi instance khởi tạo.
- Biết cài Java/Docker/app bằng bootstrap script concept.
- Biết log user data thường nằm ở cloud-init logs trên Linux.

User data mẫu:

```bash
#!/bin/bash
apt-get update -y
apt-get install -y openjdk-21-jre
mkdir -p /opt/file-service
```

Bài tập:

- Viết user data cài Java và tạo thư mục app.
- Giải thích cách debug user data fail.

### Buổi 5 — Deploy app lên EC2 concept

Mục tiêu:

- Biết các cách deploy app lên EC2.
- Biết systemd service concept.
- Biết log app và restart policy.

Flow deploy đơn giản:

```text
Build jar
Copy jar lên EC2
Set environment variables
Run bằng systemd
Expose port qua security group/load balancer
```

Bài tập:

- Viết systemd unit concept cho `file-service.jar`.
- Giải thích env var nào không nên hardcode.

### Buổi 6 — Scaling và production mindset

Mục tiêu:

- Hiểu một EC2 instance là single point of failure.
- Biết Auto Scaling Group và Load Balancer.
- Biết immutable deployment concept.

Checklist:

```text
- App có stateless không?
- File upload có lưu local disk không hay S3?
- Có health check không?
- Có log/metric không?
- Có auto restart không?
- Có backup AMI hoặc IaC không?
```

## 7. Project cuối khóa: EC2 App Deployment Design

Yêu cầu:

```text
- Thiết kế EC2 chạy Spring Boot file-service.
- Security group cho app và DB.
- User data bootstrap Java/app directory.
- Systemd unit chạy app.
- README mô tả deploy flow và failure cases.
```

## 8. Cheat sheet lệnh EC2 với LocalStack

```bash
# Describe instances
docker exec -it localstack awslocal ec2 describe-instances

# Run instance metadata
docker exec -it localstack awslocal ec2 run-instances \
  --image-id ami-12345678 \
  --instance-type t3.micro \
  --min-count 1 \
  --max-count 1

# Create key pair
docker exec -it localstack awslocal ec2 create-key-pair --key-name demo-key

# Create security group
docker exec -it localstack awslocal ec2 create-security-group \
  --group-name demo-sg \
  --description "Demo SG"

# Authorize ingress
docker exec -it localstack awslocal ec2 authorize-security-group-ingress \
  --group-name demo-sg \
  --protocol tcp \
  --port 8080 \
  --cidr 0.0.0.0/0
```

## 9. Những lỗi thường gặp

### Lỗi 1: Mở SSH 0.0.0.0/0

Không nên mở SSH toàn internet trong production.

### Lỗi 2: Lưu file upload trên local disk

EC2 có thể bị thay thế; file business nên lưu S3 hoặc storage phù hợp.

### Lỗi 3: App stateful khó scale

App stateless dễ chạy sau load balancer và auto scaling hơn.

## 10. Checklist hoàn thành khóa học

- Giải thích được EC2, AMI, instance type.
- Tạo được instance metadata bằng LocalStack API.
- Hiểu key pair và SSH.
- Tạo được security group rule.
- Giải thích được user data.
- Thiết kế được deploy Spring Boot đơn giản lên EC2.

## 11. Cách mô tả trong CV

```text
Practiced EC2 compute fundamentals with LocalStack APIs and designed a Spring Boot deployment workflow covering security groups, user data bootstrapping, systemd process management, and production scaling considerations.
```

## 12. Thứ tự học ngắn gọn

```text
Instance/AMI/Type
-> Key Pair/SSH
-> Security Group
-> User Data
-> App Deployment
-> Scaling/Load Balancer Concept
```
