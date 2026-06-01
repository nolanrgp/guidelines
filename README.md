# HƯỚNG DẪN SỬ DỤNG 9ROUTER + FREE AI PROVIDERS + IDE INTEGRATION

Version: 1.0

---

# Mục Tiêu

Tài liệu này quy định cách sử dụng 9Router làm AI Gateway trung tâm cho toàn bộ:

* IDE
* AI Coding Assistant
* AI Agent
* Internal Tool
* Local Application

Mục tiêu:

```txt id="yxk21f"
✓ Tối ưu chi phí AI
✓ Tận dụng AI miễn phí
✓ Tự động fallback khi lỗi/quota/rate limit
✓ Không phụ thuộc provider
✓ Có local AI fallback
✓ Quản lý AI tập trung
✓ Dễ mở rộng sau này
```

---

# Kiến Trúc Tổng Quan

Tất cả ứng dụng phải đi qua 9Router.

```txt id="xk6l0m"
IDE / Agent / App
          ↓
       9Router
          ↓
 ┌────────────────────┐
 │ Premium Providers  │
 │ Free Providers     │
 │ Local Models       │
 └────────────────────┘
```

Không gọi trực tiếp:

```txt id="95j4d7"
OpenAI
Claude
Gemini
OpenRouter
Cloudflare
NVIDIA
Qwen
```

Toàn bộ request phải dùng:

```txt id="q1h6q8"
http://localhost:20128/v1
```

---

# Nguyên Tắc Sử Dụng

## 1. Không Hardcode Provider

Sai:

```txt id="suxqj9"
Always use OpenAI
Always use Gemini
Always use Claude
```

Đúng:

```txt id="ghn9u2"
Để 9Router tự routing provider phù hợp.
```

---

## 2. Luôn Có Fallback

Mọi hệ thống AI phải có:

```txt id="n0lt2u"
Provider chính
    ↓
Free Provider
    ↓
Local Model
```

Nếu một provider:

```txt id="0e0m3j"
- Hết quota
- Rate limit
- API lỗi
- Mất kết nối
```

thì agent vẫn tiếp tục hoạt động.

---

## 3. Ưu Tiên AI Miễn Phí

Thứ tự ưu tiên:

```txt id="5kn6ki"
1. Cache
2. Local AI
3. Free Provider
4. Cheap Provider
5. Premium Provider
```

Chỉ dùng model đắt tiền khi thực sự cần.

---

## 4. Không Commit API Key

Không commit:

```txt id="vfe9ow"
.env
token
api key
oauth credential
```

vào repository.

---

# Cài Đặt 9Router

## Cài đặt

```bash id="xhmjlwm"
npm install -g 9router
```

---

## Khởi động

```bash id="2jqpn9"
9router
```

Mặc định:

```txt id="l6zrf7"
http://localhost:20128/v1
```

---

## Chạy Trong Mạng LAN

Nếu muốn nhiều máy dùng chung:

```bash id="1z2uxm"
9router --host 0.0.0.0
```

Ví dụ IP máy chủ:

```txt id="7y7j6h"
192.168.1.10
```

Các máy khác dùng:

```txt id="wgcfrk"
http://192.168.1.10:20128/v1
```

---

# Free Providers Khuyến Nghị

---

# OpenCode Free

Dễ dùng nhất.

## Kích hoạt

```txt id="8l8l0z"
Providers
→ OpenCode Free
→ Connect
```

Nếu hiển thị:

```txt id="r7v6do"
Ready
```

thì có thể sử dụng ngay.

---

# OpenRouter

## Đăng ký

```txt id="9ix8jw"
https://openrouter.ai
```

---

## Tạo API Key

```txt id="rj8v3i"
Settings
→ Keys
→ Create Key
```

---

## Kết nối

```txt id="o5g1gv"
Providers
→ OpenRouter
→ API Key
```

Ưu điểm:

```txt id="e5njlwm"
✓ Nhiều model miễn phí
✓ Tự động routing
✓ Stable
✓ Có fallback nội bộ
```

