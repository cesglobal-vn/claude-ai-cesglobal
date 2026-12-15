# Làm chủ Claude AI cho công việc thật - Tài liệu khóa học

> **Workbook trực tuyến (mở là dùng ngay):** https://cesglobal-vn.github.io/claude-ai-cesglobal/

Kho tài liệu chính thức cho khóa đào tạo **"Làm chủ Claude AI cho công việc thật"** của **CES Global**: giáo án từng bước, workbook tương tác cho học viên, khung chương trình và bộ file demo dùng để thực hành.

> Khóa 6 buổi x 2.5 giờ (15 giờ thực chiến). Dành cho dân văn phòng, quản lý, freelancer, chủ SME - **không yêu cầu nền tảng lập trình**.

---

## Nội dung khóa học (6 buổi)

| Buổi | Chủ đề | Môi trường | Sản phẩm mang về |
|:---:|---|:---:|---|
| 1 | Làm quen & thiết lập trợ lý Claude cá nhân hóa | Web | 1 Trợ lý Claude nạp sẵn tài liệu, văn phong, SOP của bạn |
| 2 | Tạo công cụ làm việc tương tác bằng Artifacts | Web | 1 Web App / bảng tính tương tác có link chia sẻ |
| 3 | Kết nối Claude với dữ liệu thật (Connectors) | Web | 1 Báo cáo tự động đọc từ Google Drive / Sheets / Gmail |
| 4 | Cho Claude làm việc trên máy tính (Claude Code) | Local | Claude Code hoàn chỉnh + xử lý file hàng loạt |
| 5 | Đóng gói Skill & tạo Agent chuyên vai | Local | 1 Skill quy trình chuẩn + 1 Agent chuyên trách |
| 6 | Làm video giới thiệu & landing page doanh nghiệp | Local + Web | 1 Video giới thiệu 45 giây + 1 Landing page trên Vercel có form đổ về Google Sheets |

Chi tiết đầy đủ: xem [`docs/khung-chuong-trinh-6-buoi.md`](docs/khung-chuong-trinh-6-buoi.md).

---

## Cấu trúc thư mục

```
claude-ai/
├── buoi-01-thiet-lap-bao-mat-va-dung-tro-ly-claude-chuyen-viec.md        # Giáo án buổi 01
├── buoi-02-tao-cong-cu-lam-viec-tuong-tac-bang-claude-artifacts.md       # Giáo án buổi 02
├── buoi-03-ket-noi-du-lieu-dam-may-mcp-dashboard-tu-google-sheets.md     # Giáo án buổi 03
├── buoi-04-claude-code-desktop-chuan-hoa-khong-gian-lam-viec.md          # Giáo án buổi 04
├── buoi-05-dong-goi-skill-va-tao-agent-chuyen-vai-tu-dong.md             # Giáo án buổi 05
├── buoi-06-lam-video-gioi-thieu-va-landing-page-doanh-nghiep-bang-claude.md # Giáo án buổi 06
├── index.html                      # Trang gốc GitHub Pages, tự chuyển sang workbook.html
├── workbook.html                   # Tab "Bài học": workbook tương tác 6 buổi (mở bằng trình duyệt)
├── prompts.html                    # Tab "Prompt": toàn bộ prompt theo buổi, mã B1-03 = buổi 1, prompt thứ 3
├── slides.html                     # Tab "Slide": trang chọn slide 6 buổi
├── slides/
│   ├── buoi-1.html ... buoi-6.html # Slide từng buổi, giao diện sáng tông Claude, prompt có nút Sao chép
│   └── slide-buoi-01.html          # Slide buổi 01 bản cũ
├── _nguon/                         # Nguồn dựng tab Prompt và Slide, chỉ có ở máy giảng viên (xem mục "Dựng lại web")
├── docs/
│   ├── khung-chuong-trinh-6-buoi.md # Khung chương trình đầy đủ 6 buổi
│   └── course-outline-source.md     # Bản outline nguồn (tham chiếu khi soạn bài)
├── demo-files/
│   ├── buoi-01/                     # File demo buổi 01 (hợp đồng, bảng giá, quy chế chiết khấu...)
│   ├── buoi-02/                     # File demo buổi 02 (Excel chấm điểm Lead B2B, Word kế hoạch onboarding HR...)
│   ├── buoi-03/                     # File demo buổi 03 (Demo 1 Dashboard 1 sheet, Demo 2 Database 4 sheet)
│   └── buoi-04/                     # File demo buổi 04 (Thư mục hồ sơ dự án NovaTech: hợp đồng, bảng kê, mẫu biên bản)
└── scripts/
    ├── generate_demo_files_buoi02.py # Script sinh dữ liệu mẫu buổi 02
    └── logo_b64.txt                 # Logo CES (base64) dùng khi dựng lại workbook
```

