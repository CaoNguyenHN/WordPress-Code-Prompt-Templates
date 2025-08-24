WordPress Code Prompt Templates
# 📘 WordPress Code Prompt Templates

Tài liệu này chứa 7 mẫu (template) để tạo Code Prompt chuẩn khi làm việc với AI (ChatGPT, Claude, Grok...) cho các tính năng phổ biến của WordPress.

---

## 📑 Mục lục
1. [Block Editor (Gutenberg Block)](#1-block-editor-gutenberg-block)
2. [REST API](#2-rest-api)
3. [WooCommerce](#3-woocommerce)
4. [Shortcode](#4-shortcode)
5. [Metabox](#5-metabox)
6. [Custom Post Type (CPT)](#6-custom-post-type-cpt)
7. [Options Page (Trang cài đặt)](#7-options-page-trang-cài-đặt)

---

## **1. Block Editor (Gutenberg Block)**
```
[Ngữ cảnh]  
Tôi đang phát triển plugin WordPress với custom block trong Gutenberg Editor.  

[Mục tiêu]  
Tôi muốn bạn viết code cho một block có tính năng:  
- [Mô tả tính năng chi tiết: ví dụ hiển thị danh sách bài viết theo category].  
- [Các setting cần có: ví dụ số lượng bài viết, chọn category, bật/tắt hiển thị ảnh].  

[Công nghệ & Ngôn ngữ]  
- ESNext (React) cho block.  
- PHP để register block.  

[Cấu trúc mong muốn]  
- block.json  
- index.js  
- edit.js  
- save.js  
- PHP file để register block (functions.php hoặc plugin).  

[Ràng buộc]  
- Không dùng thư viện ngoài, chỉ dùng @wordpress/* packages.  
- Tuân thủ chuẩn WordPress Coding Standards.  
- Hiệu suất tốt, không query thừa.  

[Đầu ra]  
- Code hoàn chỉnh, có thể copy vào plugin và hoạt động ngay.  
- Giải thích chi tiết từng phần mã.  

[Chi tiết thêm]  
- Gợi ý best practices cho Gutenberg block.  
```

---

## **2. REST API**
```
[Ngữ cảnh]  
Tôi đang phát triển plugin WordPress và muốn thêm custom REST API endpoint.  

[Mục tiêu]  
Tôi muốn bạn viết code để:  
- Tạo một REST API endpoint tại namespace: [ví dụ: /myplugin/v1/products].  
- Endpoint hỗ trợ [GET/POST/PUT/DELETE].  
- Trả về dữ liệu [ví dụ: danh sách sản phẩm, bài viết, hoặc custom post type].  

[Công nghệ & Ngôn ngữ]  
- PHP, sử dụng register_rest_route và các hook liên quan.  

[Cấu trúc mong muốn]  
- Hàm đăng ký REST API trong plugin.  
- Callback function để xử lý request.  

[Ràng buộc]  
- Tuân thủ chuẩn REST API WordPress.  
- Có kiểm tra quyền hạn (permission_callback).  
- Bảo mật tốt, tránh lộ thông tin nhạy cảm.  

[Đầu ra]  
- Code đầy đủ, hoạt động ngay khi thêm vào plugin.  
- Giải thích từng phần.  

[Chi tiết thêm]  
- Nếu có thể, gợi ý cách mở rộng endpoint hoặc thêm query params.  
```

---

## **3. WooCommerce**
```
[Ngữ cảnh]  
Tôi đang phát triển tính năng cho WooCommerce trong WordPress.  

[Mục tiêu]  
Tôi muốn bạn viết code để:  
- [Mô tả yêu cầu: ví dụ tạo custom tab trong trang sản phẩm, thêm custom field cho sản phẩm, hoặc tạo shortcode hiển thị sản phẩm theo điều kiện].  

[Công nghệ & Ngôn ngữ]  
- PHP (hook vào action/filter của WooCommerce).  
- Nếu có JS (ví dụ cập nhật giá động), dùng vanilla JS hoặc React nếu cần.  

[Cấu trúc mong muốn]  
- Mã có thể thêm trực tiếp vào functions.php hoặc plugin.  
- Tách rõ phần add_action/add_filter và callback function.  

[Ràng buộc]  
- Tuân thủ chuẩn WooCommerce API.  
- Không làm chậm tốc độ load sản phẩm.  
- Bảo mật dữ liệu khi thêm custom field.  

[Đầu ra]  
- Code hoàn chỉnh, có thể chạy ngay.  
- Giải thích chi tiết từng bước.  

[Chi tiết thêm]  
- Gợi ý cách mở rộng tính năng này trong tương lai.  
```

---

## **4. Shortcode**
```
[Ngữ cảnh]  
Tôi đang phát triển plugin WordPress và muốn thêm shortcode tùy chỉnh.  

[Mục tiêu]  
Tôi muốn bạn viết code cho shortcode [ví dụ: hiển thị danh sách bài viết, sản phẩm hoặc nội dung động].  
- Shortcode có các tham số [ví dụ: category, số lượng bài viết, order].  

[Công nghệ & Ngôn ngữ]  
- PHP để tạo shortcode bằng add_shortcode.  

[Cấu trúc mong muốn]  
- Hàm register shortcode.  
- Hàm xử lý logic và trả về HTML.  

[Ràng buộc]  
- Hiệu suất tốt, tránh query nặng.  
- Tuân thủ chuẩn WP.  
- Bảo mật (esc_html, wp_kses nếu hiển thị HTML).  

[Đầu ra]  
- Code hoàn chỉnh, có thể copy vào plugin.  
- Giải thích cách dùng shortcode với ví dụ.  

[Chi tiết thêm]  
- Gợi ý cách kết hợp với block editor hoặc widget.  
```

---

## **5. Metabox**
```
[Ngữ cảnh]  
Tôi đang phát triển plugin WordPress và muốn thêm custom metabox vào post editor.  

[Mục tiêu]  
Tôi muốn bạn viết code để:  
- Tạo metabox hiển thị [ví dụ: custom field “Subtitle” cho post type “post”].  
- Lưu dữ liệu khi người dùng cập nhật bài viết.  

[Công nghệ & Ngôn ngữ]  
- PHP, sử dụng add_meta_box và save_post hook.  

[Cấu trúc mong muốn]  
- Hàm thêm metabox.  
- Form field trong metabox.  
- Hàm lưu dữ liệu.  

[Ràng buộc]  
- Tuân thủ chuẩn WP.  
- Bảo mật (nonce, sanitize).  

[Đầu ra]  
- Code hoàn chỉnh, có thể copy vào plugin hoặc functions.php.  
- Giải thích chi tiết từng phần.  

[Chi tiết thêm]  
- Gợi ý cách chuyển sang dùng Gutenberg Sidebar Panel nếu muốn nâng cấp.  
```

---

## **6. Custom Post Type (CPT)**
```
[Ngữ cảnh]  
Tôi đang phát triển plugin WordPress và muốn tạo Custom Post Type (CPT).  

[Mục tiêu]  
Tôi muốn bạn viết code để:  
- Đăng ký CPT có tên [ví dụ: “Portfolio”].  
- Hỗ trợ tính năng [ví dụ: title, editor, thumbnail].  
- Có thể hiển thị trong REST API nếu cần.  

[Công nghệ & Ngôn ngữ]  
- PHP, sử dụng hàm register_post_type.  

[Cấu trúc mong muốn]  
- Hàm register_post_type trong hook init.  
- Có mảng labels và args chuẩn.  

[Ràng buộc]  
- Tuân thủ chuẩn WordPress Coding Standards.  
- Có text domain cho i18n.  
- CPT không gây xung đột với slug mặc định.  

[Đầu ra]  
- Code hoàn chỉnh, chạy được trong plugin hoặc functions.php.  
- Giải thích chi tiết từng tham số quan trọng.  

[Chi tiết thêm]  
- Gợi ý cách thêm taxonomy cho CPT nếu cần.  
```

---

## **7. Options Page (Trang cài đặt)**
```
[Ngữ cảnh]  
Tôi đang phát triển plugin WordPress và muốn tạo Options Page trong Admin để người dùng cấu hình plugin.  

[Mục tiêu]  
Tôi muốn bạn viết code để:  
- Tạo một menu trong Admin (ví dụ: “Plugin Settings”).  
- Hiển thị form để lưu các option [ví dụ: API key, enable/disable feature].  
- Lưu dữ liệu vào options table.  

[Công nghệ & Ngôn ngữ]  
- PHP, sử dụng add_menu_page hoặc add_options_page.  

[Cấu trúc mong muốn]  
- Hàm tạo menu.  
- Hàm hiển thị form settings.  
- Hàm xử lý lưu dữ liệu.  

[Ràng buộc]  
- Tuân thủ chuẩn WP.  
- Bảo mật (nonce, sanitize).  
- Hiển thị thông báo khi lưu thành công.  

[Đầu ra]  
- Code hoàn chỉnh, hoạt động ngay trong plugin.  
- Giải thích cách lấy lại option trong front-end hoặc plugin.  

[Chi tiết thêm]  
- Gợi ý cách dùng Settings API để mở rộng dễ dàng.  
```