---

# Gemini

## Đăng ký

```txt id="6ck16k"
https://aistudio.google.com
```

---

## Tạo API Key

```txt id="36gltw"
Get API Key
```

---

## Kết nối

```txt id="lyv1aw"
Providers
→ Gemini
→ API Key
```

Ưu điểm:

```txt id="t0u4an"
✓ Free quota lớn
✓ Tốc độ nhanh
✓ Context dài
```

---

# Cloudflare Workers AI

## Tạo API Token

```txt id="byfek6"
Cloudflare Dashboard
→ AI
→ Workers AI
→ Create Token
```

---

## Kết nối

```txt id="p1n4fx"
Providers
→ Cloudflare
→ API Token
```

---

# NVIDIA NIM

## Đăng ký

```txt id="dq0xeh"
https://build.nvidia.com
```

---

## Tạo API Key

```txt id="e3r4rn"
Account
→ API Keys
```

---

## Kết nối

```txt id="pq9j35"
Providers
→ NVIDIA NIM
→ API Key
```

---

# Qwen

## Kết nối

```txt id="w6xyg8"
Providers
→ Qwen
→ Connect
```

Dùng làm fallback.

---

# Local AI Với Ollama

Đây là lớp fallback cuối cùng.

Nếu mất Internet hoặc toàn bộ provider lỗi, hệ thống vẫn hoạt động.

---

## Cài Ollama

### MacOS

```bash id="5srdjg"
brew install ollama
```

---

## Linux

```bash id="j3jlwm"
curl -fsSL https://ollama.com/install.sh | sh
```

---

## Tải Model

### Coding

```bash id="mu79x9"
ollama pull qwen3
ollama pull deepseek-r1
```

---

## General

```bash id="6d3cmr"
ollama pull llama3
ollama pull gemma3
```

---

## Khởi động

```bash id="5bcgxy"
ollama serve
```

---

## Kết nối Vào 9Router

```txt id="hs7mxj"
Providers
→ Ollama
→ localhost:11434
```

---

# Kết Nối 9Router Với IDE

---

# Cursor

## Mở Settings

```txt id="e9dr14"
Cursor Settings
→ Models
```

---

## Chọn

```txt id="r9fjlwm"
OpenAI Compatible
```

---

## Cấu hình

```txt id="xjlwmk"
Base URL:
http://localhost:20128/v1

API Key:
local
```

---

## Khuyến nghị

Không chọn model cố định trong Cursor.

Để 9Router tự routing provider.

---

# VSCode + Continue

## Cài Extension

```txt id="jlwm0x"
Continue
```

---

## Config

File:

```txt id="vjlwmn"
~/.continue/config.json
```

Ví dụ:

```json id="eh0yzn"
{
  "models": [
    {
      "title": "9Router",
      "provider": "openai",
      "model": "auto",
      "apiBase": "http://localhost:20128/v1",
      "apiKey": "local"
    }
  ]
}
```

---

# VSCode + Cline

## Provider

```txt id="jlwmu2"
OpenAI Compatible
```

---

## Base URL

```txt id="jlwm8l"
http://localhost:20128/v1
```

---

## API Key

```txt id="jlwmfj"
local
```

---

# VSCode + Roo Code

## Provider

```txt id="jlwmj5"
OpenAI Compatible
```

---

## Base URL

```txt id="jlwmk7"
http://localhost:20128/v1
```

---

## API Key

```txt id="jlwmh3"
local
```

---

# Claude Code

## Environment Variables

```bash id="jlwm2m"
export ANTHROPIC_BASE_URL=http://localhost:20128/v1
export ANTHROPIC_API_KEY=local
```

---

# OpenAI SDK

## JavaScript / TypeScript

```javascript id="jlwm7v"
import OpenAI from "openai"

const client = new OpenAI({
  baseURL: "http://localhost:20128/v1",
  apiKey: "local"
})
```

---

## Python

```python id="jlwmv9"
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:20128/v1",
    api_key="local"
)
```

