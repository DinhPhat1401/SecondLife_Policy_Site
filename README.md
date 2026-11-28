# SecondLife — Cổng Quy chế Hoạt động & Chính sách Sử dụng (Hugo + GitHub Pages)

Dự án trang web tĩnh xây dựng bằng **Hugo** dùng để công bố **Quy chế Hoạt động và Chính sách Sử dụng Nền tảng SecondLife** (`/`) và **Chính sách Bảo mật Dữ liệu Cá nhân** (`/privacy/`) lên **GitHub Pages**.

## 1. Cấu trúc thư mục
- `hugo.toml`: Cấu hình Hugo (ngôn ngữ tiếng Việt, mục lục tự động).
- `content/_index.md`: Toàn văn Quy chế Hoạt động (Điều 1 – Điều 10), kèm alias `/terms/` và `/terms-of-service/`.
- `content/privacy/_index.md`: Trang Chính sách Bảo mật Dữ liệu Cá nhân (`/privacy/`).
- `layouts/`: Giao diện responsive tự chủ (không phụ thuộc theme submodule), có mục lục cố định bên trái và hỗ trợ In / Lưu PDF.
- `.github/workflows/hugo.yaml`: Workflow GitHub Actions tự động build và deploy lên GitHub Pages khi push nhánh `main`.

## 2. Chạy xem trước ở máy local
```bash
hugo server -D
```
Mở trình duyệt tại `http://localhost:1313`.

## 3. Đưa lên GitHub Pages
1. Tạo một repository mới trên GitHub (ví dụ: `secondlife-policy`).
2. Trong thư mục `SecondLife_Policy_Site`, khởi tạo Git và push lên nhánh `main`:
   ```bash
   git init
   git add .
   git commit -m "Initial Hugo policy site for SecondLife"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPO_NAME>.git
   git push -u origin main
   ```
3. Trên GitHub, vào **Settings -> Pages -> Build and deployment -> Source**, chọn **GitHub Actions**.
4. Chờ workflow **Deploy Hugo site to GitHub Pages** chạy xong (~1 phút). Link công khai sẽ có dạng:
   - Quy chế & Điều khoản: `https://<USERNAME>.github.io/<REPO_NAME>/` (hoặc `/terms/`)
   - Chính sách bảo mật: `https://<USERNAME>.github.io/<REPO_NAME>/privacy/`
"# SecondLife_Policy_Site" 
