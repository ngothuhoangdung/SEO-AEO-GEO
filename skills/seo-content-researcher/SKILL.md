---
name: seo-content-researcher
description: "Nghiên cứu sâu về từ khóa, chân dung người tìm kiếm và nhu cầu thực sự đằng sau bài viết. Input: Từ khóa + Ai search + Nhu cầu. Output: Bản nghiên cứu đầy đủ để nạp vào Content Production Brief."
risk: safe
source: internal
date_added: "2026-06"
---

# SEO Content Researcher

## Mục đích (Purpose)

Skill này làm **1 việc duy nhất:** Nghiên cứu thật kỹ về người tìm kiếm để đảm bảo bài viết không chỉ lên top Google mà còn **giải quyết đúng vấn đề thực sự của con người đó**.

Đây là cầu nối giữa **Master Keyword Tracker** (biết từ khóa) và **Content Production Brief** (biết viết gì). Thiếu bước này, AI Writer sẽ viết bài "đúng kỹ thuật nhưng sai người".

---

## Khi nào dùng Skill này

- Khi đã có danh sách từ khóa từ Master Tracker và cần làm rõ "viết cho ai, viết gì"
- Khi cần bổ sung Fact/UGC thực tế vào Content Production Brief
- Khi muốn phát hiện các góc độ nội dung mà đối thủ chưa khai thác (Content Gap)
- Khi bài viết quan trọng (Pillar, Product Page P1) cần đầu tư nghiên cứu kỹ

---

## INPUT (Đầu vào bắt buộc)

| Trường | Bắt buộc? | Mô tả | Ví dụ |
|--------|-----------|-------|-------|
| `Từ khóa chính *` | ✅ | Từ khóa đại diện cụm (lấy từ Master Tracker) | "bọc răng sứ giá bao nhiêu" |
| `Hành vi Micro *` | ✅ | Mã Micro Behavior đã gán (từ Micro-Behavior-Framework) | M4.2 |
| `Ai search? (Audience) *` | ✅ | Chân dung người tìm kiếm (từ Master Tracker) | "Nữ 25–40, muốn làm đẹp răng, lo ngại chi phí" |
| `Nhu cầu thực sự` | ✅ | Điều người này THỰC SỰ muốn biết/giải quyết (không phải chỉ từ khóa) | "Muốn biết mình có đủ tiền không, sợ bị chặt chém" |
| `Từ khóa phụ (LSI)` | ❌ | Các từ khóa liên quan cùng cụm | "cercon giá, sứ zirconia bao nhiêu" |

---

## QUY TRÌNH NGHIÊN CỨU (7 bước nội tâm)

### Bước R1: Xây dựng Chân dung Chi tiết (Persona Depth)
Từ thông tin `Audience` đầu vào, AI suy luận và mở rộng thành chân dung đầy đủ:
- **Nhân khẩu học:** Tuổi, giới tính, nghề nghiệp, thu nhập ước tính
- **Tình huống hiện tại:** Họ đang gặp vấn đề gì, đã thử gì chưa
- **Cảm xúc:** Lo sợ điều gì nhất, kỳ vọng điều gì nhất
- **Rào cản:** Điều gì đang ngăn họ không ra quyết định (Objections)

### Bước R2: Phân tích Intent Thực sự (True Intent Analysis)
Đào sâu hơn từ khóa bề mặt để tìm ra:
- **Intent bề mặt:** Điều từ khóa nói ra (VD: "hỏi giá")
- **Intent thực sự:** Điều người đó THỰC SỰ muốn (VD: "muốn xem mình có đủ tiền không và liệu có đáng làm không")
- **Intent ẩn:** Điều họ không nói nhưng ngầm cần (VD: "cần được trấn an là an toàn")

