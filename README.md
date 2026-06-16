# @ SEO AEO GEO — AI-Powered Content System

> **Hệ thống sản xuất nội dung SEO/AEO/GEO hoàn toàn tự động**, vận hành bởi AI Agent (Claude/ChatGPT/Gemini) và n8n. Input: file từ khóa thô. Output: bài viết chuẩn E-E-A-T, sẵn sàng publish.

---

## 📁 CẤU TRÚC THỆ THỐNG

```
@ SEO AEO GEO/
│
├── README.md                          ← File này — SOP vận hành toàn hệ thống
├── SKILL-TEMPLATE-RELATIONSHIP.md    ← Bản đồ phân công: Skill → Cột trong Template
├── SEO-Content-Pipeline-Template.xlsx ← File Excel 4 tab: Tracker + Sitemap + Brief + n8n
│
├── LIBRARY/                           ← Thư viện dữ liệu & quy chuẩn
│   ├── Master-Content-Tracker-Template.md
│   ├── Sitemap-Architecture-Template.md
│   ├── Content-Production-Brief-Template.md
│   ├── Luat-SEO-AEO-GEO-Onpage.md
│   ├── Micro-Behavior-Framework.md
│   └── Quy-Trinh-SEO-So-Do.md        ← Sơ đồ n8n automation
│
└── skills/                            ← 13 AI Skills
    ├── seo-keyword-cleaner/           ← Bước 0: Làm sạch từ khóa thô
    ├── seo-keyword-clustering/        ← Bước 1: Phân nhóm theo Hành vi Micro
    ├── seo-aeo-content-cluster/       ← Bước 2A/2B/2C + 3B: Cluster & Outline
    ├── seo-aeo-internal-linking/      ← Bước 2B: URL Map
    ├── seo-aeo-keyword-research/      ← Bước 3A: AEO PAA Generator
    ├── seo-content-researcher/        ← Bước 3A: Tìm nguồn URL thực
    ├── seo-aeo-meta-description-generator/
    ├── seo-aeo-blog-writer/           ← Bước 3C: Viết Blog/Pillar
    ├── seo-aeo-landing-page-writer/   ← Bước 3C: Viết Landing Page
    ├── seo-aeo-schema-generator/      ← Bước 3D: Sinh Schema JSON-LD
    ├── seo-aeo-content-quality-auditor/ ← Bước 3D: QA Gate (≥80 điểm)
    ├── clarvia-aeo-check/             ← Bước 2C + 3D: AEO Gap Checker
    └── seo-geo/                       ← Bước 4: GEO Audit sau Publish
```

---

## I. TRIẾT LÝ & NIỀM TIN

- **Cốt lõi:** Công nghệ thay đổi theo hành vi con người. Google thay đổi thuật toán theo hành vi con người. Do đó, **tập trung vào hành vi, kỹ thuật đi sau.**
- **Kiến thức ngành:** Khách hàng là người hiểu rõ nhất ngành của họ --> Tận dụng triệt để kiến thức này.
- **Dữ liệu hành vi & nhu cầu:** Nằm ở từ khóa (search volume/intent), website đồng ngành (competitors), group Facebook (cộng đồng), bộ phận Sales & CSKH.
- **Giá trị cung cấp:** Chúng ta bán Mindset (Tư duy), Skillset (Kỹ năng) và Toolset (Công cụ/AI). Chúng ta không bán kiến thức ngành. Điều làm nên chiến dịch khác biệt chính là "Kiến thức ngành thực chiến" do chính khách hàng cung cấp kết hợp với AI. **Nếu đối thủ cũng có công nghệ này, điều gì khiến doanh nghiệp bạn chiến thắng?** -> Câu trả lời chính là độ sâu của kiến thức ngành và sự thấu hiểu hành vi khách hàng.
- **Chiến lược sinh tồn Kỷ nguyên Zero-Click (Hybrid Strategy):** Chấp nhận sự sụt giảm Traffic ở các tầng phễu trên. Làm GEO ở bề mặt (dọn cỗ thông tin cơ bản cho AI) để AI liên tục nhắc tên thương hiệu (Share of Voice). Khóa chặt giá trị cốt lõi, kiến thức chuyên sâu ở tầng sâu (buộc khách hàng phải truy cập web/để lại thông tin) nhằm bảo vệ tài sản dữ liệu khỏi Big Tech.

