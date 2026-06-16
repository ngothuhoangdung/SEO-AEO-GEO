---
name: seo-aeo-content-cluster
description: "Builds a topical authority map with a pillar page, prioritised cluster articles, content types, internal link map, and content gap analysis. Activate when the user wants to build a content cluster, topic map, or content strategy."
risk: safe
source: community
date_added: "2026-04-01"
allowed-tools:
  - WebSearch
  - WebFetch
---

# SEO-AEO Content Cluster

## Overview

Maps out a complete topical authority structure around a pillar keyword. Produces a pillar page definition, 8–15 cluster articles sorted into Priority 1/2/3 tiers, a content type for each, an internal link map, and a content gap analysis identifying AEO opportunities competitors are missing.

Part of the [SEO-AEO Engine](https://github.com/mrprewsh/seo-aeo-engine).

## When to Use This Skill

- Use when building topical authority around a new subject
- Use when you need to know what to write next to support a pillar page
- Use when planning a content calendar for a niche
- Use when you want to identify AEO content gaps competitors are missing

## How It Works

### Step 1: Define the Pillar Page
Set the primary keyword, target audience, and word count target (2500–4000 words) for the pillar page that anchors the cluster.

### Step 2: Generate Cluster Articles
Produce 8–15 subtopics sorted into three priority tiers:
- **Priority 1** — High volume, clear intent. Write these first.
- **Priority 2** — Medium volume, long-tail focus. Write second.
- **Priority 3** — Low volume, high conversion intent. Write last.

Assign each article a unique keyword, content type, search intent, and link map.

### Step 3: Build Internal Link Map
Every cluster article must link back to the pillar page. No orphan articles. Show the full tree of relationships.

### Step 4: Run Content Gap Analysis
Identify angles that competitors likely miss — especially question-based AEO opportunities that AI engines commonly surface.

## Examples

### Example: Automated Budgeting Cluster
Pillar: The Complete Guide to Automated Budgeting
Priority 1:

How to Build a Budget That Actually Works | how-to guide
Best Budgeting Apps Compared | comparison
What Is Zero-Based Budgeting? | explainer ← AEO priority

Priority 2:
4. How to Automate Your Savings in 3 Steps | how-to guide
5. Budgeting for Millennials: What Nobody Tells You | opinion
Link Map:
Pillar ← Article 1, 2, 3, 4, 5
Article 1 ↔ Article 4
Article 2 → Article 3
AEO Priority:
★ Article 3 — "What Is" format has highest AI extraction probability
★ Article 2 — comparison table will be lifted for product queries

## Best Practices

- ✅ **Do:** Assign every cluster article a unique target keyword — no overlap
- ✅ **Do:** Include at least one FAQ page and one comparison article in every cluster
- ✅ **Do:** Flag the 2 highest AEO-opportunity articles for priority writing
- ❌ **Don't:** Let any article become an orphan — every article links to at least one other
- ❌ **Don't:** Target the same keyword on both the pillar and a cluster article

## Common Pitfalls

- **Problem:** Cluster articles all target similar keywords and cannibalise each other
  **Solution:** Run a uniqueness check — every article needs a distinct keyword with no semantic overlap.

- **Problem:** No AEO content in the cluster
  **Solution:** At least 2 articles must be structured as direct-answer pages (FAQ or "What Is" explainer).

## Related Skills

- `@seo-aeo-keyword-research` — provides the keyword foundation for the cluster
- `@seo-aeo-blog-writer` — writes the Priority 1 cluster articles
- `@seo-aeo-internal-linking` — builds the detailed link map from cluster output

## Additional Resources

- [SEO-AEO Engine Repository](https://github.com/mrprewsh/seo-aeo-engine)
- [Full Content Cluster SKILL.md](https://github.com/mrprewsh/seo-aeo-engine/blob/main/.agent/skills/content-cluster/SKILL.md)

## Limitations
- Use this skill only when the task clearly matches the scope described above.
- Do not treat the output as a substitute for environment-specific validation, testing, or expert review.
- Stop and ask for clarification if required inputs, permissions, safety boundaries, or success criteria are missing.

---

## QUY TRÌNH NGHIÊN CỨU SERP — Tự động lấy H từ Top 10 (SERP Heading Research)

Skill tự thực hiện trước khi quyết định cấu trúc H1/H2/H3 cho bài viết. **Không cần export Ahrefs thủ công cho bước này.**

### Bước S1 — Search SERP lấy Top 10 URL
```
[WebSearch] query: "[từ khóa chính]" site:*.com OR site:*.vn
→ Lấy 10 URL đầu tiên từ kết quả tìm kiếm tự nhiên (bỏ qua Ads, Featured Snippet của chính mình)
→ Ưu tiên URL cùng ngôn ngữ với bài viết (VD: tìm bài tiếng Việt thì ưu tiên .vn)
```

### Bước S2 — Fetch và Parse Heading từng URL
```
[WebFetch] url: [mỗi URL từ S1]
→ Trích xuất: H1 · H2 · H3 của bài viết đó
→ Ghi nhận: Word count ước tính · Có FAQ section không · Có bảng so sánh không
```

### Bước S3 — Tổng hợp Pattern Heading
Sau khi có H-structure của 5–10 bài đối thủ, tổng hợp theo quy tắc:

| Tiêu chí | Quyết định |
|----------|----------|
| H2 xuất hiện ≥ 6/10 bài | **Bắt buộc có** trong bài của mình |
| H2 xuất hiện 3–5/10 bài | Cân nhắc thêm nếu phù hợp intent |
| H2 chỉ 1–2/10 bài | **Bỏ qua** — không phải pattern quan trọng |
| H2 không ai viết nhưng là câu hỏi người dùng hay hỏi | **Thêm vào** — đây là Content Gap |

### Bước S4 — Xây dựng H cho bài mình (Final Structure)
```
H1: [Từ khóa chính + yếu tố giật tít — ≤65 ký tự]
  H2: [Pattern phổ biến từ SERP #1]
    H3: [Subtopic chi tiết — nếu cần]
  H2: [Pattern phổ biến từ SERP #2]
  H2: [Content Gap — angle đối thủ bỏ sót]
  H2: FAQ (bắt buộc — lấy từ Cột 8 Brief: AEO mở rộng PAA)
```

### Giới hạn của WebFetch
| Trường hợp | Xử lý |
|-----------|-------|
| URL trả về 403/Paywall | Bỏ qua URL đó, lấy URL tiếp theo trong top 10 |
| Trang render bằng JavaScript thuần | WebFetch không đọc được — bỏ qua, ghi chú `[JS-rendered, skipped]` |
| Trang tiếng nước ngoài (EN) khi bài cần tiếng Việt | Dùng để tham khảo structure, **không copy content** |
| Không fetch được đủ 5 URL hợp lệ | Báo cáo cho người dùng, tiến hành với dữ liệu có được |

---

## TÍCH HỢP HỆ THỐNG (SYSTEM INTEGRATION)

Skill này chạy trong **Bước 2 và Bước 3B** của quy trình SEO chuẩn hóa. Sau khi hoàn thành, kết quả phải được nạp vào đúng các trường sau:

### Điền vào FILE 1 — Master Keyword Tracker

| Trường | Cách điền |
|--------|-----------|
| **Cột 2 — Mã Bài viết (ID)** | Tổ hợp `[Mã Hành vi Micro]-P01` cho Pillar, `[Mã HV]-S01/S02...` cho Vệ tinh. VD: M4.2-P01 |
| **Cột 8 — Vị trí Ánh xạ (Silo)** | Gán vào: `Trang chủ` / `Danh mục` / `Sản phẩm` / `Blog` dựa trên Hành vi Micro và cấu trúc web |
| **Cột 9 — Loại bài** | `Pillar` nếu ID kết thúc bằng `-P01`, `Vệ tinh` nếu kết thúc bằng `-S##` |
| **Cột 10 — Độ Ưu Tiên** | `P1` cho M4.x và M5.x · `P2` cho M2.x, M3.x, M6.x · `P3` cho M1.x và M7.x |

### Điền vào FILE 2 — Sitemap Architecture Tracker

| Trường | Cách điền |
|--------|-----------|
| **Cột 3 — Tiêu đề tạm** | Tên bài làm việc nội bộ, chứa Primary Keyword, không cần quá chuẩn |
| **Cột 6 — Anchor Text Link 1** | Từ khóa tự nhiên trỏ về Pillar của cùng nhóm Hành vi Micro |
| **Cột 8 — Anchor Text Link 2** | Từ khóa tự nhiên trỏ sang bài vệ tinh liên quan trong cụm |
| **Cột 10 — Anchor Text Link 3** | Từ khóa CTA thương mại — trỏ về trang Sản phẩm/Dịch vụ chốt sales |

### Điền vào FILE 3 — Content Production Brief

| Trường | Cách điền |
|--------|-----------|
| **Cột 3 — Tiêu đề & Meta (gợi ý)** | Gợi ý Title ≤60 ký tự chứa Primary Keyword + yếu tố giật tít (số, năm, lợi ích) |
| **Cột 6 — Cấu trúc Heading (H1–H3)** | Kết quả từ quy trình SERP Heading Research (S1–S4 ở trên). Liệt kê đầy đủ H1 → H2 → H3. Ghi chú rõ H2 nào là Pattern SERP, H2 nào là Content Gap mới |
| **Cột 7 — Nội dung AEO — Outline** | Gán câu hỏi AEO vào từng H2/H3 tương ứng. Kèm chỉ định định dạng: `Bảng` / `List` / `Định nghĩa <45 từ` / `Số liệu cụ thể` |
| **Cột 10 — Schema** | Chỉ định: `Article` (Blog) · `Product` (Trang sản phẩm) · `FAQ` (Trang câu hỏi) · `HowTo` (Hướng dẫn) |

> **Quy tắc AEO bắt buộc:** Mỗi câu hỏi AEO phải kèm định dạng trả lời. Ưu tiên `Bảng` cho nội dung so sánh, `List` cho hướng dẫn từng bước, `Định nghĩa` cho câu "là gì", `Số liệu` cho câu hỏi giá/thống kê.
