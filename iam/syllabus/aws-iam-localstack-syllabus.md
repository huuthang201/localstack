# Syllabus học AWS IAM bằng LocalStack

> Mục tiêu: học chắc IAM ở góc nhìn Java Backend/Spring Boot và cloud fundamentals. IAM trong LocalStack chủ yếu dùng để hiểu API, policy, role, permission model; khi lên AWS thật cần kiểm tra thêm behavior bảo mật thực tế.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học IAM để dùng trong các bài toán thực tế như:

- Cấu hình credential cho app backend.
- Hiểu user, group, role, policy.
- Cấp quyền tối thiểu cho S3, SQS, Lambda, ECS.
- Debug lỗi `AccessDenied`.
- Chuẩn bị kiến thức phỏng vấn AWS cơ bản.

## 2. Prerequisites

Bạn nên có sẵn:

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết dùng terminal cơ bản.
- Biết đọc JSON policy.

Kiểm tra LocalStack:

```bash
docker ps
```

Kỳ vọng thấy container `localstack` ở trạng thái `healthy`.

## 3. Kiến thức IAM cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| Principal | Chủ thể thực hiện action: user, role, service |
| IAM User | Identity lâu dài, thường dùng cho người hoặc service cũ |
| IAM Group | Nhóm user để gán policy chung |
| IAM Role | Identity được assume tạm thời, rất hay dùng cho app/service |
| Policy | JSON định nghĩa Allow/Deny action trên resource |
| Action | Hành động AWS API, ví dụ `s3:GetObject` |
| Resource | Tài nguyên bị tác động, ví dụ bucket/object ARN |
| Effect | `Allow` hoặc `Deny` |
| Least privilege | Chỉ cấp quyền tối thiểu cần thiết |
| Explicit Deny | Deny rõ ràng luôn thắng Allow |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    Dev[Developer trên Mac] -->|docker exec / awslocal| LS[LocalStack Container]
    App[Spring Boot App] -->|AWS SDK credentials| LS
    LS -->|emulate IAM API| IAM[(Local IAM)]
    App -->|gọi S3/SQS/Lambda| Services[(Local AWS Services)]
```

Ý nghĩa:

- IAM là lớp quản lý identity và permission.
- LocalStack giúp thực hành API IAM local.
- Khi dùng AWS thật, IAM là lớp bảo mật rất quan trọng và cần kiểm tra kỹ hơn LocalStack.

## 5. Setup project học

File `docker-compose.yml` gợi ý:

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
      - DEBUG=1
    volumes:
      - "./localstack-data:/var/lib/localstack"
      - "/var/run/docker.sock:/var/run/docker.sock"
```

Start:

```bash
docker compose up -d
```

## 6. Syllabus 5 buổi

### Buổi 1 — IAM căn bản: user, group, policy

Mục tiêu:

- Hiểu IAM không phải service business, mà là service bảo mật.
- Biết tạo user, group, policy.
- Biết attach policy vào user/group.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal iam create-user --user-name demo-user

docker exec -it localstack awslocal iam create-group --group-name backend-devs

docker exec -it localstack awslocal iam add-user-to-group \
  --user-name demo-user \
  --group-name backend-devs

docker exec -it localstack awslocal iam list-users

docker exec -it localstack awslocal iam list-groups
```

Bài tập:

- Tạo user `app-user`.
- Tạo group `file-service-devs`.
- Add user vào group.
- List group for user.

### Buổi 2 — Policy JSON và least privilege

Mục tiêu:

- Hiểu cấu trúc policy JSON.
- Biết đọc `Effect`, `Action`, `Resource`.
- Biết vì sao không nên dùng `Action: "*"` quá rộng.

Policy mẫu:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::demo-bucket/uploads/*"
    }
  ]
}
```

Lệnh thực hành:

```bash
docker exec -it localstack awslocal iam create-policy \
  --policy-name DemoS3UploadPolicy \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["s3:GetObject","s3:PutObject"],"Resource":"arn:aws:s3:::demo-bucket/uploads/*"}]}'

docker exec -it localstack awslocal iam list-policies
```

Bài tập:

- Viết policy chỉ cho phép `sqs:SendMessage` vào 1 queue cụ thể.
- Viết policy chỉ cho phép `s3:GetObject` nhưng không cho `s3:PutObject`.

### Buổi 3 — Role và trust policy

Mục tiêu:

- Hiểu role khác user thế nào.
- Hiểu trust policy là ai được assume role.
- Biết app/service nên dùng role thay vì hardcode access key khi chạy trên AWS thật.

