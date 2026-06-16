# 📝 3. CONTENT PRODUCTION BRIEF (Tài liệu Sản xuất Nội dung)
*Mục đích: Bản plan và mệnh lệnh đầy đủ nhất dành cho AI Writer (hoặc Người) để viết bài. File này chứa toàn bộ nguyên liệu Dàn ý, Yêu cầu kỹ thuật và URL liên kết.*

> **Logic:** Nhận "Mã ID Bài viết" từ File 1 để biết viết cho Hành vi Micro nào. Lấy URL đích từ File 2 (Sitemap) để biết nhúng Internal Link trỏ về đâu.

---

## CÁC TRƯỜNG DỮ LIỆU (COLUMNS) + SKILL PHỤ TRÁCH

| # | Tên Trường | Bắt buộc? | Skill điền | Mô tả |
|---|-----------|-----------|-----------|-------|
| 1 | **Hành vi Micro mục tiêu*** | ✅ | *(Copy từ Master Tracker)* | Mã Micro Behavior bài này phục vụ. VD: M4.2 |
| 2 | **Mã Bài viết (ID)*** | ✅ | *(Copy từ Master Tracker)* | Primary Key liên kết 3 file. VD: M4.2-P01 |
| 3 | **Ngành*** | ✅ | *(Copy từ Master Tracker)* | Ngành/Chuyên khoa của bài viết để dễ lọc theo nhóm. VD: Răng · Da · Tóc · Giảm cân |
| 4 | **Nguồn gốc bài viết** | ✅ | *(Con người xác nhận)* | Xuất xứ của chủ đề bài viết: `AI suy luận` (từ Content Gap Analysis) hoặc `Nghiên cứu từ khóa` (có Volume/Data thực) |
| 5 | **Tiêu đề & Mô tả (Title & Meta)** | ✅ | `@seo-aeo-content-cluster` → `@seo-aeo-meta-description-generator` | Title ≤60 ký tự + Meta ≤160 ký tự. Phải chứa Primary Keyword và CTA |
| 6 | **Cấu trúc Heading (H1, H2, H3)** | ✅ | `@seo-aeo-content-cluster` | Khung sườn bắt buộc. AI tự suy luận và tham khảo từ đối thủ on-top |
| 7 | **Nội dung AEO — Outline (Câu hỏi gắn Heading)** | ✅ | **`@seo-aeo-content-cluster`** | Câu hỏi AEO gắn trực tiếp vào H2/H3 trong dàn ý + chỉ định định dạng trả lời (Bảng / List / Định nghĩa / Số liệu). Xuất phát từ Content Gap Analysis |
| 8 | **AEO mở rộng — PAA & Voice Search** | ✅ | **`@seo-aeo-keyword-research`** | Câu hỏi AEO bổ sung từ góc độ từ khóa thực tế người search (People Also Ask, Voice Search, Semantic). Dùng làm FAQ cuối bài hoặc schema FAQPage. Input: Từ khóa chính + Ngành |
| 9 | **Nguồn tham khảo (Links)** | ✅ | **`@seo-content-researcher`** | Danh sách URL nguồn online đã tìm sẵn để AI Writer tự vào đọc và rút Fact/Số liệu. Bắt buộc phải là link thực, kiểm tra được |
| 10 | **Schema (Cấu trúc dữ liệu)** | ✅ | `@seo-aeo-content-cluster` → `@seo-aeo-schema-generator` | Chỉ định loại Schema: Article / Product / FAQ / HowTo |
| 11 | **URLs Internal Link** | ✅ | *(Trích xuất từ Sitemap Tracker)* | 3 URL: URL chính nó + 2 URL trỏ đi (lấy từ cột 5–10 của Sitemap Tracker) |
| 12 | **Bản thảo (Google Docs URL)** | — | `@seo-aeo-blog-writer` hoặc `@seo-aeo-landing-page-writer` | Link bản thảo sau khi AI Writer hoàn tất |
| 13 | **Ngày Cập Nhật** | — | *(Tự điền)* | dd/mm/yyyy |

> `*` = Trường bắt buộc / Foreign Key liên kết hệ thống

---

## THỨ TỰ ĐIỀN (WORKFLOW)

```
Con người điền trước:
  → Cột 1 (Hành vi Micro), cột 2 (Mã ID), cột 3 (Ngành), cột 4 (Nguồn gốc bài viết)

Bước 3A: @seo-aeo-content-cluster
  → Điền cột 5 (Title gợi ý), cột 6 (Dàn ý H1-H3), cột 7 (AEO Outline gắn Heading), cột 10 (Schema)

Bước 3A (song song): @seo-aeo-keyword-research
  → Sinh câu hỏi AEO từ góc độ từ khóa: PAA, Voice Search, Semantic questions
  → Điền cột 8 (AEO mở rộng — để dùng làm FAQ cuối bài và schema FAQPage)

Bước 3A (song song): @seo-content-researcher
  → Tìm kiếm online các nguồn uy tín (Báo cáo, Wikipedia, Trang chuyên ngành, Pubmed...)
  → Điền cột 9 (Danh sách URL nguồn để AI Writer tự vào đọc và rút Fact)

Bước 3A (tiếp): Kéo từ Sitemap Tracker
  → Điền cột 11 (URLs Internal Link)

Bước 3B: @seo-aeo-blog-writer / @seo-aeo-landing-page-writer
  → Đọc toàn bộ Brief, tự vào URL ở cột 9 để rút Fact, viết bài, điền cột 12 (Link bản thảo)

Bước 3C: @seo-aeo-schema-generator + @seo-aeo-content-quality-auditor
  → Validate Schema, chấm điểm QA >= 80 → Cho phép Publish
```

---

## ⚙️ CÁCH AI WRITER DÙNG FILE NÀY
Khi chạy lệnh sản xuất `M4.2-P01`:
1. Đọc **Cột 3 (Ngành)** + **Cột 4 (Nguồn gốc)** → hiểu context và mức độ tin cậy dữ liệu đầu vào.
2. Quét **Cột 6** → lấy **Dàn ý H1, H2, H3** làm sườn bài bắt buộc.
3. Quét **Cột 7** → lấy **câu hỏi AEO gắn Heading** để nhúng vào đúng H2/H3; tuân theo định dạng trả lời đã chỉ định (Bảng/List/Định nghĩa/Số liệu).
4. Quét **Cột 8** → lấy **câu hỏi AEO mở rộng (PAA)** để viết thành mục FAQ độc lập cuối bài. Mỗi câu trả lời ≤50 từ, self-contained.
5. Quét **Cột 9** → vào từng URL nguồn, đọc và **rút Fact/Số liệu thực** đắp vào từng H2 để tăng E-E-A-T. (Tuyệt đối không tự bịa Fact).
6. Quét **Cột 10** → chỉnh sửa mã **Schema JSON-LD** — đảm bảo có FAQPage schema từ nội dung Cột 8.
7. Quét **Cột 11** → gài **URL Internal Link** vào đúng đoạn văn bản có intent mua hàng cao nhất.
8. Xong xuôi, AI điền link kết quả vào **Cột 12**. Done!
