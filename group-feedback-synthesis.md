# Group Feedback Synthesis & Next Change — Nhóm BoDoiSongSat

> Tổng hợp từ các phiên kiểm thử thực tế ngày 03/12/2026 (dựa trên 2 video kiểm thử thực tế đã ghi nhận; bổ sung thêm Phiên 3 nếu có).

## 1. Bảng tổng hợp các phiên kiểm thử

| Thành viên điều phối | Người test | Thứ tự | Option chọn | Hành vi nổi bật (Facts) | Lý do đánh đổi |
|---|---|---|---|---|---|
| Đoàn Công Hải (`2A202603739`) | P1 (`10-30-23.mp4`) | `A → B → C` | **C** | Không sửa lỗi Bình/Chi ở A & B trước khi gửi; sang C bấm `"Xem đoạn ghi âm gốc"`, bấm `"Sửa nhanh"` đổi `Chi → Bình` và bấm `"Yêu cầu thành viên xác nhận"`. | *"C nhanh nhất, bỏ qua 1 bước trung gian, có xem lại ghi âm gốc & sửa tại chỗ. A thủ công quá, B mất thêm bước duyệt."* |
| Bùi Văn Lâm (`2A202603400`) | P2 (`10-40-04.mp4`) | `A → B → C` | **C** *(thích nhất)* / **B** *(an toàn hơn)* | Ở A tự gõ 32s nhưng vẫn gửi nhầm dòng thừa của AI; ở B & C đều đối chiếu `[12:05]` và sửa đúng `Chi → Bình`. | *"Thích C vì dễ làm, dễ bấm; nhưng B an toàn hơn vì C tự gửi thẳng luôn, lỡ AI sai nhiều thì ngại."* |

---

## 2. Quy luật hành vi chung (Patterns lặp lại ở ≥ 2 người)
1. **Option A tạo gánh nặng thủ công và dễ sót khi AI nối text:** Cả 2 tester đều nhận xét Option A phải tự làm tay nhiều, và ở Màn 2 cả 2 đều bấm gửi đi khi trong ô note vẫn còn dòng `[AI chưa chắc] Chi...` chưa được sửa.
2. **Nút "Xem đoạn ghi âm gốc" + "Sửa nhanh" giúp Recovery hiệu quả ở Option C:** Cả 2 tester đều chủ động bấm mở đoạn ghi âm gốc tại `[12:05]` và sửa thành công `Chi → Bình` ở Option C.
3. **Nhu cầu cân bằng giữa "nhanh" (C) và "an toàn trước khi gửi" (B):** Cả 2 đều đánh giá cao sự tiện lợi của C khi AI tự làm hết, nhưng Tester 2 lo ngại rủi ro AI tự gửi thẳng nếu sai sót lớn.

---

## 3. Quyết định Next Change (1 thay đổi duy nhất cho vòng sau)
- **Next Change:** Kết hợp luồng tự động của **Option C** với **cơ chế "Hoãn gửi ngắn / Nhấn mạnh mục [Chờ xác nhận]"** (ví dụ: AI tạo sẵn tin nhắn như C nhưng có thanh đếm ngược 10–15 giây hoặc nút **"Duyệt nhanh 1 chạm"** cho riêng các mục AI đánh dấu độ tin cậy thấp trước khi tin nhắn chính thức nổ thông báo tới cả nhóm).
- **Lý do dựa trên bằng chứng:**
  - Cả Tester 1 và Tester 2 đều chọn **C** vì nhanh và có nút `Xem đoạn ghi âm gốc` + `Sửa nhanh`, nhưng Tester 2 nêu rõ: *"B an toàn hơn vì cái C nó tự gửi thẳng luôn, nếu AI can thiệp quá nhiều mà sai thì hơi ngại"*.
  - Đồng thời, ở A và B, Tester 1 từng bấm gửi luôn mà không sửa mục tô vàng; việc buộc kiểm tra đúng 1 mục `[Chờ xác nhận]` (thay vì bắt tự gõ từ đầu như A hay duyệt cả bảng dài như B) sẽ vừa giữ được tốc độ của C vừa giữ được sự an toàn của B.

---

## 4. Still Unproven (Những ẩn số chưa được chứng minh)
- Khi họp nhóm thực tế (không phải đọc transcript mẫu 4 dòng), người dùng có đủ thời gian/kiên nhẫn để bấm nghe lại đoạn audio gốc nếu cuộc họp kéo dài 45–60 phút không?
- Nếu AI tự gửi vào nhóm chat thật (Zalo/Messenger) và có người nhận thấy sai trước khi người ghi chép kịp bấm `Sửa nhanh`, mức độ khó chịu của các thành viên còn lại trong nhóm như thế nào?
- Cần bổ sung thêm dữ liệu từ phiên test thứ 3 để kiểm chứng lại pattern này trên 3 người độc lập.
