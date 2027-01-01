# BTH02 — Thành viên B Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Hoàn thành phần rủi ro, dữ liệu và kiểm tra hồ sơ của B (PeterBrr) cho chợ đồ cũ sinh viên.

**Architecture:** Dùng một bảng tính chung từ LOG-02 đến ND4. Mã R liên kết hệ quả với biện pháp và REQ-N. Sau khi giảng viên ký, dùng REQ-v2 và thuật ngữ v2 làm căn cứ cho sơ đồ vấn đề, ER và DFD.

**Tech Stack:** Excel, diagrams.net, Markdown, Git, PowerShell.

**Spec:** [Kế hoạch nhóm](../../../KeHoach_BTH02.md) mục 2–5, [BTH01](../../../BaiThucHanh01_Bai1-4.md) mục 1.3–1.5, 3.4, 4.2–4.5 và sổ chuyển tiếp, [REQ-v1](../../../BTH02/REQ-v1.md) mục 1–4. Đề người dùng cung cấp `Bài thực hành 02 - Đánh giá và đặc tả yêu cầu.pdf` trong Downloads, trang 1–7, 9, 11–13, 16–19.

## Global Constraints

- Chức năng lõi là “giữ chỗ, chốt mua và giao nhận một món đồ”. Hai bên tự thanh toán và giao nhận theo REQ-21.
- A kiểm tra bài của B, B kiểm tra bài của C, C kiểm tra bài của A. B ghi biên bản buổi 1, điều phối buổi 2, kiểm tra sản phẩm buổi 3.
- B làm bảng rủi ro, lưới và Exposure. C làm ba kịch bản, cây rủi ro, tập cắt và đề xuất biện pháp. A giữ ma trận xung đột, thuật ngữ, AHP, REQ-v2, ngữ cảnh và use case.
- Mọi con số phải có nguồn. Tách dữ liệu quan sát, ước lượng có người chịu trách nhiệm và số thử công thức. Không ghi nhận thay cho người chưa xác nhận.
- Giảng viên ký nhận REQ-v2 và LOG-02 trước khi bắt đầu các nhiệm vụ 7–9.
- Mỗi sơ đồ có tiêu đề, phạm vi, mã REQ, ảnh và nguồn chỉnh sửa được. Một người sửa mỗi sơ đồ.
- Hồ sơ nộp đặt tên `BTH02_<Nhóm>_<mô tả>`. Dùng mã nhóm thật khi đóng gói.

---

## Tiến độ ngày 01/01/2027

Đã kiểm tra [bảng tính nháp](../../../BTH02/BTH02_LOG-02_ND2.xlsx) bằng Excel 16. Các bước đánh dấu liên quan tới RRL, DDP và ND4 đã chạy với dữ liệu mô phỏng. Nhóm chưa duyệt các đầu vào này.

| Phần | Kết quả và việc còn mở |
|---|---|
| 1–2 | [Căn cứ](../../../BTH02/ND2-CanCu.md) ghi những điểm cần hỏi P02 và người phát phiếu. Chưa có trả lời. X-01 đến X-08 lấy từ PR #3 tại 058ea65, chờ B và C. |
| 3 | Chờ B rà 24 kết cục, C cung cấp mã bước và cây, nhóm duyệt 6 rủi ro và 6 biện pháp. |
| 4–5 | [Phân tích biện pháp](../../../BTH02/ND3-BienPhap.md) lưu kết quả ban đầu. Đã kiểm tra 64 tổ hợp. Chờ duyệt ước lượng và chuyển REQ-N-01 cho A. |
| 6 | Đã thử 15 cặp, chưa có phiếu thật. Chờ B chấm, A tổng hợp, C đối chiếu và giảng viên ký REQ-v2 cùng LOG-02. |
| 7–10 | Chưa triển khai. Mở lại từ mốc ký, không thay thế REQ-v2 bằng REQ-v1. |

## Phạm vi tệp và cách làm

Đường dẫn tính từ gốc repo. Tại thời điểm lập kế hoạch, nhánh main có bản Excel chưa được Git theo dõi. Nếu làm trên bản clone khác, lấy chính bản nháp từ B trước khi bắt đầu. Không tạo bảng trắng đè lên bản nháp.

