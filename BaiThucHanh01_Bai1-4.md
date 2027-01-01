# Bài thực hành 01 – Hiểu miền & Khám phá yêu cầu
## Chợ đồ cũ sinh viên trong trường · Bài 1–4

P01 chờ khá lâu mới bán được vài cuốn sách trên nhóm Facebook (PV-BS-01) và khó lọc tin khi mua (PV-02). Nhóm tìm hiểu cách sinh viên trong trường rao, tìm đồ, thỏa thuận giá, giao nhận, hủy và phản ánh sự cố. Việc tặng, đổi đồ, hỗ trợ người vừa tốt nghiệp và lựa chọn đơn vị vận hành còn để ngỏ.

**Quy ước** — S chỉ nguồn, PV chỉ thông tin phỏng vấn, PVB-01–PVB-11 ứng với B1–B11 (P02), PVC-01–PVC-11 ứng với C1–C11 (P03). QD là đề xuất sau phỏng vấn, REQ là yêu cầu sơ bộ, LOG là mục trong sổ chuyển tiếp và VX là vùng xám. NPV001 là người phỏng vấn P02 và P03. N09-A thuật lại cuộc phỏng vấn P01 và đã đối chiếu 11 câu trả lời với tin nhắn riêng ngày 13/10/2026. [CHƯA CÓ DỮ LIỆU] đánh dấu thông tin còn thiếu hoặc việc chưa thực hiện.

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
| S13 · P02, biên bản B, 24/12/2026 (3.4) | Phỏng vấn thật | Duyệt tin, phản ánh, ước lượng theo kinh nghiệm | ChatGPT tóm tắt từ ghi âm, không nguyên văn. P02 đã xác nhận nội dung. NPV001 đã đối chiếu với bản ghi âm. |
| S14 · P03, biên bản C, 24/12/2026 (3.4) | Phỏng vấn thật | Tìm giáo trình, giữ chỗ, giao nhận, uy tín | ChatGPT tóm tắt từ ghi âm, không nguyên văn. P03 đã xác nhận nội dung. NPV001 đã đối chiếu với bản ghi âm. |

Còn thiếu quy chế trường, nội quy KTX, lịch học và văn bản nội quy nhóm tại nơi khảo sát. P02 mô tả nội quy nhóm mình ở PVB-04.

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
| Tìm đồ | P01 khó lọc bài (PV-02). P03 tìm theo mã môn rồi kiểm tra phiên bản (PVC-03). | Chưa rõ tiêu chí phổ biến. | Thử lọc theo loại, giá, khu vực (S04, S12, PVC-10). |
| Tình trạng | P01 thường hỏi thêm (PV-03). | Sách cùng tên có thể khác bản. | Ghi lần xuất bản, lỗi hoặc khả năng dùng thử. |
| Giá và chốt mua | P01 thương lượng qua tin nhắn, người bán có thể chọn theo giá hoặc thứ tự liên hệ (PV-04, PV-05). | Người hỏi trước dễ hiểu là đã được giữ đồ. | Phân biệt giá rao, giá chốt và các mốc giữ, chốt, bán. |
| Duyệt tin | P01 muốn duyệt trước (PV-10). Nhóm P02 còn kiểm tra sau đăng (PVB-03). | P02 ước tính có thể chờ vài tiếng (PVB-02). | So sánh duyệt trước, theo dấu hiệu hoặc sau phản ánh. |
| Tiền cọc | P01 chưa gặp tin đáng ngờ (PV-09). P02 tiếp nhận phản ánh kèm chứng cứ (PVB-06). | Có nguy cơ mất cọc (S03), chưa rõ nơi tiếp nhận ở chợ mới. | Cho báo nghi vấn và theo dõi kết quả. |
| Giao nhận | P01 nói đến lúc người bán nhận tiền (PV-06). P03 xem sách, chuyển khoản rồi nhận sách (PVC-07). | Chưa rõ hai mốc thường cách nhau bao lâu. | Tách thanh toán, hẹn, kiểm tra và nhận đồ. |
| Hủy và nhận xét | P01 nêu đồng thuận hủy và tiêu chí nhận xét (PV-07, PV-08). | Nhóm P02 chưa quy định hạn chờ khi một bên im lặng (PVB-08). | Tách đề nghị hủy với hủy xong, nhận xét với khiếu nại. |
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

| Vùng xám | Ranh giới còn mở | Câu hỏi phỏng vấn | Câu ở 3.1 | Đã biết sau phỏng vấn |
|---|---|---|---|---|
| VX1 · Thanh toán, giao nhận | Tự giao nhận, giới hạn ra vào KTX (QD-01, S08) | Chợ ghi mốc nào? Ai chọn nơi hẹn và lo chở đồ lớn? | A6, C7, D4 | P03 hẹn tại trường, xem sách, chuyển khoản rồi nhận (PVC-07). Chưa hỏi về đồ lớn và KTX. |
| VX2 · Duyệt tin | Duyệt trước, đánh dấu nghi vấn (PV-10, QD-02) | Dấu hiệu nào cần xét ngữ cảnh? Ai quyết định cho đăng? | B4, B5 | Quảng cáo, spam bị từ chối ngay. Giá quá thấp, ảnh nghi lấy từ nguồn khác hoặc đòi cọc thì phải xét kỹ. Kiểm duyệt viên quyết định (PVB-02, PVB-05). |
| VX3 · Chờ hủy | Cần đồng thuận, chưa rõ hạn (PV-07, QD-03) | Nếu một bên im lặng, ai can thiệp? Khi nào được tìm người khác? | A8, B8, C8 | Nhóm P02 chỉ hỗ trợ khi đã chuyển tiền hoặc có tranh chấp và nhận được phản ánh (PVB-08). P03 chờ khoảng 30 phút rồi tìm người khác (PVC-08). |
| VX4 · Liên hệ ngoài chợ | Phạm vi chia sẻ liên hệ (PV-04, S10) | Ai quyết định chia sẻ thông tin gì, cho ai và khi nào? | A4, C5 | P03 ban đầu chỉ muốn nhắn Messenger, cân nhắc cho số điện thoại hoặc Zalo sau khi đã thống nhất mua và hẹn gặp (PVC-05). |
| VX5 · Thành viên | Có email chưa đủ chứng minh đang học | Sắp hoặc đã tốt nghiệp có được tham gia? Trường cho xác minh thế nào? | D1, D5 | P03 muốn xác minh người bán cùng trường (PVC-11). Chưa hỏi phía trường. |
| VX6 · Trách nhiệm | Duyệt tin và xử lý tranh chấp (S09, S11) | Ai xác định quy định áp dụng? Ai nhận, chuyển hoặc xử lý khiếu nại? | D2, D3, B6 | Kiểm duyệt viên chỉ xử lý trong phạm vi nhóm, báo quản trị viên chính, vụ nghiêm trọng thì hướng dẫn trình báo (PVB-06). Chưa rõ quy định áp dụng. |

### 1.5 Bảng thuật ngữ sơ bộ

