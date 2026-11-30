# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Đào Huy Hoàng · 2A202603451 |
| Cloud và cách triển khai | AWS, CLI (`aws/lab.sh`) |
| Tên lab và Region | day16-2a202603451 · ap-southeast-2 |
| Release, provider và model | v1 · openai · gpt-4.1-mini |
| Image digest | sha256:c8c5aa42293e44f2621093214dfc7f8be5fbc6ce6f250da79b230b69c88e7475 |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```text
Deployed v1 (sha256:c8c5aa42293e44f2621093214dfc7f8be5fbc6ce6f250da79b230b69c88e7475). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả smoke:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-4.1-mini", "provider": "openai", "request_id": "661d0e9e44ed405fbd2a5863173839bd", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước sau: \n\n- Trên AWS: Đầu tiên, lưu trữ ảnh container của chatbot trên ECR. Sau đó, ECS sẽ lập lịch dịch vụ để chạy container, Fargate cung cấp tài nguyên máy tính để chạy, và CloudWatch sẽ nhận và quản lý các log từ dịch vụ.\n\n- Trên GCP: Lưu trữ ảnh container trong Artifact Registry, sau đó Cloud Run sẽ phục vụ container chatbot, và Cloud Logging sẽ nhận và quản lý các log."}
```

## Đối chiếu log

Dòng `chat_ok` có cùng `request_id` với dòng `DAY16_SMOKE` ở trên:

```text
2026-11-30T13:59:49.779000+00:00 ecs/chatbot/b86306a47dba48be9f7b86d8a55adfd6 INFO:     chat_ok request_id=661d0e9e44ed405fbd2a5863173839bd version=v1 latency_ms=5690 tool_calls=2
```

- Release: `v1`
- `tool_calls`: `2`
- `latency_ms`: `5690`
- `request_id`: `661d0e9e44ed405fbd2a5863173839bd` — khớp với kết quả smoke.

## Danh tính, đường request và secret

- **Ai deploy:** credentials phiên `aws login --profile day16` của tôi (vai trò `AccountFullAccessRole`), dùng AWS CLI + CloudFormation. Tôi không tạo access key dài hạn; phiên đăng nhập tự refresh.
- **Danh tính runtime:** ECS dùng **task execution role** để kéo image từ ECR, ghi log vào CloudWatch và đọc đúng ARN secret được truyền vào task definition. Container không cần task role riêng.
- **Secret:** key LLM nằm trong **AWS Secrets Manager** tên `day16/day16-2a202603451/llm-api-key/openai`, do tôi tự tạo. ECS inject thành biến môi trường `LLM_API_KEY` qua trường `Secrets` trong task definition. Key không nằm trong image, mã nguồn hay báo cáo này.
- **Đường request:** máy tôi → IPv4 public của task Fargate cổng `8080` (security group chỉ cho phép IP trong `STUDENT_CIDR`) → container Uvicorn → HTTPS tới provider. Log được ghi về nhóm log `/ecs/day16-2a202603451`.

## Dọn tài nguyên

Đã chạy trong cùng phiên CLI với các biến môi trường của bài lab:

```bash
./aws/lab.sh destroy

aws secretsmanager delete-secret \
  --region "$AWS_REGION" \
  --secret-id "$AWS_LLM_SECRET_ARN"
```

Bằng chứng xóa stack và tài nguyên:

```text
cleanup_ok lab=day16-2a202603451
```

Bằng chứng xóa secret (đã bỏ account ID khỏi ARN):

```text
Name: day16/day16-2a202603451/llm-api-key/openai
DeletionDate: 2026-12-30T21:13:52.888000+07:00
```

Như vậy stack CloudFormation, ECR, ECS, log group và VPC đã được xóa; secret đang ở trạng thái scheduled for deletion theo `DeletionDate` ở trên.

> Sau L4, secret đã được `restore-secret` và tài nguyên được tạo lại. Phần này sẽ được cập nhật bằng kết quả dọn cuối cùng (`cleanup_ok` và `DeletionDate` mới).

## Phần tự chọn hoặc lỗi còn gặp

### L4 · Thử phát hành và quay lui

Đã thực hiện chuỗi `v1 → v2 → v1` sau khi hoàn tất core. Do mã nguồn không đổi, cả ba release dùng chung một image digest; điểm khác biệt là release tag/trường `version` trong response.

| Bước | Lệnh | `version` trong smoke | `request_id` | `tool_calls` |
| --- | --- | --- | --- | --- |
| Baseline | `./aws/lab.sh deploy v1` | `v1` | `37d0e7fd54184f80a47ac8b41b68b205` | 2 |
| Phát hành | `./aws/lab.sh deploy v2` | `v2` | `19aac45823d44a239eb389999592a407` | 1 |
| Quay lui | `./aws/lab.sh deploy v1` | `v1` | `810a8d52794e40b2a077130e3e57bf78` | 1 |

Image digest trong cả ba lần:

```text
sha256:c8c5aa42293e44f2621093214dfc7f8be5fbc6ce6f250da79b230b69c88e7475
```

Dòng log đối chiếu của release `v2`:

```text
2026-11-30T14:32:25.282000+00:00 ecs/chatbot/770f6301af1947de8c2a55a1b1d8944b INFO:     chat_ok request_id=19aac45823d44a239eb389999592a407 version=v2 latency_ms=3811 tool_calls=1
```

Dòng log đối chiếu sau khi quay về `v1`:

```text
2026-11-30T14:36:40.967000+00:00 ecs/chatbot/da213dcca774447b842acbd9554fcbe6 INFO:     chat_ok request_id=810a8d52794e40b2a077130e3e57bf78 version=v1 latency_ms=4011 tool_calls=1
```

### Lỗi đã khắc phục

- Lúc deploy lần đầu, Docker Desktop credential helper báo `The stub received bad data` vì token ECR dài không lưu được vào Windows Credential Manager. Đã khắc phục bằng credential helper ECR tạm trong thư mục temp, không sửa file trong repo.
- Lệnh `./aws/lab.sh logs` ban đầu báo `InvalidParameterException` do Git Bash tự chuyển đổi đối số `/ecs/...` thành đường dẫn Windows. Đã đọc log thành công bằng:

```bash
MSYS_NO_PATHCONV=1 ./aws/lab.sh logs
```
