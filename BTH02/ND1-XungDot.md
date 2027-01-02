# BTH02 – ND1: Xung đột giữa các yêu cầu

A đã đồng ý các cách giải quyết ngày 01/01/2027, chờ B và C duyệt. Yêu cầu lấy từ [REQ-v1](REQ-v1.md), thuật ngữ theo [bảng thuật ngữ v2](ThuatNgu-v2.md). Khi B tạo xong bảng tính LOG-02 thì chép phần 3 và phần 4 vào đó.

**Kết quả:** 15 yêu cầu, 105 cặp, tìm được **9 xung đột**: 1 mạnh, 6 yếu, 2 thuật ngữ. X-09 đã giải quyết. Tám xung đột còn lại mới có cách giải quyết đề xuất.

## 1. Ma trận tương tác

Ký hiệu: **×** xung đột, **+** hỗ trợ, **–** không liên quan, **?** chưa rõ khi xét lần đầu, đã trả lời ở phần 2. Chỉ điền nửa trên đường chéo.

| REQ | 13 | 15 | 16 | 17 | 20 | 22 | 24 | 32 | 35 | 37 | 41 | 42 | 45 | 56 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **12** | – | – | **×** | – | – | – | **×** | – | **×** | + | – | – | – | – |
| **13** |  | – | + | – | – | – | + | – | – | ? | – | – | – | – |
| **15** |  |  | + | – | – | – | – | – | – | – | – | – | – | – |
| **16** |  |  |  | – | – | – | ? | – | – | **×** | – | – | **×** | ? |
| **17** |  |  |  |  | – | – | – | – | – | – | **×** | ? | – | – |
| **20** |  |  |  |  |  | **×** | – | – | – | – | – | – | – | – |
| **22** |  |  |  |  |  |  | – | – | – | – | – | – | – | + |
| **24** |  |  |  |  |  |  |  | – | ? | ? | – | – | – | – |
| **32** |  |  |  |  |  |  |  |  | – | – | – | **×** | – | – |
| **35** |  |  |  |  |  |  |  |  |  | + | – | – | – | ? |
| **37** |  |  |  |  |  |  |  |  |  |  | – | – | – | – |
| **41** |  |  |  |  |  |  |  |  |  |  |  | + | – | – |
| **42** |  |  |  |  |  |  |  |  |  |  |  |  | – | – |
| **45** |  |  |  |  |  |  |  |  |  |  |  |  |  | **×** |

Số ô: 9 ô ×, 7 ô +, 7 ô ?, 82 ô –.

| REQ | Nội dung rút gọn | REQ | Nội dung rút gọn | REQ | Nội dung rút gọn |
|---|---|---|---|---|---|
| 12 | Người bán chọn người mua | 20 | Duyệt trước khi công khai | 37 | Giữ chỗ tự hết hạn |
| 13 | Nhận biết lúc chốt mua | 22 | Chuyển tin đáng ngờ cho người duyệt | 41 | Xem đánh giá người bán |
| 15 | Chuyển đề nghị hủy, báo kết quả | 24 | Khóa tin khi có người chốt đầu tiên | 42 | Xem lịch sử người bán |
| 16 | Hủy khi hai bên đồng ý | 32 | Không lộ thông tin liên hệ | 45 | Kiểm tra đồ trước khi trả tiền |
| 17 | Đánh giá món đồ | 35 | Giữ chỗ có hạn | 56 | Công khai yêu cầu đặt cọc |

**Các ô hỗ trợ (+)**

| Cặp | Vì sao |
|---|---|
| REQ-12, REQ-37 | Hết hạn giữ chỗ thì người bán được chọn người khác. |
| REQ-13, REQ-16 | Biết đã chốt mua thì mới biết việc hủy cần hai bên đồng ý. |
| REQ-13, REQ-24 | Biết lúc chốt mua thì mới khóa tin đúng lúc. |
| REQ-15, REQ-16 | Đề nghị hủy là bước đầu để hai bên đồng ý. |
| REQ-22, REQ-56 | Yêu cầu cọc là một dấu hiệu cần xét kỹ (PVB-05). |
| REQ-35, REQ-37 | Hạn giữ chỗ chỉ có tác dụng khi hết hạn thì tự kết thúc. |
| REQ-41, REQ-42 | Cùng giúp người mua xét uy tín người bán. |

## 2. Trả lời các ô chưa rõ (?)

