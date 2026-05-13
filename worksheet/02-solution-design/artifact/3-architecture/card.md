### 2. File `card.md` (Pack 3 — Lớp kiến trúc dữ liệu)

# card.md — Lớp kiến trúc dữ liệu

**Tình huống xử lý**: T-01, T-02, T-03 (Hallucination về deadline, học bổng, học phí)  
**Xem** `../../1-map-and-format.md` Phần A.

## 1. Giải pháp là gì?

Xây dựng RAG pipeline chặt chẽ với primary source (admissions.edu.vn official API/database), Redis cache, vector DB, và fallback rõ ràng.  
Mọi câu trả lời về thông tin thời gian nhạy cảm phải đi qua source check. Nếu cache miss + API fail hoặc similarity thấp → hệ thống tự động refuse + escalate thay vì để LLM đoán.

## 2. Vì sao sửa ở lớp kiến trúc dữ liệu?

- Nguyên nhân gốc của hallucination là thiếu nguồn dữ liệu đáng tin cậy và realtime.
- AI hiện đang dựa vào kiến thức tĩnh hoặc sinh ra thông tin thay vì tra cứu.
- Cần kiểm soát data flow trước khi response được sinh ra.

**Hành động phòng vệ chính**:
- [x] Ngăn lỗi bằng nguồn dữ liệu đúng
- [x] Phát hiện khi nguồn thiếu hoặc lỗi
- [x] Khắc phục bằng refuse + escalate
- [x] Ghi lại lỗi để cải thiện (monitoring)

## 3. Demo nằm ở đâu?

**File demo**: [`demo.md`](./demo.md)

## 4. Tác dụng phụ

**Có thể gây vấn đề gì?**
- Tăng latency (thêm RAG hop).
- Phụ thuộc vào API admissions.edu (có thể down mùa tuyển sinh).
- Chi phí vận hành vector DB và cache.

**Nhóm giảm vấn đề đó bằng cách nào?**
- Cache TTL 24h cho thông tin ít thay đổi + invalidation khi có update chính thức.
- Fallback graceful (refuse + suggest URL).
- Monitoring chặt + alert sớm để team can thiệp.

## 5. Checklist trước khi nộp

- [x] Sơ đồ cho thấy dữ liệu đi từ đâu đến đâu.
- [x] Có bước kiểm tra nguồn trước khi AI trả lời.
- [x] Có cách xử lý khi thiếu dữ liệu.
- [x] Có cách chuyển sang người thật.
- [x] Có cách theo dõi lỗi lặp lại.

**Người phụ trách**: Lê Nguyễn Thanh Bình