# Call Chat Contact Button

Plugin WordPress hiển thị nút gọi điện và chat cố định trên website (Call, Zalo, Contact).

## 🚀 Tính năng

- 📞 Nút gọi điện nhanh
- 💬 Zalo, Contact
- 🎨 Tuỳ chỉnh giao diện
- 📍 Hiển thị cố định trên website
- 🌍 Hỗ trợ đa ngôn ngữ (i18n)
- ⚡ Nhẹ, dễ mở rộng

## 📂 Cấu trúc thư mục

call-chat-contact-button/
│
├── assets/
│ ├── css/
│ ├── js/
│ └── images/
│
├── includes/
│ └── setting.php
│
├── languages/
│ ├── call-chat-contact-button.pot
│ ├── call-chat-contact-button-vi.po
│ └── call-chat-contact-button-vi.mo
│
├── call-chat-contact-button.php
├── uninstall.php
├── readme.txt
└── readme.md


## ⚙️ Cài đặt

1. Upload plugin vào thư mục `/wp-content/plugins/`
2. Kích hoạt plugin trong Admin
3. Vào trang cài đặt để cấu hình thông tin liên hệ

## 🌐 Đa ngôn ngữ

Plugin hỗ trợ chuẩn WordPress i18n:

- File `.pot` dùng để dịch
- File `.po` / `.mo` cho từng ngôn ngữ
- Text domain: `call-chat-contact-button`

## 🧹 Gỡ cài đặt

Khi xoá plugin:
- Các tuỳ chọn được dọn dẹp trong `uninstall.php`
- Không để lại dữ liệu rác trong database