| Cặp | Câu hỏi | Kết luận |
|---|---|---|
| REQ-13, REQ-37 | Đã chốt mua thì hạn giữ chỗ còn hiệu lực không? | Không. Xử lý cùng X-03. |
| REQ-16, REQ-24 | Hủy xong thì tin đã khóa có mở lại không? | Không tự mở. Hủy thông thường thì người bán chọn mở bán lại. Hủy vì đồ khác mô tả thì tin phải được kiểm tra trước (phần 5). |
| REQ-16, REQ-56 | Hủy khi đã cọc thì tiền cọc xử lý thế nào? | Chợ không giữ tiền (REQ-21) và P02 không thể buộc hoàn tiền (PVB-06). Không phải xung đột giữa hai REQ mà là rủi ro, chuyển cho B ở ND2. |
| REQ-17, REQ-42 | Đánh giá có nằm trong lịch sử giao dịch không? | Không. Tách thành hai khái niệm trong thuật ngữ v2. Hai yêu cầu không xung đột. |
| REQ-24, REQ-35 | Khóa tin và giữ chỗ có phải là một không? | Không. Giữ chỗ diễn ra trước khi chốt mua, khóa tin diễn ra sau. Hai yêu cầu không xung đột. |
| REQ-24, REQ-37 | Hết hạn giữ chỗ có mở khóa tin không? | Không. Tin chỉ khóa khi đã chốt mua, lúc đó hạn giữ chỗ không còn áp dụng. Xử lý cùng X-03. |
| REQ-35, REQ-56 | Giữ chỗ có bắt buộc đặt cọc không? | Không. Cả ba người làm card sort đều tách giữ chỗ với đặt cọc. Hai yêu cầu không xung đột. |

## 3. Bảng xung đột

| Mã | Loại | Mô tả | REQ liên quan | Điều kiện biên | Bằng chứng |
|---|---|---|---|---|---|
| X-01 | **Mạnh**, giữa người bán và người mua | Ai quyết định người được mua? REQ-12 để người bán tự chọn. REQ-24, theo luồng chốt mua ở S05, dành quyền mua cho người bấm chốt đầu tiên mà không cần người bán phê duyệt. Hai quy tắc này không thể cùng áp dụng cho một món đồ. | REQ-12, REQ-24 | Không có | PV-05, QD-04, S05 (FR-09, UC-03). Q10: 12/51 người muốn người bán tự chọn, 10/51 người muốn ưu tiên người xác nhận mua đầu tiên (bảng 8.1, LOG-01) |
| X-02 | Yếu, giữa người bán và người mua | Người bán đang giữ chỗ cho một người nhưng vẫn có quyền chọn người khác. | REQ-12, REQ-35 | Trong hạn giữ chỗ có người khác trả giá cao hơn hoặc đến lấy sớm hơn | PVC-06: người bán bán cho người đến lấy sớm hơn dù đã hẹn với P03 |
| X-03 | Yếu | Hủy cần hai bên đồng ý, còn giữ chỗ thì tự kết thúc mà không cần ai đồng ý. | REQ-16, REQ-37 | Hạn giữ chỗ hết sau khi hai bên đã chốt mua | PV-07, PVC-08, PVC-10 (LOG-15) |
| X-04 | Yếu | Người bán muốn chọn người mua khác nhưng giao dịch cũ chưa hủy được vì thiếu sự đồng ý. | REQ-12, REQ-16 | Đã chốt mua, một bên đề nghị hủy mà bên kia im lặng hoặc từ chối | PVB-08, PVC-08. Q15: 12/19 người từng đề nghị hủy bị từ chối (BTH01/LOG-02) |
| X-05 | Yếu, giữa người bán và người mua | Người mua được kiểm tra đồ trước khi trả tiền, nhưng muốn thôi mua thì vẫn phải chờ người bán đồng ý. | REQ-16, REQ-45 | Khi kiểm tra thấy đồ khác mô tả | PVC-07. Q20: 17 người ngại đồ không như mô tả hoặc có lỗi |
| X-06 | Yếu, giữa người bán và người mua | Người mua muốn xem đồ rồi mới trả tiền, còn người bán có thể đòi cọc trước. Riêng việc công khai yêu cầu cọc không gây xung đột. | REQ-45, REQ-56 | Người bán bắt buộc cọc trước khi cho xem đồ, và "trả tiền" được hiểu gồm cả tiền cọc | PVB-04, PVC-07, PVC-BS-01. Q18: trong 23 người đã liên hệ người bán, 8 người có đề nghị cọc nhưng chưa đặt và 5 người đã đặt (bảng 8.2, LOG-09) |
| X-07 | Yếu, giữa người bán và người mua | Người mua muốn xem lịch sử giao dịch của người bán, nhưng lịch sử có thể làm lộ thông tin cá nhân. | REQ-32, REQ-42 | Lịch sử hiển thị tên người mua cũ, thông tin liên hệ hoặc nơi hẹn | PVC-05, PVC-10, S10 Điều 3 (LOG-16) |
| X-08 | Thuật ngữ, cùng tên khác nghĩa | "Đánh giá" ở REQ-17 là về món đồ, ở REQ-41 là về người bán. | REQ-17, REQ-41 | – | PV-08, PVC-09, card sort thẻ 18 (LOG-11) |
| X-09 | Thuật ngữ, cùng tên khác nghĩa | "Duyệt" ở REQ-20 có thể hiểu là người duyệt từng tin, ở REQ-22 thì máy kiểm tra trước. | REQ-20, REQ-22 | – | PV-10, QD-02, PV-BS-02 (LOG-04) |