---

## II. HỆ THỐNG CƠ SỞ DỮ LIỆU & THƯ VIỆN (DATA ARCHITECTURE)

*Hệ thống được vận hành tự động thông qua một kiến trúc dữ liệu quan hệ chặt chẽ. AI và con người sẽ giao tiếp, nhận lệnh và trả kết quả thông qua 5 File lõi này:*

1. **[Master Keyword Tracker](./LIBRARY/Master-Content-Tracker-Template.md):** Trạm thu thập đầu vào (Chứa Keyword, Intent, Volume, Ánh xạ và Độ ưu tiên). Quyết định tạo ra các ID Bài viết.
2. **[Sitemap Architecture Tracker](./LIBRARY/Sitemap-Architecture-Template.md):** Trạm quản lý cấu trúc URL trên Web (Home, Category, Product, Pillar). Đóng vai trò là "Kho link" để cấp URL cho Internal Link.
3. **[Content Production Brief](./LIBRARY/Content-Production-Brief-Template.md):** Bản lệnh sinh tử chứa Dàn ý, Meta, Quy định định dạng và URL tham khảo (tự động móc từ Sitemap sang) để AI Writer thực thi.
4. **[Luật SEO/AEO/GEO On-page](./LIBRARY/Luat-SEO-AEO-GEO-Onpage.md):** "Bộ luật hình sự" độc lập quy định các tiêu chuẩn kỹ thuật gắt gao (BLUF, E-E-A-T, Schema) buộc 100% bài viết phải tuân thủ trước khi xuất bản.
5. **[Khung Hành vi Micro (M1.1–M7.3)](./LIBRARY/Micro-Behavior-Framework.md):** Bảng chuẩn hóa 21 mã Hành vi Micro — "ngôn ngữ chung" để con người và AI định tuyến từ khóa vào đúng Cluster. Bắt buộc tham chiếu khi gán mã vào Master Tracker.

---

## III. QUY TRÌNH THỰC HIỆN CHI TIẾT (CHUẨN HÓA 3 BƯỚC)

Toàn bộ quy trình xoay quanh việc phân rã Customer Journey thành các **Hành vi Micro (M1.1 → M7.3)**. Mỗi Hành vi Micro cấu thành 1 Cụm chủ đề (Cluster) độc lập.

Xem sơ đồ n8n automation đầy đủ: [Quy-Trinh-SEO-So-Do.md](./LIBRARY/Quy-Trinh-SEO-So-Do.md)

---

### BƯỚC 0 — Làm sạch Từ khóa thô
*Tiền xử lý bắt buộc trước khi phân tích. Đảm bảo dữ liệu đầu vào không bị nhiễu.*

| Mục | Nội dung |
|-----|---------|
| **Input** | Danh sách từ khóa thô export từ Ahrefs/Semrush (CSV/text) · Tên ngành · Tên thương hiệu · Danh sách địa danh cần đánh dấu Local |
| **Nhiệm vụ** | Xóa từ trùng lặp exact & near-duplicate · Phục hồi dấu tiếng Việt (`giam can` → `giảm cân`) · Sửa lỗi chính tả chuyên ngành · Gán nhãn phân loại: `[GEN]` `[BRAND]` `[LOCAL]` `[TXN]` `[LONGTAIL]` `[COMP]` · Chuẩn hóa Volume · Xuất báo cáo làm sạch |
| **Output** | Bảng từ khóa sạch (có nhãn, đúng dấu, không trùng) + Báo cáo làm sạch → **input trực tiếp cho Bước 1** |
| **Skill liên quan** | [`@seo-keyword-cleaner`](./skills/seo-keyword-cleaner/SKILL.md) |
| **Thư viện liên quan** | [Master Keyword Tracker](./LIBRARY/Master-Content-Tracker-Template.md) |

