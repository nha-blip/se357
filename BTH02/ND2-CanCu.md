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

Đối chiếu [sơ đồ ngữ cảnh](../SoDoNguCanh_ChoDoCu.png) với [REQ-v1](REQ-v1.md). Hai bên tự giao nhận và thanh toán theo REQ-21. Dấu * ở ND2 chỉ REQ-23, REQ-46 và REQ-52 đang hoãn, lần lượt dùng để xét R-03, R-09 và R-08.

| Giao diện hoặc luồng | Sự cố cần xét | Mã hoặc phạm vi |
|---|---|---|
| Sinh viên bán hoặc tặng ↔ chợ | Khai sai tình trạng đồ, xác nhận trùng hoặc mở lại tin đã chốt khi hết giữ chỗ | R-05, R-01, R-07 |
| Sinh viên mua hoặc nhận ↔ chợ | Thấy tin đã bán, thấy liên hệ người mua cũ hoặc chờ hủy quá lâu | R-12, R-10 (VX4), R-03 (VX3) |
| Người kiểm duyệt ↔ chợ, quy tắc nội dung (VX2) | Bỏ sót điều kiện ép cọc hoặc thiếu chứng cứ khi xử lý phản ánh | R-06, R-09 |
| Quản trị chợ ↔ chợ, căn cứ tiếp nhận và chuyển khiếu nại S09, S11 (VX6) | Đề nghị hỗ trợ không được xử lý khi một bên im lặng hoặc thiếu thông tin | R-03, R-09 |
| Giới hạn sử dụng liên hệ S10 (VX4) | Công khai dữ liệu riêng trong lịch sử | R-10 |
| Dịch vụ email xác minh → người đăng và người tìm (VX5) | Thư không đến hoặc hộp thư chưa chứng minh tư cách sinh viên | R-11 xét việc chưa thống nhất cách xác minh với trường. Lỗi chuyển thư riêng chờ chọn phương thức. |
| Đăng nhập của trường nếu có, quy chế tham gia (VX5) | Trường không phản hồi về cơ chế và thông tin được xác nhận | R-11 |
| Gặp mặt và giao nhận đồ, nội quy KTX (VX1) | Không đến được điểm hẹn, đồ khác mô tả hoặc giao nhầm người nhận hộ | R-04, R-05, R-08 |
| Hai bên tự chuyển tiền qua ngân hàng hoặc ví, người bán tự báo nhận tiền (VX1) | Cọc ngoài chợ không được báo, khó chứng minh thanh toán khi hủy | R-02, R-09. Loại lỗi xử lý lệnh của ngân hàng vì chợ không chuyển tiền. |
| Quản trị nhóm hiện tại, Facebook và Zalo ↔ sinh viên | Trao đổi riêng làm mất dấu thỏa thuận | R-09. Loại việc đồng bộ bài và duyệt nhóm cũ vì chưa có luồng tích hợp với chợ. |

Theo [PR #3 tại 058ea65](https://github.com/nha-blip/se357/pull/3), X-01, X-04 và X-05 còn chờ B và C. Nếu hai bên khai chưa cọc rồi chuyển tiền ngoài chợ mà không báo, việc tự hủy sau thời hạn vẫn có thể dẫn đến mất cọc (R-02). Nếu đang kiểm tra đồ và chưa trả đủ, X-05 đề xuất cho hủy ngay vì đồ khác mô tả. Phản hồi của người bán không khôi phục giao dịch. Hoàn cọc và kiểm tra lại tin là hai việc riêng.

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

## Thử công thức Exposure trước buổi 1

**Chưa chốt ND2.** Codex đặt số thử cho 24 kết cục ở Exposure!6:29. BTH01 chỉ giúp nhận diện tình huống. Chưa có dữ liệu theo tuần để xác định L hay thang thiệt hại được nhóm duyệt để xác định S. Độ bất định cao, kể cả thứ tự sáu mã. Cột I dẫn căn cứ định tính, J nêu giả định khiến kết cục dễ hoặc khó xảy ra hơn, K giải thích mức thiệt hại. Các giả định chỉ giải thích thứ tự tương đối, chưa đủ để suy ra trị số chính xác.

Với mỗi mã trong một tuần thử nghiệm, xét sự cố đầu tiên và chỉ tính kết cục nặng nhất của sự cố đó. Hai dòng liền nhau loại trừ nhau. Mỗi L là xác suất tuyệt đối trong tuần. Phần còn lại là xác suất không ghi nhận hai kết cục này. P bằng tổng hai L, tối đa 1. Lưới dùng P và S lớn nhất của cặp. Exposure cộng hai tích L × S. Ví dụ R-01 có 0,20 × 6 + 0,12 × 9 = 2,28.

| Hạng thử | Mã | Exposure thử | Biện pháp tạm trong LOG-02 |
|---|---|---|---|
| 1 | R-03 | 2,40 | CM-01 nhắc phản hồi, CM-02 chuyển ca quá hạn có cọc hoặc chưa rõ |
| 2 | R-01 | 2,28 | CM-03 kiểm tra và khóa tin trong một giao dịch, CM-04 chặn xác nhận giao lần hai |
| 3 | R-05 | 1,95 | CM-05 công khai lỗi, CM-06 dừng nhận và báo sai mô tả |
| 4 | R-09 | 1,70 | Chờ nhóm |
| 5 | R-02 | 1,60 | Chờ nhóm |
| 6 | R-11 | 1,50 | Chờ nhóm |

B rà từng cặp, thay số thử, ghi người ước lượng ở H, cập nhật căn cứ và ghi người duyệt cùng ngày duyệt tại L:M. Không sắp xếp riêng Exposure. Nếu đổi quy ước sự kiện, sửa cách tính P và chú thích Lưới. LOG-02 ghi hạng tạm ở F15:F26 và gắn CM cố định theo mã R ở dòng 27–32. Nếu Ưu tiên đổi thứ tự, đối chiếu lại mã trước khi nhập chi phí ND3. Chờ C cung cấp kịch bản và cây để B kiểm tra tầng, cổng AND/OR, tập cắt và điểm hỏng đơn. Hai cây hiện có là bản nháp. Chờ nhóm duyệt và A kiểm tra ND2.

## Câu hỏi còn mở cho B

Chưa liên hệ và chưa có câu trả lời bổ sung. Khi nhận phản hồi, ghi ngày, người trả lời, nguồn đối chiếu và nội dung cho từng mã.

- **P02** — Kỳ quan sát bắt đầu và kết thúc ngày nào? Anh/chị xác định số giao dịch đã chốt và bị hủy (SL-11), số cuộc hẹn và ca vắng (SL-12) từ đâu? Có loại ca chưa rõ kết quả, đổi lịch và hủy trước giờ không? Cần đối chiếu riêng từng chỉ số với quy tắc tại BTH01 mục 4.3. Ngày cung cấp số liệu không xác định được kỳ quan sát.
- **Người phụ trách biểu mẫu** — Đã phát qua những kênh nào? Phiếu mở và đóng lúc nào, ngày nào? Có biết số người bỏ dở hoặc từ chối không? Các mục này đều chưa xác minh. Không quy số chưa biết về 0.

**Đính chính cho BTH02.** Hai chỉ số P02 nêu ở BTH01 mục 4.3 chưa đủ căn cứ để ước lượng rủi ro. Nếu BTH01 đã nộp, giữ lời đính chính này trong BTH02 và bỏ các tỷ lệ khỏi bản nộp. Nếu chưa nộp, B phối hợp A rà lại mục 4.2–4.4 và xuất lại PDF. Chưa có thông tin xác nhận tình trạng nộp BTH01.
