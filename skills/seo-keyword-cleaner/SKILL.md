---
name: seo-keyword-cleaner
description: "Làm sạch danh sách từ khóa thô: xóa trùng lặp, chuẩn hóa chính tả và dấu tiếng Việt, gán nhãn phân loại (Thương hiệu, Local, Generic, Long-tail). Output là file từ khóa sạch chuẩn cấu trúc — input trực tiếp cho @seo-keyword-clustering."
risk: safe
source: internal
date_added: "2026-06"
---

# SEO Keyword Cleaner

## Mục đích (Purpose)

Skill này giải quyết **vấn đề dữ liệu bẩn** trước khi đưa vào phân tích. Từ khóa thô từ Ahrefs/Semrush hoặc export thủ công thường bị: trùng lặp, không dấu, sai chính tả, lẫn lộn thương hiệu với generic, và thiếu metadata phân loại.

**Nếu không làm sạch trước:** `@seo-keyword-clustering` sẽ tạo ra các cluster bị vỡ, thiếu logic hoặc tính nhầm Volume do từ khóa trùng.

---

## INPUT (Đầu vào)

| Trường | Bắt buộc? | Mô tả |
|--------|-----------|-------|
| **Danh sách từ khóa thô** | ✅ | Dạng text thuần, CSV, hoặc bảng (có hoặc không có Volume/KD) |
| **Ngành / Dự án** | ✅ | VD: "Thẩm mỹ viện — ngành Răng" để AI biết ngữ cảnh kiểm tra chính tả |
| **Tên thương hiệu** | ❌ | Tên thương hiệu cần đánh dấu riêng. VD: "Nha khoa Kim Cương", "Spa Ánh Dương" |
| **Địa danh (Local)** | ❌ | Danh sách địa danh để đánh dấu Local. VD: "TPHCM, Hà Nội, Quận 1" |

---

## QUY TRÌNH LÀM SẠCH (7 bước nội tâm)

### C1 — Chuẩn hóa ký tự & Xóa nhiễu
- Xóa ký tự đặc biệt không cần thiết (`!`, `@`, `#`, tab thừa, dấu cách kép)
- Lowercase tất cả
- Loại bỏ dòng trống, dòng chỉ có số, dòng header nếu có
- Xóa khoảng trắng đầu/cuối mỗi từ khóa

### C2 — Phục hồi dấu tiếng Việt (Diacritic Recovery)
Phát hiện và chuẩn hóa các từ không dấu hoặc thiếu dấu phổ biến:
- `rang su` → `răng sứ`
- `laser toning` giữ nguyên (tiếng Anh chuyên ngành)
- `giam can` → `giảm cân`
- `nha khoa` → `nha khoa` (đúng rồi)
- `boc rang su` → `bọc răng sứ`
- Khi không chắc: **giữ nguyên và đánh dấu** `[CẦN XEM LẠI]` thay vì tự sửa sai

### C3 — Phát hiện & Xử lý Trùng lặp (Deduplication)
Ba loại trùng cần xử lý:
1. **Exact duplicate:** Giống nhau 100% → xóa, giữ lại 1 (ưu tiên bản có Volume)
2. **Near-duplicate (biến thể):** `"bọc răng sứ giá"` và `"giá bọc răng sứ"` → **gom vào 1 dòng**, ghi biến thể vào cột `Từ khóa phụ / Biến thể`
3. **Plural/Singular:** `"nha khoa uy tín"` vs `"nha khoa uy tín nhất"` → giữ cả 2 nếu khác nhau về intent

### C4 — Phát hiện Lỗi Chính tả Ngành
Kiểm tra theo từ điển chuyên ngành được suy luận từ tên ngành input:
- `răng sứ` vs `răng xứ` (sai) → sửa
- `zircon` vs `zirconia` → chuẩn hóa về `zirconia`
- `cercon` → giữ nguyên (tên thương mại)
- `laser tonning` → `laser toning` (sai chính tả tiếng Anh)
- Khi không chắc: đánh dấu `[CẦN XEM LẠI]`

### C5 — Gán Nhãn Phân loại (Keyword Tagging)
Gán 1 trong các nhãn sau cho mỗi từ khóa:

