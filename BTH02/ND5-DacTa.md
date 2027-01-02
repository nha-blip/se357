# BTH02 – Nội dung 5: Viết yêu cầu có cấu trúc

Bản nháp, A đã duyệt và sửa theo nhận xét của B ở PR #4. Chờ C. Nội dung dựa trên [REQ-v1](REQ-v1.md), cách giải quyết xung đột ở [ND1](ND1-XungDot.md) và tên gọi trong [thuật ngữ v2](ThuatNgu-v2.md).

**Phần còn chờ:** mức ưu tiên lấy từ AHP (ND4). Yêu cầu sinh ra từ biện pháp giảm rủi ro (REQ-N) lấy từ ND3.

## 1. Sửa đoạn mẫu

> "Hệ thống nên cho phép đặt chỗ nhanh chóng, hoặc nếu hết chỗ thì thông báo, và nếu người dùng quá hạn thì có thể khóa tài khoản và gửi thư nhắc."

### 1.1 Danh sách lỗi

| Lỗi | Chỗ sai | Vì sao là lỗi | Cách sửa |
|---|---|---|---|
| E1 | Cả câu | Gộp bốn yêu cầu (đặt chỗ, thông báo, khóa, nhắc) nên không kiểm thử riêng được. | Mỗi câu một yêu cầu |
| E2 | "nên", "có thể" | Không rõ là bắt buộc, mong muốn hay tùy chọn. | Dùng "sẽ" cho bắt buộc, "nên" cho mong muốn |
| E3 | "nhanh chóng" | Không đo được. | Thay bằng thời gian và tỷ lệ đạt |
| E4 | "hoặc … và … và" | Lẫn phép chọn với phép nối. Có thể hiểu là hệ thống chỉ cần làm một trong hai việc đầu. | Tách câu, mỗi câu nêu điều kiện riêng |
| E5 | "thông báo" | Không rõ báo cho ai, báo điều gì. | Nêu người nhận và nội dung |
| E6 | "quá hạn" | Không rõ hạn nào: hạn đến nhận chỗ, hạn trả chỗ hay hạn xác nhận. | Định nghĩa hạn trước khi dùng |
| E7 | "khóa tài khoản" | Không nêu số lần vi phạm, thời gian khóa và cách mở lại. | Nêu điều kiện và thời hạn |
| E8 | "khóa tài khoản và gửi thư nhắc" | Không rõ thứ tự. Nhắc sau khi khóa thì không còn tác dụng. | Nhắc trước hạn, khóa sau khi vi phạm |
| E9 | "đặt chỗ", "hết chỗ" | "Chỗ" chưa được định nghĩa: một ghế, một phòng hay một khung giờ. | Đưa vào bảng thuật ngữ |

### 1.2 Đoạn đã sửa

Các con số dưới đây là **giả định để minh họa cách viết**, không thuộc đề tài Chợ đồ cũ. "Chỗ" là một ghế trong một khung giờ. "Hạn nhận chỗ" là 15 phút sau giờ bắt đầu.

| Mã | Đặc tả | Fit criterion | Sửa lỗi |
|---|---|---|---|
| VD-01 | Hệ thống sẽ cho phép người dùng đặt một chỗ còn trống. | 20/20 ca kiểm thử với chỗ còn trống đều tạo được lượt đặt. | E1, E2, E4, E9 |
| VD-02 (phi chức năng) | Hệ thống sẽ trả kết quả đặt chỗ trong 3 giây. | ≥ 95% lượt đặt, đo bằng nhật ký hệ thống trong 1 tháng. | E3 |
| VD-03 | Khi khung giờ đã hết chỗ, hệ thống sẽ báo cho người đang đặt biết khung giờ đó đã hết chỗ. | 10/10 ca kiểm thử với khung giờ đã đầy đều hiện thông báo. | E4, E5 |
| VD-04 | Hệ thống sẽ gửi thư nhắc cho người đặt 30 phút trước hạn nhận chỗ. | ≥ 95% thư được gửi đúng thời điểm, sai số tối đa 2 phút, đo bằng nhật ký gửi thư. | E6, E8 |
| VD-05 | Hệ thống sẽ khóa quyền đặt chỗ trong 7 ngày đối với người quá hạn nhận chỗ 3 lần trong 30 ngày. | 10/10 ca kiểm thử đúng, gồm các ca 2 lần, 3 lần và 3 lần nhưng cách nhau quá 30 ngày. | E6, E7 |

## 2. Mười yêu cầu theo khuôn mẫu

