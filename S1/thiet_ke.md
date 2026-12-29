# Thiết kế S1: bố cục chất lỏng cho thư viện đồ chơi gỗ Mộc Nhỏ

## 1. Kế hoạch

- Một bố cục duy nhất, không dùng truy vấn phương tiện.
- Khung trang chiếm 90% màn hình, có giới hạn trên để dòng chữ không quá dài trên màn hình rộng.
- Ba thẻ nằm trong hộp flex có xuống dòng. Mỗi thẻ có bề rộng khởi điểm `20ch`: đủ chỗ thì đứng cùng hàng, thiếu chỗ thì tự xuống dòng, còn dư thì giãn đều.
- Bố cục mong muốn: 1 cột ở 390 px; 3 cột ở 768, 1024 và 1280 px.

Cách tính bề rộng khởi điểm của thẻ (với Be Vietnam Pro 16 px, đo được 1ch ≈ 10,8 px nên 20ch ≈ 216 px):

- Ba thẻ cần 3 × 216 + 2 × 16 = 680 px. Khung ở 768 px rộng 691 px, nên đủ một hàng.
- Hai thẻ cần 2 × 216 + 16 = 448 px. Khung ở 390 px rộng 351 px, nên mỗi thẻ một hàng và giãn hết 351 px.

## 2. Bảng kích thước

| Hộp | Thuộc tính | Đơn vị | Lý do chọn đơn vị |
|---|---|---|---|
| Khung trang `.page` | `width: 90%` | % | Co giãn theo màn hình, luôn chừa lề 5% mỗi bên |
| Khung trang `.page` | `max-width: 90ch` | ch | Giới hạn theo độ dài dòng chữ, không theo một cỡ màn hình cụ thể |
| Khung trang `.page` | `margin: 0 auto` | auto | Chia đều phần thừa hai bên để khung nằm giữa |
| Danh sách `.toy-list` | không đặt `width` | (không có) | Hộp khối tự rộng bằng khung trang |
| Danh sách `.toy-list` | `gap: 1rem` | rem | Khoảng cách theo cỡ chữ gốc; lớn hơn mức tối thiểu 0.5rem |
| Thẻ `.toy-card` | `flex: 1 1 20ch` | ch | Bề rộng khởi điểm theo lượng chữ cần chứa; thẻ được giãn và được co |
| Thẻ `.toy-card` | `padding: 0.75rem` | rem | Khoảng đệm đổi theo cỡ chữ gốc |
| Khối ghi chú `.notice` | `width: 82%` | % | Luôn hẹp hơn khung trang theo cùng tỷ lệ |
| Ảnh `img` | `max-width: 100%` | % | Ảnh không vượt hộp chứa, cũng không bị phóng to quá cỡ gốc |
| Ảnh `img` | `height: auto` | auto | Chiều cao đi theo bề rộng nên giữ đúng tỷ lệ |

Thuộc tính `width`, `height` trong thẻ `<img>` (1200 × 400 và 500 × 500) là cỡ gốc của tệp ảnh, giúp trình duyệt chừa sẵn chỗ trước khi ảnh tải xong.

## 3. Bảng tự kiểm

Số đo lấy bằng Chrome với khung nhìn đặt đúng bề rộng cần kiểm, đọc bằng `getBoundingClientRect()`, phông Be Vietnam Pro đã tải.

| Điều cần kiểm | Công cụ | 390 px | 768 px | 1024 px | 1280 px | Kết luận |
|---|---|---|---|---|---|---|
| Không có phần tử vượt mép phải | So `scrollWidth` với bề rộng khung nhìn; đếm phần tử có `right` lớn hơn khung nhìn | 390 / 390; 0 phần tử | 768 / 768; 0 phần tử | 1024 / 1024; 0 phần tử | 1280 / 1280; 0 phần tử | Đạt |
| Khung trang nằm giữa | Bề rộng và lề trái của `.page` | 351; lề 19,5 | 691,2; lề 38,4 | 921,6; lề 51,2 | 973,4; lề 153,3 | Đạt, lề phải bằng lề trái |
| Bề rộng mỗi thẻ | Bề rộng của `.toy-card` | 351 | 219,7 | 296,5 | 313,8 | Đạt, ở 390 px lớn hơn 250 |
| Số hàng thẻ | Đếm vị trí `top` khác nhau của ba thẻ | 3 hàng | 1 hàng | 1 hàng | 1 hàng | Đạt, ở 1280 px ba thẻ một hàng |
| Ảnh biểu ngữ không méo (3 : 1) | Rộng x cao của ảnh | 351 x 117 | 691,2 x 230,4 | 921,6 x 307,2 | 973,4 x 324,5 | Đạt, đều là 3 : 1 |
| Ảnh đồ chơi không méo (1 : 1) và nằm trong thẻ | Rộng x cao của ảnh | 325 x 325 | 193,7 x 193,7 | 270,5 x 270,5 | 287,8 x 287,8 | Đạt |
| Khoảng cách giữa các thẻ | `gap` đã tính của `.toy-list` | 16 | 16 | 16 | 16 | Đạt, bằng 1rem |
| Bề rộng khối ghi chú | Bề rộng của `.notice` | 287,8 | 566,8 | 755,7 | 798,2 | Đạt, đều là 82% khung |

(Đơn vị của các số trong bảng là px.)

## 4. Hạn chế đã biết

Khi màn hình rộng từ 499 đến 756 px, hai thẻ đứng hàng trên và thẻ thứ ba giãn hết hàng dưới. Ảnh trong thẻ này dừng ở cỡ gốc 500 px và nằm giữa, nên không bị vỡ hình. Bốn bề rộng đề yêu cầu không rơi vào khoảng này.