| Nhãn | Ký hiệu | Tiêu chí nhận biết |
|------|---------|-------------------|
| **Generic** | `[GEN]` | Từ khóa chung, không chứa thương hiệu hay địa danh |
| **Brand** | `[BRAND]` | Chứa tên thương hiệu của doanh nghiệp hoặc đối thủ |
| **Local** | `[LOCAL]` | Chứa tên tỉnh/thành, quận/huyện, địa danh cụ thể |
| **Brand + Local** | `[BRAND+LOCAL]` | Chứa cả tên thương hiệu và địa danh |
| **Long-tail** | `[LONGTAIL]` | ≥4 từ, intent rõ ràng, Volume thường thấp |
| **Competitor** | `[COMP]` | Chứa tên thương hiệu đối thủ (nếu người dùng cung cấp) |
| **Transactional** | `[TXN]` | Chứa các từ chốt đơn: giá, mua, đặt lịch, khuyến mãi, ở đâu uy tín |

### C6 — Tính toán & Chuẩn hóa Volume
- Nếu có Volume: giữ nguyên số, format dấu phẩy phân cách hàng nghìn
- Nếu không có Volume: điền `N/A`
- Nếu có Volume cho từ khóa gốc nhưng biến thể không có: ghi `~[volume gốc]` (tương đương)
- Cộng tổng Volume cho các từ khóa đã được gom vào 1 dòng

### C7 — Xuất File Tổng hợp Sạch (Clean Output)
Xuất bảng Markdown theo cấu trúc chuẩn (xem OUTPUT bên dưới).

---

## OUTPUT (Đầu ra chuẩn)

### Phần 1: Bảng Từ khóa Sạch

```
## DANH SÁCH TỪ KHÓA SẠCH — [Ngành] | [Dự án]
*Tổng: [N] từ khóa gốc → sau làm sạch còn [M] dòng*

| STT | Từ khóa Chuẩn | Từ khóa phụ / Biến thể | Volume | Nhãn | Ghi chú |
|-----|--------------|------------------------|--------|------|---------|
| 1 | bọc răng sứ giá bao nhiêu | "bọc răng sứ giá", "giá bọc răng sứ 2024" | 2,400 | [TXN][GEN] | |
| 2 | nha khoa uy tín tphcm | "nha khoa uy tín ở tphcm", "nha khoa tốt tphcm" | 1,200 | [TXN][LOCAL] | |
| 3 | răng sứ zirconia | "rang su zirconia", "zircon răng sứ" | 880 | [GEN] | Chuẩn hóa: "zircon" → "zirconia" |
| 4 | laser toning có hiệu quả không | — | 590 | [GEN][LONGTAIL] | |
| ... | | | | | |
```

### Phần 2: Báo cáo Làm sạch

```
## BÁO CÁO LÀM SẠCH

### Thống kê
- Từ khóa đầu vào: [N]
- Đã xóa (exact duplicate): [X]
- Đã gom (near-duplicate): [Y] cụm
- Đã sửa chính tả: [Z]
- Cần xem lại thủ công: [K] (đánh dấu [CẦN XEM LẠI])
- Từ khóa sạch cuối cùng: [M]

### Phân bổ theo Nhãn
| Nhãn | Số lượng | % |
|------|---------|---|
| [GEN] | ... | ...% |
| [BRAND] | ... | ...% |
| [LOCAL] | ... | ...% |
| [TXN] | ... | ...% |
| [LONGTAIL] | ... | ...% |
| [COMP] | ... | ...% |

### Danh sách cần xem lại thủ công
[Liệt kê các từ khóa đánh dấu [CẦN XEM LẠI] kèm lý do]
```

### Phần 3: Lệnh chuyển tiếp (Pass-to-Clustering)

```
## → BƯỚC TIẾP THEO: @seo-keyword-clustering

File từ khóa này đã sạch và sẵn sàng. Để phân nhóm theo Hành vi Micro (M1.1–M7.3):

1. Copy toàn bộ bảng "Từ khóa Sạch" ở Phần 1
2. Gọi skill @seo-keyword-clustering
3. Paste bảng vào và chỉ định Ngành: [Ngành]

Lưu ý cho Clustering:
- Các từ nhãn [TXN] → ưu tiên gán M4.x hoặc M5.x (Revenue First)
- Các từ nhãn [LOCAL] → cần tạo bài riêng cho từng địa danh nếu Volume > 200
- Các từ nhãn [BRAND] → không gộp vào cluster generic
- Các từ nhãn [COMP] → cân nhắc tạo bài so sánh (M3.1)
```

---

## VÍ DỤ THỰC TẾ

