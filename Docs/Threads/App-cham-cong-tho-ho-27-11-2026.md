# Nén thread "App chấm công thợ hồ" — 27/11/2026

> Thread gốc: 12/10/2026 (đã resolved). Nén ngày 27/11/2026, máy A (DESKTOP-NMVH36S).
> Thread mới cùng tên: đọc file này trước, rồi đọc `D:\Ai_Plc\Dmaster\projects\Cham_cong_tho_ho\MEMORY.md` và `CLAUDE.md` trong repo.

## 1. Mục tiêu, dự án, đường dẫn, git
- Mục tiêu: web app chấm công thợ hồ chạy trên điện thoại ở công trường, **anh cai chấm cho cả đội trên 1 máy**, chữ to, ít bấm, tiếng Việt, ưu tiên iPhone.
- Repo: `github.com/thanhduy81988-cyber/cham_cong_tho_ho`
  - `main` = `f29d5a4` (chỉ README).
  - Nhánh app: `claude/cham-cong-app-2miqgi`, commit mới nhất **`8df3f7d`** "Làm lại app theo ảnh mẫu (bản 2), đồ họa mới" (12/10/2026).
  - **Draft PR #1** (`claude/cham-cong-app-2miqgi` → `main`): còn mở, chưa merge (kiểm tra 27/11/2026).
- Thư mục trên máy: `D:\Ai_Plc\Cham_cong_tho_ho` (14 file chép từ repo, **không phải bản git**).
- File chung của project trên Claude: `/mnt/project-files/cham-cong/` (CLAUDE.md, MEMORY.md, `app-mau-tham-khao.md` = danh mục ~20 ảnh app mẫu, `anh-ban-2/` ảnh chụp bản 2, `bang-luong-mau.xlsx`, ảnh bản 1 `s2-cham.png`, `s4-bao.png`).
- Ghi nhớ trên máy: `D:\Ai_Plc\Dmaster\projects\Cham_cong_tho_ho\MEMORY.md`, `CONTEXT.md`.

## 2. Quy trình / công nghệ đã chốt
- HTML + CSS + JS thuần, không framework, không build, không thư viện ngoài. Không máy chủ.
- Dữ liệu `localStorage` khóa `chamcong_thoho_v2` (bản 1: `chamcong_thoho_v1`, `migrateV1()` tự chuyển). Sao lưu / khôi phục file JSON.
- Offline nhờ `sw.js` (**đổi `CACHE` khi thêm/đổi file**, đang `chamcong-v3`); cài màn hình chính nhờ `manifest.webmanifest` + icon PNG 180px.
- File: `index.html`, `style.css`, `app.js` (toàn bộ logic, router `#/...`), `lunar.js` (âm lịch), `xlsx.js` (tự tạo .xlsx), `sw.js`, manifest, icon.
- Kiểm thử: `python3 -m http.server 8000`, mở khung điện thoại 390px (Chromium giả lập iPhone 13). Console có `window.__app` (`statOf`, `jobStats`, `db`, `migrateV1`).
- Cách tính: tiền công = (công + nghỉ có lương) × lương ngày; tổng lương = tiền công + tăng ca + phụ cấp; chưa thanh toán = tổng − ứng − trừ − đã trả; tăng ca theo giờ × otRate (trống = lương ngày ÷ 8); lợi nhuận = thu − (tổng lương − trừ) − chi khác.
- Bẫy iPhone: Safari xóa localStorage sau 7 ngày không mở nếu chưa "Thêm vào MH chính" (app có nhắc + `navigator.storage.persist()`); ô nhập ≥ 16px; xuất file qua `navigator.share`.
- Mỗi thay đổi: làm trên nhánh, mở PR để anh duyệt (anh chọn "Mở PR để duyệt").

## 3. Việc đã làm
- 12/10: Bản 1 (chấm theo ngày + tăng ca, ứng tiền, bảng lương tuần/tháng, Excel 3 trang, nhiều thợ / công trình, sao lưu, offline). Commit `eb42c59`.
- 12/10: Tạo `CLAUDE.md` + `MEMORY.md` trong repo (`c2fcb36`, `d4e2caa`). Tạo `main` chỉ README, mở draft PR #1.
- 12/10: Tối ưu iPhone: icon PNG, hướng dẫn Thêm vào MH chính, giữ dữ liệu lâu dài, xuất qua Chia sẻ (`0bf6c68`).
- 12/10: Anh gửi ~20 ảnh app mẫu → ghi danh mục `app-mau-tham-khao.md`.
- 12/10: **Bản 2** làm lại toàn bộ theo ảnh mẫu, màu xanh: trang chủ thẻ công việc + âm lịch, chi tiết công việc (tab Chấm công / Tổng quan), từng thợ (ứng, tăng ca, phụ cấp, trừ, thanh toán, lịch, phiếu lương), quản lý nhân viên, bảng lương tháng + Thanh toán lương, tổng quan khoảng ngày, lợi nhuận, xuất Excel, Cá nhân (`8df3f7d`). Thử giả lập iPhone 13: số tiền khớp, Excel mở được.

## 4. Đang dở + bước tiếp theo
- **Anh**: duyệt / Merge draft PR #1 → bật GitHub Pages cho `main` → link `thanhduy81988-cyber.github.io/cham_cong_tho_ho` → thử trên iPhone thật.
- **Claude**: sửa theo góp ý sau khi anh thử trên iPhone thật.
- Câu hỏi còn chờ anh:
  - Có cần app trên App Store không (phải viết lại, cần Mac + Apple Developer 99 USD/năm)?
  - Goal project còn 2 chỗ ngoặc vuông `[… | …]` chưa sửa (đã chốt: anh cai chấm cả đội; chấm theo ngày + tăng ca).

## 5. Quy tắc anh dặn
- Trả lời và viết giao diện bằng tiếng Việt.
- Hỏi anh trước khi đổi công nghệ hoặc cấu trúc dữ liệu.
- Lưu dữ liệu trong điện thoại (anh chọn 12/10); bỏ thợ tự chấm, QR, trợ lý, thông báo (cần máy chủ) — muốn thêm phải hỏi trước.
- Làm theo ảnh mẫu, chỉ làm đẹp đồ họa (anh chốt 12/10, thay quyết định "giữ nguyên giao diện").
- Chỉ sửa trong `D:\Ai_Plc\Dmaster` và `D:\Ai_Plc\Cham_cong_tho_ho`. MEMORY của project để trong Dmaster.
- Cập nhật MEMORY.md sau mỗi việc, không cần nhắc.
