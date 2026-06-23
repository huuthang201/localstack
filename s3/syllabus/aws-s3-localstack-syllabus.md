# Syllabus học AWS S3 bằng LocalStack

> Mục tiêu: học chắc Amazon S3 ở góc nhìn Java Backend/Spring Boot bằng môi trường local, không cần dùng AWS thật trong giai đoạn đầu.

## 1. Đối tượng phù hợp

Tài liệu này dành cho backend developer muốn học S3 để dùng trong các bài toán thực tế như:

- Upload/download file từ backend.
- Lưu avatar, tài liệu, file Excel/CSV/Parquet.
- Tạo presigned URL để frontend upload/download trực tiếp.
- Viết integration test cho code dùng S3.
- Chuẩn bị kiến thức để đi phỏng vấn Java Backend có AWS.

## 2. Prerequisites

Bạn nên có sẵn:

- macOS.
- Docker Desktop.
- LocalStack container đang chạy.
- Biết dùng terminal cơ bản.
- Biết Spring Boot REST API cơ bản.

Kiểm tra LocalStack:

```bash
docker ps
```

Kỳ vọng thấy container `localstack` ở trạng thái `healthy`.

## 3. Kiến thức S3 cần nắm

Chỉ cần tập trung các khái niệm này trước:

| Khái niệm | Giải thích ngắn |
|---|---|
| Bucket | Nơi chứa object, tương tự container/thư mục cấp cao nhất |
| Object | File hoặc dữ liệu được lưu trong S3 |
| Key | Đường dẫn/tên định danh object, ví dụ `uploads/2026/report.xlsx` |
| Metadata | Thông tin đi kèm object như content-type, size, custom metadata |
| Presigned URL | URL có thời hạn để upload/download mà không cần lộ credential |
| Multipart upload | Cách upload file lớn bằng cách chia thành nhiều phần |
| Versioning | Lưu nhiều phiên bản của cùng một object |
| Lifecycle | Rule tự động xóa/chuyển object sau một khoảng thời gian |

## 4. Flow tổng quan môi trường local

```mermaid
flowchart LR
    Dev[Developer trên Mac] -->|docker exec / awslocal| LS[LocalStack Container]
    Dev -->|Spring Boot app gọi endpoint| API[Spring Boot API]
    API -->|S3 SDK endpoint http://localhost:4566| LS
    LS -->|emulate S3 API| S3[(Local S3 Bucket)]
```

Ý nghĩa:

- LocalStack giả lập AWS S3 ngay trên máy local.
- Spring Boot không gọi AWS thật.
- AWS SDK vẫn dùng như bình thường, chỉ khác endpoint trỏ về `http://localhost:4566`.

## 5. Setup project học

Tạo thư mục:

```bash
mkdir aws-s3-localstack-lab
cd aws-s3-localstack-lab
```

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

Vào container:

```bash
docker exec -it localstack bash
```

Hoặc chạy thẳng lệnh từ ngoài Mac:

```bash
docker exec -it localstack awslocal s3 ls
```

## 6. Syllabus 7 buổi

### Buổi 1 — S3 căn bản: bucket, object, key

Mục tiêu:

- Hiểu S3 là object storage, không phải filesystem truyền thống.
- Biết tạo bucket, upload file, list file, download file, delete file.

Lệnh thực hành:

```bash
# Tạo bucket
docker exec -it localstack awslocal s3 mb s3://demo-bucket

# List bucket
docker exec -it localstack awslocal s3 ls

# Tạo file local
echo "hello localstack s3" > hello.txt

# Copy file vào container
docker cp hello.txt localstack:/tmp/hello.txt

# Upload lên S3 local
docker exec -it localstack awslocal s3 cp /tmp/hello.txt s3://demo-bucket/hello.txt

# List object trong bucket
docker exec -it localstack awslocal s3 ls s3://demo-bucket

# Download object
docker exec -it localstack awslocal s3 cp s3://demo-bucket/hello.txt /tmp/downloaded-hello.txt

# Xem nội dung file đã download
docker exec -it localstack cat /tmp/downloaded-hello.txt
```

Bài tập:

