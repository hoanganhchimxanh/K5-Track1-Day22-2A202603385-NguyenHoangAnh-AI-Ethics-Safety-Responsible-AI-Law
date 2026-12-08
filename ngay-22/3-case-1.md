# 3 · Case study 1 — Getty Images kiện Stability AI về bản quyền dữ liệu huấn luyện Stable Diffusion

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Stability AI · mô hình AI tạo ảnh Stable Diffusion (bị nguyên đơn Getty Images khởi kiện) |
| 2. Thời gian, địa điểm / bối cảnh | Tháng 1–2/2023 · Anh và Mỹ (Tòa án Quận Delaware) · tranh chấp bản quyền kho ảnh thương mại dùng để huấn luyện mô hình AI tạo sinh hình ảnh |
| 3. AI được dùng để làm gì | Tạo ra hình ảnh mới từ mô tả văn bản (text-to-image) dựa trên dữ liệu hình ảnh và chú thích được dùng để huấn luyện mô hình |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Sự kiện pháp lý đã xảy ra (đang tranh chấp): Getty Images khởi kiện Stability AI tại Anh và Mỹ, cáo buộc công ty này sao chép và xử lý trái phép kho ảnh có bản quyền cùng chú thích, metadata để huấn luyện Stable Diffusion, đồng thời một số ảnh đầu ra còn tái tạo lại dấu bản quyền (watermark) Getty Images/iStock bị biến dạng |
| 5. Số liệu có nguồn | Hơn 12 triệu ảnh có bản quyền (cùng chú thích và metadata đi kèm) bị Getty Images cáo buộc Stability AI sao chép trái phép để huấn luyện Stable Diffusion — đơn kiện tại Tòa án Quận Delaware, 03/02/2023 [2], The Verge, 06/02/2023 [3] <br> "Hàng triệu" ảnh có bản quyền và metadata bị nêu trong thông cáo khởi kiện tại Anh — Getty Images Newsroom, 17/01/2023 [1] |
| 6. Nguồn | [1] "Getty Images Statement" · Getty Images Newsroom · 17/01/2023 · https://newsroom.gettyimages.com/en/getty-images/getty-images-statement <br> [2] "Getty Images (US), Inc. v. Stability AI, Inc. — Complaint (Case No. 1:23-cv-00135)" · U.S. District Court for the District of Delaware (bản lưu tại Copyright Alliance) · 03/02/2023 · https://copyrightalliance.org/wp-content/uploads/2023/02/Getty-Images-v.-Stability-AI-Complaint.pdf <br> [3] "Getty Images sues AI art generator Stable Diffusion in the US for copyright infringement" · The Verge · 06/02/2023 · https://www.theverge.com/2023/2/6/23587393/ai-art-copyright-lawsuit-getty-images-stable-diffusion |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** Getty Images đã khởi kiện Stability AI tại Anh (thông cáo 17/01/2023 [1]) và nộp đơn kiện tại Tòa án Quận Delaware, Mỹ (03/02/2023 [2], [3]), cáo buộc sao chép trái phép hơn 12 triệu ảnh có bản quyền cùng metadata để huấn luyện Stable Diffusion và tạo ra ảnh đầu ra mang watermark bị biến dạng. <br> **Nhận định của tôi:** Nếu mô hình tạo ảnh thương mại được huấn luyện trên kho dữ liệu có bản quyền mà không cấp phép, nhiếp ảnh gia và đơn vị lưu trữ ảnh sẽ mất nguồn thu bản quyền; đồng thời người sáng tạo nội dung dùng công cụ này cũng đối mặt rủi ro pháp lý nếu vô tình xuất bản ảnh chứa dấu watermark hoặc giống tác phẩm gốc. <br> **Chưa có bằng chứng:** Các nguồn [1]–[3] chỉ là thông cáo và đơn kiện của nguyên đơn, chưa phải phán quyết cuối cùng kết luận Stability AI vi phạm; chưa có kiểm toán độc lập xác nhận chính xác số lượng ảnh thực sự nằm trong tập huấn luyện và chưa có con số thiệt hại tài chính thực tế của từng nhiếp ảnh gia. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Thời điểm thu thập kho ảnh có bản quyền không xin phép đưa vào tập dữ liệu huấn luyện, và khoảnh khắc Stable Diffusion sinh ảnh đầu ra cho người dùng có chứa watermark hoặc chi tiết sao chép từ ảnh gốc [2] |
| 2. Stakeholder bị ảnh hưởng | Nhiếp ảnh gia và tác giả ảnh (không trực tiếp dùng Stable Diffusion); Getty Images (đơn vị sở hữu và cấp phép kho ảnh); người sáng tạo nội dung / doanh nghiệp dùng ảnh sinh ra từ Stable Diffusion; Stability AI |
| 3. Failure mode | Rò dữ liệu (privacy / data leak) — có căn cứ: đơn kiện [2] và The Verge [3] mô tả mô hình ghi nhớ và tái tạo lại dấu watermark Getty Images/iStock bị biến dạng từ dữ liệu huấn luyện có bản quyền trong ảnh đầu ra |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: Model (dữ liệu huấn luyện và khả năng ghi nhớ dữ liệu của mô hình) và Safety system (thiếu bộ lọc loại bỏ ảnh có bản quyền/watermark ở đầu vào và đầu ra), vì nguồn [2], [3] mô tả việc thu thập hơn 12 triệu ảnh không phép và ảnh đầu ra vẫn xuất hiện watermark bị méo nhưng không công bố kiến trúc nội bộ của hệ thống |
| 5. Harm xảy ra là gì? | Getty Images và các nhiếp ảnh gia: bị cáo buộc khai thác trái phép hơn 12 triệu ảnh không trả phí bản quyền và làm biến dạng nhãn hiệu/watermark (đã xảy ra tranh chấp pháp lý theo đơn kiện [2]; mức độ vi phạm và thiệt hại doanh thu cụ thể vẫn đang chờ phán quyết). Người sáng tạo nội dung dùng Stable Diffusion: nguy cơ vướng tranh chấp bản quyền hoặc nhãn hiệu khi sử dụng ảnh đầu ra còn dấu watermark (nguy cơ). Stability AI: gánh rủi ro pháp lý và chi phí kiện tụng tại Anh và Mỹ (đã xảy ra vụ kiện [1], [2]) |
| 6. Harm lens | Financial loss (thiệt hại tài chính / doanh thu bản quyền) · Opportunity loss (mất cơ hội thương mại hóa tác phẩm) · Dignity loss (xâm phạm quyền tác giả và uy tín thương hiệu) |
| 7. Severity | Cao: đơn kiện [2] mô tả hành vi bị cáo buộc xâm phạm trực tiếp kho tài sản trí tuệ cốt lõi ở quy mô thương mại và làm biến dạng nhãn hiệu/watermark của chủ sở hữu quyền tác giả |
| 8. Scale | Hơn 12 triệu ảnh có bản quyền cùng chú thích và metadata bị nguyên đơn cáo buộc sao chép trái phép [2], [3]; tuy nhiên số lượng nhiếp ảnh gia và người dùng cuối bị ảnh hưởng trực tiếp chưa được công bố cụ thể |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity đánh giá Cao dựa trên mô tả cáo buộc xâm phạm tài sản trí tuệ và nhãn hiệu thương mại trong đơn kiện [2]. Scale dẫn trực tiếp con số hơn 12 triệu ảnh theo cáo buộc của nguyên đơn [2], [3]. Probability và Frequency ghi Chưa đủ dữ liệu để đánh giá vì các nguồn [1]–[3] không công bố tỷ lệ ảnh đầu ra xuất hiện watermark hay tần suất phát sinh lỗi trên tổng số lượt tạo ảnh của người dùng |