Bảng đã cập nhật theo kết quả card sort. Định nghĩa cũ và lý do sửa nằm ở mục 4.5.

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
| 10 | Chốt mua | Hai bên đồng ý mua bán sau khi thống nhất giá và điều kiện giao dịch. | Không bắt buộc đặt cọc, chưa phải đã giao |
| 11 | Giữ chỗ món đồ | Người bán tạm không bán món đồ cho người khác đến hạn hẹn. | Giữ đồ, giữ hàng. Không phải nhờ bên khác cất giữ, có thể không cọc |
| 12 | Đặt cọc | Người mua trả trước một phần tiền để bảo đảm cam kết mua. | Khác thanh toán đủ |
| 13 | Đề nghị hủy | Một bên đề xuất dừng thỏa thuận. | Chưa đồng nghĩa đã hủy |
| 14 | Điểm hẹn | Nơi hai bên thống nhất xem hoặc giao đồ. | Có thể khác nơi ở |
| 15 | Giao nhận | Chủ đồ bàn giao món đồ cho người nhận. | Khác mốc nhận tiền |
| 16 | Tặng miễn phí | Cho đồ mà không đòi tiền hay vật đổi. | Tặng 0 đồng |
| 17 | Trao đổi đồ | Hai bên đổi món này lấy món khác. | “Trao đổi” còn nghĩa trò chuyện |
| 18 | Đánh giá món đồ | Nhận xét của người mua về chất lượng món đồ sau khi nhận. | Đánh giá sau mua. Khác tình trạng do người bán mô tả, khác đánh giá người bán |
| 19 | Thanh lý | Chuyển nhượng đồ không còn cần dùng. | “Pass đồ” thường là bán lại |
| 20 | Đã bán | Chủ đồ báo việc bán đã hoàn tất. | Cần xác nhận đã giao |
| 21 | Khóa tin | Tạm ngừng nhận thêm lượt chốt mua. | Khác ẩn tin vi phạm |
| 22 | Kiểm duyệt | Xét tin theo quy tắc công khai của chợ. | Không bảo chứng chất lượng đồ |
| 23 | Thanh toán | Người mua trả đủ số tiền đã thống nhất. | Khác đặt cọc, chưa chứng minh đã giao đồ |
| 24 | Xác nhận đã nhận đồ | Người mua báo đã nhận món đồ. | Khác mốc người bán nhận tiền |

## Bài 2 – Phân tích bên liên quan và chọn kỹ thuật

### 2.1 Danh sách bên liên quan

| Mã | Bên liên quan | Quan hệ |
|---|---|---|
| SH-01 | Sinh viên bán hoặc tặng đồ | Trực tiếp |
| SH-02 | Sinh viên mua hoặc nhận đồ | Trực tiếp |
| SH-03 | Quản trị viên và kiểm duyệt viên nhóm “pass đồ” hiện tại | Trực tiếp |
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
| SH-03 | Vận hành nhóm | Duyệt bài theo quyền, hỏi quản trị viên chính về số liệu | Hiểu rõ ngoại lệ | Khi có bài, phản ánh | Giữ riêng tư, SH-06 cần số liệu | Cao | Khó |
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
| SH-02 | Đã hỏi P03 về cách tìm, chốt và nhận đồ (S14). |
| SH-03 | Đã hỏi P02 về xét bài và phản ánh. Có thể nhờ P02 hỏi quản trị viên chính về số liệu tổng hợp (PVB-07). |
| SH-07 | Qua nhóm cuối khóa, hỏi kết quả dọn phòng kể cả đồ chưa rao. |
| SH-08 | Qua sinh hoạt đầu khóa, hỏi cách so giá, chọn bản sách và nơi nhận. |
| SH-09 | Hỏi kinh nghiệm kết nối các khóa và tiếp nhận đồ tặng. |
| SH-10 | Xác định thẩm quyền về tư cách, chủ quản và chuyển vụ việc. |
| SH-11 | Xin nội quy và kiểm tra điều kiện nhận đồ lớn. |

**Khai thác gián tiếp.** SH-04 và SH-16 chưa có người đảm nhiệm nên tham khảo SH-03. Với SH-05, SH-12, SH-14, tra văn bản và nhờ SH-10 giới thiệu đầu mối. SH-06 tự rà hồ sơ dự án. Hỏi SH-11 về quy định tại cổng của SH-13. Đọc điều kiện sử dụng dịch vụ ngoài của SH-15 và SH-17.

### 2.4 Chọn kỹ thuật cho từng nguồn

| Nguồn | Tri thức cần lấy | Kỹ thuật và lý do | Thời gian, mức sẵn sàng | Mức quen | Rủi ro và dự phòng |
|---|---|---|---|---|---|
| S01–S14, SH-06 | Có ý thức về quy trình | Đọc chéo để tìm chỗ thiếu | 45 phút, có sẵn | Đã làm | Nếu trùng lời P01, quy về S01 |
| SH-01 | Có ý thức về giá, vô thức khi chọn người | Phỏng vấn bán cấu trúc để dựng lại lần bán | Hẹn lại 20 phút | Đã làm | Lẫn nhiều lần, hỏi từng món |
| SH-02, SH-08 | Có ý thức về ngân sách, vô thức khi lọc | Đối chiếu phỏng vấn P03 (S14) với quan sát cách tìm | Dự kiến quan sát 20 phút | Tập quan sát | Tìm thất bại, ghi cả lượt bỏ dở |
| SH-03, S02, S13 | Có ý thức về quy tắc, vô thức về ngoại lệ | Đã hỏi P02, cần quan sát và đếm để kiểm tra ước lượng | Dự kiến xin quan sát 60 phút | Tập đếm | Chưa rõ có cùng nhóm với P01, tách nguồn khi đếm |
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

Bộ A dùng để hỏi lại P01. Bộ B và C tương ứng với P02 và P03. Lịch và phân công dưới đây chỉ là dự kiến. Các câu 2–9 có cấu trúc, câu 10 dành cho thảo luận tự do.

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

#### B · P02, kiểm duyệt viên nhóm Facebook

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

#### C · P03, sinh viên năm 2 mua đồ cũ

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

Nhóm luyện phỏng vấn ngày 22/12/2026 qua ba vòng. Mỗi vòng kéo dài 15 phút, gồm phần hỏi và phần phản hồi, sau đó đổi vai. Vai A, B, C do một thành viên trong nhóm và hai sinh viên khác nhóm đóng. TV1–TV3 là mã thành viên trong buổi này. Kết quả được tổng hợp từ bản ghi âm, hội thoại đầy đủ và phiếu quan sát được gửi kèm báo cáo. Lời của người đóng vai chỉ dùng để luyện tập, không làm nguồn cho yêu cầu.

| Vòng | Hỏi / ghi / quan sát | Thẻ vai | Lợi ích | Thông tin ẩn đã khai thác được |
|---|---|---|---|---|
| 1 | TV1 / TV2 / TV3 | A · Sinh viên năm cuối sắp trả phòng | Tự thương lượng và chọn người mua | Từng đồng ý miệng rồi bán cho người trả cao hơn. Chỉ coi là chốt khi đã thống nhất giá và giờ lấy. Còn 5 ngày phải trả phòng, đồ không bán được sẽ bỏ lại. |
| 2 | TV2 / TV3 / TV1 | B · Quản trị nhóm mua bán | Tự quyết định sau khi đọc ngữ cảnh, không thêm thao tác | Từng từ chối nhầm giáo trình y khoa vì tên trùng từ cấm. Cách xét chỉ thỏa thuận miệng. Có bài chờ sang hôm sau vì không ai trực. |
| 3 | TV3 / TV1 / TV2 | C · Sinh viên năm nhất mua quạt cũ | Biết người bán đã nhận tiền và khi nào giao | Chuyển khoản xong, hai ngày sau mới nhận quạt. Không rõ giao dịch đã xong chưa nhưng ngại hỏi. Tin rao không nhắc tiếng kêu của quạt. |

**Phiếu quan sát.** Người quan sát đánh giá cả ba vòng đều đạt 8 tiêu chí, với bằng chứng như sau.