**Vì sao X-01 là mạnh.** Tài liệu S05 quy định ở FR-09: "Người đầu tiên chốt mua thành công được quyền mua; hệ thống ghi nhận giao dịch và khóa tin ngay, không yêu cầu người bán phê duyệt". Luồng chính của UC-03 cũng vậy: người mua chọn "Chốt mua", hệ thống tạo giao dịch và khóa tin, sau đó mới báo cho người bán. Người bán không có bước nào để chọn, nên REQ-12 không thể thỏa, kể cả khi chỉ có một người mua.

**Giới hạn của căn cứ này.** S05 là dự án mẫu của sinh viên, cụ thể hóa đề xuất QD-04 của P01. Câu chữ của REQ-24 không nói rõ ai xác nhận, nên X-01 chỉ mạnh khi hiểu REQ-24 theo S05. Với nghĩa mới của "chốt mua" (thuật ngữ 10), hai yêu cầu cùng thỏa được.

## 4. Cách giải quyết

| Mã | Cách giải quyết | Quyết định đề xuất | Lý do | Trạng thái | Phụ trách |
|---|---|---|---|---|---|
| X-01 | Phương án thứ ba | Người mua gửi đề nghị mua, người bán chọn và xác nhận. Lúc người bán xác nhận mới là chốt mua, và tin khóa ngay lúc đó. | Người bán vẫn tự chọn. Người được chọn có quyền mua chắc chắn. Trạng thái tin chính xác hơn (REQ-54). | A đồng ý, chờ B và C | A |
| X-02 | Tách theo thời gian | Người bán tự chọn khi chưa giữ chỗ cho ai. Trong hạn giữ chỗ, không giữ chỗ hoặc chốt mua với người khác. | Tránh cho người mua đi lại vô ích như P03. Giảm thiệt hại (MT-04). Người bán chỉ phải chờ đến hết hạn. | A đồng ý, chờ B và C | A |
| X-03 | Tách theo thời gian | Hạn giữ chỗ chỉ áp dụng trước khi chốt mua. Chốt mua rồi thì chỉ kết thúc bằng hoàn tất hoặc hủy. | Hai quy tắc không còn áp dụng cùng lúc. Cả hai bên đều biết giao dịch đang ở bước nào (REQ-54). | A đồng ý, chờ B và C | A |
| X-04 | Tách theo ngữ cảnh | Đề nghị hủy có hạn trả lời. Hết hạn mà bên kia im lặng: **chưa trao tiền hoặc đồ** (hai bên đã xác nhận chưa cọc, chưa bên nào báo đã trao hoặc nhận tiền, đồ) thì giao dịch tự hủy, còn lại thì chuyển người kiểm duyệt xác minh. Bên kia từ chối thì giao dịch giữ nguyên và có thể gửi báo cáo vi phạm. Tình trạng cọc xác định theo phần 5. | Giúp bán kịp lúc (MT-01), vẫn bảo vệ người đã cọc. Tự hủy khi hết hạn là **đề xuất của nhóm**. PVB-08 chỉ cho biết nhóm của P02 chưa có hạn chờ chung và người ta thường tự tìm người khác sau một thời gian. | Đã sửa theo B. A đồng ý, chờ B và C | A |
| X-05 | Tách theo ngữ cảnh | Nếu kiểm tra thấy đồ khác mô tả, người mua được dừng giao dịch ngay mà không cần người bán đồng ý. **Quy tắc này ưu tiên hơn X-04**: người bán bác lý do thì giao dịch vẫn đã hủy. Tiền cọc và việc mở bán lại được xử lý riêng theo phần 5. | Giảm thiệt hại cho người mua (MT-04). Lý do và bằng chứng được ghi lại để người kiểm duyệt xem xét. Dừng giao dịch **không bảo đảm được hoàn cọc**, vì chợ không giữ tiền (REQ-21, PVB-06). | Đã sửa theo B. A đồng ý, chờ B và C | A |
| X-06 | Tách theo ngữ cảnh, làm rõ từ ngữ | "Trả tiền" ở REQ-45 là thanh toán đủ, không gồm tiền cọc. Món có giá **dưới 300.000 đồng** thì tin không được ghi yêu cầu cọc. **Từ 300.000 đồng trở lên** thì người bán được yêu cầu cọc, không bắt buộc, và phải ghi trên tin. | Món rẻ thì người mua không gặp rủi ro mất cọc, món đắt thì người bán có bảo đảm. Rủi ro mất cọc với món đắt chưa hết, chuyển sang ND2. | A đồng ý, chờ B và C. Ngưỡng lấy từ trả lời bổ sung của P03 (PVC-BS-01) | A |
| X-07 | Phương án thứ ba | Lịch sử chỉ hiện số liệu tổng hợp: số giao dịch hoàn tất, số giao dịch bị hủy và thời gian tham gia. Không hiện người mua cũ, thông tin liên hệ hay nơi hẹn. | Giữ được yêu cầu riêng tư (REQ-32) mà người mua vẫn có căn cứ xét uy tín. | A đồng ý, chờ B và C | A |
| X-08 | Mục từ chuẩn | Tách thành "Đánh giá món đồ" (18) và "Đánh giá người bán" (27). Sau khi nhận đồ, người mua đánh giá cả hai trong một lần. | Một tên cho một khái niệm. REQ-41 có dữ liệu để hiển thị. | A đồng ý, chờ B và C | A |
| X-09 | Mục từ chuẩn | Tách thành "Kiểm tra tự động" (26) và "Kiểm duyệt" (22). "Duyệt" gồm cả hai. | P01 chấp nhận máy kiểm tra trước. Chỉ tin đáng ngờ mới phải chờ người, nên giảm thời gian chờ (REQ-53). | Đã giải quyết | A |

