# ProX Browser Lite v4.7.4

Xem PERFORMANCE_VI.md để chọn cấu hình cho TV Box và kiểm tra hai tab.
Android 10+ • ARM 32/64 bit • com.proxbrowser.lite • versionCode 12

## Build nhánh prox-browser-lite

Google Play Console · Sản phẩm mua một lần · prox_lite_premium_lifetime

Cập nhật app/src, app/build.gradle và .github/workflows/build.yml. Đặt GitHub Secret PROX_LITE_SECRET gồm 64 ký tự hex từ công cụ admin và giữ cấu hình ký APK. Bản Play dùng Google Play Billing.

Xem thêm SECURITY_FIX_VI.md trước khi cập nhật. Chạy workflow GitHub Actions với java_only bật để kiểm tra Java, bỏ chọn để tạo APK Direct và AAB Play. JDK 17, SDK 36, Gradle 8.11.1. Dùng APK Direct để cài ngoài. Gói Lite cài song song với ProX Browser Full.

## Âm thanh trên Android Auto

Mở khóa ProX trên điện thoại, bật phát nền, mở video YouTube trong tab thường và bấm phát. Lưu dấu trang cho từng video yêu thích. Trong Android Auto, chọn ProX nếu trình chạy nhận ứng dụng. Hai thư mục gồm dấu trang video YouTube và 30 mục nghe gần đây. Xóa lịch sử duyệt để xóa danh sách nghe. Phím phát, dừng, tua sử dụng phiên media của trình duyệt. Ảnh bìa lấy theo ID video từ i.ytimg.com. Chặn quảng cáo và SponsorBlock dùng cài đặt phát trên web.

Phiên WebView trên điện thoại phải còn hoạt động. Khi hệ thống đóng tiến trình hoặc khóa ProX, mở lại trên điện thoại khi đã đỗ xe. Quyền xuất hiện trong launcher phụ thuộc nguồn cài đặt và Android Auto. Khả năng tự phát, tua, phát khi khóa màn hình phụ thuộc trang, WebView, cài đặt pin và thiết bị. Cần kiểm thử trên xe hoặc Desktop Head Unit.

## Trình duyệt khi xe đỗ

Bật Chế độ Xe hơi trong Cài đặt trên Android Box hoặc thiết bị tương thích. Ứng dụng ưu tiên chế độ xe khi cửa sổ ProX chạy trên màn hình phụ hoặc thiết bị Automotive và người dùng chưa đặt lựa chọn thủ công. Trang chủ có YouTube, báo và nhạc. Android Auto trên điện thoại sử dụng giao diện âm thanh của xe.

## TV và RAM

Chọn Cài đặt → Chế độ hiển thị → Android TV / TV Box nếu box chưa tự nhận diện. Back ẩn bàn phím trước, rồi đóng từng hộp thoại hoặc menu web nhận diện được. Nhấn tiếp để thoát video toàn màn hình. Từ trang web bình thường nhấn Back để mở bảng TV, nhấn lại để đóng.

Thanh biểu tượng từ trái qua phải gồm quay lại, tiến, tải lại, lùi 10 giây, phát hoặc tạm dừng, tiến 10 giây và lưu dấu trang. Nút D-Pad hoặc Chuột ảo hiển thị chế độ sẽ chuyển tới. Khi toàn màn hình, giữ OK khoảng 0,65 giây để đổi chế độ. Nhấn ngắn OK để chọn. Với trình phát nhúng, dùng chuột ảo nhấn trực tiếp vào nút của trình phát nếu phím tắt không hoạt động.

## Dual Video trên TV

1. Chọn Mở hai tab và mở một trận ở mỗi bên. Dùng chuột ảo bấm phát từng trận nếu trang yêu cầu thao tác người dùng.
2. Nhấn Back để chọn tiếng trái, tiếng phải hoặc tắt cả hai. Nhấn tiêu đề để chuyển bên điều khiển mà vẫn giữ nguyên nguồn tiếng.
3. Dùng Phát/dừng riêng từng bên. Phát/dừng cả hai sẽ tạm dừng khi cả hai đang chạy, nếu không sẽ yêu cầu phát cả hai. Các luồng trực tiếp không được đồng bộ thời gian với nhau.
4. Đảo vị trí giữ tiếng theo trận đã chọn. Trong Chỉnh hai tab → Chọn tỷ lệ, chọn 50/50, 60/40, 70/30, 40/60 hoặc 30/70. Thanh công cụ tự ẩn khi chia đôi. Dùng Hiện thanh công cụ nếu muốn bật lại.
5. Lưu cặp trang ghi hai URL và tỷ lệ hiện tại vào Trang chủ. Không lưu cặp có tab ẩn danh. Chuyển về 1 tab giữ trang đang điều khiển, yêu cầu tạm dừng video ở bên còn lại và giữ tab trong danh sách.

TV dùng khả năng tắt tiếng riêng của WebView nếu có, nếu thiếu sẽ thử trên thẻ media. Trình phát nhúng khác nguồn, DRM, quyền tự phát, giới hạn tài khoản hoặc phần cứng giải mã có thể giới hạn thao tác. Hãy thử từ 480p mỗi bên và tăng dần nếu cả hai phát ổn định.

