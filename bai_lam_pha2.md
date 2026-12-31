# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:Lê Ngô Hoàng Mạnh
- **Lớp:CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**
https://share.gemini.google/LYKxkW4ARJhU

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [ ] Ảnh co giãn
- [ ] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [ ] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [ ] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
## Lỗi 1: Thiếu đơn vị `px` trong `@media`
- **Dòng mã gây lỗi:**
  - Dòng 22: `@media (min-width: 768) {`
- **Hậu quả (ở bề rộng nào, thấy gì trên trang):**
  - Ở bề rộng từ `768px` trở lên (tablet và desktop), toàn bộ khối media query này không khớp điều kiện nên bị trình duyệt bỏ qua. Trên trang thấy `.hero` vẫn xếp dọc (`column`) thay vì ngang (`row`), `.hero-img` không thu về `45%` chiều rộng, và quy tắc chia cột trong khối này không áp dụng.
- **Cách sửa:**
  - Thêm đơn vị `px`: `@media (min-width: 768px) {`.
## Lỗi 2: Ép chiều cao cố định `height: 300px;` cho mọi thẻ `<img>`
- **Dòng mã gây lỗi:**
  - Dòng 2–5:
    ```css
    img {
      width: 100%;
      height: 300px;
    }
    ```
- **Hậu quả (ở bề rộng nào, thấy gì trên trang):**
  - Áp dụng ở mọi bề rộng màn hình (từ mobile đến desktop). Trên trang thấy ảnh bị méo/bóp hoặc kéo giãn sai tỷ lệ gốc: ảnh hero (`640x400`, tỷ lệ 1.6:1) bị ép thấp còn `300px`, còn ảnh poster phim (`400x600`, tỷ lệ 2:3) bị kéo bè ngang/lệch khung nhìn.
- **Cách sửa:**
  - Đổi `height` thành `auto` để giữ đúng tỷ lệ gốc:
    ```css
    img {
      width: 100%;
      height: auto;
    }
## Lỗi 3: Sai tên class selector `.card` thay vì `.movie-card`
- **Dòng mã gây lỗi:**
  - Dòng 29–31:
    ```css
    .card {
      flex-basis: 33.33%;
    }
    ```
- **Hậu quả (ở bề rộng nào, thấy gì trên trang):**
  - Ở bề rộng từ `768px` trở lên, selector `.card` không khớp với các thẻ phim trong `index.html` (vì HTML dùng class `movie-card`). Trên trang thấy các thẻ phim không nhận `flex-basis: 33.33%` từ quy tắc này nên không chia 3 cột theo dự định của đoạn gợi ý.
- **Cách sửa:**
  - Đổi selector sang `.movie-card`:
    ```css
    .movie-card {
      flex-basis: 33.33%;
    }
    ```
## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
