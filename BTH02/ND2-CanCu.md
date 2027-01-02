# ND2 · Căn cứ số liệu trước buổi 1

**Ghi chú nội bộ ngày 01/01/2027.** Chỉ dùng bốn câu khảo sát để mô tả trải nghiệm trong mẫu và giải thích vì sao cần xem xét rủi ro. Không lấy tỷ lệ theo người làm Likelihood theo giao dịch hoặc suy rộng ra toàn trường. Loại SL-11 và SL-12 khỏi căn cứ tính điểm, Exposure và bản nộp. Chỉ giữ câu hỏi xác minh cho P02.

## Đối chiếu nguồn

Mốc Git `2f77763` gồm [BTH01](../BaiThucHanh01_Bai1-4.md) mục 4.1–4.4 và [kế hoạch BTH02](../KeHoach_BTH02.md) mục 4. Các dòng dưới đây theo thứ tự trang **Căn cứ**, vùng B6:H9 của [bảng tính làm việc](BTH02_LOG-02_ND2.xlsx) tại thời điểm rà soát.

| Mã | Đơn vị | Tử số | Mẫu số | Thời gian | Người xác nhận | Giới hạn và quyền sử dụng |
|---|---|---|---|---|---|---|
| Q4 | Người từng tìm đồ | 7 chọn “đồ đã có người nhận” là khó khăn lớn nhất | 32 | 22–25/12/2026 | Nhóm BTH01, 26/12/2026 | Mô tả lần tìm gần nhất. Không đo giao hụt sau chốt. |
| Q12 | Người đã mua xong | 5 trả đủ trước khi nhận | 32 | 22–25/12/2026 | Nhóm BTH01, 26/12/2026 | Mô tả thời điểm trả đủ lần gần nhất. Không đo mất cọc. |
| Q15 | Người từng đề nghị hủy | 12 bị bên kia từ chối | 19 | 22–25/12/2026 | Nhóm BTH01, 26/12/2026 | Mô tả lần đề nghị gần nhất. Từ chối khác với im lặng và hủy thành công. |
| Q17 | Người từng giao nhận | 8 giao hoặc nhận qua người giao hộ | 43 | 22–25/12/2026 | Nhóm BTH01 đối chiếu phiếu ngày 26/12/2026, mẫu số theo kế hoạch mục 4 | Mô tả lần giao nhận gần nhất, gồm cả tặng và đổi. Không đo giao nhầm. |

**Kiểm tra Q17.** Theo bảng tần suất trong kế hoạch, cộng lần lượt trong trường ngoài KTX, KTX, nơi công cộng khác, nhà hoặc phòng trọ ngoài KTX và qua người giao hộ được 12 + 8 + 7 + 8 + 8 = 43 người. Cộng 8 người chưa giao nhận được 51 phiếu. BTH01 mục 4.4 dẫn 8/51 cho REQ-52 trên toàn mẫu. Với người đã giao nhận, dùng 8/43. Hai nhóm 8 người tách biệt.

**Mốc khảo sát.** Các ngày trong bảng là ngày nhận phiếu PH01–PH51. BTH01 mục 4.2 ghi nhóm đã đối chiếu với Google Forms. Lần rà soát này chỉ kiểm tra bảng tổng hợp, chưa có phiếu gốc để đếm lại. Mục 4.4 ghi chưa rõ kênh phát thực tế và khoa của người trả lời. Lời dặn trước khi điền có thể ảnh hưởng câu mở Q20 và Q21.

## Nhận diện rủi ro

Đối chiếu [sơ đồ ngữ cảnh](../SoDoNguCanh_ChoDoCu.png) với [REQ-v1](REQ-v1.md). Hai bên tự giao nhận và thanh toán theo REQ-21. Dấu * ở ND2 chỉ REQ-23, REQ-46 và REQ-52 đang hoãn, lần lượt dùng để xét R-03, R-03/R-09 và R-08.

