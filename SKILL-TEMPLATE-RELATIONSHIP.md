# 🔗 SKILL–TEMPLATE RELATIONSHIP MAP
*Phiên bản: 1.0 | Cập nhật: 06/2026*

> **Mục đích:** File này là bản đồ phân công trách nhiệm toàn hệ thống. Quy định rõ Skill nào điền Trường nào trong Template nào. Đảm bảo 100% trường dữ liệu đều có chủ nhân — không có trường nào bị bỏ trống vô chủ.

---

## SƠ ĐỒ LUỒNG DỮ LIỆU TỔNG QUAN

```
[Dữ liệu thô: Keyword, Audience, USP doanh nghiệp]
         │
         ▼
┌─────────────────────────────┐
│  FILE 1: MASTER KEYWORD      │  ← Trạm nhập liệu đầu vào
│  TRACKER                     │
└──────────────┬──────────────┘
               │ Mã ID + Priority
               ▼
┌─────────────────────────────┐
│  FILE 2: SITEMAP TRACKER     │  ← Trạm ánh xạ URL & Link Juice
└──────────────┬──────────────┘
               │ URLs Internal Link
               ▼
┌─────────────────────────────┐
│  FILE 3: CONTENT BRIEF       │  ← Trạm bản lệnh viết bài
└──────────────┬──────────────┘
               │ Brief đầy đủ
               ▼
    [AI Writer viết bài → QA → Publish]
```

---

## FILE 1 — MASTER KEYWORD TRACKER
**Trạm nhập liệu đầu vào. Mọi dữ liệu về Keyword, Audience, Intent đều xuất phát từ đây.**

| # | Tên Trường | Bắt buộc? | Ai điền | Cách điền | Nguồn lấy dữ liệu |
|---|-----------|:---------:|---------|-----------|-------------------|
| 1 | **Hành vi Micro*** | ✅ | Con người + `@SEO 7-Step Keyword Clustering` | Tra bảng 21 mã, gán đúng mã theo Intent từ khóa | [Micro-Behavior-Framework.md](./Micro-Behavior-Framework.md) |
| 2 | **Mã Bài viết (ID)*** | ✅ | Con người + `@seo-aeo-content-cluster` | Tổ hợp `[Mã HV]-P01` hoặc `[Mã HV]-S01` | Sinh từ cột 1 |
| 3 | **Từ khóa chính*** | ✅ | Con người (Ahrefs/Semrush) | Chọn từ Volume cao nhất trong cụm, chuẩn chính tả | Tool nghiên cứu từ khóa |
| 4 | **Loại từ khóa** | — | Con người | Phân loại: Chính / Phụ / Mở rộng / Local | Dựa vào Volume và tầm quan trọng |
| 5 | **Ai search? (Audience)** | ✅ | Con người (phỏng vấn, Social Listening) | Mô tả ngắn: giới tính, tuổi, tình trạng | Phỏng vấn doanh nghiệp · Group FB |
| 6 | **Nhu cầu thực sự** | ✅ | Con người → `@seo-content-researcher` | Ghi điều khách thực sự muốn giải quyết (không chỉ từ khóa) | CSKH · Sales · Social Listening |
| 7 | **Tổng Volume** | ✅ | Con người (tool) | Điền số volume/tháng từ Ahrefs/Semrush | Ahrefs · Semrush |
| 8 | **Vị trí Ánh xạ (Silo)** | ✅ | `@seo-aeo-content-cluster` | Gán vào: Trang chủ / Danh mục / Sản phẩm / Blog | Dựa trên Hành vi Micro và cấu trúc web |
| 9 | **Loại bài** | ✅ | `@seo-aeo-content-cluster` | Pillar hoặc Vệ tinh | Dựa trên mã ID (P01 = Pillar, S01 = Vệ tinh) |
| 10 | **Độ Ưu Tiên (Priority)** | ✅ | `@seo-aeo-content-cluster` | P1 (M4+M5) · P2 (M2+M3+M6) · P3 (M1+M7) | [Micro-Behavior-Framework.md](./Micro-Behavior-Framework.md) |
| 11 | **Trạng thái (Status)** | ✅ | Con người (cập nhật thủ công) | Todo → Briefed → Written → Published | Theo tiến độ thực tế |
| 12 | **Ngày Cập Nhật** | — | Con người | dd/mm/yyyy | Thủ công |

> **Trường chưa có chủ:** Không có. ✅ Tất cả 12 trường đã phân công.

---

## FILE 2 — SITEMAP ARCHITECTURE TRACKER
**Trạm kiểm soát URL và thiết lập luồng Link Juice cho toàn bộ website.**

