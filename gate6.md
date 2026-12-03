# Gate 6 — Kiểm Thử Thực Địa Với Ba Người Dùng & Đúc Kết Next Change

* **Nhóm thực hiện:** Nhóm HQT — Case 4: App ngân hàng *Tự Để Dành*
* **Prototype thử nghiệm:** [`prototype/index.html`](./prototype/index.html) *(và [`prototype/index1.html`](./prototype/index1.html))*
* **Thẻ Bingo ghi nhận tại chỗ:** [`The_Bingo_Dieu_Phoi_HQT.docx`](./The_Bingo_Dieu_Phoi_HQT.docx)

---

## 1. Phân vai & Trách nhiệm kiểm thử cá nhân

| Thành viên                  | Mã học viên  | Phiên phụ trách *(trọn bộ A / B / C)* | Hồ sơ nộp    |
| :---------------------------- | :-------------- | :------------------------------------------- | :-------------- |
| **Trần Hữu Tài**     | `2A202603944` | Phiên Tester 1                              | Feedback Note 1 |
| **Nguyễn Ngọc Hiếu** | `2A202603502` | Phiên Tester 2                              | Feedback Note 2 |
| **Đồng Văn Quyến**  | `2A202603769` | Phiên Tester 3                              | Feedback Note 3 |

> **Lưu ý bắt buộc:** Mỗi thành viên phải cho tester của mình trải nghiệm đủ cả **3 phương án A, B, C** (nên xoay vòng thứ tự giữa các phiên: `A→B→C`, `B→C→A`, `C→A→B`).

---

## 2. Timeline chuẩn 20 phút cho mỗi phiên kiểm thử

| Thời lượng            | Hoạt động                                       | Hướng dẫn thực hiện                                                                                                          |
| :----------------------- | :------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| **0 – 2 phút**   | Tạo tâm lý thoải mái & Xác định bối cảnh | Đọc Opening Script bên dưới, sau đó hỏi 1 câu xác thực bối cảnh (Relevant Context Question).                         |
| **2 – 14 phút**  | Trải nghiệm trọn bộ A / B / C                 | Tester tự thao tác xử lý khoản đột xuất `1.000.000đ` ngày `18/05` qua 3 phương án; điều phối tick thẻ Bingo. |
| **14 – 18 phút** | Phỏng vấn so sánh & Tìm hiểu đánh đổi     | Đặt 3 câu hỏi so sánh trực tiếp giữa A, B, C để làm rõ lý do chọn và điều chấp nhận đánh đổi.              |
| **18 – 20 phút** | Hoàn thiện Feedback Note cá nhân               | Rà soát ghi chép và bóc tách ngay thành **4 tầng tư duy** trước khi cảm xúc trôi đi.                         |

### Opening Script *(Câu nói mở đầu chuẩn mực)*

> *"Chào bạn, hôm nay nhóm mình đang thử nghiệm ba phương án thiết kế giao diện tương tác Người – AI khác nhau, hoàn toàn không phải đang kiểm tra năng lực của bạn. Trong buổi này không có câu trả lời nào là đúng hay sai cả. Bạn cứ thoải mái tự do thao tác và nói to những gì mình đang suy nghĩ; mình sẽ chỉ ngồi quan sát và hạn chế tối đa việc can thiệp hay hướng dẫn để xem giao diện có tự thân giải thích được hay không nhé."*

### Bộ câu hỏi phỏng vấn so sánh *(Comparison Questions — phút 14–18)*

1. *"Đặt mình vào tình huống ngày 18/05 phát sinh 1.000.000đ sửa xe và thuốc này, bạn sẽ chọn sử dụng Option A, Option B hay Option C? Vì sao bạn lại đưa ra lựa chọn đó?"*
2. *"Ở phương án bạn vừa chọn, bạn muốn tự tay mình làm khâu nào nhất và bạn sẵn lòng giao cho hệ thống tự động làm khâu nào?"*
3. *"Điểm nào ở phương án bạn vừa chọn khiến bạn vẫn cảm thấy lấn cấn, lo lắng hoặc chưa thực sự thoải mái?"*

---

## 3. Ba Bản Ghi Nhận Phản Hồi Cá Nhân *(Prototype Feedback Notes)*

### Feedback Note 1 — Trần Hữu Tài (`2A202603944`)

