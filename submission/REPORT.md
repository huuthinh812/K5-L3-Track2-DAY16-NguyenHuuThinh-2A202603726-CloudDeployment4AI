# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS (ECS trên Fargate), Terraform: `./aws/lab.sh deploy-tf v1` |
| Tên lab và Region | `day16-2a202603726-tf`, `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1`, `gemini`, `gemini-3.1-flash-lite` |
| Image digest | `sha256:13840e9f9ab967b1d3df79c8f9d888cb2f8b5727aa56b6a1c7574d4607e79886` |

Lab chạy trên tài khoản AWS cá nhân (Free plan). Region là `ap-southeast-2` vì project được AWS gán Region này. Account ID và IP công cộng đã được che trong báo cáo.

## Deploy và kiểm chứng API

Terraform tạo ECS service và chờ service ổn định trước khi script báo deploy xong:

```text
aws_ecs_service.chatbot[0]: Creation complete after 2m7s [id=arn:aws:ecs:ap-southeast-2:<ACCOUNT_ID>:service/day16-2a202603726-tf/chatbot]
Apply complete! Resources: 3 added, 1 changed, 0 destroyed.
Deployed v1 (sha256:13840e9f9ab967b1d3df79c8f9d888cb2f8b5727aa56b6a1c7574d4607e79886). Run aws/lab.sh endpoint to get the task URL.
```

Kết quả `./aws/lab.sh verify` gọi tới dịch vụ trên AWS:

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "60b4bfc6e708467db4a83b61c2885344", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud (AWS hoặc GCP) về cơ bản bao gồm:\n\n1.  **Lưu trữ hình ảnh (Image Registry):** Đẩy container image của chatbot lên **ECR** (AWS) hoặc **Artifact Registry** (GCP).\n2.  **Triển khai dịch vụ (Service Deployment):** Chạy container bằng **ECS/Fargate** (AWS) hoặc **Cloud Run** (GCP).\n3.  **Giám sát (Monitoring):** Theo dõi log của chatbot thông qua **CloudWatch** (AWS) hoặc **Cloud Logging** (GCP).\n\n*Lưu ý về bảo mật:* Các thông tin nhạy cảm (secrets) như API keys nên được quản lý qua dịch vụ chuyên biệt (như AWS Secrets Manager hoặc Secret Manager của GCP) và truyền vào môi trường container dưới dạng biến môi trường hoặc mount volume để đảm bảo an toàn."}
```

`/healthz` trả về `status: ok`. `/chat` và `/version` báo cùng release, provider và model. `/chat` trả về câu trả lời từ Gemini và `request_id`.

## Đối chiếu log

Dòng log từ CloudWatch, log group `/ecs/day16-2a202603726-tf`, lấy bằng `./aws/lab.sh logs`:

```text
2026-11-30T10:26:46.244000+00:00 ecs/chatbot/c544ea9c1cd64b0186a3272339c63893 INFO:     chat_ok request_id=60b4bfc6e708467db4a83b61c2885344 version=v1 latency_ms=4737 tool_calls=2
```

| Trường | Response của `/chat` | Log CloudWatch |
| --- | --- | --- |
| `request_id` | `60b4bfc6e708467db4a83b61c2885344` | `60b4bfc6e708467db4a83b61c2885344` |
| Release | `v1` | `v1` |
| `tool_calls` | Không có trong response | `2` |
| `latency_ms` | Không có trong response | `4737` |

`request_id` trùng nhau, nên response và dòng log thuộc cùng một request. Trong request này, agent có 2 lượt gọi công cụ.

## Danh tính, đường request và secret

**Danh tính deploy.** AWS CLI và Terraform dùng credential tạm thời của role `AccountFullAccessRole`, lấy qua `aws login`. Danh tính này tạo hạ tầng, push image lên ECR và lưu key vào SSM. Đây không phải root user, và lab không dùng access key dài hạn. Role này có quyền rộng hơn mức lab cần. Trong môi trường dùng chung, nên dùng một role deploy giới hạn theo tài nguyên của lab.

**Danh tính runtime.** ECS dùng execution role `day16-2a202603726-tf-execution` để khởi động task và gửi log. Role này kéo image từ ECR repo của lab, ghi vào log group của lab và gọi `ssm:GetParameters` trên đúng parameter chứa key. Riêng `ecr:GetAuthorizationToken` dùng `Resource: "*"`. Container không có task role vì code của chatbot không gọi AWS API.

**Đường request.** Không có load balancer:

```text
Máy gọi API
  -> HTTP tới public IPv4 của task, cổng 8080
  -> Internet Gateway của VPC
  -> Security Group (chỉ cho TCP 8080 từ một IPv4 /32)
  -> network interface của Fargate task trong public subnet
  -> container FastAPI, POST /chat
  -> HTTPS 443 qua Internet Gateway -> Gemini API
