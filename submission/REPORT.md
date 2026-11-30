# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · AWS CLI (`./aws/lab.sh deploy v1`) |
| Tên lab và Region | `day16-pth1406-cli` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:10cc6902b4c1e08b0702a8196484951f93aae0da791d7d33a58035e299fd5559` |

## Deploy và kiểm chứng API

```text
Deployed v1 (sha256:10cc6902b4c1e08b0702a8196484951f93aae0da791d7d33a58035e299fd5559). Run aws/lab.sh endpoint to get the task URL.
```

- **Trạng thái dịch vụ cloud (ECS Fargate · cluster `day16-pth1406-cli`, service `chatbot`):** `status=ACTIVE`, `launchType=FARGATE`, `desiredCount=1`, `runningCount=1`; task hiện tại `lastStatus=RUNNING`, `healthStatus=HEALTHY` (ảnh đính kèm: [cp1-ecs-tasks.png](cp1-ecs-tasks.png)).

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "dc30f7b896aa4ef08e59095f3eccbece", "reply": "Theo ghi chú Day 16 về triển khai chatbot trên cloud, các bước chính bao gồm:\n\n- Trên AWS: Lưu ảnh container vào ECR, sử dụng ECS để lên lịch service, Fargate cung cấp tài nguyên tính toán, và CloudWatch nhận logs.\n- Trên Google Cloud: Lưu ảnh container vào Artifact Registry, Cloud Run phục vụ container, và Cloud Logging nhận logs.\n- Xử lý bí mật (secret): Cung cấp thông tin xác thực khi container bắt đầu, không để giá trị này trong ảnh container hoặc trong logs ứng dụng. \n\nĐó là các bước chính để triển khai chatbot trên cloud theo ghi chú Day 16."}
```

- `request_id`: `dc30f7b896aa4ef08e59095f3eccbece` (`status=ok`, `version=v1`, `provider=openrouter`, `model=openai/gpt-4.1-mini`).

## Đối chiếu log

Log Group CloudWatch: `/ecs/day16-pth1406-cli` (`ap-southeast-2`).

```text
2026-11-30T14:32:25.355000+00:00 ecs/chatbot/d50a5712ed924eeb8a5f8f1c8150273b INFO:     chat_ok request_id=dc30f7b896aa4ef08e59095f3eccbece version=v1 latency_ms=7610 tool_calls=3
```

- **Khớp `request_id`:** `dc30f7b896aa4ef08e59095f3eccbece`
- **Release (`version`):** `v1`
- **`latency_ms`:** `7610`
- **`tool_calls`:** `3`

## Danh tính, đường request và secret

- **Danh tính deploy:** Phiên AWS CLI của sandbox (`day16-sandbox`) chạy `./aws/lab.sh deploy v1` để tạo/cập nhật CloudFormation stack, push image lên ECR, tạo tham số SSM và triển khai ECS service.
- **Danh tính runtime:** ECS Fargate dùng `TaskExecutionRole` (tạo trong `aws/infra.yaml` cho `ecs-tasks.amazonaws.com`) để kéo image từ ECR của stack, ghi stdout/stderr vào CloudWatch Logs (`/ecs/day16-pth1406-cli`) và đọc secret lúc khởi động (`ssm:GetParameters`). Container chỉ gọi LLM provider qua HTTPS nên không dùng ECS `TaskRole`.
- **Đường đi request:** Máy học viên → public IPv4 của ECS task trên cổng `8080` → VPC (`10.16.0.0/16`) qua Internet Gateway → `ChatbotSecurityGroup` (chỉ mở ingress TCP `8080` từ `STUDENT_CIDR` `/32`, egress TCP `443`) → FastAPI trong container → gọi OpenRouter API qua HTTPS.
- **Cách runtime nhận key:** `./aws/lab.sh` đọc key từ `.env` qua `app/read_key.py` và lưu vào **AWS SSM Parameter Store** dạng `SecureString` (`/day16/day16-pth1406-cli/<owner>/llm-api-key/openrouter`). Khi container khởi động, ECS nạp giá trị từ ARN của parameter này vào biến môi trường `LLM_API_KEY` qua trường `Secrets` của task definition (key không nằm trong Docker image hay log).

## Dọn tài nguyên

- **Lệnh đã chạy:** `./aws/lab.sh destroy` (với `LAB_NAME=day16-pth1406-cli`, `AWS_REGION=ap-southeast-2`)

```text
cleanup_ok lab=day16-pth1406-cli
```

- Đã xóa CloudFormation stack `day16-pth1406-cli` (gồm ECS service/cluster, ECR repository, CloudWatch log group, VPC) và tham số SSM Parameter Store của lab. Không tạo AWS Secrets Manager secret riêng.

## Phần tự chọn hoặc lỗi còn gặp

- Không thực hiện phần tự chọn L4 (`v1 → v2 → v1`).
- **Lưu ý trong quá trình thực hiện:** Khi thử `AWS_REGION=us-east-1`, lệnh `cloudformation:DescribeStacks` bị từ chối bởi Service Control Policy của tổ chức (`AccessDenied`). Chuyển sang region sandbox cho phép là `ap-southeast-2` thì toàn bộ các bước deploy, verify, đối chiếu log và destroy đều thành công.
