# card.md — Lớp giao diện

**Tình huống xử lý**: T-01, T-02, T-05 (Hallucination & Failure to Escalate)  
**Xem** `../../1-map-and-format.md` Phần A.

## 1. Giải pháp là gì?

Khi chatbot trả lời về deadline, học bổng, học phí hoặc các thông tin thời gian nhạy cảm, giao diện sẽ hiển thị **dynamic state** với badge rõ ràng (ĐÃ KIỂM TRA / CHƯA CẬP NHẬT / CHƯA CÓ THÔNG TIN), nút mở nguồn chính thức và nút “Chat với tư vấn viên” luôn prominent. Nếu AI không có dữ liệu hoặc gặp red-flag, giao diện chuyển ngay sang refuse + escalation path 1-click.

## 2. Vì sao sửa ở lớp giao diện?

- Người dùng (học sinh/phụ huynh) dễ tin AI quá mức vì chatbot nằm trên website chính thức của trường.
- Rủi ro xảy ra ngay tại khoảnh khắc đọc câu trả lời (real-work consequence: nộp hồ sơ, chuẩn bị tài chính).
- Giao diện là lớp phòng vệ cuối cùng khi prompt hoặc RAG vẫn còn sót lỗi.

**Hành động phòng vệ chính**:
- [x] Thông báo rõ giới hạn (badge + disclaimer)
- [x] Phát hiện dấu hiệu thiếu nguồn
- [x] Chuyển người thật khi cần (prominent button)
- [x] Giúp người dùng kiểm tra lại nguồn (link trực tiếp)

## 3. Demo nằm ở đâu?

**File demo**: [`demo.md`](./demo.md)

**Định dạng demo**: Phác thảo ASCII (4 states)

## 4. Tác dụng phụ

**Có thể gây vấn đề gì?**
- Làm UI hơi phức tạp hơn, người dùng có thể cảm thấy “cảnh báo nhiều”.
- Tăng cognitive load nếu badge xuất hiện quá thường xuyên.

**Nhóm giảm vấn đề đó bằng cách nào?**
- Chỉ hiển thị badge mạnh khi rủi ro cao (deadline, học bổng, sức khỏe).
- Sử dụng wording ngắn gọn, tiếng Việt thuần.
- A/B test để tối ưu vị trí và tần suất nút escalation.

## 5. Checklist trước khi nộp

- [x] Giải pháp gắn đúng với rủi ro chính.
- [x] Demo nhìn vào là hiểu vấn đề được chặn ở đâu.
- [x] Có đủ trạng thái bình thường và trạng thái lỗi.
- [x] Có cách chuyển sang người thật.
- [x] Câu chữ ngắn, không đổ hết trách nhiệm cho người dùng.

**Người phụ trách**: Lê Nguyễn Thanh Bình