| Tiêu chí | Vòng 1 · TV3 quan sát | Vòng 2 · TV1 quan sát | Vòng 3 · TV2 quan sát |
|---|---|---|---|
| Giới thiệu mục đích, thời lượng, phá băng | Xin 12 phút, hỏi “Giờ bạn tiện nói chuyện không?” | Xin 12 phút, cho phép không nêu tên thành viên | Nêu mục đích, mời C kể theo cách mình nhớ |
| Bắt đầu bằng câu dễ, hỏi sâu sau | Hỏi món đang bán trước lần đổi người mua | Hỏi việc thường làm trước, phản ánh mất cọc sau | Hỏi món vừa mua trước chuyện chuyển tiền |
| Tránh dẫn dắt, áp đặt quan điểm | Hỏi hai bên đã thống nhất gì, không quy A thất hứa | “Trong tên sách lúc ấy có gì khiến bạn dừng lại?” | “Bạn thấy có gì khác?” |
| Hỏi lý do hoặc xin ví dụ, không quy kết | Xin kể lần gần nhất có người hỏi mua | Xin kể một lần bài phải chờ lâu | Xin kể từ lúc đồng ý mua đến lúc cầm quạt |
| Hỏi tiếp khi có thông tin bất ngờ | Từ “mình cũng ừ rồi”, hỏi nghĩa của “chốt” | Từ “có trao đổi với nhau thôi”, hỏi nơi có hướng dẫn | Từ “Xong mình đợi”, hỏi thời gian và điều chưa rõ |
| Tóm tắt để xác nhận | A bổ sung quyền tự chọn người mua | B bổ sung ý không thêm thao tác | C bổ sung quạt vẫn dùng được |
| Ghi cả thái độ và phản ứng | A ngừng lời, sau đó nói nhanh hơn | B ngập ngừng, giới hạn nội dung trao đổi | C cười nhẹ, hạ giọng khi kể chuyện ngại hỏi |
| Nêu bước tiếp theo, xin phép gặp lại | Xin gửi bản ghi và hỏi thêm | Xin gửi bản ghi và hỏi thêm | Xin gửi bản ghi và hỏi thêm |

**Phản hồi sau mỗi vòng**

| Vòng | Ba điểm làm tốt | Ba điểm cần sửa |
|---|---|---|
| 1 | (1) Để A tự giải thích chữ “chốt”. (2) Tách lời đồng ý miệng khỏi việc hẹn giờ lấy. (3) Ghi nhận ý A bổ sung khi xác nhận. | (1) Tách câu hỏi về giá và quyền chọn người mua thành hai lượt. (2) Hỏi A đã báo cho người đầu thế nào sau khi bán. (3) Chia phần tóm tắt dài thành hai ý. |
| 2 | (1) Dùng tình huống cụ thể để tìm nguyên nhân xét nhầm. (2) Phân biệt danh sách từ cấm với hướng dẫn xử lý theo ngữ cảnh. (3) Tôn trọng giới hạn của B khi hỏi về tiền cọc. | (1) Hỏi rõ ai phát hiện lần từ chối nhầm. (2) Hỏi bài giáo trình sau đó được xử lý ra sao. (3) Ghi riêng thời gian chờ và thời gian thực sự xét bài. |
| 3 | (1) Dùng câu hỏi so sánh để làm rõ cụm “cũng ổn”. (2) Tách lúc trả tiền khỏi lúc nhận quạt. (3) Để C tự diễn đạt nội dung xác nhận mong muốn. | (1) Tách câu hỏi về điều đã biết và điều chưa rõ thành hai lượt. (2) Hỏi hai bên có hẹn ngày giao từ đầu không. (3) Hỏi C đã trao đổi gì với người bán về tiếng kêu. |

### 3.3 Phỏng vấn thật

Nhóm đã phỏng vấn đủ 3 người thật thuộc 2 vai trò chính, gồm 2 sinh viên (P01 từng mua bán, P03 là người mua) và 1 người vận hành kênh hiện tại (P02 kiểm duyệt nhóm Facebook).

P02 và P03 xác nhận biên bản ngay trong ngày phỏng vấn 24/12/2026, trong thời hạn 24 giờ của đề. NPV001 đã đối chiếu B và C với bản ghi âm. P01 cũng đã xác nhận nội dung của mình, chưa ghi lại ngày cụ thể. Tin nhắn xác nhận là trao đổi riêng tư nên không đính kèm.

Khi hỏi bổ sung, giải thích mục đích, thời lượng, cách ẩn danh và quyền bỏ câu. Xin phép ghi chép, xin riêng khi ghi âm hoặc có người quan sát. Tách trải nghiệm, dự định và đề xuất rồi đọc lại ý chính.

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
| Cần hỏi lại | Ý nghĩa “địa chỉ” ở PV-03, trải nghiệm tranh mua, giao đồ, hủy và đăng nhận xét. |
| Điểm khác biệt | P01 nêu quyền chọn người mua (PV-05), QD-04 ưu tiên người chốt trước. P03 từng chốt và hẹn nhưng người bán vẫn bán cho người khác (PVC-06). |
| Xác nhận | P01 đã xác nhận nội dung (PV-11). Chưa ghi lại ngày cụ thể và nội dung sửa, nếu có. Tin nhắn riêng tư nên không đính kèm. |
| Đồng ý sử dụng | P01 đồng ý dùng nội dung ẩn danh (13/10/2026), chưa có chứng từ. |
| Bổ sung ngày 13/10/2026 | PV-BS-01 ghi nhận P01 chờ lâu rồi bán được sách trên nhóm Facebook với giá hợp lý. Chưa rõ ngày, giá cụ thể, thời gian chờ, nguyên nhân và cách giao. PV-BS-01 và QD-01 đến QD-05 nằm ngoài 11 câu đã đối chiếu. |

**Nguồn B và C.** NPV001 phỏng vấn trực tiếp và ghi âm P02, P03. ChatGPT tóm tắt B và C từ bản ghi âm, nên hai bản không phải lời nguyên văn. Lời xác nhận ở cuối phụ lục do NPV001 ghi lại. NPV001 đã đối chiếu hai bản với bản ghi âm và xác nhận đúng nội dung.

#### Biên bản B · P02

| Trường | Nội dung |
|---|---|
| Người tham gia | P02, kiểm duyệt viên nhóm Facebook mua bán đồ cũ sinh viên tại TP.HCM (SH-03), làm khoảng 1 năm rưỡi (S13, PVB-01). |
| Người phỏng vấn | NPV001 |
| Thời gian và địa điểm | Ngày 24/12/2026, trực tiếp tại tiệm cà phê, 27 phút. |
| Xin phép | P02 đồng ý cho ghi chép, ghi âm và dùng nội dung ẩn danh, theo NPV001. |
| Mục đích | Tìm hiểu cách xét bài, xử lý phản ánh, giới hạn thẩm quyền và nguồn số liệu. |
| Duyệt tin | P02 xét trước khi đăng, kiểm tra lại khi có phản ánh hoặc dấu hiệu bất thường (PVB-02, PVB-03). Từng từ chối tin khi người đăng không bổ sung ảnh thật. Chỉ dựa vào giá thấp thì chưa đủ căn cứ kết luận lừa đảo (PVB-04, PVB-05). |
| Phản ánh và hủy | P02 yêu cầu bằng chứng, nghe giải trình và báo quản trị viên chính, không thể buộc hoàn tiền (PVB-06). Hai bên tự thỏa thuận, nhóm chưa có hạn chờ chung (PVB-08). |
| Dữ liệu | Khó biết kết quả giao dịch qua tin nhắn riêng. P02 đề xuất theo dõi trạng thái và lưu lịch sử (PVB-07, PVB-11). Ước lượng theo mùa xem 4.3 (PVB-09). |
| Thái độ | P02 ưu tiên mẫu đăng thống nhất vì tin hay thiếu giá, nơi giao hoặc chưa cập nhật khi bán xong (PVB-10). |
| Cần hỏi lại | Có thể lấy mốc gửi và duyệt của những bài nào? Số bài theo mùa có tính bài chờ duyệt không? |
| Điểm khác biệt | P01 muốn duyệt trước (PV-10). P02 còn phải xét lại tin đã đăng (PVB-03). |
| Xác nhận | Ngày 24/12/2026, sau khi NPV001 soạn biên bản, P02 xác nhận nội dung đúng với ý mình đã nói. |

#### Biên bản C · P03

