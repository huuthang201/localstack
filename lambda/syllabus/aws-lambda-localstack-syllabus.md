# Syllabus học AWS Lambda bằng LocalStack

> Mục tiêu: học Lambda ở góc nhìn Java Backend/Spring Boot developer: serverless function, event-driven processing, S3/SQS trigger, IAM role, logs, timeout và retry mindset.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học Lambda để dùng trong các bài toán thực tế như:

- Xử lý event S3 upload.
- Consume SQS message bằng serverless worker.
- Chạy job nhỏ không cần server riêng.
- Hiểu timeout, memory, cold start.
- Chuẩn bị phỏng vấn AWS serverless cơ bản.

## 2. Prerequisites

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết Java hoặc Node/Python cơ bản.
- Biết S3/SQS căn bản.

## 3. Kiến thức Lambda cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| Function | Đơn vị code được Lambda chạy |
| Runtime | Môi trường chạy: Java, Node.js, Python... |
| Handler | Method/function entrypoint |
| Event | Input kích hoạt Lambda |
| Context | Metadata runtime: request id, timeout còn lại |
| IAM role | Quyền Lambda dùng để gọi AWS API |
| Trigger | Nguồn kích hoạt: S3, SQS, API Gateway, EventBridge |
| Timeout | Thời gian tối đa function được chạy |
| Memory | RAM cấu hình, ảnh hưởng CPU tương ứng |
| Cold start | Thời gian khởi động function khi chưa warm |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    S3[(LocalStack S3)] -->|ObjectCreated event| Lambda[Lambda Function]
    SQS[(LocalStack SQS)] -->|Message batch| Lambda
    Lambda -->|logs| CW[(CloudWatch Logs)]
    Lambda -->|AWS SDK| Services[(S3/SQS/RDS)]
```

Ý nghĩa:

- Lambda phù hợp xử lý event nhỏ, độc lập.
- Lambda không cần quản lý server/container trực tiếp.
- Với Java, cần chú ý cold start và package size.

## 5. Setup project học

Ví dụ Node.js handler đơn giản để lab nhanh:

```javascript
exports.handler = async (event) => {
  console.log(JSON.stringify(event));
  return { statusCode: 200, body: 'ok' };
};
```

Với Java backend, có thể học concept trước bằng Node/Python, sau đó chuyển sang Java Lambda handler.

## 6. Syllabus 6 buổi

### Buổi 1 — Lambda căn bản: function, runtime, handler

Mục tiêu:

- Hiểu Lambda là function chạy theo event.
- Biết runtime và handler.
- Biết deploy zip function local.

Lệnh thực hành concept:

```bash
docker exec -it localstack awslocal iam create-role \
  --role-name lambda-demo-role \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