| Tệp | Vai trò |
|---|---|
| `BTH02/BTH02_LOG-02_ND2.xlsx` | Sửa tại chỗ. Duy trì một bản chung, hẹn lượt sửa với A và C trước khi ghi. |
| `BTH02/ND2-CanCu.md` | Nguồn, giới hạn, quyết định và kết quả đối chiếu với C |
| `BTH02/ND3-BienPhap.md` | Biện pháp, lý do chọn và REQ-N bàn giao cho A |
| `BTH02/ND6-VanDe.drawio`, `BTH02/ND6-ER.drawio`, `BTH02/ND7-DFD.drawio` | Nguồn do B quản lý. Xuất ảnh theo nhiệm vụ 7–9. |
| `BTH02/ND6-7-DuLieu.md` | Chú thích khung, từ điển dữ liệu và quy tắc biến đổi |
| `BTH02/ND10-KiemTra-B.md` | Kiểm tra chéo, phụ lục và nhật ký đóng gói |

Mỗi ô đánh dấu là một lượt thao tác ngắn. Lặp riêng cho từng mã hoặc từng dòng khi có nhiều mục. Kiểm thử thay đổi dữ liệu trên bản sao rồi bỏ bản sao. Các lệnh commit bên dưới chỉ dùng khi thực thi trên nhánh làm việc đã thống nhất, sau khi kiểm tra `git diff --cached --name-only`. Không tự gửi PR hay nộp bài.

### Task 1: Kiểm chứng nguồn trước buổi 1

**Files:** Tạo `BTH02/ND2-CanCu.md`. Đọc BTH01 mục 4.2–4.4. Kiểm tra trang Căn cứ của `BTH02/BTH02_LOG-02_ND2.xlsx`.

**Interfaces:** Nhận SL-11, SL-12 và thông tin khảo sát. Xuất bảng mã nguồn, đơn vị, tử số, mẫu số, thời gian, người xác nhận, giới hạn và quyền sử dụng.

- [x] Kiểm tra trước khi sửa. Với mỗi tỷ lệ, tìm ngày đầu, ngày cuối và cách P02 biết kết quả. Thiếu bất kỳ mục nào thì đánh dấu chưa xác minh.
- [ ] B hỏi P02 “7 ngày cụ thể là ngày nào? Anh/chị xác định 6 ca hủy trong 40 giao dịch và 4 ca vắng trong 32 cuộc hẹn từ đâu? Có loại ca chưa rõ kết quả, đổi lịch và hủy trước giờ không?”
- [ ] B hỏi người phụ trách form về kênh, thời gian mở và đóng phiếu, số bỏ dở hoặc từ chối nếu biết. Ghi rõ phần chưa biết.
- [ ] Ghi câu trả lời có ngày và nguồn. Nếu P02 không xác minh được, loại hai tỷ lệ khỏi căn cứ tính và bản nộp. Nếu BTH01 đã nộp, ghi đính chính ở BTH02. Nếu chưa nộp, phối hợp A cập nhật mục 4.2–4.4 và xuất lại PDF.
- [x] Đối chiếu Q17 với phép tính 12 + 8 + 7 + 8 + 8 = 43, cộng 8 chưa giao nhận thành 51. Xác nhận 8/43 đo nhận qua người giao hộ, không đo giao nhầm.
- [x] Lưu mốc nguồn.

```powershell
git add -- BTH02/ND2-CanCu.md
git commit -m "docs: ghi căn cứ và giới hạn số liệu BTH02"
```

### Task 2: LOG-02 và nhận diện rủi ro trong buổi 1