---

### BƯỚC 1 — Phân loại & Định danh Từ khóa
*Phân nhóm từ khóa đã làm sạch theo Hành vi Micro và gán vào Master Tracker.*

| Mục | Nội dung |
|-----|---------|
| **Input** | Bảng từ khóa sạch từ Bước 0 (có nhãn `[GEN]` `[TXN]` `[LOCAL]`...) · Phỏng vấn doanh nghiệp lấy USP · Social Listening cào câu hỏi thực tế |
| **Nhiệm vụ** | Gán mỗi từ khóa vào đúng mã Hành vi Micro (M1.1–M7.3) · Nhãn `[TXN]` → ưu tiên M4/M5 · Nhãn `[LOCAL]` → tạo cluster địa phương riêng · Nhãn `[BRAND]` → cluster Thương hiệu riêng · Điền đủ 5 trường: Hành vi Micro · Ngành · Từ khóa · Ai search · Nhu cầu thực sự · Volume |
| **Output** | Bảng **Master Keyword Tracker** đã đủ dữ liệu — sẵn sàng cho Bước 2 |
| **Skill liên quan** | [`@seo-keyword-clustering`](./skills/seo-keyword-clustering/SKILL.md) |
| **Thư viện liên quan** | [Khung Hành vi Micro (M1.1–M7.3)](./LIBRARY/Micro-Behavior-Framework.md) · [Master Keyword Tracker](./LIBRARY/Master-Content-Tracker-Template.md) |

---

### BƯỚC 2 — Gom nhóm, Định danh & Cấu trúc Cluster
*Xử lý dữ liệu từ khóa, sinh Mã ID bài viết và vẽ bản đồ Internal Link.*

**2A · Gom nhóm & Sinh Mã ID**

| Mục | Nội dung |
|-----|---------|
| **Input** | Bảng Master Keyword Tracker đã hoàn chỉnh ở Bước 1 |
| **Nhiệm vụ** | Gom các từ khóa cùng mã Hành vi Micro vào 1 Cluster · Sinh Mã ID: `[Mã HV]-P01` (Pillar) và `[Mã HV]-S01` (Vệ tinh) · Gán Priority theo quy tắc Revenue-First: **P1 = M4.x & M5.x** (chốt sales) · P2 = M2.x, M3.x, M6.x · P3 = M1.x, M7.x |
| **Output** | Danh sách Mã ID bài viết đã phân Priority, sẵn sàng nạp vào Sitemap |
| **Skill liên quan** | [`@seo-aeo-content-cluster`](./skills/seo-aeo-content-cluster/SKILL.md) |
| **Thư viện liên quan** | [Micro-Behavior-Framework.md](./LIBRARY/Micro-Behavior-Framework.md) · [Master Keyword Tracker](./LIBRARY/Master-Content-Tracker-Template.md) |

**2B · Ánh xạ URL & Internal Link Map**

| Mục | Nội dung |
|-----|---------|
| **Input** | Danh sách Mã ID bài viết từ 2A |
| **Nhiệm vụ** | Gán URL thực tế cho từng ID (Trang chủ / Danh mục / Sản phẩm / Blog) · Vẽ luồng Link Juice: 100% Vệ tinh → Pillar · Pillar → Trang Sản phẩm/Dịch vụ (Revenue) · Xác định Anchor Text cho từng link |
| **Output** | Bảng **Sitemap Architecture Tracker** hoàn chỉnh: URL + 3 Internal Link đã định tuyến cho mỗi bài |
| **Skill liên quan** | [`@seo-aeo-content-cluster`](./skills/seo-aeo-content-cluster/SKILL.md) · [`@seo-aeo-internal-linking`](./skills/seo-aeo-internal-linking/SKILL.md) |
| **Thư viện liên quan** | [Sitemap Architecture Tracker](./LIBRARY/Sitemap-Architecture-Template.md) |

**2C · Content Gap Analysis (AEO/GEO)**