- Tạo bucket `file-service-bucket`.
- Upload 3 file vào các key:
  - `avatars/user-1.png`
  - `documents/report-2026.txt`
  - `imports/sales/june.csv`
- List object theo prefix `imports/`.

Lệnh gợi ý:

```bash
docker exec -it localstack awslocal s3 ls s3://file-service-bucket/imports/ --recursive
```

---

### Buổi 2 — Metadata, content-type, prefix và object lifecycle giả lập

Mục tiêu:

- Hiểu S3 key có thể dùng như đường dẫn logic.
- Biết gắn `content-type` và metadata.
- Biết copy/move object.

Lệnh thực hành:

```bash
# Upload kèm content-type
docker exec -it localstack awslocal s3api put-object \
  --bucket demo-bucket \
  --key documents/readme.txt \
  --body /tmp/hello.txt \
  --content-type text/plain \
  --metadata source=localstack,owner=thang

# Xem metadata
docker exec -it localstack awslocal s3api head-object \
  --bucket demo-bucket \
  --key documents/readme.txt

# Copy object
docker exec -it localstack awslocal s3 cp \
  s3://demo-bucket/documents/readme.txt \
  s3://demo-bucket/documents/readme-copy.txt

# Delete object
docker exec -it localstack awslocal s3 rm s3://demo-bucket/documents/readme-copy.txt
```

Bài tập:

- Upload một file `.csv` với `content-type=text/csv`.
- Upload một file `.json` với `content-type=application/json`.
- Dùng `head-object` để kiểm tra metadata.

---

### Buổi 3 — Presigned URL cho upload/download

Mục tiêu:

- Hiểu backend không nên public bucket tùy tiện.
- Hiểu flow backend tạo presigned URL cho frontend.
- Biết dùng URL có hạn để download/upload file.

Flow download bằng presigned URL:

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Spring Boot API
    participant S3 as LocalStack S3

    FE->>BE: GET /files/{id}/download-url
    BE->>BE: Check permission + find object key
    BE->>S3: Generate presigned GET URL
    BE-->>FE: Return presigned URL
    FE->>S3: Download object by URL
    S3-->>FE: File content
```

Flow upload bằng presigned URL:

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Spring Boot API
    participant S3 as LocalStack S3

    FE->>BE: POST /files/upload-url metadata
    BE->>BE: Validate file name, size, content-type
    BE->>S3: Generate presigned PUT URL
    BE-->>FE: Return upload URL + object key
    FE->>S3: PUT file to presigned URL
    S3-->>FE: Upload success
    FE->>BE: POST /files/complete object key
    BE->>BE: Save metadata to database
```

Lệnh thử presigned download:

```bash
# Tạo presigned URL
docker exec -it localstack awslocal s3 presign \
  s3://demo-bucket/hello.txt \
  --expires-in 300
```

Sau đó dùng URL được sinh ra để test bằng `curl`.

Bài tập:

- Tạo API giả lập `GET /files/{key}/download-url` trong Spring Boot.
- API trả về URL có hạn 5 phút.
- Test bằng browser hoặc `curl`.

---

### Buổi 4 — Tích hợp Spring Boot với S3 LocalStack

Mục tiêu:

- Cấu hình AWS SDK trong Spring Boot.
- Upload/download/list/delete object bằng code Java.
- Biết bật path-style access khi dùng local S3-compatible endpoint.

Cấu hình `application.yml`:

```yaml
aws:
  region: ap-southeast-1
  access-key: test
  secret-key: test
  s3:
    endpoint: http://localhost:4566
    bucket: demo-bucket
```

Bean `S3Client`:

```java
@Configuration
public class S3Config {

    @Bean
    public S3Client s3Client(
            @Value("${aws.region}") String region,
            @Value("${aws.access-key}") String accessKey,
            @Value("${aws.secret-key}") String secretKey,
            @Value("${aws.s3.endpoint}") String endpoint
    ) {
        return S3Client.builder()
                .region(Region.of(region))
                .endpointOverride(URI.create(endpoint))
                .credentialsProvider(
                        StaticCredentialsProvider.create(
                                AwsBasicCredentials.create(accessKey, secretKey)
                        )
                )
                .serviceConfiguration(
                        S3Configuration.builder()
                                .pathStyleAccessEnabled(true)
                                .build()
                )
                .build();
    }
}
```

