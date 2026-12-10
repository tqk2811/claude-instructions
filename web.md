# Quy ước giao diện web

Chỉ áp cho giao diện chạy trong trình duyệt (mọi framework web). Quy ước chung mọi nền tảng ở `ui-ux.md`.

## F5 phải giữ nguyên trạng thái trang

- Mọi trạng thái người dùng chủ động chọn để XEM trang phải nằm trong URL (query string, hoặc `#hash` nếu chỉ là vị trí
  trong trang), để F5, Back/Forward, mở tab mới hay gửi link cho người khác đều ra đúng màn đó. Giữ được tới đâu thì giữ tới đó.
- Gồm: trang đang xem (kể cả phân trang làm ở phía trình duyệt), tab/tab con, bộ lọc, ô tìm kiếm, sắp xếp, cỡ trang,
  chế độ xem (lưới/danh sách), mục đang chọn trong khung chi tiết, modal/khung xem chi tiết của một bản ghi.
- JS đổi trạng thái tại chỗ thì cập nhật URL bằng `history.replaceState` (bước nhỏ như đổi trang, gõ lọc) hoặc
  `pushState` (bước người dùng muốn Back về được, vd đổi tab); lúc tải trang đọc lại URL để dựng đúng trạng thái,
  giá trị sai/hết hạn (trang vượt quá số trang) thì kẹp về giá trị hợp lệ. Giữ nguyên các tham số khác đang có trên URL.
- Trang có nhiều bảng/khối cùng loại thì mỗi khối một tên tham số riêng, không đè nhau.
- Lựa chọn mang tính sở thích lâu dài (cỡ trang ưa dùng, thu gọn sidebar) thì lưu thêm `localStorage`; URL vẫn thắng khi có.
- KHÔNG đưa lên URL: nội dung form đang nhập dở (dùng cảnh báo rời trang hoặc lưu nháp), hộp xác nhận, toast, dữ liệu nhạy cảm.
- Sau POST thành công thì redirect (PRG) về URL mang đủ trạng thái cũ, để F5 không gửi lại form và không rơi về trang 1/tab đầu.
