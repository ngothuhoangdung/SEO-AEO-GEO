# 🤖 SƠ ĐỒ VẬN HÀNH TỰ ĐỘNG — SEO PIPELINE (n8n)

> **Mô hình:** Toàn bộ pipeline chạy tự động trên n8n. Con người chỉ cần thả file từ khóa thô vào. Hệ thống tự xử lý từ làm sạch → publish.

---

## LUỒNG TỔNG QUAN

```mermaid
flowchart TD
    HUMAN(["👤 Con người\nThả file từ khóa thô\n(CSV / TXT / Google Sheet)"])

    subgraph PHASE1["⚙️ PHASE 1 — XỬ LÝ TỪ KHÓA (Chạy 1 lần)"]
        N0["🧹 Node 0\n@seo-keyword-cleaner\nLàm sạch · Gán nhãn · Dedup"]
        N1["📊 Node 1\n@seo-keyword-clustering\nPhân nhóm → Hành vi Micro M1–M7"]
    end

    subgraph PHASE2["🗺️ PHASE 2 — XÂY CẤU TRÚC (Chạy 1 lần)"]
        N2A["🗂️ Node 2A\n@seo-aeo-content-cluster\nSinh Mã ID · Gán Priority"]
        N2B["🔗 Node 2B\n@seo-aeo-internal-linking\nVẽ URL Map · 3 Internal Links"]
        N2C["🔍 Node 2C\n@seo-aeo-content-cluster\nContent Gap Analysis · AEO Gaps"]
    end

    subgraph PHASE3["✍️ PHASE 3 — SẢN XUẤT NỘI DUNG (Loop mỗi bài)"]
        LOOP_START(["🔄 Loop: Mỗi Mã ID theo Priority\nP1 → P2 → P3"])

        subgraph PARALLEL["⚡ Song song — Bước 3A"]
            N3A1["🧠 Node 3A-1\n@seo-aeo-content-cluster\nSERP Research → H1/H2/H3\nCột 6 + Cột 7 Brief"]
            N3A2["❓ Node 3A-2\n@seo-aeo-keyword-research\nSinh AEO PAA · Voice Search\nCột 8 Brief"]
            N3A3["🔎 Node 3A-3\n@seo-content-researcher\nTìm URL nguồn uy tín\nCột 9 Brief"]
        end

        N3A_MERGE(["✅ Merge 3A\nBrief đủ Cột 6–11"])
        N3B["✍️ Node 3B\n@seo-aeo-blog-writer\nhoặc\n@seo-aeo-landing-page-writer\nViết bài → Cột 12 Brief"]

        subgraph QA["🔬 Bước 3C — Audit & Schema"]
            N3C1["📐 Node 3C-1\n@seo-aeo-schema-generator\nSinh JSON-LD Schema"]
            N3C2["🎯 Node 3C-2\n@seo-aeo-content-quality-auditor\nChấm điểm QA 0–100"]
        end

        QA_CHECK{"Điểm >= 80?"}
        PUBLISH["🚀 Publish\nStatus → Published\nMaster Tracker cập nhật"]
        REVISE["🔁 Trả về Writer\nKèm danh sách lỗi\ncần sửa"]
    end

    subgraph PHASE4["📡 PHASE 4 — GEO AUDIT (Tùy chọn · Sau 2 tuần)"]
        N4["📡 Node 4\n@seo-geo\nAudit GEO Readiness\nKiểm tra AI crawler · llms.txt\nBrand Mention · Citability"]
    end

    HUMAN --> N0
    N0 -->|"File sạch\n[GEN][TXN][LOCAL]..."| N1
    N1 -->|"Master Tracker\nCột 1–2–4–8–12"| N2A
    N2A -->|"Mã ID · Priority"| N2B
    N2B -->|"Sitemap Tracker\nURL Map"| N2C
    N2C -->|"Sitemap hoàn chỉnh"| LOOP_START

    LOOP_START --> PARALLEL
    N3A1 & N3A2 & N3A3 --> N3A_MERGE
    N3A_MERGE --> N3B
    N3B --> N3C1
    N3C1 --> N3C2
    N3C2 --> QA_CHECK
    QA_CHECK -->|"✅ Đạt"| PUBLISH
    QA_CHECK -->|"❌ Chưa đạt"| REVISE
    REVISE -->|"Sửa lại"| N3B
    PUBLISH -->|"2 tuần sau\nScheduled Trigger"| N4
```