### 2.1 Cách chọn và các con số

Chọn 10 yêu cầu quanh chức năng cốt lõi là giữ chỗ, chốt mua và hủy, gồm **7 chức năng và 3 phi chức năng**. REQ-15 trong REQ-v1 chứa hai ý nên được tách thành 15a và 15b, vì vậy có 11 phiếu. Tổng số yêu cầu vẫn là 30.

Phần lớn ngưỡng dưới đây **do nhóm đề xuất**, chưa ai được phỏng vấn xác nhận. A đã đồng ý các giá trị này ngày 01/01/2027.

| Mã | Tham số | Giá trị | Căn cứ |
|---|---|---|---|
| TS-01 | Hạn giữ chỗ | Người bán chọn từ 2 đến 24 giờ, tính từ lúc giữ chỗ | Nhóm đề xuất. P03 muốn có hạn nhưng không nêu số giờ (PVC-10). Tham khảo 2–6 giờ chờ khi chưa cọc (PVB-08) |
| TS-02 | Hạn trả lời đề nghị hủy | 24 giờ, tính từ lúc thông báo đề nghị hủy được gửi cho bên còn lại | Nhóm đề xuất. PVB-08 có mốc 24 giờ, nhưng đó là thời gian thử liên hệ lại khi đã cọc, không phải hạn trả lời. Xem quy ước bên dưới |
| TS-03 | Thời gian gửi thông báo | Trong 1 phút | Nhóm đề xuất |
| TS-04 | Thời gian cập nhật trạng thái tin | 95% số lần trong 1 phút, mọi lần trong 5 phút | Nhóm đề xuất, để giảm việc gặp đồ đã có người nhận (7/32 người ở Q4) |
| TS-05 | Thời hạn có kết quả duyệt | 90% số tin trong 2 giờ, tính cho tin gửi từ 7h đến trước 22h | Nhóm đề xuất. Hiện phải chờ từ 15 phút đến vài tiếng (PVB-02). Xem lại sau khi chọn phương án duyệt ở ND4 |
| TS-06 | Ngưỡng giá được yêu cầu cọc | 300.000 đồng | P03 (PVC-BS-01). Cấm ghi yêu cầu cọc dưới ngưỡng là quy tắc nhóm suy ra. Chưa đặt mức cọc tối đa vì chưa hỏi người bán |
| TS-07 | Thời gian tối đa để gửi lại thông báo đề nghị hủy bị lỗi | 1 giờ từ lần gửi đầu tiên | Nhóm đề xuất, để giao dịch không bị treo khi thông báo không đến |

**Quy ước tính hạn**

- **Trả lời đúng lúc hết hạn vẫn hợp lệ.** Ví dụ thông báo được gửi lúc 10:00 ngày 5 thì hạn là 10:00 ngày 6. Trả lời lúc 10:00 được tính, từ 10:01 là hết hạn.
- **Gửi thông báo bị lỗi.** Hạn 24 giờ chỉ bắt đầu khi thông báo gửi thành công. Chợ gửi lại trong tối đa 1 giờ (TS-07). Nếu vẫn lỗi, giao dịch chuyển sang "chờ xác minh", không tự hủy.
- **Giờ hẹn đến trước khi hết hạn.** Chợ nhắc bên còn lại trả lời trước giờ hẹn, không rút ngắn hạn.
- **Tin gửi sát 22h.** Tin gửi lúc 21:59 vẫn tính đủ 2 giờ, tức là đến 23:59. Tin gửi từ 22h đến trước 7h không tính vào chỉ tiêu TS-05.

### 2.2 Phiếu yêu cầu

**REQ-35 · Giữ chỗ món đồ**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Chợ sẽ cho phép người bán giữ chỗ món đồ cho một đề nghị mua đến hạn giữ chỗ do người bán chọn. |
| Fit criterion | 15/15 ca kiểm thử đúng: nhận hạn từ 2 đến 24 giờ (TS-01), từ chối hạn ngoài khoảng này, từ chối giữ chỗ cho người thứ hai khi hạn cũ còn hiệu lực. Cả hai bên đều thấy cùng một hạn. |
| Nguồn, lý do | PVC-06, PVC-10. P03 từng hẹn xong mà người bán vẫn bán cho người đến sớm hơn. |
| Tương tác | Đóng góp cho REQ-54. Xung đột yếu với REQ-12 (X-02, đã có cách giải quyết). |
| Ưu tiên, ổn định | Chờ AHP. Dễ đổi: TS-01 chưa được người dùng xác nhận. |

