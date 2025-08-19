B1: KÍCH HOẠT MÔI TRƯỜNG ĐÊ(ghi chớ lâu lâu sợ bạn quên)

B2: Cài đầy đủ tất cả các thư viện sau
# pip install django psycopg2-binary Pillow
# 2 cái đầu thì biết với học gòi, khỏi thắc mắc, cái pillow là thư viện để xử lý hình ảnh thui hen
# nếu mình ko cài thêm 1 thư viện gì cả nhưng mình vẫn thấy những hàm những lớp lạ thì nó đang sử dụng những hàm mặc định hoặc nó trong thư viện đã cài 

B3: tạo web - app
# django-admin startproject mybookstore 
# cd mybookstore
# python manage.py startapp store

B4: Cấu hình lại settings web như bt
# import os
# chỉnh sửa lại INSTALLED_APPS, TEMPLATES, DATABASES, ngoài ra bài này cần kéo xuống ở dưới cùng
# chú ý STATIC_URL, STATICFILES_DIRS, MEDIA_URL, MEDIA_ROOT

B5: Chỉnh sửa lại 2 đường dẫn urls web - app
# mở 2 file đó lên chill hoi

B6: copy views và models

B6.5: Vẽ thiết kế và thi công, khỏi nhắc lại hen
# python manage.py makemigrations
# python manage.py migrate

B7: Tới đây rồi tạo siu ngừ dùng luôn
# python manage.py createsuperuser
username: hieu
mail: hieu@gmail.com
pass: hieu12345!

B8: Code admin vs view ở app hen 
# mở admin.py vs views.py ở app lên bơi lào

B9: Thiết kế giao diện tổng lực
# code những file sau: base.html, book_confirm_delete.html, book_detail.html, book_form.html, book_list.html, buy_now.html, order_success.html, login.html, register.html

B10: Code xong giao diện nựa gòi runserver hoi
# python manage.py runserver

# Thưởng thức link đơn giản: http://127.0.0.1:8000/
# link admin dô bá mà nút: http://127.0.0.1:8000/adminlatadayne