## 5. Quy tắc bổ sung cho việc hủy

Các quy tắc này là đề xuất của nhóm, A đã đồng ý, chờ B và C. Dùng cho bảng quyết định ở ND5 và máy trạng thái ở ND9.

**Xác định tình trạng cọc.** Hai bên xác nhận có cọc hay không ngay lúc chốt mua: người mua khai khi gửi đề nghị mua, người bán xác nhận khi chốt. Phải làm ở bước này vì đến lúc hủy, một bên có thể đã im lặng và không xác nhận được nữa. Nếu chuyển cọc sau khi chốt mua, người mua báo đã chuyển và người bán xác nhận đã nhận.

| Tình trạng cọc | Khi nào | Nếu hết hạn trả lời đề nghị hủy |
|---|---|---|
| Chưa cọc | Cả hai bên đã xác nhận không có cọc, và sau đó không bên nào báo có cọc. | Giao dịch tự hủy, nếu cũng chưa bên nào báo đã trao hoặc nhận tiền, đồ. Chỉ cần một bên báo thì chuyển người kiểm duyệt xác minh |
| Đã cọc | Người mua báo đã chuyển và người bán xác nhận đã nhận. | Không tự hủy. Chuyển người kiểm duyệt xác minh |
| Chưa rõ | Mọi trường hợp còn lại: thiếu xác nhận của một bên, hoặc hai bên khai khác nhau. | Không tự hủy. Chuyển người kiểm duyệt xác minh |

Tin có yêu cầu cọc (REQ-56) chỉ cho biết điều kiện của người bán, không chứng minh người mua đã cọc.

**Rủi ro còn lại, chuyển sang ND2:** hai bên đã xác nhận chưa cọc, sau đó người mua chuyển cọc ngoài chợ mà không ai báo. Giao dịch vẫn có thể tự hủy. Khi đó người mua gửi báo cáo vi phạm kèm biên lai.

