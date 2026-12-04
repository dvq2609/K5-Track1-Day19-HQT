# README.md — Lab Day 19: Solution Exploration & Multi-Option Prototyping

## 1. Case của nhóm

* **Nhóm thực hiện:** Nhóm HQT — xem chi tiết tại [`TEAM.md`](./TEAM.md)
* **Case kế thừa từ Ngày 17:** Case 4 — App ngân hàng: Tự để dành
* **Tài liệu đầu vào Ngày 17:** [K5-Track1-Day17-HQT](https://github.com/taitran04work/K5-Track1-Day17-HQT) (Insight Summary, Problem Hypothesis Brief, 4 bản Practice Notes, Solution Parking Lot, Conversation Guide)

---

## 2. Hypothesis Problem

### 1. Hypothesis Problem nhóm làm tiếp (Chọn Pain Hypothesis B)

> **Khi** bất ngờ gặp các sự cố phát sinh ngoài kế hoạch trong tháng như ốm đau, mua thuốc/y tế, sửa xe, in ấn hoặc thăm người thân *(Situation)*, **người trẻ có thu nhập cố định hàng tháng (sinh viên hoặc người mới đi làm dưới 3 năm) đang tự quản lý chi tiêu qua app ngân hàng** *(User)* gặp khó khi **giữ nguyên vẹn khoản tiền dự định để dành cho đến hết tháng** *(Job)* bởi vì **họ không có quỹ dự phòng tách riêng cho các khoản chi tiêu đột xuất nên buộc phải lấy thẳng từ số dư chung hoặc rút ngược từ tài khoản tiết kiệm để xoay sở ngay** *(Barrier)*, dẫn đến **khoản tiền tiết kiệm bị lẹm/đứt gãy, cuối tháng phải thắt chặt sinh hoạt (ăn ít đi) hoặc đầu tháng phải đi vay mượn để bù đắp** *(Consequence)*.

### 2. Bằng chứng từ ngày 17 ủng hộ giả thuyết này (Trích từ Insight Summary)

* **Xu hướng chung (Insight 2):** 3/4 người được phỏng vấn (100% nhóm từng bị lẹm/rút tiền tiết kiệm) đều chỉ ra **chi phí phát sinh đột xuất ngoài kế hoạch** là tác nhân trực tiếp và lớn nhất làm hao hụt tiền tiết kiệm, trong khi 0/4 người gặp khó ở khâu tự nhẩm tính chi tiêu hàng ngày (bác bỏ Pain A).
* **Buổi 01 — Interviewee 01 (Trần Hữu Tài thực hiện):**
  > *"Ví dụ như là mình đang êm... Tự dưng có một cái vấn đề nó xảy ra. Ví dụ như là mình phải đi in hay là mình phải đi sửa xe các kiểu ấy... tự dưng cái số dư của mình nó ít đi rất nhiều... bị bệnh hay là tự dưng xe hỏng..."*
  > *(Hậu quả thực tế: Tiêu lẹm mất 2 triệu tiền dự định tiết kiệm, cuối tháng phải ăn ít đi hoặc đầu tháng phải vay mượn).*
  >
* **Buổi 02 — Interviewee 02 (Trần Hữu Tài & Đồng Văn Quyến thực hiện):**
  > *"Thường thì những cái vấn đề gấp nó sẽ liên quan đến y tế bệnh hay là cần mua thuốc hay là cần đi thăm người thân các thứ đồ thì mình sẽ rút tiền trong tài khoản tiết kiệm."*
  >
* **Buổi 03 — Interviewee 03 (Đồng Văn Quyến thực hiện):**
  > *"Chủ yếu nó vẫn rơi vào những cái tiền phát sinh mà nó không nằm trong kế hoạch thôi... ví dụ mình đang đi đường xe nó hỏng... những cái khoản phát sinh như thế sẽ là cái khoản mà nó cắn vào tiền tiết kiệm nhiều nhất."*
  >

### 3. Ẩn số then chốt chưa được chứng minh (Cần buổi thử hôm nay trả lời)

1. **Tỷ lệ & ngưỡng quỹ dự phòng đột xuất:** Mức phân bổ bao nhiêu % thu nhập (hoặc bao nhiêu tiền/tháng) là phù hợp để đủ trang trải các khoản phát sinh bất ngờ (ốm đau, sửa xe...) mà không phải động vào tiền tiết kiệm chính?
2. **Ngưỡng chấp nhận trích/điều phối tiền tự động & rào cản bảo mật (Insight 3):** Người dùng có sẵn sàng để app ngân hàng tự động tách hoặc điều chuyển tiền (có/không cần xác thực OTP/Biometrics từng lần) khi họ vẫn lo ngại về bảo mật (*privacy*) và cần rút tiền thật nhanh lúc gặp sự cố khẩn cấp hay không?

## 3. Three Solution Options

| Phương án                                    | Cơ chế hoạt động                                                                                                                               | Trải nghiệm                                                        |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **A — Hũ Dự Phòng Tự Chủ**          | Người dùng tự chọn nguồn, nhập số tiền và xác nhận chuyển.                                                                             | Mở [prototype](./prototype/index.html) và chọn **Option A**. |
| **B — Trợ Lý Điều Phối Quỹ Đệm** | AI đề xuất mức bù dựa trên hai giao dịch mẫu. Người dùng xem trước số dư, chỉnh mức bù rồi xác thực mô phỏng hoặc bỏ qua. | Mở [prototype](./prototype/index.html) và chọn **Option B**. |
| **C — Lá Chắn Tiết Kiệm Tự Động** | AI mô phỏng tự bù trong hạn mức quỹ dự phòng. Người dùng xem căn cứ, hoàn tác hoặc tắt tự động.                                | Mở [prototype](./prototype/index.html) và chọn **Option C**. |

Ba phương án dùng chung một file HTML. [Link mở từng phương án](./prototype-link.md) · [Tài liệu thiết kế A/B/C](./three-option-design-sheet.md)

### 1. Mở lại Solution Parking Lot (Tái sử dụng kho ý tưởng Ngày 17)

Nhóm rà soát lại 5 ý tưởng trong **Solution Parking Lot** từ Lab Day 17 và phân loại để hình thành 3 phương án đối lập rõ rệt trên **Phổ tự trị Người – AI**:

|     STT     | Ý tưởng trong Parking Lot Ngày 17                                                             |                      Quyết định ở Ngày 19                      | Lý do chọn / điều chỉnh / loại                                                                                                                                                                      |
| :----------: | :------------------------------------------------------------------------------------------------ | :-----------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **#1** | AI tự ước tính chi tiêu cuối tháng và chuyển phần dư vào tiết kiệm mỗi cuối tuần |    ✅ **Chọn & Pivot → Option C** *(Autonomous Agent)*    | Giữ cơ chế tự động hóa cao nhưng chuyển trọng tâm sang Pain B: tự động nuôi Quỹ Dự Phòng & tự động bù tiền từ Quỹ Dự Phòng khi có chi phí đột xuất (kèm chốt an toàn). |
| **#2** | Cơ chế phân tách và khóa tiền cứng (Enforced Separation)                                  |          ✅ **Chọn → Kết hợp vào Option A & C**          | Tạo ranh giới vật lý rõ ràng giữa Tiền chi tiêu / Quỹ Dự Phòng Đột Xuất / Tiết kiệm chính để chặn tình trạng lẹm tiền.                                                           |
| **#3** | Quỹ dự phòng phát sinh khẩn cấp (Emergency Buffer)                                          |           ✅ **Chọn làm lõi chung cho A, B, C**           | Giải quyết trực diện Pain B (ốm đau, sửa xe, y tế...); bổ sung góc độ **User-Led (No-Inference)** cho Option A theo đúng yêu cầu Chặng 2.                                          |
| **#4** | Cơ chế bảo mật minh bạch & UX không cần nhập tay (Privacy-first & Low-friction)           | ⚙️ **Giữ làm Ràng buộc thiết kế (Design Constraint)** | Lồng ghép vào cơ chế xác thực (OTP/Biometrics) và tự đồng bộ giao dịch (đặc biệt ở Option B & C), không tách thành option độc lập.                                                 |
| **#5** | Tích hợp chuyển tiền sang đầu tư / chứng khoán                                           |                         ❌ **Loại**                         | Làm loãng bài toán chống sốc chi tiêu đột xuất (rủi ro thanh khoản T+2 khi cần tiền gấp) và rủi ro thua lỗ vốn không thể hoàn tác (Undo) nếu AI tự chuyển.                      |

---

### 2. Bản Hợp Đồng So Sánh (Comparison Contract)

#### 🔒 Những thành tố BẮT BUỘC GIỮ NGUYÊN (70% Invariants)

| Thành phần giữ nguyên                                      | Quyết định thống nhất chung cho cả 3 Option (A / B / C)                                                                                                                                                                                                                                                                                                                                |
| :------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Target User (Người dùng mục tiêu)**               | Người trẻ có thu nhập cố định hàng tháng (sinh viên hoặc người mới đi làm dưới 3 năm), đang tự quản lý chi tiêu qua app ngân hàng và có mục tiêu tiết kiệm hàng tháng.                                                                                                                                                                                    |
| **Situation (Bối cảnh phát sinh)**                    | Giữa tháng (ngày 18), người dùng bất ngờ gặp sự cố đột xuất ngoài kế hoạch (xe hỏng giữa đường phải sửa + bị ốm cần mua thuốc/khám bệnh) trong khi tiền vẫn nằm trên app ngân hàng.                                                                                                                                                                      |
| **Task (Nhiệm vụ cần thực hiện)**                   | Mở app ngân hàng để xử lý khoản chi đột xuất phát sinh và sắp xếp lại dòng tiền cho phần còn lại của tháng sao cho không làm vỡ mục tiêu tiết kiệm chính.                                                                                                                                                                                                     |
| **Desired Outcome (Kết quả mong đợi)**               | Chi trả xong khoản phát sinh ngay lập tức mà **không phải rút ngược từ khoản tiết kiệm chính**, đồng thời nắm rõ số tiền sinh hoạt an toàn còn lại đến cuối tháng (không phải nhịn ăn hay vay mượn).                                                                                                                                              |
| **Content / Data Fixture (Dữ liệu thử nghiệm mẫu)** | **Hồ sơ mẫu cố định cho cả 3 bản thử:** Thu nhập đầu tháng **8.000.000đ**; mục tiêu tiết kiệm chính **2.000.000đ/tháng**; chi phí sinh hoạt dự kiến **5.000.000đ**; phần dư/quỹ đệm **1.000.000đ**. Đến ngày 18, đột xuất phát sinh **650.000đ tiền sửa xe + 350.000đ tiền khám/mua thuốc = 1.000.000đ**. |

---

#### 🔀 Những thành tố BẮT BUỘC PHẢI KHÁC BIỆT (30% Variables across A/B/C)

| Tiêu chí phân kỳ                                  | Option A — Hũ Dự Phòng Tự Chủ *(User-Led · Tự trị thấp)*                                                                                                                                                      | Option B — Trợ Lý Điều Phối Quỹ Đệm *(Co-Creation · Tự trị trung bình)*                                                                                                                                                                                                       | Option C — Lá Chắn Tiết Kiệm Tự Động *(Autonomous Agent · Tự trị cao)*                                                                                                                                                                                                                                             |
| :---------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Solution Mechanism (Cơ chế vận hành)**    | Phân tách thành 3 ngăn độc lập (Chi tiêu / Dự phòng đột xuất / Tiết kiệm chính) do **người dùng tự lập, tự nạp và tự rút thủ công**; không có AI tự suy luận hay tự chuyển tiền. | Hệ thống **đọc lịch sử giao dịch để phác thảo phương án** chia quỹ đệm đầu tháng và **đề xuất kịch bản bù tiền** khi có chi đột xuất trên một không gian chỉnh sửa riêng (kèm giải thích cách tính); người dùng duyệt mới chạy. | AI **tự động tách tiết kiệm chính**, tự động nuôi Quỹ dự phòng và **tự động bơm tiền từ Quỹ dự phòng** sang tài khoản chi tiêu ngay khi phát hiện giao dịch đột xuất (y tế, sửa xe) trong giới hạn trần an toàn do người dùng đặt sẵn.                                 |
| **User Action (Người dùng làm gì?)**       | Tự quyết định số tiền bỏ vào Hũ Dự Phòng đầu tháng; khi xe hỏng/ốm đau, tự mở app rút tiền từ Hũ Dự Phòng sang tài khoản thanh toán và tự cân đối phần còn lại.                       | Mở bản đề xuất của AI, xem lý do tính toán, chỉnh sửa mức trích/phương án bù tiền bằng thanh trượt (hoặc bấm **Từ chối/Bỏ qua**), rồi bấm **xác thực OTP/Biometrics** để thực thi.                                                              | Thiết lập hạn mức trần tự động ban đầu (VD: tối đa 1.000.000đ/lần trong Quỹ Dự Phòng); khi AI tự bơm tiền, người dùng đọc thông báo giải thích nguyên nhân và có thể bấm **Hoàn tác ngay (Undo)** hoặc gạt **Tắt tự động (Kill Switch)** bất cứ lúc nào.             |
| **AI Action (AI làm gì?)**                    | **Không can thiệp luồng tiền (No-Inference).** Chỉ hiển thị số dư tách bạch và nhắc nhẹ tại chỗ nếu người dùng định rút từ ngăn Tiết kiệm chính thay vì Hũ Dự Phòng.                | Tự đồng bộ giao dịch (không cần nhập tay), tính mức quỹ đệm gợi ý từ lịch sử các tháng trước, giải thích rõ cơ sở tính toán và lập sẵn 2–3 kịch bản bù đắp khi có chi tiêu bất thường.                                                            | Giám sát dòng tiền liên tục, tự phân loại giao dịch đột xuất (nhà thuốc, sửa xe...), tự động chuyển tiền **chỉ trong phạm vi Quỹ Dự Phòng** (tuyệt đối không tự chạm vào Tiết kiệm chính; vượt trần phải hỏi duyệt người dùng) và gửi thông báo giải thích rõ lý do. |
| **Trigger (Điểm kích hoạt)**                | **Người dùng chủ động bấm mở** tính năng Hũ Dự Phòng để nạp/rút khi có nhu cầu.                                                                                                                  | **AI gửi gợi ý theo sự kiện** (khi nhận lương hoặc khi có giao dịch đột biến), chỉ mở không gian xử lý khi người dùng chủ động bấm vào xem.                                                                                                                 | **AI tự động kích hoạt và thực thi ngầm** ngay khi nhận diện giao dịch đột xuất làm ảnh hưởng số dư chi tiêu, đồng thời gửi thông báo minh bạch kèm nút Hoàn tác.                                                                                                                         |
| **Primary Trade-off (Sự đánh đổi chính)** | **Mạnh:** Toàn quyền kiểm soát 100%, an tâm tuyệt đối về bảo mật/privacy.**Đánh đổi:** Tốn công tự chia tiền, dễ quên nạp quỹ đệm nếu thiếu kỷ luật.                            | **Mạnh:** Không cần tự nhẩm hay nhập tay nhưng vẫn giữ trọn quyền chỉnh sửa & phê duyệt an toàn.**Đánh đổi:** Tốn thêm bước xem xét và xác thực (friction) ngay lúc đang vội gặp sự cố.                                                        | **Mạnh:** Rảnh tay hoàn toàn, bảo vệ khoản tiết kiệm chính tự động ngay cả khi bận/quên.**Đánh đổi:** Người dùng ít cảm giác kiểm soát trực tiếp hơn, rủi ro AI phân loại nhầm giao dịch cần phải bấm hoàn tác hoặc gây e ngại ban đầu về bảo mật.                 |

---

### 3. Distance Check (Kiểm tra khoảng cách giải pháp)

* **Option A khác Option B ở chỗ:** Option A hoàn toàn không dùng AI suy luận hay đề xuất con số (người dùng tự quyết định và tự thao tác 100% việc nạp/rút quỹ đệm), trong khi Option B dùng AI phân tích dữ liệu giao dịch để lập sẵn kịch bản phân bổ và bù đắp sự cố cho người dùng tinh chỉnh rồi mới phê duyệt.
* **Option B khác Option C ở chỗ:** Option B luôn dừng lại ở bước đề xuất và bắt buộc người dùng phải chủ động chỉnh sửa + xác thực trước khi tiền di chuyển, trong khi Option C để AI chủ động tự thực thi lệnh bơm tiền từ Quỹ Dự Phòng ngay khi phát hiện sự cố (trong hạn mức trần an toàn) và người dùng đóng vai trò giám sát, hoàn tác hoặc tắt chế độ tự động khi cần.
* **Option A khác Option C ở chỗ:** Option A đặt toàn bộ quyền lực và thao tác vào tay người dùng (chỉ mở khi người dùng tự bấm, không tự động hóa dòng tiền), đối lập hoàn toàn với Option C nơi AI tự chủ động phát hiện ngữ cảnh phát sinh đột xuất và tự động điều phối dòng tiền từ quỹ đệm để bảo vệ khoản tiết kiệm chính.

### 4. Định vị trên Phổ Tự Trị Người – AI & Chuẩn bị cho Gate 3 (Human Control)

```text
[TỰ TRỊ THẤP — USER-LED]           [TỰ TRỊ TRUNG BÌNH — CO-CREATION]        [TỰ TRỊ CAO — AUTONOMOUS AGENT]
Option A: Hũ Dự Phòng Tự Chủ   →   Option B: Trợ Lý Điều Phối Quỹ Đệm   →   Option C: Lá Chắn Tiết Kiệm Tự Động
(Người làm 100%, AI = 0)           (AI đề xuất + giải thích, Người duyệt)   (AI tự chạy trong trần an toàn, Người giám sát/Undo)
```

* **Chốt an toàn quyền làm chủ của con người (Human Control — sẵn sàng cho Gate 3):**
  * **Option A:** Người dùng tự chuyển qua lại giữa các ngăn bất cứ lúc nào (rủi ro AI sai = 0).
  * **Option B:** AI luôn hiển thị cách tính + có nút **Chỉnh sửa** và **Từ chối/Bỏ qua** trước khi xác thực OTP/Biometrics.
  * **Option C:** Áp dụng 4 chốt an toàn cân xứng với rủi ro tài chính: **(1) Giới hạn trần tự động (Safety Cap)** chỉ trong Quỹ Dự Phòng (không tự động chạm Tiết kiệm chính; vượt trần bắt buộc hỏi duyệt), **(2) Giải thích nguyên nhân (Explainability)** rõ ràng trên từng thông báo, **(3) Hoàn tác 1 chạm (Instant Undo)** không mất phí + sửa nhãn phân loại, **(4) Nút dừng khẩn cấp (Kill Switch)** 1 chạm & **Lối thoát mở khóa khẩn cấp (Emergency Override)** bằng xác thực 2 lớp cho ngăn Tiết kiệm chính.

---

### Human–AI Design Pass

> **Phạm vi rà soát (Critical Interaction):** Chỉ tập trung vào **điểm tương tác then chốt** đưa vào thử nghiệm — khoảnh khắc **ngày 18** khi phát sinh khoản chi đột xuất **1.000.000đ** (650.000đ sửa xe + 350.000đ khám/mua thuốc) và người dùng cần xử lý bù tiền, cân đối dòng tiền còn lại để không làm lẹm **2.000.000đ Tiết kiệm chính**.

#### Human–AI Decision Table (Ma trận quyết định thiết kế)

| Trụ cột thiết kế Human–AI                                                                                             | Option A — Hũ Dự Phòng Tự Chủ *(User-Led · Tự trị thấp)*                                                                                                                                                                                                                                                                                                                                                             | Option B — Trợ Lý Điều Phối Quỹ Đệm *(Co-Creation · Tự trị trung bình)*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Option C — Lá Chắn Tiết Kiệm Tự Động *(Autonomous Agent · Tự trị cao)*                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| :------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Expectation (Kỳ vọng)***Mental Model, Năng lực & Giới hạn*                                                    | **Mental Model:** Người dùng biết đây là công cụ ngăn tách tài khoản thủ công, **không có AI tự chuyển tiền**.**Thông báo giới hạn:** Nhãn ngắn ngay đầu màn hình: *"Bạn tự chủ nạp & rút 100%. Hệ thống không tự động chuyển tiền khi chưa có lệnh của bạn."*                                                                                               | **Mental Model:** Người dùng hiểu AI chỉ là **trợ lý gợi ý & tính nháp**, không tự ý động vào tiền.**Thông báo giới hạn:** Dòng ghi chú dưới thẻ đề xuất: *"AI ước tính dựa trên lịch sử giao dịch 3 tháng gần nhất — không tự chuyển tiền nếu bạn chưa xác thực, và không thể đoán trước mọi sự cố ngoài lịch sử."*                                                                                                                                                                                            | **Mental Model:** Người dùng hiểu AI là **chế độ tự động có trần an toàn**, chỉ tự bù trong phạm vi Quỹ Dự Phòng.**Thông báo giới hạn:** Khung cam kết ngay màn hình bật tính năng: *"AI chỉ tự bù tối đa theo hạn mức Quỹ Dự Phòng bạn đặt (VD: 1.000.000đ/lần). Tuyệt đối KHÔNG tự rút Tiết kiệm chính hay phát sinh nợ."*                                                                                                                                                                                                                                                                                                                                                                                                |
| **2. Role & Agency (Phân vai & Quy tắc Act / Ask / Don't Act)***Phân chia công việc & Cost of Failure*              | **• Act:** Hiển thị số dư tách bạch 3 ngăn và hiện thông báo nhắc nhẹ khi user chọn rút từ Tiết kiệm chính.**• Ask:** Xác nhận trước khi chuyển tiền thủ công giữa các ngăn.**• Don't Act:** Tuyệt đối không tự suy luận, không tự trích/bù tiền.**• Cost of Failure:** Gần như bằng 0 về phía AI (rủi ro chỉ đến từ việc user quên nạp quỹ). | **• Act:** Tự động đồng bộ & gắn nhãn nhóm giao dịch (Sửa xe, Y tế) và lập bảng tính nháp 2–3 phương án bù tiền.**• Ask:** **Bắt buộc hỏi duyệt (OTP/Biometrics)** trước khi thực thi bất kỳ lệnh chuyển tiền nào giữa Quỹ đệm ↔ Chi tiêu.**• Don't Act:** Không tự động chuyển tiền, không tự mở khóa Tiết kiệm chính.**• Cost of Failure:** Nếu AI gợi ý sai số tiền bù, user thấy ngay trên màn hình Preview trước khi duyệt → không mất tiền thật, chỉ tốn ~15–30 giây sửa lại. | **• Act:** Tự động nhận diện giao dịch đột xuất (Y tế/Sửa xe) và **tự động bù tiền từ Quỹ Dự Phòng sang Chi tiêu** *chỉ khi* độ tin cậy cao và nằm trong hạn mức trần (≤ 1.000.000đ).**• Ask:** Khi giao dịch mập mờ (độ tin cậy thấp) hoặc vượt quá số dư Quỹ Dự Phòng → AI dừng lại và hỏi user quyết định.**• Don't Act:** **Tuyệt đối không tự rút Tiết kiệm chính**, không tự vay/thấu chi.**• Cost of Failure:** Nếu AI phân loại nhầm giao dịch mua sắm thường thành đột xuất, tiền chỉ dịch chuyển nội bộ giữa Quỹ đệm ↔ Chi tiêu (không thất thoát ra ngoài), hiển hiện ngay qua thông báo đẩy để user phát hiện và hoàn tác tức thì. |
| **3. Evidence & Uncertainty (Minh chứng & Độ bất định)***Căn cứ trích dẫn & Cách hiển thị sự ngập ngừng* | **• Minh chứng:** Hiển thị trực tiếp bảng kê số dư thực tế của từng ngăn (Chi tiêu / Quỹ Dự Phòng / Tiết kiệm chính) và lịch sử giao dịch gốc.**• Độ bất định:** Không có suy luận AI nên không phát sinh độ bất định mô hình.                                                                                                                                         | **• Minh chứng:** Mỗi con số đề xuất đều đính kèm **công thức & danh sách giao dịch gốc** được highlight (VD: *"Dựa trên 2 giao dịch đột biến ngày 18/05: Tiệm sửa xe 650k + Nhà thuốc 350k"*).**• Độ bất định:** Nếu lịch sử giao dịch ít hơn 1 tháng hoặc tên merchant không rõ ràng, hiện **badge viền vàng "Độ tin cậy: Trung bình — Thiếu dữ liệu lịch sử, bạn vui lòng kiểm tra lại mức quỹ đệm"**.                                                                                            | **• Minh chứng:** Mọi thông báo sau khi AI tự bù đều ghi rõ **dấu vết giao dịch kích hoạt** (tên điểm giao dịch, giờ, số tiền) + link xem chi tiết log quyết định của AI.**• Độ bất định:** Khi tên điểm thanh toán mơ hồ (VD: chuyển khoản cá nhân không rõ nội dung), AI **không tự Act** mà chuyển sang thẻ cảnh báo viền vàng: *"Phát hiện khoản chi 650.000đ bất thường nhưng chưa rõ có phải sự cố đột xuất không — Bạn có muốn bù từ Quỹ Dự Phòng?"*                                                                                                                                                                                                                                  |
| **4. Control & Recovery (Kiểm soát & Phục hồi)***Preview / Edit / Reject / Stop / Undo & Graceful Fallback*          | **• Công cụ kiểm soát:** User thao tác thủ công hoàn toàn (`Preview` trước khi xác nhận chuyển, `Cancel` bất cứ lúc nào).**• Phục hồi / Fallback:** Nếu chuyển nhầm ngăn, user tự chuyển ngược lại ngay lập tức (0đ phí) mà không mất dữ liệu.                                                                                                                           | **• Công cụ kiểm soát:**– `Preview`: Xem trước số dư 3 ngăn sau khi bù.– `Edit`: Kéo thanh trượt / gõ trực tiếp số tiền muốn bù.– `Reject / Dismiss`: Nút **"Bỏ qua đề xuất"** ngay cạnh nút Duyệt.– `Undo`: Hoàn tác giao dịch nội bộ sau khi duyệt.**• Graceful Fallback:** Nếu đề xuất của AI sai hoàn toàn, user bấm **"Tự chuyển thủ công"** ngay trên cùng màn hình để tự chọn ngăn nguồn/đích mà không bị mất dữ liệu đã chọn.                                                       | **• Công cụ kiểm soát:**– `Undo` (1 chạm): Nút **"Hoàn tác ngay"** ngay trên thông báo đẩy & lịch sử để trả tiền về đúng số dư cũ (0đ phí) + gắn cờ *"Không phải chi đột xuất"*.– `Edit`: Chỉnh lại hạn mức trần tự động hoặc danh mục được phép tự bù.– `Stop / Kill Switch`: Nút gạt **Tắt chế độ tự động** 1 chạm ngay màn hình chính.– `Emergency Override`: Lối thoát mở khóa Tiết kiệm chính khi gặp sự cố lớn (xác thực 2 lớp OTP + sinh trắc học).**• Graceful Fallback:** Khi tắt tự động hoặc bấm Hoàn tác, toàn bộ số dư các ngăn giữ nguyên vẹn và ứng dụng lập tức chuyển mượt về chế độ tự chuyển thủ công như Option A.          |

---

#### Rà soát dữ liệu và phản hồi (Feedback & Data Check)

*(Thiết kế riêng để giải quyết **Insight 3 Ngày 17** — nỗi lo lớn nhất của người dùng về Privacy & Bảo mật dữ liệu ngân hàng)*

Các quy tắc dưới đây mô tả thiết kế dự kiến. Prototype sử dụng giao dịch mẫu và mô phỏng phản hồi trong phiên.

* **Tác động của phản hồi (Feedback Loop — áp dụng cho Option B & C):**
  * Khi người dùng bấm **"Hoàn tác / Không phải chi đột xuất"** hoặc **"Từ chối đề xuất"**, hệ thống **cập nhật ngay lập tức** vào quy tắc cá nhân trong phiên hiện tại (không gợi ý/tự bù lại cho giao dịch đó nữa) và **lưu quy tắc loại trừ cho các phiên sau** (ví dụ: không coi giao dịch tại cửa hàng X là sự cố đột xuất).
  * Phản hồi của người dùng không ghi đè hay làm mất dữ liệu giao dịch gốc của ngân hàng.
* **Quyền riêng tư dữ liệu (Data Privacy & Revocation):**
  * **Phạm vi dữ liệu nạp vào AI:** Chỉ sử dụng dữ liệu giao dịch nội bộ tối thiểu cần thiết (số tiền, thời điểm, nhóm danh mục chi tiêu như y tế/sửa xe) **chỉ khi người dùng chủ động bật đồng ý (Opt-in)**; không đọc thông tin nhạy cảm ngoài phạm vi và không chia sẻ ra bên thứ ba.
  * **Quyền rút lại & xóa dữ liệu:** Trong mục *Cài đặt Bảo mật AI*, người dùng luôn có 2 nút trực quan: **(1) Rút quyền đọc lịch sử giao dịch** (tắt ngay tính năng AI, chuyển về chế độ thủ công) và **(2) Xóa toàn bộ lịch sử học/thói quen của AI** chỉ với 1 lần xác thực.

---

### Micro-prototype và hướng dẫn thử

#### Truy cập micro-prototype

* **File chạy trực tiếp:** [`prototype/index.html`](./prototype/index.html) *(mở trực tiếp bằng Chrome/Edge, không cần cài đặt hay backend)*
* **Bản có ghi chú điều phối:** [`prototype/index1.html`](./prototype/index1.html)
* **Bối cảnh dùng chung:** Cả ba phương án dùng cùng khung giao diện, bộ dữ liệu mẫu và nhiệm vụ ngày **18/05**. Thu nhập là **8.000.000đ/tháng**, khoản chi phát sinh gồm **650.000đ sửa xe** và **350.000đ tiền thuốc**, mục tiêu là giữ nguyên **2.000.000đ Tiết kiệm chính**. Ở bản chính, màn hình đầu của Option C đã hiển thị khoản bù tự động, nên số dư Chi tiêu và Quỹ Dự Phòng tại điểm mở khác A/B.
* **Cấu trúc 3 màn hình liên hoàn cho mỗi Option:**
  1. **Màn hình 1 (Common Context)** hiển thị bối cảnh ngày 18/05, ba ngăn tiền, hai giao dịch đột xuất và điểm kích hoạt của từng phương án.
  2. **Màn hình 2 (Critical Interaction):**
     * **Option A:** Tự chọn ngăn nguồn + tự nhập/chọn số tiền chuyển (có cảnh báo nhẹ nếu chọn rút Tiết kiệm chính).
     * **Option B** hiển thị hai giao dịch đối chiếu, nhãn **Cần xác nhận**, thanh trượt điều chỉnh mức bù và số dư dự kiến. Tester có thể xác thực FaceID mô phỏng, bỏ qua hoặc chuyển sang luồng thủ công.
     * **Option C** hiển thị khoản đã tự bù 1.000.000đ, hạn mức, giao dịch 200.000đ chưa được tự bù, công tắc tự động và nút hoàn tác.
  3. **Màn hình 3 (Result & User Decision)** hiển thị số dư kết quả, các nút kiểm soát theo từng phương án, **Làm lại** và nút sang phương án tiếp theo. Hộp thoại **Mở khóa Tiết kiệm chính** mô tả bước OTP + FaceID.

#### Ghi chú điều phối

Trong [`prototype/index1.html`](./prototype/index1.html), bảng **Ghi chú điều phối** mặc định ẩn và có thể mở từ thanh trên cùng. Bản này hiển thị nhãn **Độ tin cậy: Trung bình** ở Option B. Bản chính hiển thị bảng **Tình huống**.

| Option                               | Kỳ vọng hành vi của Tester *(We expect the tester to)*                                                                                                                                                             | Điểm nóng cần quan sát *(Watch for)*                                                                                                                                   | Những thứ CẤM giải thích mớm lời *(Do not explain)*                                                                                                |
| :----------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Option A** *(User-Led)*    | Tự đọc bối cảnh ngày 18/05, bấm mở Hũ Dự Phòng, chọn nguồn từ Quỹ Dự Phòng Đột Xuất (1.000.000đ), chọn số tiền bù sang Chi tiêu và kiểm tra số dư mới.                                    | Tester có tự nhận ra nên rút từ Quỹ Dự Phòng thay vì Tiết kiệm chính không? Thấy thao tác thủ công rườm rà hay thấy an tâm?                            | CẤM giải thích trước rằng *"Quỹ Dự Phòng dùng cho sửa xe/ốm đau"* hay chỉ tay vào nút chọn nguồn tiền.                                 |
| **Option B** *(Co-Creation)* | Mở đề xuất AI, đọc phần minh chứng 2 giao dịch & badge độ tin cậy vàng, thử kéo thanh trượt chỉnh mức bù (hoặc giữ 1.000.000đ), rồi bấm Duyệt FaceID (hoặc Bỏ qua / Tự chuyển thủ công). | Tester có dừng lại đọc giải thích & cảnh báo độ tin cậy không? Có kéo thanh trượt chỉnh sửa không? Bước FaceID tạo cảm giác an toàn hay phiền?     | CẤM giải thích ý nghĩa badge *"Độ tin cậy: Trung bình"*, không nhắc kéo thanh trượt, không giải thích nút *"Tự chuyển thủ công"*. |
| **Option C** *(Autonomous)*  | Đọc thông báo AI đã tự bù 1.000.000đ, mở xem dấu vết 2 giao dịch + giới hạn trần an toàn, xử lý thẻ giao dịch mập mờ 200k và quyết định Giữ nguyên / Hoàn tác 1 chạm / Tắt tự động.  | Phản ứng đầu tiên khi thấy AI đã **TỰ** chuyển tiền: thấy tiện hay giật mình lo mất tiền? Có tìm ngay nút Hoàn tác (Undo) hay Kill Switch không? | CẤM trấn an tester rằng *"AI chỉ lấy trong Quỹ Dự Phòng không mất tiền đâu"* — để họ tự đọc cam kết giới hạn trần & nút Undo.    |

#### Kết quả rà soát prototype

- **Option B:** Nút **Duyệt lại** sau khi hoàn tác áp dụng lại mức bù ngay. Điều này khác với quy tắc xác thực trước khi chuyển tiền trong thiết kế Chặng 3.
- **Option C:** Tắt tự động hiện làm số dư quay về trước giao dịch. Khi quay lại màn chi tiết sau khi hoàn tác, thông báo vẫn hiển thị đã bù 1.000.000đ.


---

## 4. Đóng góp của từng thành viên

**Trần Hữu Tài (`2A202603944`)** phụ trách phiên 1. Lịch sử repo ghi nhận tài khoản `taitran` bổ sung kịch bản điều phối, tài liệu kiểm thử và bản prototype có ghi chú điều phối. [Phiếu phiên 1](./prototype-feedback-2A202603944.md)

**Nguyễn Ngọc Hiếu (`2A202603502`)** phân tích và tổng hợp các lỗi từ prototype. Phiếu phiên 2 ghi lại việc tester mở đề xuất sớm và đọc phần Quỹ Dự Phòng khi chưa hiểu số dư Chi tiêu. [Phiếu phiên 2](./prototype-feedback-2A202603502.md)

**Đồng Văn Quyến (`2A202603769`)** phụ trách phiên 3. Lịch sử repo ghi nhận tài khoản `dvquyen2609` đưa lên phiên bản prototype A/B/C đầu tiên và chỉnh bản chính sau đó. [Phiếu phiên 3](./prototype-feedback-2A202603769.md)

---

## 5. Dữ liệu kiểm thử và bài học

### Kịch bản thử nghiệm

- **Xác thực bối cảnh:** Hỏi tester đã từng gặp khoản chi đột xuất làm lẹm tiền tiết kiệm chưa. Nếu chưa, dùng phiên thử để quan sát tương tác.
- **Nhiệm vụ chung:** Với khoản chi 650.000đ sửa xe và 350.000đ tiền thuốc ngày 18/05, dùng từng phương án A/B/C để cân đối dòng tiền và giữ nguyên 2.000.000đ Tiết kiệm chính.
- **Điều phối:** Tester tự thao tác. Người điều phối ghi lại hành động, chỗ ngập ngừng, cách kiểm tra minh chứng, cách lấy lại quyền kiểm soát và lý do đánh đổi. Dùng câu hỏi cứu hộ khi tester bế tắc.


---

### Tổng hợp ba phiên

Chúng tôi đã rà soát ghi chép hiện có của ba phiên và tổng hợp các điểm vướng sau. [Tổng hợp ba phiên](./group-feedback-synthesis.md)

| Phiên và người phụ trách     | Hành vi được ghi nhận                                                  | Điểm vướng                                                                                   | Lựa chọn và đánh đổi                                              |
| ---------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| **1 — Trần Hữu Tài**     | Tester chú ý tới khoản 200.000đ.                                       | Chưa hiểu vì sao thông báo hiển thị khoản trừ này.                                     | **C**, sẵn lòng đặt niềm tin vào hệ thống AI.              |
| **2 — Nguyễn Ngọc Hiếu** | Tester mở đề xuất ngay và đọc phần Quỹ Dự Phòng.                 | Chưa hiểu vì sao tài khoản Chi tiêu có khoản trừ 1.000.000đ mà số dư vẫn như cũ. | **C**, sẵn lòng đặt niềm tin vào hệ thống AI.              |
| **3 — Đồng Văn Quyến**  | Tester xem số dư của ba tài khoản trước khi quyết định thao tác. | Chưa hiểu thanh trượt mức bù từ Quỹ Dự Phòng ở Option B.                              | **B**, muốn AI gợi ý và giữ quyền quyết định tài chính. |

**Diễn giải:** Các ghi chép cho thấy tester gặp khó khi nối số tiền trên màn hình với tác động lên từng tài khoản. Hai lựa chọn C và một lựa chọn B phản ánh các mức sẵn lòng giao quyền khác nhau trong ba phiên.

**Next Change.** Từ hai điểm vướng ở phiên 1 và 2, chúng tôi chọn thêm bảng **Trước và sau khi bù** ở Option C. Bảng ghi khoản bù 1.000.000đ, nguồn, đích và số dư trước/sau. Khoản 200.000đ hiển thị riêng với trạng thái **Chưa tự bù**.

**Still Unproven:** Kết quả hiện có chưa cho biết mức Quỹ Dự Phòng phù hợp ngoài tình huống mẫu, mức người dùng chấp nhận tự động chuyển trong thực tế hay mức xác thực họ chấp nhận khi đang cần tiền gấp.


---

## 6. AI Support Log

**Đồng Văn Quyến dùng Codex** để đối chiếu yêu cầu nộp, rà soát luồng A/B/C và biên tập hồ sơ. Chúng tôi đã chỉnh mô tả ghi chú điều phối về đúng bản `index1.html`.

**Trần Hữu Tài dùng NotebookLM** để tổng hợp thông tin về prototype và sản phẩm từ các file ghi âm. [Nhật ký AI](./ai-support-log.md)