| Giao diện hoặc luồng | Sự cố cần xét | Mã hoặc phạm vi |
|---|---|---|
| Sinh viên bán hoặc tặng ↔ chợ | Khai sai tình trạng đồ, giao ngoài chợ cho người khác, xác nhận trùng hoặc mở lại tin đã chốt khi hết giữ chỗ | R-05, R-01, R-07 |
| Sinh viên mua hoặc nhận ↔ chợ | Thấy tin đã bán, thấy liên hệ người mua cũ hoặc chờ hủy quá lâu | R-12, R-10 (VX4), R-03 (VX3) |
| Người kiểm duyệt ↔ chợ, quy tắc nội dung (VX2) | Bỏ sót điều kiện ép cọc hoặc thiếu chứng cứ khi xử lý phản ánh | R-06, R-09 |
| Quản trị chợ ↔ chợ, căn cứ tiếp nhận và chuyển khiếu nại S09, S11 (VX6) | Đề nghị hỗ trợ không được xử lý khi một bên im lặng hoặc thiếu thông tin | R-03, R-09 |
| Giới hạn sử dụng liên hệ S10 (VX4) | Công khai dữ liệu riêng trong lịch sử | R-10 |
| Dịch vụ email xác minh → người đăng và người tìm (VX5) | Thư không đến hoặc hộp thư chưa chứng minh tư cách sinh viên | R-11 xét việc chưa thống nhất cách xác minh với trường. Lỗi chuyển thư riêng chờ chọn phương thức. |
| Đăng nhập của trường nếu có, quy chế tham gia (VX5) | Trường không phản hồi về cơ chế và thông tin được xác nhận | R-11 |
| Gặp mặt và giao nhận đồ, nội quy KTX (VX1) | Không đến được điểm hẹn, đồ khác mô tả hoặc giao nhầm người nhận hộ | R-04, R-05, R-08 |
| Hai bên tự chuyển tiền qua ngân hàng hoặc ví, người bán tự báo nhận tiền (VX1) | Cọc ngoài chợ không được báo, khó chứng minh thanh toán khi hủy | R-02, R-09. Loại lỗi xử lý lệnh của ngân hàng vì chợ không chuyển tiền. |
| Quản trị nhóm hiện tại, Facebook và Zalo ↔ sinh viên | Trao đổi riêng làm mất dấu thỏa thuận | R-09. Loại việc đồng bộ bài và duyệt nhóm cũ vì chưa có luồng tích hợp với chợ. |

### Quy tắc ảnh hưởng trực tiếp đến rủi ro