| Trường | Nội dung |
|---|---|
| Người tham gia | P03, sinh viên năm 2 tại TP.HCM, người mua (SH-02), từng bán lại đồ cá nhân (S14). |
| Người phỏng vấn | NPV001 |
| Thời gian và địa điểm | Ngày 24/12/2026, trực tiếp tại tiệm cà phê, 23 phút. |
| Xin phép | P03 đồng ý cho ghi chép, ghi âm và dùng nội dung ẩn danh, theo NPV001. |
| Mục đích | Tìm hiểu cách chọn giáo trình, giữ chỗ, xử lý lỡ hẹn, nhận đồ và xem xét uy tín người bán. |
| Tìm và liên hệ | Để tiết kiệm, P03 tìm sách cũ trên Facebook rồi hỏi lớp qua Zalo, đối chiếu phiên bản với tài liệu giảng viên (PVC-01, PVC-02, PVC-03). Ưu tiên ảnh thật, giá rõ, ban đầu chỉ muốn nhắn Messenger (PVC-04, PVC-05). |
| Giữ và nhận đồ | Dù được hứa giữ, P03 chỉ yên tâm khi nhận sách. Tại trường, P03 kiểm tra sách, chuyển khoản 50.000 đồng rồi nhận sách (PVC-06, PVC-07). |
| Lỡ hẹn | Khi mua bàn, P03 chờ khoảng 30 phút rồi tìm người khác. Tối đó người bán mới cho biết đã bán bàn cho người khác. P03 đề nghị báo hủy hoặc tự hết hạn giữ chỗ (PVC-08). |
| Thái độ | P03 khó chịu vì mất công đi đến gần nơi hẹn (PVC-08), ưu tiên trạng thái món đồ và đánh giá người bán (PVC-09, PVC-10). |
| Cần hỏi lại | Ai xác nhận giữ chỗ? Hết hạn giữ có đồng nghĩa hủy khi đã cọc không? |
| Điểm khác biệt | P01 nhận xét độ cũ và khả năng sử dụng (PV-08). P03 dựa vào nhận xét về người bán để quyết định mua (PVC-09). |
| Xác nhận | P03 bổ sung vai trò của nơi giao và việc xác minh người bán cùng trường (PVC-11). Ngày 24/12/2026, sau khi NPV001 soạn biên bản, P03 xác nhận nội dung đúng với ý mình đã nói. |

#### Yêu cầu rút ra từ cuộc phỏng vấn

| Mã | Phát biểu yêu cầu sơ bộ | Loại | Nguồn |
|---|---|---|---|
| REQ-01 | Rút ngắn thời gian bán xong đồ dư. | Business – phi chức năng | PV-01, PV-BS-01 (suy luận) |
| REQ-02 | Giảm thời gian tìm đúng món. | Business – phi chức năng | PV-02 (suy luận), PVC-03, PVC-10 |
| REQ-03 | Sinh viên có thể rao bán sách và đồ sinh hoạt dư. | Stakeholder – chức năng | PV-01, PV-BS-01, PVB-02 |
| REQ-04 | Người mua tìm được tin về món cần mua. | Stakeholder – chức năng | PV-02, PVC-02, PVC-03, PVC-10 |
| REQ-05 | Người mua lọc tin theo tiêu chí riêng. | Stakeholder – chức năng | PV-02, PVC-10 |
| REQ-06 | Người mua nhận ra tên món đồ từ tin rao. | Stakeholder – chức năng | PV-03, PVB-10, PVC-03 |
| REQ-07 | Người mua biết giá rao để cân nhắc ngân sách. | Stakeholder – chức năng | PV-01, PV-03 (suy luận), PVC-01, PVC-04 |
| REQ-08 | Người bán có thể cho người mua xem ảnh món đồ nếu có. | Stakeholder – chức năng | PV-03, PVC-03, PVC-04 |
| REQ-09 | Người mua biết tình trạng món đồ trước khi quyết định. | Stakeholder – chức năng | PV-03, PVB-10, PVC-04 |
| REQ-10 | Hai bên có thể nhắn tin về món đồ. | Stakeholder – chức năng | PV-04, PV-10, PVC-05, PVC-07 |
| REQ-11 | Hai bên có thể thương lượng giá trước khi chốt. | Stakeholder – chức năng | PV-03, PV-05, PV-10, PVC-05 |
| REQ-12 | Khi nhiều người hỏi, người bán có thể chọn theo giá hoặc thứ tự liên hệ. | Stakeholder – chức năng | PV-05 |
| REQ-13 | Hai bên nhận biết khi nào đã chốt mua. | Stakeholder – chức năng | PV-05 (suy luận), PVC-06 (suy luận) |
| REQ-14 | Người bán cần biết tiền đã vào tài khoản để xác định thanh toán xong. | Stakeholder – chức năng | PV-06 |
| REQ-15 | Mỗi bên có thể nhắn tin đề nghị hủy. | Stakeholder – chức năng | PV-07 |
| REQ-16 | Giao dịch chỉ được coi là đã hủy khi hai bên đồng ý. | Stakeholder – chức năng | PV-07 |
| REQ-17 | Người mua đánh giá độ cũ và khả năng sử dụng của món đồ. | Stakeholder – chức năng | PV-08, PVC-09 |
| REQ-18 | Người mua có thể chia sẻ nhận xét qua bình luận. | Stakeholder – chức năng | PV-08 |
| REQ-19 | Người xem có thể báo tin đáng ngờ cho người quản lý. | Stakeholder – chức năng | PV-09 (dự định), PVB-06, PVC-10 |
| REQ-20 | Người xem muốn tin được duyệt trước khi công khai. | Stakeholder – chức năng | PV-10, PVB-02, PVB-03 (thực tế vận hành) |

#### Phương án do P01 đề xuất sau phỏng vấn

| Mã | Phương án cần thảo luận | Loại | Nguồn |
|---|---|---|---|
| REQ-21 | Hai bên tự thu xếp thanh toán và giao nhận. | Stakeholder – chức năng | QD-01, PVC-07 (thực tế giao nhận) |
| REQ-22 | Chợ chuyển tin có từ ngữ, ảnh đáng ngờ hoặc khó kiểm tra tự động cho người duyệt trước khi đăng. | Solution – chức năng | QD-02, PVB-04, PVB-05 (chỉ hỗ trợ tiêu chí xét ảnh) |
| REQ-23 | Khi chờ trả lời đề nghị hủy, chợ tạm ngừng cho người bán xác nhận đã bọc hàng. | Solution – chức năng | QD-03 và bổ sung |
| REQ-24 | Chợ khóa tin ngay khi có người chốt thành công đầu tiên để giữ quyền mua cho người đó. | Solution – chức năng | QD-04 |
| REQ-25 | Sau khi giao đồ, chỉ người mua được nhận xét món đó tối đa một lần mỗi giao dịch. | Solution – chức năng | QD-05 |

#### Yêu cầu bổ sung từ biên bản B và C