**REQ-37 · Kết thúc giữ chỗ**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Chợ sẽ kết thúc việc giữ chỗ khi đến hạn giữ chỗ mà giao dịch chưa được chốt mua. |
| Fit criterion | 10/10 ca kiểm thử đúng: sau hạn tối đa 1 phút, tin nhận giữ chỗ mới và đề nghị mua quay về "đang chờ". Ca đã chốt mua trước hạn thì không bị ảnh hưởng. |
| Nguồn, lý do | PVC-08, PVC-10. Món đồ không bị treo khi người mua không quay lại. |
| Tương tác | Đóng góp cho REQ-54. Xung đột yếu với REQ-16 (X-03, đã có cách giải quyết). |
| Ưu tiên, ổn định | Chờ AHP. Ổn định. |

**REQ-13 · Báo đã chốt mua**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Khi người bán xác nhận một đề nghị mua, chợ sẽ báo cho cả người mua và người bán rằng giao dịch đã được chốt mua. |
| Fit criterion | ≥ 95% thông báo được gửi trong 1 phút (TS-03), đo bằng nhật ký gửi thông báo trong 1 tháng chạy thử. |
| Nguồn, lý do | PV-05, PVC-06 (suy luận). Hai bên không còn hiểu khác nhau về việc đã chốt hay chưa. |
| Tương tác | Đóng góp cho REQ-24. Cùng theo cách hiểu "chốt mua" ở X-01. |
| Ưu tiên, ổn định | Chờ AHP. Ổn định nếu B và C đồng ý X-01. |

**REQ-24 · Khóa tin**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Chợ sẽ khóa tin từ lúc giao dịch được chốt mua cho đến khi tin được mở bán lại hoặc chuyển sang "đã bán". |
| Fit criterion | 20/20 ca kiểm thử không nhận thêm đề nghị mua khi tin đang khóa. Gồm ca hai đề nghị mua của cùng một tin được xác nhận gần như cùng lúc: chỉ một giao dịch được tạo. |
| Nguồn, lý do | QD-04, Q10. Một món đồ không bị bán cho hai người. |
| Tương tác | Đóng góp cho REQ-54. Xung đột mạnh với REQ-12 khi hiểu theo S05 (X-01, đã có cách giải quyết). |
| Ưu tiên, ổn định | Chờ AHP. Ổn định nếu B và C đồng ý X-01. |

**REQ-15a · Chuyển đề nghị hủy**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Khi một bên gửi đề nghị hủy, chợ sẽ chuyển đề nghị đó kèm hạn trả lời cho bên còn lại. |
| Fit criterion | ≥ 95% đề nghị được chuyển trong 1 phút (TS-03), đo bằng nhật ký trong 1 tháng chạy thử. 100% đề nghị hiện hạn trả lời là 24 giờ sau lúc gửi thông báo thành công (TS-02). 5/5 ca thử lỗi gửi quá 1 giờ (TS-07) chuyển sang "chờ xác minh". |
| Nguồn, lý do | PV-07, PVC-08. Bên còn lại biết sớm để trả lời hoặc tìm người khác. |
| Tương tác | Đóng góp cho REQ-16. |
| Ưu tiên, ổn định | Chờ AHP. Dễ đổi: TS-02 chưa được người dùng xác nhận. |

**REQ-15b · Báo kết quả hủy**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Khi giao dịch chuyển sang "đã hủy", chợ sẽ báo cho hai bên kèm lý do hủy. |
| Fit criterion | ≥ 95% thông báo được gửi trong 1 phút (TS-03), đo bằng nhật ký trong 1 tháng chạy thử. 100% thông báo ghi một trong ba lý do ở bảng quyết định 3.2. |
| Nguồn, lý do | PVC-08. P03 muốn được báo khi bên kia hủy. |
| Tương tác | Phụ thuộc REQ-16. |
| Ưu tiên, ổn định | Chờ AHP. Ổn định. |

**REQ-16 · Điều kiện hủy giao dịch**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Chợ sẽ chỉ chuyển giao dịch sang "đã hủy" trong các trường hợp có kết quả hủy ở bảng quyết định 3.2. |
| Fit criterion | 12/12 cột hợp lệ của bảng quyết định cho đúng kết quả khi kiểm thử, mỗi cột ít nhất một ca. Phải có ca không cọc nhưng đã trả đủ tiền mà bên còn lại im lặng đến hết hạn: kết quả là K5, không tự hủy. |
| Nguồn, lý do | PV-07, Q15, X-04, X-05. Giao dịch không bị hủy một phía tùy ý, cũng không bị treo khi một bên im lặng. |
| Tương tác | Xung đột yếu với REQ-12 (X-04), REQ-37 (X-03) và REQ-45 (X-05), đều đã có cách giải quyết. |
| Ưu tiên, ổn định | Chờ AHP. Dễ đổi: tự hủy khi hết hạn là đề xuất của nhóm, khác ý P01. |