**Khi người mua dừng vì đồ khác mô tả (X-05)**

1. Chỉ áp dụng khi người mua đang kiểm tra đồ và chưa thanh toán đủ. Người đã trả đủ tiền trước khi nhận (5/32 người ở Q12) thì gửi báo cáo vi phạm.
2. Người mua ghi lý do và gửi ảnh chỗ khác mô tả. Giao dịch chuyển sang "Đã hủy" với lý do "khác mô tả".
3. Người bán nhận thông báo kèm lý do và được phản hồi. Phản hồi không khôi phục giao dịch.
4. Sau khi hủy, chợ xử lý theo phản hồi của hai bên. Bước này áp dụng cho mọi giao dịch đã hủy, không chỉ X-05 (ND5, bảng 3.4):

| Tình huống | Xử lý |
|---|---|
| Người bán đồng ý lý do, và không có cọc hoặc hai bên xác nhận đã hoàn cọc | Kết thúc, không mở tranh chấp |
| Chưa đủ xác nhận của hai bên: người bán không phản hồi, tình trạng cọc chưa rõ, hoặc mới có một bên xác nhận đã hoàn cọc | Người kiểm duyệt xác minh. Chỉ mở tranh chấp nếu lộ ra bất đồng |
| Hai bên bất đồng về lý do hủy hoặc việc hoàn cọc | Mở tranh chấp |

Với X-05, giao dịch đã hủy rồi nên xác minh và tranh chấp không đổi trạng thái của nó. Với X-04, giao dịch ở trạng thái "Chờ xác minh" cho đến khi người kiểm duyệt xử lý xong.

**Mở bán lại sau khi hủy**

| Trường hợp | Điều kiện để tin hiển thị lại |
|---|---|
| Hủy thông thường, tin còn hợp lệ | Người bán chọn mở bán lại. Chợ không tự mở (S05, FR-15). |
| Hủy vì đồ khác mô tả | Người bán sửa tin, sau đó người kiểm duyệt kiểm tra |
| Tin đang bị ẩn vì vi phạm | Không mở cho đến khi người kiểm duyệt xử lý xong |

**Hạn trả lời đề nghị hủy.** Mốc bắt đầu đề xuất là lúc thông báo đề nghị hủy được gửi cho bên còn lại. Mốc này và số giờ cụ thể được chốt ở ND5.

## 6. Yêu cầu cần sửa khi lập REQ-v2

Chưa sửa vào REQ-v1. Chỉ sửa khi nhóm duyệt phần 4.

| REQ | Nội dung đề xuất | Từ |
|---|---|---|
| REQ-12 | Khi nhiều người đề nghị mua, người bán tự chọn người mua, trừ khi món đồ đang được giữ chỗ. | X-01, X-02 |
| REQ-13 | Giao dịch được chốt mua khi người bán xác nhận đề nghị mua, và cả hai bên được báo ngay lúc đó. | X-01 |
| REQ-16 | Giao dịch đã chốt mua được hủy khi hai bên đồng ý, trừ các trường hợp ghi trong bảng quyết định về hủy (ND5). | X-04, X-05 |
| REQ-17 | Sau khi nhận đồ, người mua đánh giá món đồ và người bán, tối đa một lần cho mỗi giao dịch. | X-08 |
| REQ-24 | Chợ khóa tin khi giao dịch được chốt mua và giữ khóa cho đến khi tin đủ điều kiện mở bán lại. | X-01, X-05, ô 16–24 |
| REQ-29 | Chợ ghi riêng tình trạng cọc, mốc nhận đủ tiền và mốc nhận đồ theo xác nhận của hai bên. | X-04 |
| REQ-37 | Việc giữ chỗ chưa chốt mua tự kết thúc khi hết hạn. | X-03 |
| REQ-42 | Người mua xem số liệu tổng hợp về các giao dịch trước của người bán. | X-07 |
| REQ-45 | Người mua được kiểm tra món đồ trước khi thanh toán đủ. | X-06 |
| REQ-56 | Với món có giá từ 300.000 đồng trở lên, tin đăng cho biết người bán có yêu cầu đặt cọc hay không. Món dưới mức này không được yêu cầu cọc trên tin. | X-06 |

