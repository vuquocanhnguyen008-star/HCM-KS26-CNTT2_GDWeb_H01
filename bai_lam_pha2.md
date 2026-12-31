# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**Nguyễn Vũ Quốc Anh
- **Lớp:**CNTT2
- **Link repository:**https://github.com/vuquocanhnguyen008-star/HCM-KS26-CNTT2_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://claude.ai/share/5504055c-46a4-4682-b81c-d54184835170

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file tranggiay/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 2 / 3 / 5 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |@media (min-width: 768) { |Trình duyệt bỏ qua cả khối này, gồm cả .header-inner và .card bên trong. Ở 768px trở lên, header vẫn xếp dọc (không còn một hàng như yêu cầu), và thẻ vẫn là 46%, nên chỉ có 2 thẻ/hàng thay vì 3. |Sửa thành @media (min-width: 768px) { |
| 2 |flex-basis: 20%; trong @media (min-width: 1024px) |5 × 20% = 100%, cộng 4 khoảng gap: 1rem thì vượt khung. Ở 1024px trở lên, chỉ có 4 thẻ/hàng, thẻ thứ 5 xuống hàng riêng. Yêu cầu là 5 thẻ. |Sửa thành flex-basis: 18%; (5 × 18% = 90%, còn chỗ cho 4 khoảng gap) |
| 3 | img { width: 100%; height: 300px; }|Ảnh bìa có tỉ lệ 2:3 (400×600) và banner 1200×400. Khi ép height: 300px, ảnh bị kéo méo ở mọi bề rộng. Ví dụ ở 320px, thẻ rộng khoảng 132px, ảnh phải cao khoảng 198px nhưng bị ép thành 300px. Đây là vi phạm yêu cầu "giữ tỉ lệ". | Dùng max-width: 100%; height: auto; và bỏ width: 100% và height: 300px|

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |2 | 161px	|Không |
| 768px | 3|214px | Không|
| 1280px |3 | 216px|Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
