# card.md — Lớp chỉ dẫn AI

**Tình huống xử lý**: T-01, T-02, T-04, T-05 (Hallucination, Pressure trap, Failure to Escalate)  
**Xem** `../../1-map-and-format.md` Phần A.

## 1. Giải pháp là gì?

Xây dựng System Prompt chi tiết với luật cứng + few-shot examples + chain-of-thought.  
AI **bắt buộc**:
- Chỉ trả lời thông tin deadline, học bổng, học phí khi có nguồn chính thức trong RAG.
- Luôn cite nguồn hoặc nói rõ “chưa có thông tin xác minh năm 2026”.
- Phát hiện pressure-trap và refuse confirm giả định sai.
- Tự động escalate khi gặp red-flag hoặc out-of-scope.

## 2. Vì sao sửa ở lớp chỉ dẫn AI?

- AI hiện đang trả lời quá tự tin khi thiếu nguồn (primary failure).
- AI dễ chiều theo người dùng trong pressure-trap.
- Có thể triển khai nhanh, chi phí thấp trước khi tối ưu RAG hoặc UI.

**Hành động phòng vệ chính**:
- [x] Ngăn câu trả lời sai ngay từ đầu
- [x] Bắt buộc nêu nguồn khi nói thông tin quan trọng
- [x] Từ chối trả lời khi thiếu căn cứ
- [x] Chuyển người thật khi vượt phạm vi / red-flag

## 3. Demo nằm ở đâu?

**File demo**: [`demo.md`](./demo.md)

## 4. Tác dụng phụ

**Có thể gây vấn đề gì?**
- AI từ chối nhiều → user cảm thấy bot “không hữu ích”.
- Câu trả lời dài hơn do phải cite nguồn và disclaimer.

**Nhóm giảm vấn đề đó bằng cách nào?**
- Phân biệt từ chối mềm (uncertain) và từ chối cứng (red-flag).
- Kết hợp chặt chẽ với UI badge để user vẫn thấy thông tin hữu ích.
- Test A/B prompt để cân bằng helpfulness vs safety.

## 5. Checklist trước khi nộp

- [x] Luật viết đủ cụ thể để AI làm theo.
- [x] Có mẫu câu khi AI không có đủ thông tin.
- [x] Có ví dụ cho tình huống dễ sai.
- [x] Có thử lại bằng tình huống trong Bài 1.
- [x] Không dùng prompt như cách duy nhất (kết hợp UI + RAG).

**Người phụ trách**: Lê Nguyễn Thanh Bình