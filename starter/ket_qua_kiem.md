# Phiếu kết quả kiểm

Họ tên: Trần Minh Hiển
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): edge

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | không mở được đường link để để xem kết quả |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | chưa mở được đường link để xem kết quả |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ 8 dòng 2 cột 2 dòng không |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159.2px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | trắng #ffffff. .footer-col h2 có 1 lớp 1 thẻ 0,1,1 là h1, h2, h3 thẻ 0,0,1 nên vẫn thắng dù đứng trước |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | xanh mưa #1f5f8b h2 và phần tử h2 trong h1, h2, h3 đều có 0 lớp vớu 1 thẻ 0,0,1 cùng độ ưu tiên nên quy tắc nhóm đứng sau thắng theo thứ tự nguồn |


trang kiểm hiện ra đang bị ngoại tuyến em không vào để kiểm tra được kết quả 
