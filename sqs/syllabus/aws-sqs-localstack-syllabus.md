# Syllabus học AWS SQS bằng LocalStack

> Mục tiêu: học chắc Amazon SQS ở góc nhìn Java Backend/Spring Boot bằng môi trường local, tập trung vào queue, message, retry, dead-letter queue và consumer mindset.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học SQS để dùng trong các bài toán thực tế như:

- Gửi job xử lý bất đồng bộ.
- Tách producer và consumer.
- Retry khi xử lý fail.
- Dùng DLQ để giữ message lỗi.
- Thiết kế worker Spring Boot/Lambda đọc queue.

## 2. Prerequisites

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết REST API và Spring Boot cơ bản.
- Biết JSON message cơ bản.

Kiểm tra LocalStack:

```bash
docker ps
```

## 3. Kiến thức SQS cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| Queue | Hàng đợi chứa message |
| Producer | Service gửi message vào queue |
| Consumer | Service đọc và xử lý message |
| Message | Payload được gửi qua queue |
| Visibility timeout | Khoảng thời gian message bị ẩn sau khi consumer nhận |
| Receipt handle | Token dùng để delete message sau khi xử lý xong |
| DLQ | Dead-letter queue chứa message xử lý lỗi nhiều lần |
| Redrive policy | Rule đẩy message sang DLQ sau N lần fail |
| Long polling | Chờ message trong một khoảng thời gian để giảm empty response |
| FIFO queue | Queue giữ thứ tự theo message group |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    API[Spring Boot API Producer] -->|SendMessage| SQS[(LocalStack SQS)]
    Worker[Spring Boot Worker] -->|ReceiveMessage| SQS
    Worker -->|DeleteMessage nếu success| SQS
    SQS -->|sau nhiều lần fail| DLQ[(Dead Letter Queue)]
```

Ý nghĩa:

- Producer không xử lý job nặng trực tiếp.
- Consumer xử lý async phía sau.
- Message chỉ bị xóa khỏi queue khi consumer xử lý xong và gọi delete.

## 5. Setup project học

File `docker-compose.yml` gợi ý giống syllabus S3, dùng endpoint:

```text
http://localhost:4566
```

## 6. Syllabus 6 buổi

### Buổi 1 — SQS căn bản: create queue, send, receive, delete

Mục tiêu:

- Hiểu queue là buffer giữa producer và consumer.
- Biết tạo queue, gửi message, nhận message, xóa message.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal sqs create-queue --queue-name demo-queue

docker exec -it localstack awslocal sqs list-queues

docker exec -it localstack awslocal sqs send-message \
  --queue-url http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/demo-queue \
  --message-body '{"event":"FILE_UPLOADED","fileId":"file-1"}'

docker exec -it localstack awslocal sqs receive-message \
  --queue-url http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/demo-queue
```

Bài tập:

- Tạo queue `file-events-queue`.
- Gửi 3 message event upload file.
- Receive message và quan sát `ReceiptHandle`.

### Buổi 2 — Delete message và at-least-once delivery

Mục tiêu:

- Hiểu receive message không đồng nghĩa đã xóa message.
- Biết delete message bằng receipt handle.
- Hiểu SQS có thể deliver message nhiều hơn 1 lần.

Flow xử lý đúng:

```text
1. Receive message.
2. Process business logic.
3. Nếu success: DeleteMessage.
4. Nếu fail: không delete, để message visible lại sau visibility timeout.
```

Bài tập:

- Receive message nhưng không delete, chờ visibility timeout rồi receive lại.
- Delete message sau khi xử lý success.

### Buổi 3 — Visibility timeout và retry mindset

Mục tiêu:

- Hiểu visibility timeout bảo vệ message khỏi bị nhiều consumer xử lý cùng lúc.
- Biết xử lý job lâu hơn visibility timeout.
- Biết retry không nên phá idempotency.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal sqs set-queue-attributes \
  --queue-url http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/demo-queue \
  --attributes VisibilityTimeout=30