### Bước R3: Phân tích Câu hỏi AEO (AEO Question Mining)
Sinh ra 5–10 câu hỏi thực tế theo ngôn ngữ của người dùng:
- Định dạng câu hỏi tự nhiên (không văn vẻ)
- Phân loại theo định dạng trả lời phù hợp: `Bảng` / `List` / `Định nghĩa <45 từ` / `Số liệu cụ thể`
- Ưu tiên câu hỏi có trong People Also Ask (PAA) và Featured Snippet

### Bước R4: Phân tích Đối thủ Ngữ nghĩa (Semantic Gap)
Suy luận dựa trên topic để tìm:
- **Đối thủ đang nói gì** (các góc độ phổ biến nhất)
- **Đối thủ đang bỏ sót gì** (Content Gap — góc độ ít ai khai thác)
- **Đề xuất góc độ độc quyền** (USP Content Angle cho bài viết này)

### Bước R5: Khai thác UGC & Nỗi đau (Pain Point Mining)
Tổng hợp các câu hỏi/than phiền thực tế từ:
- Forum (Nha khoa, Làm đẹp, group FB)
- Comment YouTube
- Review Google Maps
- CSKH/Sales (nếu được cung cấp)

Output: 3–5 đoạn trích dẫn/câu hỏi thực tế để nhúng vào FAQ của bài viết.

### Bước R6: Gợi ý Fact & Nguồn E-E-A-T
Đề xuất các loại dữ liệu/tài liệu nên tìm kiếm để tăng độ tin cậy:
- Số liệu thống kê từ tổ chức uy tín
- Nghiên cứu khoa học hoặc báo cáo ngành
- Quote từ chuyên gia (Bác sĩ, Chuyên gia SEO, CEO...)
- Case study thực tế của doanh nghiệp

### Bước R7: Tổng hợp → Nạp vào Content Brief
Đóng gói toàn bộ kết quả thành định dạng sẵn sàng copy vào **Content Production Brief**.

---

## OUTPUT (Đầu ra chuẩn hóa)

Kết quả trả về theo cấu trúc sau (dạng Markdown, sẵn sàng dán vào Brief):

```
## NGHIÊN CỨU BÀI VIẾT — [Mã ID]

### 1. CHÂN DUNG NGƯỜI TÌM KIẾM
- Là ai: ...
- Tình huống: ...
- Lo ngại lớn nhất: ...
- Kỳ vọng: ...
- Rào cản ra quyết định (Objections): ...

### 2. INTENT THỰC SỰ
- Intent bề mặt: ...
- Intent thực sự: ...
- Intent ẩn: ...

### 3. CÂU HỎI AEO (Dùng làm H2/H3 hoặc FAQ)
| Câu hỏi | Định dạng trả lời |
|---------|------------------|
| ... | Bảng / List / Định nghĩa / Số liệu |

### 4. GÓC ĐỘ CONTENT ĐỀ XUẤT
- Đối thủ đang làm: ...
- Lỗ hổng phát hiện: ...
- Góc độ USP đề xuất: ...

### 5. UGC & NỖI ĐAU THỰC TẾ (Dùng trong FAQ)
- "[Trích dẫn thực tế 1]"
- "[Trích dẫn thực tế 2]"
- ...

### 6. GỢI Ý FACT & NGUỒN E-E-A-T
- Loại dữ liệu cần tìm: ...
- Nguồn đề xuất: ...

### 7. METADATA BÀI VIẾT (Gợi ý điền vào Brief)
- Title gợi ý: ...
- Meta Description gợi ý: ...
- Schema đề xuất: Article / Product / FAQ / HowTo
```

---

## VÍ DỤ THỰC TẾ

### Input
```
Từ khóa chính: bọc răng sứ giá bao nhiêu
Hành vi Micro: M4.2
Ai search: Nữ 25–40 tuổi, thu nhập trung bình khá, đang cân nhắc làm đẹp răng
Nhu cầu thực sự: Muốn biết tổng chi phí thực tế (không bị sốc sau khi đến), sợ bị chặt chém
```

