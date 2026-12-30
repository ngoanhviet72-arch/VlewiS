[README.md](https://github.com/user-attachments/files/37017190/README.md)
# VlewiS — bio page + hiệu ứng động

Trang cá nhân 1 file (`index.html`), đã thêm 6 hiệu ứng nền vẽ bằng Canvas:
mưa, tuyết, sao băng, lá rơi, hoa anh đào, galaxy (bật/tắt, chọn nhiều cùng lúc).

## 1. Đưa lên GitHub Pages (miễn phí, ~2 phút)

1. Tạo repo mới trên GitHub, ví dụ `vlewis` — để **Public**.
2. Upload `index.html` (kéo-thả vào repo → *Add file* → *Upload files* → Commit).
3. Vào **Settings → Pages**:
   - *Source*: `Deploy from a branch`
   - *Branch*: `main` / thư mục `/ (root)` → **Save**
4. Đợi ~1 phút, web lên tại: `https://<username>.github.io/vlewis/`
   (muốn đường dẫn gốc `https://<username>.github.io/` thì đặt tên repo là `<username>.github.io`)

## 2. Ảnh đại diện / ảnh bìa

Trong `index.html` có các chỗ `src="avatar.jpg"` ... — upload ảnh cùng thư mục,
giữ đúng tên file, hoặc sửa lại đường dẫn trong file.

## 3. Nút cài đặt hiệu ứng

Trên thanh trên cùng có nút ⚙ (bánh răng) → mở bảng:
- Bật/tắt hiệu ứng
- Chọn hiệu ứng (chọn được nhiều cái cùng lúc)
- Mật độ (0.3× – 2×) và Tốc độ (0.2× – 2.5×)
- Nút "Mặc định" để reset

Cài đặt được lưu vào `localStorage` của trình duyệt nên lần sau vào vẫn giữ nguyên.
Tôn trọng `prefers-reduced-motion` (máy bật giảm chuyển động → tự tắt).
