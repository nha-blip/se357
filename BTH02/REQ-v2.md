# BTH02 – Danh sách yêu cầu REQ-v2

**Bản nháp của A, chưa chốt.** Còn chờ mức ưu tiên từ [bảng tính AHP](ND4-AHP.xlsx), mã rủi ro R-xx (ND2), yêu cầu mới REQ-N (ND3) và phương án duyệt tin (ND4). Giảng viên ký nhận REQ-v2 sau khi các phần này đủ.

**Quy ước**

- **Chấp nhận:** giữ nguyên nội dung từ [REQ-v1](REQ-v1.md). **Sửa:** đổi nội dung theo [ND1](ND1-XungDot.md) hoặc [ND5](ND5-DacTa.md). **Hoãn:** chưa làm ở phiên bản này. Không có yêu cầu nào bị loại.
- **Ưu tiên:** "AHP" là 8 yêu cầu được so sánh cặp, điền sau khi nhóm chấm điểm. "Nhóm xếp" là yêu cầu không so sánh cặp, nhóm xếp vào làm trước, làm sau hoặc hoãn sau khi có kết quả AHP.
- **Rủi ro:** để trống đến khi B và C xong ND2.
- Nguồn của từng yêu cầu xem ở REQ-v1, trừ nguồn mới ghi ở cột Liên kết.

## 1. Danh sách yêu cầu

### Tin đăng và tìm kiếm

| Mã | Mô tả | Loại | Trạng thái | Ưu tiên | Liên kết | Rủi ro |
|---|---|---|---|---|---|---|
| REQ-33 | Người bán đăng tin theo một mẫu thống nhất, gồm tên món đồ, danh mục, nơi giao và khung giờ giao, riêng giáo trình có thêm mã môn và phiên bản. | Chức năng | Chấp nhận | AHP | – | |
| REQ-49 | Người bán ghi giá trước khi tin được công khai. | Chức năng | Chấp nhận | Nhóm xếp | – | |
| REQ-09 | Tin đăng cho biết tình trạng món đồ bằng mô tả và ảnh thật, gồm cả lỗi đã biết. | Chức năng | Chấp nhận | Nhóm xếp | – | |
| REQ-56 | Chợ chỉ cho phép người bán ghi yêu cầu đặt cọc trên tin có giá từ 300.000 đồng trở lên. | Chức năng | Sửa | Nhóm xếp | X-06, PVC-BS-01 | |
| REQ-30 | Chủ đồ nêu rõ muốn bán, đổi hay tặng miễn phí. | Chức năng | Chấp nhận | Nhóm xếp | – | |
| REQ-34 | Tin hiển thị trạng thái còn hàng, đang giữ chỗ hoặc đã bán. | Chức năng | Chấp nhận | Nhóm xếp | – | |
| REQ-39 | Người mua tìm tin theo tên món đồ, với giáo trình thì theo mã môn và phiên bản. | Chức năng | Chấp nhận | AHP | – | |
| REQ-28 | Người mua lọc tin theo giá, khu vực, danh mục và tình trạng món đồ. | Chức năng | Chấp nhận | Nhóm xếp | – | |
| REQ-54 | Chợ hiển thị trạng thái mới của tin trong 1 phút sau khi tin được giữ chỗ, hết giữ chỗ, chốt mua, mở bán lại hoặc đã bán. | Phi chức năng | Sửa | Nhóm xếp | ND5 (TS-04) | |

### Duyệt tin và báo cáo vi phạm

| Mã | Mô tả | Loại | Trạng thái | Ưu tiên | Liên kết | Rủi ro |
|---|---|---|---|---|---|---|
| REQ-20 | Tin được kiểm tra tự động hoặc kiểm duyệt trước khi công khai. | Chức năng | Sửa | AHP | X-09, PV-BS-02. Xem lại theo phương án duyệt ở ND4 | |
| REQ-22 | Chợ chuyển tin có từ ngữ, ảnh đáng ngờ hoặc khó kiểm tra tự động cho người kiểm duyệt trước khi đăng. | Chức năng | Chấp nhận | Nhóm xếp | X-09. Xem lại theo phương án duyệt ở ND4 | |
| REQ-53 | Chợ trả kết quả duyệt trong 2 giờ cho mỗi tin được gửi từ 7h đến 22h. | Phi chức năng | Sửa | Nhóm xếp | ND5 (TS-05). Xem lại theo phương án duyệt ở ND4 | |
| REQ-19 | Người dùng gửi được báo cáo vi phạm, kèm bằng chứng nếu có. | Chức năng | Chấp nhận | Nhóm xếp | X-04 | |

### Trao đổi, giữ chỗ và chốt mua

| Mã | Mô tả | Loại | Trạng thái | Ưu tiên | Liên kết | Rủi ro |
|---|---|---|---|---|---|---|
| REQ-10 | Hai bên nhắn tin được với nhau để hỏi về món đồ và thương lượng giá trước khi chốt mua. | Chức năng | Chấp nhận | Nhóm xếp | – | |
| REQ-32 | Chợ không hiển thị số điện thoại, email hoặc tài khoản mạng xã hội của một người cho người khác nếu người đó chưa tự chia sẻ. | Phi chức năng | Sửa | Nhóm xếp | X-07, ND5 | |
| REQ-12 | Khi nhiều người đề nghị mua, người bán tự chọn người mua, trừ khi món đồ đang được giữ chỗ. | Chức năng | Sửa | Nhóm xếp | X-01, X-02, X-04 | |
| REQ-35 | Người bán giữ chỗ món đồ cho một đề nghị mua đến hạn giữ chỗ do người bán chọn. | Chức năng | Sửa | AHP | X-02, ND5 (TS-01) | |
| REQ-37 | Việc giữ chỗ chưa chốt mua tự kết thúc khi hết hạn. | Chức năng | Sửa | Nhóm xếp | X-03 | |
| REQ-13 | Khi người bán xác nhận một đề nghị mua, chợ báo cho cả hai bên rằng giao dịch đã được chốt mua. | Chức năng | Sửa | Nhóm xếp | X-01, ND5 (TS-03) | |
| REQ-24 | Chợ khóa tin từ lúc giao dịch được chốt mua cho đến khi tin được mở bán lại hoặc chuyển sang đã bán. | Chức năng | Sửa | AHP | X-01, X-05 | |

