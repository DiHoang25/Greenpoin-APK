# Greenpoint APK Download v2

Trang tĩnh để gửi giảng viên link tải APK ngắn gọn và chuyên nghiệp.

## File trong thư mục

- index.html
- .gitignore
- README.md

## Cách đẩy lên repo mới

1. Tạo repo mới trên GitHub, ví dụ: greenpoint-apk-download-v2.
2. Mở terminal tại thư mục này.
3. Chạy các lệnh git trong phần bên dưới.

## Lệnh git mẫu

```bash
git init
git add .
git commit -m "init apk download landing page"
git branch -M main
git remote add origin <GITHUB_REPO_URL>
git push -u origin main
```

## Deploy Vercel

1. Vào Vercel -> New Project.
2. Import repo vừa tạo.
3. Deploy (không cần config đặc biệt cho trang static).

## Cập nhật khi có APK mới

Trong index.html, thay URL APK ở 3 chỗ:

- src của QR code
- href của nút Tải APK
- text link trong div `linkbox`
