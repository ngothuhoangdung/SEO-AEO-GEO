# 🗺️ 2. SITEMAP ARCHITECTURE TRACKER (Bản đồ Liên kết Nội bộ)
*Mục đích: Bản đồ kiểm soát URL và dòng chảy Link Juice của toàn hệ thống. Quy định cứng 100% bài vệ tinh phải trỏ về Pillar, Pillar trỏ về trang Sản phẩm/Danh mục (Chốt sales).*

> **Logic:** Mỗi hàng là 1 Mã ID Bài viết. Nó xác định URL của chính nó và liệt kê sẵn 3 URL nó sẽ phải trỏ Link đi.

## CÁC TRƯỜNG DỮ LIỆU (COLUMNS)
1. **Hành vi Micro*:** (VD: M4.2) - Giúp nhóm các bài cùng Cluster lại gần nhau.
2. **Mã Bài viết (ID)*:** (VD: M4.2-P01 hoặc M4.2-S01) - Liên kết chuẩn với file Master Keyword Tracker.
3. **Ngành:** Ngành/Chuyên khoa (VD: Răng · Da · Tóc · Giảm cân). Đồng bộ với Master Tracker để dễ lọc.
4. **Tiêu đề tạm (Title):** Tên bài viết làm việc nội bộ.
5. **Loại bài:** (Pillar / Vệ tinh).
6. **URL Chính Nó (Self URL)*:** Đường dẫn URL thực tế khi lên web (Trang chủ / Danh mục / Sản phẩm / Blog).
7. **Từ khóa Internal Link 1:** Anchor text số 1.
8. **URL Trỏ đi 1:** URL đích (Thường là trỏ về Pillar nếu nó là bài vệ tinh).
9. **Từ khóa Internal Link 2:** Anchor text số 2.
10. **URL Trỏ đi 2:** URL đích (Thường là bài vệ tinh khác trong cùng cụm).
11. **Từ khóa Internal Link 3:** Anchor text số 3.
12. **URL Trỏ đi 3:** URL đích (Thường trỏ về Trang chốt Sales - Revenue First).

---

### 💡 VÍ DỤ CÁCH ĐỌC & DÙNG ĐỂ ĐI LINK
Khi một AI Skill (hoặc người) đang chuẩn bị viết bài vệ tinh `M2.1-S01`:
- Mở bảng Sitemap này ra, nhìn vào dòng của ID `M2.1-S01`.
- Cột URL Trỏ đi 1 đã có sẵn lệnh trỏ về URL của bài Pillar `M2.1-P01`.
- Cột URL Trỏ đi 3 đã có sẵn lệnh trỏ về URL của trang Bán hàng (M4/M5).
-> Việc của AI/Người viết chỉ là nhét các URL này vào nội dung một cách tự nhiên. Dòng chảy sức mạnh (Juice) ngay lập tức được bơm đúng phễu!
