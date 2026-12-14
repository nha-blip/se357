# Bài thực hành 01 – Hiểu miền & Khám phá yêu cầu
## Chợ đồ cũ sinh viên trong trường · Bài 1–4

P01 chờ khá lâu mới bán được vài cuốn sách trên nhóm Facebook (PV-BS-01) và khó lọc tin khi mua (PV-02). Nhóm tìm hiểu cách sinh viên trong trường rao, tìm đồ, thỏa thuận giá, giao nhận, hủy và phản ánh sự cố. Việc tặng, đổi đồ, hỗ trợ người vừa tốt nghiệp và lựa chọn đơn vị vận hành còn để ngỏ.

**Quy ước** — S chỉ nguồn, PV chỉ thông tin phỏng vấn, QD là đề xuất sau phỏng vấn, REQ là yêu cầu sơ bộ, LOG là mục trong sổ chuyển tiếp và VX là vùng xám. N09-A thuật lại cuộc phỏng vấn P01 và đã đối chiếu 11 câu trả lời với tin nhắn riêng ngày 13/10/2026. [CHƯA CÓ DỮ LIỆU] đánh dấu việc chưa thực hiện.

## Bài 1 – Hiểu miền và xác định ranh giới

### 1.1 Nhật ký nguồn

| Nguồn, bên cung cấp và thời điểm | Loại | Thông tin chính | Độ tin cậy và giới hạn |
|---|---|---|---|
| S01 · P01 qua N09-A, `phong-van.md` v1.2, 12–13/10/2026 | Hiện trạng | Bán sách, tìm đồ, trả giá, trả tiền và duyệt tin | Một người, chưa kiểm chứng độc lập |
| S02 · Nhóm Facebook “pass đồ”, P01, 12–13/10/2026 | Kênh hiện tại | Rao, tìm, bình luận, nhắn riêng | Qua S01, chưa quan sát |
| S03 · Chợ Tốt, [Mẹo khi mua điện thoại](https://trogiup.chotot.com/nguoi-mua/meo-khi-mua-dien-thoai/), tra cứu 14/12/2026 | Chợ tương tự | Kiểm tra đồ, hẹn gặp, rủi ro mất cọc | Hướng dẫn của chợ cho một loại hàng |
| S04 · Meta, [Facebook Marketplace](https://about.fb.com/news/2016/10/introducing-marketplace-buy-and-sell-with-your-local-community/), 03/10/2016 | Chợ tương tự | Lọc theo nơi, loại, giá và nhắn chủ tin | Bản giới thiệu, khác nhóm của P01 |
| S05 · SE100 – N09, yêu cầu và quy tắc nội dung, 22/11/2026 | Dự án mẫu | Duyệt, khóa tin, hủy, đánh giá sau nhận | Mẫu sinh viên, có phần trùng S01 |
| S06 · ĐH Bách khoa – ĐHQG-HCM, [Sách cũ – Tri thức mới](https://hcmut.edu.vn/tintuc/Recap-Le-phat-dong-chuong-trinh-sach-cu-tri-thuc-moi-nam-2026), 17/03/2026 | Tổ chức | Tặng, đổi giáo trình tại ký túc xá (KTX) | Tin của trường về một sự kiện |
| S07 · UC Santa Barbara, [Move Out Sale Donations](https://www.dls.ucsb.edu/surplus-sales/move-out2026), 2026 | Tổ chức | Nhận đồ theo kích cỡ khi trả phòng, bán lại đầu kỳ | Hướng dẫn nước ngoài, khác điều kiện lưu kho |
| S08 · ĐH Nha Trang, [Nội quy KTX](https://trungtampvth.ntu.edu.vn/uploads/44/files/Documents/KTX/Noi%20quy%20KTX.pdf), 20/08/2021, mục 1.1 và 2.1 | Nội quy | Giờ mở cửa, điều kiện khách ra vào | Văn bản trường khác |
| S09 · Quốc hội, [Luật Thương mại điện tử 122/2025/QH15](https://vanban.chinhphu.vn/?docid=216503&pageid=27160), 10/12/2025 | Quy định | Đối chiếu vai trò nền tảng trung gian | Chính thức, cần xét phạm vi (VX6) |
| S10 · Quốc hội, [Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15](https://vanban.chinhphu.vn/?classid=1&docid=214590&pageid=27160&typegroup=), 26/06/2025, Điều 3 | Quy định | Rà mục đích, phạm vi và thời hạn lưu dữ liệu | Chính thức, chưa rõ quyền xem |
| S11 · Văn phòng Quốc hội, [Luật Bảo vệ quyền lợi người tiêu dùng, 47/VBHN-VPQH](https://vanban.chinhphu.vn/?docid=217232&pageid=27160), 17/03/2026, Điều 1–3 | Quy định | Phân biệt thanh lý cá nhân và kinh doanh khi có tranh chấp | Bản hợp nhất, xét từng giao dịch |
| S12 · Nhóm phân tích, bản nháp “Chợ đồ cũ sinh viên”, không ghi ngày | Giả thuyết | Zalo, đồ trọ, giá và mùa ra trường | Nội bộ, cần kiểm chứng |

Còn thiếu quy chế trường, nội quy KTX, lịch học và quy tắc nhóm tại nơi khảo sát.

### 1.2 Thế giới – vùng chung – máy móc

| Thế giới | Vùng chung | Máy móc |
|---|---|---|
| Sinh viên có sách dư (PV-01). | Người bán gửi tin và ảnh nếu có. | Chợ thu nhỏ ảnh. |
| Người mua cân nhắc ngân sách (PV-01). | Người mua chọn tiêu chí và xem tin. | Chợ sắp xếp kết quả. |
| Hai bên thống nhất giá (PV-05). | Hai bên gửi và đọc đề nghị trả giá. | Chợ gom tin nhắn theo cuộc trao đổi. |
| Người bán nhận tiền (PV-06). | Người bán báo đã giao đồ. | Chợ cập nhật số tin còn hiệu lực. |
| Người mua xem độ hao mòn (PV-08). | Người mua gửi nhận xét. |  |
| Sinh viên dọn đồ trước hạn trả phòng. | Người xem báo tin đáng ngờ. |  |

### 1.3 So sánh system-as-is và system-to-be

| Khía cạnh | Hiện trạng | Vấn đề | Hướng dự kiến |
|---|---|---|---|
| Tìm người mua | P01 chờ lâu mới bán được sách (PV-BS-01). | Chưa rõ nguyên nhân chờ. | Hiển thị tin còn hiệu lực và hạn nhận. |
| Tìm đồ | P01 khó lọc bài (PV-02). | Chưa rõ tiêu chí chính. | Thử lọc theo loại, giá, khu vực (S04, S12). |
| Tình trạng | P01 thường hỏi thêm (PV-03). | Sách cùng tên có thể khác bản. | Ghi lần xuất bản, lỗi hoặc khả năng dùng thử. |
| Giá và chốt mua | P01 thương lượng qua tin nhắn, người bán có thể chọn theo giá hoặc thứ tự liên hệ (PV-04, PV-05). | Người hỏi trước dễ hiểu là đã được giữ đồ. | Phân biệt giá rao, giá chốt và các mốc giữ, chốt, bán. |
| Duyệt tin | P01 muốn duyệt trước (PV-10). | Tin có thể chờ lâu. | So sánh duyệt trước, theo dấu hiệu hoặc sau phản ánh. |
| Tiền cọc | P01 chưa gặp tin đáng ngờ (PV-09). S03 cảnh báo mất cọc. | Chưa rõ nơi tiếp nhận. | Cho báo nghi vấn và theo dõi kết quả. |
| Giao nhận | P01 mô tả đến lúc người bán nhận tiền (PV-06). | Chưa rõ khi nào giao đồ. | Tách thanh toán, hẹn, kiểm tra và nhận đồ. |
| Hủy và nhận xét | P01 nêu đồng thuận hủy và tiêu chí nhận xét (PV-07, PV-08). | Chưa rõ cách xử lý im lặng. | Tách đề nghị hủy với hủy xong, nhận xét với khiếu nại. |
| Dọn phòng | Nguồn đồ và nhu cầu đầu kỳ có thể lệch nhau (S06, S07, S12). | Đồ còn dùng được có thể bị bỏ. | Ghi hạn nhận và hình thức bán, đổi hoặc tặng. |

**Mục tiêu kinh doanh** dự kiến được đo theo kế hoạch 4.3, so sánh các kỳ cùng độ dài, mùa và loại đồ. Chưa có số liệu nền.

| Mục tiêu | Đại lượng đo và chiều cải thiện | Nguồn |
|---|---|---|
| MT-01 · Bán kịp lúc (REQ-01) | Giảm trung vị số ngày từ đăng đến giao, theo dõi cả tỷ lệ bán được (SL-05, SL-06). | PV-BS-01 |
| MT-02 · Tìm đúng món (REQ-02) | Giảm trung vị số phút đến tin phù hợp đầu tiên, đếm riêng lượt tìm thất bại (SL-07). | PV-02 |
| MT-03 · Giảm lãng phí (REQ-26) | Tăng tỷ lệ bán, đổi, tặng và giảm tỷ lệ vứt đồ khi trả phòng (SL-08). | S06, S07, S12 |
| MT-04 · Giảm thiệt hại (REQ-27) | Giảm số vụ lừa đảo có thiệt hại đã xác minh trên cùng lượng tin, tách số phản ánh theo tháng (SL-09). | S03, S12 |

### 1.4 Sơ đồ ngữ cảnh

![Sơ đồ ngữ cảnh](SoDoNguCanh_ChoDoCu.png)

Ranh giới hệ thống chỉ bao quanh Chợ đồ cũ sinh viên, còn người dùng, người vận hành, kênh hiện tại, dịch vụ và quy định thuộc ngữ cảnh bên ngoài. Hai bên dự kiến tự thanh toán và giao nhận (QD-01).

| Vùng xám | Ranh giới còn mở | Câu hỏi phỏng vấn | Câu ở 3.1 |
|---|---|---|---|
| VX1 · Thanh toán, giao nhận | Tự giao nhận, giới hạn ra vào KTX (QD-01, S08) | Chợ ghi mốc nào? Ai chọn nơi hẹn và lo chở đồ lớn? | A6, C7, D4 |
| VX2 · Duyệt tin | Duyệt trước, đánh dấu nghi vấn (PV-10, QD-02) | Dấu hiệu nào cần xét ngữ cảnh? Ai quyết định cho đăng? | B4, B5 |
| VX3 · Chờ hủy | Cần đồng thuận, chưa rõ hạn (PV-07, QD-03) | Nếu một bên im lặng, ai can thiệp? Khi nào được tìm người khác? | A8, B8, C8 |
| VX4 · Liên hệ ngoài chợ | Phạm vi chia sẻ liên hệ (PV-04, S10) | Ai quyết định chia sẻ thông tin gì, cho ai và khi nào? | A4, C5 |
| VX5 · Thành viên | Có email chưa đủ chứng minh đang học | Sắp hoặc đã tốt nghiệp có được tham gia? Trường cho xác minh thế nào? | D1, D5 |
| VX6 · Trách nhiệm | Duyệt tin và xử lý tranh chấp (S09, S11) | Ai xác định quy định áp dụng? Ai nhận, chuyển hoặc xử lý khiếu nại? | D2, D3, B6 |

### 1.5 Bảng thuật ngữ sơ bộ

| Mã | Thuật ngữ | Định nghĩa | Đồng nghĩa hoặc dễ nhầm |
|---|---|---|---|
| 01 | Người bán | Sinh viên chuyển đồ để nhận tiền. | Có thể đổi vai |
| 02 | Người mua | Sinh viên tìm hoặc nhận đồ có trả tiền. | Hỏi mua chưa chắc mua |
| 03 | Người kiểm duyệt | Người xét tin và phản ánh theo nội quy. | Khác quản trị nhóm cũ |
| 04 | Tin đăng | Lời rao bán, đổi hoặc tặng đồ. | Bài đăng, bài rao |
| 05 | Danh mục | Nhóm đồ có đặc điểm chung để lọc tin. | Giáo trình, xe đạp |
| 06 | Tình trạng món đồ | Mức hao mòn, lỗi và khả năng sử dụng. | Khác trạng thái còn bán |
| 07 | Giá tham khảo | Giá dùng để so với món tương tự. | Giá rao có thể khác giá bán |
| 08 | Báo cáo vi phạm | Phản ánh dấu hiệu bất thường để xem xét. | Chưa kết luận vi phạm |
| 09 | Thương lượng | Hai bên trao đổi về giá và điều kiện giao. | Hỏi giá chưa phải chốt |
| 10 | Chốt mua | Hai bên thống nhất việc mua bán. | Cần xác định mốc chốt |
| 11 | Giữ đồ | Hứa dành đồ cho một người đến hạn hẹn. | Có thể không cọc |
| 12 | Đặt cọc | Trả trước một khoản để bảo đảm thỏa thuận. | Khác trả đủ |
| 13 | Đề nghị hủy | Một bên đề xuất dừng thỏa thuận. | Chưa đồng nghĩa đã hủy |
| 14 | Điểm hẹn | Nơi hai bên thống nhất xem hoặc giao đồ. | Có thể khác nơi ở |
| 15 | Giao nhận | Chủ đồ bàn giao món đồ cho người nhận. | Khác mốc nhận tiền |
| 16 | Tặng miễn phí | Cho đồ mà không đòi tiền hay vật đổi. | Tặng 0 đồng |
| 17 | Trao đổi đồ | Hai bên đổi món này lấy món khác. | “Trao đổi” còn nghĩa trò chuyện |
| 18 | Đánh giá món đồ | Nhận xét chất lượng đồ đã nhận. | Khác đánh giá người bán |
| 19 | Thanh lý | Chuyển nhượng đồ không còn cần dùng. | “Pass đồ” thường là bán lại |
| 20 | Đã bán | Chủ đồ báo việc bán đã hoàn tất. | Cần xác nhận đã giao |
| 21 | Khóa tin | Tạm ngừng nhận thêm lượt chốt mua. | Khác ẩn tin vi phạm |
| 22 | Kiểm duyệt | Xét tin theo quy tắc công khai của chợ. | Không bảo chứng chất lượng đồ |

## Bài 2 – Phân tích bên liên quan và chọn kỹ thuật

### 2.1 Danh sách bên liên quan

| Mã | Bên liên quan | Quan hệ |
|---|---|---|
| SH-01 | Sinh viên bán hoặc tặng đồ | Trực tiếp |
| SH-02 | Sinh viên mua hoặc nhận đồ | Trực tiếp |
| SH-03 | Quản trị viên nhóm “pass đồ” hiện tại | Trực tiếp |
| SH-04 | Người kiểm duyệt chợ dự kiến | Trực tiếp |
| SH-05 | Đơn vị chủ quản hoặc phê duyệt nguồn lực | Gián tiếp |
| SH-06 | Nhóm phân tích, phát triển và bảo trì | Trực tiếp |
| SH-07 | Sinh viên sắp ra trường | Trực tiếp |
| SH-08 | Sinh viên năm nhất | Trực tiếp |
| SH-09 | Đoàn Thanh niên, Hội Sinh viên | Gián tiếp |
| SH-10 | Phòng Công tác sinh viên (CTSV) | Gián tiếp |
| SH-11 | Ban quản lý KTX | Gián tiếp |
| SH-12 | Đầu mối pháp chế, quy chế và bảo vệ dữ liệu | Gián tiếp |
| SH-13 | Bảo vệ trường hoặc KTX | Gián tiếp |
| SH-14 | Đơn vị công nghệ thông tin của trường | Gián tiếp |
| SH-15 | Ngân hàng hoặc nhà cung cấp ví điện tử | Gián tiếp |
| SH-16 | Quản trị chợ dự kiến | Trực tiếp |
| SH-17 | Nhà cung cấp dịch vụ thư | Gián tiếp |

### 2.2 Phân tích từng bên liên quan

Đánh giá sơ bộ để chọn người gặp, chưa có cam kết tham gia của trường.

| Bên | Vị trí | Quyền quyết định | Tri thức và trình độ miền | Tiếp xúc | Lợi ích và xung đột tiềm ẩn | Ảnh hưởng đến chấp nhận | Tiếp cận |
|---|---|---|---|---|---|---|---|
| SH-01 | Sinh viên | Giá, người mua, hạn giữ | Rõ đồ, cách rao | Khi bán | Muốn giá tốt, SH-02 muốn ưu tiên người hỏi trước | Cao | Dễ |
| SH-02 | Sinh viên | Chọn món, nhận đồ | Rõ cách tìm, kiểm tra | Khi tìm | Muốn xem trước, SH-01 muốn cọc | Cao | Dễ |
| SH-03 | Quản trị nhóm | Xét bài, cho quan sát | Hiểu rõ ngoại lệ | Khi có bài, phản ánh | Giữ riêng tư, SH-06 cần số liệu | Cao | Khó |
| SH-04 | Duyệt tin | Xét tin theo quyền | Cần nắm rõ quy tắc | Theo ca | Cần rà kỹ, SH-07 cần đăng gấp | Cao | Khó |
| SH-05 | Bảo trợ | Duyệt phạm vi, chi phí | Nắm hạn mức | Khi duyệt | Muốn hạn chế chi phí, SH-16 cần đủ người | Cao | Khó |
| SH-06 | Dự án | Đề xuất phương án | Rõ kỹ thuật, ít biết ngoại lệ | Suốt dự án | Muốn giới hạn phạm vi, SH-02 có thể cần chợ lo chở đồ | Cao | Dễ |
| SH-07 | Sinh viên cuối khóa | Bán, tặng, giữ, bỏ | Rõ hạn và phí chuyển | Theo đợt | Muốn rao sau tốt nghiệp, SH-10 có thể hạn chế | Cao | Dễ |
| SH-08 | Sinh viên mới | Chọn bản sách, nơi nhận | Rõ nhu cầu, ít biết giá | Đầu kỳ | Muốn so từng món, SH-01 bán cả bộ | Cao | Dễ |
| SH-09 | Đoàn, Hội | Huy động người | Hiểu các khóa | Theo đợt | Muốn đông người, SH-11 hạn chế tụ tập | Cao | Dễ |
| SH-10 | CTSV | Xác nhận quy chế, đầu mối | Rõ tư cách sinh viên | Khi hỗ trợ | Muốn rõ trách nhiệm, SH-16 muốn giới hạn việc tiếp nhận | Cao | Khó |
| SH-11 | Quản lý KTX | Nơi hẹn, ra vào | Rõ nội quy, địa bàn | Khi hẹn | Hạn chế khách, SH-07 muốn giao tận phòng | Cao | Khó |
| SH-12 | Tư vấn trường | Giải thích, kiến nghị | Am hiểu văn bản | Khi rà soát | Hạn chế chia sẻ, SH-16 cần dữ liệu xác minh | Cao | Khó |
| SH-13 | Trực cổng | Chỉ dẫn khách | Rõ giờ đông, lối đi | Theo ca | Cần lối đi thoáng, SH-01 muốn giao ở cổng | Thấp | Dễ |
| SH-14 | Quản lý tài khoản | Xét cách xác minh | Rõ tài khoản | Khi xác minh | Hạn chế chia sẻ, SH-16 cần biết tư cách | Cao | Khó |
| SH-15 | Dịch vụ ngoài | Xác nhận chuyển tiền | Rõ chuyển tiền, ít biết giao đồ | Khi trả tiền | Chỉ tra soát tiền, SH-02 có thể cần hỗ trợ tranh chấp hàng | Thấp | Khó |
| SH-16 | Quản trị chợ | Phân công, chuyển đơn | Cần rõ quyền hạn, nhân lực | Theo đợt | Muốn xử lý nhanh, SH-04 cần rà ca khó | Cao | Khó |
| SH-17 | Dịch vụ ngoài | Áp dụng điều kiện gửi | Rõ chuyển thư | Khi xác minh | Hạn chế thư lặp, SH-08 cần nhận lại thư | Thấp | Khó |

### 2.3 Chọn người để gặp

| Ảnh hưởng đến yêu cầu | Dễ tiếp cận | Khó tiếp cận |
|---|---|---|
| Cao | SH-01, SH-02, SH-06, SH-07, SH-08, SH-09 | SH-03, SH-04, SH-05, SH-10, SH-11, SH-12, SH-14, SH-16 |
| Thấp | SH-13 | SH-15, SH-17 |

| Bên chọn gặp trực tiếp | Lý do và cách tiếp cận |
|---|---|
| SH-01 | Hỏi lại P01 về giá sách và thời gian chờ. |
| SH-02 | Mời người mua ngoài lớp đối chiếu cách tìm, chốt và nhận đồ. |
| SH-03 | Nhờ giới thiệu người thực sự xét bài hoặc xử lý phản ánh. |
| SH-07 | Qua nhóm cuối khóa, hỏi kết quả dọn phòng kể cả đồ chưa rao. |
| SH-08 | Qua sinh hoạt đầu khóa, hỏi cách so giá, chọn bản sách và nơi nhận. |
| SH-09 | Hỏi kinh nghiệm kết nối các khóa và tiếp nhận đồ tặng. |
| SH-10 | Xác định thẩm quyền về tư cách, chủ quản và chuyển vụ việc. |
| SH-11 | Xin nội quy và kiểm tra điều kiện nhận đồ lớn. |

**Khai thác gián tiếp.** SH-04 và SH-16 chưa có người đảm nhiệm nên tham khảo SH-03. Với SH-05, SH-12, SH-14, tra văn bản và nhờ SH-10 giới thiệu đầu mối. SH-06 tự rà hồ sơ dự án. Hỏi SH-11 về quy định tại cổng của SH-13. Đọc điều kiện sử dụng dịch vụ ngoài của SH-15 và SH-17.

### 2.4 Chọn kỹ thuật cho từng nguồn

| Nguồn | Tri thức cần lấy | Kỹ thuật và lý do | Thời gian, mức sẵn sàng | Mức quen | Rủi ro và dự phòng |
|---|---|---|---|---|---|
| S01–S12, SH-06 | Có ý thức về quy trình | Đọc chéo để tìm chỗ thiếu | 45 phút, có sẵn | Đã làm | Trùng lời P01, quy về S01 |
| SH-01 | Có ý thức về giá, vô thức khi chọn người | Phỏng vấn bán cấu trúc để dựng lại lần bán | Hẹn lại 20 phút | Đã làm | Lẫn nhiều lần, hỏi từng món |
| SH-02, SH-08 | Có ý thức về ngân sách, vô thức khi lọc | Hỏi và quan sát tiêu chí tìm thực tế | 20 phút theo lịch học | Tập quan sát | Tìm thất bại, ghi cả lượt bỏ dở |
| SH-03, S02 | Có ý thức về quy tắc, vô thức về ngoại lệ | Quan sát, đếm và đối chiếu lời kể | Hỏi 25 phút lúc rảnh, xin xem 60 phút | Tập đếm | Nhóm riêng, xin số tổng hợp hoặc đổi kênh |
| SH-07 | Tiềm thức khi tặng, giữ, bỏ | Gợi lại từng món để xét hạn dọn | 15 phút, tránh ngày trả phòng | Tập gợi nhớ | Chỉ nhớ đồ bán, hỏi đồ tặng, bỏ, mang về |
| SH-09, SH-10 | Có ý thức về trách nhiệm | Hỏi có cấu trúc, gửi trước để tìm đúng người | Xin 15 phút mỗi bên | Tập hỏi | Sai đầu mối, nhờ chuyển câu hỏi |
| SH-11, SH-13 qua SH-11 | Có ý thức về nội quy, vô thức về ngoại lệ | So nội quy với tình huống nhận bàn | 15 phút ngoài giờ đông | Tập đối chiếu | Nhầm nội quy, xin bản tại chỗ |
| SH-01, SH-02, SH-07, SH-08 | Có ý thức về tần suất, mức quan trọng | Phiếu hỏi cả người chưa giao dịch | Tự nguyện lúc rảnh | Thử với 3 người | Mẫu lệch, mở rộng khoa và khóa |
| SH-01, SH-02, SH-07, SH-08 | Tiềm thức về quan hệ khái niệm | Card sort mở để tự đặt tên nhóm | 30 phút, xếp riêng | Tập điều phối | Bắt chước, xáo thẻ và xếp độc lập |
| SH-04, SH-05, SH-12, SH-14–SH-17 | Có ý thức về trách nhiệm, dịch vụ | So quy chế, điều kiện dịch vụ với ca của SH-03 | 30 phút, tùy đầu mối | Tập rà văn bản | Chưa rõ quyền hạn, hỏi theo VX2, VX5, VX6 |

### 2.5 Dự đoán trở ngại

| Trở ngại | Cách xử lý |
|---|---|
| Một món rao nhiều kênh | Đếm riêng tin và món, chỉ ghép khi chủ đồ xác nhận. |
| Quản trị viên ngại lộ dữ liệu | Xin số tổng hợp và quy tắc đếm. |
| Hiểu khác nhau về giữ, cọc, chốt | Hỏi lúc ngừng nhận người mua khác rồi đọc lại để xác nhận. |
| Người duyệt khó diễn tả dấu hiệu | So sánh hai bài ẩn danh, hỏi điểm phân biệt. |
| Ngại kể chuyện mất cọc, lỡ hẹn | Cho bỏ câu, tách trải nghiệm khỏi chuyện nghe kể. |
| Mẫu cùng lớp hoặc chỉ một tuần | Mở rộng kênh và khóa, tách từng đợt trước khi so mùa. |

## Bài 3 – Phỏng vấn bên liên quan

### 3.1 Kế hoạch và bộ câu hỏi

Bộ A dùng để hỏi lại P01. Các câu 2–9 có cấu trúc, câu 10 dành cho thảo luận tự do.

| Buổi | Mục đích và thông tin cần lấy | Dự kiến | Hỏi / ghi / quan sát |
|---|---|---|---|
| A | Dựng lại lần bán sách, tách sự kiện, lý do và đề xuất. Xác minh PV-11. | Trực tuyến, 20 phút | N09-A / N09-B / N09-C |
| B | Tìm hiểu quy trình xét bài, thẩm quyền, tiêu chí ngầm và nguồn số liệu. | Trực tuyến, 25 phút ngoài giờ bận | N09-B / N09-C / N09-A |
| C | Đối chiếu hành vi tìm, chốt, hủy, nhận, đánh giá và cách hiểu các mốc. | Trực tiếp hoặc trực tuyến, 20 phút | N09-C / N09-A / N09-B |

#### A · P01, sinh viên từng mua bán

| Mã | Câu hỏi | Dạng hoặc lựa chọn |
|---|---|---|
| A1 | Bạn nhớ gì về những cuốn sách đã bán qua nhóm? | Phá băng |
| A2 | Từ khi đăng đến lúc có người mua, những gì đã xảy ra? Bạn đặt giá dựa vào đâu? | Mở |
| A3 | Người mua liên hệ lần đầu bằng cách nào? | Đóng, chọn một · Bình luận / tin nhắn / người quen / khác / không nhớ |
| A4 | Khi đổi kênh, bạn muốn ai xem thông tin liên hệ, từ lúc nào và do ai quyết định? | Mở · VX4 |
| A5 | Dấu hiệu nào cho biết hai bên đã chốt? Tại sao mốc đó có ý nghĩa với bạn? | Mở |
| A6 | Hai bên đã trả tiền và giao sách thế nào? Bạn muốn chợ ghi nhận việc gì, nếu có? | Mở · VX1 |
| A7 | Bạn từng trực tiếp tham gia một lần đề nghị hủy chưa? | Đóng, chọn một · Đã từng / chưa / không nhớ / bỏ qua |
| A8 | Nếu có, sau đó diễn ra chuyện gì? Khi bên kia im lặng, bạn dựa vào đâu để biết có thể tìm người khác? | Mở · VX3 |
| A9 | Bạn dựa vào đâu để nhận xét đồ đã dùng? Bạn từng để lại nhận xét ở đâu, nếu có? | Mở |
| A10 | Bạn muốn giữ hay đổi điều gì khi tìm đồ, liên hệ, duyệt tin và chọn người mua? | Tự do |
| A11 | Lần trước bạn xác nhận nội dung gì? Mình cần sửa gì trong tóm tắt và có thể gửi lại bạn không? | Xác nhận |

#### B · Người vận hành kênh mua bán hiện tại

| Mã | Câu hỏi | Dạng hoặc lựa chọn |
|---|---|---|
| B1 | Bạn thường phụ trách việc gì trong nhóm mua bán? | Phá băng |
| B2 | Một bài gần đây đã qua những bước nào từ lúc gửi đến khi công khai? | Mở |
| B3 | Nhóm thường kiểm tra bài lúc nào? | Đóng, chọn một · Trước đăng / sau đăng / cả hai / không kiểm tra / tùy loại / khác / chưa rõ |
| B4 | Nếu từng giữ hoặc từ chối bài, bạn dựa vào đâu? Tại sao căn cứ ấy quan trọng? | Mở · VX2 |
| B5 | Khi xét tên, mô tả và ảnh, dấu hiệu nào theo quy tắc cố định, dấu hiệu nào cần đọc ngữ cảnh? | Mở · VX2 |
| B6 | Bạn có quyền xử lý phản ánh đến đâu? Với tiền cọc, làm sao phân biệt phản ánh và vụ đã xác minh? | Mở · VX6 |
| B7 | Nhóm xem lại được dữ liệu tổng hợp nào? | Đóng, chọn nhiều · Lượt đăng / giờ gửi và duyệt / phản ánh / kết quả giao dịch / khác / không có / chưa rõ |
| B8 | Nếu đề nghị hủy không được trả lời, ai theo dõi và dựa vào đâu để can thiệp? | Mở · VX3 |
| B9 | Nguồn nào giúp so số bài và thời gian xử lý lúc thường, cuối kỳ và nhập học? Phần nào phải ước lượng? | Mở |
| B10 | Nếu được đổi một việc trong cách vận hành nhóm, bạn muốn đổi gì? | Tự do |
| B11 | Tóm tắt vừa rồi cần chỉnh gì? Mình có thể gửi lại và hỏi thêm số liệu tổng hợp không? | Xác nhận |

#### C · Sinh viên mua độc lập với P01

| Mã | Câu hỏi | Dạng hoặc lựa chọn |
|---|---|---|
| C1 | Món đồ cũ gần nhất bạn muốn tìm là gì? | Phá băng |
| C2 | Lần ấy bạn bắt đầu tìm ở đâu? | Đóng, chọn một · Nhóm Facebook / nhóm Zalo / sàn mua bán / người quen / trực tiếp / khác / không nhớ |
| C3 | Bạn thu hẹp lựa chọn thế nào? Với giáo trình, làm sao nhận ra đúng bản? | Mở |
| C4 | Điều gì khiến bạn liên hệ hoặc bỏ qua một tin? Tại sao điều đó quan trọng? | Mở |
| C5 | Nếu đổi kênh liên lạc, bạn muốn ai xem được thông tin nào và từ bước nào? | Mở · VX4 |
| C6 | Lần gần nhất, khi nào bạn biết mình được mua? | Đóng, chọn một · Khi hỏi / thống nhất giá / người bán báo giữ / hệ thống xác nhận / khi nhận / chưa biết / khác / không nhớ |
| C7 | Hai bên đã hẹn, trả tiền và nhận đồ thế nào, nếu có? Bạn muốn chợ ghi nhận mốc nào? | Mở · VX1 |
| C8 | Nếu từng đề nghị hủy mà chưa có phản hồi, bạn đã làm gì? Nếu chưa gặp, bạn hình dung ai có thể hỗ trợ? | Mở · VX3 |
| C9 | Sau khi nhận đồ, bạn đã kiểm tra hoặc nhận xét những gì, nếu có? | Mở |
| C10 | Bước nào tốn công nhất? Điều gì sẽ giúp bạn yên tâm hơn lần tới? | Tự do |
| C11 | Tóm tắt còn thiếu gì? Bạn có muốn xem biên bản và cho phép hỏi thêm không? | Xác nhận |

#### D · Câu hỏi bổ sung theo đầu mối

| Mã | Bên cần hỏi | Câu hỏi |
|---|---|---|
| D1 · VX5 | SH-10, SH-14 | Ai được tham gia? Trường cho xác minh tư cách bằng cách nào và với thông tin gì? |
| D2 · VX6 | SH-12 | Văn bản nào áp dụng cho việc đăng tin và thỏa thuận? Ai xác định trách nhiệm chủ quản và thủ tục? |
| D3 · VX6 | SH-05, SH-10 | Ai nhận khiếu nại? Khi nào người duyệt phải chuyển việc và chuyển đến đâu? |
| D4 · VX1 | SH-11 | Nhận một chiếc bàn ở KTX thì hẹn ở đâu? Giờ, lối đi và nội quy ảnh hưởng thế nào? |
| D5 · VX5 | SH-07 | Lần dọn phòng gần nhất, bạn xử lý từng món dư thế nào? Sau tốt nghiệp, bạn định tìm người nhận ra sao? |
| D6 | SH-08 | Khi mới nhập học, bạn so giá và chọn đúng sách, đồ trọ hay phương tiện bằng cách nào? |
| D7 | SH-09 | Nếu từng tổ chức tặng, đổi đồ, các bạn kết nối hai bên thế nào? Món nào khó nhận và vì sao? |

### 3.2 Role-play

Ba vòng trong 45 phút, mỗi vòng hỏi 12 phút và phản hồi 3 phút. Luân phiên theo 3.1, giao thẻ riêng cho giảng viên hoặc nhóm khác đóng vai.

| Thẻ | Vị trí | Lợi ích | Tình huống giả định chỉ tiết lộ khi được hỏi |
|---|---|---|---|
| A | Sinh viên bán | Chủ động thương lượng | Hỏi mốc chốt để phân biệt người hỏi đầu tiên với người đã thống nhất giá. |
| B | Quản trị nhóm | Có căn cứ xét bài | Hỏi ngoại lệ để biết một từ trong tên sách cần đọc theo ngữ cảnh. |
| C | Sinh viên mua | Biết khi nào giao nhận xong | Hỏi từng bước để phân biệt thông báo chuyển tiền với nhận đồ. |

**Checklist quan sát từng vòng**

- [ ] Giới thiệu mục đích, thời lượng và phá băng.
- [ ] Bắt đầu bằng câu dễ, hỏi sâu sau.
- [ ] Tránh dẫn dắt, áp đặt quan điểm.
- [ ] Hỏi “tại sao” không quy kết.
- [ ] Hỏi tiếp khi có thông tin bất ngờ.
- [ ] Lắng nghe, tóm tắt để xác nhận.
- [ ] Ghi cả thái độ và phản ứng.
- [ ] Nêu bước tiếp theo, xin phép gặp lại.

[CHƯA CÓ DỮ LIỆU – ghi câu hỏi hoặc hành vi minh họa cho từng tiêu chí ở mỗi vòng]

[CHƯA CÓ DỮ LIỆU – ghi 3 điểm tốt và 3 điểm cần sửa sau mỗi vòng A, B, C]

### 3.3 Phỏng vấn thật

Ngoài P01, cần gặp người vận hành B và người mua C để đủ 3 người thuộc 2 vai trò.

1. Giải thích mục đích, thời lượng, ẩn danh và quyền bỏ câu. Xin phép ghi chép, xin riêng khi ghi âm hoặc có người quan sát.
2. Tách trải nghiệm, dự định và đề xuất. Đọc lại ý chính và xin phép liên hệ.
3. Gửi biên bản có mã phiên bản trong 24 giờ. Lưu bản gửi, thời điểm, phản hồi và bản sửa. Im lặng chưa phải xác nhận.

### 3.4 Biên bản phỏng vấn và bảng yêu cầu phát hiện

#### Biên bản A · P01

| Trường | Nội dung |
|---|---|
| Người tham gia | P01, sinh viên từng mua bán sách cũ và vật dụng sinh hoạt. |
| Người phỏng vấn | N09-A, nguồn S01 bản 1.2 ngày 13/10/2026. |
| Thời gian và địa điểm | Ngày 12/10/2026, trực tuyến 20 phút, chưa rõ nền tảng và giờ cụ thể. |
| Mục đích | Tìm hiểu động cơ, cách tìm tin, thỏa thuận, thanh toán, giao nhận, hủy, đánh giá và duyệt tin. |
| Tìm và liên hệ | PV-01 bán đồ dư, mua vì giá thấp hơn. PV-02 khó lọc bài Facebook. PV-03 gặp tin có tên, giá, đôi khi có ảnh, thường hỏi thêm tình trạng hoặc thương lượng. PV-04 thấy nhắn tin, bình luận thuận tiện. |
| Thỏa thuận | PV-05 thống nhất giá, người bán có thể chọn theo giá hoặc thứ tự liên hệ. PV-06 tính thanh toán xong khi người bán nhận tiền. PV-07 nêu cách đồng thuận hủy qua tin nhắn. |
| Đánh giá và duyệt tin | PV-08 nhận xét độ cũ và khả năng sử dụng. PV-09 chưa gặp tin đáng ngờ, dự định báo quản trị nếu gặp. PV-10 muốn giữ nhắn tin, thương lượng và duyệt trước khi đăng. |
| Thái độ | Khó tìm, dễ liên hệ. Chưa ghi nhận giọng nói, cử chỉ. |
| Cần hỏi lại | Ý nghĩa “địa chỉ” ở PV-03, trải nghiệm tranh mua, giao đồ, hủy, đăng nhận xét và nội dung đã xác nhận. |
| Điểm khác biệt | Chưa có người thứ hai. PV-05 cho người bán chọn, QD-04 ưu tiên người chốt trước. |
| Xác nhận | Theo PV-11, P01 đã xác nhận tóm tắt. Chưa rõ ngày, phiên bản, nội dung sửa, việc gửi trong 24 giờ và xác nhận bản này. |
| Đồng ý sử dụng | P01 đồng ý dùng nội dung ẩn danh (13/10/2026), chưa có chứng từ. |
| Bổ sung ngày 13/10/2026 | PV-BS-01 ghi nhận P01 chờ lâu rồi bán được sách trên nhóm Facebook với giá hợp lý. Chưa rõ ngày, giá cụ thể, thời gian chờ, nguyên nhân và cách giao. PV-BS-01 và QD-01 đến QD-05 nằm ngoài 11 câu đã đối chiếu. |

[CHƯA CÓ DỮ LIỆU – phỏng vấn người vận hành, lập biên bản B và lưu xác nhận]

[CHƯA CÓ DỮ LIỆU – phỏng vấn người mua khác, lập biên bản C và lưu xác nhận]

#### Yêu cầu rút ra từ cuộc phỏng vấn

| Mã | Phát biểu yêu cầu sơ bộ | Loại | Nguồn |
|---|---|---|---|
| REQ-01 | Rút ngắn thời gian bán xong đồ dư. | Business – phi chức năng | PV-01, PV-BS-01 (suy luận) |
| REQ-02 | Giảm thời gian tìm đúng món. | Business – phi chức năng | PV-02 (suy luận) |
| REQ-03 | Sinh viên có thể rao bán sách và đồ sinh hoạt dư. | Stakeholder – chức năng | PV-01, PV-BS-01 |
| REQ-04 | Người mua tìm được tin về món cần mua. | Stakeholder – chức năng | PV-02 |
| REQ-05 | Người mua lọc tin theo tiêu chí riêng. | Stakeholder – chức năng | PV-02 |
| REQ-06 | Người mua nhận ra tên món đồ từ tin rao. | Stakeholder – chức năng | PV-03 |
| REQ-07 | Người mua biết giá rao để cân nhắc ngân sách. | Stakeholder – chức năng | PV-01, PV-03 (suy luận) |
| REQ-08 | Người bán có thể cho người mua xem ảnh món đồ nếu có. | Stakeholder – chức năng | PV-03 |
| REQ-09 | Người mua biết tình trạng món đồ trước khi quyết định. | Stakeholder – chức năng | PV-03 |
| REQ-10 | Hai bên có thể nhắn tin về món đồ. | Stakeholder – chức năng | PV-04, PV-10 |
| REQ-11 | Hai bên có thể thương lượng giá trước khi chốt. | Stakeholder – chức năng | PV-03, PV-05, PV-10 |
| REQ-12 | Khi nhiều người hỏi, người bán có thể chọn theo giá hoặc thứ tự liên hệ. | Stakeholder – chức năng | PV-05 |
| REQ-13 | Hai bên nhận biết khi nào đã chốt mua. | Stakeholder – chức năng | PV-05 (suy luận) |
| REQ-14 | Người bán cần biết tiền đã vào tài khoản để xác định thanh toán xong. | Stakeholder – chức năng | PV-06 |
| REQ-15 | Mỗi bên có thể nhắn tin đề nghị hủy. | Stakeholder – chức năng | PV-07 |
| REQ-16 | Giao dịch chỉ được coi là đã hủy khi hai bên đồng ý. | Stakeholder – chức năng | PV-07 |
| REQ-17 | Người mua đánh giá độ cũ và khả năng sử dụng của món đồ. | Stakeholder – chức năng | PV-08 |
| REQ-18 | Người mua có thể chia sẻ nhận xét qua bình luận. | Stakeholder – chức năng | PV-08 |
| REQ-19 | Người xem có thể báo tin đáng ngờ cho người quản lý. | Stakeholder – chức năng | PV-09 (dự định) |
| REQ-20 | Người xem muốn tin được duyệt trước khi công khai. | Stakeholder – chức năng | PV-10 |

#### Phương án do P01 đề xuất sau phỏng vấn

| Mã | Phương án cần thảo luận | Loại | Nguồn |
|---|---|---|---|
| REQ-21 | Hai bên tự thu xếp thanh toán và giao nhận. | Stakeholder – chức năng | QD-01 |
| REQ-22 | Chợ chuyển tin có từ ngữ, ảnh đáng ngờ hoặc khó kiểm tra tự động cho người duyệt trước khi đăng. | Solution – chức năng | QD-02 |
| REQ-23 | Khi chờ trả lời đề nghị hủy, chợ tạm ngừng cho người bán xác nhận đã bọc hàng. | Solution – chức năng | QD-03 và bổ sung |
| REQ-24 | Chợ khóa tin ngay khi có người chốt thành công đầu tiên để giữ quyền mua cho người đó. | Solution – chức năng | QD-04 |
| REQ-25 | Sau khi giao đồ, chỉ người mua được nhận xét món đó tối đa một lần mỗi giao dịch. | Solution – chức năng | QD-05 |

## Bài 4 – Bảng câu hỏi, thu thập dữ liệu và card sort

### 4.1 Bảng câu hỏi cho Google Forms

**Lời mời.** Dù chưa giao dịch, bạn vẫn có thể góp ý để sinh viên tìm và trao đổi đồ cũ thuận tiện hơn. Bạn tự nguyện tham gia và có thể dừng bất cứ lúc nào. Xin bỏ qua tên người, nhóm riêng và tài khoản. Câu trả lời ẩn danh chỉ dùng cho bài thực hành.

Các câu về trải nghiệm tính từ đầu học kỳ này đến lúc trả lời. Q5, Q6 và Q11–Q13 tính mua hoặc bán xong khi sinh viên trong trường đã giao nhận món mua bán, dù chưa trả đủ tiền. Q17 tính cả tặng và đổi.

| Số | Câu hỏi | Dạng | Phương án hoặc thang |
|---|---|---|---|
| Q1 | Bạn thuộc nhóm nào tại trường? | Chọn một | Năm 1 / năm 2 / năm 3 / năm 4 trở lên / hệ khác / sinh viên trường không muốn nêu năm / không phải sinh viên trường |
| Q2 | Bạn từng làm gì với đồ cũ trong trường? | Chọn nhiều | Tìm mua / hỏi mua / đăng bán / liên hệ người muốn mua / tặng / nhận tặng / đổi / khác / chưa tham gia / không nhớ |
| Q3 | Lần gần nhất, bạn bắt đầu tìm hoặc rao ở đâu? | Chọn một | Nhóm Facebook / nhóm Zalo / Marketplace / Chợ Tốt / người quen / trực tiếp / khác / chưa thực hiện / không nhớ |
| Q4 | Lần tìm gần nhất, điều gì khó nhất? | Chọn một | Lọc tin / tình trạng chưa rõ / giá chưa rõ / phiên bản chưa rõ / khó đánh giá người bán / nơi nhận / đồ đã có người nhận / liên hệ / khác / không gặp khó khăn / chưa tìm / không nhớ |
| Q5 | Học kỳ này bạn đã mua xong bao nhiêu món đồ cũ trong trường? | Chọn một | 0 / 1 / 2–3 / từ 4 trở lên / không nhớ |
| Q6 | Học kỳ này bạn đã bán xong món đồ cũ nào trong trường chưa? | Chọn một | Có / chưa / không nhớ |
| Q7 | Biết trước tình trạng món đồ khi xem tin quan trọng thế nào với bạn? | Thang 1–5 | 1 không quan trọng / 2 ít quan trọng / 3 trung bình / 4 quan trọng / 5 rất quan trọng / chưa đánh giá được |
| Q8 | Lọc theo khoảng giá quan trọng thế nào với bạn? | Thang 1–5 | Như Q7 |
| Q9 | Duyệt tin trước khi công khai quan trọng thế nào với bạn? | Thang 1–5 | Như Q7 |
| Q10 | Khi nhiều người muốn mua một món, bạn muốn xác định người mua thế nào? | Chọn một | Người bán tự chọn / liên hệ đầu tiên / xác nhận mua đầu tiên theo điều kiện đã nêu / giá cao nhất / khác / tùy trường hợp / chưa rõ |
| Q11 | Từ đầu học kỳ này, bạn đã nhận ít nhất một món đồ cũ do mình mua trong trường chưa? | Chọn một | Có / chưa / không nhớ |
| Q12 | Lần mua xong gần nhất, bạn trả đủ tiền lúc nào? | Chọn một | Trước khi nhận / lúc nhận / sau khi nhận / chưa trả đủ / khác / chưa mua xong / không nhớ |
| Q13 | Học kỳ này bạn đã bán và giao xong bao nhiêu món đồ cũ trong trường? | Chọn một | 0 / 1 / 2–3 / từ 4 trở lên / không nhớ |
| Q14 | Bạn muốn thương lượng chủ yếu qua kênh nào? | Chọn một | Nhắn trong chợ / bình luận / ứng dụng nhắn tin ngoài / gọi điện / gặp trực tiếp / khác / không ưu tiên / chưa rõ |
| Q15 | Lần đề nghị hủy gần nhất có kết quả gì? | Chọn một | Hai bên đồng ý / bên kia từ chối / đang chờ / đã dừng khi chưa thống nhất / khác / chưa gặp / không nhớ |
| Q16 | Món gần nhất bạn tìm hoặc rao thuộc loại nào? | Chọn một | Giáo trình hoặc sách / đồ điện tử / đồ trọ khác / xe đạp / quần áo / nhiều loại cùng lúc / khác / chưa tìm hoặc rao / không nhớ |
| Q17 | Lần gần nhất, bạn giao hoặc nhận đồ cũ ở đâu? | Chọn một | Trong trường ngoài KTX / KTX / nhà hoặc phòng trọ ngoài KTX / nơi công cộng khác / qua người giao hộ / khác / chưa giao nhận / không nhớ |
| Q18 | Lần tìm mua gần nhất, việc đặt cọc diễn ra thế nào? | Chọn một | Chưa liên hệ / đã liên hệ nhưng chưa đề cập / có đề nghị nhưng chưa đặt / đã đặt / khác / chưa tìm mua / không nhớ / bỏ qua |
| Q19 | Bạn đã xử lý thế nào với món gần nhất còn dùng được nhưng không cần nữa? | Chọn một | Bán / đổi / tặng / vẫn giữ / vứt / khác / không có món như vậy / không nhớ |
| Q20 | Điều gì khiến bạn ngần ngại khi mua bán đồ cũ trong trường, nếu có? | Mở ngắn | Tùy chọn, tối đa hai câu |
| Q21 | Lần mua bán tới, bạn muốn thay đổi điều gì, nếu có? | Mở ngắn | Tùy chọn, tối đa hai câu |

**Hai cặp kiểm tra nhất quán**

| Cặp | Đánh dấu khi |
|---|---|
| A · Q5 và Q11 | Mua 0 món nhưng đã nhận đồ mua, hoặc mua từ 1 món nhưng chưa nhận. |
| B · Q6 và Q13 | Đã bán xong nhưng số món bằng 0, hoặc chưa bán xong nhưng số món dương. |

**Checklist trước phát hành**

- [ ] Mời nhiều khoa, nhiều khóa, cả người chưa mua bán. Nêu mục đích, xin đồng ý và tắt thu thông tin định danh.
- [ ] Rà tính trung lập, rõ nghĩa, độ bao phủ và phương án “khác”. Dùng cùng ngày đầu kỳ đã xác minh cho hai câu mỗi cặp.
- [ ] Dừng nếu Q1 ngoài đối tượng. Ở Q2, “chưa tham gia” và “không nhớ” loại trừ các đáp án khác.
- [ ] Tách “chưa đánh giá được” khỏi thang Q7–Q9. Q16 theo công dụng chính, xếp thiết bị điện vào đồ điện tử.
- [ ] Thử với 3 người gồm người mua, người bán và người chưa giao dịch. Kiểm tra cách hiểu “mua xong”, “đặt cọc”, học kỳ và nhánh chưa tham gia.
- [ ] Nhờ nhóm khác rà toàn phiếu, ghi góp ý, chỉnh sửa và thử lại.

[CHƯA CÓ DỮ LIỆU – ghi kết quả chạy thử Q1–Q21, góp ý của nhóm khác và các chỉnh sửa trước phát hành]

### 4.2 Thu thập

Phát phiếu qua nhóm mua bán và kênh lớp hoặc khoa khác. So Q1, Q2 theo kênh, bổ sung kênh sinh hoạt chung nếu mẫu lệch về người đã giao dịch.

Tính phiếu đã gửi, có đồng ý, đúng đối tượng và đủ Q1–Q19, kể cả đáp án không áp dụng. Loại phiếu thử và bản trùng có bằng chứng. Giữ đáp án gốc và cờ A/B để rà từng cặp. Không gắn cờ cho đáp án “không nhớ” hay tự động loại cả phiếu vì một cặp mâu thuẫn.

[CHƯA CÓ DỮ LIỆU – ghi thời điểm mở, đóng, kênh phát, số nhận, số loại và lý do, số từ chối hoặc bỏ dở nếu biết, kiểm đủ ít nhất 20 phiếu hợp lệ]

[CHƯA CÓ DỮ LIỆU – lưu mỗi phiếu một dòng với mã ngẫu nhiên, kênh, đợt, Q1–Q21 đã ẩn danh, cờ A/B và kết quả rà]

### 4.3 Thu thập dữ liệu sử dụng

Xin phép SH-03 quan sát kênh hiện tại khoảng 60 phút để thống nhất cách đếm. Ghi tin mới trong 7 ngày liên tiếp theo giờ địa phương, dùng mã tin và mã món ẩn danh. Ghi loại đồ, hình thức chuyển, thời điểm, kết quả, bài đăng lại, tin nhiều món, khoảng thiếu quan sát và dữ liệu tự báo. Không sao chép hội thoại hay chứng từ cá nhân.

Theo dõi mỗi món 14 ngày từ khi đăng. Trong tuần thực hành chỉ tính đủ kỳ nếu được xem tin cũ có đủ mốc, còn lại ghi đang theo dõi. Với tỷ lệ, báo tử số, mẫu số và số trường hợp thiếu. Mẫu số bằng 0 thì ghi “không xác định”.

| Chỉ số | Nguồn dự kiến | Lấy mẫu và cách tính | Hạn chế |
|---|---|---|---|
| SL-01 · Tin mới/ngày | SH-03, S02 nếu được phép | Đếm mỗi bài mới công khai một lần trong 7 ngày, tách bài rao lại. | Có thể sót bài xóa, chưa duyệt. |
| SL-02 · Giờ cao điểm | Mốc công khai SL-01 | Gom tin theo giờ từng ngày, tìm khung nhiều bài nhất. | Phụ thuộc ca duyệt. |
| SL-03 · Mùa và loại đồ | SH-03, lịch học và trả phòng | So tin/ngày theo loại giữa các tuần tương đương lúc nhập học, giữa kỳ, cuối kỳ, ra trường. Tách tin nhiều loại. | Thiếu kỳ hoặc đổi quy mô nhóm làm lệch so sánh. |
| SL-04 · Phản hồi | SH-01, mốc công khai hoặc tự báo | Trung vị số phút từ câu hỏi mua đầu tiên đến trả lời đầu tiên. Tách tin chưa ai hỏi và chưa trả lời. | Có thể đã trả lời riêng. |
| SL-05 · Tỷ lệ bán được | SH-01, tin bán SL-01 | Chia số món bán đã giao trong 14 ngày cho số món rao bán rõ kết quả cùng hạn. Tính riêng tỷ lệ tin “đã bán” trên tin bán đủ hạn. | Một tin có thể rao nhiều món hoặc chưa cập nhật. |
| SL-06 · Thời gian bán | Chủ đồ ở SL-05 | Trung vị số ngày từ đăng lần đầu đến giao với món bán xong trong hạn. Báo cùng SL-05. | Bỏ món chưa bán làm thời gian chờ có vẻ ngắn. |
| SL-07 · Thời gian tìm | SH-02, SH-08 | Ghi tiêu chí trước, lấy trung vị số phút đến tin đầu tiên được xác nhận phù hợp. Tách lượt bỏ dở, tìm không được. | Tùy món và phiên bản. |
| SL-08 · Đồ dư | Nhật ký dọn phòng SH-07 | Ghi cả đồ chưa rao. Đến hạn trả phòng, phân theo bán, đổi, tặng, giữ, vứt, khác. Chia riêng số chuyển được và số vứt cho tổng món rõ kết quả. | Tự báo, chưa tách được tác động của chợ. |
| SL-09 · Báo cáo nghi lừa đảo | SH-03, sổ phản ánh | Gộp vụ trùng, đếm theo tháng nhận báo cáo, đánh dấu vụ cọc. Chia số vụ đã xác minh có thiệt hại trong hạn cho tổng tin cùng đợt. | Có thể báo muộn hoặc không báo. Ghi căn cứ xác minh. |
| SL-10 · Chờ duyệt | SH-03, thống kê ẩn danh | Với bài gửi trong tuần, tính trung vị số phút đến quyết định đầu tiên, đếm bài còn chờ. | Chỉ đo nếu kênh có duyệt và đủ hai mốc. |
| SL-11 · Tỷ lệ hủy | SH-01, SH-02 | Số thỏa thuận đã hủy chia số lượt chốt rõ kết quả trong hạn. Tách đề nghị còn chờ. | Hai bên có thể hiểu khác về chốt. |
| SL-12 · Vắng hẹn | SH-01, SH-02 | Số hẹn có bên vắng chia số hẹn đến hạn, rõ kết quả và chưa hủy trước giờ. | Tách đổi lịch và lời kể bất đồng. |
| SL-13 · Phí giao nhận | SH-01, SH-02, SH-07 | Ghi phí chở mỗi món và bên trả. Tính trung vị theo đồ nhỏ, cồng kềnh, tách tự chở. | Khó chia phí chuyến nhiều món. |

[CHƯA CÓ DỮ LIỆU – thu số đo SL-01 đến SL-13, ghi nguồn, kỳ quan sát và phần thiếu]

### 4.4 Trang phân tích kết quả

**Phát hiện sơ bộ từ P01 và tài liệu**

| Nguồn | Phát hiện | Kiểm tra tiếp |
|---|---|---|
| PV-02, PV-04, PV-BS-01, S04 | P01 khó lọc tin nhưng liên hệ thuận tiện. Cần đo riêng thời gian tìm, chờ trả lời và bán xong. | Q4, Q14, SL-04, SL-06, SL-07 |
| PV-03, PV-08, S03 | P01 hỏi tình trạng trước khi mua và dùng tiêu chí này khi nhận xét. Cần phân biệt mô tả của chủ đồ với đánh giá của người nhận. | Q7, Q16, C3 |
| PV-05, QD-04 | Quyền chọn của người bán có thể xung đột với ưu tiên cho người chốt đầu tiên (LOG-01). | A5, C6, Q10 |
| PV-06, PV-09, QD-01, S03 | Nhận tiền chưa chứng minh đã giao đồ. Cần tách đặt cọc, thanh toán đủ và giao nhận. | Q12, Q17, Q18, SL-09 |
| S06, S07, PV-01 | Chỉ đếm tin bán sẽ bỏ sót đồ tặng, đồ đổi và món chưa từng đăng khi dọn phòng. | Q2, Q19, SL-03, SL-08 |

**Yêu cầu mới hoặc điều chỉnh cần kiểm chứng**

| Mã | Phát biểu sơ bộ | Loại | Nguồn | Kiểm tra tiếp |
|---|---|---|---|---|
| REQ-26 | Giảm tỷ lệ đồ còn dùng được bị vứt khi trả phòng. | Business – phi chức năng | S07, S12 | SL-08, Q19 |
| REQ-27 | Giảm số vụ lừa đảo gây thiệt hại cho người mua trên cùng lượng tin. | Business – phi chức năng | S03, S12 | B6, SL-09 |
| REQ-28 | Người tìm lọc tin theo khu vực, loại đồ hoặc khoảng giá. | Solution – chức năng | PV-02, S04 (REQ-05) | Q4, Q8, SL-07 |
| REQ-29 | Hai bên phân biệt mốc người bán nhận tiền và người mua nhận đồ. | Stakeholder – chức năng | PV-06, QD-01, S03 (REQ-14) | A6, C7, Q12, Q17 |
| REQ-30 | Chủ đồ nêu rõ muốn bán, đổi hay tặng miễn phí. | Solution – chức năng | S06, S07 | Q2, Q19, D7 |
| REQ-31 | Người nhận biết hạn lấy đồ khi chủ đồ sắp trả phòng. | Stakeholder – chức năng | S07, S12 | D5, SL-08 |
| REQ-32 | Hai bên trao đổi về món đồ mà không phải công khai thông tin liên hệ cá nhân. | Solution – phi chức năng | PV-04, PV-10, S10 Điều 3 (REQ-10) | A4, C5, Q14 |

[CHƯA CÓ DỮ LIỆU – tổng hợp phiếu theo kênh, đáp án, điểm Q7–Q9, cờ A/B và chủ đề Q20–Q21, rút ra phát hiện và yêu cầu từ khảo sát]

[CHƯA CÓ DỮ LIỆU – ghi riêng khác biệt giữa khảo sát và phỏng vấn khi so Q4 với PV-02, Q7 với PV-03, Q9 và Q14 với PV-10, Q10 với PV-05 và QD-04, Q15 với PV-07]

### 4.5 Card sort

| Thẻ | Thẻ | Thẻ | Thẻ | Thẻ | Thẻ |
|---|---|---|---|---|---|
| 01 Người bán | 02 Người mua | 03 Người kiểm duyệt | 04 Tin đăng | 05 Danh mục | 06 Tình trạng món đồ |
| 07 Giá tham khảo | 08 Báo cáo vi phạm | 09 Thương lượng | 10 Chốt mua | 11 Giữ đồ | 12 Đặt cọc |
| 13 Đề nghị hủy | 14 Điểm hẹn | 15 Giao nhận | 16 Tặng miễn phí | 17 Trao đổi đồ | 18 Đánh giá món đồ |

Dự kiến 30 phút với ít nhất 3 người dùng thật, gồm cả người mua và người bán. Mỗi người xếp độc lập. Chỉ đưa tên khái niệm đã xáo trộn, dùng mã ở 1.5 khi ghi chép.

1. Xin đồng ý, cấp mã ẩn danh, giải thích không có đáp án đúng và để riêng thẻ chưa hiểu.
2. Lượt 1, người tham gia tự chia thẻ, đặt tên nhóm và giải thích vì sao các thẻ đi cùng nhau. Ghi tên nhóm, mã thẻ, lý do và thẻ khó xếp.
3. Xáo lại thẻ. Lượt 2, yêu cầu dùng tiêu chí khác, hỏi lý do đổi nhóm và ghi thẻ muốn thêm hoặc đổi tên.
4. Đọc lại thuộc tính ngầm để từng người xác nhận. So sánh hai lượt, chú ý cách hiểu “giữ đồ”, “đặt cọc”, “chốt mua” và “trao đổi”.

[CHƯA CÓ DỮ LIỆU – ghi tiêu chí, tên nhóm, mã thẻ, lý do và thuộc tính ngầm của từng người qua hai lượt]

[CHƯA CÓ DỮ LIỆU – cập nhật 1.5, lưu định nghĩa cũ và mới, mã người, lượt xếp và lý do sửa]

## Sổ ghi nhận chuyển tiếp

| Mã | Loại | Nội dung | Yêu cầu hoặc bên liên quan | Nơi phát hiện |
|---|---|---|---|---|
| LOG-01 | Mâu thuẫn | Khi nào quyền chọn theo giá hoặc thứ tự liên hệ nhường cho người chốt trước? | REQ-12, REQ-13, REQ-24, SH-01, SH-02 | PV-05, QD-04 |
| LOG-02 | Rủi ro | Chờ hủy kéo dài nếu một bên im lặng. Ai cho phép tìm người khác? | REQ-15, REQ-16, REQ-23, SH-16 | PV-07, QD-03, VX3 |
| LOG-03 | Phương án | Giao trực tiếp có cần mốc bọc hàng hay dùng mốc hẹn và giao? | REQ-21, REQ-23, SH-01 | QD-01, QD-03, VX1 |
| LOG-04 | Mâu thuẫn tiềm ẩn | Duyệt trước có thể làm lỡ hạn tìm người nhận khi trả phòng. | REQ-20, REQ-22, REQ-31, SH-04, SH-07 | PV-10, QD-02, S07, VX2 |
| LOG-05 | Phương án | Tự giao hay nhờ chợ hỗ trợ? Ai chịu trách nhiệm nếu hàng không đến? | REQ-21, REQ-29, SH-05 | QD-01, PV-06, VX1 |
| LOG-06 | Phương án | Nhắn qua chợ hay kênh khác? Ai xem liên hệ từ lúc nào? | REQ-10, REQ-32, SH-12 | PV-04, PV-10, S10, VX4 |
| LOG-07 | Mâu thuẫn tiềm ẩn | Người vừa tốt nghiệp có thể mất quyền rao khi vẫn còn đồ dư. | SH-07, SH-10, SH-14 | S12, VX5 |
| LOG-08 | Rủi ro | Chưa rõ chủ quản và nơi nhận khiếu nại vượt quyền duyệt tin. | SH-05, SH-10, SH-12, SH-16 | S09, S11, VX6 |
| LOG-09 | Mâu thuẫn tiềm ẩn | Người bán muốn cọc, người mua lo mất cọc hoặc muốn thử trước. | REQ-14, REQ-27, SH-01, SH-02 | S03, 2.2, VX1 |
| LOG-10 | Mâu thuẫn tiềm ẩn | Giao đồ lớn tận phòng có thể vướng nội quy khách và lối đi. | SH-07, SH-11, SH-13 | S07, S08, VX1 |
| LOG-11 | Câu hỏi mở | Nhận xét món hay người bán? Ai được sửa, xóa, xem lại? | REQ-17, REQ-18, REQ-25 | PV-08, QD-05 |
| LOG-12 | Rủi ro | So giá sách dễ nhầm phiên bản hoặc lẫn giá rao với giá bán. | REQ-07, REQ-09, SH-08 | S12, 1.3 |
| LOG-13 | Phương án | Khi dọn phòng và nhập học lệch nhau, giao ngay, tặng hay gửi tạm? Ai giữ đồ? | REQ-26, REQ-30, REQ-31, SH-09 | S06, S07 |
| LOG-14 | Phương án | Chuẩn hóa mẫu rao và cập nhật tin trong nhóm hiện tại hay lập chợ riêng? | REQ-01, REQ-02, SH-03, SH-05, SH-06 | S02, PV-02, PV-04, 1.3 |