---

## Hướng dẫn sử dụng

### Dành cho học viên

1. **Mở workbook:** Tải file [`workbook.html`](workbook.html) về máy rồi mở bằng trình duyệt (Chrome, Edge, Safari...). Đây là bản workbook tương tác của buổi 01, đọc và làm theo trực tiếp, không cần cài đặt gì thêm.
2. **Lấy file thực hành:** Dùng các file trong [`demo-files/buoi-01/`](demo-files/buoi-01) làm dữ liệu thực hành cho các bài tập trong buổi (hợp đồng, bảng giá, quy chế chiết khấu... của công ty giả định NovaTech).
3. **Nguyên tắc học:** Ưu tiên làm trên **tài liệu và dữ liệu công việc thật của chính bạn**. File demo chỉ để tập khi bạn chưa có sẵn dữ liệu.

### Dành cho giảng viên / trợ giảng

- Dùng [`buoi-01-thiet-lap-bao-mat-va-dung-tro-ly-claude-chuyen-viec.md`](buoi-01-thiet-lap-bao-mat-va-dung-tro-ly-claude-chuyen-viec.md) làm **giáo án bám giảng**: nội dung chia theo Phần, mỗi thao tác có bước đánh số và khối thực hành (thẻ `<details>` bấm để mở).
- Dùng [`slides/slide-buoi-01.html`](slides/slide-buoi-01.html) để **trình chiếu tại lớp**: mở bằng trình duyệt và chiếu toàn màn hình.
- Dùng [`docs/khung-chuong-trinh-6-buoi.md`](docs/khung-chuong-trinh-6-buoi.md) để nắm mạch năng lực xuyên suốt 6 buổi và sản phẩm đầu ra từng buổi.
- File demo trong `demo-files/buoi-01/` dùng để phát cho học viên chưa mang dữ liệu thật.

---

## Dựng lại web (Bài học | Prompt | Slide)

Chạy ở thư mục gốc khóa, sau mỗi lần sửa `workbook.html` hoặc file slide:

```
python _nguon/build_slides.py
python _nguon/build_trang_prompt_va_menu.py
```

- Prompt chỉ có một nguồn là `workbook.html`. Mã prompt tự đánh theo thứ tự xuất hiện trong buổi; xem danh sách mã: `python _nguon/doc_prompt_tu_workbook.py`.
- `build_slides.py` dựng `slides/buoi-N.html` và trang chọn `slides.html`. Slide buổi N viết ở `_nguon/slides-buoi-0N.md` (cú pháp giống web workshop khóa 07: `--- cover`, `--- section | NHÃN`, `kick:`, `# tiêu đề`, `- `, `1. `, `| bảng |`, `+ thẻ | mô tả`, `!note`, `!warn`, `!fig hinh.svg`, `!prompt B1-03 | ghi chú`).
- `build_trang_prompt_va_menu.py` chèn menu và nút "Mở slide buổi N" vào `workbook.html` giữa các dấu `<!-- web-menu:... -->`, chạy lại không bị lặp.
- Hình minh họa (`_nguon/hinh/`) và logo (`_nguon/logo/`: ngôi sao Claude, logo CES) nhúng thẳng vào file slide.

---

## Yêu cầu

- **Tài khoản Claude** (claude.ai) - buổi 1-3 làm trên web.
- **Trình duyệt hiện đại** để mở `workbook.html`.
- Buổi 4-6 cần cài **Claude Code** trên máy (có trợ giảng hướng dẫn 1-1 tại lớp).

---

## Ghi chú kỹ thuật

- `workbook.html` là file HTML tự chứa (standalone), chỉ tải font từ Google Fonts khi có mạng; không mạng vẫn đọc được với font dự phòng.
- Các script Python dùng để dựng lại `workbook.html` và sinh file demo là công cụ build cục bộ, **không đưa vào repo** (đã loại qua `.gitignore`). Bản tài liệu đã render sẵn (`workbook.html`, `demo-files/`) là thứ dùng trực tiếp.

---

## Bản quyền

(C) CES Global. Tài liệu phục vụ học viên khóa "Làm chủ Claude AI cho công việc thật". Vui lòng không phát tán ngoài phạm vi khóa học khi chưa được phép.