Service upload file:

```java
@Service
@RequiredArgsConstructor
public class FileStorageService {

    private final S3Client s3Client;

    @Value("${aws.s3.bucket}")
    private String bucket;

    public String upload(MultipartFile file) throws IOException {
        String key = "uploads/" + UUID.randomUUID() + "-" + file.getOriginalFilename();

        PutObjectRequest request = PutObjectRequest.builder()
                .bucket(bucket)
                .key(key)
                .contentType(file.getContentType())
                .metadata(Map.of(
                        "original-filename", Objects.toString(file.getOriginalFilename(), "unknown")
                ))
                .build();

        s3Client.putObject(
                request,
                RequestBody.fromInputStream(file.getInputStream(), file.getSize())
        );

        return key;
    }
}
```

Controller mẫu:

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/files")
public class FileController {

    private final FileStorageService fileStorageService;

    @PostMapping("/upload")
    public ResponseEntity<Map<String, String>> upload(@RequestParam("file") MultipartFile file) throws IOException {
        String key = fileStorageService.upload(file);
        return ResponseEntity.ok(Map.of("key", key));
    }
}
```

Bài tập:

- Tạo API upload file.
- Tạo API list file theo prefix.
- Tạo API delete file theo key.

---

### Buổi 5 — Presigned URL trong Spring Boot

Mục tiêu:

- Viết API tạo presigned download URL.
- Viết API tạo presigned upload URL.
- Hiểu vì sao presigned URL giúp giảm tải backend.

Bean `S3Presigner`:

```java
@Bean
public S3Presigner s3Presigner(
        @Value("${aws.region}") String region,
        @Value("${aws.access-key}") String accessKey,
        @Value("${aws.secret-key}") String secretKey,
        @Value("${aws.s3.endpoint}") String endpoint
) {
    return S3Presigner.builder()
            .region(Region.of(region))
            .endpointOverride(URI.create(endpoint))
            .credentialsProvider(
                    StaticCredentialsProvider.create(
                            AwsBasicCredentials.create(accessKey, secretKey)
                    )
            )
            .serviceConfiguration(
                    S3Configuration.builder()
                            .pathStyleAccessEnabled(true)
                            .build()
            )
            .build();
}
```

Tạo presigned download URL:

```java
public String createDownloadUrl(String key) {
    GetObjectRequest getObjectRequest = GetObjectRequest.builder()
            .bucket(bucket)
            .key(key)
            .build();

    GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
            .signatureDuration(Duration.ofMinutes(5))
            .getObjectRequest(getObjectRequest)
            .build();

    return s3Presigner.presignGetObject(presignRequest).url().toString();
}
```

Tạo presigned upload URL:

```java
public String createUploadUrl(String key, String contentType) {
    PutObjectRequest putObjectRequest = PutObjectRequest.builder()
            .bucket(bucket)
            .key(key)
            .contentType(contentType)
            .build();

    PutObjectPresignRequest presignRequest = PutObjectPresignRequest.builder()
            .signatureDuration(Duration.ofMinutes(5))
            .putObjectRequest(putObjectRequest)
            .build();

    return s3Presigner.presignPutObject(presignRequest).url().toString();
}
```

Bài tập:

- API `POST /files/upload-url` nhận `fileName`, `contentType`.
- API trả về `key` và `uploadUrl`.
- Dùng `curl -X PUT` upload file trực tiếp lên LocalStack S3.

---

### Buổi 6 — File lớn, multipart upload và retry mindset

Mục tiêu:

- Hiểu vì sao file lớn không nên upload qua backend nếu không cần thiết.
- Hiểu multipart upload: chia file thành nhiều part, upload độc lập, complete sau cùng.
- Biết các vấn đề phỏng vấn hay hỏi: retry, timeout, idempotency, cleanup failed upload.

Flow multipart upload:

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as Spring Boot API
    participant S3 as LocalStack S3

    FE->>BE: Start multipart upload
    BE->>S3: CreateMultipartUpload
    S3-->>BE: uploadId
    BE-->>FE: uploadId + object key

    loop For each part
        FE->>BE: Get presigned URL for part N
        BE->>S3: Presign UploadPart
        BE-->>FE: part upload URL
        FE->>S3: Upload part N
        S3-->>FE: ETag
    end

    FE->>BE: Complete upload with part ETags
    BE->>S3: CompleteMultipartUpload
    S3-->>BE: Object created
```

