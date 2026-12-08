# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Tạo prompt tìm nguồn & gợi ý case | Viết prompt tìm nguồn cho ngành Content creator và gợi ý 5 sự cố có thật kèm nguồn gốc (Reuters, The Verge, Getty Images, Google Blog) | Chọn 3 case phù hợp (Getty Images kiện Stability AI, deepfake Taylor Swift trên X, tranh cãi giọng nói "Sky" của OpenAI) | Tự kiểm tra yêu cầu số liệu của Rubric; xếp 2 case có số liệu rõ ràng (>12 triệu ảnh, 47 triệu lượt xem) vào Case 1 và Case 2, xếp case giọng nói "Sky" (không có số liệu định lượng thiệt hại) vào Case 3 |
| Điền khung Brief Case & Harm Map | Hỗ trợ sắp xếp thông tin nguồn vào mẫu 7 mục Brief Case và 11 trường Harm Map cho 3 case | Đọc lại, tự mở kiểm tra từng đường dẫn nguồn gốc và đối chiếu số liệu, nhận định cá nhân trước khi nộp | Đã đối chiếu tiêu đề bài báo, ngày đăng, số liệu (>12 triệu ảnh từ đơn kiện 1:23-cv-00135 và 47 triệu lượt xem từ Reuters), giữ nguyên `Chưa đủ dữ liệu để đánh giá` cho các trường thiếu số liệu (Probability, Frequency) |
| Hoàn thiện Industry Risk Snapshot | Gợi ý cấu trúc 4 dòng đánh giá rủi ro cho ngành Content Creator bám theo tiêu chí Rubric và slide (NĐ 356/2025, QĐ 33/2026) | Tự đọc lại, điều chỉnh mức độ high stakes, nhóm đối tượng bị ảnh hưởng và thời điểm human review cho khớp với 3 case đã chọn | Đã kiểm tra đảm bảo mỗi dòng có đánh giá và lý do rõ ràng, không đưa dữ liệu cá nhân thật vào mục dữ liệu nhạy cảm |