---

## CHI TIẾT TỪNG NODE

### TRIGGER — Con người thả file vào
| Mục | Nội dung |
|-----|---------|
| **n8n Node** | `Webhook` hoặc `Google Drive Watch` hoặc `Manual Trigger` |
| **Input** | File từ khóa thô: CSV / TXT / Google Sheet (có hoặc không có Volume/KD) |
| **Thông tin kèm theo** | Tên ngành · Tên thương hiệu · Danh sách địa danh Local |
| **Output** | Kích hoạt Phase 1 |

---

### PHASE 1 — Xử lý Từ khóa (Chạy 1 lần)

**Node 0 — `@seo-keyword-cleaner`**
| | |
|-|-|
| **Loại node** | AI Agent |
| **Input** | File thô từ Trigger |
| **Nhiệm vụ** | Dedup · Phục hồi dấu tiếng Việt · Sửa chính tả · Gán nhãn `[GEN][TXN][LOCAL][BRAND][LONGTAIL][COMP]` |
| **Output** | Bảng từ khóa sạch + Báo cáo làm sạch |
| **Ghi vào** | Google Sheet: `Clean Keywords Tab` |

**Node 1 — `@seo-keyword-clustering`**
| | |
|-|-|
| **Loại node** | AI Agent |
| **Input** | Bảng từ khóa sạch từ Node 0 |
| **Nhiệm vụ** | Gán mã Hành vi Micro M1.1–M7.3 · Nhãn `[TXN]` → M4/M5 · `[LOCAL]` → cluster địa phương |
| **Output** | Master Keyword Tracker đủ Cột 1–2–4–8–12 |
| **Ghi vào** | Google Sheet: `Master Keyword Tracker` |

---

### PHASE 2 — Xây Cấu trúc (Chạy 1 lần)

**Node 2A — `@seo-aeo-content-cluster` (Cluster & ID)**
| | |
|-|-|
| **Loại node** | AI Agent |
| **Input** | Master Keyword Tracker |
| **Nhiệm vụ** | Gom cluster · Sinh Mã ID (`M4.2-P01`) · Gán Priority P1/P2/P3 |
| **Output** | Danh sách ID bài viết đã có Priority |
| **Ghi vào** | Master Tracker Cột 3 (Mã ID) + Cột 11 (Priority) |

**Node 2B — `@seo-aeo-internal-linking` (URL Map)**
| | |
|-|-|
| **Loại node** | AI Agent |
| **Input** | Danh sách Mã ID từ 2A |
| **Nhiệm vụ** | Gán URL thực tế · Vẽ 3 Internal Link cho mỗi bài · Định tuyến Link Juice |
| **Output** | Sitemap Architecture Tracker hoàn chỉnh |
| **Ghi vào** | Google Sheet: `Sitemap Tracker` |

**Node 2C — `@seo-aeo-content-cluster` (Content Gap)**
| | |
|-|-|
| **Loại node** | AI Agent |
| **Input** | Sitemap Tracker + cấu trúc đối thủ |
| **Nhiệm vụ** | Tìm AEO Gap · Đề xuất bài Vệ tinh bổ sung |
| **Output** | Sitemap Tracker bổ sung ID mới (nếu phát hiện Gap) |

---

### PHASE 3 — Sản xuất Nội dung (Loop mỗi bài)

> n8n dùng `Loop Over Items` node để lặp qua từng Mã ID, **theo thứ tự Priority P1 → P2 → P3**.