Hạn giữ chỗ và hạn trả lời đề nghị hủy chưa có con số. P02 kể các khoảng chờ 2–6 giờ khi chưa cọc, 15–30 phút khi vắng hẹn và 24 giờ khi đã cọc (PVB-08). Đây là thời gian người ta chờ liên hệ hoặc chờ gặp, **không phải hạn trả lời đề nghị hủy**, nên chỉ dùng để tham khảo khi nhóm tự đặt hạn ở ND5.

**Ngưỡng cọc 300.000 đồng** lấy từ trả lời bổ sung của P03 (PVC-BS-01, A ghi lại ngày 01/01/2027): món từ 300.000 đồng trở lên có thể cần cọc. Việc không cho ghi yêu cầu cọc với món dưới mức này là quy tắc nhóm suy ra, P03 không nói trực tiếp. Đây là ý kiến của một người mua, chưa hỏi người bán. Ba trường hợp đã biết không trái với ngưỡng: P03 không cọc khi mua sách 50.000 đồng (PVC-07) và khi hẹn mua bàn 200.000 đồng (PVC-08), còn tin iPhone 3 triệu đồng mà P02 từ chối thì có đòi cọc (PVB-04). Mức cọc tối đa chưa chốt. Chợ chỉ kiểm soát được yêu cầu cọc ghi trên tin, không ngăn được hai bên tự cọc bên ngoài.

## 7. Câu hỏi cho B và C

1. **X-01:** đồng ý người bán xác nhận thì mới tính là chốt mua không? C cần câu trả lời này trước khi viết kịch bản.
2. **X-04:** bên kia im lặng quá hạn và chưa trao tiền hoặc đồ thì giao dịch tự hủy. Quy tắc này khác với ý P01 là phải hai bên đồng ý (PV-07).
3. **X-05:** đồ khác mô tả thì người mua được dừng ngay không?
4. **X-06:** đồng ý ngưỡng cọc 300.000 đồng không? Có cần giới hạn mức cọc tối đa không?

## 8. Số liệu khảo sát đã dùng

Đếm từ 51 phiếu trong file Excel khảo sát, chỉ nêu số tổng hợp.

### 8.1 Q10 theo nhóm từng đăng bán

Một người thuộc nhóm "từng đăng bán" nếu có chọn "đăng bán" ở Q2 (câu chọn nhiều). 24 người còn lại gồm 16 người chỉ tìm mua hoặc hỏi mua và 8 người chưa tham gia.

| Cách xác định người mua (Q10) | Từng đăng bán | Chưa đăng bán | Tổng |
|---|---|---|---|
| Người bán tự chọn | 10 | 2 | 12 |
| Người liên hệ đầu tiên | 4 | 7 | 11 |
| Người xác nhận mua đầu tiên theo điều kiện đã nêu | 6 | 4 | 10 |
| Giá cao nhất | 1 | 0 | 1 |
| Tùy trường hợp | 6 | 11 | 17 |
| **Tổng** | **27** | **24** | **51** |

### 8.2 Q18: đặt cọc ở lần tìm mua gần nhất

| Đáp án | Số người | Tính vào 23 người đã liên hệ |
|---|---|---|
| Đã liên hệ nhưng chưa đề cập | 10 | Có |
| Có đề nghị nhưng chưa đặt | 8 | Có |
| Đã đặt | 5 | Có |
| **Cộng, đã liên hệ người bán** | **23** | |
| Chưa liên hệ | 9 | Không |
| Chưa tìm mua | 19 | Không |
| Khác, không nhớ, bỏ qua | 0 | |
| **Tổng số phiếu** | **51** | |

Q18 chỉ chọn một đáp án nên 13 người gặp đề nghị cọc là 8 người chưa đặt cộng 5 người đã đặt. Với 5 người đã đặt, nhóm hiểu là có đề nghị cọc trước đó, phiếu không hỏi bên nào đề nghị. BTH01 đã lưu ý 8 người từng mua nhưng chọn "chưa liên hệ" ở câu này, nên con số 23 có thể thấp hơn thực tế.

## 9. Tự kiểm theo đề

- [x] Ma trận 12–15 REQ, chỉ điền nửa trên
- [x] Mọi ô ? đều có kết luận
- [x] Ít nhất 6 xung đột, có đủ loại thuật ngữ, giữa hai nhóm bên liên quan, yếu và mạnh
- [x] Mỗi xung đột có loại, REQ liên quan, cách giải quyết và lý do
- [x] Xung đột yếu có điều kiện biên
- [x] Xung đột thuật ngữ có mục từ trong bảng thuật ngữ v2
- [ ] B và C duyệt cách giải quyết