**REQ-56 · Yêu cầu cọc trên tin**

| Trường | Nội dung |
|---|---|
| Thể loại | Chức năng |
| Đặc tả | Chợ sẽ chỉ cho phép người bán ghi yêu cầu đặt cọc trên tin có giá từ 300.000 đồng trở lên. |
| Fit criterion | 6/6 ca kiểm thử đúng với ba mức giá 299.000, 300.000 và 301.000 đồng, mỗi mức có và không có yêu cầu cọc. Tin có yêu cầu cọc hiện rõ điều này với người mua. |
| Nguồn, lý do | PVC-BS-01, PVB-04, PVB-05, PVB-10, S03, LOG-09. Người mua biết điều kiện cọc trước khi hẹn, món rẻ không phải cọc. |
| Tương tác | Xung đột yếu với REQ-45 (X-06, đã có cách giải quyết). |
| Ưu tiên, ổn định | Chờ AHP. Dễ đổi: ngưỡng mới dựa vào ý kiến một người mua, chưa hỏi người bán. |

**REQ-54 · Cập nhật trạng thái tin**

| Trường | Nội dung |
|---|---|
| Thể loại | Phi chức năng, hiệu năng |
| Đặc tả | Khi tin được giữ chỗ, hết giữ chỗ, chốt mua, mở bán lại hoặc đã bán, chợ sẽ hiển thị trạng thái mới trong 1 phút ở ít nhất 95% số lần và không quá 5 phút ở mọi lần. |
| Fit criterion | ≥ 95% lần đổi trạng thái hiển thị trong 1 phút và 100% trong 5 phút (TS-04). Đo từ lúc sự kiện được ghi đến lúc trạng thái mới xuất hiện ở trang tìm kiếm, trong 1 tháng chạy thử. |
| Nguồn, lý do | PVB-10, PVC-10, Q4, Q20. Người mua không mất công hỏi món đã có người nhận. |
| Tương tác | Nhận đóng góp từ REQ-24, REQ-35 và REQ-37. |
| Ưu tiên, ổn định | Chờ AHP. Ổn định. |

**REQ-53 · Thời hạn duyệt tin**

| Trường | Nội dung |
|---|---|
| Thể loại | Phi chức năng, hiệu năng |
| Đặc tả | Chợ sẽ trả kết quả duyệt trong 2 giờ cho ít nhất 90% số tin được gửi từ 7h đến trước 22h. |
| Fit criterion | ≥ 90% tin có kết quả trong 2 giờ (TS-05). Đo từ lúc người bán gửi tin đến lúc nhận kết quả đầu tiên (công khai, từ chối hoặc yêu cầu sửa), trong 1 tháng chạy thử. Tin gửi lúc 21:59 được tính đến 23:59. |
| Nguồn, lý do | PVB-02, LOG-04. Người bán cần bán kịp lúc (MT-01). |
| Tương tác | Có thể mâu thuẫn với REQ-20 nếu mọi tin đều do người duyệt. Nhận đóng góp từ REQ-22 (X-09). |
| Ưu tiên, ổn định | Chờ AHP. Dễ đổi: phụ thuộc phương án duyệt ở ND4. |

**REQ-32 · Bảo vệ thông tin liên hệ**

| Trường | Nội dung |
|---|---|
| Thể loại | Phi chức năng, quyền riêng tư |
| Đặc tả | Chợ sẽ không hiển thị số điện thoại, email hoặc tài khoản mạng xã hội của một người cho người khác nếu người đó chưa tự chia sẻ. |
| Fit criterion | 0 lần lộ trong 20 ca kiểm thử, gồm trang tin, trang người bán, lịch sử giao dịch, thông báo và cuộc trao đổi, mỗi nơi 4 ca. |
| Nguồn, lý do | PV-04, PV-10, PVC-05, S10 Điều 3. P03 chỉ cân nhắc cho số sau khi đã thống nhất mua. |
| Tương tác | Xung đột yếu với REQ-42 (X-07, đã có cách giải quyết). |
| Ưu tiên, ổn định | Chờ AHP. Ổn định. |

