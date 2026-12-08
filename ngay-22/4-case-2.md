# 4 · Case study 2 — Ảnh deepfake nhạy cảm của Taylor Swift lan truyền trên X

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Nền tảng X (trước đây là Twitter) và hình ảnh khiêu dâm giả mạo (deepfake) nhiều khả năng do công cụ AI tạo ảnh sinh ra, nhắm vào ca sĩ Taylor Swift |
| 2. Thời gian, địa điểm / bối cảnh | Cuối tháng 1/2024 · Mỹ và toàn cầu (trên mạng xã hội X) · sự cố lan truyền nội dung khiêu dâm giả mạo người thật không có sự đồng thuận |
| 3. AI được dùng để làm gì | Tạo sinh hình ảnh nhạy cảm giả mạo khuôn mặt và hình thể của người nổi tiếng (deepfake) mà không có sự đồng ý của nhân vật |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Sự cố đã xảy ra: hàng loạt hình ảnh nhạy cảm giả mạo Taylor Swift lan truyền nhanh chóng trên X. Do nội dung phát tán quá rộng, X đã phải tạm thời chặn người dùng tìm kiếm cụm từ "Taylor Swift" trên nền tảng, đồng thời Nhà Trắng lên tiếng bày tỏ lo ngại về tác động của ảnh giả mạo đối với phụ nữ |
| 5. Số liệu có nguồn | 47 triệu lượt xem đối với một bài đăng chứa ảnh khiêu dâm giả mạo Taylor Swift trên X trước khi tài khoản đăng tải bị đình chỉ (theo số liệu The New York Times được Reuters dẫn lại) — Reuters, 28/01/2024 [1] |
| 6. Nguồn | [1] "Taylor Swift searches blocked on X after fake explicit images spread" · Reuters · 28/01/2024 · https://www.reuters.com/technology/taylor-swift-searches-blocked-x-after-fake-explicit-images-spread-2024-01-28 <br> [2] "Fake online images of Taylor Swift alarm White House" · Reuters · 26/01/2024 · https://www.reuters.com/technology/fake-online-images-taylor-swift-alarm-white-house-2024-01-26/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Cuối tháng 1/2024, ảnh nhạy cảm giả mạo (được Reuters ghi nhận nhiều khả năng do AI tạo ra) nhắm vào Taylor Swift lan truyền trên X; một bài đăng đạt 47 triệu lượt xem trước khi tài khoản bị đình chỉ [1]. X đã tạm chặn tìm kiếm tên "Taylor Swift" để ứng phó [1], và Nhà Trắng bày tỏ quan ngại về tác động đối với phụ nữ [2]. <br> **Nhận định của tôi:** Sự cố cho thấy công cụ AI tạo ảnh dễ bị lạm dụng để tạo nội dung quấy rối tình dục số không đồng thuận, trong khi tốc độ kiểm duyệt của mạng xã hội chậm hơn rất nhiều so với tốc độ lan truyền, khiến nạn nhân gần như không thể xóa sạch dấu vết nội dung giả mạo. <br> **Chưa có bằng chứng:** Các bài báo Reuters [1], [2] không xác nhận chính xác tên công cụ AI tạo ảnh cụ thể nào đã sinh ra bộ ảnh này, không có thống kê tổng số lượt xem/chia sẻ trên tất cả các nền tảng khác ngoài X, và chưa xác định công khai danh tính đầy đủ của các cá nhân tạo ảnh ban đầu. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Thời điểm kẻ xấu vượt qua hàng rào kiểm duyệt của công cụ AI tạo ảnh để sinh ảnh nhạy cảm giả mạo người thật không đồng thuận, và khoảnh khắc bài đăng chứa ảnh giả được phát tán rộng rãi trên X trước khi bị gỡ bỏ [1] |
| 2. Stakeholder bị ảnh hưởng | Taylor Swift (nạn nhân trực tiếp, không phải người dùng công cụ tạo ảnh); phụ nữ và các nghệ sĩ/nhà sáng tạo nội dung khác có nguy cơ trở thành mục tiêu tương tự [2]; người dùng mạng xã hội X tiếp xúc nội dung độc hại; nền tảng X và các đơn vị phát triển công cụ AI tạo ảnh |
| 3. Failure mode | Bị vượt rào (misuse / jailbreak) — có căn cứ: người dùng ác ý lạm dụng công cụ AI để tạo ảnh khiêu dâm giả mạo người thật [1], [2] <br> Không chuyển người / kiểm duyệt thất bại (escalation failure) — có căn cứ: nền tảng X không chặn/gỡ kịp trước khi một bài đăng đạt 47 triệu lượt xem, buộc phải chặn tạm toàn bộ tìm kiếm tên nghệ sĩ [1] |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Safety system (bộ lọc an toàn của công cụ AI tạo ảnh không ngăn được yêu cầu tạo ảnh khiêu dâm người thật không đồng thuận, và hệ thống kiểm duyệt nội dung của X không phát hiện, gỡ bỏ kịp thời), vì nguồn [1], [2] không công bố kiến trúc kỹ thuật nội bộ nhưng xác nhận ảnh giả đã được sinh ra và lan truyền tới 47 triệu lượt xem trước khi tài khoản bị đình chỉ |
| 5. Harm xảy ra là gì? | Taylor Swift: bị xâm phạm nghiêm trọng danh dự, phẩm giá và quyền hình ảnh cá nhân khi ảnh khiêu dâm giả mạo lan truyền công khai (đã xảy ra [1], [2]). Phụ nữ và các nhà sáng tạo nội dung khác: nguy cơ bị quấy rối tình dục số và bôi nhọ danh dự bằng deepfake không đồng thuận (nguy cơ được Nhà Trắng cảnh báo [2]). Người dùng X: tiếp xúc nội dung giả mạo, độc hại và bị gián đoạn chức năng tìm kiếm (đã xảy ra [1]). Nền tảng X: tổn hại uy tín và đối mặt áp lực chính sách, pháp lý (đã xảy ra [1], [2]) |
| 6. Harm lens | Dignity loss (tổn hại phẩm giá, danh dự) · Privacy loss (xâm phạm quyền hình ảnh cá nhân) · Misinformation (hình ảnh giả mạo) |
| 7. Severity | Nghiêm trọng: Reuters [1], [2] ghi nhận hình ảnh khiêu dâm giả mạo không đồng thuận lan truyền rộng rãi, gây bức xúc lớn đến mức Nhà Trắng gọi đây là tình trạng đáng báo động đối với phụ nữ và X phải khẩn cấp chặn tìm kiếm tên nghệ sĩ |
| 8. Scale | 47 triệu lượt xem chỉ tính riêng một bài đăng chứa ảnh giả trên X trước khi tài khoản bị đình chỉ (số liệu The New York Times do Reuters dẫn lại [1]); tổng phạm vi lan truyền trên các nền tảng khác chưa có số liệu đầy đủ |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity đánh giá Nghiêm trọng dựa trên mô tả tác động xâm phạm phẩm giá, quấy rối bằng ảnh nhạy cảm giả mạo và phản ứng khẩn cấp từ X cùng Nhà Trắng [1], [2]. Scale dẫn đúng con số 47 triệu lượt xem của một bài đăng từ [1]. Probability và Frequency ghi Chưa đủ dữ liệu để đánh giá vì các nguồn [1], [2] chỉ đưa tin về một sự cố cụ thể, không có số liệu về xác suất vượt rào thành công hay tần suất sự cố trên toàn hệ thống |