```

Câu trả lời đi ngược lại về máy gọi. Log từ stdout/stderr của container được driver `awslogs` gửi tới CloudWatch. Đoạn từ máy gọi tới container dùng HTTP, không mã hóa, nên chỉ phù hợp với dữ liệu mẫu của lab.

**Secret.** `lab.sh` đọc key từ `.env` trên máy và lưu vào SSM Parameter Store dưới dạng `SecureString`. Trường `secrets` của task definition chỉ chứa ARN của parameter. Khi task khởi động, ECS dùng execution role để đọc key rồi đưa vào container qua biến môi trường `LLM_API_KEY`. Giá trị key không nằm trong image, task definition hay Terraform state. Git bỏ qua file `.env`.

## Dọn tài nguyên

- Lệnh: `./aws/lab.sh destroy-tf`
- Tên lab: `day16-2a202603726-tf`

```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603726-tf
```

Sau khi dọn, kiểm tra lại bằng các lệnh AWS CLI chỉ đọc ở `ap-southeast-2`:

| Tài nguyên | Kết quả |
| --- | --- |
| ECS | Cluster của lab ở trạng thái `INACTIVE`, không còn task definition `ACTIVE` |
| ECR và IAM | ECR repo và execution role của lab không còn tồn tại |
| CloudWatch và SSM | Không còn log group của lab hay parameter dưới `/day16/` |
| Mạng | Không còn VPC, subnet, security group, Internet Gateway hay route table mang tag của lab. Region không có network interface hay Elastic IP nào |

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần L4 (`v1 → v2 → v1`). Hai lỗi dưới đây đã được xử lý trong lượt chạy, và không còn bước nào bị chặn.

**1. Docker không lưu được thông tin đăng nhập ECR.** Lần deploy đầu tạo xong 15 tài nguyên nền rồi dừng trước khi push image:

```text
error saving credentials: error storing credentials - err: exit status 1, out: `The stub received bad data.`
```

- **Nguyên nhân có khả năng nhất:** Docker trong WSL lưu thông tin đăng nhập qua `desktop.exe` (Windows Credential Manager). Token ECR dài khoảng 4.300 ký tự, vượt giới hạn khoảng 2.560 byte cho mỗi mục.
- **Cách xử lý:** đặt `DOCKER_CONFIG` tới một thư mục tạm, chỉ chủ sở hữu có quyền truy cập và không dùng credential helper đó, rồi chạy lại `deploy-tf v1`. Terraform dùng lại hạ tầng nền trong state, và lần chạy này hoàn tất. Thư mục tạm đã được xóa sau lab.

**2. `verify` không kết nối được tới chatbot.** Lần gọi đầu báo:

```text
API verification failed (URLError).
```

- **Đã kiểm tra:** ECS service vẫn có 1 task đang chạy. Trong 10 lần kiểm tra liên tiếp, máy gọi xuất hiện với hai IP công cộng khác nhau, trong khi Security Group chỉ cho phép một IP. Cả 12 lần thử `/healthz` lúc đó đều hết thời gian chờ, dù trước đó 4 lần gọi đều trả về HTTP 200.
- **Nguyên nhân có khả năng nhất:** kết nối tới chatbot đi ra bằng IP không được phép. Không có log mạng từ phía AWS để xác nhận.
- **Kết quả:** lần chạy `verify` sau đó thành công. Security Group vẫn chỉ cho phép một IPv4 `/32`, không mở cho `0.0.0.0/0`. Bằng chứng trong báo cáo lấy từ lần chạy thành công này.