## 3. Bảng quyết định về hủy giao dịch

### 3.1 Quy tắc và điều kiện

**Phạm vi.** Giao dịch đã chốt mua, chưa hoàn tất, và có một bên muốn dừng. Bảng được xét tại một trong ba thời điểm: người mua dừng khi đang kiểm tra đồ, bên còn lại trả lời đề nghị hủy, hoặc hết hạn trả lời. Trước các thời điểm này, giao dịch ở trạng thái "chờ trả lời hủy". Trường hợp gửi thông báo lỗi quá 1 giờ (TS-07) không xét bảng này mà chuyển thẳng sang "chờ xác minh".

| Điều kiện | Nội dung |
|---|---|
| C1 | Người mua dừng vì đồ khác mô tả, khi đang kiểm tra và chưa thanh toán đủ, có ghi lý do và gửi ảnh (X-05) |
| C2 | Bên còn lại đã trả lời trước hạn (TS-02) |
| C3 | Bên còn lại đồng ý hủy |
| C4 | Chưa trao tiền hoặc đồ: hai bên đã xác nhận chưa cọc, và chưa bên nào báo đã trao hoặc nhận tiền, đồ. Chỉ cần một bên báo thì C4 = F |

**Vì sao C4 không chỉ xét tiền cọc.** Bản đầu của X-04 chỉ xét tiền cọc. Nếu làm như vậy, giao dịch không cọc nhưng người mua đã trả đủ tiền trước khi nhận (5/32 người ở Q12) vẫn có thể tự hủy khi một bên im lặng. A đã sửa X-04 ở ND1 cho khớp.

| Kết quả | Nội dung |
|---|---|
| K1 | Đã hủy, lý do "khác mô tả" |
| K2 | Đã hủy, lý do "hai bên đồng ý" |
| K3 | Đã hủy, lý do "hết hạn trả lời" |
| K4 | Giữ nguyên giao dịch. Bên đề nghị có thể gửi báo cáo vi phạm |
| K5 | Chuyển sang "chờ xác minh", người kiểm duyệt xử lý |

### 3.2 Bảng đầy đủ trước khi gộp

4 điều kiện nên có 2⁴ = 16 cột. T là đúng, F là sai, X là kết quả được chọn.

| | c1 | c2 | c3 | c4 | c5 | c6 | c7 | c8 | c9 | c10 | c11 | c12 | c13 | c14 | c15 | c16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C1 Khác mô tả | T | T | T | T | T | T | T | T | F | F | F | F | F | F | F | F |
| C2 Đã trả lời | T | T | T | T | F | F | F | F | T | T | T | T | F | F | F | F |
| C3 Đồng ý | T | T | F | F | T | T | F | F | T | T | F | F | T | T | F | F |
| C4 Chưa trao | T | F | T | F | T | F | T | F | T | F | T | F | T | F | T | F |
| K1 Hủy, khác mô tả | X | X | X | X | | | X | X | | | | | | | | |
| K2 Hủy, đồng ý | | | | | | | | | X | X | | | | | | |
| K3 Hủy, hết hạn | | | | | | | | | | | | | | | X | |
| K4 Giữ nguyên | | | | | | | | | | | X | X | | | | |
| K5 Chờ xác minh | | | | | | | | | | | | | | | | X |
| Không hợp lệ | | | | | X | X | | | | | | | X | X | | |

**Loại 4 cột c5, c6, c13, c14.** C2 = F và C3 = T không thể cùng xảy ra, vì bên còn lại chưa trả lời thì chưa thể đồng ý. Còn 12 cột hợp lệ.

### 3.3 Bảng sau khi gộp

Dấu "–" nghĩa là điều kiện này không ảnh hưởng đến kết quả.

| | g1 | g2 | g3 | g4 | g5 |
|---|---|---|---|---|---|
| C1 Khác mô tả | T | F | F | F | F |
| C2 Đã trả lời | – | T | T | F | F |
| C3 Đồng ý | – | T | F | F | F |
| C4 Chưa trao | – | – | – | T | F |
| Kết quả | K1 | K2 | K4 | K3 | K5 |
| Gộp từ | c1–c4, c7, c8 | c9, c10 | c11, c12 | c15 | c16 |
| Số cột gốc | 6 | 2 | 2 | 1 | 1 |