```

Bài tập:

- Viết handler nhận event JSON và log ra console.
- Giải thích handler là entrypoint.

### Buổi 2 — Invoke Lambda và CloudWatch Logs

Mục tiêu:

- Biết invoke function trực tiếp.
- Biết xem logs.
- Biết request id giúp debug.

Flow:

```text
Developer -> Invoke Lambda
Lambda -> Run handler
Lambda -> Write logs
Developer -> Inspect logs
```

Bài tập:

- Invoke function với payload `{"fileId":"file-1"}`.
- Log `fileId` và `requestId`.

### Buổi 3 — Lambda với SQS trigger

Mục tiêu:

- Hiểu Lambda consume message theo batch.
- Biết retry khi function fail.
- Biết DLQ/on-failure destination concept.

Flow:

```text
Producer -> SQS
SQS -> Lambda batch event
Lambda process messages
Success -> messages deleted
Failure -> retry / DLQ tùy cấu hình
```

Bài tập:

- Thiết kế event schema `FILE_UPLOADED`.
- Giải thích nếu một message trong batch fail thì xử lý thế nào.
- Giải thích idempotency khi Lambda retry.

### Buổi 4 — Lambda với S3 event

Mục tiêu:

- Hiểu S3 ObjectCreated trigger.
- Biết Lambda đọc object metadata hoặc content.
- Biết tránh loop khi Lambda ghi lại cùng bucket/prefix.

Flow:

```text
Client upload s3://bucket/uploads/a.csv
S3 emits ObjectCreated
Lambda receives bucket + key
Lambda process file
Lambda writes result to processed/ prefix
```

Bài tập:

- Thiết kế Lambda xử lý file CSV upload.
- Giải thích vì sao không ghi output vào cùng prefix `uploads/` nếu trigger cũng nghe prefix đó.

### Buổi 5 — Timeout, memory, retry, idempotency

Mục tiêu:

- Biết timeout Lambda tối đa và timeout app logic.
- Biết memory tăng có thể tăng CPU.
- Biết retry có thể gây duplicate side effect.

Checklist:

```text
- Function timeout có đủ cho workload không?
- Nếu retry, operation có idempotent không?
- Có correlationId/eventId không?
- Có DLQ/destination cho failure không?
- Có log đủ thông tin nhưng không lộ secret không?
```

Bài tập:

- Nếu Lambda insert DB rồi fail trước khi return success, retry gây gì?
- Thiết kế idempotency key theo `eventId`.

### Buổi 6 — Java Lambda và production mindset

Mục tiêu:

- Biết Java Lambda có cold start đáng chú ý hơn Node/Python.
- Biết package size ảnh hưởng deploy/startup.
- Biết khi nào nên dùng Lambda, khi nào nên dùng ECS.

So sánh nhanh:

```text
Lambda:
- Event nhỏ
- Chạy không liên tục
- Scale tự động theo event
- Timeout giới hạn

ECS:
- Service chạy liên tục
- API/backend long-running
- Kiểm soát runtime/container tốt hơn
- Phù hợp workload dài hơn
```

Bài tập:

- Chọn Lambda hay ECS cho file 2GB processing? Giải thích.
- Chọn Lambda hay ECS cho REST API có traffic đều 24/7? Giải thích.

## 7. Project cuối khóa: Lambda File Event Processor

Chức năng cần có:

```text
- S3 bucket uploads/.
- Upload file vào S3.
- Lambda nhận ObjectCreated event.
- Lambda log bucket/key/content-type.
- Lambda gửi message summary vào SQS hoặc ghi metadata status.
- CloudWatch logs để debug.
```

## 8. Cheat sheet lệnh Lambda với LocalStack

```bash
# Create lambda role
docker exec -it localstack awslocal iam create-role \
  --role-name lambda-demo-role \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"lambda.amazonaws.com"},"Action":"sts:AssumeRole"}]}'

# List functions
docker exec -it localstack awslocal lambda list-functions

# Invoke function
docker exec -it localstack awslocal lambda invoke \
  --function-name demo-function \
  --payload '{"hello":"lambda"}' \
  /tmp/lambda-output.json

# Read invoke output
docker exec -it localstack cat /tmp/lambda-output.json
```

## 9. Những lỗi thường gặp

### Lỗi 1: Handler sai tên

Runtime không tìm thấy handler sẽ fail ngay khi invoke.

### Lỗi 2: Lambda thiếu IAM permission

Function đọc S3/gửi SQS cần role có quyền tương ứng.

### Lỗi 3: Retry gây duplicate side effect

Function có thể chạy lại, nên write DB/send event cần idempotency.

### Lỗi 4: Timeout quá ngắn

Function bị kill trước khi xử lý xong, dễ gây retry lặp.

## 10. Checklist hoàn thành khóa học

- Giải thích được function/runtime/handler/event/context.
- Invoke được Lambda local concept.
- Hiểu CloudWatch logs cho Lambda.
- Thiết kế SQS trigger và S3 trigger.
- Giải thích timeout/retry/idempotency.
- Biết khi nào chọn Lambda vs ECS.

## 11. Cách mô tả trong CV

```text
Practiced event-driven serverless workflows with AWS Lambda-compatible APIs using LocalStack, including S3/SQS triggers, IAM roles, CloudWatch logs, timeout handling, retry behavior, and idempotent processing design.
```

## 12. Thứ tự học ngắn gọn

```text
Function/Runtime/Handler
-> Invoke/Logs
-> IAM Role
-> SQS Trigger
-> S3 Trigger
-> Timeout/Retry/Idempotency
```