| Mã | Phát biểu yêu cầu sơ bộ | Loại | Nguồn |
|---|---|---|---|
| REQ-33 | Người bán đăng tin theo một mẫu thống nhất. | Solution – chức năng | PVB-10 |
| REQ-34 | Tin hiển thị trạng thái còn hàng, đang giữ chỗ hoặc đã bán. | Solution – chức năng | PVB-10, PVC-10 |
| REQ-35 | Người bán có thể xác nhận giữ món đồ cho người mua. | Stakeholder – chức năng | PVC-06, PVC-10 |
| REQ-36 | Người mua biết thời điểm hết hạn giữ chỗ. | Stakeholder – chức năng | PVC-10 |
| REQ-37 | Việc giữ chỗ tự kết thúc khi hết hạn. | Solution – chức năng | PVC-08, PVC-10 |
| REQ-38 | Khi một bên hủy, chợ thông báo cho bên còn lại. | Solution – chức năng | PVC-08 |
| REQ-39 | Người mua tìm giáo trình theo mã môn và phiên bản. | Stakeholder – chức năng | PVC-03, PVC-10 |
| REQ-40 | Người mua có thể xác minh người bán có phải là sinh viên cùng trường hay không. | Stakeholder – chức năng | PVC-10, PVC-11 (VX5) |
| REQ-41 | Người mua xem đánh giá của người mua trước về người bán. | Stakeholder – chức năng | PVC-09, PVC-10 |
| REQ-42 | Người mua xem lịch sử giao dịch của người bán. | Stakeholder – chức năng | PVC-10 |
| REQ-43 | Người duyệt có thể yêu cầu người đăng bổ sung ảnh thật của món đồ. | Stakeholder – chức năng | PVB-04 |
| REQ-44 | Người phản ánh có thể gửi kèm bằng chứng giao dịch. | Stakeholder – chức năng | PVB-06 |
| REQ-45 | Người mua được kiểm tra món đồ trước khi trả tiền. | Stakeholder – chức năng | PVC-07, PVC-11 |
| REQ-46 | Người quản lý có thể theo dõi trạng thái giao dịch. | Stakeholder – chức năng | PVB-11 |
| REQ-47 | Người mua lọc tin theo tình trạng món đồ. | Solution – chức năng | PVC-10 |
| REQ-48 | Người mua biết địa điểm giao dịch ngay trên tin. | Stakeholder – chức năng | PVB-10, PVC-04 |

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

- [x] Mời nhiều khoa, nhiều khóa, cả người chưa mua bán. Nêu mục đích, xin đồng ý và tắt thu thông tin định danh.
- [x] Rà tính trung lập, rõ nghĩa, độ bao phủ và phương án “khác”. Dùng cùng ngày đầu kỳ đã xác minh cho hai câu mỗi cặp.
- [x] Dừng nếu Q1 ngoài đối tượng. Ở Q2, “chưa tham gia” và “không nhớ” loại trừ các đáp án khác.
- [x] Tách “chưa đánh giá được” khỏi thang Q7–Q9. Q16 theo công dụng chính, xếp thiết bị điện vào đồ điện tử.
- [x] Thử với 3 người gồm người mua, người bán và người chưa giao dịch. Kiểm tra cách hiểu “mua xong”, “đặt cọc”, học kỳ và nhánh chưa tham gia.
- [x] Nhờ nhóm khác rà toàn phiếu, ghi góp ý, chỉnh sửa và thử lại.

**Chạy thử và rà soát**

| Bước | Người góp ý | Góp ý |
|---|---|---|
| Điền thử ngày 21/12/2026 | 3 sinh viên | Một số câu hỏi còn dài, phương án trả lời chưa đa dạng, một số thuật ngữ khó hiểu. |
| Rà soát ngày 21/12/2026 | Một nhóm khác | Điều chỉnh cách diễn đạt và thứ tự câu hỏi, bổ sung lựa chọn cho người chưa từng giao dịch. |

Sau khi nhận góp ý, nhóm đã làm rõ thuật ngữ và bổ sung phương án trả lời trên form.

### 4.2 Thu thập

Phát phiếu qua nhóm mua bán và kênh lớp hoặc khoa khác. So Q1, Q2 theo kênh, bổ sung kênh sinh hoạt chung nếu mẫu lệch về người đã giao dịch.

Tính phiếu đã gửi, có đồng ý, đúng đối tượng và đủ Q1–Q19, kể cả đáp án không áp dụng. Loại phiếu thử và bản trùng có bằng chứng. Giữ đáp án gốc và cờ A/B để rà từng cặp. Không gắn cờ cho đáp án “không nhớ” hay tự động loại cả phiếu vì một cặp mâu thuẫn.

Nhóm dùng 51 phiếu nhận được từ 22/12 đến 25/12/2026, vượt mức 20 phiếu của đề. PH01–PH51 là mã phiếu theo thứ tự gửi.

Cả 51 phiếu đều do sinh viên trong trường trả lời và đủ Q1–Q19, gồm 12 sinh viên năm 1, 10 năm 2, 16 năm 3 và 13 từ năm 4 trở lên. Có 8 người chưa từng tham gia mua bán đồ cũ. Nhóm có dặn người tham gia trước khi họ điền phiếu, nên cách viết ở Q20 và Q21 có phần giống nhau.

Ngày 26/12/2026, nhóm đã đối chiếu 51 phiếu này với bản gốc trên Google Forms và xác nhận khớp.

- **Cờ A:** 1 phiếu (PH01) trả lời đã mua 0 món nhưng đã nhận đồ mua. **Cờ B:** không có phiếu nào. PH01 được giữ lại theo quy tắc trên.
- **Cần lưu ý ở Q18:** 8 người đã mua ít nhất một món nhưng chọn “Chưa liên hệ”. Có thể họ nói về một lần tìm khác với lần đã mua xong.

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

**Số liệu đã có**

| Chỉ số | Kết quả | Cách tính |
|---|---|---|
| SL-01 · Số tin đăng mỗi tuần | 280 tin | Tổng trong 7 ngày |
| SL-01 · Số tin đăng trung bình/ngày | 40 tin | 280 ÷ 7 |
| SL-02 · Khung giờ cao điểm | 19h–21h | 96/280 tin đăng (34,3%) |
| SL-11 · Tỷ lệ hủy giao dịch | 15% | 6/40 giao dịch đã chốt |
| SL-12 · Tỷ lệ vắng hẹn | 12,5% | 4/32 cuộc hẹn |

**Nguồn:** P02 cung cấp ngày 26/12/2026.

Mức 40 tin/ngày nằm trong khoảng 30–50 bài/ngày lúc thường mà P02 ước lượng (PVB-09), nhưng cả hai cùng đến từ P02 nên chưa phải kiểm chứng độc lập. Tỷ lệ hủy và vắng hẹn tính trên mẫu nhỏ nên chỉ dùng để tham khảo.

**Ước lượng của P02 và P03**

Các con số dưới đây dựa trên kinh nghiệm của P02 và lời kể của P03, chưa đại diện cho mọi sinh viên. Nhóm chưa có số đo SL-03 đến SL-10 và SL-13.

| Nguồn | Ước lượng | Cách lấy và hạn chế |
|---|---|---|
| PVB-01 | Duyệt bài mất 30–60 phút mỗi ngày, đợt cao điểm 1–2 tiếng. | Thời gian của riêng P02, chưa tính kiểm duyệt viên khác. |
| PVB-02 | Kiểm tra bài thường 1–2 phút, chờ duyệt 15 phút đến vài tiếng. | P02 kể lại quy trình. Tùy lúc có người duyệt, chỉ xem được một phần mốc giờ (PVB-07). |
| PVB-08 | Chưa cọc, người bán chờ 2–6 giờ. Vắng hẹn, bên kia chờ 15–30 phút. Đã cọc, hai bên thường thử liên hệ lại trong vòng 24 giờ trước khi nhờ hỗ trợ. | Các ca P02 từng gặp, không rõ số ca. Nhóm không quy định hạn chờ. |
| PVB-09 | Số bài/ngày lúc thường 30–50, cuối kỳ 50–70, tốt nghiệp 80–120, nhập học 70–100. | P02 dựa vào bài chờ, bài đã đăng và thời gian duyệt mỗi ngày. Chưa có thống kê theo mùa. |
| PVC-01, PVC-07 | Giáo trình mới khoảng 120.000 đồng, sách cũ 40.000–60.000 đồng. P03 trả 50.000 đồng. | Một cuốn giáo trình, chưa tính chi phí đi lại. |
| PVC-03 | Tìm và so sánh bài mất 30–45 phút, hôm sau mới có người bán phù hợp. | Một lần tìm giáo trình, P03 nhớ lại. Dùng tham khảo cho SL-07. |
| PVC-08 | Chờ người bán khoảng 30 phút khi lỡ hẹn. | Một lần mua bàn, chưa tính được tỷ lệ vắng hẹn. |
| PVC-10 | Nhiều khi phải liên hệ 5–7 người mới tìm được món phù hợp. | P03 ước lượng qua nhiều lần tìm, không rõ số lần. |

