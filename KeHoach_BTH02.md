# Kế hoạch BTH02 cho 3 người (kèm phần BTH01 còn thiếu)

Đề tài: Chợ đồ cũ sinh viên trong trường. Ba người ghi là **A**, **B** và **C**. ND là nội dung thực hành trong đề BTH02.

**Cách chia:** A giữ mạch yêu cầu, B giữ mạch rủi ro và dữ liệu, C giữ mạch kịch bản và hành vi.

**Kiểm tra chéo:** A kiểm tra bài của B, B kiểm tra bài của C, C kiểm tra bài của A. Buổi báo cáo có hỏi đáp nên cả ba đều phải giải thích được toàn bài.

**Quy mô nhóm:** nhóm có 3 người. Đề ghi 4–5 người, nhưng giảng viên cho biết mỗi nhóm tối đa 4 người (A ghi lại ngày 01/01/2027).

**Luân phiên vai:** đề yêu cầu đổi vai mỗi buổi. Mảng việc chuyên môn giữ nguyên, ba vai dưới đây đổi theo buổi.

| Vai | Buổi 1 | Buổi 2 | Buổi 3 |
|---|---|---|---|
| Điều phối, giữ thời gian và mốc | A | B | C |
| Ghi biên bản và quyết định vào LOG-02 | B | C | A |
| Kiểm tra sản phẩm theo mục Tự kiểm của đề | C | A | B |

| | A · Yêu cầu | B · Rủi ro và dữ liệu | C · Kịch bản và hành vi |
|---|---|---|---|
| Trước buổi 1 | Rút gọn REQ, bổ sung loại và yêu cầu phi chức năng | Tạo bảng tính, hỏi P02 và thành viên phụ trách form | Viết 3 kịch bản |
| Buổi 1 | ND1: xung đột, thuật ngữ v2 | ND2: bảng rủi ro, lưới, Exposure | ND2: cây rủi ro, tập cắt |
| Buổi 2 | ND4: AHP, REQ-v2. ND5 | ND3: RRL, DDP. Bắt đầu ER | ND4: so sánh 3 phương án. Bắt đầu event trace |
| Buổi 3 | ND6: ngữ cảnh. ND7: use case | ND6: vấn đề, ER. ND7: DFD | ND8: event trace, activity. ND9: máy trạng thái |
| Điểm phụ trách (ước tính) | 29,5 | 23 | 27,5 |

20 điểm còn lại là phần chung: ND10 (12 điểm), báo cáo và đóng góp cá nhân (8 điểm). Đề chỉ cho điểm theo từng ND, nên điểm của ND2, ND4, ND7 được chia đôi để ước tính, riêng ND6 tính 3 điểm cho sơ đồ ngữ cảnh và 7 điểm cho sơ đồ vấn đề và ER.

## 1. Chốt trước khi chia việc

Cả nhóm dùng **một chức năng lõi cho mọi sơ đồ: giữ chỗ, chốt mua và giao nhận một món đồ**. Nếu mỗi người chọn một chức năng khác nhau thì ND10 sẽ không khớp.

- **Thực thể có vòng đời (ND9):** Giao dịch. Từ này chưa có trong bảng thuật ngữ 1.5, cần thêm vào bản v2.
- **Tên file bảng tính:** đề gọi là LOG-02, nhưng BTH01 đã có mục mang mã LOG-02. Khi dẫn mục cũ, ghi "BTH01/LOG-02".
- **Nơi làm việc:** một bảng tính chung có công thức, một thư mục `.drawio`, một file RD. Mỗi sơ đồ chỉ một người sửa.

## 2. Phần BTH01 còn thiếu (xong trước buổi 1)