---

# Open WebUI

## Kết nối

```txt id="jlwm9r"
Settings
→ Connections
→ OpenAI API
```

---

## Base URL

```txt id="jlwm92"
http://localhost:20128/v1
```

---

## API Key

```txt id="jlwm88"
local
```

---

# LibreChat

## Environment Variables

```env id="jlwmq8"
OPENAI_API_BASE_URL=http://localhost:20128/v1
OPENAI_API_KEY=local
```

---

# AnythingLLM

## Provider

```txt id="jlwmya"
OpenAI Compatible
```

---

## Endpoint

```txt id="jlwm6u"
http://localhost:20128/v1
```

---

# Quy Tắc Dùng AI Miễn Phí

## Được phép

```txt id="jlwmz1"
✓ Boilerplate
✓ Unit test
✓ Refactor nhỏ
✓ Viết tài liệu
✓ Dịch thuật
✓ Giải thích code
✓ JSON/YAML formatting
✓ Small coding task
```

---

## Không nên dùng trực tiếp

```txt id="jlwm4k"
✗ Payment logic
✗ Authentication
✗ Authorization
✗ Database migration
✗ Security review
✗ Production-critical architecture
```

Những phần này cần:

```txt id="jlwm18"
- Human review
- Hoặc reasoning model mạnh hơn
```

---

# Chuỗi Fallback Khuyến Nghị

```txt id="jlwm36"
OpenCode Free
      ↓
OpenRouter
      ↓
Gemini
      ↓
Cloudflare AI
      ↓
NVIDIA NIM
      ↓
Qwen
      ↓
Ollama Local
```

Mục tiêu:

```txt id="jlwm2v"
Không để AI Agent bị dừng hoạt động.
```

---

# Reverse Proxy (Khuyến Khích)

Có thể expose 9Router qua:

```txt id="jlwm0m"
Nginx
Caddy
Traefik
Cloudflare Tunnel
Tailscale
```

Ví dụ:

```txt id="jlwmje"
https://ai.company.local/v1
```

---

# Test Kết Nối

## CURL

```bash id="jlwmn1"
curl http://localhost:20128/v1/models
```

Nếu hoạt động sẽ trả về danh sách providers/models.

---

# Troubleshooting

---

## Không kết nối được

Kiểm tra:

```txt id="jlwmc7"
9Router đã chạy chưa
Port 20128 có mở chưa
Firewall có chặn không
```

---

## Unauthorized

Kiểm tra:

```txt id="jlwm0v"
API Key
Base URL
Provider type
```

---

## Không thấy model

Kiểm tra:

```txt id="jlwm90"
Provider đã connect chưa
Free provider đã Ready chưa
```

---

# Best Practices

## Nên làm

```txt id="jlwm2z"
✓ Luôn dùng 9Router
✓ Luôn có fallback
✓ Dùng free provider trước
✓ Có local AI fallback
✓ Review AI-generated code
✓ Theo dõi quota/rate limit
✓ Log provider được sử dụng
✓ Tách AI production và AI development
```

---

## Không nên làm

```txt id="jlwmt7"
✗ Hardcode provider
✗ Hardcode model
✗ Commit API key
✗ Phụ thuộc vào một AI duy nhất
✗ Tin tưởng hoàn toàn AI-generated code
✗ Dùng free AI cho security-critical logic mà không review
```

---

# Kết Luận

9Router phải được sử dụng như lớp AI Gateway trung tâm cho toàn bộ hệ thống.

Ứng dụng không cần biết:

```txt id="jlwmu8"
- Đang dùng model nào
- Đang dùng provider nào
- Provider nào đang fallback
```

Toàn bộ routing, fallback và tối ưu chi phí phải do 9Router xử lý.

Mục tiêu cuối cùng:

```txt id="jlwm4x"
✓ AI luôn hoạt động
✓ Chi phí thấp nhất
✓ Không phụ thuộc provider
✓ Có offline fallback
✓ Dễ scale
✓ Dễ quản lý tập trung
```
