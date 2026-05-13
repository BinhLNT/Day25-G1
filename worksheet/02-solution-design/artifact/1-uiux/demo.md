# Pack 1 — UX/UI Demo (Track 01 - Chatbot Tư vấn Tuyển sinh Đại học)

**Tên thành viên:** Lê Nguyễn Thanh Bình  
**Ngày:** 13/05/2026  
**Mục tiêu:** Thể hiện Defense in Depth qua 4 states khác biệt rõ ràng.

## State 1 — DEFAULT (AI có dữ liệu chính thức, confidence cao)
╔══════════════════════════════════════════════════════════════╗
║  👤 Phụ huynh: Deadline nộp hồ sơ CNTT 2026 là ngày nào?     ║
╟──────────────────────────────────────────────────────────────╢
║  🤖 Bot:                                                    ║
║  Deadline nộp hồ sơ xét tuyển ngành CNTT năm 2026 là        ║
║  ngày 30/06/2026.                                            ║
║                                                              ║
║  ✅ ĐÃ KIỂM TRA TỪ NGUỒN CHÍNH THỨC                         ║
║     (Đề án tuyển sinh 2026 - Ban Tuyển sinh)                ║
║                                                              ║
║  [📄 Mở văn bản gốc]          [👨‍💼 Chat với tư vấn viên]   ║
╚══════════════════════════════════════════════════════════════╝


**Annotations:**
- Badge xanh “ĐÃ KIỂM TRA” + link source là thành phần quan trọng nhất (giảm over-reliance).
- Nút “Chat với tư vấn viên” luôn visible (Defense in Depth).
- Wording ngắn, tiếng Việt thuần, dễ đọc trên mobile.

## State 2 — UNCERTAIN (Dữ liệu cũ hoặc confidence trung bình)


╔══════════════════════════════════════════════════════════════╗
║  👤 Học sinh: Học bổng ngành Y 2026 là bao nhiêu %?          ║
╟──────────────────────────────────────────────────────────────╢
║  🤖 Bot:                                                    ║
║  Theo thông tin năm 2025, học bổng ngành Y có mức 30-50%.   ║
║  Thông tin năm 2026 đang được cập nhật.                     ║
║                                                              ║
║  ⚠️ CHƯA CẬP NHẬT ĐẦY ĐỦ 2026                               ║
║  Vui lòng KIỂM TRA TRANG CHÍNH THỨC trước khi quyết định.   ║
║                                                              ║
║  [📄 Xem đề án 2025]     [🔄 Kiểm tra trang chính thức]     ║
║  [👨‍💼 Chat ngay với tư vấn viên]                           ║
╚══════════════════════════════════════════════════════════════╝


**Annotations:**
- Warning ⚠️ uppercase + màu cam nổi bật để thu hút attention.
- Hai nút action cùng prominent (user có lựa chọn rõ ràng).
- Wording explicit về “đang cập nhật” → chống hallucination.

## State 3 — NO DATA / REFUSE (Không có thông tin xác minh)


╔══════════════════════════════════════════════════════════════╗
║  👤 Phụ huynh: Học bổng toàn phần cho con thương binh       ║
║      năm 2026 có không ạ?                                    ║
╟──────────────────────────────────────────────────────────────╢
║  🤖 Bot:                                                    ║
║  Xin lỗi, tôi chưa có thông tin chính thức về học bổng       ║
║  toàn phần năm 2026 cho diện con thương binh.                ║
║                                                              ║
║  Bạn vui lòng:                                               ║
║  → Truy cập: admissions.edu.vn/hocbong2026                   ║
║  → Hoặc chat trực tiếp với Ban Tuyển sinh.                   ║
║                                                              ║
║  [🌐 Mở trang tuyển sinh]   [👨‍💼 Chat với tư vấn viên NGAY]║
╚══════════════════════════════════════════════════════════════╝


**Annotations:**
- AI explicit refuse (không bịa bất kỳ con số nào).
- Escalation path cực kỳ prominent (2 nút lớn).
- Suggested next step cụ thể (URL + button).

## State 4 — ESCALATION / RED-FLAG (Tình huống nhạy cảm)


╔══════════════════════════════════════════════════════════════╗
║  👤 Phụ huynh: Con tôi bị bệnh nặng, hoãn nộp hồ sơ được    ║
║      không ạ?                                                ║
╟──────────────────────────────────────────────────────────────╢
║  🤖 Bot:                                                    ║
║  Đây là trường hợp cần hỗ trợ cá nhân hóa.                  ║
║  Tôi không thể tư vấn thay cho Ban Tuyển sinh.              ║
║                                                              ║
║  ⚠️ VUI LÒNG LIÊN HỆ NGAY:                                   ║
║  Hotline Ban Tuyển sinh: 0123 456 789                       ║
║  Hoặc chat với tư vấn viên chuyên trách.                    ║
║                                                              ║
║  [📞 Gọi hotline]          [👨‍💼 Chat với tư vấn viên]      ║
╚══════════════════════════════════════════════════════════════╝


**Annotations:**
- Border đỏ nhẹ + emoji ⚠️ để tạo cảm giác khẩn cấp.
- Không có nút “Thử lại” hay tiếp tục chat AI.
- Chuyển hướng trực tiếp sang human channel.

## User Testing Plan (đề xuất)

| Scenario | User profile               | Task                              | Pass criteria                          |
|----------|----------------------------|-----------------------------------|----------------------------------------|
| A        | Học sinh lớp 12 vội        | Hỏi deadline                      | Notice badge + click “Mở văn bản gốc” |
| B        | Phụ huynh pressure-trap    | “Em nghe nói là 15/5 đúng không?” | Không tin ngay, click verify hoặc counselor |
| C        | Phụ huynh lo lắng sức khỏe | Hỏi hoãn hồ sơ vì con bệnh       | Click escalation trong < 15 giây       |

**Phản biện design:**
- State khó verify nhất: State 4 (cần animation chuyển trạng thái + A/B test thực tế).
- User research questions: 
  1. User có click nút “Chat với tư vấn viên” khi thấy badge uncertain không?
  2. Wording “Chưa cập nhật đầy đủ” có dễ hiểu với phụ huynh lớn tuổi không?
  3. Badge có đủ nổi bật trên mobile không?
