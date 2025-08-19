mybookstore/
├── mybookstore/              # Thư mục cấu hình Project
│   ├── __init__.py           # Đánh dấu đây là một Python package
│   ├── asgi.py               # Cấu hình cho server bất đồng bộ (cho deployment)
│   ├── settings.py           # File cài đặt quan trọng nhất: database, apps, static...
│   ├── urls.py               # File URL tổng của toàn bộ dự án (bộ định tuyến chính)
│   └── wsgi.py               # Cấu hình cho server đồng bộ (cho deployment)
│
├── store/                    # App chính xử lý logic của cửa hàng sách
│   ├── migrations/           # Chứa các file "lịch sử thay đổi" của database
│   │   ├── 0001_initial.py   # File migration đầu tiên được tạo tự động
│   │   └── __init__.py
│   ├── __init__.py           # Đánh dấu đây là một Python package
│   ├── admin.py              # Đăng ký models để hiển thị trên trang Admin
│   ├── apps.py               # Cấu hình của riêng app 'store'
│   ├── models.py             # Nơi định nghĩa các bảng CSDL (Book, Order, OrderItem)
│   ├── tests.py              # Nơi viết các bài test cho app
│   ├── urls.py               # File URL của riêng app 'store' (bộ định tuyến con)
│   └── views.py              # Nơi chứa logic, "bộ não" xử lý yêu cầu và trả về kết quả
│
├── static/                   # Thư mục chứa các file tĩnh (không thay đổi). Tạm thời để trống hoặc tạo cho dui s này để khỏi quên
│   └── (trống)               # Bạn có thể tạo các thư mục css/, js/, images/ ở đây.
│
├── templates/                # Thư mục chứa các file giao diện HTML
│   └── store/                # Phân loại template theo từng app cho dễ quản lý
│       ├── base.html
│       ├── book_confirm_delete.html
│       ├── book_detail.html
│       ├── book_form.html
│       ├── book_list.html
│       ├── buy_now.html
│       └── order_success.html
│
├── media/                    # Thư mục chứa các file do người dùng tải lên, sau sẽ có nhiều thứ về media cần lưu trữ
│   └── book_images/          # Thư mục con lưu trữ ảnh bìa sách
│       ├── ten_sach_1.jpg
│       └── ten_sach_2.png
│
├── venv/                     # Thư mục môi trường ảo (chứa Python và các thư viện riêng)
│
├── db.sqlite3                # (Có thể có) Django mặc định tạo file này, nhưng chúng ta
│                             # đã cấu hình dùng PostgreSQL nên file này không được sử dụng.
│
└── manage.py                 # "Trợ lý" đắc lực để chạy các lệnh của Django
                              # (runserver, migrate, createsuperuser, ...)