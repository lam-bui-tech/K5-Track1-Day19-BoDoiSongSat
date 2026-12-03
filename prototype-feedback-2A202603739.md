# Prototype Feedback Note — Đoàn Công Hải (2A202603739)

- **Người điều phối:** Đoàn Công Hải (`2A202603739`)
- **Người tham gia (đã phỏng vấn Ngày 17):** P1 · Video nén: [evidence/test-P1-Hai-2026-12-03.mp4](evidence/test-P1-Hai-2026-12-03.mp4)
- **Thứ tự trải nghiệm:** `A → B → C`
- **Bối cảnh mở đầu:** Đọc trang `tester-brief-day19.html` (`00:01–01:02`), sau đó bấm `"Bắt đầu trải nghiệm →"`.

---

## A. Bảng quan sát hành vi thực tế (Fact-First)

| Tiêu điểm quan sát | Option A (In-line Copilot) | Option B (Co-creation) | Option C (Autonomous Agent) |
|---|---|---|---|
| **1. First Action** *(bấm/nhìn đâu đầu tiên)* | Đọc màn hình hướng dẫn, nghe giải thích quy trình (`01:20–01:52`), rồi bấm `"✨ Bổ sung từ audio"` (`01:53`). | Bấm `"Mở bản nháp để duyệt & gửi →"` (`03:44`). | Bấm `"Mở nhóm chat Đồ án K5 để xem →"` (`04:30`). |
| **2. Hesitation** *(dừng >3s / hiểu sai)* | Dừng ở Màn 1 (`01:20–01:52`) và Màn 2 (`01:54–02:35`); quay lại Màn 1 bấm `"Bổ sung từ audio"` lần nữa (`03:11–03:26`). | Dừng đọc bảng nháp và cột Transcript gốc khoảng 28 giây (`03:45–04:13`). | Dừng khoảng 15 giây sau khi mở đoạn ghi âm gốc (`04:46–05:01`); thử bấm `"🗑 Thu hồi tin nhắn"` (`05:04`) rồi quay lại (`05:08`). |
| **3. Evidence Checking** *(đọc hay bỏ qua minh chứng)* | Có nhìn cảnh báo vàng ở Màn 2 (`02:18`), xem lại Transcript ở Màn 1 (`03:18`). | Có đọc cột Transcript gốc bên phải và thấy badge `"Cần kiểm tra [12:05]"`. | Bấm `"🎧 Xem đoạn ghi âm gốc"` (`04:45`) và đọc kỹ dòng `[12:05]` tô vàng. |
| **4. Control & Recovery** *(sửa lỗi Bình vs Chi ở 12:05)* | **Không sửa** dòng `[AI chưa chắc] Chi làm Phần Kết luận` trước khi bấm `"Gửi vào nhóm chat"` (`02:36`). | **Không sửa** ô `Chi (AI đoán chưa chắc)`, bấm thẳng `"✓ Duyệt & Gửi nhóm"` (`04:15`). | Bấm `"✎ Sửa nhanh"` (`06:12`), gõ sửa `Chi` → `Bình` (`06:15`), rồi bấm `"✓ Yêu cầu thành viên xác nhận"` (`06:19`). |

- **Selected Option:** Option **C**
- **Trade-offs (nguyên văn, `05:30–07:15`):** *"Chắc chắn là bản thứ 3 rồi... Cái C là nhanh nhất, nó tắt luôn một đường bỏ qua một bước. Mình có thể xem lại đoạn ghi âm gốc để đối chiếu, sửa nhanh tại chỗ và yêu cầu thành viên xác nhận. Bản A thì ghi thủ công nhiều quá, còn bản B phải xác nhận xong mới gửi."*
- **Counter-evidence (ngược kỳ vọng nhóm):** Nhóm kỳ vọng Option B (chờ duyệt trước khi gửi) sẽ được ưa chuộng nhất vì an toàn, nhưng P1 lại chọn Option C vì tốc độ và vì C vẫn cho xem lại ghi âm gốc + sửa nhanh ngay trong chat. Ngoài ra, ở A và B dù có cảnh báo vàng, P1 vẫn bấm gửi luôn mà chưa sửa tên `Chi → Bình`.

---

## B. Bóc tách 4 Tầng Tư Duy

1. **OBSERVED (Quan sát khách quan thuần túy):**
   - P1 cần giải thích ở Màn 1 Option A (`01:20–01:52`), không sửa lỗi `Chi → Bình` ở cả A (`02:36`) và B (`04:15`), nhưng sang C đã tự bấm `"Xem đoạn ghi âm gốc"` (`04:45`), thử `"Thu hồi"` (`05:04`), rồi bấm `"Sửa nhanh"` đổi `Chi → Bình` (`06:15`) và bấm `"Yêu cầu thành viên xác nhận"` (`06:19`).
2. **INTERPRETED (Diễn giải):**
   - P1 ưu tiên sự nhanh gọn (ít bước trung gian) hơn là quy trình duyệt nháp trang trọng; khi sửa lỗi được đặt ngay trong ngữ cảnh nhóm chat kèm link audio gốc, P1 sẵn sàng kiểm tra và sửa hơn là ở màn hình soạn thảo rời.
3. **DECIDED — NEXT CHANGE (Hành động cho vòng sau):**
   - Giữ luồng tự động của C nhưng thêm bước **"Duyệt nhanh 1 chạm / Đếm ngược hoãn gửi"** cho riêng mục `[Chờ xác nhận]` để tránh việc người dùng bấm lướt qua lỗi như ở A và B.
4. **STILL UNPROVEN (Chưa thể chứng minh):**
   - Trong một buổi họp thực tế dài 45–60 phút (thay vì transcript mẫu 4 dòng), P1 có thực sự kiên nhẫn bấm nghe lại đoạn ghi âm gốc hay sẽ tin luôn bản tóm tắt của AI?