### Input thô (ngành Răng)
```
boc rang su gia bao nhieu
boc rang su gia bao nhieu 2024
bọc răng sứ ở đâu uy tín tphcm
rang su cercon la gi
rang su zircon
răng sứ zirconia
Nha khoa Kim Cương bọc răng sứ
nha khoa kim cuong rang su
nha khoa uy tin
nha khoa uy tín tphcm
laser tonning la gi
giam can o dau
```

### Output bảng sạch
| STT | Từ khóa Chuẩn | Biến thể | Volume | Nhãn |
|-----|--------------|----------|--------|------|
| 1 | bọc răng sứ giá bao nhiêu | "bọc răng sứ giá bao nhiêu 2024" | ~N/A | [TXN][GEN] |
| 2 | bọc răng sứ ở đâu uy tín tphcm | — | N/A | [TXN][LOCAL][LONGTAIL] |
| 3 | răng sứ cercon là gì | "rang su cercon la gi" | N/A | [GEN] |
| 4 | răng sứ zirconia | "rang su zircon", "zircon răng sứ" | N/A | [GEN] | 
| 5 | Nha Khoa Kim Cương bọc răng sứ | "nha khoa kim cuong rang su" | N/A | [BRAND] |
| 6 | nha khoa uy tín tphcm | "nha khoa uy tin" (thiếu địa danh — giữ cả 2) | N/A | [TXN][LOCAL] |
| 7 | laser toning là gì | "laser tonning la gi" — sửa chính tả | N/A | [GEN] |
| 8 | giảm cân ở đâu | "giam can o dau" | N/A | [TXN][GEN] |

---

## QUY TẮC CỨNG

1. **Không tự sửa khi không chắc.** Đánh dấu `[CẦN XEM LẠI]` và để con người quyết định.
2. **Không xóa từ khóa chỉ vì Volume thấp.** Volume thấp ≠ vô dụng — có thể là long-tail conversion cao.
3. **Không gộp 2 từ khóa khác Intent.** `"nha khoa uy tín"` (tìm kiếm chung) và `"nha khoa Kim Cương uy tín không"` (thương hiệu cụ thể) — khác intent → KHÔNG gộp.
4. **Biến thể không dấu được gom vào cột Biến thể**, không tạo dòng riêng.
5. **Tên thương hiệu KHÔNG được chuẩn hóa nếu không chắc.** "Cercon" là tên thương mại — giữ nguyên hoa thường như input.

---

## TÍCH HỢP HỆ THỐNG (SYSTEM INTEGRATION)

Skill này là **Bước 0** — tiền xử lý chạy trước `@seo-keyword-clustering`.

```
[Raw Keywords từ Ahrefs/Semrush/Manual]
         ↓
  @seo-keyword-cleaner (Bước 0)
         ↓
[File từ khóa sạch — chuẩn hóa, đã gán nhãn]
         ↓
  @SEO 7-Step Keyword Clustering (Bước 1)
         ↓
[Keyword Clusters theo Hành vi Micro M1.1–M7.3]
         ↓
  Nạp vào Master Keyword Tracker (File 1)
```

### Handoff chuẩn sang @SEO 7-Step Keyword Clustering

Khi chuyển tiếp, cần thông báo rõ:
- **Ngành:** [tên ngành]
- **Tên thương hiệu:** [để Clustering biết đây là BRAND keyword]
- **Địa danh:** [để Clustering tạo cluster LOCAL riêng]
- **Tổng Volume:** [để Clustering ưu tiên đúng nhóm]

### Thư viện liên quan
- [Micro-Behavior-Framework.md](../LIBRARY/Micro-Behavior-Framework.md) — Sau khi clean xong, Clustering dùng file này để gán mã M1.1–M7.3
- [Master Keyword Tracker](../LIBRARY/Master-Content-Tracker-Template.md) — Điểm đến cuối cùng của toàn bộ từ khóa đã được clean + cluster

---

## HẠN CHẾ (Limitations)
- Phục hồi dấu tiếng Việt dựa trên suy luận ngữ cảnh — không chính xác 100% với từ chuyên ngành sâu. Luôn review lại danh sách `[CẦN XEM LẠI]`.
- Skill không tự truy cập Ahrefs/Semrush để lấy Volume thực — Volume phải được cung cấp trong input.
- Không xử lý được file binary (.xlsx) — cần export ra CSV hoặc text trước khi nạp vào.
