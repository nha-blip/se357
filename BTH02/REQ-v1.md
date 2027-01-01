# BTH02 – Danh sách yêu cầu sạch (REQ-v1)

Bản nháp của A, đã sửa theo góp ý của B. B đã duyệt ở PR #2, còn chờ C. Danh sách rút từ 52 yêu cầu của BTH01 xuống **30 yêu cầu**: 24 chức năng, 3 phi chức năng, 2 ràng buộc, 1 giả định.

**Quy ước.** Yêu cầu giữ lại dùng nguyên mã BTH01. REQ-53 đến REQ-56 là mục mới, bổ sung loại còn thiếu. Mã REQ-N để dành cho yêu cầu sinh ra từ biện pháp ở ND3. Cột Nguồn dùng mã của BTH01: PV, PVB, PVC là phỏng vấn, Q là câu khảo sát, S là tài liệu, QD là đề xuất của P01, LOG và VX là mục còn mở. Dấu **?** là mục mơ hồ hoặc nghi ngờ, giải thích ở phần 2.

## 1. Danh sách yêu cầu

### Tin đăng và tìm kiếm

| Mã | Mô tả | Loại | Nguồn | Gộp từ | ? |
|---|---|---|---|---|---|
| REQ-33 | Người bán đăng tin theo một mẫu thống nhất, gồm tên món đồ, danh mục, nơi giao và khung giờ giao, riêng giáo trình có thêm mã môn và phiên bản. | Chức năng | PV-01, PV-03, PV-BS-01, PVB-02, PVB-10, PVC-03, PVC-04, PVC-10, Q4, Q20, Q21 | 03, 06, 48, 51 | |
| REQ-49 | Người bán ghi giá trước khi tin được công khai. | Chức năng | PV-01, PV-03, PVB-10, PVC-01, PVC-04, Q4, Q20, Q21 | 07 | ? |
| REQ-09 | Tin đăng cho biết tình trạng món đồ bằng mô tả và ảnh thật, gồm cả lỗi đã biết. | Chức năng | PV-03, PVB-10, PVC-03, PVC-04, Q7, Q20, Q21 | 08, 50 | ? |
| REQ-56 | Tin đăng cho biết người bán có yêu cầu đặt cọc hay không. | Chức năng | PVB-10, PVB-05, S03, LOG-09 | Mới | ? |
| REQ-30 | Chủ đồ nêu rõ muốn bán, đổi hay tặng miễn phí. | Chức năng | S06, S07 | | ? |
| REQ-34 | Tin hiển thị trạng thái còn hàng, đang giữ chỗ hoặc đã bán. | Chức năng | PVB-10, PVC-10, Q4, Q20, Q21 | | |
| REQ-39 | Người mua tìm tin theo tên món đồ, với giáo trình thì theo mã môn và phiên bản. | Chức năng | PV-02, PVC-02, PVC-03, PVC-10 | 04 | |
| REQ-28 | Người mua lọc tin theo giá, khu vực, danh mục và tình trạng món đồ. | Chức năng | PV-02, S04, PVC-10, Q8, Q21 | 05, 47 | |
| REQ-54 | Trạng thái của tin được cập nhật trong một thời hạn định trước sau mỗi lần giữ chỗ, chốt mua hoặc bán. | Phi chức năng | PVB-10, PVC-10, Q4, Q20 | Mới | ? |

### Duyệt tin và báo cáo vi phạm

| Mã | Mô tả | Loại | Nguồn | Gộp từ | ? |
|---|---|---|---|---|---|
| REQ-20 | Tin được máy hoặc người kiểm duyệt duyệt trước khi công khai. | Chức năng | PV-10, PV-BS-02, PVB-02, PVB-03, Q9 | | |
| REQ-22 | Chợ chuyển tin có từ ngữ, ảnh đáng ngờ hoặc khó kiểm tra tự động cho người kiểm duyệt trước khi đăng. | Chức năng | QD-02, PVB-04, PVB-05 | | |
| REQ-53 | Mỗi tin chờ duyệt có kết quả trong một thời hạn định trước. | Phi chức năng | PVB-02, LOG-04 | Mới | ? |
| REQ-19 | Người dùng gửi được báo cáo vi phạm, kèm bằng chứng nếu có. | Chức năng | PV-09, PVB-06, PVC-10 | 44 | |

