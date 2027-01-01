# BTH02 – Bảng thuật ngữ v2

Bản nháp của A, chờ B và C duyệt cùng [ND1](ND1-XungDot.md). Bảng gồm 24 mục của BTH01, trong đó sửa 10 mục, và thêm 14 mục mới. Mọi sơ đồ và RD dùng đúng tên ở cột **Thuật ngữ**.

| Mã | Thuật ngữ | Định nghĩa | Từ không dùng hoặc dễ nhầm | Thay đổi so với BTH01 |
|---|---|---|---|---|
| 01 | Người bán | Sinh viên chuyển đồ để nhận tiền. | Có thể đổi vai | |
| 02 | Người mua | Sinh viên tìm hoặc nhận đồ có trả tiền. | Hỏi mua chưa chắc mua | |
| 03 | Người kiểm duyệt | Người xét tin đáng ngờ và xử lý báo cáo vi phạm theo nội quy. | Người duyệt, người quản lý, quản trị viên | Gộp các tên gọi trong REQ-22, 43, 46 |
| 04 | Tin đăng | Lời rao bán, đổi hoặc tặng đồ. | Bài đăng, bài rao | |
| 05 | Danh mục | Nhóm đồ có đặc điểm chung để lọc tin. | Giáo trình, xe đạp | |
| 06 | Tình trạng món đồ | Mức hao mòn, lỗi và khả năng sử dụng. | Khác trạng thái còn bán | |
| 07 | Giá tham khảo | Giá dùng để so với món tương tự. | Giá rao có thể khác giá bán | |
| 08 | Báo cáo vi phạm | Phản ánh của người dùng về dấu hiệu bất thường, có thể kèm bằng chứng. | Báo tin đáng ngờ. Chưa kết luận vi phạm | Thêm bằng chứng (REQ-19) |
| 09 | Thương lượng | Hai bên trao đổi về giá và điều kiện giao. | Hỏi giá chưa phải chốt | |
| 10 | Chốt mua | Người bán xác nhận đề nghị mua của một người sau khi hai bên thống nhất giá và điều kiện giao dịch. | Chốt đơn, chốt kèo. Không bắt buộc đặt cọc, chưa phải đã giao | Nêu rõ hành động được tính là chốt mua (X-01) |
| 11 | Giữ chỗ món đồ | Người bán tạm không bán món đồ cho người khác đến hạn giữ chỗ, trước khi chốt mua. | Giữ đồ, giữ hàng. Có thể không cọc | Nêu rõ chỉ trước khi chốt mua (X-02, X-03) |
| 12 | Đặt cọc | Người mua trả trước một phần tiền để bảo đảm cam kết mua. | Khác thanh toán. Khác giữ chỗ | Không tính là "trả tiền" ở REQ-45 (X-06) |
| 13 | Đề nghị hủy | Một bên đề xuất dừng giao dịch đã chốt mua. | Yêu cầu hủy. Chưa đồng nghĩa đã hủy | Dùng từ "giao dịch" thay "thỏa thuận" |
| 14 | Điểm hẹn | Nơi hai bên thống nhất xem hoặc giao đồ. | Có thể khác nơi ở | |
| 15 | Giao nhận | Chủ đồ bàn giao món đồ cho người nhận. | Khác mốc nhận tiền | |
| 16 | Tặng miễn phí | Cho đồ mà không đòi tiền hay vật đổi. | Tặng 0 đồng | |
| 17 | Trao đổi đồ | Hai bên đổi món này lấy món khác. | “Trao đổi” còn nghĩa trò chuyện | |
| 18 | Đánh giá món đồ | Nhận xét của người mua về chất lượng món đồ sau khi nhận. | Đánh giá sau mua. Khác tình trạng món đồ do người bán mô tả | Tách khỏi mục 27 (X-08) |
| 19 | Thanh lý | Chuyển nhượng đồ không còn cần dùng. | “Pass đồ” thường là bán lại | |
| 20 | Đã bán | Trạng thái của tin khi giao dịch đã hoàn tất. | Khác khóa tin | Nêu rõ là trạng thái của tin (REQ-34) |
| 21 | Khóa tin | Tin không nhận thêm đề nghị mua vì đã có người chốt mua. | Khác giữ chỗ, khác ẩn tin vi phạm | Gắn với lúc chốt mua (X-01) |
| 22 | Kiểm duyệt | Người kiểm duyệt xét tin theo quy tắc công khai của chợ. | Khác kiểm tra tự động. Không bảo chứng chất lượng đồ | Chỉ phần do người làm (X-09) |
| 23 | Thanh toán | Người mua trả đủ số tiền đã thống nhất. | Khác đặt cọc, chưa chứng minh đã giao đồ | |
| 24 | Xác nhận đã nhận đồ | Người mua báo đã nhận món đồ. | Khác mốc người bán nhận tiền | |
| 25 | Giao dịch | Một lần mua bán món đồ giữa một người bán và một người mua, từ lúc chốt mua đến khi hoàn tất hoặc đã hủy. | Đơn, đơn hàng, thỏa thuận. Khác đề nghị mua | Mới, dùng cho ND9 |
| 26 | Kiểm tra tự động | Máy xét từ ngữ và ảnh của tin để tìm dấu hiệu đáng ngờ trước khi công khai. | Khác kiểm duyệt. "Duyệt" gồm cả hai | Mới (X-09) |
| 27 | Đánh giá người bán | Nhận xét của người mua về cách người bán giao dịch, như đúng hẹn và mô tả đúng. | Khác đánh giá món đồ | Mới (X-08) |
| 28 | Hạn giữ chỗ | Thời điểm việc giữ chỗ tự kết thúc nếu chưa chốt mua. | Khác hạn trả lời đề nghị hủy | Mới (X-03) |
| 29 | Hạn trả lời đề nghị hủy | Thời điểm cuối để bên còn lại trả lời đề nghị hủy. | Khác hạn giữ chỗ | Mới (X-04) |
| 30 | Lịch sử giao dịch | Số liệu tổng hợp về các giao dịch trước của một người bán. | Không gồm người mua cũ, liên hệ, nơi hẹn | Mới (X-07) |
| 31 | Đề nghị mua | Người mua báo muốn mua món đồ theo giá và điều kiện đã nêu. Kết thúc khi được chọn, không được chọn, được rút lại hoặc tin ngừng bán. | Khác hỏi thông tin, khác chốt mua. Chưa phải giao dịch | Mới (X-01) |
| 32 | Chủ đồ | Người đăng tin, gồm người bán, người đổi và người tặng. | Người đăng. Người bán chỉ dùng cho tin bán | Mới, dùng trong REQ-30 |
| 33 | Hoàn tất | Trạng thái của giao dịch khi người bán đã nhận đủ tiền và người mua đã xác nhận nhận đồ. | Khác đã bán, là trạng thái của tin | Mới, theo REQ-29 |
| 34 | Không được chọn | Kết quả của đề nghị mua khi người bán từ chối đề nghị đó, hoặc khi người bán chốt mua với người khác. | Bị từ chối. Khác đã hủy, chỉ dùng cho giao dịch | Mới, vòng đời đề nghị mua |
| 35 | Tình trạng cọc | Một trong ba giá trị: chưa cọc, đã cọc, chưa rõ. Chưa cọc chỉ dùng khi hai bên đã xác nhận. | Khác yêu cầu cọc ghi trên tin | Mới (X-04) |
| 36 | Tranh chấp | Vụ việc mà hai bên bất đồng về lý do hủy hoặc việc hoàn cọc, do người kiểm duyệt xem xét. | Khác xác minh giao dịch, khác báo cáo vi phạm, khác trạng thái của giao dịch | Mới (X-05) |
| 37 | Mở bán lại | Người bán cho tin nhận đề nghị mua trở lại sau khi giao dịch bị hủy. | Không tự động. Tin bị phản ánh phải được kiểm tra trước | Mới (X-05) |
| 38 | Xác minh giao dịch | Người kiểm duyệt hỏi hai bên và xem bằng chứng khi thiếu xác nhận về cọc hoặc lý do hủy. | Khác tranh chấp, khác xác minh sinh viên (REQ-40) | Mới (X-04, X-05) |

