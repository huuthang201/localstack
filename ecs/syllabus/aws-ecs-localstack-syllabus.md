# Syllabus học AWS ECS bằng LocalStack

> Mục tiêu: học ECS ở góc nhìn backend developer: container deployment, task definition, service, cluster, IAM role, logs và deployment mindset. LocalStack dùng để thực hành API/model; production behavior cần kiểm chứng trên AWS thật.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học ECS để dùng trong các bài toán thực tế như:

- Chạy Spring Boot bằng Docker container.
- Hiểu task definition, service, cluster.
- Deploy app stateless sau load balancer.
- Kết nối app với S3, SQS, RDS.
- Hiểu logs/health check/rolling deployment.

## 2. Prerequisites

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết Dockerfile cơ bản.
- Biết Spring Boot REST API cơ bản.

## 3. Kiến thức ECS cần nắm

| Khái niệm | Giải thích ngắn |
|---|---|
| Cluster | Nhóm tài nguyên chạy container |
| Task definition | Bản thiết kế container: image, CPU, memory, env, port |
| Task | Một lần chạy task definition |
| Service | Duy trì số lượng task mong muốn |
| Container image | Image Docker của app |
| ECR | Registry lưu Docker image trên AWS |
| Task role | IAM role app dùng để gọi AWS API |
| Execution role | IAM role ECS dùng để pull image/write logs |
| Fargate | Serverless container runtime |
| Health check | Kiểm tra task có healthy không |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    Dev[Developer] -->|docker build| Image[Docker Image]
    Dev -->|awslocal ecs| ECS[(LocalStack ECS API)]
    ECS -->|run task/service model| Task[Container Task Concept]
    Task -->|logs| CW[(CloudWatch Logs)]
    Task -->|AWS SDK| S3SQS[(S3/SQS/RDS)]
```

Ý nghĩa:

- ECS chạy app dưới dạng container.
- Task definition giống contract deploy.
- Service giữ app luôn có số task mong muốn.

## 5. Setup project học

Dockerfile mẫu cho Spring Boot:

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/file-service.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 6. Syllabus 6 buổi

### Buổi 1 — Container mindset cho backend

Mục tiêu:

- Hiểu app chạy trong container.
- Biết image khác container.
- Biết config nên đưa qua environment variables.

Bài tập:

- Viết Dockerfile cho Spring Boot.
- Build image local.
- Run container local port 8080.

### Buổi 2 — ECS cluster, task definition, task

Mục tiêu:

- Hiểu cluster là nơi quản lý task.
- Hiểu task definition là spec immutable theo revision.
- Biết task là instance chạy thực tế.

Lệnh thực hành:

```bash
docker exec -it localstack awslocal ecs create-cluster \
  --cluster-name file-service-cluster

docker exec -it localstack awslocal ecs list-clusters

docker exec -it localstack awslocal ecs register-task-definition \
  --family file-service \
  --requires-compatibilities FARGATE \
  --network-mode awsvpc \
  --cpu 512 \
  --memory 1024 \
  --container-definitions '[{"name":"file-service","image":"file-service:local","essential":true,"portMappings":[{"containerPort":8080,"protocol":"tcp"}]}]'