### Trao đổi, giữ chỗ và chốt mua

| Mã | Mô tả | Loại | Nguồn | Gộp từ | ? |
|---|---|---|---|---|---|
| REQ-10 | Hai bên nhắn tin được với nhau để hỏi về món đồ và thương lượng giá trước khi chốt mua. | Chức năng | PV-03, PV-04, PV-05, PV-10, PVC-05, PVC-07, Q14 | 11 | ? |
| REQ-32 | Hai bên trao đổi về món đồ mà không phải công khai thông tin liên hệ cá nhân. | Phi chức năng | PV-04, PV-10, S10 Điều 3, PVC-05 | | |
| REQ-12 | Khi nhiều người hỏi mua, người bán tự chọn người mua theo giá hoặc thứ tự liên hệ. | Chức năng | PV-05, Q10 | | ? |
| REQ-35 | Người bán giữ chỗ món đồ cho một người mua đến một hạn mà cả hai bên đều biết. | Chức năng | PVC-06, PVC-10 | 36 | ? |
| REQ-37 | Việc giữ chỗ tự kết thúc khi hết hạn. | Chức năng | PVC-08, PVC-10 | | ? |
| REQ-13 | Hai bên đều nhận biết được thời điểm đã chốt mua. | Chức năng | PV-05, PVC-06 (suy luận) | | ? |
| REQ-24 | Chợ khóa tin ngay khi có người chốt mua thành công đầu tiên. | Chức năng | QD-04, Q10 | | ? |

### Hủy, thanh toán và giao nhận

| Mã | Mô tả | Loại | Nguồn | Gộp từ | ? |
|---|---|---|---|---|---|
| REQ-15 | Chợ chuyển đề nghị hủy đến bên còn lại và thông báo cho hai bên khi giao dịch được xác nhận đã hủy. | Chức năng | PV-07, PVC-08 | 38 | ? |
| REQ-16 | Giao dịch chỉ được coi là đã hủy khi hai bên đồng ý. | Chức năng | PV-07, Q15 | | ? |
| REQ-29 | Chợ ghi riêng mốc người bán nhận tiền và mốc người mua nhận đồ. | Chức năng | PV-06, QD-01, S03, PVC-07, card sort P01 và P03 | 14 | |
| REQ-21 | Hai bên tự thu xếp thanh toán và giao nhận. | Ràng buộc | QD-01, PVC-07 | | |
| REQ-45 | Người mua được kiểm tra món đồ trước khi trả tiền. | Ràng buộc | PVC-07, PVC-11 | | ? |

### Uy tín và đánh giá

| Mã | Mô tả | Loại | Nguồn | Gộp từ | ? |
|---|---|---|---|---|---|
| REQ-40 | Người mua biết người bán đã được xác minh là sinh viên cùng trường hay chưa. | Chức năng | PVC-10, PVC-11, Q21 | | |
| REQ-55 | Trường cho phép một cách xác minh người dùng đang là sinh viên. | Giả định | VX5, PVC-11 | Mới | ? |
| REQ-17 | Sau khi nhận đồ, người mua đánh giá món đồ, tối đa một lần cho mỗi giao dịch. | Chức năng | PV-08, PVC-09, QD-05 | 18, 25 | ? |
| REQ-41 | Người mua xem đánh giá của người mua trước về người bán. | Chức năng | PVC-09, PVC-10, Q21 | | ? |
| REQ-42 | Người mua xem lịch sử giao dịch của người bán. | Chức năng | PVC-10, Q21 | | ? |

