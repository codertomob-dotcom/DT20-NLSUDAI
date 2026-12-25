# Website Đề tài 20 (SS0020) – Ứng dụng AI Hỗ trợ Xây dựng Tài liệu Hướng dẫn Công việc

Phiên bản nâng cấp toàn diện giao diện, hoạt ảnh, nội dung và công cụ tương tác cho trang GitHub Pages:
**https://codertomob-dotcom.github.io/-T20_NLS-UDAI/**

---

## Cấu trúc thư mục

- `index.html` — Cấu trúc trang chính chuẩn ngữ nghĩa & SEO
- `styles.css` — Hệ thống giao diện, hoạt ảnh cuộn trang, glassmorphism, bản vẽ A4 NĐ 30 và sửa triệt để lỗi tràn ngang trên di động
- `app.js` — Dữ liệu gốc từ báo cáo/Excel/PPTX/minh chứng, 4 biểu đồ Chart.js và toàn bộ tương tác
- `assets/` — Logo ĐH Bạc Liêu đã tối ưu, `favicon.png`, và 06 hình minh chứng 300 DPI nén WebP sắc nét
- `files/` — 07 tệp hồ sơ & sản phẩm gốc trích xuất từ `SS0020_DT20_BuiLeTrungTien_20DCNPM.zip` (tất cả đều dưới giới hạn 25 MB của GitHub)
- `single_file_upload/index.html` — Bản dự phòng gói gọn 1 tệp duy nhất (đã nhúng sẵn CSS, JS và ảnh base64)

---

## Cách cập nhật lên GitHub Pages

### Cách 1 (Khuyên dùng – Đầy đủ tính năng tải tệp gốc `.docx` / `.xlsx` / `.pptx`)
1. Mở repository trên GitHub: `https://github.com/codertomob-dotcom/-T20_NLS-UDAI`
2. Chọn **Add file → Upload files**.
3. Kéo thả toàn bộ: `index.html`, `styles.css`, `app.js`, thư mục `assets/`, và thư mục `files/` vào khung tải lên.
4. Nhấn **Commit changes**.
5. Đợi khoảng 1–2 phút để GitHub Pages tự động xuất bản phiên bản mới.

### Cách 2 (Siêu nhanh – Chỉ tải 1 tệp `index.html`)
- Kéo thả riêng tệp `single_file_upload/index.html` vào thư mục gốc của repository để thay thế `index.html` cũ.
- *(Lưu ý: Với Cách 2, các nút tải trực tiếp `.docx`/`.xlsx`/`.pptx` vẫn cần thư mục `files/` trên GitHub thì mới tải được).*

---

## Các nâng cấp chính đã thực hiện

1. **Hiệu ứng & Hoạt ảnh mượt mà:**
   - Nền hero dạng aurora-blueprint với các quầng sáng trôi nhẹ (`@keyframes floatOrb`) và thẻ kính KPI có hiệu ứng ánh sáng chạy theo chuột + đếm số động (`count-up`).
   - Thanh tiến độ đọc trang ở header, `scroll-spy` tự đánh dấu mục đang xem, hiệu ứng xuất hiện khi cuộn (`IntersectionObserver`), chuyển tab/bảng mượt mà và hỗ trợ `prefers-reduced-motion`.
   - Khắc phục hoàn toàn lỗi **tràn thanh cuộn ngang trên di động**, **tab sản phẩm số 5 bị rớt dòng lẻ** trên màn hình 1440px và **cắt chữ tiêu đề header** trên 375px.
2. **Bổ sung nội dung & công cụ tương tác mới từ tệp đính kèm:**
   - **Quy trình 05 bước công nghệ số & AI** kèm 04 nhóm công cụ và vòng lặp kiểm chứng `Bước 3 → Bước 2`.
   - **Biểu đồ đánh giá thử nghiệm người dùng (`n = 15`)** từ `Sheet 3_DanhGia_SanPham` (`8,85/10`, 40% Xuất sắc, 60% Tốt).
   - **Phòng thí nghiệm Prompt đa vòng (03 vòng Trước → Sau)** dựa trên Hồ sơ Minh chứng Ứng dụng AI.
   - **Lưu đồ tương tác SOP-HC-01** (nhánh Hỏa tốc ≤ 01 giờ nhấp nháy nổi bật) + nút mở toàn bộ Ma trận RACI 5×4.
   - **Bản vẽ thể thức A4 tương tác (NĐ 30/2020/NĐ-CP)** + **Công cụ tạo tên tệp không dấu chuẩn TT 02/2019/TT-BNV** có nút sao chép nhanh.
   - **Khám phá 06 trang tính Excel & công thức thực tế** + thanh tiến độ trực quan trên Sổ điều phối 15 văn bản SLA.
   - **Trình xem nhanh 15 Slide đào tạo** + **Kho Google Drive 06 nhánh** + **Thư viện 06 hình minh chứng 300 DPI** có hộp phóng to Lightbox.
   - Khối **03 rủi ro cần kiểm soát & 03 kiến nghị mở rộng** (NotebookLM/RAG, rà soát 06 tháng) và **Trung tâm tải 07 tệp hồ sơ gốc**.