**Kiểm tra đầy đủ.** 6 + 2 + 2 + 1 + 1 = 12 cột hợp lệ, cộng 4 cột không hợp lệ bằng 16 = 2⁴. Mỗi cột hợp lệ thuộc đúng một cột gộp, nên không có hai cột trùng điều kiện mà khác kết quả. g4 và g5 chỉ khác nhau ở C4 nhưng kết quả khác nhau nên không gộp.

### 3.4 Xử lý sau khi hủy

Giao dịch đã hủy vẫn có thể còn bất đồng về lý do hoặc tiền cọc. Bảng này áp dụng cho mọi giao dịch có kết quả K1, K2 hoặc K3, và không đổi trạng thái giao dịch. Bản ND1 mà B đã duyệt chỉ nêu quy tắc này cho X-05. Dùng cho cả K2 và K3 là **điểm mới**, A đã đồng ý.

- **D1:** hai bên bất đồng về lý do hủy hoặc việc hoàn cọc.
- **D2:** có đủ xác nhận của hai bên về những điểm cần xác nhận: lý do nếu là K1, việc hoàn cọc nếu có cọc hoặc tình trạng cọc chưa rõ. Nếu không có điểm nào cần xác nhận thì D2 = T. Ví dụ K3 khi chưa cọc và không có bất đồng thì kết thúc ngay (h3).

| | h1 | h2 | h3 | h4 |
|---|---|---|---|---|
| D1 Bất đồng | T | T | F | F |
| D2 Đủ xác nhận | T | F | T | F |
| Kết quả | Mở tranh chấp | Mở tranh chấp | Kết thúc | Người kiểm duyệt xác minh |

Gộp h1 và h2 thành D1 = T, D2 = "–". Còn 3 cột, kiểm tra: 2 + 1 + 1 = 4 = 2². Trường hợp mới có một bên xác nhận đã hoàn cọc mà bên kia chưa phản hồi thuộc h4, **chưa đủ xác nhận của hai bên**, theo góp ý của B.

## 4. Nhóm các yêu cầu

**Tiêu chí duy nhất: đối tượng chính mà yêu cầu mô tả hoặc làm thay đổi.** Tên đối tượng lấy từ thuật ngữ v2.

| Đối tượng | Yêu cầu | Số lượng |
|---|---|---|
| Tin đăng | REQ-09, 20, 22, 24, 28, 30, 33, 34, 39, 49, 53, 54, 56 | 13 |
| Giao dịch | REQ-13, 15, 16, 21, 29, 45 | 6 |
| Đề nghị mua | REQ-12, 35, 37 | 3 |
| Người bán | REQ-40, 42, 55 | 3 |
| Đánh giá | REQ-17, 41 | 2 |
| Cuộc trao đổi | REQ-10, 32 | 2 |
| Báo cáo vi phạm | REQ-19 | 1 |
| **Tổng** | | **30** |

**Vì sao chọn tiêu chí này.** Mỗi đối tượng là ứng viên cho một thực thể trong ER (ND6) và một kho dữ liệu trong DFD (ND7), nên dễ đối chiếu ở ND10. Đề nghị mua và giao dịch có vòng đời riêng, nên yêu cầu của máy trạng thái ở ND9 cũng nằm gọn trong một nhóm. Nhóm theo tính năng thì REQ-24 vừa thuộc "chốt mua" vừa thuộc "quản lý tin".

## 5. Câu hỏi cho B và C

B đã đồng ý dùng thử TS-01 đến TS-06, C4 và bảng 3.4 trong nhận xét ở PR #4. Còn lại:

1. **TS-05 và TS-07:** 10% số tin còn lại có cần hạn tối đa không? Gửi lại thông báo trong 1 giờ có hợp lý không?
2. **C · C4:** đồng ý mở rộng từ "chưa cọc" thành "chưa trao tiền hoặc đồ" không? X-04 ở ND1 đã được sửa theo.
3. **C · Bảng 3.4:** đồng ý áp dụng cho mọi giao dịch đã hủy không?
4. **C:** ba thời điểm xét bảng ở 3.1 có khớp với kịch bản hủy của bạn không?

## 6. Tự kiểm theo đề

- [x] Mỗi đặc tả là một câu, một ý
- [x] Cả 3 yêu cầu phi chức năng có fit criterion đo được
- [x] Bảng quyết định không có hai cột trùng điều kiện mà khác kết quả
- [ ] Mức ưu tiên lấy từ AHP (chờ ND4)
- [x] B nhận xét các con số và bảng quyết định (PR #4)
- [ ] C duyệt các con số và bảng quyết định
