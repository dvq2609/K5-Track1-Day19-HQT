# Three-Option Design Sheet — Nhóm HQT

**Lab Day 19 · Case 4 — App ngân hàng: Tự để dành**

## 1. Bài toán và căn cứ thiết kế

Khi gặp chi phí ngoài kế hoạch, người trẻ có thu nhập cố định và tự quản lý tiền qua app ngân hàng khó giữ nguyên khoản tiết kiệm đến cuối tháng. Thiếu quỹ dự phòng riêng khiến họ phải lấy tiền từ số dư chung hoặc rút từ tiết kiệm, dẫn đến thắt chặt chi tiêu hoặc vay mượn. Trong dữ liệu Ngày 17 được tổng hợp trong README, 3/4 người được phỏng vấn nêu khoản chi đột xuất làm hao hụt tiền tiết kiệm. [Giả thuyết và bằng chứng](./README.md#2-hypothesis-problem)

Cả ba phương án kế thừa ý tưởng quỹ dự phòng từ Solution Parking Lot. Nhóm dùng cơ chế tách ngăn cho A, giữ quyền duyệt và xác thực cho B, và chuyển ý tưởng tự động điều phối tiền thành cơ chế tự bù trong hạn mức cho C. Hai ẩn số cần kiểm tra là mức quỹ dự phòng phù hợp và mức tự động hóa hoặc xác thực người dùng sẵn sàng chấp nhận.

## 2. Comparison Contract

### Bối cảnh và dữ liệu dùng chung (70%)

| Thành phần | Thiết kế chung |
| --- | --- |
| Người dùng | Sinh viên hoặc người mới đi làm dưới ba năm, có thu nhập cố định, tự quản lý tiền qua app ngân hàng và có mục tiêu tiết kiệm hằng tháng. |
| Bối cảnh | Ngày 18/05, Minh Anh vừa chi 650.000đ sửa xe lúc 14:20 và 350.000đ mua thuốc lúc 16:05. |
| Ngân sách tháng | Thu nhập 8.000.000đ, kế hoạch sinh hoạt 5.000.000đ, Tiết kiệm chính 2.000.000đ và Quỹ Dự Phòng 1.000.000đ. |
| Nhiệm vụ | Xử lý khoản chi phát sinh 1.000.000đ, kiểm tra số dư cho phần còn lại của tháng và giữ nguyên Tiết kiệm chính. |
| Chuẩn kết quả mẫu | Khi bù đủ 1.000.000đ từ Quỹ Dự Phòng, Chi tiêu trở lại 2.200.000đ, Quỹ Dự Phòng còn 0đ và Tiết kiệm chính giữ nguyên 2.000.000đ. |

| Mốc trong kịch bản | Chi tiêu | Quỹ Dự Phòng | Tiết kiệm chính |
| --- | ---: | ---: | ---: |
| Trước hai khoản phát sinh | 2.200.000đ | 1.000.000đ | 2.000.000đ |
| Sau hai khoản phát sinh, trước khi bù | 1.200.000đ | 1.000.000đ | 2.000.000đ |
| Sau khi bù đủ từ Quỹ Dự Phòng | 2.200.000đ | 0đ | 2.000.000đ |

### Cơ chế và mức tự trị khác nhau (30%)

| Tiêu chí | A — Hũ Dự Phòng Tự Chủ | B — Trợ Lý Điều Phối Quỹ Đệm | C — Lá Chắn Tiết Kiệm Tự Động |
| --- | --- | --- | --- |
| Mức tự trị | Thủ công (User-Led) | AI đề xuất, người dùng duyệt (Co-Creation) | AI thực thi trong giới hạn (Autonomous Agent) |
| Điểm kích hoạt | Người dùng chủ động mở luồng chuyển tiền. | Hệ thống phát hiện khoản chi phát sinh và gửi đề xuất để người dùng mở xem. | Hệ thống nhận diện giao dịch đủ căn cứ và tự bù khi chế độ tự động đang bật. |
| Người dùng làm gì | Chọn ngăn nguồn, chọn số tiền, xác nhận và kiểm tra số dư. | Đọc căn cứ, chỉnh mức bù, xem trước số dư, xác thực hoặc bỏ qua. | Đặt hạn mức trước, xem thông báo sau giao dịch, giữ kết quả, hoàn tác hoặc tắt tự động. |
| Hệ thống làm gì | Hiển thị số dư và cảnh báo theo quy tắc khi chọn Tiết kiệm chính. | Đối chiếu giao dịch, tính mức bù và dự tính số dư. Chỉ áp dụng mức bù sau xác thực. | Tự bù tối đa 1.000.000đ/lần trong phạm vi số dư Quỹ Dự Phòng. Giữ giao dịch mơ hồ ở trạng thái chờ quyết định. |
| Đánh đổi chính | Người dùng nắm toàn quyền và phải tự nhớ, tự thao tác. | Giảm công tính toán và cần thêm bước kiểm tra, xác thực. | Ít thao tác trong tình huống gấp và tăng rủi ro phân loại sai hoặc khó hiểu biến động số dư. |

**Distance Check.** A và B khác nhau ở người lập phương án chuyển. B và C khác nhau ở thời điểm người dùng quyết định, trước khi chuyển ở B và sau khi hệ thống chuyển trong hạn mức ở C. A và C khác nhau ở cả người khởi tạo lẫn người thực thi.

## 3. Human–AI Decision Table

| Trụ cột | A — Thủ công | B — Đề xuất có phê duyệt | C — Tự động có hạn mức |
| --- | --- | --- | --- |
| **Expectation** | Ba ngăn tiền hiển thị riêng và người dùng chủ động chuyển. | Đề xuất là bản nháp. Số dư dự kiến chỉ được áp dụng sau bước xác thực. | Hệ thống chỉ tự bù từ Quỹ Dự Phòng trong hạn mức. Tiết kiệm chính nằm ngoài quyền tự động. |
| **Agency — Act / Ask / Don’t Act** | Hiển thị số dư, cảnh báo khi chọn Tiết kiệm chính, yêu cầu xác nhận trước khi chuyển. Hệ thống không tự suy luận hay điều phối tiền. | Tính nháp từ giao dịch và yêu cầu xác thực trước khi chuyển. AI không tự chuyển tiền hoặc mở khóa tiết kiệm. | Tự bù khi giao dịch đủ căn cứ, còn tiền trong quỹ và nằm trong hạn mức. Hỏi người dùng khi giao dịch chưa rõ, vượt trần hoặc thiếu quỹ. AI không tự rút tiết kiệm, vay hoặc thấu chi. |
| **Evidence & Uncertainty** | Hiển thị ba số dư và hai giao dịch gốc để người dùng tự tính và chọn nguồn. | Hiển thị hai giao dịch 650.000đ và 350.000đ, mức bù đề xuất và số dư xem trước. Cảnh báo khi dữ liệu thiếu hoặc chưa chắc chắn. | Thông báo nêu giao dịch kích hoạt, thời điểm, số tiền, nguồn và đích. Khoản chuyển khoản 200.000đ là tình huống riêng để kiểm tra cách xử lý khi chưa rõ, nằm ngoài khoản bù mẫu 1.000.000đ. |
| **Control & Recovery** | Quay lại để chỉnh số tiền hoặc đổi nguồn. Hoàn tác để trả tiền về ngăn ban đầu. | Chỉnh mức bù, bỏ qua hoặc chuyển thủ công. Sau khi đã chuyển, hoàn tác để khôi phục số dư. Nếu chuyển lại, xác thực lại. | Hoàn tác để đảo khoản đã bù. Tắt tự động để dừng các khoản bù tiếp theo và cho phép thao tác thủ công. Lối mở khóa Tiết kiệm chính dùng OTP và sinh trắc học theo thiết kế. |

### Dữ liệu và phản hồi

Thiết kế B/C chỉ dùng dữ liệu giao dịch cần thiết như số tiền, thời điểm và nhóm chi tiêu sau khi người dùng đồng ý. Từ chối đề xuất hoặc đánh dấu **Không phải đột xuất** cập nhật quy tắc xử lý giao dịch trong thiết kế, đồng thời giữ nguyên dữ liệu giao dịch gốc. Người dùng có thể rút quyền phân tích hoặc xóa lịch sử học. Prototype dùng dữ liệu mẫu và mô phỏng phản hồi trong phiên.

## 4. Luồng micro-prototype

| Phương án | Màn 1 — Bối cảnh | Màn 2 — Tương tác then chốt | Màn 3 — Kết quả và phục hồi |
| --- | --- | --- | --- |
| **A** | Xem số dư và hai khoản phát sinh. Mở luồng chuyển thủ công. | Chọn Quỹ Dự Phòng hoặc Tiết kiệm chính, nhập số tiền và xác nhận. Giao diện cảnh báo nếu chọn Tiết kiệm chính khi quỹ dự phòng còn tiền. | Kiểm tra ba số dư, chỉnh lại hoặc hoàn tác. |
| **B** | Xem bối cảnh và mở đề xuất bù 1.000.000đ. | Đối chiếu giao dịch, chỉnh mức bù và xem trước số dư. Xác thực FaceID mô phỏng, bỏ qua hoặc chọn **Tự chuyển**. | Kiểm tra số dư sau khi duyệt hoặc bỏ qua. Có thể sửa, mở lại đề xuất hoặc hoàn tác. |
| **C** | Xem bối cảnh và thông báo đã tự bù 1.000.000đ, sau đó mở chi tiết. | Xem hai giao dịch kích hoạt và hạn mức. Xử lý thẻ 200.000đ chưa tự bù, giữ kết quả, hoàn tác hoặc tắt tự động. | Kiểm tra số dư, xem chi tiết, hoàn tác hoặc mở hộp thoại mô tả lối mở khóa tiết kiệm. |

Mở file HTML và chọn tab **Option A**, **Option B** hoặc **Option C**. Nút **Đặt lại** đưa phương án đang mở về đầu luồng. Bản điều phối có ghi chú quan sát mặc định ẩn và hiển thị độ tin cậy ở B. [Prototype chính](./prototype/index.html) · [Bản điều phối](./prototype/index1.html)

## 5. Điểm cần quan sát và sai lệch khi kiểm thử

| Phương án | Hành vi cần quan sát |
| --- | --- |
| A | Tester có tự chọn Quỹ Dự Phòng và kiểm tra Tiết kiệm chính còn nguyên hay không? |
| B | Tester có hiểu thanh trượt làm thay đổi số dư dự kiến, xem căn cứ và chủ động quyết định duyệt hoặc bỏ qua hay không? |
| C | Tester có phân biệt khoản bù 1.000.000đ với giao dịch 200.000đ chưa tự bù và hiểu tác động của **Hoàn tác** và **Tắt tự động** hay không? |

Khi rà soát bản chính, chúng tôi ghi nhận C mở đầu với số dư sau khi bù, còn A/B mở trước khi bù. Nút **Duyệt lại** ở B áp dụng lại khoản bù mà chưa xác thực lại. Ở C, tắt tự động đưa số dư về trước giao dịch, còn màn chi tiết vẫn có thể báo đã bù sau khi hoàn tác. Lối mở khóa Tiết kiệm chính chỉ có hộp thoại mô tả. [Tổng hợp kiểm thử](./group-feedback-synthesis.md)