**Files:** Sửa `BTH02/BTH02_LOG-02_ND2.xlsx` ở LOG-02, ND2, ND1, Theo dõi, Căn cứ. Đọc `BTH02/ND2-CanCu.md` và [PR #3](https://github.com/nha-blip/se357/pull/3).

**Interfaces:** Nhận REQ-v1, X-01…X-09 của A và kịch bản của C. Xuất R-01…R-12 có loại, phương pháp, nguồn và REQ.

- [x] Kiểm tra 7 cột B5:H5 theo đúng thứ tự Mã, Loại, Mô tả, REQ liên quan, Trạng thái, Quyết định và lý do, Người phụ trách. Ghi lại dòng thiếu dữ liệu hoặc đang dùng trạng thái cũ.
- [ ] Đối chiếu từng X với phiên bản A vừa chốt. Giữ X còn tranh luận ở trạng thái chờ. Ghi quyết định vào LOG-02, giữ lịch họp ở Theo dõi.
- [x] Đọc từng dòng ND2 từ 6 đến 17. Yêu cầu câu “Nếu … thì …”, sản phẩm hoặc tiến trình, REQ và mã nguồn BTH01. Đánh dấu REQ-23, 46, 52 là hoãn.
- [x] Đối chiếu từng giao diện với `SoDoNguCanh_ChoDoCu.png`. Ghi vào ND2-CanCu.md tên giao diện, sự cố, mã R hoặc lý do loại. Đối chiếu mục Boehm về chức năng, giao diện và hiệu năng với R-07, R-10, R-12.
- [ ] Nhờ C đối chiếu ba WHAT-IF nhập sai, trường không phản hồi, hai người chốt đồng thời với bước cụ thể trong kịch bản. Ghi mã bước thật cho R-05, R-11, R-01. Chưa có kịch bản thì giữ trạng thái chờ.
- [x] Kiểm tra mỗi mã R xuất hiện đúng một lần ở LOG-02 B15:B26, mô tả và REQ khớp ND2. Kiểm tra Căn cứ không chứa số liệu bị loại ở nhiệm vụ 1.
- [x] Lưu mốc nhật ký.

```powershell
git add -- BTH02/BTH02_LOG-02_ND2.xlsx BTH02/ND2-CanCu.md
git commit -m "feat: liên kết LOG-02 với nguồn và bảng rủi ro"
```

### Task 3: Xác nhận Exposure và bàn giao cuối buổi 1

**Files:** Sửa `BTH02/BTH02_LOG-02_ND2.xlsx` ở Exposure, ND2, Lưới, Ưu tiên, LOG-02 và `BTH02/ND2-CanCu.md`.

**Interfaces:** Nhận 12 mã R. Xuất danh sách 6 mã đã chốt, mức phơi nhiễm, 3 mã đứng đầu và 5–6 biện pháp có mã CM.

- [x] Kiểm tra trước bằng cách xóa E6 ở Exposure trên bản sao. Ưu tiên phải ngừng hiển thị thứ hạng, Lưới còn 11 mã. Nếu vẫn xếp hạng, sửa kiểm tra dữ liệu trước khi dùng kết quả.
- [ ] Duyệt từng cặp dòng Exposure!6:29 với B. Ghi cơ sở của từng L và S, người ước lượng và ngày duyệt. Ước lượng Codex hiện tại chỉ dùng để thử.
- [x] Duy trì quy ước hai kết cục loại trừ nhau trong một tuần, tổng L ≤ 1. Nếu nhóm đổi cách xác định sự kiện, cập nhật cả phép tính P và ghi chú lưới.
- [x] Kiểm tra G6 bằng công thức dưới, sao chép đến G29. Mỗi mã chiếm hai dòng liền nhau. Kiểm tra ví dụ H6 ở ND2, cặp tiếp theo dùng dòng 8–9. Không sắp xếp riêng bảng hệ quả.

```excel
=IF(AND(COUNT(E6:F6)=2,E6>=0,E6<=1,F6>=1,F6<=10,INT(F6)=F6),E6*F6,"")
=IF(AND(COUNT(Exposure!G6:G7)=2,SUM(Exposure!E6:E7)<=1),ROUND(SUM(Exposure!G6:G7),4),"")
```

- [x] Thử 0,20 × 6 + 0,12 × 9 = 2,28. Thử L bằng 0 hợp lệ, L bằng 1,1 hoặc S bằng 11 phải bị chặn. Xác nhận lưới 3×3 có đủ 12 mã, không trùng, Ưu tiên có 6 mã giảm dần.
- [ ] Trong 30 phút cuối buổi 1, B kiểm tra cây của C có ≥ 3 tầng, AND, OR, tập cắt và điểm hỏng đơn nếu có. Trang Cây R-01 và Cây R-03 chỉ là nháp. Chuyển tham chiếu sang cây C duyệt, giữ lại bản nháp đến khi C xác nhận.
- [ ] Ghi vào LOG-02 sáu mã đã duyệt và 5–6 biện pháp. Nếu thứ tự thay đổi, yêu cầu đối chiếu lại mã trước ND3. Không gắn chi phí cố định vào hàng xếp hạng động.
- [ ] Lưu mốc ND2 và chuyển A kiểm tra.

```powershell
git add -- BTH02/BTH02_LOG-02_ND2.xlsx BTH02/ND2-CanCu.md
git commit -m "feat: kiểm tra Exposure và chốt đầu vào ND3"
```

### Task 4: RRL đầu buổi 2

**Files:** Sửa `BTH02/BTH02_LOG-02_ND2.xlsx` trang ND3, tạo `BTH02/ND3-BienPhap.md`.

**Interfaces:** Nhận ba mã R đầu bảng đã duyệt. Xuất sáu cặp R–CM kèm chiến thuật, Exposure sau, người-giờ và RRL.

- [x] Thử đổi hạng trên bản sao. Ghi nhận lỗi nếu mã tự đổi trong khi chi phí vẫn giữ nguyên. Giữ bảng xem nhanh B6:H8, chuyển nhập liệu sang bảng có mã cố định.
- [x] Lập B12:J18 theo thứ tự R, CM, chiến thuật, Exp trước, Exp sau, người-giờ, RRL, căn cứ, mô tả. Mỗi R có hai phương án. Một CM có thể dùng cho nhiều R nhưng chỉ tính chi phí một lần trong DDP.
- [x] Ghi chiến thuật cho từng CM theo trang 4. Ghi cách ước tính Exp sau và chi phí vào ND3-BienPhap.md. Ví dụ cho R-03 là nhắc phản hồi và chuyển xử lý khi quá hạn.
- [x] Nhập vào E13 và H13, kéo đến dòng 18.

```excel
=IF(COUNTIF(ND2!$B$6:$B$17,B13)=1,INDEX(ND2!$H$6:$H$17,MATCH(B13,ND2!$B$6:$B$17,0)),"")
=IF(AND(COUNT(E13:G13)=3,G13>0,F13>=0),(E13-F13)/G13,"")
```

- [x] Thử 2,6 trước, 1 sau, 10 người-giờ cho 0,16. Chi phí 0 để trống kết quả. Đổi thứ hạng trên bản sao, xác nhận cặp R–CM không đổi. Ghi biện pháp có RRL tốt hơn cho từng R.
- [x] Lưu mốc RRL.

```powershell
git add -- BTH02/BTH02_LOG-02_ND2.xlsx BTH02/ND3-BienPhap.md
git commit -m "feat: so sánh RRL theo từng mã rủi ro"
```

### Task 5: DDP, ngân sách và REQ mới

**Files:** Thêm DDP và Tổ hợp vào `BTH02/BTH02_LOG-02_ND2.xlsx`, cập nhật LOG-02 và `BTH02/ND3-BienPhap.md`.

**Interfaces:** Nhận sáu R và 5–6 CM duy nhất. Xuất phương án khả thi tốt nhất và ít nhất một REQ-N có nguồn R.

- [x] Thử trước bằng hai biện pháp cùng giảm 50% một rủi ro. Kết quả gộp phải là 75%. Loại công thức cộng thẳng cho ra 100%.
- [x] DDP!D4:G4 đặt MT-01…MT-04, D5:G5 đặt trọng số. B7:B12 ghi sáu mã R cố định, C lấy P từ ND2 bằng mã. D7:G12 nhập Impact. Ghi người ước lượng và căn cứ cho từng hàng vào ND3-BienPhap.md.
- [x] Tại C7, H7 và D13 nhập lần lượt ba công thức. Kéo C7 và H7 xuống dòng 12, D13 sang G13. H là Severity của DDP, khác thang điểm hệ quả ND2.

```excel
=INDEX(ND2!$E$6:$E$17,MATCH(B7,ND2!$B$6:$B$17,0))
=C7*SUMPRODUCT(D7:G7,$D$5:$G$5)
=D5*SUMPRODUCT(D7:D12,$C$7:$C$12)
```

- [x] DDP!B17:B22 đặt CM, C đặt chi phí người-giờ. D16:I16 đặt mã theo B7:B12, D15:I15 liên kết Severity tương ứng. D17:I22 nhập Reduction. J17 nhập `=SUMPRODUCT(D17:I17,$D$15:$I$15)` và kéo xuống. C24 nhập `=60%*SUM(C17:C22)`. Nếu chỉ có 5 CM, bỏ trống dòng 22 và chỉ xét 32 tổ hợp.
- [x] Tổ hợp!B6:B69 nhập 0 đến 63, C:H là cờ chọn, I là chi phí, J:O là giảm gộp cho từng R, P là hiệu quả hợp lệ. Với 5 CM chỉ dùng dòng 6–37, cờ H luôn bằng 0. C4:H4 liên kết từng chi phí DDP!C17:C22 theo thứ tự CM.
- [x] Nhập lần lượt C6, I6, J6 và P6. Kéo C6 ngang đến H6, J6 ngang đến O6, sau đó kéo cả hàng công thức xuống hết danh sách.

```excel
=MOD(INT($B6/2^(COLUMN()-COLUMN($C$6))),2)
=SUMPRODUCT(C6:H6,$C$4:$H$4)
=1-PRODUCT(1-$C6*DDP!D$17,1-$D6*DDP!D$18,1-$E6*DDP!D$19,1-$F6*DDP!D$20,1-$G6*DDP!D$21,1-$H6*DDP!D$22)
=IF(I6<=DDP!$C$24,SUMPRODUCT(J6:O6,DDP!$D$15:$I$15),"")
```

- [x] Kiểm tra đủ 24 Impact, 30 hoặc 36 Reduction, tất cả trong [0,1], trọng số tổng 1, mọi CM có chi phí dương. So sánh SUM(H7:H12) với SUM(D13:G13) trên DDP, sai lệch dưới 0,000001. Chưa đủ đầu vào thì chưa chọn tập.
- [x] Đặt Tổ hợp!P3 bằng `=MAX(P6:P69)`. Lọc các dòng bằng P3, chọn chi phí thấp nhất nếu hòa. Kiểm tra tổ hợp rỗng bằng 0, tổ hợp vượt ngân sách có P trống và ca giảm gộp 75% đạt.
- [ ] Ghi tập CM chọn, chi phí, hiệu quả và lý do vào LOG-02. Viết REQ-N-01 theo hành vi đã chọn, gắn R và CM thật. Ví dụ nếu chọn nhắc hủy, chợ gửi nhắc cho bên chưa phản hồi trước hạn trả lời. Chuyển A quyết định trong REQ-v2.
- [x] Lưu mốc DDP.

```powershell
git add -- BTH02/BTH02_LOG-02_ND2.xlsx BTH02/ND3-BienPhap.md
git commit -m "feat: chọn biện pháp DDP trong ngân sách 60 phần trăm"
```

### Task 6: ND4 và mốc ký

**Files:** Sửa `BTH02/BTH02_LOG-02_ND2.xlsx` ở ND4 và LOG-02. Đọc REQ-v2 do A bàn giao.

**Interfaces:** Nhận 6–8 REQ chức năng. Xuất lựa chọn cá nhân của B và trạng thái ký thực tế.

- [x] Kiểm tra ND4 đủ n(n−1)/2 cặp khác nhau, tương ứng 15, 21 hoặc 28. Phát hiện cả cặp đảo chiều trùng.
- [ ] Mỗi dòng B:G ghi B, mã trái, mã phải, tỷ số giá trị, tỷ số chi phí, căn cứ. Dùng 1, 3, 5, 7, 9 hoặc nghịch đảo. Kiểm tra cặp 3 và 1/3 nhân bằng 1.
- [ ] Đưa A tổng hợp. Kiểm tra CR ≤ 0,1, ghi các so sánh phải sửa và lý do. Đối chiếu phương án của C, mức ưu tiên của A và liên kết REQ-N với LOG-02.
- [ ] Nếu còn xung đột mạnh chưa giải quyết hoặc thiếu chữ ký, ghi việc còn mở và dừng trước nhiệm vụ 7. Khi giảng viên ký cả hai tài liệu, ghi ngày, phiên bản và nơi lưu bằng chứng thực tế.
- [x] Lưu mốc buổi 2.

```powershell
git add -- BTH02/BTH02_LOG-02_ND2.xlsx
git commit -m "docs: ghi so sánh cặp của B và kết quả kiểm tra buổi 2"
```

### Task 7: Chốt dữ liệu ER trước buổi 3

**Files:** Tạo `BTH02/ND6-7-DuLieu.md`, `BTH02/ND6-ER.drawio`, `BTH02/ND6-ER.png`.

**Interfaces:** Nhận REQ-v2 đã ký và thuật ngữ v2 của A. Xuất danh sách thực thể, thuộc tính và quan hệ cho A, C.

- [ ] Đối chiếu tên với thuật ngữ v2. Thử phân biệt tài khoản, tin đăng, đề nghị mua, giao dịch, đề nghị hủy, báo cáo vi phạm với thuộc tính giá, hạn giữ chỗ. Chỉ giữ những thực thể có căn cứ.
- [ ] Ghi mỗi thực thể trên một dòng gồm định danh, thuộc tính, khi tạo, khi kết thúc và REQ. Chốt tên với A và C trước buổi 3.
- [ ] Vẽ ≥ 6 thực thể, ≥ 6 quan hệ có tên động từ, vai trò và min..max hai đầu. Kiểm tra hai giả thuyết với REQ-v2, mỗi tin thuộc một người bán, mỗi đề nghị mua gắn đúng một tin.
- [ ] Thêm quan hệ có thuộc tính riêng hoặc quan hệ ba ngôi. Dùng chuyên biệt hóa Tin đăng thành Tin bán, Tin đổi, Tin tặng nếu REQ-30 còn hiệu lực. Ghi rõ thuộc tính kế thừa.
- [ ] Thử đặt một đề nghị mua không gắn tin và một tin có hai người bán. Nếu trái quy tắc đã duyệt mà sơ đồ vẫn cho phép, sửa bội số. Xuất PNG và mở lại nguồn để kiểm tra nhãn.
- [ ] Lưu mốc ER.

```powershell
git add -- BTH02/ND6-7-DuLieu.md BTH02/ND6-ER.drawio BTH02/ND6-ER.png
git commit -m "docs: mô hình ER và ràng buộc giao dịch"
```

### Task 8: Sơ đồ vấn đề trong buổi 3

**Files:** Tạo `BTH02/ND6-VanDe.drawio`, `BTH02/ND6-VanDe.png`. Sửa `BTH02/ND6-7-DuLieu.md`.

**Interfaces:** Nhận thuật ngữ đã chốt và ngữ cảnh của A. Xuất danh mục hiện tượng dùng chung, bên điều khiển và REQ.

- [ ] Thử lần theo một lượt giữ chỗ đến giao nhận. Đánh dấu hiện tượng chưa rõ bên điều khiển, nhất là trả tiền và nhận đồ.
- [ ] Vẽ máy Chợ, người mua, người bán và miền liên quan. Ghi từng giao diện theo dạng “Người bán ! xác nhận chốt”, “Chợ ! thông báo kết quả”. Tách hành vi ngoài đời khỏi dữ liệu ghi nhận.
- [ ] Vẽ yêu cầu hình bầu dục, nối nét đứt đến miền bị ràng buộc hoặc tham chiếu. Đặt khung chuẩn hành vi ra lệnh bên cạnh nếu phù hợp. Ghi 2–3 điểm khác về hai bên tham gia, hết hạn tự động và thanh toán ngoài chợ.
- [ ] Đối chiếu mọi cạnh với danh mục. Không cạnh nào thiếu hiện tượng hoặc bên điều khiển. Xuất ảnh, mở lại và kiểm tra nét đứt.
- [ ] Lưu mốc sơ đồ vấn đề.

```powershell
git add -- BTH02/ND6-VanDe.drawio BTH02/ND6-VanDe.png BTH02/ND6-7-DuLieu.md
git commit -m "docs: mô tả vấn đề giữ chỗ và giao nhận"
```

### Task 9: DFD và góp ý tại lớp

**Files:** Tạo `BTH02/ND7-DFD.drawio` gồm hai trang, `BTH02/ND7-DFD0.png`, `BTH02/ND7-DFD1.png`. Sửa `BTH02/ND6-7-DuLieu.md`.

**Interfaces:** Nhận ER và phạm vi ngữ cảnh. Xuất bảng nguồn, tên dữ liệu, đích, tiến trình, quy tắc, thực thể, REQ.

- [ ] Lập bảng luồng trước khi vẽ. Thử truy dữ liệu đề nghị mua, xác nhận chốt, đề nghị hủy, mốc nhận tiền và mốc nhận đồ về ER. Đánh dấu dữ liệu chưa có nơi lưu.
- [ ] Vẽ mức 0 với một tiến trình và các luồng vào ra có tên dữ liệu. Đối chiếu tác nhân với A.
- [ ] Vẽ mức 1 gồm 4–7 tiến trình. Dự kiến tiếp nhận đề nghị, giữ chỗ, chốt mua, xử lý hủy và ghi nhận bàn giao. Thêm kho theo ER.
- [ ] Ghi một quy tắc đầu vào, điều kiện và đầu ra cho mỗi tiến trình. Ví dụ khi người bán xác nhận đề nghị hợp lệ và tin còn khả dụng, ghi giao dịch rồi phát thông báo chốt.
- [ ] So sánh tập luồng ngoài ở hai mức theo tác nhân, chiều và tên. Chênh lệch phải rỗng. Kiểm từng kho có đọc và ghi, từng tiến trình có vào và ra. Xuất hai ảnh riêng.
- [ ] Xin góp ý tại lớp, ưu tiên ER và event trace của C. Ghi ý kiến thực tế và người xử lý vào phần kiểm tra của B.
- [ ] Lưu mốc DFD.

```powershell
git add -- BTH02/ND7-DFD.drawio BTH02/ND7-DFD0.png BTH02/ND7-DFD1.png BTH02/ND6-7-DuLieu.md
git commit -m "docs: cân bằng luồng DFD mức 0 và 1"
```

### Task 10: Kiểm tra chéo và đóng gói trong tuần ngoài lớp

**Files:** Tạo `BTH02/ND10-KiemTra-B.md`. Đọc các nguồn và ảnh nhiệm vụ 7–9, `BTH02/BTH02_LOG-02_ND2.xlsx` và hồ sơ nhóm bàn giao.

**Interfaces:** Nhận bản cuối của A, B, C. Xuất bảng kiểm, phụ lục, nhận xét và danh mục năm phần nộp.

- [ ] Ngày 1–2, mở từng nguồn draw.io và ảnh tương ứng. Với mỗi góp ý, ghi mã sơ đồ, trước, sau và kết quả kiểm tra. Xuất lại ảnh nếu nguồn thay đổi.
- [ ] Ngày 3, kiểm tra bài C. Lần từng sự kiện chính và ngoại lệ qua trạng thái trước, điều kiện chuyển, trạng thái sau, thuộc tính ER và mã REQ. Thử hết hạn sau khi chốt, hủy khi có cọc và nhận đồ trước khi xác nhận tiền.
- [ ] Ngày 4–5, ghép LOG-02, DDP, AHP vào phụ lục RD cùng nhóm. Đối chiếu một chuỗi từ BTH01 qua REQ, R, CM, REQ-N tới sơ đồ. Ghi mọi liên kết đứt vào bảng kiểm.
- [ ] Ngày 6, cùng nhóm tổng hợp ít nhất 3 lỗi nhất quán thật có bằng chứng trước và sau. B sửa phần mình. Viết khoảng 150 từ về ký hiệu giúp nhóm trao đổi hiệu quả và quy tắc thời gian hoặc tiền cọc cần đặc tả chặt hơn.
- [ ] Ngày 7, thử mở hồ sơ từ thư mục đóng gói riêng. Đổi một L trên bản sao, kiểm tra Exposure và xếp hạng. Đổi một chi phí, kiểm tra ngân sách và tập khả thi. Không lưu số thử vào bản nộp.
- [ ] Kiểm đủ năm phần theo trang 17 gồm bảng tính sống, REQ-v2 và LOG-02, ảnh sơ đồ kèm nguồn, RD kèm bảng kiểm, slide tối đa 8 trang kèm nhật ký từng người. Ghi tên thật của từng tệp và tình trạng mở được. B phụ trách nộp khi nhóm chốt.
- [ ] Lưu mốc kiểm tra và ghi riêng các sửa đổi sơ đồ thực tế bằng đúng đường dẫn đã liệt kê ở nhiệm vụ 7–9.

```powershell
git add -- BTH02/ND10-KiemTra-B.md
git commit -m "docs: kiểm tra chéo và đối chiếu hồ sơ BTH02"
```