| Mục | Nội dung |
|-----|---------|
| **Input** | Danh sách Cluster đã có + cấu trúc bài đối thủ |
| **Nhiệm vụ** | Quét câu hỏi AEO/GEO mà đối thủ bỏ sót · Ưu tiên các mã hành vi ngách (M1.1, M2.2, M6.3) · Đề xuất thêm bài Vệ tinh bổ trợ nếu phát hiện Gap |
| **Output** | Danh sách lỗ hổng AEO → bổ sung thêm ID Vệ tinh vào Sitemap Tracker |
| **Skill liên quan** | [`@seo-aeo-content-cluster`](./skills/seo-aeo-content-cluster/SKILL.md) · [`@clarvia-aeo-check`](./skills/clarvia-aeo-check/SKILL.md) |
| **Thư viện liên quan** | [Micro-Behavior-Framework.md](./LIBRARY/Micro-Behavior-Framework.md) |

---

### BƯỚC 3 — Lên Plan Nội dung & AI Viết bài
*Biến dữ liệu thành bài viết thực chiến, chuẩn kỹ thuật, đúng người.*

**3A · Nghiên cứu & Tìm nguồn — Chạy song song 3 nhánh**

| Mục | Nội dung |
|-----|---------|
| **Input** | Mã ID bài viết · Từ khóa chính · Mã Hành vi Micro · Ai search · Nhu cầu thực sự (lấy từ Master Tracker) |
| **Nhánh 1** | [`@seo-aeo-content-cluster`](./skills/seo-aeo-content-cluster/SKILL.md) — SERP Research (WebSearch + WebFetch Top 10) → H1/H2/H3 · AEO Outline · Schema → Cột 5, 6, 7, 10 Brief |
| **Nhánh 2** | [`@seo-aeo-keyword-research`](./skills/seo-aeo-keyword-research/SKILL.md) — Sinh câu hỏi AEO PAA & Voice Search → Cột 8 Brief |
| **Nhánh 3** | [`@seo-content-researcher`](./skills/seo-content-researcher/SKILL.md) — Tìm URL nguồn uy tín thực → Cột 9 Brief |
| **Output** | Content Production Brief đủ Cột 5–11 |
| **Thư viện liên quan** | [Master Keyword Tracker](./LIBRARY/Master-Content-Tracker-Template.md) · [Content Production Brief](./LIBRARY/Content-Production-Brief-Template.md) |

**3B · Lên Outline & AEO (Content Cluster)**

| Mục | Nội dung |
|-----|---------|
| **Input** | Mã ID bài viết · URL Internal Link từ Sitemap Tracker · URL nguồn từ 3A |
| **Nhiệm vụ** | Suy luận cấu trúc Heading H1–H3 từ SERP Top 10 · Sinh danh sách câu hỏi AEO + chỉ định định dạng trả lời (Bảng / List / Định nghĩa / Số liệu) · Chỉ định Schema · Gợi ý Title & Meta |
| **Output** | **Content Production Brief** hoàn chỉnh: Cột 5 (Title/Meta) · Cột 6 (H1-H3) · Cột 7 (AEO Outline) · Cột 10 (Schema) · Cột 11 (Internal Link) |
| **Skill liên quan** | [`@seo-aeo-content-cluster`](./skills/seo-aeo-content-cluster/SKILL.md) · [`@seo-aeo-meta-description-generator`](./skills/seo-aeo-meta-description-generator/SKILL.md) |
| **Thư viện liên quan** | [Content Production Brief](./LIBRARY/Content-Production-Brief-Template.md) · [Luật SEO/AEO/GEO On-page](./LIBRARY/Luat-SEO-AEO-GEO-Onpage.md) |

**3C · AI Viết bài (Content Writing)**