```

Bài tập:

- Giải thích nếu job xử lý 2 phút nhưng visibility timeout 30 giây thì rủi ro gì.
- Thiết kế consumer idempotent theo `eventId`.

### Buổi 4 — Dead-letter queue

Mục tiêu:

- Biết vì sao cần DLQ.
- Biết cấu hình redrive policy.
- Biết inspect message lỗi.

Flow:

```text
Message fail lần 1 -> quay lại main queue
Message fail lần 2 -> quay lại main queue
Message fail lần 3 -> chuyển sang DLQ
```

Bài tập:

- Tạo `file-events-dlq`.
- Cấu hình main queue có `maxReceiveCount=3`.
- Simulate consumer không delete message.

### Buổi 5 — Spring Boot integration

Mục tiêu:

- Cấu hình `SqsClient` với LocalStack.
- Viết producer gửi message.
- Viết scheduled worker poll queue.

Cấu hình `application.yml`:

```yaml
aws:
  region: ap-southeast-1
  access-key: test
  secret-key: test
  sqs:
    endpoint: http://localhost:4566
    queue-url: http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/file-events-queue
```

Bài tập:

- API `POST /files/{id}/process` gửi message vào SQS.
- Worker đọc queue và log message.
- Delete message nếu xử lý success.

### Buổi 6 — Production mindset

Mục tiêu:

- Biết message schema versioning.
- Biết idempotency, retry, DLQ alarm.
- Biết chọn Standard vs FIFO.

Checklist:

```text
- Message có eventId không?
- Consumer có idempotent không?
- Có DLQ không?
- Có alarm khi DLQ có message không?
- Có timeout phù hợp job duration không?
- Có correlationId để trace không?
```

## 7. Project cuối khóa: SQS File Processing Worker

Chức năng cần có:

```text
POST /files/{id}/process -> send SQS message
Worker poll queue -> process event
Success -> delete message
Failure -> retry by visibility timeout
DLQ -> inspect failed messages
```

## 8. Cheat sheet lệnh SQS với LocalStack

```bash
# Create queue
docker exec -it localstack awslocal sqs create-queue --queue-name demo-queue

# List queues
docker exec -it localstack awslocal sqs list-queues

# Send message
docker exec -it localstack awslocal sqs send-message \
  --queue-url http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/demo-queue \
  --message-body '{"hello":"sqs"}'

# Receive message
docker exec -it localstack awslocal sqs receive-message \
  --queue-url http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/demo-queue

# Delete message
docker exec -it localstack awslocal sqs delete-message \
  --queue-url http://sqs.ap-southeast-1.localhost.localstack.cloud:4566/000000000000/demo-queue \
  --receipt-handle '<receipt-handle>'
```

## 9. Những lỗi thường gặp

### Lỗi 1: Receive rồi tưởng message đã mất

Message chỉ bị xóa khi gọi `DeleteMessage`.

### Lỗi 2: Consumer không idempotent

SQS Standard là at-least-once delivery, nên consumer phải chịu được duplicate message.

### Lỗi 3: Visibility timeout quá ngắn

Job chưa xử lý xong nhưng message visible lại, dẫn tới xử lý trùng.

## 10. Checklist hoàn thành khóa học

- Tạo queue local.
- Send/receive/delete message.
- Giải thích được visibility timeout.
- Cấu hình được DLQ concept.
- Viết được producer/consumer bằng Spring Boot.
- Giải thích được retry và idempotency.

## 11. Cách mô tả trong CV

```text
Implemented asynchronous file processing with AWS SQS-compatible APIs using LocalStack, including producer/consumer workflows, visibility timeout handling, retry mindset, and dead-letter queue design.
```

## 12. Thứ tự học ngắn gọn

```text
Queue/Message
-> Send/Receive/Delete
-> Visibility Timeout
-> Retry/Idempotency
-> DLQ
-> Spring Boot Worker
```