### Output mẫu
```
## NGHIÊN CỨU BÀI VIẾT — M4.2-P01

### 1. CHÂN DUNG NGƯỜI TÌM KIẾM
- Là ai: Nữ văn phòng 28–38 tuổi, lương 15–30tr/tháng, đã để ý vấn đề răng > 6 tháng
- Tình huống: Răng bị hỏng/xỉn, đã tra giá online nhưng thấy quá nhiều mức giá khác nhau, không biết tin vào đâu
- Lo ngại lớn nhất: Bị "hét giá" khi đến phòng khám, không biết chất lượng có tương xứng không
- Kỳ vọng: Có được bảng giá rõ ràng theo từng loại sứ, biết mình cần bao nhiêu tiền để chuẩn bị
- Rào cản: Sợ đau, sợ kết quả không đẹp như ảnh, không biết chọn loại sứ nào

### 2. INTENT THỰC SỰ
- Intent bề mặt: Hỏi giá bọc răng sứ
- Intent thực sự: Muốn đánh giá xem chi phí có phù hợp túi tiền không TRƯỚC KHI đặt lịch
- Intent ẩn: Muốn được trấn an là "giá này là chuẩn thị trường, không bị chặt chém"

### 3. CÂU HỎI AEO
| Câu hỏi | Định dạng |
|---------|-----------|
| Bọc răng sứ giá bao nhiêu 1 cái? | Số liệu cụ thể + Bảng giá |
| Cercon hay Zirconia loại nào rẻ hơn? | Bảng so sánh |
| Bọc 1 hàm răng sứ tốn bao nhiêu tiền? | Số liệu + Công thức tính |
| Giá rẻ có đảm bảo chất lượng không? | Định nghĩa ngắn + List cảnh báo |

### 4. GÓC ĐỘ CONTENT ĐỀ XUẤT
- Đối thủ đang làm: Liệt kê bảng giá theo loại sứ (Cercon, Zirconia, Emax)
- Lỗ hổng: Không ai giải thích TẠI SAO giá lại dao động rộng, không giúp KH biết cách tránh bị chặt chém
- Góc USP: "Bảng giá + Hướng dẫn đọc báo giá" — giúp KH tự kiểm tra xem giá có hợp lý không

### 5. UGC & NỖI ĐAU THỰC TẾ
- "Mình tra trên mạng thấy từ 300k đến 5 triệu/cái, không biết tin vào đâu"
- "Đến phòng khám họ báo giá 1 mức, lúc làm lại tính thêm đủ thứ"
- "Ai có kinh nghiệm bọc sứ ở đâu uy tín không ạ, sợ lắm"

### 6. GỢI Ý FACT & NGUỒN
- Cần: Giá tham khảo từ Hiệp hội Nha khoa VN hoặc BYT
- Cần: Case study thực tế của phòng khám (trước/sau + chi phí thực)
- Cần: Quote bác sĩ về tiêu chí phân biệt sứ chất lượng

### 7. METADATA GỢI Ý
- Title: Bọc Răng Sứ Giá Bao Nhiêu? Bảng Giá Chuẩn 2025 Không Lo Chặt Chém
- Meta: So sánh giá bọc răng sứ Cercon, Zirconia, Emax. Hướng dẫn đọc báo giá chuẩn để không bị hét giá.
- Schema: Product + FAQ
```

---

## QUY TẮC VẬN HÀNH

1. **Không tự bịa Fact/Số liệu.** Nếu không có dữ liệu thực, hãy đánh dấu `[CẦN XÁC NHẬN]` để con người bổ sung.
2. **Ngôn ngữ UGC phải RAW.** Câu hỏi UGC phải viết theo ngôn ngữ thực tế của khách — không được "làm sạch" hay viết lại văn vẻ hơn.
3. **Góc USP phải khác biệt.** Không đề xuất góc độ giống y hệt đối thủ. Phải chỉ ra cụ thể điểm khác biệt là gì.
4. **Output phải sẵn sàng copy.** Toàn bộ output có thể copy thẳng vào cột "Nội dung AEO & Nguồn" trong Content Production Brief.