B đã duyệt [PR #3](https://github.com/nha-blip/se357/pull/3). X-01 đến X-08 của bản này còn chờ C. Các thay đổi sau đây theo [bản ND5 tại 6d8f42d](https://github.com/nha-blip/se357/blob/6d8f42daaab31bf1542574c923f26e0c703524fa/BTH02/ND5-DacTa.md) ở PR #4 vẫn là đề xuất.

- **R-01**. P03 đã chốt giá và hẹn nhưng người bán giao cho người đến sớm hơn (PVC-06, PVC-08). Chỉ người bán xác nhận chốt. Họ có thể giao ngoài chợ mà không chốt lần hai. Trong phạm vi người mua đầu vẫn đến hẹn, nhánh C1 này tự nó đủ gây sự cố. Cây R-01 có tập cắt tối thiểu `{{A1,A2}, {B1,B2}, {C1}}`. C1 là điểm hỏng đơn. CM-04 nhắc xác nhận trước khi đi, không thể buộc người bán giữ đồ.
- **R-03, R-02, R-09**. Khi bên còn lại im lặng đến hạn trả lời đề nghị hủy, X-04 chỉ cho tự hủy (K3) nếu cả hai xác nhận chưa cọc, chưa có mốc nhận tiền và chưa có mốc nhận đồ. Nếu có cọc, chưa rõ tình trạng cọc, đã trao tiền hoặc đồ thì chuyển người kiểm duyệt xác minh (K5). TS-02 đề xuất 24 giờ từ lúc gửi thông báo. Không có cọc nhưng đã trả đủ vẫn thuộc K5. Nếu bên còn lại từ chối đúng hạn thì giữ giao dịch (K4). Giao nhận ngoài chợ không được báo vẫn là rủi ro.
- **R-05**. X-05 ưu tiên hơn X-04. Khi đang kiểm tra, chưa thanh toán đủ và thấy đồ sai mô tả, người mua ghi lý do và gửi ảnh để hủy ngay (K1). Nếu hai bên đồng ý hủy thì áp dụng K2 khi không thuộc K1. Sau K1, K2 hoặc K3, bảng 3.4 xử lý bất đồng và hoàn cọc riêng. Hủy không bảo đảm hoàn tiền.
- **R-06**. P03 cho rằng món từ 300.000 đồng có thể cần cọc (PVC-BS-01). X-06 và TS-06 dự kiến cấm ghi yêu cầu cọc trên tin dưới ngưỡng, cho phép từ đúng 300.000 đồng. Đây là ngưỡng giá món đồ. Chưa có trần cọc, chưa hỏi người bán và vẫn có thể đòi cọc ngoài chợ.

### Đối chiếu danh sách Boehm

- **Sai chức năng (R-07)** — Bộ đếm giữ chỗ mở lại tin sau khi chốt. Kiểm tra tin vẫn khóa khi hạn cũ trôi qua.
- **Sai giao diện (R-10)** — Lịch sử hiển thị liên hệ người mua cũ. Kiểm tra người xem chỉ thấy số liệu tổng hợp.
- **Hiệu năng thời gian thực (R-12)** — Danh sách tìm kiếm cập nhật chậm. So trạng thái trong kết quả tìm kiếm với tin vừa khóa.

### WHAT-IF chờ C đối chiếu

Chưa có kịch bản để ghi mã bước. Các mô tả dưới đây là điểm cần tìm khi C cung cấp kịch bản.

| Tình huống | Điểm cần đối chiếu | Mã bước |
|---|---|---|
| R-05 · Nhập sai | Người bán ghi tình trạng đồ khi đăng tin | Chờ C |
| R-11 · Trường không phản hồi | Yêu cầu trường xác minh tư cách. Nếu nằm ngoài kịch bản, ghi rõ phụ thuộc triển khai. | Chờ C |
| R-01 · Hai lượt chốt đồng thời | Người bán xác nhận đề nghị mua và chợ khóa tin theo đề xuất X-01 | Chờ C |

## Đơn vị ước lượng và cách nhập điểm

**Chưa có điểm do thành viên nhóm cung cấp.** Trong chế độ **Thử**, Codex giả định một tuần thí điểm có 10 giao dịch đã chốt, cùng các lượt đăng, tìm và xác minh liên quan. Đây là quy mô thử công thức. SL-01 đếm tin đăng, không cho biết số giao dịch. Không suy ra L từ 280 tin hoặc từ số người khảo sát. Dùng cùng một tuần để so sánh cả rủi ro trước chốt và rủi ro tiến trình R-11. Nếu đổi quy mô, phải ước lượng lại.

Với mỗi mã, chọn kết cục nặng nhất trong tuần. Nếu gặp cả hai thì chỉ ghi kết cục nặng hơn. Hai L là xác suất tuyệt đối của hai kết cục loại trừ nhau, phần còn lại là không xảy ra. P bằng tổng hai L, tối đa 1. Lưới dùng P và mức S lớn nhất của cặp. Exposure bằng tổng hai tích L × S. Ví dụ thử R-01 có 0,20 × 6 + 0,12 × 9 = 2,28.

1. Trên **Phiếu nhóm**, nhập 24 dòng từ 6 đến 29. Cột E là L từ 0 đến 1, F là S nguyên từ 1 đến 10, H là họ tên người ước lượng, I là căn cứ. Không ghi tên thành viên cho số thử của Codex.
2. Chọn **Nhóm** tại C4. Chỉ khi cả 24 dòng hợp lệ mới có xếp hạng đầy đủ. Kiểm tra người ước lượng tại Exposure cột H. Các cột J–M của Exposure chỉ mô tả ví dụ thử.
3. Khi đổi nhóm 3 hoặc 6 mã dẫn đầu, rà lại biện pháp, trọng số, mức giảm và chi phí trước khi dùng DDP. Hai cây trong bảng tính là bản gợi ý chờ C đối chiếu.

| Hạng thử | Mã | Exposure thử | Biện pháp tạm trong LOG-02 |
|---|---|---|---|
| 1 | R-03 | 2,40 | CM-01 nhắc trả lời, CM-07 theo dõi biên nhận K5 |
| 2 | R-01 | 2,28 | CM-03 cảnh báo tin trùng, CM-04 xác nhận trước giờ hẹn |
| 3 | R-05 | 1,95 | CM-05 kiểm tra lỗi theo loại đồ, CM-08 lưu bản tin lúc chốt |
| 4 | R-09 | 1,70 | CM-04, CM-05, CM-07, CM-08 bổ sung dấu vết |
| 5 | R-02 | 1,60 | CM-07 và CM-08 hỗ trợ đối chiếu khi tranh chấp cọc |
| 6 | R-11 | 1,50 | CM-09 thử kênh xác minh dự phòng với trường |

## Câu hỏi còn mở cho B

Chưa liên hệ và chưa có câu trả lời bổ sung. Khi nhận phản hồi, ghi ngày, người trả lời, nguồn đối chiếu và nội dung cho từng mã.

- **P02** — Kỳ quan sát bắt đầu và kết thúc ngày nào? Anh/chị xác định số giao dịch đã chốt và bị hủy (SL-11), số cuộc hẹn và ca vắng (SL-12) từ đâu? Có loại ca chưa rõ kết quả, đổi lịch và hủy trước giờ không? Cần đối chiếu riêng từng chỉ số với quy tắc tại BTH01 mục 4.3. Ngày cung cấp số liệu không xác định được kỳ quan sát.
- **Người phụ trách biểu mẫu** — Đã phát qua những kênh nào? Phiếu mở và đóng lúc nào, ngày nào? Có biết số người bỏ dở hoặc từ chối không? Các mục này đều chưa xác minh. Không quy số chưa biết về 0.

**Đính chính cho BTH02.** Hai chỉ số P02 nêu ở BTH01 mục 4.3 chưa đủ căn cứ để ước lượng rủi ro. Nếu BTH01 đã nộp, giữ lời đính chính này trong BTH02 và bỏ các tỷ lệ khỏi bản nộp. Nếu chưa nộp, B phối hợp A rà lại mục 4.2–4.4 và xuất lại PDF. Chưa có thông tin xác nhận tình trạng nộp BTH01.
