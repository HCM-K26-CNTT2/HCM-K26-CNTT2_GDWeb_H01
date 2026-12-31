# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | section-title |trình duyệt hiểu section-title là tên thẻ HTML thay vì tên class. Tiêu đề không được áp dụng màu sắc và căn giữa ở mọi kích thước màn hình. |Thêm dấu chấm phía trước: .section-title|
| 2 | .logo {color: be185d;} | Giá trị màu không hợp lệ, trình duyệt bỏ qua khai báo này. Phần tử không hiển thị đúng màu yêu cầu ở mọi kích thước màn hình. |  Thêm dấu # vào là #be185d|
| 3 |color: #ffffff |Trình duyệt hiểu hai khai báo thành một khai báo không hợp lệ, khiến cả màu chữ và kích thước chữ không được áp dụng. | thêm dấu ; phía sau: #ffffff; |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | không |
| 768px | 2 | 331.78px | Không |
| 1280px| 3 | 357.12px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
