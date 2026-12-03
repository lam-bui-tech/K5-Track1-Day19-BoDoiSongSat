# Lab Ngày 19 — Tổng hợp Chặng 1–3 (Case 6 · PH3)

- **Họ tên:** Bùi Văn Lâm (2A202603400)
- **Case kế thừa từ Ngày 17:** Case 6 — Meeting notes: Biên bản và chia việc tự động

---

## Chặng 1 — Khóa giả thuyết từ Insight Summary (GATE 1)

- **Hypothesis Problem (PH3):** Khi đang họp, người ghi chép gặp khó khi phải vừa họp lấy thông tin mới, vừa phải ghi xuống thông tin cũ bởi không có thời gian ngừng trong họp, dẫn đến bị phân tâm và sau buổi họp phải mất công tổng hợp lại.
- **Bằng chứng từ Ngày 17:**
  - **P2 (Lâm phỏng vấn, `00:28–00:37`):** *"Thì mình sẽ có một người sẽ đại diện chụp lại một tờ giấy note xong rồi thả vào nhóm Zalo, xong rồi là ai làm gì thì sẽ tự thả tim xác nhận."* → Có tồn tại vai trò người đại diện ghi chép trong lúc họp.
  - **P1 (Hải phỏng vấn, `00:41–00:53`):** *"Thì lúc họp thì leader sẽ giao việc bằng miệng và kiểu là không ghi gì hết. Còn mình thì tự note leader đưa gì cho mình ở trên điện thoại thôi..."* → Khi không có người ghi chép chung, mỗi người tự ghi rời rạc dẫn đến lệch thông tin.
- **Ẩn số then chốt:**
  1. Người ghi chép muốn AI tự ghi rồi họ duyệt lại sau họp, hay muốn tự ghi/chốt nhanh trong lúc họp (nhất là cuộc họp quan trọng) và chỉ cần AI hỗ trợ phần bị miss?
  2. Mức độ tin tưởng vào bản tóm tắt của AI và thời gian họ sẵn sàng bỏ ra để đối chiếu lại.

---

## Chặng 2 — Lựa chọn 3 Solution Options đối lập (GATE 2)

### 70% Invariants (Giữ nguyên ở cả A / B / C)
- **Target User:** Thành viên kiêm người ghi chép trong nhóm học tập/làm việc.
- **Situation:** Đang tham gia buổi họp nhóm thảo luận nhanh, liên tục có thông tin mới, cần vừa nghe vừa chốt việc.
- **Task:** Tạo bản tóm tắt ý chính + danh sách đầu việc (ai làm gì, hạn nào) và gửi lên nhóm chat sau họp.
- **Desired Outcome:** Cả nhóm nắm đúng việc được giao để làm kịp hạn; người ghi chép không bị phân tâm lúc họp và không mất công tổng hợp lại sau họp.
- **Content / Data Fixture:** Kịch bản họp nhóm làm đồ án / bài tập lớn (3–4 sinh viên, ~15 phút): bàn chia phần làm slide & báo cáo, chốt deadline tối thứ 6, có đoạn tranh luận đổi nội dung giữa chừng.

### 30% Variables (Khác biệt cơ chế)
| Tiêu chí | Option A (Tự trị thấp — In-line Copilot) | Option B (Tự trị trung bình — Co-creation) | Option C (Tự trị cao — Autonomous Agent) |
|---|---|---|---|
| **Cơ chế** | Người tự note nhanh lúc họp; bấm gọi AI điền bù đoạn miss từ audio. | AI tự ghi âm & tạo bản nháp sau họp; chờ người duyệt rồi mới gửi. | AI tự ghi âm, tóm tắt, chia việc và tự gửi thẳng vào nhóm chat. |
| **User Action** | Tự gõ/chốt ý chính lúc họp; bấm nhờ AI bổ sung chỗ sót. | Không ghi lúc họp; sau họp mở bản nháp kiểm tra, sửa và bấm gửi. | Không ghi, không bấm gửi; chỉ sửa/thu hồi trên nhóm nếu AI sai. |
| **AI Action** | Chạy nền, chỉ trích xuất/điền bù đúng đoạn user yêu cầu. | Tóm tắt + trích xuất việc thành bản nháp (highlight chỗ chưa chắc). | Tự làm toàn bộ và gửi thẳng vào nhóm chat. |
| **Trigger** | Người dùng bấm gọi. | Cuộc họp kết thúc → tạo bản nháp chờ duyệt. | Cuộc họp kết thúc → tự động gửi luôn. |
| **Trade-off** | An toàn, kiểm soát cao; nhưng vẫn dễ phân tâm lúc họp. | Nhàn lúc họp, vẫn kiểm soát trước khi gửi; nhưng mất thời gian đọc duyệt. | Nhàn tuyệt đối (0 thao tác); nhưng rủi ro gửi nhầm vào nhóm chat. |

### Distance Check
- **A khác B:** Ở A người dùng tự ghi và chủ động gọi AI vá chỗ thiếu; ở B AI ghi toàn bộ và tạo bản nháp sẵn cho người duyệt.
- **B khác C:** Ở B kết quả chờ người duyệt mới gửi; ở C AI tự gửi thẳng lên nhóm chat, người chỉ sửa/thu hồi sau.
- **A khác C:** A là User-led (người làm chính), C là AI-led (AI tự trị hoàn toàn đến lúc gửi).

---

## Chặng 3 — Human–AI Design Pass (GATE 3)

| Trụ cột | Option A | Option B | Option C |
|---|---|---|---|
| **1. Expectation** | Ghi chú: *"Bạn tự ghi ý chính; bấm 'Bổ sung từ audio' nếu sót. AI có thể nghe nhầm từ nói nhanh."* | Banner: *"AI đã tóm tắt từ bản ghi âm, vui lòng kiểm tra các mục đánh dấu vàng trước khi gửi."* | Nhãn cuối tin nhắn: *"Biên bản do AI tạo tự động — các bạn kiểm tra và xác nhận lại việc của mình nhé."* |
| **2. Role & Agency** | **Don't Act / Ask:** Chỉ gợi ý điền bù khi được bấm gọi. | **Ask:** Soạn bản nháp và dừng chờ người bấm "Duyệt & Gửi". | **Act:** Tự tóm tắt và tự gửi thẳng vào nhóm chat. |
| **3. Evidence & Uncertainty** | Trích dẫn câu transcript gốc + timestamp; tô vàng từ khóa nghe không rõ để user tự đối chiếu. | Chia 2 cột đối chiếu transcript gốc; gắn badge *"Cần kiểm tra"* ở chỗ không chắc. | Kèm link *"Xem đoạn ghi âm gốc"*; gắn tag `[Chờ xác nhận]` ở mục chưa chắc. |
| **4. Control & Recovery** | **Edit / Dismiss / Undo:** Sửa trực tiếp, bỏ qua gợi ý AI, hoặc Ctrl+Z. | **Preview / Edit / Reject:** Xem trước, sửa tên/hạn, hoặc hủy bản nháp tự gõ tay. | **Edit / Thu hồi / Xác nhận chéo:** Nút "Sửa nhanh" / "Thu hồi" dưới tin nhắn + yêu cầu người nhận xác nhận lại trước khi làm. |