## 2. Mục mơ hồ hoặc nghi ngờ

| Mã | Điểm cần làm rõ | Xử lý ở |
|---|---|---|
| REQ-12, REQ-24 | Người bán hết quyền chọn người mua từ lúc nào? Ở Q10, 17/51 người chọn "tùy trường hợp" (LOG-01). | ND1 |
| REQ-13 | Hành động nào được tính là chốt mua? Chưa ai nói trực tiếp, nhóm suy luận từ phỏng vấn. | ND1 |
| REQ-35, REQ-37 | Ai đặt hạn giữ chỗ và hạn bao lâu? Hết hạn có chấm dứt giao dịch khi đã cọc không (LOG-15)? | ND1, ND5 |
| REQ-15, REQ-16 | P01 cần hai bên đồng ý mới hủy. P03 muốn được báo khi bên kia hủy, hoặc giữ chỗ tự hết hạn (PVC-08). Nếu bên kia từ chối (12/19 ở Q15) hoặc im lặng thì sao (BTH01/LOG-02)? REQ-15 đang gồm hai ý, tách ra khi viết lại theo mẫu. | ND1, ND5 |
| REQ-17, REQ-41 | Cùng chữ "đánh giá" nhưng một bên là món đồ, một bên là người bán (LOG-11). Chưa có yêu cầu nào cho phép người mua đánh giá người bán, nên REQ-41 chưa có dữ liệu để hiển thị. | ND1, thuật ngữ v2 |
| REQ-42 | Mâu thuẫn với việc bảo vệ thông tin cá nhân ở REQ-32. Được xem những dữ liệu nào (LOG-16)? | ND1 |
| REQ-45 | Chợ không can thiệp được vào lúc hai bên gặp nhau (REQ-21). Trong 32 người đã mua, 5 người trả đủ tiền trước khi nhận (Q12). | ND1, ND2 |
| REQ-45, REQ-56 | "Trả tiền" ở REQ-45 gồm cả tiền cọc hay chỉ là thanh toán đủ? Riêng việc công khai điều kiện cọc thì không trái với REQ-45. Chỉ có thể xung đột khi người bán bắt buộc cọc trước khi cho xem đồ (LOG-09). | ND1 |
| REQ-10 | Nhắn trong chợ hay qua ứng dụng ngoài? Q14 không có kênh nào vượt trội (LOG-06). | ND1 |
| REQ-49, REQ-30 | Tin tặng hoặc đổi đồ có phải ghi giá không? | ND1 |
| REQ-30 | Chỉ có nguồn tài liệu. Ở Q19 không ai chọn tặng hoặc đổi. | ND4 |
| REQ-09 | Ảnh là bắt buộc hay chỉ khi có? REQ-08 ghi "nếu có", nhóm của P02 thì yêu cầu ảnh. | ND5 |
| REQ-53, REQ-54 | Chưa có mốc bắt đầu, mốc kết thúc và ngưỡng đo. P02 ước tính chờ duyệt từ 15 phút đến vài tiếng (PVB-02). | ND5 |
| REQ-55 | Chưa hỏi phía trường. Nếu trường không hỗ trợ xác minh thì REQ-40 không thực hiện được, cần đưa vào bảng rủi ro. | ND2 |

**Đã làm rõ.** P01 trả lời bổ sung (PV-BS-02, A ghi lại ngày 01/01/2027): máy kiểm tra trước khi đăng cũng được, không bắt buộc người duyệt từng tin. Vì vậy REQ-20 và REQ-22 cùng thỏa được. Ở ND4 vẫn so sánh các phương án duyệt vì chúng khác nhau về thời gian chờ và công sức.

**Gợi ý 15 REQ cho ma trận xung đột ở ND1:** REQ-12, 13, 15, 16, 17, 20, 22, 24, 32, 35, 37, 41, 42, 45, 56.

## 3. Các yêu cầu không còn đứng riêng

