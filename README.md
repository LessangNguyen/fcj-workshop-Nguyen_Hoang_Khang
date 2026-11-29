# ☁️ AWS Worklog FCAJ — Cloud Learning Portfolio

> **Báo cáo thực tập và hành trình học tập AWS First Cloud AI Journey của Nguyễn Hoàng Khang.**
> Tổng hợp tiến độ, kiến thức và hoạt động cộng đồng qua một website **song ngữ Việt–Anh**, xây dựng bằng **HTML, CSS & JavaScript**.

[![Platform](https://img.shields.io/badge/Platform-GitHub_Pages-blue.svg)](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/)
[![Stack](https://img.shields.io/badge/Stack-HTML_CSS_JavaScript-orange.svg)](static/)
[![Languages](https://img.shields.io/badge/Languages-VI_%7C_EN-green.svg)](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/)
[![Content](https://img.shields.io/badge/Content-Markdown-blue.svg)](content/)

**[🌐 Xem báo cáo trực tuyến](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/)** · **[🎟️ Sự kiện & hoạt động cộng đồng](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/events)** · **[🛠️ Workshop MediMind AWS](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop)** · **[🎬 Live Demo & Video](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop/5.7)**

---

## 📖 1. Giới thiệu (Overview)

**AWS Worklog FCAJ** là nơi trình bày báo cáo thực tập của **Nguyễn Hoàng Khang** trong chương trình **AWS First Cloud AI Journey (FCAJ)**: nhật ký **12 tuần**, đề xuất dự án, **3 bài viết kỹ thuật**, **5 sự kiện cộng đồng**, workshop **8 chương**, tự đánh giá năng lực và phản hồi sau kỳ thực tập.

Website được xuất bản trên **GitHub Pages**. Người đọc không cần cài đặt công cụ hay chạy localhost. Tắt máy phát triển hoặc dừng server local **không làm ngừng website online**; website còn phục vụ khi repository và cấu hình GitHub Pages vẫn khả dụng.

| Thông tin / Điểm truy cập | Chi tiết / Đường dẫn |
| :--- | :--- |
| **Sinh viên thực tập** | **Nguyễn Hoàng Khang** · Đại học FPT — Trí tuệ nhân tạo · Lớp `FCAJ - FPT - Season 4` |
| **Đơn vị & Thời gian** | Amazon Web Services Viet Nam (`Workforce Bootcamp - FCAJ`) · `14/09/2026 – 14/12/2026` (12 Tuần) |
| **Liên hệ** | `lessangthrug1905@gmail.com` · `0918435153` |
| **Trang báo cáo chính** | https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/ |
| **Sự kiện & hoạt động cộng đồng** | https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/events |
| **Workshop MediMind Clinical AI** | https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop |
| **Minh chứng Live Demo & Video** | https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop/5.7 · [YouTube Demo](https://www.youtube.com/watch?v=vF3kyvuShqo) |

Phần `#/events` và `#/workshop` là các tuyến điều hướng phía trình duyệt, cho phép mở thẳng từng mục báo cáo.

---

## 🌟 2. Điểm nổi bật (Key Features)

- 🌐 **Bilingual Experience**
  - Chuyển đổi nội dung **Việt–Anh** toàn diện, gồm toàn văn **3 bài blog kỹ thuật** và **8 chương Workshop**.
- 📚 **Learning Portfolio**
  - Nhật ký **12 tuần**, proposal, **3 bài blog**, **5 sự kiện** và **8 chương workshop** trong cùng một giao diện.
  - Mục chờ sau nghiệm thu (`5.6 Dọn dẹp tài nguyên`) và định hướng tương lai (`5.8`) được tách rõ trạng thái, không đánh đồng với phần đã triển khai.
- 🖼️ **Reading Experience**
  - Bài viết và tài liệu thực hành kèm sơ đồ kiến trúc, ảnh chụp màn hình AWS Console/CLI lưu cục bộ, trình phóng to ảnh và giao diện responsive.
- 🗂️ **Repository-driven Content**
  - Nội dung lấy trực tiếp từ **Markdown trong repository**, không phụ thuộc dữ liệu lưu trong trình duyệt.
  - Website chỉ đọc; hỗ trợ xuất bản sao lưu JSON, không có trình biên tập hay API ghi nội dung.
- ⚡ **Minimal Static Stack**
  - HTML, CSS và JavaScript thuần; **không React, không Hugo, không database**, không bước biên dịch.

---

## 📂 3. Cấu trúc dự án (Project Structure)

```text
.
├── index.html                           # Điểm vào website SPA
├── 404.html                             # Trang điều hướng lỗi HTTP 404
├── README.md                            # Giới thiệu và hướng dẫn
├── package.json                         # Lệnh kiểm tra (check) và xem thử (serve)
├── .nojekyll                            # Phục vụ trực tiếp static files trên GitHub Pages
├── .gitignore                           # Bỏ qua file tạm & node_modules
├── content/                             # Nội dung Markdown Việt–Anh (EN: _index.md | VI: _index.vi.md)
│   ├── 1-Worklog/                       # Nhật ký 12 tuần (1.1 – 1.12)
│   ├── 2-Proposal/                      # Đề xuất dự án MediMind Clinical AI trên AWS
│   ├── 3-BlogsPosted/                   # Ba bài viết kỹ thuật AWS
│   ├── 4-EventParticipated/             # Năm sự kiện cộng đồng đã tham gia (4.1 – 4.5)
│   ├── 5-Workshop/                      # Tài liệu workshop thực hành 8 chương (5.1 – 5.8)
│   ├── 6-Self-evaluation/               # Tự đánh giá 12 tiêu chí
│   └── 7-Feedback/                      # Phản hồi và góp ý chương trình
├── static/                              # Tài nguyên giao diện, tài liệu & hình ảnh cục bộ
│   ├── report-runtime.js                # Manifest và bộ đọc Markdown frontmatter
│   ├── fcaj-port.js                     # Giao diện, tìm kiếm nhanh (⌘K) và điều hướng
│   ├── css/fcaj-port.css                # Responsive và theme
│   ├── docs/medimind-aws-pricing-calculator.pdf  # Bản PDF dự toán AWS Pricing Calculator
│   ├── images/
│   │   ├── avatar.png                   # Ảnh đại diện sinh viên
│   │   ├── 2-Proposal/                  # Sơ đồ kiến trúc & bảng tính AWS Pricing
│   │   ├── 3-BlogsPosted/               # Sơ đồ minh họa cho 3 bài blog
│   │   ├── 4-EventParticipated/         # Ảnh minh chứng 5 sự kiện (4.1 – 4.5)
│   │   └── 5-Workshop/                  # Ảnh chụp Console & CLI các bước triển khai
│   └── ui-fcaj/aws-fcaj-logo.png        # Logo trang tổng quan
├── checks/
│   └── verify-report.mjs                # Kiểm tra toàn vẹn đường dẫn, JSON & ảnh local bằng Node.js
└── .github/workflows/
    └── pages.yml                        # Kiểm tra tự động & triển khai GitHub Pages
```

Cây trên thể hiện các thành phần chính, không liệt kê toàn bộ ảnh và tài nguyên phụ.

---

## 📝 4. Nội dung & quy ước biên tập (Content Guide)

| Nhóm nội dung | Thư mục | Phạm vi |
| :--- | :--- | :--- |
| Hồ sơ | [`content/`](content/) | Thông tin sinh viên & tổng quan báo cáo ([EN](content/_index.md) · [VI](content/_index.vi.md)) |
| Worklog | [`content/1-Worklog/`](content/1-Worklog/) | Tiến độ từng tuần trong 12 tuần (`1.1` – `1.12`) |
| Proposal | [`content/2-Proposal/`](content/2-Proposal/) | Đề xuất MediMind Clinical AI (5 phân hệ, kiến trúc AWS 3 tầng, FinOps, 7 rủi ro trọng yếu & Video Demo) |
| Blog | [`content/3-BlogsPosted/`](content/3-BlogsPosted/) | 3 bài viết kỹ thuật: Amazon Connect Health, AWS HealthImaging, Amazon DocumentDB |
| Events | [`content/4-EventParticipated/`](content/4-EventParticipated/) | Nội dung và minh chứng 5 sự kiện AWS & Cloud/AI (`4.1` – `4.5`) |
| Workshop | [`content/5-Workshop/`](content/5-Workshop/) | Tài liệu 8 chương triển khai & vận hành MediMind Clinical AI trên AWS (`5.1–5.5`, `5.7–5.8` hoàn thành; `5.6` hướng dẫn dọn dẹp 5 bước sẵn sàng chạy sau nghiệm thu) |
| Evaluation | [`content/6-Self-evaluation/`](content/6-Self-evaluation/) | Tự đánh giá 12 tiêu chí năng lực & kế hoạch cải thiện |
| Feedback | [`content/7-Feedback/`](content/7-Feedback/) | Phản hồi và góp ý chương trình FCAJ |

---

## 🛠️ 5. Workshop Thực hành — Triển khai MediMind Clinical AI trên AWS (`ap-southeast-1`)

- **Trang Workshop chi tiết trên Web:** https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop
- **Ứng dụng MediMind Clinical AI đang chạy Live HTTPS:** https://d2typ9pphzk4as.cloudfront.net
- **Video Demo End-to-End (YouTube):** https://www.youtube.com/watch?v=vF3kyvuShqo
- **Kho mã nguồn triển khai (`main`):** https://github.com/MediMind-Clinical-AI/chatbot_medical
- **Dự toán AWS Pricing Calculator (13 dịch vụ · `$228.76/tháng`):** [Mở Estimate](https://calculator.aws/#/estimate?id=ec26a26022ee93e0eb9785a0048f4dca71eb6fb3) · [Xem PDF gốc](static/docs/medimind-aws-pricing-calculator.pdf)

### Lộ trình thực hành theo từng bước (`5.1` → `5.8`)

| Chương | Các bước thực hiện | Trạng thái |
| :--- | :--- | :---: |
| [**5.1. Tổng quan & Kiến trúc**](content/5-Workshop/5.1-Workshop-overview/) | Bài toán lâm sàng, 5 phân hệ MediMind, kiến trúc AWS VPC 3 tầng (`10.0.0.0/16`) & dự toán chi phí (`~$16.86/tháng` demo · `$207.28/tháng` live 24/7 · `$228.76/tháng` Multi-AZ) | ✅ Hoàn thành |
| [**5.2. Các bước chuẩn bị**](content/5-Workshop/5.2-Prerequisite/) | Chọn Region `ap-southeast-1`, xác thực AWS CLI trên CloudShell & chuẩn bị nhánh `main` + khóa API | ✅ Hoàn thành |
| [**5.3. Hạ tầng AWS 3 Tầng**](content/5-Workshop/5.3-AWS-Infrastructure/) | 9 bước tuần tự: VPC & 6 Subnets → IGW/2 NAT GW/Route Tables → 3 SG lồng nhau → IAM Role → RDS PostgreSQL 16.16 → S3 Backup → 3 Secrets Manager → S3 Gateway Endpoint | ✅ Hoàn thành |
| [**5.4. Đóng gói & Triển khai**](content/5-Workshop/5.4-Deploy-MediMind/) | 9 bước tuần tự: ECR & CodeBuild (`333.87 MB`) → Private EC2 + EBS `20 GB` KMS → SSM & Auto-RAG → ALB/TG → AWS WAF (4 luật) → CloudFront HTTPS → Amazon EFS → Dual-AZ ASG (`2 Healthy`) | ✅ Hoàn thành |
| [**5.5. Vận hành & Kiểm thử Live**](content/5-Workshop/5.5-Operations/) | CloudWatch Logs & 5 Alarms + SNS, `$20` AWS Budgets, xác thực Live `/health`, WAF SQLi `403` & Clinical Triage Red Flag | ✅ Hoàn thành |
| [**5.6. Dọn dẹp tài nguyên**](content/5-Workshop/5.6-Cleanup/) | Hướng dẫn 5 bước AWS Console & CLI theo thứ tự phụ thuộc (CloudFront/WAF → ASG/ALB/EFS → RDS/NAT/EIP → S3/ECR/IAM/VPC) & checklist `$0.00/ngày` sẵn sàng chạy sau bảo vệ | ⏳ Sẵn sàng chạy *(sau bảo vệ)* |
| [**5.7. Minh chứng Demo Live**](content/5-Workshop/5.7-Live-Demo/) | Tổng hợp link Live HTTPS, video YouTube end-to-end, source repository & ảnh chụp vận hành thực tế | ✅ Hoàn thành |
| [**5.8. Hướng phát triển tương lai**](content/5-Workshop/5.8-Future-Enhancements/) | Định hướng sau thực tập: mở rộng tính năng người dùng, Hybrid OCR giảm latency & nâng cấp hạ tầng AWS (ECS Fargate, SQS, Route 53 + ACM, RDS Multi-AZ) | 📋 Định hướng |

---

### 5.1. Tổng quan Kiến trúc AWS 3 Tầng (`ap-southeast-1`)

Toàn bộ hệ thống cô lập theo 3 tầng mạng (`Public` → `Private App` → `Private DB`), bảo vệ lớp biên bằng **AWS WAF** và phân phối HTTPS qua **Amazon CloudFront**:

![Hình 00 — Kiến trúc AWS VPC 3 tầng MediMind Clinical AI](static/images/5-Workshop/5.1-Workshop-overview/medimind-aws-architecture.png)

### 5.2. Chuẩn bị Region & Xác thực CloudShell

1. **Bước 5.2.1:** Chọn khu vực **Asia Pacific (Singapore) `ap-southeast-1`** trên AWS Console.
2. **Bước 5.2.2:** Mở **AWS CloudShell** chạy `aws sts get-caller-identity` xác nhận tài khoản & Region.

| Bước 5.2.1 — Chọn Region `ap-southeast-1` | Bước 5.2.2 — Xác thực AWS CLI trên CloudShell |
| :---: | :---: |
| ![Chọn Region ap-southeast-1](static/images/5-Workshop/5.2-Prerequisite/01-region.png) | ![AWS CLI Identity](static/images/5-Workshop/5.2-Prerequisite/02-aws-identity.png) |

### 5.3. Khởi tạo Hạ tầng AWS 3 Tầng

1. **Bước 5.3.1 – 5.3.2:** Khởi tạo `medimind-vpc` (`10.0.0.0/16`), **6 Subnets** (`Public`, `Private App`, `Private DB` qua `1a`/`1b`), `medimind-igw`, **2 NAT Gateways** và **3 Route Tables**.
2. **Bước 5.3.3:** Tạo **3 Security Groups lồng nhau** (`sg-medimind-alb` → `sg-medimind-ec2 :8000` không mở SSH 22 → `sg-medimind-rds :5432`).
3. **Bước 5.3.4:** Tạo **IAM Role `medimind-ec2-role`** theo nguyên tắc đặc quyền tối thiểu (`SSM`, `ECR ReadOnly`, inline `MediMindRuntimeAccess`).
4. **Bước 5.3.5:** Khởi tạo **Amazon RDS PostgreSQL 16.16** (`medimind-pg-db`, `db.t4g.micro`, `20 GiB gp3` mã hóa KMS, `Public access: No`).
5. **Bước 5.3.6:** Tạo **Amazon S3 Backup Bucket** bật Block Public Access, Versioning & Lifecycle (`30d Standard-IA` → `90d Glacier`).
6. **Bước 5.3.7:** Khởi tạo **3 nhóm AWS Secrets Manager** (`medimind/app-db`, `medimind/auth-otp`, `medimind/ai-providers`).
7. **Bước 5.3.8:** Tạo **S3 Gateway VPC Endpoint** để lưu lượng sao lưu nội bộ đi trực tiếp qua AWS backbone với chi phí `$0`.

| Bước 5.3.1–5.3.2 — VPC Resource Map (6 Subnets, 3 RT) | Bước 5.3.3 — 3 Security Groups lồng nhau |
| :---: | :---: |
| ![VPC Resource Map](static/images/5-Workshop/5.3-AWS-Infrastructure/03-vpc-resource-map.png) | ![3 Security Groups](static/images/5-Workshop/5.3-AWS-Infrastructure/04-security-groups.png) |

| Bước 5.3.3 — Inbound `sg-medimind-ec2` (chỉ `:8000` từ ALB) | Bước 5.3.4 — IAM Role `medimind-ec2-role` |
| :---: | :---: |
| ![Inbound EC2 SG](static/images/5-Workshop/5.3-AWS-Infrastructure/04b-sg-ec2-inbound.png) | ![IAM Role](static/images/5-Workshop/5.3-AWS-Infrastructure/05-iam-role.png) |

| Bước 5.3.5 — Amazon RDS PostgreSQL 16.16 (`Available`) | Bước 5.3.6 — S3 Backup Bucket & Lifecycle |
| :---: | :---: |
| ![RDS Available](static/images/5-Workshop/5.3-AWS-Infrastructure/06-rds-available.png) | ![S3 Backup](static/images/5-Workshop/5.3-AWS-Infrastructure/07-s3-backup.png) |

| Bước 5.3.7 — 3 nhóm AWS Secrets Manager | Bước 5.3.8 — S3 Gateway Endpoint (`$0`) |
| :---: | :---: |
| ![Secrets Manager](static/images/5-Workshop/5.3-AWS-Infrastructure/08-secrets-manager.png) | ![S3 VPC Endpoint](static/images/5-Workshop/5.3-AWS-Infrastructure/15-s3-vpce.png) |

### 5.4. Đóng gói Container, EFS & Dual-AZ Auto Scaling

1. **Bước 5.4.1:** Tạo kho **Amazon ECR** `medimind-clinical-ai` & chạy **AWS CodeBuild** build từ nhánh `main` cho image `v1.0.0` (`333.87 MB`).
2. **Bước 5.4.2:** Khởi tạo **Private EC2** (`medimind-app-server`, `t3.small`, không Public IP) + ổ **EBS `20 GB gp3`** mã hóa KMS.
3. **Bước 5.4.3:** Kết nối **SSM Session Manager**, gắn EBS vào `/mnt/medimind-data`, nạp 3 Secrets vào `/etc/medimind.env` (`chmod 600`) và chạy Docker container tự nạp 364 tài liệu RAG (`/health` ok, `/ready` ready).
4. **Bước 5.4.4:** Tạo **Target Group `medimind-tg`** & **ALB `medimind-alb`** (`Active` trên 2 AZ).
5. **Bước 5.4.5:** Tạo **AWS WAF `medimind-edge-waf`** (`us-east-1`, 4 luật bảo vệ, loại trừ `SizeRestrictions_BODY` để tải ảnh OCR).
6. **Bước 5.4.6:** Khởi tạo **CloudFront `E3FNAGSNUILKRW`** cấp HTTPS live tại **https://d2typ9pphzk4as.cloudfront.net** và đồng bộ Google OAuth/CORS.
7. **Bước 5.4.7 – 5.4.9:** Gắn **Amazon EFS** dùng chung trên 2 AZ và mở rộng **Auto Scaling Group (`medimind-asg`)** với **2 node EC2 `Healthy`** qua 2 Availability Zones.

| Bước 5.4.1 — Amazon ECR `v1.0.0` (`333.87 MB`) | Bước 5.4.2 — Private EC2 `3/3 checks passed` |
| :---: | :---: |
| ![Amazon ECR](static/images/5-Workshop/5.4-Deploy-MediMind/09-ecr-scan.png) | ![EC2 Private Running](static/images/5-Workshop/5.4-Deploy-MediMind/10-ec2-ebs.png) |

| Bước 5.4.3 — SSM Session Manager & Auto-RAG `/ready` | Bước 5.4.4 — Target Group & ALB `Active` |
| :---: | :---: |
| ![SSM Health Ready](static/images/5-Workshop/5.4-Deploy-MediMind/11-ssm-health.png) | ![ALB TG Healthy](static/images/5-Workshop/5.4-Deploy-MediMind/12-alb-tg-healthy.png) |

| Bước 5.4.5 — AWS WAF `medimind-edge-waf` (4 luật) | Bước 5.4.6 — CloudFront `E3FNAGSNUILKRW` HTTPS Live |
| :---: | :---: |
| ![AWS WAF 4 Rules](static/images/5-Workshop/5.4-Deploy-MediMind/13-waf-rules.png) | ![CloudFront Deployed](static/images/5-Workshop/5.4-Deploy-MediMind/14-cloudfront-route53.png) |

### 5.5. Vận hành CloudWatch, Quản trị Chi phí & Kiểm thử Live

1. **Giám sát & Cảnh báo:** Thiết lập **CloudWatch Log Group**, **5 CloudWatch Alarms + SNS Email** và **AWS Budgets** ngưỡng `$20/tháng`.
2. **Độ sẵn sàng Multi-AZ:** Vận hành đồng thời **Amazon EFS**, **Auto Scaling Group (`medimind-asg`)**, **2 NAT Gateways** và xác nhận `2/2` EC2 `Healthy` trên ALB.
3. **Kiểm thử Live End-to-End:** Xác nhận `GET /health` qua CloudFront HTTPS, **AWS WAF chặn SQL Injection (`HTTP 403`)** và kiểm thử luồng **Clinical Triage Red Flag (115)**.

| CloudWatch Alarms + SNS | AWS Budgets (`$20/tháng`) |
| :---: | :---: |
| ![CloudWatch Alarms](static/images/5-Workshop/5.5-Operations/16-cw-alarms.png) | ![AWS Budgets](static/images/5-Workshop/5.5-Operations/17-budgets.png) |

| Amazon EFS Overview (Dual-AZ) | ALB Target Group (`2/2 Healthy`) |
| :---: | :---: |
| ![EFS Overview](static/images/5-Workshop/5.5-Operations/18c-efs-overview.png) | ![ALB 2 Healthy](static/images/5-Workshop/5.5-Operations/21-alb-2healthy.png) |

| Live `/health` qua CloudFront HTTPS | AWS WAF chặn SQLi (`403`) |
| :---: | :---: |
| ![Live Health CloudFront](static/images/5-Workshop/5.5-Operations/22-live-health-cloudfront.jpg) | ![WAF SQLi 403](static/images/5-Workshop/5.5-Operations/23a-waf-sqli-403.png) |

| Dual-AZ Auto Scaling Group (`medimind-asg`) | Live Clinical Triage (Red Flag 115) |
| :---: | :---: |
| ![ASG Console](static/images/5-Workshop/5.5-Operations/19-asg-console.png) | ![Live Clinical Triage Red Flag](static/images/5-Workshop/5.5-Operations/24-live-clinical-triage-redflag.jpg) |

> **Mục 5.6 (Dọn dẹp tài nguyên)** đã chuẩn bị sẵn runbook trong [`content/5-Workshop/5.6-Cleanup/`](content/5-Workshop/5.6-Cleanup/) và sẽ được thực thi sau khi hoàn tất buổi nghiệm thu & demo thực tế để đưa chi phí AWS về `$0`.

### 5.7. Minh chứng Sản phẩm Chạy Thực tế (Live Demo & Video)

Toàn bộ sản phẩm triển khai thực tế, video trình diễn end-to-end trên YouTube, mã nguồn dự án và bảng dự toán chi phí đều được công khai để kiểm chứng trực tiếp (chi tiết tại [`content/5-Workshop/5.7-Live-Demo/`](content/5-Workshop/5.7-Live-Demo/) hoặc [Web Chương 5.7](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop/5.7)):

| Hạng mục minh chứng | Đường dẫn truy cập trực tiếp |
| :--- | :--- |
| **Ứng dụng Live HTTPS (CloudFront + AWS WAF)** | https://d2typ9pphzk4as.cloudfront.net |
| **Video Demo Trực tiếp Toàn luồng (YouTube)** | [Xem Video Demo MediMind Clinical AI](https://www.youtube.com/watch?v=vF3kyvuShqo) |
| **Mã nguồn Triển khai (`main`)** | [github.com/MediMind-Clinical-AI/chatbot_medical](https://github.com/MediMind-Clinical-AI/chatbot_medical) |
| **Dự toán Chi phí AWS (13 dịch vụ · `$228.76/tháng`)** | [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=ec26a26022ee93e0eb9785a0048f4dca71eb6fb3) · [Official PDF](static/docs/medimind-aws-pricing-calculator.pdf) |

[![MediMind Clinical AI — Live Demo trên AWS Multi-AZ](https://img.youtube.com/vi/vF3kyvuShqo/hqdefault.jpg)](https://www.youtube.com/watch?v=vF3kyvuShqo)

- **Xác thực & Quản trị Hồ sơ:** Đăng nhập Google OAuth 2.0, đăng ký xác thực Email OTP 6 số, Onboarding hồ sơ sức khỏe lần đầu, đổi mật khẩu và kiểm chứng chặn sai mật khẩu.
- **Sàng lọc Lâm sàng & Hybrid RAG:** Khung chat nổi đồng bộ trực tiếp sang tab Trợ lý sức khỏe, từ chối câu hỏi ngoài phạm vi y tế và kích hoạt thẻ cảnh báo Cờ Đỏ khẩn cấp (*Double Guardrails*).
- **OCR Đối soát Đơn thuốc & Dinh dưỡng:** Tải ảnh đơn thuốc để Vision LLM bóc tách hoạt chất/liều dùng, tạo lịch nhắc uống thuốc; lập thực đơn dinh dưỡng theo Món lẻ / Combo mâm cơm kèm công thức nấu.
- **Cơ sở Y tế & Đặt lịch khám:** Tìm kiếm cơ sở y tế theo vị trí trên Google Maps, điền phiếu khai tiền khám, đặt lịch hẹn và nhận Email xác nhận tự động.
- **Đối chiếu Hạ tầng AWS Multi-AZ:** CloudFront HTTPS, AWS WAF chặn SQL Injection (`403 BLOCK`), VPC 3 tầng 6 Subnets, ALB `2/2 Healthy`, 2 Private EC2 ASG, EFS Dual-AZ, Private RDS PostgreSQL, Secrets Manager, CloudWatch Alarms và AWS Budgets.

### 5.8. Hướng phát triển tương lai (Future Enhancements)

Các định hướng cải tiến dự kiến sau kỳ thực tập (chi tiết tại [`content/5-Workshop/5.8-Future-Enhancements/`](content/5-Workshop/5.8-Future-Enhancements/) hoặc [Web Chương 5.8](https://lessangnguyen.github.io/fcj-workshop-Nguyen_Hoang_Khang/#/workshop/5.8)):

- **5.8.1. Mở rộng tính năng người dùng:** Hỗ trợ hồ sơ người thân trong cùng tài khoản, gửi thông báo nhắc uống thuốc tự động qua email/push, nhập triệu chứng bằng giọng nói tiếng Việt (*Speech-to-Text*) và biểu đồ chỉ số sức khỏe hằng ngày.
- **5.8.2. Cải thiện AI, Hybrid OCR & dữ liệu:** Xây dựng **Hybrid Model** kết hợp bộ đọc OCR nhẹ (tách vùng chữ/bảng nhanh) với Vision LLM (xử lý vùng mờ/viết tắt) để giảm độ trễ và tăng độ chính xác; kiểm tra trùng thuốc giữa nhiều đơn; mở rộng dữ liệu bệnh lý Việt Nam & cân nhắc **Amazon Bedrock**.
- **5.8.3. Nâng cấp hạ tầng AWS dài hạn:** Chuyển từ EC2 sang **Amazon ECS Fargate**, tách xử lý ảnh OCR nặng & email sang **Amazon SQS**, gắn tên miền riêng với **Route 53 + ACM** và bật **RDS Multi-AZ**.

---

## 🧪 6. Kiểm tra & Xem trước cục bộ (Local Verification)

```bash
# Kiểm tra cấu trúc repository, JSON frontmatter và toàn bộ link ảnh local
npm run check

# Xem trước giao diện báo cáo SPA trên localhost
npm run serve
```