docker exec -it localstack awslocal ecs list-task-definitions
```

Bài tập:

- Tạo cluster `backend-cluster`.
- Register task definition cho app port 8080.
- Tăng memory từ 512 lên 1024 và quan sát revision concept.

### Buổi 3 — ECS service và desired count

Mục tiêu:

- Hiểu service duy trì desired count.
- Biết nếu task chết, service tạo task mới.
- Biết rolling deployment khi task definition đổi revision.

Flow:

```text
Create service desiredCount=2
ECS chạy 2 tasks
1 task unhealthy
ECS replace task
Deploy revision mới
ECS rolling update tasks
```

Bài tập:

- Giải thích vì sao nên chạy app stateless.
- Giải thích service khác run-task một lần thế nào.

### Buổi 4 — IAM role, env vars và secrets

Mục tiêu:

- Phân biệt task role và execution role.
- Biết app gọi S3/SQS bằng task role.
- Biết không hardcode secret trong image.

Ví dụ permission task role:

```text
file-service-task-role
- s3:GetObject/PutObject vào file bucket
- sqs:SendMessage vào event queue
- logs:PutLogEvents
```

Bài tập:

- Thiết kế env vars cho app: `AWS_REGION`, `S3_BUCKET`, `SQS_QUEUE_URL`.
- Giải thích secret nên để Secrets Manager/SSM Parameter Store, không để trong Dockerfile.

### Buổi 5 — Logs, health check và deployment

Mục tiêu:

- Biết container logs gửi CloudWatch.
- Biết health endpoint `/actuator/health`.
- Biết deployment fail nếu task không healthy.

Checklist:

```text
- App expose port đúng chưa?
- Container health check có đúng path không?
- Log group tồn tại chưa?
- Task role có quyền AWS API cần thiết không?
- Env var có đủ không?
```

Bài tập:

- Thiết kế health check cho Spring Boot Actuator.
- Thiết kế log group `/ecs/file-service`.

### Buổi 6 — Production ECS mindset

Mục tiêu:

- Biết ALB + ECS Service.
- Biết autoscaling theo CPU/memory/request count.
- Biết zero-downtime deployment.

Bài tập:

- Khi deploy revision mới bị lỗi, rollback thế nào?
- Khi CPU cao, scale task hay tối ưu code?
- Khi app cần connect RDS, security group nên cấu hình thế nào?

## 7. Project cuối khóa: ECS File Service Deployment Design

Yêu cầu:

```text
- Dockerfile cho Spring Boot file-service.
- Task definition có env vars, port mapping, CPU/memory.
- Task role cho S3/SQS.
- CloudWatch log group.
- README giải thích service desired count, health check, deploy flow.
```

## 8. Cheat sheet lệnh ECS với LocalStack

```bash
# Create cluster
docker exec -it localstack awslocal ecs create-cluster \
  --cluster-name demo-cluster

# List clusters
docker exec -it localstack awslocal ecs list-clusters

# Register task definition
docker exec -it localstack awslocal ecs register-task-definition \
  --family demo-service \
  --requires-compatibilities FARGATE \
  --network-mode awsvpc \
  --cpu 512 \
  --memory 1024 \
  --container-definitions '[{"name":"app","image":"app:local","essential":true,"portMappings":[{"containerPort":8080}]}]'

# List task definitions
docker exec -it localstack awslocal ecs list-task-definitions
```

## 9. Những lỗi thường gặp

### Lỗi 1: Nhầm task role và execution role

Task role là quyền app dùng. Execution role là quyền ECS agent dùng để pull image/write logs.

### Lỗi 2: Hardcode config vào image

Image nên dùng được nhiều môi trường, config đưa qua env/secrets.

### Lỗi 3: App không stateless

Nếu lưu session/file local trong container, scale/replace task sẽ gây mất data.

## 10. Checklist hoàn thành khóa học

- Viết Dockerfile cho Spring Boot.
- Hiểu cluster/task definition/task/service.
- Register task definition bằng LocalStack.
- Giải thích task role và execution role.
- Thiết kế logs/health check.
- Giải thích rolling deployment và rollback.

## 11. Cách mô tả trong CV

```text
Designed an ECS-based container deployment workflow for a Spring Boot service, covering Docker images, task definitions, IAM task roles, CloudWatch logs, health checks, and rolling deployment concepts using LocalStack APIs.
```

## 12. Thứ tự học ngắn gọn

```text
Docker Container
-> Cluster/Task Definition
-> Task/Service
-> IAM Roles
-> Logs/Health Check
-> Deployment/Scaling
```