| # | Tên Trường | Bắt buộc? | Ai điền | Cách điền | Nguồn lấy dữ liệu |
|---|-----------|:---------:|---------|-----------|-------------------|
| 1 | **Hành vi Micro*** | ✅ | *(Copy từ Master Tracker)* | Copy nguyên mã từ File 1 | Master Keyword Tracker · Cột 1 |
| 2 | **Mã Bài viết (ID)*** | ✅ | *(Copy từ Master Tracker)* | Copy nguyên ID từ File 1 | Master Keyword Tracker · Cột 2 |
| 3 | **Tiêu đề tạm (Title)** | ✅ | `@seo-aeo-content-cluster` | Tên bài viết làm việc nội bộ, chứa Primary Keyword | Master Tracker · Cột 3 |
| 4 | **Loại bài** | ✅ | *(Copy từ Master Tracker)* | Copy từ File 1 Cột 9 | Master Keyword Tracker · Cột 9 |
| 5 | **URL Chính Nó (Self URL)*** | ✅ | Con người (SEO Manager) | Đường dẫn URL thực tế theo cấu trúc Silo | Cấu trúc website thực tế |
| 6 | **Anchor Text Link 1** | ✅ | `@seo-aeo-content-cluster` + `@seo-aeo-internal-linking` | Từ khóa tự nhiên dẫn về Pillar của cụm | Từ khóa chính của Pillar cùng nhóm |
| 7 | **URL Trỏ đi 1** | ✅ | `@seo-aeo-internal-linking` | URL của Pillar cùng nhóm Hành vi Micro | Cột 5 của dòng Pillar tương ứng |
| 8 | **Anchor Text Link 2** | ✅ | `@seo-aeo-content-cluster` + `@seo-aeo-internal-linking` | Từ khóa tự nhiên dẫn sang bài vệ tinh liên quan | Từ khóa chính của bài vệ tinh cùng cụm |
| 9 | **URL Trỏ đi 2** | ✅ | `@seo-aeo-internal-linking` | URL của bài vệ tinh liên quan trong cùng Cluster | Cột 5 của bài vệ tinh cùng cụm |
| 10 | **Anchor Text Link 3** | ✅ | `@seo-aeo-content-cluster` + `@seo-aeo-internal-linking` | Từ khóa CTA — dẫn về trang chốt sales | Từ khóa thương mại của trang sản phẩm |
| 11 | **URL Trỏ đi 3 (Revenue)** | ✅ | Con người (SEO Manager) | URL trang Sản phẩm / Dịch vụ chốt đơn | Trang Product/Service thực tế trên web |

> **Trường chưa có chủ:** Không có. ✅ Tất cả 11 trường đã phân công.

---

## FILE 3 — CONTENT PRODUCTION BRIEF
**Trạm bản lệnh. AI Writer bắt buộc đọc file này trước khi viết bất kỳ từ nào.**

| # | Tên Trường | Bắt buộc? | Ai điền | Cách điền | Nguồn lấy dữ liệu |
|---|-----------|:---------:|---------|-----------|-------------------|
| 1 | **Hành vi Micro mục tiêu*** | ✅ | *(Copy từ Master Tracker)* | Copy nguyên mã từ File 1 | Master Tracker · Cột 1 |
| 2 | **Mã Bài viết (ID)*** | ✅ | *(Copy từ Master Tracker)* | Copy nguyên ID từ File 1 | Master Tracker · Cột 2 |
| 3 | **Tiêu đề & Mô tả (Title & Meta)** | ✅ | `@seo-aeo-content-cluster` → `@seo-aeo-meta-description-generator` | Title ≤60 ký tự + Meta ≤160 ký tự. Chứa Primary Keyword + CTA | Master Tracker · Cột 3 |
| 4 | **Cấu trúc Heading (H1, H2, H3)** | ✅ | `@seo-aeo-content-cluster` | Suy luận từ đối thủ on-top + Intent Hành vi Micro | Sitemap Tracker · Cột 3 |
| 5 | **Nội dung AEO (Câu hỏi & Định dạng)** | ✅ | `@seo-aeo-content-cluster` | 5–10 câu hỏi AEO thực tế + chỉ định định dạng trả lời (Bảng/List/Định nghĩa/Số liệu) | Content Gap Analysis từ `@seo-aeo-content-cluster` |
| 6 | **Nguồn tham khảo (Links)** | ✅ | `@seo-content-researcher` | Danh sách URL nguồn uy tín (báo cáo, tổ chức chuyên ngành, nghiên cứu). AI Writer tự vào đọc | Tìm kiếm online thực tế |
| 7 | **Schema (Cấu trúc dữ liệu)** | ✅ | `@seo-aeo-content-cluster` → `@seo-aeo-schema-generator` | Chỉ định: Article / Product / FAQ / HowTo / LocalBusiness | [Luật SEO/AEO/GEO On-page](./Luat-SEO-AEO-GEO-Onpage.md) |
| 8 | **URLs Internal Link** | ✅ | *(Trích xuất từ Sitemap Tracker)* | Copy 3 URL từ Sitemap Tracker: Self URL + URL trỏ đi 1 + URL trỏ đi 3 | Sitemap Tracker · Cột 5, 7, 11 |
| 9 | **Bản thảo (Google Docs URL)** | — | `@seo-aeo-blog-writer` hoặc `@seo-aeo-landing-page-writer` | Điền link Docs sau khi viết xong | Output của AI Writer |
| 10 | **Ngày Cập Nhật** | — | Con người | dd/mm/yyyy | Thủ công |