Bài tập lý thuyết:

Trả lời các câu sau:

1. Nếu upload part số 3 fail thì có cần upload lại toàn bộ file không?
2. Vì sao cần lưu `uploadId`?
3. Nếu user upload dở rồi tắt browser thì cleanup thế nào?
4. File 200MB nên upload qua backend hay presigned URL? Vì sao?

---

### Buổi 7 — Integration test và phỏng vấn

Mục tiêu:

- Viết integration test cho service upload/list/delete.
- Biết cách trình bày kinh nghiệm S3 khi đi phỏng vấn.
- Biết giới hạn giữa LocalStack và AWS thật.

Test checklist:

- Upload file thành công.
- Upload file trùng key thì object bị ghi đè hoặc reject theo logic app.
- List file theo prefix.
- Delete file thành công.
- Download URL hết hạn thì không dùng được.
- Không cho upload file vượt size limit.
- Không cho upload content-type không hợp lệ.

Câu hỏi phỏng vấn nên luyện:

1. S3 khác filesystem truyền thống thế nào?
2. Bucket, object, key là gì?
3. Presigned URL dùng để làm gì?
4. Khi nào upload qua backend, khi nào upload trực tiếp lên S3?
5. Multipart upload giải quyết vấn đề gì?
6. Làm sao tránh public bucket nhầm?
7. Nếu user upload file độc hại thì backend cần validate gì?
8. Nếu upload xong S3 thành công nhưng lưu DB thất bại thì xử lý sao?
9. Nếu lưu DB thành công nhưng upload S3 thất bại thì xử lý sao?
10. Vì sao cần content-type và metadata?

## 7. Project cuối khóa: Spring Boot S3 File Service

Tên project:

```text
s3-file-service
```

Chức năng cần có:

```text
POST   /files/upload             Upload file qua backend
POST   /files/upload-url         Tạo presigned upload URL
GET    /files/{id}/download-url  Tạo presigned download URL
GET    /files                    List metadata file
DELETE /files/{id}               Delete file
```

Database local có thể dùng PostgreSQL Docker. Entity gợi ý:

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

Flow upload qua backend:

```mermaid
sequenceDiagram
    participant Client
    participant API as Spring Boot API
    participant DB as PostgreSQL
    participant S3 as LocalStack S3

    Client->>API: POST /files/upload multipart file
    API->>API: Validate file name, size, content-type
    API->>S3: PutObject
    S3-->>API: Upload success
    API->>DB: Save metadata
    DB-->>API: Saved
    API-->>Client: fileId + objectKey
```

Flow upload trực tiếp bằng presigned URL:

```mermaid
sequenceDiagram
    participant Client
    participant API as Spring Boot API
    participant DB as PostgreSQL
    participant S3 as LocalStack S3

    Client->>API: POST /files/upload-url
    API->>API: Generate object key
    API->>DB: Save metadata status=PENDING
    API->>S3: Presign PUT URL
    API-->>Client: uploadUrl + fileId + objectKey
    Client->>S3: PUT file
    S3-->>Client: 200 OK
    Client->>API: POST /files/{id}/complete
    API->>S3: HeadObject
    S3-->>API: Object exists + metadata
    API->>DB: Update status=UPLOADED
    API-->>Client: Done
```

## 8. Cấu trúc thư mục project gợi ý

```text
s3-file-service/
├── docker-compose.yml
├── README.md
├── src/main/java/com/example/s3fileservice/
│   ├── config/
│   │   └── S3Config.java
│   ├── controller/
│   │   └── FileController.java
│   ├── service/
│   │   └── FileStorageService.java
│   ├── repository/
│   │   └── FileMetadataRepository.java
│   ├── entity/
│   │   └── FileMetadata.java
│   └── dto/
│       ├── UploadUrlRequest.java
│       ├── UploadUrlResponse.java
│       └── FileResponse.java
└── src/test/java/
    └── FileStorageServiceTest.java
```