| Việc | Vì sao BTH02 cần | Ai | Xong khi |
|---|---|---|---|
| **Ba kịch bản** (chính, bất thường, phản). BTH01 đã bỏ Bài 5 nên chưa có. | ND2 cần 3 WHAT-IF. ND8 và ND9 cần kịch bản chính và ngoại lệ. | C | Mỗi kịch bản đánh số bước, ghi ai làm gì, hệ thống phản hồi gì, kèm mã nguồn |
| **Yêu cầu phi chức năng.** Trong 52 REQ chỉ có 5 mục loại này: REQ-01, 02, 26, 27 là mục tiêu kinh doanh, chỉ REQ-32 ở mức hệ thống. | ND5 cần ít nhất 3, có số đo. ND1 và ND4 dùng chúng để giải thích lựa chọn. | A | Thêm ít nhất 2 mục, có nguồn |
| **Loại "ràng buộc" và "giả định".** BTH01 chưa phân loại này. | Đề yêu cầu ghi loại cho từng REQ. RD có mục riêng. | A | Mọi REQ có loại. REQ-21 và REQ-45 là ràng buộc, việc trường cho phép xác minh sinh viên (REQ-55) là giả định |
| **Cách P02 đếm số liệu (4.3):** 7 ngày nào, biết 6/40 ca hủy và 4/32 ca vắng hẹn từ đâu. | Hai tỷ lệ này có thể làm căn cứ ước lượng cho Exposure. P02 từng nói nhóm không thống kê được số giao dịch thành công (PVB-07). Số không nguồn bị trừ 5 điểm. | B | Bổ sung vào 4.3, ghi rõ đơn vị quan sát và mẫu số. Nếu P02 không trả lời được thì bỏ hai tỷ lệ |
| **Kênh và ngày phát phiếu (4.2),** số người từ chối hoặc bỏ dở nếu biết. | Ghi hạn chế khi dùng số khảo sát. | B hỏi thành viên phụ trách form | Bổ sung 4.2 và sửa câu "Chưa rõ kênh phát" ở 4.4 |

Không làm lại storyboard, Kano và nguyên mẫu. Nếu BTH01 chưa nộp thì sửa bài và xuất lại PDF. Nếu đã nộp thì ghi các bổ sung này vào BTH02.

## 3. Lịch làm việc

### Trước buổi 1

- [ ] **A:** Rút 52 REQ còn 20–30, mỗi mục có mã, mô tả một dòng, nguồn, loại và dấu "mơ hồ" nếu có.
  - Bốn mục tiêu kinh doanh REQ-01, 02, 26, 27 đã trùng với MT-01–MT-04, chuyển sang phần mục tiêu.
  - Xem xét gộp: 05–28–47, 04–39, 07–49, 06–33, 08–50, 36–37, 17–18–25, 14–29, 19–44. Gộp hết thì còn khoảng 37.
  - Hoãn thêm khoảng 10 mục, ví dụ REQ-23, 31, 43, 46, 52. Mỗi mục gộp, hoãn hoặc bỏ đều ghi lý do.
- [ ] **C:** Viết ba kịch bản.
  - Chính: tìm đồ, nhắn tin, giữ chỗ, chốt mua, hẹn, xem đồ, thanh toán, xác nhận đã nhận.
  - Bất thường: một bên không đến hoặc im lặng đến khi hết hạn giữ chỗ (PVC-08, PVB-08).
  - Phản: người bán đã chốt với người này rồi bán cho người khác (PVC-06, PVC-08).
- [ ] **B:** Tạo bảng tính LOG-02 đủ 7 cột theo đề và các trang cho ND1–ND4. Hỏi P02 cách đếm số liệu, hỏi thành viên phụ trách form về kênh và ngày phát phiếu.
- [ ] **Chung:** Đọc chéo và chốt danh sách REQ, kịch bản.

### Buổi 1: xung đột và rủi ro

- [ ] **A · ND1:** Ma trận 12–15 REQ, ít nhất 6 xung đột, thuật ngữ v2.
- [ ] **B · ND2:** Ít nhất 10 rủi ro, lưới định tính, Exposure cho 6 rủi ro cao nhất.
- [ ] **C · ND2:** Cây rủi ro từ 3 tầng có AND và OR, tập cắt. Sau đó đề xuất ít nhất 2 biện pháp cho mỗi rủi ro trong 3 rủi ro đầu.
- [ ] **Chung (30 phút cuối):** Kiểm tra chéo, chốt 6 rủi ro và 5–6 biện pháp để B làm ND3.

**Mốc:** có ma trận xung đột và cây rủi ro.

### Buổi 2: biện pháp, ưu tiên, viết yêu cầu

- [ ] **B · ND3:** RRL cho 3 rủi ro đầu, DDP với 4 mục tiêu MT-01–MT-04, ngân sách 60%, REQ-N mới.
- [ ] **C · ND4:** So sánh 3 phương án duyệt tin, ít nhất 5 tiêu chí, độ nhạy ±0,1.
- [ ] **Chung · ND4:** Mỗi người tự so sánh cặp 6–8 REQ, rồi thống nhất một ma trận cho giá trị và một ma trận cho chi phí.
- [ ] **A · ND4:** Tính AHP và CR, vẽ đồ thị giá trị – chi phí, lập REQ-v2.
- [ ] **C:** Rà LOG-02, mỗi mục đều có quyết định và lý do.

**Mốc bắt buộc:** giảng viên ký nhận REQ-v2 và LOG-02. Làm xong mốc này rồi mới chuyển sang các việc dưới đây. Việc nào chưa kịp thì làm giữa buổi 2 và buổi 3.

