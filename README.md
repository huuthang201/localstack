# AWS LocalStack Learning Checklist

## Thứ tự học

```text
IAM -> EC2 -> S3 -> RDS -> SQS -> CloudWatch -> ECS -> Lambda
```

## IAM

File syllabus: `iam/syllabus/aws-iam-localstack-syllabus.md`

- Tạo được IAM user, group, role.
- Viết được policy JSON cơ bản.
- Giải thích được `Principal`, `Action`, `Resource`, `Effect`.
- Hiểu `Allow` và `Explicit Deny`; explicit deny luôn thắng allow.
- Hiểu role khác user thế nào.
- Hiểu trust policy là ai được assume role.
- Thiết kế được least-privilege policy cho S3, SQS, Lambda, ECS.
- Debug được lỗi `AccessDenied` theo checklist: ai gọi, action gì, resource nào, policy nào.
- Không hardcode access key trong app/image/code.

## EC2

File syllabus: `ec2/syllabus/aws-ec2-localstack-syllabus.md`

- Giải thích được EC2, AMI, instance type.
- Hiểu lifecycle instance: pending, running, stopped, terminated.
- Tạo và describe được EC2 instance metadata bằng LocalStack API.
- Hiểu key pair và SSH.
- Biết không commit private key lên Git.
- Tạo được security group và inbound rule.
- Biết không mở SSH/DB ra public internet nếu không cần.
- Hiểu user data để bootstrap instance.
- Thiết kế được deploy Spring Boot cơ bản lên EC2.
- Hiểu vì sao app nên stateless để scale bằng Load Balancer/Auto Scaling Group.

## S3

File syllabus: `s3/syllabus/aws-s3-localstack-syllabus.md`

- Tạo bucket local bằng LocalStack.
- Hiểu bucket, object, key, prefix, metadata.
- Upload/download/delete object bằng CLI.
- Dùng prefix để tổ chức object key.
- Xem metadata bằng `head-object`.
- Upload object kèm `content-type` và custom metadata.
- Tạo Spring Boot API upload file lên S3.
- Tạo presigned download URL.
- Tạo presigned upload URL.
- Giải thích được upload qua backend vs upload trực tiếp lên S3.
- Hiểu multipart upload cho file lớn.
- Biết retry từng part thay vì upload lại toàn bộ file.
- Biết xử lý presigned URL hết hạn bằng cách xin URL mới cho part đó.
- Viết được integration test cho upload/list/delete.

## RDS

File syllabus: `rds/syllabus/aws-rds-localstack-syllabus.md`

- Giải thích được RDS là managed relational database.
- Hiểu engine, DB instance, endpoint, parameter group.
- Connect Spring Boot với PostgreSQL/MySQL local bằng Docker.
- Dùng Flyway/Liquibase migration tạo schema.
- Hiểu backup, snapshot, restore.
- Biết RDS production nên nằm private subnet.
- Biết security group chỉ nên cho app connect DB port.
- Hiểu connection pool và rủi ro pool size quá lớn.
- Monitor được các chỉ số cơ bản: CPU, connection, latency, slow query.
- Phân biệt app rollback và database restore.

## SQS

File syllabus: `sqs/syllabus/aws-sqs-localstack-syllabus.md`

- Tạo queue local bằng LocalStack.
- Send, receive, delete message bằng CLI.
- Hiểu producer, consumer, message, receipt handle.
- Biết receive message không có nghĩa là message đã bị xóa.
- Giải thích được visibility timeout.
- Biết delete message chỉ sau khi xử lý thành công.
- Hiểu SQS Standard là at-least-once delivery.
- Thiết kế consumer idempotent để chịu được duplicate message.
- Cấu hình/giải thích được DLQ và redrive policy.
- Viết được Spring Boot producer/consumer hoặc worker poll queue.
- Biết alarm khi DLQ có message.

## CloudWatch

File syllabus: `cloudwatch/syllabus/aws-cloudwatch-localstack-syllabus.md`

- Tạo được log group và log stream.
- Gửi log event bằng CLI/API.
- Hiểu log group, log stream, metric, namespace, dimension, alarm.
- Thiết kế structured logging dạng JSON.
- Thêm được `traceId`, `requestId`, `correlationId` vào log.
- Không log password, token, access key, secret, PII nhạy cảm.
- Gửi được custom metric.
- Biết khi nào dùng log, khi nào dùng metric.
- Tạo được alarm concept cho error count, DLQ, Lambda error, API 5xx.
- Biết debug issue bằng logs + metrics + correlation id.

## ECS

File syllabus: `ecs/syllabus/aws-ecs-localstack-syllabus.md`

- Viết Dockerfile cho Spring Boot service.
- Hiểu image khác container.
- Hiểu cluster, task definition, task, service.
- Register được task definition bằng LocalStack API.
- Hiểu task definition revision.
- Giải thích được service desired count.
- Phân biệt task role và execution role.
- Thiết kế env vars cho app container.
- Không hardcode secret trong Docker image.
- Thiết kế CloudWatch log group cho ECS service.
- Thiết kế health check, ví dụ `/actuator/health`.
- Hiểu rolling deployment, rollback và autoscaling cơ bản.

## Lambda

File syllabus: `lambda/syllabus/aws-lambda-localstack-syllabus.md`

- Giải thích được function, runtime, handler, event, context.
- Hiểu IAM role cho Lambda.
- Invoke được Lambda local concept.
- Xem/debug được CloudWatch logs cho Lambda.
- Thiết kế Lambda xử lý SQS trigger.
- Thiết kế Lambda xử lý S3 ObjectCreated event.
- Hiểu timeout, memory, cold start.
- Hiểu retry có thể gây duplicate side effect.
- Thiết kế idempotency bằng `eventId` hoặc business key.
- Biết dùng DLQ/on-failure destination cho failure.
- Biết khi nào chọn Lambda và khi nào chọn ECS.

## Checklist tổng hợp theo năng lực

### CLI và LocalStack

- Dùng được `docker ps` để kiểm tra LocalStack healthy.
- Dùng được `docker exec -it localstack awslocal ...`.
- Phân biệt file local, file trong container và object trong S3.
- Biết endpoint local thường là `http://localhost:4566`.

### Security

- Áp dụng least privilege cho IAM policy.
- Không public bucket/database/SSH tùy tiện.
- Không log hoặc commit secret.
- Dùng role thay vì hardcode credential khi chạy trên AWS thật.

### Backend Integration

- Spring Boot connect được S3, SQS, RDS local.
- App dùng config qua environment/application.yml.
- Có validation file name, size, content-type khi upload.
- Có metadata/status trong database cho file flow.
- Có idempotency cho async consumer/Lambda.

### Reliability

- Biết retry từng S3 multipart part.
- Biết SQS message chỉ delete sau xử lý thành công.
- Biết DLQ để giữ message lỗi.
- Biết timeout/visibility timeout phù hợp workload.
- Biết cleanup upload/job dở dang.

### Observability

- Có structured logs.
- Có traceId/correlationId.
- Có custom metrics cho success/failure/latency.
- Có alarm cho lỗi quan trọng.
- Biết debug flow bằng logs, metrics, queue state và object metadata.

## Project cuối nên làm

```text
Spring Boot File Service
- IAM role/policy cho service
- S3 upload/download/presigned URL/multipart concept
- RDS lưu file metadata
- SQS event queue cho file processing
- CloudWatch logs/metrics/alarm
- ECS deployment design cho API service
- Lambda worker xử lý S3/SQS event
```
