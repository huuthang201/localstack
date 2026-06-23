# Syllabus học AWS CloudWatch bằng LocalStack

> Mục tiêu: học CloudWatch ở góc nhìn backend/DevOps cơ bản: logs, metrics, alarms và cách quan sát service chạy trên AWS-compatible local environment.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học CloudWatch để dùng trong các bài toán thực tế như:

- Xem log app Spring Boot/Lambda/ECS.
- Gửi custom metric.
- Tạo alarm cho lỗi, latency, DLQ.
- Debug production issue.
- Chuẩn bị mindset observability.

## 2. Prerequisites

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết đọc application log.
- Biết HTTP API cơ bản.

## 3. Kiến thức CloudWatch cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| Log group | Nhóm log theo app/service |
| Log stream | Dòng log của một instance/container/function |
| Metric | Số đo theo thời gian, ví dụ CPU, error count |
| Namespace | Nhóm metric logic |
| Dimension | Label phân loại metric |
| Alarm | Rule cảnh báo khi metric vượt ngưỡng |
| Dashboard | Màn hình tổng hợp metric/log |
| Retention | Thời gian lưu log |
| Structured logging | Log dạng JSON dễ query |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    App[Spring Boot/Lambda/ECS] -->|PutLogEvents| Logs[(CloudWatch Logs)]
    App -->|PutMetricData| Metrics[(CloudWatch Metrics)]
    Metrics -->|Threshold| Alarm[(CloudWatch Alarm)]
    Dev[Developer] -->|awslocal logs/cloudwatch| Logs
```

Ý nghĩa:

- Logs giúp biết chuyện gì đã xảy ra.
- Metrics giúp biết hệ thống đang khỏe hay không.
- Alarms giúp báo động trước khi user phàn nàn.

## 5. Setup project học

Endpoint LocalStack:

```text
http://localhost:4566
```

## 6. Syllabus 5 buổi

### Buổi 1 — CloudWatch Logs căn bản

Mục tiêu:

- Biết log group và log stream.
- Biết tạo log group, log stream, put log event.
- Biết xem logs bằng CLI.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal logs create-log-group \
  --log-group-name /app/file-service

docker exec -it localstack awslocal logs create-log-stream \
  --log-group-name /app/file-service \
  --log-stream-name local-instance-1

docker exec -it localstack awslocal logs put-log-events \
  --log-group-name /app/file-service \
  --log-stream-name local-instance-1 \
  --log-events timestamp=$(date +%s000),message='{"level":"INFO","message":"hello cloudwatch"}'

docker exec -it localstack awslocal logs describe-log-groups
```

Bài tập:

- Tạo log group cho `file-service`.
- Gửi 3 log event: INFO, WARN, ERROR.
- Filter log có chữ `ERROR`.

### Buổi 2 — Structured logging và correlation id

Mục tiêu:

- Hiểu log plain text khó query hơn JSON.
- Biết thêm `traceId`, `requestId`, `userId`.
- Biết không log secret/password/token.

Log JSON mẫu:

```json
{
  "timestamp": "2026-06-23T10:00:00Z",
  "level": "INFO",
  "service": "file-service",
  "traceId": "abc-123",
  "message": "file uploaded",
  "fileId": "file-1"
}
```

Bài tập:

- Thiết kế format log cho API upload file.
- Chỉ ra field nào không nên log.

### Buổi 3 — Custom metrics

Mục tiêu:

- Biết gửi metric business/custom.
- Biết namespace và dimension.
- Biết metric khác log thế nào.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal cloudwatch put-metric-data \
  --namespace FileService \
  --metric-name UploadSuccessCount \
  --value 1 \
  --dimensions Service=file-service,Environment=local

docker exec -it localstack awslocal cloudwatch list-metrics \
  --namespace FileService
```

Bài tập:

- Gửi metric `UploadFailureCount`.
- Gửi metric `FileSizeBytes`.
- Giải thích khi nào dùng log, khi nào dùng metric.

### Buổi 4 — Alarm mindset

Mục tiêu:

- Biết alarm dựa trên metric.
- Biết threshold, evaluation period.
- Biết alarm cho SQS DLQ, API error, Lambda error.

Lệnh thực hành concept:

```bash
docker exec -it localstack awslocal cloudwatch put-metric-alarm \
  --alarm-name file-upload-failures-high \
  --namespace FileService \
  --metric-name UploadFailureCount \
  --statistic Sum \
  --period 60 \
  --evaluation-periods 1 \
  --threshold 5 \
  --comparison-operator GreaterThanOrEqualToThreshold

docker exec -it localstack awslocal cloudwatch describe-alarms
```

Bài tập:

- Thiết kế alarm khi DLQ có message.
- Thiết kế alarm khi API 5xx tăng cao.
- Thiết kế alarm khi Lambda error count > 0.

### Buổi 5 — Observability cho backend system

Mục tiêu:

- Biết kết hợp logs + metrics + alarms.
- Biết debug issue theo traceId.
- Biết monitor business event.

Checklist production:

```text
- Có structured logging không?
- Có traceId/correlationId không?
- Có metric success/failure/latency không?
- Có alarm cho lỗi nghiêm trọng không?
- Log retention có hợp lý không?
- Có tránh log PII/secret không?
```

## 7. Project cuối khóa: CloudWatch Observability Lab

Chức năng cần có:

```text
- Spring Boot API upload metadata.
- Log JSON mỗi request.
- Gửi custom metric UploadSuccessCount/UploadFailureCount.
- Tạo alarm cho UploadFailureCount.
- README hướng dẫn debug theo traceId.
```

## 8. Cheat sheet lệnh CloudWatch với LocalStack

```bash
# Create log group
docker exec -it localstack awslocal logs create-log-group \
  --log-group-name /app/file-service

# Create log stream
docker exec -it localstack awslocal logs create-log-stream \
  --log-group-name /app/file-service \
  --log-stream-name local-instance-1

# Describe log groups
docker exec -it localstack awslocal logs describe-log-groups

# Put metric
docker exec -it localstack awslocal cloudwatch put-metric-data \
  --namespace FileService \
  --metric-name UploadSuccessCount \
  --value 1

# List metrics
docker exec -it localstack awslocal cloudwatch list-metrics

# Describe alarms
docker exec -it localstack awslocal cloudwatch describe-alarms
```

## 9. Những lỗi thường gặp

### Lỗi 1: Log quá nhiều nhưng không có traceId

Nhiều log không giúp debug nếu không liên kết được request.

### Lỗi 2: Log secret

Không log password, token, access key, full credit card, PII nhạy cảm.

### Lỗi 3: Chỉ có log, không có metric/alarm

Log giúp điều tra, metric/alarm giúp phát hiện sớm.

## 10. Checklist hoàn thành khóa học

- Tạo log group/log stream.
- Gửi log event.
- Thiết kế structured log.
- Gửi custom metric.
- Tạo alarm concept.
- Giải thích observability cho backend.

## 11. Cách mô tả trong CV

```text
Practiced CloudWatch-style observability with LocalStack, including structured logs, custom metrics, alarms, and backend debugging workflows using correlation IDs.
```

## 12. Thứ tự học ngắn gọn

```text
Logs
-> Structured Logging
-> Metrics
-> Alarms
-> Debugging Workflow
-> Production Checklist
```