**Đề nghị mua và giao dịch là hai vòng đời riêng**

| | Đề nghị mua (31) | Giao dịch (25) |
|---|---|---|
| Số lượng | Một tin có thể có nhiều đề nghị mua cùng lúc | Một tin có tối đa một giao dịch đang diễn ra |
| Bắt đầu | Người mua gửi đề nghị | Người bán xác nhận một đề nghị mua, tức là chốt mua |
| Diễn biến | Đang chờ, có thể được giữ chỗ. Hết hạn giữ chỗ thì quay về đang chờ | Nhận cọc nếu có, nhận tiền, nhận đồ, đề nghị hủy |
| Kết thúc | Được chọn, không được chọn, được rút lại, tin ngừng bán | Hoàn tất hoặc đã hủy |

Một đề nghị mua chuyển ngay sang "không được chọn" trong hai trường hợp:

- Người bán từ chối đề nghị đó, ví dụ vì giá thấp. Tin vẫn mở và người mua có thể gửi đề nghị khác.
- Người bán chốt mua với người khác. Mọi đề nghị còn lại của tin kết thúc cùng lúc. Nếu sau này tin được mở bán lại, những người đó gửi đề nghị mới.

**Ba mốc dễ nhầm, theo thứ tự thời gian**

| Mốc | Ai làm | Người khác còn mua được không | Kết thúc khi |
|---|---|---|---|
| Giữ chỗ món đồ (11) | Người bán | Không, đến hết hạn giữ chỗ | Chốt mua hoặc hết hạn |
| Chốt mua (10) | Người bán xác nhận đề nghị mua | Không, tin đã khóa | Hoàn tất hoặc hủy |
| Hoàn tất (33) | Người bán báo đã nhận tiền, người mua xác nhận đã nhận đồ | Không, tin chuyển sang đã bán | – |

Đặt cọc (12) có thể có ở bước giữ chỗ hoặc chốt mua, nhưng không bắt buộc.