### Hủy, thanh toán và giao nhận

| Mã | Mô tả | Loại | Trạng thái | Ưu tiên | Liên kết | Rủi ro |
|---|---|---|---|---|---|---|
| REQ-15 | Gồm 15a: chợ chuyển đề nghị hủy kèm hạn trả lời cho bên còn lại. 15b: chợ báo cho hai bên kèm lý do khi giao dịch đã hủy. | Chức năng | Sửa | Nhóm xếp | X-04, ND5 (TS-02, TS-03) | |
| REQ-16 | Giao dịch đã chốt mua chỉ được hủy trong các trường hợp ghi ở bảng quyết định về hủy. | Chức năng | Sửa | AHP | X-03, X-04, X-05, ND5 (bảng 3.2) | |
| REQ-29 | Chợ ghi riêng tình trạng cọc, mốc nhận đủ tiền và mốc nhận đồ theo xác nhận của hai bên. | Chức năng | Sửa | AHP | X-04 | |
| REQ-21 | Hai bên tự thu xếp thanh toán và giao nhận. | Ràng buộc | Chấp nhận | Bắt buộc | X-05 | |
| REQ-45 | Người mua được kiểm tra món đồ trước khi thanh toán đủ. | Ràng buộc | Sửa | Bắt buộc | X-05, X-06 | |

### Uy tín và đánh giá

| Mã | Mô tả | Loại | Trạng thái | Ưu tiên | Liên kết | Rủi ro |
|---|---|---|---|---|---|---|
| REQ-40 | Người mua biết người bán đã được xác minh là sinh viên cùng trường hay chưa. | Chức năng | Chấp nhận | AHP | Phụ thuộc REQ-55 | |
| REQ-55 | Trường cho phép một cách xác minh người dùng đang là sinh viên. | Giả định | Chấp nhận | Không xếp | VX5. Cần đưa vào bảng rủi ro | |
| REQ-17 | Sau khi nhận đồ, người mua đánh giá món đồ và người bán, tối đa một lần cho mỗi giao dịch. | Chức năng | Sửa | Nhóm xếp | X-08 | |
| REQ-41 | Người mua xem đánh giá của người mua trước về người bán. | Chức năng | Chấp nhận | Nhóm xếp | X-08 | |
| REQ-42 | Người mua xem số liệu tổng hợp về các giao dịch trước của người bán. | Chức năng | Sửa | Nhóm xếp | X-07 | |

**Tổng: 30 yêu cầu**, gồm 14 chấp nhận và 16 sửa.

Ràng buộc REQ-21 và REQ-45 ghi "Bắt buộc" vì mọi chức năng đều phải tuân theo. Giả định REQ-55 không phải việc cần làm nên không xếp ưu tiên.

## 2. Yêu cầu hoãn

| Mã | Nội dung | Lý do | Xem lại khi |
|---|---|---|---|
| REQ-23 | Tạm ngừng xác nhận đã bọc hàng khi chờ hủy | Chỉ P01 đề xuất, giao trực tiếp có thể không cần mốc bọc hàng (LOG-03) | ND2 có rủi ro chờ hủy kéo dài |
| REQ-31 | Biết hạn lấy đồ khi chủ đồ trả phòng | Chỉ có nguồn tài liệu, chưa phỏng vấn sinh viên sắp ra trường | Có phỏng vấn bổ sung |
| REQ-43 | Người kiểm duyệt yêu cầu bổ sung ảnh | Phụ thuộc phương án duyệt tin | Chọn xong phương án ở ND4 |
| REQ-46 | Người kiểm duyệt theo dõi trạng thái giao dịch | Chỉ P02 đề xuất, cần xét quyền riêng tư | ND2 có rủi ro thiếu dữ liệu khi tranh chấp |
| REQ-52 | Người nhận thay xác nhận bàn giao | Trường hợp riêng, 8/43 người ở Q17 | ND2 có rủi ro giao nhầm ở mức cao |

Quy tắc "chờ xác minh" ở ND5 cần người kiểm duyệt xem được giao dịch đang xét, liên quan trực tiếp đến REQ-46. Nhóm cần quyết định đưa REQ-46 trở lại với phạm vi hẹp, chỉ xem giao dịch được chuyển đến để xác minh, hay giữ hoãn. Nếu đưa lại thì phải gộp hoặc hoãn một mục khác để không vượt 30.

## 3. Việc còn lại trước khi chốt

- [ ] Ba người chấm điểm, thống nhất và CR không quá 0,1, rồi điền cột Ưu tiên cho 8 yêu cầu AHP
- [ ] Nhóm xếp ưu tiên các yêu cầu còn lại
- [ ] Điền mã rủi ro từ ND2 và thêm REQ-N từ ND3. Danh sách đang ở mức tối đa 30
- [ ] Cập nhật REQ-20, 22, 53 và 43 theo phương án duyệt được chọn
- [ ] Quyết định về REQ-46
- [ ] B và C duyệt PR của ND5, vì các yêu cầu có ghi X-04, X-06 hoặc ND5 dựa trên đó
- [ ] Giảng viên ký nhận