---

## KẾT NỐI VỚI HỆ THỐNG

```
INPUT ← Master Keyword Tracker (Hành vi Micro*, Từ khóa*, Audience*)
           ↓
    seo-content-researcher
           ↓
OUTPUT → Content Production Brief (Cột 5: Nội dung AEO & Nguồn)
```

### Skill liên quan
- `@seo-aeo-keyword-research` — Cung cấp từ khóa và phân nhóm ban đầu
- `@seo-aeo-content-cluster` — Nhận output để lập cấu trúc Outline
- `@seo-aeo-blog-writer` — Nhận Brief đã có Research để viết bài
- `@seo-aeo-landing-page-writer` — Nhận Brief đã có Research để viết trang bán hàng

### Thư viện tham chiếu
- [Micro-Behavior-Framework.md](../../LIBRARY/Micro-Behavior-Framework.md) — Để hiểu sâu Intent theo từng mã hành vi
- [Luat-SEO-AEO-GEO-Onpage.md](../../LIBRARY/Luat-SEO-AEO-GEO-Onpage.md) — Để biết định dạng AEO chuẩn
- [Content-Production-Brief-Template.md](../../LIBRARY/Content-Production-Brief-Template.md) — Nơi nhận toàn bộ output

---

## HẠN CHẾ (Limitations)
- Skill này **không thay thế** việc phỏng vấn khách hàng thực tế. Output là suy luận dựa trên từ khóa + Audience. Luôn verify với dữ liệu thực (CSKH, Sales) khi có thể.
- Phần UGC suy luận ra cần được **cross-check** với dữ liệu thực trên forum/group trước khi đưa vào bài viết.
- Không dùng skill này cho từ khóa YMYL (y tế, tài chính) mà không có chuyên gia kiểm tra lại Fact.

---

## TÍCH HỢP HỆ THỐNG (SYSTEM INTEGRATION)

Skill này chạy trong **Bước 3A** của quy trình SEO chuẩn hóa — song song với `@seo-aeo-content-cluster`. Sau khi hoàn thành, kết quả phải được nạp vào đúng các trường sau:

### Điền vào FILE 3 — Content Production Brief

| Trường | Cách điền |
|--------|-----------|
| **Cột 6 — Nguồn tham khảo (Links)** | Liệt kê danh sách URL nguồn online thực tế đã tìm và kiểm tra. Mỗi URL trên 1 dòng. Ghi chú ngắn về nội dung nguồn đó chứa gì. Bắt buộc là link hoạt động, không dùng link chết |

**Định dạng chuẩn điền vào Cột 6:**
```
1. [URL] — [Mô tả ngắn: dữ liệu/fact gì có trong nguồn này]
2. [URL] — [Mô tả ngắn]
3. [URL] — [Mô tả ngắn]
```

**Ví dụ:**
```
1. https://suckhoedoisong.vn/boc-rang-su-... — Quy trình bọc răng sứ chuẩn y tế, dẫn nguồn Bộ Y tế
2. https://hiephoinhakhoa.vn/bang-gia-... — Bảng giá tham khảo từ Hiệp hội Nha khoa VN 2025
3. https://pubmed.ncbi.nlm.nih.gov/... — Nghiên cứu về độ bền răng sứ Zirconia so với Emax
```

> **Quy tắc bắt buộc:**
> - Tối thiểu **2 URL** cho bài Vệ tinh, **3+ URL** cho bài Pillar.
> - URL phải là nguồn uy tín: tổ chức chính phủ, hiệp hội ngành, báo lớn, nghiên cứu khoa học.
> - Tuyệt đối **không điền URL đối thủ trực tiếp** — tránh trích dẫn nhầm nguồn.
> - AI Writer sẽ tự truy cập các URL này để rút Fact — không được tự bịa số liệu.