| Mục | Nội dung |
|-----|---------|
| **Input** | Toàn bộ **Content Production Brief** đã điền đủ từ 3A và 3B |
| **Nhiệm vụ** | Đọc Dàn ý H1-H3 làm sườn · Dùng AEO PAA (Cột 8) viết FAQ section cuối bài · Tự truy cập URL nguồn (Cột 9) để rút Fact thực, không tự bịa · Nhúng E-E-A-T (số liệu, case study) vào từng section · Gài Internal Link đúng ngữ cảnh |
| **Output** | Bản thảo nội dung hoàn chỉnh → link Google Docs điền vào Cột 12 của Brief |
| **Skill liên quan** | [`@seo-aeo-blog-writer`](./skills/seo-aeo-blog-writer/SKILL.md) (Blog/Pillar) · [`@seo-aeo-landing-page-writer`](./skills/seo-aeo-landing-page-writer/SKILL.md) (Product/Landing) |
| **Thư viện liên quan** | [Content Production Brief](./LIBRARY/Content-Production-Brief-Template.md) · [Luật SEO/AEO/GEO On-page](./LIBRARY/Luat-SEO-AEO-GEO-Onpage.md) |

**3D · Tối ưu Kỹ thuật & Audit Xuất bản**

| Mục | Nội dung |
|-----|---------|
| **Input** | Bản thảo nội dung từ 3C |
| **Nhiệm vụ** | Chấm điểm On-page theo Luật SEO/AEO/GEO · Sinh Schema JSON-LD phù hợp · Kiểm tra đủ Meta Title, Description, ALT ảnh · Validate 3 Internal Link · Bài đạt **>= 80 điểm** mới cho phép Publish |
| **Output** | Bài viết đạt chuẩn QA → sẵn sàng lên Web |
| **Skill liên quan** | [`@seo-aeo-schema-generator`](./skills/seo-aeo-schema-generator/SKILL.md) · [`@seo-aeo-content-quality-auditor`](./skills/seo-aeo-content-quality-auditor/SKILL.md) · [`@seo-aeo-internal-linking`](./skills/seo-aeo-internal-linking/SKILL.md) · [`@clarvia-aeo-check`](./skills/clarvia-aeo-check/SKILL.md) |
| **Thư viện liên quan** | [Luật SEO/AEO/GEO On-page](./LIBRARY/Luat-SEO-AEO-GEO-Onpage.md) |

---

### BƯỚC 4 — GEO Audit (Tùy chọn · Sau Publish)
*Kiểm tra khả năng được trích dẫn bởi AI Engine (ChatGPT, Perplexity, Google AI Overviews) sau khi bài đã lên Web.*

| Mục | Nội dung |
|-----|---------|
| **Input** | URL bài viết đã published trên website |
| **Nhiệm vụ** | Chấm điểm GEO Readiness 0–100 · Kiểm tra AI crawler access (robots.txt: GPTBot, ClaudeBot, PerplexityBot) · Kiểm tra llms.txt · Phân tích Brand Mention trên Wikipedia/Reddit/YouTube · Kiểm tra passage-level citability (134–167 từ/block) · Đề xuất Top 5 thay đổi impact cao nhất |
| **Output** | Báo cáo `GEO-ANALYSIS.md`: điểm GEO theo từng platform + danh sách cải tiến ưu tiên |
| **Khi nào dùng** | Sau khi bài published ≥ 2 tuần · Khi muốn tăng Share of Voice trên AI Engine · Khi chiến lược Hybrid SEO/GEO được kích hoạt |
| **Skill liên quan** | [`@seo-geo`](./skills/seo-geo/SKILL.md) |
| **Thư viện liên quan** | [Luật SEO/AEO/GEO On-page](./LIBRARY/Luat-SEO-AEO-GEO-Onpage.md) |

---

## IV. TÀI LIỆU LIÊN QUAN

| Tài liệu | Mô tả |
|---------|-------|
| [SKILL-TEMPLATE-RELATIONSHIP.md](./SKILL-TEMPLATE-RELATIONSHIP.md) | Bản đồ chi tiết: Skill nào điền cột nào trong template nào |
| [Quy-Trinh-SEO-So-Do.md](./LIBRARY/Quy-Trinh-SEO-So-Do.md) | Sơ đồ n8n automation toàn bộ pipeline |
| [SEO-Content-Pipeline-Template.xlsx](./SEO-Content-Pipeline-Template.xlsx) | File Excel 4 tab: Master Tracker · Sitemap · Brief · n8n Pipeline |