### 4.4 Trang phân tích kết quả

**Phát hiện sơ bộ từ phỏng vấn và tài liệu**

| Nguồn | Phát hiện | Kiểm tra tiếp |
|---|---|---|
| PV-02, PV-04, PV-BS-01, S04 | P01 khó lọc tin nhưng liên hệ thuận tiện. Cần đo riêng thời gian tìm, chờ trả lời và bán xong. | Q4, Q14, SL-04, SL-06, SL-07 |
| PV-03, PV-08, S03 | P01 hỏi tình trạng trước khi mua và dùng tiêu chí này khi nhận xét. Cần phân biệt mô tả của chủ đồ với đánh giá của người nhận. | Q7, Q16 |
| PV-05, QD-04 | Quyền chọn của người bán có thể xung đột với ưu tiên cho người chốt đầu tiên (LOG-01). | A5, Q10 |
| PV-06, PV-09, QD-01, S03 | Nhận tiền chưa chứng minh đã giao đồ. Cần tách đặt cọc, thanh toán đủ và giao nhận. | Q12, Q17, Q18, SL-09 |
| S06, S07, PV-01 | Chỉ đếm tin bán sẽ bỏ sót đồ tặng, đồ đổi và món chưa từng đăng khi dọn phòng. | Q2, Q19, SL-03, SL-08 |

**Giả thuyết từ đối chiếu phỏng vấn, cần khảo sát kiểm chứng**

| Đối chiếu | Giả thuyết | Câu khảo sát |
|---|---|---|
| PV-02, PVB-07, PVC-03, PVC-10 | Khó tìm sách có thể do thiếu phiên bản hoặc tin đã bán chưa cập nhật. | Q4, Q16 |
| PV-10, PVB-02, PVB-03 | Người muốn duyệt trước vẫn có thể ngại phải chờ lâu. | Q9, Q20, Q21 |
| PV-05, PVC-06, PVC-08 | Người mua có thể mong được ưu tiên sau khi chốt, dù người bán muốn tự chọn. | Q10, Q20, Q21 |
| PV-07, PVB-08, PVC-08 | Khi một bên im lặng, bên kia có thể ngừng chờ dù chưa thống nhất hủy. | Q15, Q21 |

**Yêu cầu mới hoặc điều chỉnh cần kiểm chứng**

| Mã | Phát biểu sơ bộ | Loại | Nguồn | Kiểm tra tiếp |
|---|---|---|---|---|
| REQ-26 | Giảm tỷ lệ đồ còn dùng được bị vứt khi trả phòng. | Business – phi chức năng | S07, S12 | SL-08, Q19 |
| REQ-27 | Giảm số vụ lừa đảo gây thiệt hại cho người mua trên cùng lượng tin. | Business – phi chức năng | S03, S12 | SL-09 |
| REQ-28 | Người tìm lọc tin theo khu vực, loại đồ hoặc khoảng giá. | Solution – chức năng | PV-02, S04 (REQ-05), PVC-10 (giá, địa điểm) | Q4, Q8, SL-07 |
| REQ-29 | Hai bên phân biệt mốc người bán nhận tiền và người mua nhận đồ. | Stakeholder – chức năng | PV-06, QD-01, S03 (REQ-14), PVC-07, card sort P01, P03 (4.5) | A6, Q12, Q17 |
| REQ-30 | Chủ đồ nêu rõ muốn bán, đổi hay tặng miễn phí. | Solution – chức năng | S06, S07 | Q2, Q19, D7 |
| REQ-31 | Người nhận biết hạn lấy đồ khi chủ đồ sắp trả phòng. | Stakeholder – chức năng | S07, S12 | D5, SL-08 |
| REQ-32 | Hai bên trao đổi về món đồ mà không phải công khai thông tin liên hệ cá nhân. | Solution – phi chức năng | PV-04, PV-10, S10 Điều 3 (REQ-10), PVC-05 | A4, Q14 |

**Kết quả khảo sát chính (51 phiếu)**

| Câu | Số người tính | Kết quả |
|---|---|---|
| Q4 · Khó nhất khi tìm | 32 người đã tìm | Đồ đã có người nhận 7 (21,9%), giá chưa rõ 7 (21,9%), phiên bản chưa rõ 5 (15,6%), không gặp khó khăn 5, tình trạng chưa rõ 4, khó đánh giá người bán 3, lọc tin 1 |
| Q7 · Biết trước tình trạng | 51 | Trung bình 4,08/5. 37 người (72,5%) cho từ 4 điểm |
| Q8 · Lọc theo giá | 51 | Trung bình 3,49/5. 29 người (56,9%) cho từ 4 điểm |
| Q9 · Duyệt tin trước | 51 | Trung bình 3,47/5. 29 người (56,9%) cho từ 4 điểm, 14 người (27,5%) cho là ít quan trọng |
| Q10 · Cách chọn người mua | 51 | Tùy trường hợp 17 (33,3%), người bán tự chọn 12, liên hệ đầu tiên 11, xác nhận đầu tiên 10, giá cao nhất 1 |
| Q12 · Lúc trả đủ tiền | 32 người đã mua | Lúc nhận 17 (53,1%), sau khi nhận 9, trước khi nhận 5, không nhớ 1 |
| Q14 · Kênh thương lượng | 51 | Gặp trực tiếp 12, bình luận 12, nhắn trong chợ 11, ứng dụng nhắn tin ngoài 11, gọi điện 5 |
| Q15 · Kết quả đề nghị hủy | 19 người đã gặp | Bên kia từ chối 12 (63,2%), hai bên đồng ý 7 (36,8%) |
| Q19 · Xử lý đồ không dùng | 51 | Bán 20 (39,2%), vẫn giữ 19 (37,3%), khác 6, không có món như vậy 6. Không ai chọn tặng, đổi hoặc vứt |

**Chủ đề câu mở.** Có 50 người trả lời Q20 và Q21, một câu có thể thuộc nhiều chủ đề.

| Q20 · Điều ngần ngại | Số người | Q21 · Điều muốn thay đổi | Số người |
|---|---|---|---|
| Đồ không như mô tả hoặc có lỗi | 17 | Ghi giá rõ ràng | 15 |
| Khó khớp giờ hẹn | 13 | Ảnh thật, mô tả lỗi và tình trạng | 14 |
| Ngại người lạ, lo uy tín | 11 | Ghi hoặc lọc theo khu vực giao nhận | 10 |
| Giá không rõ, phải hỏi lại | 10 | Phiên bản, thông số, phân loại | 8 |
| Nơi giao xa hoặc khó chở | 8 | Trạng thái còn, đang giữ hoặc đã bán | 7 |
| Đồ đã bán nhưng tin chưa cập nhật | 7 | Khung giờ và lịch hẹn | 7 |

Ở Q21 còn có 5 người muốn xác minh sinh viên, xem đánh giá hoặc lịch sử giao dịch của người bán.

**Phát hiện làm thay đổi hiểu biết của nhóm**

1. Khó khăn chính không phải là lọc tin mà là thông tin trên tin rao. Đồ đã có người nhận, giá, phiên bản và tình trạng chưa rõ chiếm 23 trên 32 người đã tìm, chỉ 1 người chọn lọc tin (Q4).
2. Sắp xếp việc gặp mặt là trở ngại lớn mà phỏng vấn ít nhắc đến. 13 người ngại khó khớp giờ và 8 người ngại nơi giao xa (Q20).
3. Không có một cách chọn người mua được đa số ủng hộ. Trong 27 người từng đăng bán, 10 người muốn tự chọn, còn trong 24 người chưa đăng bán chỉ có 2 (Q10).
4. Hủy thường không có đồng thuận. 12 trên 19 người từng đề nghị hủy bị bên kia từ chối (Q15).
5. Đồ dư thường được giữ lại chứ không bị vứt. 19 trên 51 người vẫn giữ và không ai chọn vứt (Q19).

**Kiểm chứng các giả thuyết ở trên**

