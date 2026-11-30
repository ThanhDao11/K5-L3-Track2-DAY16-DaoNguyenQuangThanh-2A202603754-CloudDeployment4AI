# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform |
| Tên lab và Region | day16-2a202603754 · ap-southeast-2 |
| Release, provider và model | v1 · openrouter · openai/gpt-4o-mini |
| Image digest | `sha256:d41a759e17a2479eba8b27ac67690e337a100a1aa31c20ba14eb648c5c4f3253` |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4o-mini", "provider": "openrouter", "request_id": "aaab2cad26d844e4b17f89392c50799f", "reply": "Theo ghi chú Day 16, để triển khai chatbot trên cloud, bạn cần thực hiện các bước sau:\n\n**Trên AWS:**\n1. **ECR**: Lưu trữ hình ảnh container.\n2. **ECS**: Lên lịch dịch vụ.\n3. **Fargate**: Cung cấp tài nguyên tính toán.\n4. **CloudWatch**: Nhận và quản lý logs.\n\n**Trên GCP:**\n1. **Artifact Registry**: Lưu trữ hình ảnh container.\n2. **Cloud Run**: Phục vụ container.\n3. **Cloud Logging**: Nhận logs.\n\n**Về xử lý bí mật:**\n- Cung cấp thông tin xác thực khi container khởi động.\n- Giữ giá trị của chúng ra khỏi hình ảnh và logs ứng dụng."}

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.
2026-11-30T17:43:10.188000+00:00 ecs/chatbot/770399d9d54b46528d2f0613439a1daa INFO:     chat_ok request_id=aaab2cad26d844e4b17f89392c50799f version=v1 latency_ms=10504 tool_calls=5

- Release: `v1`
- `tool_calls`: `5`

## Danh tính, đường request và secret

Ghi ngắn gọn ai deploy, runtime dùng danh tính nào, request tới container bằng đường nào và runtime nhận key từ đâu.

- **Danh tính deploy:** IAM User/Role của tài khoản sandbox dùng để chạy Terraform và AWS CLI (`aws sts get-caller-identity`).
- **Danh tính runtime:** ECS Task Execution Role (chỉ có quyền kéo image từ ECR repo của lab, ghi log lên CloudWatch log group `/ecs/day16-2a202603754` và đọc secret key từ AWS Secrets Manager).
- **Đường đi request:** Máy gọi → Internet → Security Group (chỉ mở TCP `8080` cho IP `STUDENT_CIDR`) → Public IP của ECS Fargate task → Container chatbot → gọi HTTPS ra OpenRouter API.
- **Nhận key:** API key được lưu trong AWS Secrets Manager (`day16-2a202603754-llm-key`) và ECS inject vào biến môi trường container lúc khởi động qua trường `secrets` của Task Definition.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất.
- Lệnh đã dùng: `./aws/lab.sh destroy-tf` (và xóa secret `day16-2a202603754-llm-key`)
- Tên lab: `day16-2a202603754`
- Bằng chứng: `cleanup_ok lab=day16-2a202603754`

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.