## 9. Cheat sheet lệnh S3 với LocalStack

```bash
# List bucket
docker exec -it localstack awslocal s3 ls

# Create bucket
docker exec -it localstack awslocal s3 mb s3://demo-bucket

# Remove empty bucket
docker exec -it localstack awslocal s3 rb s3://demo-bucket

# Upload file
docker exec -it localstack awslocal s3 cp /tmp/hello.txt s3://demo-bucket/hello.txt

# Download file
docker exec -it localstack awslocal s3 cp s3://demo-bucket/hello.txt /tmp/hello-downloaded.txt

# List objects
docker exec -it localstack awslocal s3 ls s3://demo-bucket --recursive

# Delete object
docker exec -it localstack awslocal s3 rm s3://demo-bucket/hello.txt

# Head object
docker exec -it localstack awslocal s3api head-object \
  --bucket demo-bucket \
  --key hello.txt

# Put object with metadata
docker exec -it localstack awslocal s3api put-object \
  --bucket demo-bucket \
  --key uploads/hello.txt \
  --body /tmp/hello.txt \
  --content-type text/plain \
  --metadata owner=thang,source=local

# Presign download URL
docker exec -it localstack awslocal s3 presign \
  s3://demo-bucket/uploads/hello.txt \
  --expires-in 300
```

## 10. Những lỗi thường gặp

### Lỗi 1: `zsh: command not found: awslocal`

Bạn chưa cài `awslocal` trên máy host. Cách đơn giản là chạy `awslocal` bên trong container:

```bash
docker exec -it localstack awslocal s3 ls
```

### Lỗi 2: `docker exec requires at least 2 arguments`

Bạn chạy thiếu command. Muốn vào container thì dùng:

```bash
docker exec -it localstack bash
```

Không dùng:

```bash
docker exec -it localstack
```

### Lỗi 3: Spring Boot không connect được S3

Kiểm tra:

- LocalStack có đang chạy không?
- Endpoint có đúng `http://localhost:4566` không?
- Có bật path-style access không?
- Bucket đã tồn tại chưa?
- Region có thống nhất không?

### Lỗi 4: Presigned URL không dùng được

Kiểm tra:

- URL đã hết hạn chưa?
- Method có đúng không? GET URL phải dùng GET, PUT URL phải dùng PUT.
- Content-Type khi PUT có khớp với lúc ký URL không?
- Endpoint trong URL có truy cập được từ máy host không?

## 11. Checklist hoàn thành khóa học

Bạn được xem là học ổn S3 nếu làm được các việc sau mà không cần copy quá nhiều:

- Tạo bucket local bằng LocalStack.
- Upload/download/delete object bằng CLI.
- Dùng prefix để tổ chức object key.
- Xem metadata bằng `head-object`.
- Tạo Spring Boot API upload file lên S3.
- Tạo presigned download URL.
- Tạo presigned upload URL.
- Giải thích được upload qua backend vs upload trực tiếp lên S3.
- Giải thích được multipart upload.
- Viết được vài integration test với LocalStack.
- Biết nói về S3 trong phỏng vấn backend.

## 12. Cách mô tả project trong CV

```text
Built a Spring Boot file storage service using Amazon S3-compatible APIs with LocalStack for local development. Implemented file upload/download, object metadata management, presigned URLs, and integration tests for S3 workflows.
```

Bản tiếng Việt để nói phỏng vấn:

```text
Em có làm một service quản lý file bằng Spring Boot và S3. Ở local em dùng LocalStack để giả lập S3, backend dùng AWS SDK để upload/download object, lưu metadata file vào database và tạo presigned URL để frontend upload hoặc download trực tiếp. Em cũng xử lý validate content-type, size limit, object key và viết test cho các flow upload/list/delete.
```

## 13. Thứ tự học ngắn gọn

Nếu chỉ có ít thời gian, học theo thứ tự này:

```text
Bucket/Object/Key
→ Upload/Download/Delete
→ Metadata/Content-Type
→ Presigned URL
→ Spring Boot S3Client
→ Presigned URL trong Spring Boot
→ Multipart Upload concept
→ Integration Test
```
