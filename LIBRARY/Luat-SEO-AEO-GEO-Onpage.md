# THƯ VIỆN LUẬT TỐI ƯU ON-PAGE (SEO / AEO / GEO)
*Mục đích: Bộ quy chuẩn kỹ thuật bắt buộc dành cho AI Writer và Editor nội bộ. Bất kỳ bài viết nào (Blog, Product, Category) trước khi Publish đều phải đối chiếu và pass 100% các tiêu chí trong thư viện này.*

---

## 1. LUẬT SEO ON-PAGE TỐI THIỂU (NỀN TẢNG)
*Đảm bảo Google Bot đọc hiểu cấu trúc và xếp hạng trang.*

*   **[SEO-01] Tiêu đề (Heading 1):** Bắt buộc chứa Primary Keyword (Từ khóa chính) ở đầu câu nếu có thể. Chiều dài < 65 ký tự. Phải có yếu tố giật tít (CTR trigger).
*   **[SEO-02] Thẻ Meta Description:** Chiều dài < 155 ký tự. Bắt buộc chứa Primary Keyword và một Lời kêu gọi hành động (Call to Action - ví dụ: "Xem ngay bảng giá!").
*   **[SEO-03] URL (Đường dẫn):** Ngắn gọn, tĩnh, không dấu, chứa Primary Keyword. Tuyệt đối không để URL chứa ký tự đặc biệt hoặc số ngẫu nhiên.
*   **[SEO-04] Cấu trúc thẻ Heading (H2, H3):** Phân cấp logic chặt chẽ. Cấm việc dùng thẻ H3 khi chưa có thẻ H2. Phải rải đều các Secondary Keywords (Từ khóa phụ/LSI) vào các thẻ H2.
*   **[SEO-05] Thẻ ALT Hình ảnh:** 100% hình ảnh đưa lên bài phải có thẻ ALT mô tả chính xác nội dung ảnh, trong đó ít nhất 1 ảnh phải chứa Primary Keyword.
*   **[SEO-06] Internal Link (Quy tắc 3 links):** Mỗi bài vệ tinh bắt buộc trỏ đúng 3 link ra ngoài: (1) Trỏ về bài liên quan cùng chủ đề, (2) Trỏ tự tham chiếu (Self-referencing), (3) Trỏ thốc Authority lên Trang Sản Phẩm / Danh mục.

---

## 2. LUẬT AEO (ANSWER ENGINE OPTIMIZATION)
*Tối ưu hóa để ChatGPT, Perplexity, và Google AI Overviews bốc thông tin lên làm câu trả lời trực tiếp.*

*   **[AEO-01] Quy tắc BLUF (Bottom Line Up Front / Answer-First):** Máy học rất lười. Khi có một thẻ H2 dạng câu hỏi (Ví dụ: "Giá bọc răng sứ bao nhiêu?"), **bắt buộc** phải có câu trả lời trực diện, súc tích ngay trong **50 từ đầu tiên** dưới thẻ H2 đó. Cấm vòng vo dạo đầu.
*   **[AEO-02] Ép định dạng Bảng (Tables) cho Bước 4:** Bất kỳ nội dung nào mang tính chất So sánh (Ví dụ: So sánh A và B), Đánh giá, Ưu/Nhược điểm, Bảng giá -> **Bắt buộc** phải sử dụng định dạng Bảng để AI dễ trích xuất.
*   **[AEO-03] Ép định dạng Danh sách (Lists) cho Bước 2 & 3:** Bất kỳ nội dung nào mang tính Hướng dẫn từng bước (How-to), Quy trình, Mẹo vặt -> **Bắt buộc** sử dụng Bullet points hoặc Numbered lists.
*   **[AEO-04] Đoạn văn định nghĩa (Snippets):** Các khái niệm "Là gì" phải được đóng gói trong một đoạn văn ngắn < 45 từ, từ khóa chính được **in đậm**.
*   **[AEO-05] Tích hợp NLP (Ngôn ngữ tự nhiên) từ UGC:** Bắt buộc phải có 1 mục FAQ ở cuối bài, sử dụng chính xác các câu hỏi thực tế cào được từ diễn đàn/Group FB (Không được tự chế câu hỏi văn vẻ).

---

## 3. LUẬT GEO (GENERATIVE ENGINE OPTIMIZATION)
*Chống lại sự "ảo giác" (Hallucination) của AI và nâng cao độ tin cậy để được AI xướng tên (Share of Voice).*

*   **[GEO-01] Độ tin cậy độc lập (Passage-level Citability):** Không viết bài theo dạng "tiểu thuyết dài kỳ". Mỗi thẻ H2, H3 phải là một vùng thông tin **độc lập**. Nghĩa là nếu AI bốc riêng đoạn H2 đó ra khỏi bài viết, người đọc vẫn thấy nó đầy đủ nghĩa và đáng tin cậy.
*   **[GEO-02] E-E-A-T nhúng sâu (Inject Facts):** Đây là màng lọc chống "Rác AI". Dưới các Section (H2) quan trọng, **bắt buộc** phải chèn ít nhất một yếu tố thực chứng sau:
    *   *Số liệu thống kê (Kèm nguồn).*
    *   *Case study thực tế của Doanh nghiệp.*
    *   *Trích dẫn (Quote) từ Chuyên gia/Bác sĩ/Giám đốc.*
    *   *(Tuyệt đối cấm AI tự bịa Fact/Số liệu).*
*   **[GEO-03] Chặn từ ngữ sáo rỗng (Fluff-Free):** Cấm các cụm từ thừa thãi do AI sinh ra như "Trong kỷ nguyên số hiện nay...", "Có thể nói rằng...", "Điều quan trọng cần lưu ý là...". Đi thẳng vào vấn đề.
*   **[GEO-04] Khai báo Schema Markup (JSON-LD):** Bắt buộc phải sinh mã Schema tương ứng cho trang. (Dùng `Product Schema` cho trang sản phẩm, `FAQ Schema` cho trang có câu hỏi, `Article Schema` cho bài Blog).
