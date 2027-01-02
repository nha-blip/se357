# ND3 · Biện pháp bổ sung cho chợ đồ cũ

**Đề xuất thử tập 57** gồm CM-01, CM-04, CM-05 và CM-08. Bốn biện pháp nhắc trước hạn, giảm chuyến đi hụt và giữ căn cứ đối chiếu khi đồ sai mô tả. Kết quả dựa trên số thử của Codex, chưa phải lựa chọn của nhóm. Xem [căn cứ ND2](ND2-CanCu.md) và [bảng tính](BTH02_LOG-02_ND2.xlsx).

## Quy tắc phải giữ trong mọi phương án

Theo [PR #4](https://github.com/nha-blip/se357/pull/4), hai quy tắc sau thuộc phạm vi cơ bản của REQ-16. Loại cả chi phí và hiệu quả của chúng khỏi danh sách tùy chọn. Ngân sách DDP chỉ dành cho phần bổ sung.

- **CM-02 / X-04**. Hết hạn trả lời đề nghị hủy mà bên kia im lặng, chỉ tự hủy nếu cả hai đã xác nhận chưa cọc và chưa có mốc nhận tiền hay nhận đồ. Khi không đủ điều kiện đó, chợ chuyển giao dịch sang chờ xác minh.
- **CM-06 / X-05**. Người mua đang kiểm tra, chưa trả đủ, thấy đồ khác mô tả và gửi lý do kèm ảnh thì hủy ngay. Bước này ưu tiên hơn X-04. Hoàn cọc và xử lý lại tin là hai việc riêng.

**REQ-N-01 đề xuất cho A** (R-03, R-09, CM-02). Khi hết hạn trả lời đề nghị hủy mà bên còn lại chưa trả lời, chợ chuyển giao dịch cho người kiểm duyệt xác minh nếu đã trao tiền hoặc đồ, đã cọc hoặc chưa rõ tình trạng cọc. TS-02 đề xuất 24 giờ từ lúc gửi thông báo. Không áp dụng cho X-05. Ca kiểm thử gồm không cọc nhưng đã trả đủ, đã giao đồ nhưng chưa trả tiền, và chỉ một bên xác nhận chưa cọc. Cả ba phải sang K5.

Đề xuất giữ mã REQ-N-01 dưới REQ-16 để A truy xuất khi lập REQ-v2. Với REQ-46, chỉ cấp người kiểm duyệt được phân công quyền xem mốc tiền, đồ, cọc và chứng cứ của giao dịch được chuyển đến. Kết thúc xử lý thì thu hồi quyền. Nếu phải tách thành một mục mới trong danh sách 30 yêu cầu, nhóm có thể cân nhắc gộp REQ-41 và REQ-42 về xem uy tín người bán.

## RRL theo từng rủi ro

RRL bằng (Exposure trước − Exposure sau) chia số người-giờ. Exposure sau bằng Exposure trước × (1 − mức giảm). Cột G và K trang ND3 lần lượt chứa công sức và mức giảm thử. Số giờ gồm xây dựng và kiểm thử, chưa gồm vận hành thường xuyên. Nhóm cần thay số thử, ghi người ước lượng và căn cứ trước khi dùng.

| Rủi ro, biện pháp | Phần bổ sung và căn cứ giả định | Giảm | Giờ xây dựng + thử | Exp trước → sau | RRL |
|---|---|---:|---:|---:|---:|
| R-03, CM-01 | Nhắc trước hạn. Không xử lý được người cố tình im lặng. | 30% | 4 + 2 | 2,40 → 1,68 | 0,12000 |
| R-03, CM-07 | Kiểm tra biên nhận K5, thử lại và báo quản trị khi chuyển lỗi. Vẫn phụ thuộc người kiểm duyệt. | 45% | 8 + 4 | 2,40 → 1,32 | 0,09000 |
| R-01, CM-03 | REQ-24 đã khóa từng tin. Phát hiện tin trùng của cùng người bán chỉ giảm rủi ro ở tin khác trong chợ, không chặn PVC-06. | 20% | 6 + 4 | 2,28 → 1,824 | 0,04560 |
| R-01, CM-04 | Hỏi người bán còn đồ trước giờ hẹn và báo người mua nếu đã giao hoặc chưa xác nhận. Không tự hủy vì thiếu trả lời. | 40% | 5 + 3 | 2,28 → 1,368 | 0,11400 |
| R-05, CM-05 | REQ-09 đã có mô tả và ảnh thật. Thêm danh sách lỗi theo loại đồ, cảnh báo câu trả lời mâu thuẫn. Vẫn có lỗi ẩn. | 35% | 4 + 2 | 1,95 → 1,2675 | 0,11375 |
| R-05, CM-08 | Lưu phiên bản tin tại lúc chốt để đối chiếu khi tin bị sửa. Không trì hoãn X-05. | 35% | 7 + 3 | 1,95 → 1,2675 | 0,06825 |
| R-11, CM-09 | Thử kênh xác minh dự phòng với trường. Nếu không có kênh được phép, giữ trạng thái chưa xác minh. | 50% | 6 + 4 | 1,50 → 0,75 | 0,07500 |

CM-01, CM-04 và CM-05 dẫn ba cặp RRL trong ví dụ. DDP xét sáu biện pháp, thay CM-03 bằng CM-09 vì CM-03 không xử lý điểm hỏng đơn C1 và có RRL thấp hơn CM-04. CM-09 giúp đánh giá chi phí khi cần ưu tiên xác minh sinh viên.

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

Trang DDP dùng sáu cột theo thứ tự R-03, R-01, R-05, R-09, R-02, R-11. Ngoài mức giảm chính liên kết từ ND3, các ô tác động chéo cũng là giả định thử.

- CM-07 giảm 10% R-09 và 15% R-02 nhờ biên nhận chuyển hồ sơ có cọc.
- CM-04, CM-05 và CM-08 giảm lần lượt 20%, 10% và 30% R-09 nhờ phản hồi trước hẹn, danh sách lỗi và bản tin gốc. CM-08 giảm thêm 15% R-02 nhờ lưu điều kiện cọc lúc chốt.
- Các tác động khác đặt bằng 0 khi chưa có căn cứ. Hiệu quả gộp trên một rủi ro là 1 trừ tích các phần còn lại. Ví dụ 10% và 30% cùng áp dụng cho R-09 cho kết quả 37%.

## Độ nhạy và quyết định

Ở bản trước, 8/11 ô mức giảm khác 0 có thể làm đổi tập khi dịch 5 điểm phần trăm theo [phép thử của A](https://github.com/nha-blip/se357/pull/5#discussion_r5117609114). Chênh lệch 0,001555 chỉ thuộc mô hình cũ. Không so trực tiếp mã tập giữa hai phiên bản vì danh sách CM đã đổi.

**Mô hình mới.** Các cột C–H trang Tổ hợp lần lượt là CM-01, CM-07, CM-09, CM-04, CM-05, CM-08. Có 43/64 tập trong ngân sách 60% × 52 = 31,2 người-giờ. Khi hòa điểm, chọn chi phí thấp hơn rồi đến mã tập nhỏ hơn.

| Tập | Biện pháp | Người-giờ | Hiệu quả thử | Đánh đổi |
|---|---|---:|---:|---|
| 57 | 01, 04, 05, 08 | 30 | 0,3040315 | Phòng lỗi trước hẹn và giữ chứng cứ sau chốt |
| 42 | 07, 04, 08 | 30 | 0,30034225 | Tăng độ tin cậy khi chuyển hồ sơ, bỏ nhắc trước hạn và danh sách lỗi |
| 29 | 01, 09, 04, 05 | 30 | 0,2779900 | Tập cao nhất có cả xác minh dự phòng và xử lý điểm hỏng C1 |

Thay từng ô rồi khôi phục trước lần thử tiếp theo. Với 12 mức giảm khác 0, tăng và giảm riêng 5 điểm phần trăm cho 24 lần thử. Có 4 lần chuyển từ tập 57 sang 42. Ví dụ giảm ND3!K17 từ 35% xuống 30%. Với 6 chi phí thay riêng ±2 người-giờ, 6/12 lần chuyển sang tập 27. Ví dụ giảm ND3!G13 từ 6 còn 4 thì tổng công giảm còn 50, ngân sách thành 30 và tập 27 đạt 0,3072325.

Ưu tiên thử 57 vì CM-04 nhắm vào tình huống P03 kể, còn CM-05 giúp tránh sai mô tả trước khi người mua di chuyển. X-04 và X-05 vẫn phải hoạt động dù chọn tập nào. Nếu thử nghiệm cho thấy thất lạc hồ sơ K5 nhiều hơn dự kiến, cân nhắc 42. Nếu trường yêu cầu kênh xác minh dự phòng trước khi triển khai, cân nhắc 29. Nhóm cần xác nhận giả định trước khi đưa lựa chọn vào LOG-02.

## Bàn giao ND4

Chỉ dùng [ND4-AHP.xlsx của A ở PR #6](https://github.com/nha-blip/se357/pull/6). B tự chấm 28 cặp tại `Diem_B` cho REQ-33, 39, 20, 35, 24, 16, 29 và 40. Sau khi nhóm điền `ThongNhat`, kiểm tra cả hai CR ≤ 0,1 trước khi dùng kết quả.
