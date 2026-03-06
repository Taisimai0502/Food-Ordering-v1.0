# 🍕 Dự án Food Ordering Website (What2Eat)

## 1. Mô tả dự án

Dự án **What2Eat** là một giao diện website đặt đồ ăn (Food Ordering) đơn giản, được thiết kế để hiển thị danh sách các món ăn (chủ yếu là Pizza) và các bài viết blog liên quan. Giao diện được xây dựng theo tiêu chuẩn responsive, đảm bảo trải nghiệm tốt trên mọi kích thước màn hình (Desktop, Tablet, Mobile).



## 2. Các chức năng (có ảnh chụp)

Dự án bao gồm các phần chức năng chính sau:

### 2.1. Header & Hero Section
* Hiển thị **Logo** (`WHAT2EAT`), **Menu điều hướng** (Home, About, Menu, Blog, Contact).
* Có chức năng **Tìm kiếm** (Search) và biểu tượng Giỏ hàng.
* **Hero Section** với tiêu đề lớn và form tìm kiếm món ăn.

![giao diện web ](/public/header.png)
---

### 2.2. Kitchen Section (Phần Menu)
* **Hiển thị danh sách các món Pizza** theo dạng lưới card.
* Mỗi card hiển thị **tên món, giá, đánh giá, thời gian giao hàng** và nút thêm vào giỏ hàng.
* **Thanh lọc (Filter)**: Cho phép người dùng lọc món ăn theo các tiêu chí như **All, Button, Free delivery, New, Coming**.
* **Responsive Layout (Task 37.20)**:
    * **Desktop:** 4 card Pizza/hàng.
    * **Tablet:** 2 card Pizza/hàng.
    * **Mobile:** 1 card Pizza/hàng (xếp dọc).

![Phần Menu](/public/homekitchen.png)
---

### 2.3. Blog Section
* Hiển thị các **Bài viết Blog** với bố cục phức tạp và responsive.
* **Layout (Task 37.30)**:
    * **Desktop:** Bố cục 3 cột (Trái: 2 bài nhỏ, Giữa: 1 bài lớn, Phải: 2 bài nhỏ).
    * **Tablet/Mobile:** Bố cục chuyển đổi linh hoạt.

![Blog](/public/ourblog.png)
---

### 2.4. Contact Us Section
* Cung cấp **Form liên hệ** cho người dùng (hỏi đáp hoặc muốn trở thành người bán).
* **Layout Responsive (Task 37.40)**:
    * **Desktop:** Form và Hình ảnh Delivery Man nằm ngang (2 cột).
    * **Tablet/Mobile:** Form và Hình ảnh xếp chồng dọc.

![Contact Us Section](/public/footer.png)
---

### 2.5. Footer
* Hiển thị **Logo** (`WHAT2EAT`).
* **Menu điều hướng** và **Biểu tượng mạng xã hội** (Facebook, Instagram).
* Thông tin **Bản quyền** (`Copyright @2021 What2eat`).

![Contact Us Section](/public/footer1.png)
---

## 3. Công nghệ sử dụng

* **HTML5 & CSS3:** Cấu trúc và định kiểu cơ bản của trang web.
* **Bootstrap 4/5 (Dựa trên class names):** Sử dụng framework để xây dựng bố cục responsive (Grid System) và các thành phần UI.
* **JavaScript / jQuery:**
    * Quản lý logic tương tác (ví dụ: filter, load more).
    * **AJAX (XMLHttpRequest/jQuery $.ajax):** Tải dữ liệu động cho các mục Pizza và Blog từ API bên ngoài (`mockapi.io`).
* **API Mocking:** Sử dụng Mock API (ví dụ: `https://64747ed27de100807b1b0fa4.mockapi.io/...`) để mô phỏng nguồn dữ liệu thực tế.