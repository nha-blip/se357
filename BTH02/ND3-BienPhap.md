# ND3 · So sánh biện pháp xử lý rủi ro

**Mô phỏng của Codex, chờ nhóm duyệt.** Ba mã tạm dẫn đầu lấy từ trang Ưu tiên. Sáu đề xuất lấy từ LOG-02 dòng 27–32, chiến thuật theo đề BTH02 trang 4. Nhóm cần xác nhận thứ hạng, phạm vi biện pháp, mức giảm và công sức trước khi ra quyết định.

## Cách đọc RRL

ND3 lấy Exposure trước từ ND2 cột H theo mã R. Mức giảm là phần tổn thất kỳ vọng mà một biện pháp riêng lẻ có thể ngăn được. Exposure sau bằng Exposure trước nhân với (1 − mức giảm). RRL bằng chênh lệch Exposure chia cho số người-giờ triển khai. RRL càng cao thì mỗi người-giờ càng giảm được nhiều điểm Exposure.

Các tỷ lệ dưới đây là giả định để so sánh, chưa được đo. Codex giả định mức giảm cao nhất khi hệ thống trực tiếp ngăn sự cố, thấp hơn khi cần người dùng phản hồi hoặc khi một phần thiệt hại đã xảy ra. Chi phí gồm giờ xây dựng và kiểm thử cho một lần triển khai, chưa tính công kiểm duyệt định kỳ.

| R · CM | Căn cứ chọn mức giảm giả định | Xây dựng + kiểm thử (người-giờ) | Exp trước → sau | RRL |
|---|---|---|---|---|
| R-03 · CM-01 | 30% vì nhắc gần hạn giúp người bỏ sót phản hồi, vẫn có người cố tình im lặng | 4 lập lịch nhắc + 2 thử hủy nhắc khi đã trả lời | 2,4 → 1,68 | **0,12000** |
| R-03 · CM-02 | 45% vì chuyển ca có cọc hoặc chưa rõ giúp rút ngắn chờ đợi, còn phụ thuộc người duyệt | 8 phân loại và chuyển ca + 4 thử các trạng thái cọc | 2,4 → 1,32 | 0,09000 |
| R-01 · CM-03 | 80% vì khóa cùng lúc với chốt ngăn chốt kép trong chợ, vẫn có thể bán ngoài chợ | 6 xử lý giao dịch + 4 thử chốt đồng thời | 2,28 → 0,456 | **0,18240** |
| R-01 · CM-04 | 40% vì kiểm tra mã ở bước giao có thể quá muộn để tránh mất chuyến đi | 5 đối chiếu mã + 3 thử mã sai hoặc hết hiệu lực | 2,28 → 1,368 | 0,11400 |
| R-05 · CM-05 | 35% vì khai lỗi kèm ảnh giúp phát hiện sai lệch trước hẹn, khó thấy lỗi ẩn | 4 sửa mẫu đăng + 2 thử thiếu ảnh hoặc thông tin | 1,95 → 1,2675 | **0,11375** |
| R-05 · CM-06 | 50% vì dừng nhận trước khi trả đủ hạn chế mất tiền, vẫn mất công đi và có thể tranh chấp cọc | 7 xử lý báo lỗi và hủy + 3 thử luồng có cọc và không cọc | 1,95 → 0,975 | 0,09750 |

Theo các giả định ban đầu, **CM-01** có RRL cao hơn cho R-03, **CM-03** cho R-01 và **CM-05** cho R-05. Với R-03 và R-05, phương án còn lại giảm được nhiều điểm hơn nhưng cần nhiều giờ hơn. Việc chọn cả tập theo ngân sách cần xét DDP và chỉ tính chi phí mỗi CM một lần.

Khi thử lại, sửa người-giờ ở ND3!G13:G18 và mức giảm từ 0% đến 100% ở K13:K18. B6:H8 chỉ hiển thị kết quả. Khi thứ hạng đổi, đối chiếu lại mã trong LOG-02 trước khi thay cặp so sánh. Bảng trên lưu kết quả mô phỏng ban đầu.