> **Trường chưa có chủ:** Không có. ✅ Tất cả 10 trường đã phân công.

---

## BẢNG PHÂN CÔNG SKILL TỔNG HỢP

| Skill | Trường phụ trách trong File 1 | Trường phụ trách trong File 2 | Trường phụ trách trong File 3 |
|-------|------------------------------|------------------------------|-------------------------------|
| **Con người** | 3 (Từ khóa), 4 (Loại), 5 (Audience), 6 (Nhu cầu), 7 (Volume), 11 (Status), 12 (Ngày) | 5 (Self URL), 11 (URL Revenue) | 10 (Ngày) |
| **`@SEO 7-Step Keyword Clustering`** | 1 (Hành vi Micro) | — | — |
| **`@seo-aeo-content-cluster`** | 2 (ID), 8 (Silo), 9 (Loại bài), 10 (Priority) | 3 (Title tạm), 6, 8 (Anchor Text) | 3 (Title/Meta), 4 (H1-H3), 5 (AEO), 7 (Schema) |
| **`@seo-aeo-meta-description-generator`** | — | — | 3 (Meta Description — hoàn thiện) |
| **`@seo-aeo-internal-linking`** | — | 6, 7, 8, 9, 10, 11 (Anchor Text + URL) | — |
| **`@seo-content-researcher`** | 6 (Nhu cầu thực sự — hỗ trợ) | — | 6 (Nguồn Links) |
| **`@seo-aeo-schema-generator`** | — | — | 7 (Schema — generate code) |
| **`@seo-aeo-blog-writer`** | 11 (Status cập nhật) | — | 9 (Bản thảo Docs) |
| **`@seo-aeo-landing-page-writer`** | 11 (Status cập nhật) | — | 9 (Bản thảo Docs) |
| **`@seo-aeo-content-quality-auditor`** | 11 (Status → Published nếu đạt) | — | — |
| **`@clarvia-aeo-check`** | — | — | 5 (Validate AEO format) |
| ***(Copy từ file trước)*** | — | 1, 2, 4 (Copy từ File 1) | 1, 2, 8 (Copy từ File 1 & 2) |

---

## LUẬT KHÔNG ĐƯỢC VI PHẠM

> [!IMPORTANT]
> **Luật 1 — Không viết bài khi Brief chưa đủ cột 1→8.**
> AI Writer (`@seo-aeo-blog-writer` / `@seo-aeo-landing-page-writer`) bị cấm khởi chạy nếu bất kỳ cột nào từ 1 đến 8 còn trống.

> [!IMPORTANT]
> **Luật 2 — Không tự bịa Fact.**
> AI Writer bắt buộc phải vào URL nguồn ở Cột 6 để đọc và rút Fact thực. Tuyệt đối cấm tự sinh số liệu.

> [!IMPORTANT]
> **Luật 3 — Trường `*` là Foreign Key — không được thay đổi.**
> Các trường đánh dấu `*` (Hành vi Micro, Mã ID, Từ khóa chính, Self URL) là khóa liên kết giữa 3 file. Thay đổi bất kỳ trường nào sẽ làm đứt gãy toàn bộ luồng dữ liệu.

> [!CAUTION]
> **Luật 4 — QA tối thiểu 80 điểm mới được Publish.**
> `@seo-aeo-content-quality-auditor` phải chạy và xác nhận đạt ≥ 80 điểm. Nếu không đạt, trả về cho Writer chỉnh sửa, không được publish bỏ qua bước này.

---

## QUICK CHECKLIST TRƯỚC KHI VIẾT BÀI

Dùng checklist này để xác nhận Brief đã đủ nguyên liệu:

**File 1 — Master Tracker:**
- [ ] Hành vi Micro* đã gán mã
- [ ] Mã ID* đã sinh (P01/S01)
- [ ] Từ khóa chính* đã chuẩn
- [ ] Audience đã mô tả
- [ ] Nhu cầu thực sự đã ghi
- [ ] Volume đã có số liệu
- [ ] Priority đã xác định (P1/P2/P3)

**File 2 — Sitemap Tracker:**
- [ ] Self URL* đã có đường dẫn thực
- [ ] 3 cặp Anchor Text + URL đã điền đủ
- [ ] URL Revenue (Cột 11) trỏ về trang chốt sales

**File 3 — Content Brief:**
- [ ] Title ≤60 ký tự + Meta ≤160 ký tự
- [ ] Dàn ý H1→H2→H3 đã có
- [ ] 5+ câu hỏi AEO + định dạng trả lời
- [ ] URL nguồn (Links) ≥ 2 link thực
- [ ] Schema đã chỉ định
- [ ] 3 URL Internal Link đã kéo từ Sitemap
- [ ] **→ Đủ hết? AI Writer được phép BẮT ĐẦU VIẾT!** ✅