Trust policy mẫu:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ecs-tasks.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Lệnh thực hành:

```bash
docker exec -it localstack awslocal iam create-role \
  --role-name file-service-task-role \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ecs-tasks.amazonaws.com"},"Action":"sts:AssumeRole"}]}'

docker exec -it localstack awslocal iam list-roles
```

Bài tập:

- Tạo role cho Lambda.
- Tạo role cho ECS task.
- Giải thích role nào cần quyền đọc S3, role nào cần quyền ghi CloudWatch Logs.

### Buổi 4 — Debug AccessDenied mindset

Mục tiêu:

- Biết cách phân tích lỗi permission.
- Biết kiểm tra principal, action, resource.
- Hiểu explicit deny luôn thắng allow.

Checklist debug:

```text
1. Ai đang gọi API? User hay role nào?
2. Action bị deny là gì? Ví dụ s3:PutObject.
3. Resource ARN có khớp không?
4. Có policy allow action đó không?
5. Có explicit deny ở đâu không?
6. Nếu là AWS thật: có SCP, permission boundary, bucket policy không?
```

Bài tập:

- Cho policy thiếu `s3:PutObject`, giải thích vì sao upload fail.
- Cho policy resource sai prefix, giải thích vì sao chỉ một số key fail.

### Buổi 5 — IAM cho backend architecture

Mục tiêu:

- Biết thiết kế permission cho service thật.
- Biết mapping IAM role với ECS/Lambda/Spring Boot app.
- Biết tránh lộ access key.

Ví dụ service file storage:

```text
file-service-task-role
- s3:PutObject vào arn:aws:s3:::file-service-bucket/uploads/*
- s3:GetObject vào arn:aws:s3:::file-service-bucket/uploads/*
- s3:DeleteObject vào arn:aws:s3:::file-service-bucket/uploads/*
- sqs:SendMessage vào file-events-queue
- logs:CreateLogStream, logs:PutLogEvents
```

Bài tập:

- Thiết kế IAM role cho service upload file.
- Thiết kế IAM role cho worker xử lý SQS message.
- Trình bày principle of least privilege.

## 7. Project cuối khóa: IAM Permission Lab

Chức năng cần có:

```text
- Tạo policy cho S3 upload/download.
- Tạo policy cho SQS producer/consumer.
- Tạo role cho Lambda.
- Tạo role cho ECS task.
- Viết README giải thích vì sao mỗi quyền là cần thiết.
```

## 8. Cheat sheet lệnh IAM với LocalStack

```bash
# List users
docker exec -it localstack awslocal iam list-users

# Create user
docker exec -it localstack awslocal iam create-user --user-name demo-user

# Create group
docker exec -it localstack awslocal iam create-group --group-name backend-devs

# Add user to group
docker exec -it localstack awslocal iam add-user-to-group \
  --user-name demo-user \
  --group-name backend-devs

# Create policy
docker exec -it localstack awslocal iam create-policy \
  --policy-name DemoPolicy \
  --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":"s3:ListBucket","Resource":"arn:aws:s3:::demo-bucket"}]}'

# List policies
docker exec -it localstack awslocal iam list-policies

# Create role
docker exec -it localstack awslocal iam create-role \
  --role-name demo-role \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
```

## 9. Những lỗi thường gặp

### Lỗi 1: Policy quá rộng

Không nên dùng lâu dài:

```json
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}
```

Hãy cấp quyền theo action/resource cụ thể.

### Lỗi 2: Nhầm role và user

User thường là identity dài hạn. Role thường được service/app assume tạm thời.

### Lỗi 3: Sai ARN resource

S3 bucket ARN và object ARN khác nhau:

```text
arn:aws:s3:::demo-bucket
arn:aws:s3:::demo-bucket/uploads/*
```

## 10. Checklist hoàn thành khóa học

- Tạo được user, group, role.
- Viết được policy JSON cơ bản.
- Giải thích được principal/action/resource/effect.
- Biết explicit deny thắng allow.
- Biết thiết kế least privilege cho S3/SQS/Lambda/ECS.
- Biết debug AccessDenied theo checklist.

## 11. Cách mô tả trong CV

```text
Practiced AWS IAM permission design using LocalStack, including users, groups, roles, trust policies, and least-privilege policies for S3, SQS, Lambda, and ECS workloads.
```

## 12. Thứ tự học ngắn gọn

```text
User/Group/Role
-> Policy JSON
-> Least Privilege
-> Trust Policy
-> AccessDenied Debugging
-> Service Roles for ECS/Lambda
```