* **Tester / Bối cảnh / Thứ tự test:** `[Điền đối tượng & bối cảnh thực tế · VD: Sinh viên / Mới đi làm · Thứ tự A→B→C]`

| Tiêu điểm quan sát hành vi                                           | Ghi chép chi tiết hành vi thực tế *(Fact-First)*                       |
| :------------------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| **First Action** *(Nhìn/bấm đâu đầu tiên)*                 | `[Điền hành động quan sát được]`                                   |
| **Hesitation** *(Ngập ngừng >3s / hiểu sai)*                   | `[Điền vị trí ngập ngừng hoặc hiểu nhầm]`                          |
| **Evidence Checking** *(Đọc hay bỏ qua minh chứng)*           | `[Có mở xem 2 giao dịch 650k+350k / cảnh báo / trần 1tr không?]`     |
| **Control & Recovery** *(Cách sửa sai / lấy lại kiểm soát)* | `[Có bấm Chỉnh lại / Hoàn tác / Tắt tự động / Mở khóa không?]` |
| **Selected Option** *(Phương án chọn)*                        | **Option `[ A / B / C ]`**                                            |
| **Trade-offs** *(Lý do chọn & sự đánh đổi)*                | `[Tester chấp nhận hy sinh điều gì để chọn phương án này?]`     |
| **Counter-evidence** *(Dữ kiện đi ngược kỳ vọng nhóm)*    | `[Phát hiện bất ngờ nào làm nhóm vỡ mộng?]`                        |

* **Bóc tách 4 Tầng Tư Duy:**
  1. **OBSERVED** *(Nguyên văn câu nói & thao tác bấm, không suy đoán)*: `[...]`
  2. **INTERPRETED** *(Diễn giải nguyên nhân tâm lý / rào cản nhận thức)*: `[...]`
  3. **DECIDED — NEXT CHANGE** *(Đề xuất sửa đổi cụ thể từ phiên này)*: `[...]`
  4. **STILL UNPROVEN** *(Điều chưa đủ dữ liệu để khẳng định sau 1 phiên)*: `[...]`

---

### Feedback Note 2 — Nguyễn Ngọc Hiếu (`2A202603502`)

* **Tester / Bối cảnh / Thứ tự test:** `[Điền đối tượng & bối cảnh thực tế · Thứ tự B→C→A]`

| Tiêu điểm quan sát hành vi                                           | Ghi chép chi tiết hành vi thực tế *(Fact-First)*                       |
| :------------------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| **First Action** *(Nhìn/bấm đâu đầu tiên)*                 | `[Điền hành động quan sát được]`                                   |
| **Hesitation** *(Ngập ngừng >3s / hiểu sai)*                   | `[Điền vị trí ngập ngừng hoặc hiểu nhầm]`                          |
| **Evidence Checking** *(Đọc hay bỏ qua minh chứng)*           | `[Có mở xem 2 giao dịch 650k+350k / cảnh báo / trần 1tr không?]`     |
| **Control & Recovery** *(Cách sửa sai / lấy lại kiểm soát)* | `[Có bấm Chỉnh lại / Hoàn tác / Tắt tự động / Mở khóa không?]` |
| **Selected Option** *(Phương án chọn)*                        | **Option `[ A / B / C ]`**                                            |
| **Trade-offs** *(Lý do chọn & sự đánh đổi)*                | `[Tester chấp nhận hy sinh điều gì để chọn phương án này?]`     |
| **Counter-evidence** *(Dữ kiện đi ngược kỳ vọng nhóm)*    | `[Phát hiện bất ngờ nào làm nhóm vỡ mộng?]`                        |

* **Bóc tách 4 Tầng Tư Duy:**
  1. **OBSERVED** *(Nguyên văn câu nói & thao tác bấm, không suy đoán)*: `[...]`
  2. **INTERPRETED** *(Diễn giải nguyên nhân tâm lý / rào cản nhận thức)*: `[...]`
  3. **DECIDED — NEXT CHANGE** *(Đề xuất sửa đổi cụ thể từ phiên này)*: `[...]`
  4. **STILL UNPROVEN** *(Điều chưa đủ dữ liệu để khẳng định sau 1 phiên)*: `[...]`

---

### Feedback Note 3 — Đồng Văn Quyến (`2A202603769`)

* **Tester / Bối cảnh / Thứ tự test:** `[Điền đối tượng & bối cảnh thực tế · Thứ tự C→A→B]`