**Bước 3A — Song song (Parallel Branch trong n8n)**

| Node | Skill | Cột điền vào Brief |
|------|-------|-------------------|
| 3A-1 | `@seo-aeo-content-cluster` | Cột 5 (Title/Meta) · Cột 6 (H1-H3 từ SERP) · Cột 7 (AEO Outline) · Cột 10 (Schema) |
| 3A-2 | `@seo-aeo-keyword-research` | Cột 8 (AEO mở rộng PAA · Voice Search) |
| 3A-3 | `@seo-content-researcher` | Cột 9 (URL nguồn thực để Writer đọc) |

> n8n `Merge Node` gộp kết quả 3 nhánh lại → Brief đủ Cột 5–11 trước khi chuyển 3B.
> Cột 11 (Internal Links) được kéo tự động từ Sitemap Tracker.

**Bước 3B — Viết bài**
| | |
|-|-|
| **Loại node** | AI Agent với `if` condition |
| **Điều kiện** | Nếu Hành vi Micro = M4.x / M5.x → dùng `@seo-aeo-landing-page-writer` · Còn lại → `@seo-aeo-blog-writer` |
| **Input** | Content Production Brief đầy đủ |
| **Nhiệm vụ** | Đọc H-structure · Dùng AEO PAA (Cột 8) viết FAQ · Vào URL nguồn (Cột 9) rút Fact · Gài Internal Link |
| **Output** | Google Docs bản thảo · Link điền vào Cột 12 |

**Bước 3C — Schema + QA**
| Node | Skill | Nhiệm vụ |
|------|-------|---------|
| 3C-1 | `@seo-aeo-schema-generator` | Sinh JSON-LD (Article/Product/FAQ/HowTo) từ nội dung bản thảo |
| 3C-2 | `@seo-aeo-content-quality-auditor` | Chấm điểm 0–100 theo 6 hạng mục |

**QA Gate (n8n `If` node):**
```
Điểm >= 80 → Cập nhật Status = "Published" → Kết thúc loop bài này
Điểm < 80  → Gửi danh sách lỗi → Trả về Node 3B → Viết lại
             (Tối đa 2 lần retry, sau đó flag "QA Failed" cho người review)
```

---

### PHASE 4 — GEO Audit (Tùy chọn)

| | |
|-|-|
| **n8n Node** | `Schedule Trigger` (14 ngày sau ngày Published) |
| **Skill** | `@seo-geo` |
| **Input** | URL bài viết đã Published |
| **Output** | Báo cáo GEO Readiness · Điểm theo từng AI platform · Top 5 cải tiến |

---

## NHÂN SỰ & ĐIỂM CHẠM CON NGƯỜI

| Giai đoạn | Con người làm gì |
|-----------|-----------------|
| **Đầu vào** | Thả file từ khóa thô + điền: Tên ngành · Thương hiệu · Địa danh |
| **Brief (Cột 1–4)** | Xác nhận Hành vi Micro · Mã ID · Ngành · Nguồn gốc bài (AI suy luận / Nghiên cứu thực) |
| **QA Failed** | Review và hướng dẫn sửa khi bài bị reject quá 2 lần |
| **Publish thực tế** | Copy bản thảo từ Google Docs lên CMS (WordPress/Webflow...) |

> **Mục tiêu:** Con người chỉ chạm 2 lần — đầu vào và publish. Phần còn lại AI + n8n tự vận hành.

---

## THỐNG KÊ NODE n8n

| Phase | Số Node | Loại |
|-------|---------|------|
| Trigger | 1 | Webhook / Drive Watch |
| Phase 1 | 2 | AI Agent |
| Phase 2 | 3 | AI Agent |
| Phase 3 (mỗi bài) | 6 + 1 Merge + 1 If | AI Agent + Logic |
| Phase 4 | 1 (Scheduled) | AI Agent |
| **Tổng cộng** | **~14 nodes** | |
