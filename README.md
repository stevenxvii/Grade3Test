# Ôn tập Tiếng Anh tiểu học

App ôn tập và trắc nghiệm tiếng Anh chạy trên GitHub Pages. Trang tĩnh, không có server, không có API key.

Bộ đề "Lớp 3 – HK1" có sẵn trong `index.html`. Các bộ đề khác đặt trong thư mục `sets/`, mỗi bộ là một file `.json`.

## Bật GitHub Pages (làm một lần)

1. Tạo repo **public**, ví dụ `on-tap-tieng-anh`, rồi đẩy toàn bộ thư mục này lên nhánh `main`.
2. Vào **Settings › Pages**. Ở Source chọn **Deploy from a branch**, Branch chọn `main`, thư mục `/ (root)`, rồi bấm Save.
3. Sau khoảng 1 phút, trang chạy ở `https://<tên-github>.github.io/on-tap-tieng-anh/`.

## Thêm bộ đề mới

1. Mở app trên claude.ai, bấm **+ Thêm bộ đề từ file**, chọn file đề rồi kiểm tra đáp án và bấm **Lưu bộ đề**.
2. Bấm **Xuất JSON cho GitHub**, rồi bấm **Copy nội dung**.
3. Trên GitHub, mở thư mục `sets/`, chọn **Add file › Create new file**. Đặt tên file đúng như app gợi ý (ví dụ `lop-3-giua-ky-2.json`), dán nội dung vào và bấm **Commit**.
4. Đợi khoảng 1 phút rồi tải lại trang. Bộ đề mới tự hiện ra.

Muốn xóa bộ đề nào thì xóa file `.json` tương ứng trong `sets/`.

## Ghi chú

- Trên `*.github.io`, app tự liệt kê các file trong `sets/` qua GitHub API, nên **không cần sửa `sets/index.json`**.
- Chỉ khi dùng tên miền riêng mới cần ghi tên các file vào `sets/index.json`, ví dụ `["lop-3-giua-ky-2.json"]`.
- Nút "Thêm bộ đề từ file" chỉ hiện khi mở app trên claude.ai. Trên GitHub Pages, app chỉ đọc bộ đề.
- Phát âm dùng giọng đọc có sẵn của trình duyệt hoặc điện thoại.