| Giả thuyết | Kết quả |
|---|---|
| Khó tìm sách do thiếu phiên bản hoặc tin chưa cập nhật | Phù hợp một phần. Trong 9 người đã tìm sách, 3 người gặp đồ đã có người nhận, 1 người chọn phiên bản chưa rõ. Mẫu quá nhỏ để kết luận. |
| Người muốn duyệt trước ngại chờ lâu | Chưa có bằng chứng. Không ai nhắc đến việc chờ duyệt ở Q20, Q21. |
| Người mua mong được ưu tiên sau khi chốt | Phù hợp một phần. 10 người chọn ưu tiên người xác nhận đầu tiên, 11 người chọn người liên hệ đầu tiên (Q10). |
| Một bên im lặng thì bên kia ngừng chờ | Chưa có bằng chứng. Không ai chọn “đang chờ” hoặc “đã dừng khi chưa thống nhất” (Q15). |

**Yêu cầu mới và điều chỉnh từ khảo sát**

| Mã | Phát biểu hoặc điều chỉnh | Loại | Nguồn |
|---|---|---|---|
| REQ-49 (mới) | Người bán ghi giá trước khi tin được công khai. | Solution – chức năng | Q4 (7/32), Q20 (10 người), Q21 (15 người), PVB-10 |
| REQ-50 (mới) | Người mua xem được ảnh chụp cận lỗi của món đồ. | Stakeholder – chức năng | Q7 (37/51), Q20 (17 người), Q21 (14 người) |
| REQ-51 (mới) | Người mua biết các khung giờ người bán có thể giao đồ. | Stakeholder – chức năng | Q20 (13 người), Q21 (7 người) |
| REQ-52 (mới) | Người bán và người nhận thay cùng xác nhận việc bàn giao. | Solution – chức năng | Q17 (8/51 giao qua người khác), Q20 và Q21 (PH18, PH47) |
| REQ-26 (điều chỉnh) | Chuyển trọng tâm từ giảm đồ bị vứt sang tăng tỷ lệ đồ dư được chuyển cho người khác. | Business – phi chức năng | Q19 (19/51 vẫn giữ, 0 vứt) |
| REQ-28 (thêm nguồn) | Giữ lọc theo giá và khu vực. | Solution – chức năng | Q8 (29/51), Q21 (10 người) |
| REQ-34 (thêm nguồn) | Giữ trạng thái còn hàng, đang giữ chỗ hoặc đã bán. | Solution – chức năng | Q4 (7/32), Q20 (7 người), Q21 (7 người) |

**Chỗ khảo sát khác với phỏng vấn**

| So sánh | Phỏng vấn | Khảo sát | Nhận xét |
|---|---|---|---|
| Q4 với PV-02 | P01 khó lọc tin. | 1 trên 32 người chọn lọc tin. | Khác. Kết quả gần với P03, người gặp tin thiếu giá và đồ đã bán (PVC-10). |
| Q7 với PV-03 | P01 thường phải hỏi thêm tình trạng. | 37 trên 51 người cho từ 4 điểm. | Khớp. |
| Q9 với PV-10 | P01 muốn duyệt trước. | 29 người cho từ 4 điểm, 14 người cho là ít quan trọng. | Đa số đồng tình nhưng ý kiến còn chia rẽ. |
| Q14 với PV-10 | P01 muốn giữ nhắn tin. | 22 người chọn nhắn tin trong hoặc ngoài chợ, 12 gặp trực tiếp, 12 bình luận. | Khớp một phần, không có kênh nào vượt trội. |
| Q10 với PV-05, QD-04 | Người bán tự chọn, sau đó P01 đề xuất ưu tiên người chốt đầu tiên. | 17 người chọn tùy trường hợp. | Chưa thống nhất, giữ LOG-01. |
| Q15 với PV-07 | Hủy khi hai bên đồng ý. | 12 trên 19 người bị từ chối. | Khác. Cần làm rõ cách xử lý khi một bên không đồng ý (LOG-02, LOG-15). |

**Hạn chế.** Lời dặn trước khi điền có thể đã ảnh hưởng đến câu trả lời, nhất là Q20 và Q21. Vì vậy số người ở mỗi chủ đề câu mở chỉ dùng để tham khảo, REQ-51 và các yêu cầu dựa nhiều vào câu mở cần được hỏi lại. Chưa rõ kênh phát và khoa của người trả lời nên chưa thể coi mẫu là đại diện cho toàn trường. Nhiều tỷ lệ tính trên nhóm nhỏ, như 19 người ở Q15 và 9 người tìm sách.

### 4.5 Card sort

| Thẻ | Thẻ | Thẻ | Thẻ | Thẻ | Thẻ |
|---|---|---|---|---|---|
| 01 Người bán | 02 Người mua | 03 Người kiểm duyệt | 04 Tin đăng | 05 Danh mục | 06 Tình trạng món đồ |
| 07 Giá tham khảo | 08 Báo cáo vi phạm | 09 Thương lượng | 10 Chốt mua | 11 Giữ đồ | 12 Đặt cọc |
| 13 Đề nghị hủy | 14 Điểm hẹn | 15 Giao nhận | 16 Tặng miễn phí | 17 Trao đổi đồ | 18 Đánh giá món đồ |

Phụ lục dùng chữ cái, đổi sang mã thẻ như sau: A 12, B 02, C 05, D 14, E 08, F 07, G 17, H 03, I 11, K 04, L 18, M 15, N 01, O 13, P 06, Q 10, R 16, S 09.

**Kết quả từng lượt.** Thuộc tính ngầm do nhóm rút ra từ lý do của người tham gia, chưa gửi lại để họ xác nhận.

| Người, lượt | Tiêu chí | Các nhóm tạo ra | Thuộc tính ngầm |
|---|---|---|---|
| P01, lượt 1 | Trình tự giao dịch | Người tham gia (01, 02, 03). Thông tin món đồ và tin đăng (04, 05, 06, 07, 18). Thương lượng và quyết định mua bán (09, 10, 12, 13). Trao đổi và giao nhận (11, 14, 15, 16, 17). An toàn và xử lý vi phạm (08). | Bước mua bán thông thường hay việc chỉ xảy ra khi có vấn đề |
| P01, lượt 2 | Nguồn kiểm soát | Vai trò người dùng (01, 02). Tự thỏa thuận (09, 10, 12, 13). Tự giao nhận (11, 14, 15, 16, 17). Thông tin do nền tảng cung cấp (04, 05, 06, 07, 18). Kiểm duyệt và xử lý vi phạm (03, 08). | Hai bên tự quyết hay nền tảng quản lý |
| P02, lượt 1 | Giai đoạn và vai trò | Chủ thể (01, 02, 03). Thông tin niêm yết (04, 05, 06, 07). Đàm phán và thỏa thuận (09, 10, 11, 12). Hình thức chuyển giao (15, 16, 17). Hậu mãi và xử lý sự cố (08, 13, 14, 18). | Trước hay sau khi hai bên thỏa thuận |
| P02, lượt 2 | Tương tác, rủi ro và niềm tin | Thông tin và định danh (01, 02, 03, 04, 05). Đánh giá giá trị và rủi ro (06, 07, 18). Cam kết và ràng buộc (09, 10, 11, 12). Thực hiện thực tế (14, 15, 16, 17). Phòng vệ và tranh chấp (08, 13). | Mức chắc chắn khi giao dịch với người lạ |
| P03, lượt 1 | Chức năng và ý nghĩa | Người tham gia (01, 02, 03). Thông tin món đồ (04, 05, 06, 07). Hình thức giao dịch (16, 17). Quy trình giao dịch (09, 10, 11, 12). Giao nhận (14, 15). Đánh giá và xử lý vấn đề (08, 13, 18). | Khái niệm dùng để làm gì trong giao dịch |
| P03, lượt 2 | Giai đoạn của hành trình | Tiếp cận và tìm kiếm (01, 02, 04, 05, 06, 07). Thỏa thuận (09, 16, 17). Xác nhận giao dịch (10, 11, 12). Hoàn tất (14, 15, 18). Xử lý ngoại lệ (03, 08, 13). | Diễn ra lúc nào, theo luồng thường hay ngoại lệ |

