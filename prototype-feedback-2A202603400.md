# Prototype Feedback Note — Bùi Văn Lâm (2A202603400)

- **Người điều phối:** Bùi Văn Lâm (`2A202603400`)
- **Người tham gia (đã phỏng vấn Ngày 17):** P2 · Video nén: [evidence/test-P2-Lam-2026-12-03.mp4](evidence/test-P2-Lam-2026-12-03.mp4)
- **Thứ tự trải nghiệm:** `A → B → C`
- **Bối cảnh mở đầu:** Đọc trang `tester-brief-day19.html` (`00:18–01:08`), tóm tắt lại đúng bối cảnh họp nhóm đồ án muốn ghi lại ai làm phần nào để gửi lên nhóm, rồi bấm `"Bắt đầu trải nghiệm →"`.

---

## A. Bảng quan sát hành vi thực tế (Fact-First)

| Tiêu điểm quan sát | Option A (In-line Copilot) | Option B (Co-creation) | Option C (Autonomous Agent) |
|---|---|---|---|
| **1. First Action** *(bấm/nhìn đâu đầu tiên)* | Đọc Transcript gốc bên dưới (`01:40`) rồi **tự gõ tay** vào ô note (`01:43–02:15`), sau đó mới bấm `"✨ Bổ sung từ audio"` (`02:16`). | Bấm `"Mở bản nháp để duyệt & gửi →"` (`03:02`). | Bấm `"Mở nhóm chat Đồ án K5 để xem →"` (`04:07`). |
| **2. Hesitation** *(dừng >3s / hiểu sai)* | Mất ~32 giây đọc transcript rồi gõ tay từng dòng (`01:43–02:15`); nhận xét *"tự viết 70%, AI chỉ 30%"*. | Dừng ~30 giây (`03:05–03:35`) đọc cột Transcript gốc bên phải để đối chiếu. | Dừng ~10 giây đọc tin nhắn bot (`04:08–04:18`); băn khoăn việc C tự gửi thẳng không qua bước duyệt sâu (`05:15–05:25`). |
| **3. Evidence Checking** *(đọc hay bỏ qua minh chứng)* | Đọc rất kỹ Transcript gốc trước khi gõ; đọc cảnh báo vàng ở Màn 2 (`02:18`). | Đối chiếu trực tiếp dòng `[12:05]` tô vàng ở cột Transcript gốc bên phải (`03:33`). | Bấm `"🎧 Xem đoạn ghi âm gốc"` (`04:19`) để kiểm tra lại `[12:05]`. |
| **4. Control & Recovery** *(sửa lỗi Bình vs Chi ở 12:05)* | Tự sửa ở Màn 1 (`Chi` → `Bình`), nhưng khi AI chèn thêm `[AI chưa chắc] Chi...` ở Màn 2 thì **không xóa dòng thừa**, bấm gửi luôn (`02:32`). | Bấm vào ô input `Chi (AI đoán chưa chắc)` (`03:35`), xóa và **sửa thành `Bình`** (`03:43`), rồi bấm `"✓ Duyệt & Gửi nhóm"` (`03:50`). | Bấm `"✎ Sửa nhanh"` (`04:22`), sửa `Chi` → `Bình` (`04:27`), rồi bấm `"✓ Yêu cầu thành viên xác nhận"` (`04:30`). |

- **Selected Option:** Option **C** *(thích nhất về độ tiện)* / Option **B** *(an toàn hơn)*
- **Trade-offs (nguyên văn, `04:55–05:25`):** *"Mình rất thích cái C, dễ làm, dễ bấm, bỏ qua được một bước trung gian, có thể xem lại đoạn ghi âm gốc và sửa nhanh tại chỗ. Nhưng mà theo tôi thì B an toàn hơn vì cái C nó tự gửi thẳng luôn, không can thiệp sâu trước khi gửi được — nếu AI can thiệp quá nhiều mà sai thì hơi ngại."*
- **Counter-evidence (ngược kỳ vọng nhóm):** Ở Option A, dù P2 đã tự gõ đúng `Bình` ở Màn 1, cơ chế nối text của AI ở Màn 2 lại làm P2 **gửi nhầm cả 2 dòng (vừa Bình vừa Chi)** vì không xóa phần gợi ý thừa.

---

## B. Bóc tách 4 Tầng Tư Duy

1. **OBSERVED (Quan sát khách quan thuần túy):**
   - P2 tự thao tác 0 lần hỏi trợ giúp qua cả 3 option. Ở A gõ tay 32s nhưng vẫn gửi kèm dòng thừa của AI (`02:32`); ở B (`03:43`) và C (`04:27`) đều đối chiếu `[12:05]` và sửa đúng `Chi → Bình`.
2. **INTERPRETED (Diễn giải):**
   - P2 muốn AI làm sẵn phần nháp để đỡ công gõ tay (ghét sự cồng kềnh của A), thích trải nghiệm gọn của C nhưng vẫn cần một "van an toàn" trước khi tin nhắn chính thức phát tới cả nhóm để tránh ngại nếu AI sai nặng.
3. **DECIDED — NEXT CHANGE (Hành động cho vòng sau):**
   - Bỏ cơ chế nối text thô ở A; kết hợp **C + bước duyệt nhanh 1 chạm / đếm ngược hoãn gửi 10–15s** cho riêng mục `[Chờ xác nhận]` trước khi đẩy thông báo tới nhóm chat.
4. **STILL UNPROVEN (Chưa thể chứng minh):**
   - Nếu có thanh đếm ngược 10–15 giây trước khi AI tự gửi, người dùng có thực sự kịp đọc và can thiệp không hay vẫn để trôi qua?
