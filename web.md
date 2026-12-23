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

## Khung trang có cột nav: nav là cấp 1, header nằm trong phần nội dung

- Web có cột điều hướng trái (trang quản trị, dashboard) thì chia NGANG trước: cột nav cao hết màn hình bên trái, phần còn lại
  bên phải mới gồm header rồi tới nội dung. KHÔNG đặt header trải hết bề ngang đè lên trên nav.
- Đầu cột nav: logo + tên web bên trái, nút thu gọn icon `bi-layout-sidebar` (nút trơn không viền) bên phải; cao bằng header để hai
  đường kẻ dưới thẳng hàng; danh sách mục cuộn riêng, đầu cột đứng yên.
- **BẮT BUỘC kéo thả chiều ngang được**: tay kéo ở mép phải cột nav (Pointer Events + `setPointerCapture`, con trỏ `col-resize`, không bôi đen
  chữ khi kéo), có giới hạn nhỏ nhất/lớn nhất, nhấp đúp về mặc định.
- Bề rộng và trạng thái thu gọn nhớ bằng `localStorage`, áp trong `<head>` trước khi vẽ để F5 không giật.
  Thu gọn là ẩn hẳn cột; lúc đó đầu header hiện nút cùng icon để mở lại, cột đang mở thì không hiện nút này.
- Màn hẹp (điện thoại) cột nav nổi đè lên trang: tải trang LUÔN đóng, không đọc trạng thái thu gọn đã lưu của màn rộng; đóng/mở ở màn
  hẹp cũng không ghi đè trạng thái đó. Kéo cửa sổ từ rộng sang hẹp thì tự đóng, về rộng thì theo trạng thái đã lưu.
- Chặn bề rộng cột theo cửa sổ (vd `min(var(--sidebar-width), 40vw)`): header giờ chỉ rộng bằng phần còn lại, cột kéo rộng
  trên cửa sổ vừa sẽ đẩy header tràn ngang.
- Khi cột nav bị ẩn hẳn (thu gọn kiểu ẩn, điện thoại) thì brand hiện lại ở header.
- Trang không có cột nav (trang chủ công khai, đăng nhập) giữ header trải hết bề ngang.
- **Why**: (2026-12-23) user chốt bố cục này và muốn áp cho mọi web.

## Hộp xác nhận, thông báo: dựng bằng HTML/CSS, không dùng popup của trình duyệt

- KHÔNG gọi `window.confirm`, `alert`, `prompt`. Hỏi lại thì dùng thẻ `<dialog>` + `showModal()` (có sẵn Esc, giữ focus bên trong,
  nền mờ); lỗi và thông báo thì hiện ngay trong form hoặc trong hộp đang mở.
- Phải hỏi lại trước khi: đăng xuất; xoá, khoá, cấp lại mật khẩu và mọi thao tác khó hoặc không lấy lại được.
- Cả web dùng CHUNG một hộp hỏi lại: form khai câu hỏi bằng thuộc tính (vd `data-confirm="..."`), một chỗ JS duy nhất đọc và mở hộp.
  KHÔNG để JS riêng của trang bắt thêm lần nữa (sẽ hỏi hai lần).
- Tiêu đề và nút đồng ý ghi đúng tên việc ("Khoá doanh nghiệp"), không ghi "OK"/"Có"; việc nguy hiểm thì nút màu đỏ và focus sẵn ở nút Huỷ.
- Đóng được bằng nút Huỷ, Esc, bấm nền mờ; đóng kiểu nào cũng là KHÔNG làm. Dùng lại một `<dialog>` thì xoá `returnValue` trước khi mở:
  đóng bằng Esc giữ nguyên giá trị của lần trước, lần sau bấm Esc sẽ bị hiểu là đồng ý.
- Trang tự tải lại theo chu kỳ thì hoãn khi có `dialog[open]` (`window.confirm` chặn được timer, `<dialog>` thì không).
- **Why**: (2026-12-23) user yêu cầu đổi hết popup của trình duyệt sang hộp HTML và áp cho mọi web.
