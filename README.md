# Lab Ngày 19 — Human–AI Micro-prototypes & Testing (Nhóm BoDoiSongSat)

## 1. Case của nhóm
- **Case kế thừa từ Ngày 17:** Case 6 — *Meeting notes: Biên bản và chia việc tự động*
- **Danh sách thành viên:** Xem chi tiết tại [TEAM.md](TEAM.md).

---

## 2. Hypothesis Problem (Khóa từ Insight Summary Ngày 17)
- **Phát biểu vấn đề (5 thành tố):**
  > Khi **đang họp nhóm**, **người kiêm ghi chép** gặp khó khi **phải vừa họp lấy thông tin mới, vừa phải ghi xuống thông tin cũ** bởi **không có thời gian ngừng trong lúc họp**, dẫn đến **bị phân tâm trong thảo luận và sau buổi họp phải mất công tổng hợp lại**.
- **Bằng chứng từ Ngày 17 ủng hộ giả thuyết:**
  - **P2 (Lâm phỏng vấn, `00:28–00:37`):** *"Thì mình sẽ có một người sẽ đại diện chụp lại một tờ giấy note xong rồi thả vào nhóm Zalo, xong rồi là ai làm gì thì sẽ tự thả tim xác nhận."*
  - **P1 (Hải phỏng vấn, `00:41–00:53`):** *"Thì lúc họp thì leader sẽ giao việc bằng miệng và kiểu là không ghi gì hết. Còn mình thì tự note leader đưa gì cho mình ở trên điện thoại thôi..."*
- **Ẩn số then chốt cần kiểm chứng hôm nay:**
  1. Người ghi chép muốn AI tự ghi toàn bộ rồi duyệt sau họp, hay muốn tự ghi nhanh lúc họp + AI vá chỗ bị miss (nhất là cuộc họp quan trọng), hay AI tự gửi thẳng?
  2. Mức độ tin tưởng vào bản tóm tắt của AI và thời gian họ sẵn sàng bỏ ra để đối chiếu lại trước khi gửi cho cả nhóm.

---

## 3. Three Solution Options
*(Chi tiết ma trận 70/30, Distance Check và Human–AI Decision Table xem tại [three-option-design-sheet.md](three-option-design-sheet.md); link trải nghiệm xem tại [prototype-link.md](prototype-link.md).)*

- **Option A (Tự trị thấp — In-line Copilot):** Người dùng tự ghi chú nhanh trong lúc họp; bấm gọi AI để bổ sung những đoạn bị miss từ audio (có tô vàng đoạn AI nghe chưa chắc + timestamp).
- **Option B (Tự trị trung bình — Co-creation Workspace):** AI tự ghi âm và soạn sẵn bản nháp tóm tắt + danh sách việc sau họp (chia 2 cột đối chiếu transcript gốc, gắn badge *"Cần kiểm tra"*); chờ người duyệt/sửa rồi mới gửi.
- **Option C (Tự trị cao — Autonomous Agent):** AI tự ghi âm, tóm tắt, chia việc và tự động gửi thẳng vào nhóm chat kèm nhãn *"Do AI tạo tự động"* và tag `[Chờ xác nhận]`; người dùng sửa nhanh, thu hồi hoặc yêu cầu thành viên xác nhận lại.

---

## 4. Đóng góp của từng thành viên
- **Bùi Văn Lâm (2A202603400):**
  - Đề xuất khóa nhánh PH3 từ bằng chứng Ngày 17, định hình 3 cơ chế đối lập A/B/C và hoàn thiện Human–AI Decision Table (4 trụ cột: Expectation, Agency, Evidence chống hallucination, Control & Recovery).
  - Phụ trách dựng Option A/B trong bộ khung micro-prototype HTML (`prototype-day19-case6.html`), trang ngữ cảnh trung tính (`tester-brief-day19.html`) và kịch bản điều phối (`facilitator-notes-day19.txt`).
  - Trực tiếp điều phối phiên test P2 (`evidence/test-P2-Lam-2026-12-03.mp4`) và viết [prototype-feedback-2A202603400.md](prototype-feedback-2A202603400.md).
- **Đoàn Công Hải (2A202603739):**
  - Tham gia phản biện thiết kế cơ chế chống hallucination, thiết kế Option C (Autonomous Agent với nhãn AI và xác nhận chéo từ người nhận việc).
  - Trực tiếp điều phối phiên test P1 (`evidence/test-P1-Hai-2026-12-03.mp4`), viết [prototype-feedback-2A202603739.md](prototype-feedback-2A202603739.md) và cùng tổng hợp bài nộp nhóm.

---

## 5. Dữ liệu kiểm thử & Bài học
> Lưu ý: Nhóm BoDoiSongSat gồm **2 thành viên**, đã thực hiện **2 phiên kiểm thử độc lập** với người dùng thật (kèm video ghi hình nén tại `evidence/`).

- **Phiếu ghi nhận từng phiên:**
  - [prototype-feedback-2A202603739.md](prototype-feedback-2A202603739.md) *(Đoàn Công Hải — P1 chọn **C**)*
  - [prototype-feedback-2A202603400.md](prototype-feedback-2A202603400.md) *(Bùi Văn Lâm — P2 thích **C** nhất về độ tiện, đánh giá **B** an toàn hơn)*
- **Tổng hợp & Quyết định Next Change:** Xem [group-feedback-synthesis.md](group-feedback-synthesis.md).
  - **Next Change:** Giữ luồng tự động của **Option C** nhưng bổ sung **bước hoãn gửi ngắn / duyệt nhanh 1 chạm** cho riêng mục `[Chờ xác nhận]` trước khi nổ thông báo tới cả nhóm.
  - **Still Unproven:** Với cuộc họp thật dài 45–60 phút, người dùng có kiên nhẫn nghe lại audio gốc không và phản ứng của các thành viên khác khi nhận tin nhắn AI tự gửi là gì.

---

## 6. AI Support Log
- Nhóm sử dụng **Antigravity** để hỗ trợ đối chấp Chặng 1–3, cấu trúc bảng Human–AI Decision Table, viết mã HTML/CSS/JS cho 3 micro-prototype A/B/C, soạn khung kịch bản điều phối Chặng 5, nén 2 video test xuống ~5 MB và hỗ trợ trích xuất timestamp/quote từ 2 video thật.
- Hai thành viên tự kiểm tra, phản biện chọn Data Fixture (họp đồ án 15 phút), tách ghi chú điều phối ra khỏi giao diện HTML, trực tiếp chạy 2 phiên test và rà soát lại toàn bộ dữ liệu trước khi chốt Next Change.
- Chi tiết xem tại [ai-support-log.md](ai-support-log.md).
