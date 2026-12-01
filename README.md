# jarvis-app

Trang chủ và chính sách quyền riêng tư công khai cho OAuth app "Jarvis" trên Google Cloud. Google yêu cầu hai URL này để chuyển app sang *In production* (refresh token không bị thu hồi sau 7 ngày như khi để *Testing*).

Repo này chỉ chứa trang tĩnh. Code Jarvis nằm ở repo riêng, không đưa lên đây.

## Đưa lên GitHub Pages

1. Tạo repo **public** trên GitHub, ví dụ `jarvis-app` (không tick tạo README).
2. Push:

   ```bash
   git remote add origin git@github.com:<user>/jarvis-app.git
   git push -u origin main
   ```

3. **Settings → Pages → Build and deployment**: Source **Deploy from a branch**, branch `main`, thư mục `/ (root)` → **Save**. Đợi 1–2 phút.
4. Kiểm tra mở được:
   - `https://<user>.github.io/jarvis-app/`
   - `https://<user>.github.io/jarvis-app/privacy.html`

## Điền vào Google Auth Platform

- **Branding**: App home page = URL trang chủ; Application privacy policy link = URL `privacy.html`; **Authorized domains** thêm `<user>.github.io` → **Save**.
- **Audience** → **Publish app** → xác nhận. Trạng thái chuyển sang *In production*.
- Không cần gửi app cho Google duyệt: chỉ một người dùng. Lúc kết nối vẫn hiện "Google hasn't verified this app" → **Advanced → Go to …**.

## Khi Jarvis đổi cách dùng dữ liệu Google

Sửa `privacy.html` cho khớp (thêm / bớt scope, thêm nơi lưu, thêm bên nhận dữ liệu) và đổi ngày hiệu lực.