**Chuyển thành mục tiêu (4).** Đây là mục tiêu kinh doanh đã có sẵn ở mục 1.3 của BTH01.

| REQ | Mục tiêu |
|---|---|
| REQ-01 | MT-01 · Bán kịp lúc |
| REQ-02 | MT-02 · Tìm đúng món |
| REQ-26 | MT-03 · Giảm lãng phí |
| REQ-27 | MT-04 · Giảm thiệt hại |

**Gộp (17).** Nguồn của yêu cầu cũ đã được chuyển sang yêu cầu mới.

| REQ cũ | Gộp vào | Lý do |
|---|---|---|
| REQ-03, 06, 48, 51 | REQ-33 | Đều là nội dung của mẫu tin đăng |
| REQ-07 | REQ-49 | Người mua biết giá khi người bán đã ghi giá |
| REQ-08, 50 | REQ-09 | Ảnh là một cách cho biết tình trạng |
| REQ-04 | REQ-39 | Cùng là tìm tin |
| REQ-05, 47 | REQ-28 | Cùng là lọc tin |
| REQ-44 | REQ-19 | Bằng chứng là một phần của báo cáo vi phạm |
| REQ-11 | REQ-10 | Thương lượng diễn ra khi nhắn tin |
| REQ-36 | REQ-35 | Hạn giữ chỗ là một phần của việc giữ chỗ |
| REQ-38 | REQ-15 | Thông báo kết quả hủy được giữ trong REQ-15, mở rộng cho cả hai bên |
| REQ-14 | REQ-29 | Mốc nhận tiền là một trong hai mốc |
| REQ-18, 25 | REQ-17 | Cùng là người mua đánh giá món đồ sau khi nhận. Bỏ cách "qua bình luận" vì ai cũng bình luận được |

**Hoãn (5).** Xem lại khi chốt REQ-v2. REQ-23, 46 và 52 vẫn được dùng làm đầu vào cho rủi ro ở ND2: chờ hủy kéo dài, thiếu dữ liệu giải quyết tranh chấp, giao nhầm người nhận thay.

| REQ | Lý do |
|---|---|
| REQ-23 · Tạm ngừng xác nhận đã bọc hàng khi chờ hủy | Chỉ P01 đề xuất. Chưa rõ giao trực tiếp có cần mốc bọc hàng không (LOG-03) |
| REQ-31 · Biết hạn lấy đồ khi chủ đồ trả phòng | Chỉ có nguồn tài liệu, chưa phỏng vấn sinh viên sắp ra trường |
| REQ-43 · Người duyệt yêu cầu bổ sung ảnh | Phụ thuộc phương án duyệt tin được chọn ở ND4 |
| REQ-46 · Người quản lý theo dõi trạng thái giao dịch | Chỉ P02 đề xuất, cần xét quyền riêng tư trước |
| REQ-52 · Người nhận thay xác nhận bàn giao | Là trường hợp riêng (8/43 người từng giao nhận ở Q17, xem tần suất trong kế hoạch, mục 4). Có thể đưa lại ở ND3 nếu rủi ro giao nhầm cao |

## 4. Ba điểm cần duyệt

B đã đồng ý cả ba điểm ngày 01/01/2027. A chốt giữ 30 yêu cầu. C báo lại nếu kịch bản cần mục nào đã hoãn.

1. **Bốn mục mới:** REQ-53 đến REQ-56 là suy luận của nhóm từ nguồn BTH01, không phải lời nguyên văn của người được phỏng vấn.
2. **REQ-45 là ràng buộc:** BTH01 xếp mục này là chức năng. A đổi loại vì đây là quy tắc hai bên tự tuân theo, chợ không tự thực hiện được.
3. **Năm mục hoãn:** có mục nào cần cho kịch bản của C hoặc rủi ro của B thì đưa lại ngay. Danh sách đang ở mức tối đa 30, nên thêm một mục thì phải gộp hoặc hoãn một mục khác.
