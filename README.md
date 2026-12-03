# Báo cáo bất thường LQC

Web app (cài được như phần mềm trên điện thoại) để ghi nhận và báo cáo bất thường của LQC toàn xưởng. Chạy hoàn toàn trên trình duyệt, không cần máy chủ.

## Đưa lên GitHub Pages

1. Vào github.com, đăng nhập, bấm **New repository**, đặt tên (ví dụ `bat-thuong-lqc`), chọn **Public**, bấm **Create repository**.
2. Trong repo vừa tạo, bấm **Add file > Upload files**, kéo thả (hoặc chọn) đủ các file sau rồi bấm **Commit changes**:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `.nojekyll` (không bắt buộc)
3. Vào **Settings > Pages**. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**, **Branch: main**, thư mục **/ (root)**, bấm **Save**.
4. Chờ 1 đến 2 phút. Địa chỉ app sẽ là `https://<tên-tài-khoản>.github.io/<tên-repo>/`

## Cài vào điện thoại Android

Mở địa chỉ ở trên bằng Chrome, bấm dấu ba chấm, chọn **Cài đặt ứng dụng** (hoặc **Thêm vào Màn hình chính**). App sẽ có biểu tượng riêng, mở toàn màn hình như phần mềm và vẫn dùng được khi mất mạng.

## Cập nhật phiên bản mới

1. Thay file `index.html` mới trong repo (Upload files, ghi đè).
2. Mở file `sw.js`, tăng số ở dòng `var CACHE='bat-thuong-lqc-v1'` (v1 thành v2, v3...) rồi Commit.
3. Mở lại app trên điện thoại, đóng hẳn rồi mở lần nữa là có bản mới.

## Lưu ý về dữ liệu

- Dữ liệu lưu trong trình duyệt của từng máy (localStorage), mỗi máy có dữ liệu riêng và không tự đồng bộ.
- Xóa dữ liệu trình duyệt hoặc gỡ app sẽ mất dữ liệu, nên thỉnh thoảng bấm nút **CSV** để lưu bản sao.
- Dữ liệu ở địa chỉ khác (ví dụ link claude.ai) không tự chuyển sang địa chỉ github.io.