Trong chế độ Chuột ảo, di chuyển tới mép trên hoặc dưới và tiếp tục nhấn để cuộn. Trong chế độ D-pad, viền đi theo phần tử nhận tiêu điểm. Với video, canvas hoặc iframe khác nguồn, viền có thể chỉ bao quanh toàn khung. Chọn Cast trong bảng TV hoặc Công cụ. Cast trực tiếp cần URL phát mà trình phát web cung cấp. Một số video dạng blob, DRM hoặc luồng chia đoạn có thể cần dùng truyền màn hình hệ thống.

Điện thoại / QR dùng HTTP nội bộ trong 15 phút trên mạng tin cậy. Chỉ gửi văn bản thường. Tắt phiên bằng cách chọn lại nút ghép nối.

Máy báo low RAM hoặc dưới 3200 MiB và TV giải phóng WebView nền đủ điều kiện theo ngân sách RAM. Giữ hai tab chia đôi, tab ghim, nội dung đang phát và biểu mẫu có thay đổi mà trang cho phép kiểm tra. Tab nghỉ tải lại URL, có thể mất vị trí cuộn hoặc dữ liệu trong iframe. Dải chuyển tab chỉ hiển thị tên và tên miền. PDF, ảnh và tệp thường vẫn dùng trình quản lý tệp.

## Kiểm thử sau build

Kiểm tra cài song song với bản Full, kích hoạt Premium, duyệt web, chia đôi, Cast, PiP, phát nền, phím vô lăng, đổi bài, âm thanh khi tắt màn hình. Thử tab đang nhập và hai tab chia đôi khi mở nhiều trang trên máy RAM thấp. Đo RAM bằng adb shell dumpsys meminfo com.proxbrowser.lite.

## Xem 4 tab trên màn hình lớn

Chọn Cài đặt → Chế độ hiệu năng → Hiệu năng cao, hoặc giữ Tự động nếu ứng dụng đã nhận diện mức Cao. Tự động dựa vào RAM mà Android báo cáo (từ 5100 MiB và không thuộc nhóm RAM thấp). Khả năng giải mã bốn video còn tùy chip, WebView và từng dịch vụ. Dùng thử 15 phút cộng dồn khi hiển thị 4 ô. Hai ô miễn phí trên TV, điện thoại dùng thử chung 60 phút. Chiều rộng tối thiểu là 440 dp ở chế độ TV, 600 dp ở giao diện khác.

1. Mở sẵn bốn trang cùng chế độ riêng tư. Chọn **Mở 4 tab**. ProX ưu tiên cặp đang xem, lấy thêm tab theo thứ tự danh sách và mở Trang chủ nếu thiếu. Chọn một ô rồi dùng Tìm kiếm / URL để đổi trang trong ô. Chuyển sang tab ngoài nhóm sẽ về một tab.
2. Ô 1 và 2 ở trên, 3 và 4 ở dưới. Dùng CH ± để chuyển ô. Chọn một ô phát tiếng hoặc tắt tiếng. Combo cũ lưu nhiều nguồn sẽ giữ ô có số nhỏ nhất trong các nguồn đã chọn.
3. Chọn **Xem cả trang** cho ô tỷ số. **Tự khớp video** bật lại chế độ vừa khung. Khung phủ chiều rộng và chiều cao ô, hình giữ tỷ lệ nên có thể có dải đen. Khung nhúng khác miền có thể chỉ đổi kích thước bên ngoài.
4. **Giữ 2 ô cùng hàng** giữ hàng đang chọn. Kéo vạch chia hoặc chọn tỷ lệ từ menu TV. Về một tab giữ trang đang chọn. Các tab còn lại vẫn có trong danh sách.
5. Khi kiểm thử, thử 4 video ở độ phân giải thấp trước, đổi tiếng và ô độc lập, đổi về 2 ô ở 60/40 rồi về 1 ô. Thử lại khi thay đổi cấu hình, đóng một tab và xoay máy. Tệp tests/video-fit.py chạy thử riêng với Python Playwright và Chromium.

## PiP trong trình duyệt

Mở video A và chọn biểu tượng PiP cạnh Cast. ProX hiển thị A trên tab khác được dùng gần nhất cùng chế độ riêng tư, hoặc tạo tab mới nếu cần. Chụm hoặc mở hai ngón trên video để đổi kích thước. Bấm ••• để bật hoặc ẩn 8 nút. Dùng mũi tên để di chuyển, −/+ để đổi kích thước. Các nút tự ẩn sau 5 giây không thao tác. Menu cho phép chọn tiếng, điều khiển phát và đảo vị trí giữa trang chính và PiP. Kéo tay nắm giữa thanh để di chuyển. TV giới hạn tổng diện tích ô nổi ở 25% màn hình, kể cả thanh trên. Chiều rộng tối thiểu ưu tiên 224 dp trên TV và 192 dp trên điện thoại khi đủ chỗ. Chọn ↗ để mở lại A hoặc × để dừng. Trên TV, mở bảng Back và chọn Di chuyển PiP, dùng mũi tên rồi nhấn OK. PiP và chia màn hình chuyển đổi qua lại, mỗi lần ghim một tab.

Khi trình phát B mở toàn màn hình Android, cửa sổ nổi tránh thanh điều khiển phía dưới. Với trình phát không đọc được thanh điều khiển, ProX tạm nâng ô nổi trong khoảng 3,2 giây sau thao tác. Khả năng phát hai luồng phụ thuộc WebView và trang web.

PiP và 4 tab có hai hạn mức riêng, mỗi tính năng 15 phút tích lũy khi hiển thị. Hai tab trên điện thoại dùng chung 60 phút sử dụng ứng dụng với cử chỉ ba ngón. TV dùng hai tab miễn phí.
