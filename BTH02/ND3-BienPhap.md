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

## DDP · Chọn tập theo ngân sách

**Codex đặt toàn bộ trọng số, tác động và mức giảm để thử mô hình. Nhóm chưa xác nhận.** Bốn mục tiêu lấy từ [BTH01](../BaiThucHanh01_Bai1-4.md). Trong tình huống thử, giảm thiệt hại được ưu tiên cao nhất (35%) vì tiền chuyển ngoài chợ khó thu hồi. Bán kịp lúc chiếm 30% do hạn trả phòng, tìm đúng món 20% vì ảnh hưởng trực tiếp đến người mua, giảm lãng phí 15% vì còn cách tặng hoặc đổi đồ.

Mỗi ô tác động biểu diễn mức cản trở mục tiêu khi sự cố xảy ra, từ 0 (không ảnh hưởng) đến 1 (nghiêm trọng nhất). Codex ước lượng từng hàng theo tình huống trong ND2 và nguồn ở trang Căn cứ. Sáu mã cố định để giữ đúng quan hệ giữa rủi ro và biện pháp khi P thay đổi.

| Rủi ro | MT-01 Bán kịp | MT-02 Tìm đúng | MT-03 Giảm lãng phí | MT-04 Giảm thiệt hại | Căn cứ giả định |
|---|---:|---:|---:|---:|---|
| R-03 | 90% | 20% | 70% | 10% | Tin bị khóa có thể lỡ đợt bán và phải bỏ đồ. Chờ hủy ít khi trực tiếp gây mất tiền. |
| R-01 | 40% | 80% | 20% | 50% | Người mua đầu phải tìm lại và có thể đã đặt cọc. Món đồ vẫn có thể đến tay người thứ hai. |
| R-05 | 60% | 90% | 60% | 60% | Sai mô tả làm người mua chọn nhầm, có thể mất tiền hoặc trả lại đồ sát ngày chuyển đi. |
| R-09 | 20% | 10% | 10% | 80% | Thiếu chứng cứ chủ yếu làm khó việc xác minh thiệt hại sau giao dịch. |
| R-02 | 20% | 10% | 10% | 100% | Mất toàn bộ cọc trực tiếp gây thiệt hại tài chính dù món đồ còn có thể bán lại. |
| R-11 | 30% | 40% | 20% | 50% | Thiếu xác minh sinh viên có thể làm người mua bỏ qua tin phù hợp hoặc khó nhận diện người giả danh. |

DDP lấy P theo mã từ ND2. Severity bằng P nhân tổng tác động có trọng số. Loss của mỗi mục tiêu bằng trọng số nhân tổng các tích P × tác động. Hai cách cộng cùng cho **0,870200** điểm mỗi tuần. Thang này khác điểm hệ quả trong ND2.

Sáu mức giảm chính lấy từ cột K của ND3. Codex giả định thêm tác động chéo như sau.

- CM-02 giảm 25% R-02 nhờ kiểm tra cọc trước khi xử lý và 10% R-09 nhờ có hồ sơ chuyển ca.
- CM-04, CM-05, CM-06 lần lượt giảm 20%, 10%, 30% R-09. Mã chốt giúp đối chiếu người nhận, ảnh đăng chỉ cho biết tình trạng ban đầu, ảnh khi báo lỗi sát thời điểm giao nhất.
- Các ô còn lại bằng 0 vì chưa có cơ chế trực tiếp để tính thêm lợi ích. Cả sáu biện pháp đều chưa giải quyết R-11.

Theo đề BTH02 trang 4–5, mỗi biện pháp chỉ tính công một lần. Mỗi biện pháp tiếp theo giảm trên phần còn lại. Ví dụ, CM-02 và CM-05 cùng giảm R-09 được 1 − 0,9 × 0,9 = 19%. Trang Tổ hợp cộng các tỷ lệ giảm gộp nhân Severity tương ứng. Cột P bỏ trống khi vượt hạn mức hoặc dữ liệu chưa hợp lệ. Khi hòa điểm, chọn tập ít người-giờ nhất, rồi lấy mã tập nhỏ nhất.

**Kết quả mô phỏng ban đầu.** Có 43 trong 64 tập đáp ứng ngân sách 60% × 52 = 31,2 người-giờ. Tập 22 gồm **CM-02, CM-03, CM-05** dùng 28 người-giờ và giảm 0,329895 điểm mỗi tuần. Tập 42 gồm CM-02, CM-04, CM-06 dùng 30 người-giờ và giảm 0,328340 điểm. Chênh lệch chỉ 0,001555 điểm nên nhóm cần rà lại mức giảm, nhất là các giả định về chứng cứ. Xem kết quả cập nhật ở LOG-02 dòng 34.

**REQ-N-01 dự thảo · R-03 · CM-02 · REQ-15, REQ-16.** Khi quá hạn phản hồi hủy mà có cọc hoặc chưa rõ tình trạng cọc, chợ chuyển hồ sơ cho người kiểm duyệt. Chờ A xác định hạn phản hồi và quyết định đưa vào REQ-v2. Nếu tập chọn thay đổi, cần kiểm tra lại nguồn đề xuất ở LOG-02 dòng 35.