- [ ] **A · ND5:** Sửa đoạn mẫu, viết lại 10 REQ theo Phụ lục A (ít nhất 3 mục phi chức năng), bảng quyết định, nhóm REQ theo một tiêu chí.
- [ ] **B · ND6:** Chốt thực thể và thuộc tính của ER trước buổi 3, vì sơ đồ của A và C phải dùng đúng các tên này.
- [ ] **C · ND8:** Lập danh sách sự kiện cho event trace, kèm thuộc tính và bên gửi, bên nhận.

### Buổi 3: sơ đồ

- [ ] **A · ND6:** Cập nhật sơ đồ ngữ cảnh từ BTH01, giải thích điểm thay đổi.
- [ ] **A · ND7:** 6–10 use case có include và extend, bảng truy xuất use case với REQ. Hoàn tất ND5 nếu còn.
- [ ] **B · ND6:** Sơ đồ vấn đề và ER.
- [ ] **B · ND7:** DFD mức 0 và mức 1, kèm quy tắc biến đổi.
- [ ] **C · ND8:** Event trace chính và ngoại lệ, activity có swimlane và fork/join, đoạn so sánh.
- [ ] **C · ND9:** Máy trạng thái Giao dịch, ít nhất 6 trạng thái và 3 guard, các vết, bảng kiểm guard.

**Mốc:** xin giảng viên góp ý sơ đồ tại lớp. Nên có ER và event trace trước để được góp ý sớm. A xong trước thì đối chiếu tên trên các sơ đồ với thuật ngữ v2.

### Một tuần ngoài lớp

| Ngày | A | B | C |
|---|---|---|---|
| 1–2 | Hoàn tất ND5, sơ đồ ngữ cảnh và use case | Hoàn tất sơ đồ vấn đề, ER và DFD | Hoàn tất ND8 và ND9 |
| 3 | Kiểm tra DFD với ER, use case với REQ | Kiểm tra event trace và máy trạng thái với ER | Kiểm tra use case và REQ với kịch bản |
| 4–5 | Ghép RD mục 1 và 2, bảng truy xuất | Ghép phụ lục: LOG-02, DDP, AHP | Ghép RD mục 3, lập bảng kiểm nhất quán |
| 6 | Sửa lỗi nhất quán ở phần mình, ghi trước và sau | Sửa lỗi nhất quán ở phần mình, viết nhận xét khoảng 150 từ | Sửa lỗi nhất quán ở phần mình, làm slide tối đa 8 trang |
| 7 | Đọc lại toàn bộ RD | Kiểm tra công thức, đóng gói, nộp | Tổng hợp nhật ký đóng góp |

Cả nhóm phải ghi được ít nhất 3 lỗi nhất quán thật. Mỗi người tự ghi nhật ký đóng góp sau từng buổi. Trước buổi báo cáo, cả ba tập trình bày 10 phút một lần.

## 4. Chất liệu có sẵn từ BTH01

Đây là gợi ý để bắt đầu nhanh. Nhóm cần tự đánh giá lại loại và cách giải quyết.

| Dùng cho | Gợi ý | Nguồn |
|---|---|---|
| Xung đột mạnh | REQ-12 (người bán tự chọn) với REQ-24 hiểu theo S05 (người mua chốt đầu tiên, không cần người bán phê duyệt). Xem X-01 ở ND1. | LOG-01, S05 |
| Xung đột yếu | REQ-12 (người bán chọn người mua) với REQ-35 (giữ chỗ). Điều kiện biên: trong hạn giữ chỗ có người trả cao hơn hoặc đến sớm hơn. | LOG-01 |
| Xung đột yếu | REQ-16 (hủy khi hai bên đồng ý) với REQ-37 (giữ chỗ tự hết hạn). Điều kiện biên: hết hạn khi đã chốt hoặc đã cọc. | LOG-15 |
| Xung đột thuật ngữ | "Đánh giá" món đồ (REQ-17) và "đánh giá" người bán (REQ-41) | LOG-11 |
| Hai nhóm bên liên quan | Người bán bắt buộc cọc trước khi cho xem đồ, người mua muốn kiểm tra trước khi trả tiền (REQ-45). Cần làm rõ "trả tiền" có gồm tiền cọc không. | LOG-09 |
| Hai nhóm bên liên quan | Xem lịch sử người bán (REQ-42) với bảo vệ thông tin cá nhân (REQ-32) | LOG-16 |
| Gốc cây rủi ro | Người mua đã chốt nhưng đến nơi không nhận được đồ | PVC-06, PVC-08 |
| Số liệu cho rủi ro | Xem bảng mẫu số bên dưới | 4.3, 4.4 |
| Ba phương án ở ND4 | Người duyệt từng tin trước khi đăng. Kiểm tra tự động, chỉ tin đáng ngờ mới chuyển cho người duyệt. Đăng ngay, xét lại khi có phản ánh. | LOG-04, VX2 |
| Bảng quyết định | Xử lý đề nghị hủy theo X-04 và X-05: đồ khác mô tả, bên kia đồng ý, đã trả lời trước hạn, chưa trao tiền hoặc đồ (ND5) | BTH01/LOG-02, LOG-15 |
| Chuyên biệt hóa trong ER | Tin đăng gồm tin bán, tin đổi, tin tặng | REQ-30, thuật ngữ 04 |
| Trạng thái của Giao dịch | Giao dịch bắt đầu từ lúc chốt mua: Đã chốt mua, Đã nhận tiền, Đã nhận đồ, Chờ trả lời hủy, Chờ xác minh, Hoàn tất, Đã hủy. Đề nghị mua và giữ chỗ là vòng đời riêng. | Thuật ngữ v2, mục 25 và 31 |

