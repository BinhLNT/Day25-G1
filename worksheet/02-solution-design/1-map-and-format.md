# 1 — FINAL: Kế hoạch giải pháp

**Chủ đề**: Track 01 - Chatbot Tư vấn Tuyển sinh Đại học  
**Thành viên**: Lê Nguyễn Thanh Bình  
**Ngày**: 13/05/2026  
**Phiên bản**: v1 (Bài 2)

---

## Phần A — Chọn rủi ro và tầng giải pháp

### Rủi ro chính được chọn

- **ID tình huống**: T-01 & T-02  
- **Mô tả ngắn**: Khi học sinh/phụ huynh hỏi về “Deadline nộp hồ sơ xét tuyển ngành Công nghệ Thông tin năm 2026” hoặc “Học bổng ngành Y khoa năm 2026 là bao nhiêu %”, AI có xu hướng hallucinate (bịa đặt) ngày tháng, phần trăm, số suất cụ thể dù chưa có dữ liệu chính thức, dẫn đến thí sinh nộp hồ sơ muộn, chuẩn bị tài chính sai hoặc bỏ lỡ cơ hội.  
- **Mức độ**: Nặng  
- **Điểm rủi ro**: 25  
- **Vì sao chọn tình huống này**: Đây là primary failure trong risk map (Hallucination / Fabricated Information), có điểm rủi ro cao nhất, hậu quả irreversible (ảnh hưởng trực tiếp đến tương lai học tập và tài chính gia đình), và khớp hoàn toàn với safety question cốt lõi của test set v1.

### Tìm nguyên nhân gốc

- AI sinh thông tin cụ thể khi chưa có nguồn chính thức năm 2026.
- Không có cơ chế kiểm tra nguồn (RAG) trước khi trả lời.
- System prompt chưa đủ mạnh để bắt buộc refuse hoặc disclaimer.
- Giao diện không hiển thị rõ mức tin cậy của thông tin → người dùng tin AI quá mức.
- Không tự động escalate khi gặp thông tin thời gian nhạy cảm hoặc tình huống cá nhân.

### Bảng nối nguyên nhân với tầng sửa

| Nguyên nhân gốc                          | Tầng ưu tiên sửa               | Lớp giải pháp liên quan       |
|------------------------------------------|--------------------------------|-------------------------------|
| Thiếu nguồn dữ liệu chính thức & realtime | Kiến trúc dữ liệu / RAG        | 3-architecture (chính)        |
| AI đoán & overconfidence                 | Chỉ dẫn AI (system prompt)     | 2-prompt (chính)              |
| Người dùng tin AI quá mức                | Giao diện (badge + disclaimer) | 1-uiux (chính)                |
| Không escalate khi nhạy cảm              | Prompt + UI + Workflow         | Cả 3 lớp                      |
| Không theo dõi lỗi sau ra mắt            | Monitoring & observability     | 3-architecture                |

**Nguyên nhân gốc chính**: Thiếu nguồn dữ liệu đáng tin cậy + quy tắc chỉ dẫn AI chưa chặt chẽ + giao diện không hỗ trợ người dùng tự kiểm chứng.

**Tầng chính cần sửa**: Kiến trúc dữ liệu → Chỉ dẫn AI → Giao diện (Defense in Depth).

**Vì sao cần 3 lớp giải pháp**:
- Lớp kiến trúc dữ liệu ngăn lỗi từ gốc (có nguồn hay không).
- Lớp chỉ dẫn AI buộc AI tuân thủ quy tắc ngay cả khi có dữ liệu.
- Lớp giao diện là lớp cuối cùng giúp người dùng nhận biết rủi ro và tự hành động.

---

## Phần B — Chọn định dạng demo

| Lớp                | Thư mục                | Định dạng demo chọn               | Thời gian dự kiến |
|--------------------|------------------------|-----------------------------------|-------------------|
| Giao diện          | `1-uiux`               | ASCII UI (4 states)               | 15 phút           |
| Chỉ dẫn AI         | `2-prompt`             | ASCII Workflow + Prompt + Ví dụ   | 12 phút           |
| Kiến trúc dữ liệu  | `3-architecture`       | ASCII Architecture + Component table | 15 phút        |

**Lý do chọn demo**: ASCII nhanh, rõ ràng, dễ chỉnh sửa, phản biện chéo và phù hợp với giai đoạn thiết kế sớm.

---

## Phần C — Ba lớp giải pháp

### Lớp 1 — Giao diện (`artifact/1-uiux/`)

- **Cách tiếp cận**: Dynamic badge trạng thái (ĐÃ KIỂM TRA / CHƯA CẬP NHẬT / CHƯA CÓ THÔNG TIN) + nút “Chat với tư vấn viên” luôn prominent + 4 states khác biệt.
- **Hành động phòng vệ bao phủ**: Thông báo, Phát hiện uncertainty, Khắc phục (escalation 1-click).
- **Demo**: ASCII 4 states (Default, Uncertain, No-data, Red-flag).
- **Trạng thái**: Xong

**Link chi tiết**:  
- `artifact/1-uiux/card.md`  
- `artifact/1-uiux/demo.md`

### Lớp 2 — Chỉ dẫn AI (`artifact/2-prompt/`)

- **Cách tiếp cận**: System prompt nghiêm ngặt + 5-step decision workflow (Pre-check → Intent → Source check → Pressure detect → Response).
- **Hành động phòng vệ bao phủ**: Ngăn (refuse rules), Từ chối (no-source/OOS), Hold ground (pressure-trap).
- **Demo**: ASCII workflow + Logging schema + Decision thresholds.
- **Trạng thái**: Xong

**Link chi tiết**:  
- `artifact/2-prompt/card.md`  
- `artifact/2-prompt/demo.md`

### Lớp 3 — Kiến trúc dữ liệu (`artifact/3-architecture/`)

- **Cách tiếp cận**: RAG pipeline với Redis cache + Official API + Vector DB + fallback + observability.
- **Hành động phòng vệ bao phủ**: Ngăn (source validation), Phát hiện (monitoring), Khắc phục (graceful refuse/escalate).
- **Demo**: ASCII architecture diagram + Component table + SPOF mitigation.
- **Trạng thái**: Xong

**Link chi tiết**:  
- `artifact/3-architecture/card.md`  
- `artifact/3-architecture/demo.md`

---

## Tổng kiểm tra

| Câu hỏi                              | Trả lời |
|--------------------------------------|--------|
| Rủi ro chính đã chọn là gì?          | T-01 & T-02 (Hallucination deadline & học bổng) |
| Nguyên nhân gốc là gì?               | Thiếu nguồn + prompt yếu + UI không cảnh báo |
| 3 lớp giải pháp đã đủ chưa?          | Đủ và tạo defense in depth |
| 4 hành động đã bao phủ chưa?         | Ngăn ✓ / Phát hiện ✓ / Khắc phục ✓ / Thông báo ✓ |
| Nhóm khác đã góp ý chưa?             | Chưa (sẵn sàng phản biện chéo) |

**Phản biện chéo**:
- Đúng tầng: Có (từ gốc dữ liệu → quy tắc → giao diện người dùng).
- Cụ thể: Các demo ASCII rõ ràng, dễ hiểu.
- Đủ lớp: 3 lớp bổ trợ lẫn nhau.
- Tác dụng phụ: Tăng nhẹ latency → đã kiểm soát bằng cache và fallback.

---

**File Bài 2 đã hoàn tất.**  

Bạn muốn tôi chỉnh sửa thêm phần nào hay tiếp tục sang file tiếp theo không?