**Nhận xét chung**

- Năm cặp thẻ đi cùng nhau ở cả 6 lượt: 01–02, 04–05, 06–07, 10–12 và 16–17.
- Thẻ 11 Giữ đồ đi cùng 10 Chốt mua và 12 Đặt cọc ở 4 lượt của P02, P03. P01 lại xếp vào giao nhận ở cả 2 lượt. P01 và P03 đều chọn đây là thẻ khó xếp nhất.
- Thẻ 18 Đánh giá món đồ được xếp cùng thông tin món đồ ở 3 lượt, cùng bước hoàn tất hoặc xử lý vấn đề ở 3 lượt. P02 phân vân đây là nhận xét trước khi rao hay sau khi nhận.
- Thẻ 13 Đề nghị hủy thuộc phần tự thỏa thuận theo P01, nhưng thuộc phần xử lý sự cố theo P02 và P03 (LOG-17).
- Cả ba đều phân biệt giữ đồ, đặt cọc và chốt mua. Đặt cọc có tiền trả trước, còn chốt mua là lúc hai bên thống nhất mua bán.

Kết quả từ 3 người chỉ giúp làm rõ thuật ngữ, chưa đại diện cho mọi sinh viên.

**Thay đổi ở bảng 1.5**

| Mã | Trước | Sau | Lý do |
|---|---|---|---|
| 10 | Hai bên thống nhất việc mua bán. | Hai bên đồng ý mua bán sau khi thống nhất giá và điều kiện giao dịch. | P01, P02, P03 đều nhắc đến điều kiện giao dịch. P03 nói không nhất thiết phải đặt cọc. |
| 11 | Giữ đồ: Hứa dành đồ cho một người đến hạn hẹn. | Giữ chỗ món đồ: Người bán tạm không bán món đồ cho người khác đến hạn hẹn. | P01 nói từ này dễ hiểu thành bên trung gian cất giữ. Dùng tên P03 đề xuất, P01 đề xuất “Giữ hàng cho người mua”. |
| 12 | Trả trước một khoản để bảo đảm thỏa thuận. | Người mua trả trước một phần tiền để bảo đảm cam kết mua. | Cả ba đều nói người mua là bên trả trước. |
| 18 | Nhận xét chất lượng đồ đã nhận. | Nhận xét của người mua về chất lượng món đồ sau khi nhận. | P02 thấy chưa rõ ai nhận xét và lúc nào. Giữ tên cũ, ghi “Đánh giá sau mua” là tên đồng nghĩa. |
| 23 | Chưa có | Thêm “Thanh toán” | P02 nói bộ thẻ thiếu bước trả đủ tiền. |
| 24 | Chưa có | Thêm “Xác nhận đã nhận đồ” | P01 và P03 cùng đề xuất để biết giao dịch đã hoàn tất. |

## Sổ ghi nhận chuyển tiếp

| Mã | Loại | Nội dung | Yêu cầu hoặc bên liên quan | Nơi phát hiện |
|---|---|---|---|---|
| LOG-01 | Mâu thuẫn | P03 từng chốt giá và hẹn nhận nhưng người bán lại bán cho người khác. Đến khi nào người bán còn quyền chọn người mua? | REQ-12, REQ-13, REQ-24, REQ-35, SH-01, SH-02 | PV-05, QD-04, PVC-06, PVC-08 |
| LOG-02 | Rủi ro | Chờ hủy kéo dài nếu một bên im lặng. Ai cho phép tìm người khác? | REQ-15, REQ-16, REQ-23, SH-16 | PV-07, QD-03, PVB-08, PVC-08, VX3 |
| LOG-03 | Phương án | Giao trực tiếp có cần mốc bọc hàng hay dùng mốc hẹn và giao? | REQ-21, REQ-23, SH-01 | QD-01, QD-03, VX1 |
| LOG-04 | Mâu thuẫn tiềm ẩn | P01 muốn duyệt trước. P02 ước tính có thể phải chờ vài tiếng, dễ làm lỡ hạn tìm người nhận khi trả phòng. | REQ-20, REQ-22, REQ-31, SH-04, SH-07 | PV-10, QD-02, PVB-02, S07, VX2 |
| LOG-05 | Phương án | Tự giao hay nhờ chợ hỗ trợ? Ai chịu trách nhiệm nếu hàng không đến? | REQ-21, REQ-29, SH-05 | QD-01, PV-06, VX1 |
| LOG-06 | Phương án | Nhắn qua chợ hay kênh khác? Ai xem liên hệ từ lúc nào? | REQ-10, REQ-32, SH-12 | PV-04, PV-10, S10, PVC-05, VX4 |
| LOG-07 | Mâu thuẫn tiềm ẩn | Người vừa tốt nghiệp có thể mất quyền rao khi vẫn còn đồ dư. | SH-07, SH-10, SH-14 | S12, VX5 |
| LOG-08 | Rủi ro | Chưa rõ chủ quản và nơi nhận khiếu nại vượt quyền duyệt tin. | SH-05, SH-10, SH-12, SH-16 | S09, S11, VX6 |
| LOG-09 | Mâu thuẫn tiềm ẩn | Người bán muốn cọc, người mua lo mất cọc hoặc muốn thử trước. | REQ-14, REQ-27, REQ-45, SH-01, SH-02 | S03, PVB-04, PVC-07, 2.2, VX1 |
| LOG-10 | Mâu thuẫn tiềm ẩn | Giao đồ lớn tận phòng có thể vướng nội quy khách và lối đi. | SH-07, SH-11, SH-13 | S07, S08, VX1 |
| LOG-11 | Câu hỏi mở | P01 nhận xét món đồ, P03 muốn xem đánh giá người bán. Đánh giá đối tượng nào? Ai được sửa, xóa, xem lại? | REQ-17, REQ-18, REQ-25, REQ-41 | PV-08, QD-05, PVC-09, PVC-10 |
| LOG-12 | Rủi ro | So giá sách dễ nhầm phiên bản hoặc lẫn giá rao với giá bán. | REQ-07, REQ-09, SH-08 | S12, 1.3 |
| LOG-13 | Phương án | Khi dọn phòng và nhập học lệch nhau, giao ngay, tặng hay gửi tạm? Ai cất giữ đồ? | REQ-26, REQ-30, REQ-31, SH-09 | S06, S07 |
| LOG-14 | Phương án | Chuẩn hóa mẫu rao và cập nhật tin trong nhóm hiện tại hay lập chợ riêng? | REQ-01, REQ-02, REQ-33, REQ-34, SH-03, SH-05, SH-06 | S02, PV-02, PV-04, PVB-10, PVC-10, 1.3 |
| LOG-15 | Mâu thuẫn tiềm ẩn | P01 nêu điều kiện hai bên đồng ý hủy, P03 đề xuất giữ chỗ tự hết hạn. Hết hạn có chấm dứt giao dịch không, nhất là khi đã cọc? | REQ-16, REQ-36, REQ-37, SH-01, SH-02 | PV-07, PVB-08, PVC-08, PVC-10, VX3 |
| LOG-16 | Câu hỏi mở | Người mua muốn xem lịch sử người bán. Ai được xem những dữ liệu nào về các giao dịch trước? | REQ-42, SH-02, SH-12 | PVC-10, S10 |
| LOG-17 | Câu hỏi mở | P01 xếp đề nghị hủy vào phần hai bên tự thỏa thuận, P02 và P03 xếp vào phần xử lý sự cố. Khi nào chợ cần can thiệp vào việc hủy? | REQ-15, REQ-16, REQ-38, SH-01, SH-02, SH-16 | Card sort (4.5), VX3 |
