# Gate 5 — Kịch Bản Thử Nghiệm & Thẻ Bingo Điều Phối

* **Nhóm thực hiện:** Nhóm HQT (Case 4 — App ngân hàng: Tự để dành)
* **Prototype kiểm thử:** [`prototype/index.html`](./prototype/index.html) *(và [`prototype/index1.html`](./prototype/index1.html))*
* **Thẻ Bingo điều phối bản Word (3×3):** [`The_Bingo_Dieu_Phoi_HQT.docx`](./The_Bingo_Dieu_Phoi_HQT.docx) *(đã dựng sẵn theo [`Bingo Template.docx`](./Bingo%20Template.docx), gồm kịch bản điều phối trang 1 + 3 thẻ Bingo cho Tester 1–3)*

---

## 1. Kịch bản Dẫn nhập & Nhiệm vụ Thử nghiệm

### Relevant Context Question *(Câu hỏi xác thực bối cảnh — tối đa 2 phút đầu)*

> *"Gần đây bạn có từng gặp khó khăn khi bất ngờ phát sinh khoản chi đột xuất (như sửa xe, khám bệnh, mua thuốc...) khiến bạn bị lẹm hoặc phải rút ngược tiền tiết kiệm ra để xoay sở không?"*

* `[ ]` **Đã từng gặp:** Chuyển sang phần thực hiện nhiệm vụ thử nghiệm.
* `[ ]` **Chưa từng gặp:** Vẫn cho trải nghiệm để bắt điểm gãy tương tác *(interaction breakdown)*, nhưng không dùng để khẳng định giá trị thị trường.

### Outcome Task *(Nhiệm vụ hướng đích — Đọc nguyên văn, KHÔNG chỉ tay vào nút bấm)*

> *"Trong tình huống ngày 18/05 này, bạn vừa phát sinh đột xuất 650.000đ sửa xe và 350.000đ tiền thuốc (tổng 1.000.000đ). Bạn hãy thử sử dụng từng phương án thiết kế (A, B, C) để xử lý khoản chi đột xuất này sao cho vẫn cân đối được chi tiêu mà không làm lẹm vào 2.000.000đ Tiết kiệm chính."*

---

## 2. 6 Quy Tắc Sắt Điều Phối & 3 Câu Hỏi Cứu Hộ

### 6 Quy tắc sắt điều phối thực địa

1. **Người dùng là người duy nhất chạm vào chuột và bàn phím:** Tuyệt đối không bấm hộ, không chỉ tay vào màn hình.
2. **Áp dụng cùng một nhiệm vụ (Task) cho cả 3 phương án:** Không đổi đề bài giữa Option A, B và C.
3. **Cấm thuyết minh hoặc giải thích biểu tượng:** Nếu tester không hiểu nút hay nhãn nào, ghi nhận đó là lỗi thiết kế.
4. **Tuyệt đối không lấp khoảng trống im lặng:** Kiên nhẫn im lặng quan sát khi tester suy nghĩ; sự ngập ngừng là dữ liệu quý giá nhất.
5. **Cấm tuyệt đối câu hỏi cả nể** *"Bạn có thích không?"*: Chỉ hỏi về hành vi, sự lựa chọn và lý do đánh đổi.
6. **Kỹ thuật hỏi dội ngược:** Khi tester hỏi *"Cái này hoạt động như thế nào?"*, hỏi lại: *"Theo bạn, tính năng này nên hoạt động như thế nào là hợp lý nhất?"*

### 3 Câu hỏi cứu hộ (Rescue Questions) khi tester bế tắc

* *"Bạn cứ thoải mái nói to ra những suy nghĩ đang xuất hiện trong đầu mình nhé."*
* *"Bạn dự định sẽ làm gì tiếp theo trên màn hình này?"*
* *"Theo cảm nhận của bạn, hệ thống này nên phản hồi như thế nào thì bạn sẽ thấy yên tâm nhất?"*

---

## 3. THẺ BINGO (Theo chuẩn 3×3 từ `Bingo Template.docx`)

**Nhóm:** `Nhóm HQT` · **Tên tester:** `......................` · **Option đang test:** `A / B / C`

| | | |
| :--- | :--- | :--- |
| `[ ]` **5. HIỂU SAI A -> B**<br>Tưởng làm A hóa ra làm B? *(VD: tưởng tự rút Tiết kiệm chính / Option A tự bù / Option C mất tiền)*<br>........................................ | `[ ]` **2. ĐỨNG HÌNH >3s**<br>Dừng chuột, cau mày, ngập ngừng ở đâu? *(chọn nguồn, thanh trượt B, giao dịch 200k...)*<br>........................................ | `[ ]` **8. Sự đánh đổi**<br>Tester nói *"chấp nhận... để..."*?<br>........................................ |
| `[ ]` **3. CÓ KIỂM CHỨNG**<br>Có soi lại AI (mở 2 giao dịch 650k + 350k / nhãn cảnh báo / trần 1tr/lần ra xem)?<br>........................................ | `[ ]` **9. PHƯƠNG ÁN ĐƯỢC CHỌN**<br>Tester đã chọn phương án nào sau khi trải nghiệm *(A / B / C)*?<br>........................................ | `[ ]` **6. CẦU CỨU**<br>Hỏi *"bấm vào đâu? xong chưa?"*<br>........................................ |
| `[ ]` **7. Thao tác khi kết quả không vừa ý**<br>Tự tìm Edit / Undo / làm lại? *(Chỉnh lại, Hoàn tác, Tắt tự động, Xóa dữ liệu AI)*<br>........................................ | `[ ]` **1. ĐIỂM CHẠM ĐẦU**<br>Nhìn vào đâu, bấm vào đâu đầu tiên trên Màn 1?<br>........................................ | `[ ]` **4. TIN LUÔN**<br>Bỏ qua, dùng luôn không kiểm tra?<br>........................................ |

> **Luật chơi:** Thấy mới tick + ghi 1 dòng nguyên văn tester nói / làm gì. Được **3 ô thẳng hàng** (ngang, dọc hoặc chéo) là hô **BINGO!**