| Tiêu điểm quan sát hành vi                                           | Ghi chép chi tiết hành vi thực tế *(Fact-First)*                       |
| :------------------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| **First Action** *(Nhìn/bấm đâu đầu tiên)*                 | `[Điền hành động quan sát được]`                                   |
| **Hesitation** *(Ngập ngừng >3s / hiểu sai)*                   | `[Điền vị trí ngập ngừng hoặc hiểu nhầm]`                          |
| **Evidence Checking** *(Đọc hay bỏ qua minh chứng)*           | `[Có mở xem 2 giao dịch 650k+350k / cảnh báo / trần 1tr không?]`     |
| **Control & Recovery** *(Cách sửa sai / lấy lại kiểm soát)* | `[Có bấm Chỉnh lại / Hoàn tác / Tắt tự động / Mở khóa không?]` |
| **Selected Option** *(Phương án chọn)*                        | **Option `[ A / B / C ]`**                                            |
| **Trade-offs** *(Lý do chọn & sự đánh đổi)*                | `[Tester chấp nhận hy sinh điều gì để chọn phương án này?]`     |
| **Counter-evidence** *(Dữ kiện đi ngược kỳ vọng nhóm)*    | `[Phát hiện bất ngờ nào làm nhóm vỡ mộng?]`                        |

* **Bóc tách 4 Tầng Tư Duy:**
  1. **OBSERVED** *(Nguyên văn câu nói & thao tác bấm, không suy đoán)*: `[...]`
  2. **INTERPRETED** *(Diễn giải nguyên nhân tâm lý / rào cản nhận thức)*: `[...]`
  3. **DECIDED — NEXT CHANGE** *(Đề xuất sửa đổi cụ thể từ phiên này)*: `[...]`
  4. **STILL UNPROVEN** *(Điều chưa đủ dữ liệu để khẳng định sau 1 phiên)*: `[...]`

---

## 4. Bảng Tổng Hợp Phản Hồi Toàn Đội *(Group Feedback Synthesis · 20 phút)*

| Nội dung đối chiếu                                           | Feedback 1 *(TV 1)*                                             | Feedback 2 *(TV 2)* | Feedback 3 *(TV 3)* | Quy luật lặp lại *(Pattern)* hoặc Điểm đối lập                |
| :--------------------------------------------------------------- | :---------------------------------------------------------------- | :-------------------- | :-------------------- | :----------------------------------------------------------------------- |
| **First Action** *(Điểm chạm đầu tiên)*            | Xác định quyết định đầu tiên                             | `[...]`             | `[...]`             | `[...]`                                                                |
| **Major Breakdown** *(Điểm tắc nghẽn lớn nhất)*    | Nhìn thấy 200k nhưng chưa hiểu thông báo trừ 200k vì gì | `[...]`             | `[...]`             | `[...]`                                                                |
| **Control Taken** *(Cách lấy lại quyền kiểm soát)* | Đang thiếu (recommend nên có thông báo cụ thể hơn)       | `[...]`             | `[...]`             | `[...]`                                                                |
| **Selected Option** *(Phương án được chọn)*       | Option C                                                          | `Option ...`        | `Option ...`        | `[Giải thích vì sao chọn / mâu thuẫn, không chỉ đếm phiếu]` |
| **Key Trade-off** *(Sự đánh đổi then chốt)*        | Đặt niềm tin vào hệ thống AI recommend                      | `[...]`             | `[...]`             | `[...]`                                                                |

### Chốt Quyết Định Sau 3 Phiên Test *(Learning, Not Praise)*

* **Đúng MỘT Next Change duy nhất nhóm thống nhất cho vòng tiếp theo:**
  > `[Điền 1 thay đổi cụ thể nhất dựa trên bằng chứng hành vi]`
  >
* **Dữ kiện thực tế cụ thể từ 3 cuộc thử nghiệm dẫn dắt quyết định này:**
  > `[Trích dẫn hành vi / câu nói thực tế từ 3 Feedback Notes]`
  >
* **Điều quan trọng vẫn CHƯA THỂ CHỨNG MINH ĐƯỢC (*Still Unproven*) sau 3 phiên test:**
  > `[Điền ẩn số còn lại — không kết luận phóng đại kiểu "100% hài lòng"]`
  >
