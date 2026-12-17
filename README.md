#  JobFinder - Website Tuyển Dụng

**JobFinder** là nền tảng web tuyển dụng được xây dựng bằng **PHP thuần**, **CSS** và **JavaScript**, hỗ trợ kết nối giữa **Ứng viên**, **Nhà tuyển dụng** và **Quản trị viên (Admin)** trên cùng một hệ thống. Dự án đã được cấu hình cơ sở dữ liệu và triển khai trên **InfinityFree**.

##  Công nghệ sử dụng
- **Backend:** PHP (88.3%)
- **Frontend:** CSS (9.0%), JavaScript (2.7%)
- **Database:** MySQL (cấu hình trong thư mục `config/` & `database/`)
- **Hosting:** InfinityFree

##  Các tính năng chính

### Dành cho Ứng viên
- Đăng ký / Đăng nhập / Đăng xuất tài khoản (`register.php`, `login.php`, `logout.php`).
- Quản lý hồ sơ cá nhân (`profile.php`).
- Tìm kiếm và xem chi tiết việc làm (`index.php`, `jobs.php`, `job-detail.php`).
- **Tạo và xem trước CV trực tuyến** (`cv-builder.php`, `cv-preview.php`, `my-cvs.php`).
- Nộp đơn ứng tuyển & theo dõi lịch sử ứng tuyển (`apply.php`, `my-applications.php`).
- Lưu việc làm yêu thích (`saved-jobs.php`).

###  Dành cho Nhà tuyển dụng (`employer/`)
- Quản lý tin tuyển dụng và hồ sơ công ty.
- Xem và duyệt danh sách ứng viên đã nộp CV.

###  Dành cho Quản trị viên (`admin/`)
- Quản lý toàn bộ hệ thống người dùng, nhà tuyển dụng và tin tuyển dụng.

##  Cấu trúc thư mục
```text
wed-tuyen-dung/
├── admin/                 # Khu vực quản trị hệ thống (Admin)
├── api/                   # Các API xử lý dữ liệu bất đồng bộ
├── assets/                # Tài nguyên tĩnh (CSS, JS)
├── config/                # Cấu hình kết nối database (InfinityFree)
├── database/              # File khởi tạo cơ sở dữ liệu (SQL)
├── employer/              # Khu vực dành cho Nhà tuyển dụng
├── includes/              # Các thành phần dùng chung (header, footer, functions...)
├── public/assets/images/  # Hình ảnh giao diện & media
├── PRODUCT.md             # Tài liệu mô tả sản phẩm
├── index.php              # Trang chủ
├── jobs.php               # Danh sách việc làm
├── job-detail.php         # Chi tiết công việc
├── apply.php              # Xử lý nộp đơn ứng tuyển
├── cv-builder.php         # Công cụ tạo CV trực tuyến
├── cv-preview.php         # Xem trước CV
├── my-cvs.php             # Quản lý danh sách CV của tôi
├── my-applications.php    # Quản lý đơn đã ứng tuyển
├── saved-jobs.php         # Việc làm đã lưu
├── profile.php            # Hồ sơ cá nhân
├── login.php              # Đăng nhập
├── register.php           # Đăng ký
└── logout.php             # Đăng xuất