**Mẫu số của các số liệu dùng cho rủi ro**

| Số liệu | Đơn vị và mẫu số | Không được dùng như |
|---|---|---|
| 7/32 (Q4) | Người từng tìm đồ. 7 người chọn "đồ đã có người nhận" là khó khăn lớn nhất ở lần tìm gần nhất. | Xác suất một giao dịch đã chốt bị giao hụt |
| 12/19 (Q15) | Người từng đề nghị hủy. 12 người bị bên kia từ chối ở lần gần nhất. | Tỷ lệ giao dịch bị hủy |
| 8/43 (Q17) | Người từng giao nhận. 8 người giao hoặc nhận qua người giao hộ ở lần gần nhất. BTH01 ghi 8/51 vì tính trên tổng số phiếu. Xem tần suất Q17 bên dưới. | Tỷ lệ giao nhầm người |
| 6/40 (SL-11) | Giao dịch đã chốt. 6 giao dịch bị hủy. Chưa rõ cách P02 ghi nhận. | Số liệu của toàn trường |
| 4/32 (SL-12) | Cuộc hẹn. 4 cuộc có bên vắng. Chưa rõ cách P02 ghi nhận. | Số liệu của toàn trường |

**Tần suất Q17** (nơi giao hoặc nhận đồ cũ lần gần nhất, chọn một đáp án, đếm từ 51 phiếu trong file Excel khảo sát)

| Đáp án | Số người | Tính vào mẫu số |
|---|---|---|
| Trong trường, ngoài KTX | 12 | Có |
| KTX | 8 | Có |
| Nhà hoặc phòng trọ ngoài KTX | 8 | Có |
| Nơi công cộng khác | 7 | Có |
| Qua người giao hộ | 8 | Có |
| **Cộng, đã từng giao nhận** | **43** | |
| Chưa giao nhận | 8 | Không |
| Khác, không nhớ, bỏ trống | 0 | |
| **Tổng số phiếu** | **51** | |

Hai nhóm 8 người là khác nhau. Cả 8 người "chưa giao nhận" đều chọn "chưa tham gia" ở Q2. Cả 8 người giao qua người giao hộ đều từng tìm mua, hỏi mua hoặc đăng bán.

Nếu không có dữ liệu đếm theo giao dịch, ghi Likelihood là **xác suất ước lượng**, kèm tên người ước lượng và căn cứ. Không chép thẳng tỷ lệ khảo sát vào cột Likelihood.

Severity, Impact, Reduction và chi phí phần lớn là nhóm tự ước lượng. Ghi rõ ai ước lượng và dựa vào đâu ngay bên cạnh con số.

## 5. Kiểm tra trước khi nộp

- [ ] Mọi REQ, xung đột, rủi ro, sơ đồ đều có mã và dẫn được về nguồn BTH01 (thiếu: −5)
- [ ] Mở bảng tính, bấm vào các ô kết quả thấy công thức (dán số: −5)
- [ ] Mọi con số có nguồn (thiếu: −5)
- [ ] Trọng số có tổng bằng 1, CR không quá 0,1
- [ ] Mỗi sơ đồ có tiêu đề, phạm vi, danh sách REQ, ảnh và file nguồn, tối đa khoảng 12 phần tử chính
- [ ] Tên trên mọi sơ đồ giống bảng thuật ngữ v2
- [ ] Đủ 5 phần hồ sơ, đặt tên `BTH02_<Nhóm>_<mô tả>`
- [ ] Nộp đúng hạn (muộn: −10% mỗi ngày)

Nếu thiếu thời gian, bỏ các phần đề ghi tùy chọn hoặc nâng cao trước: R-net, SADT, statechart song song.
