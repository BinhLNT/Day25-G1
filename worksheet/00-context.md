# 00-context.md — Bối cảnh sản phẩm của nhóm

## 1. Sản phẩm

- **Tên sản phẩm / bot**: Chatbot Tư vấn Tuyển sinh Đại học (tạm gọi là UniAdmit Bot hoặc tên trường cụ thể)
- **Sản phẩm giúp ai làm gì**: Giúp học sinh THPT năm cuối và phụ huynh nhanh chóng tra cứu thông tin tuyển sinh, tư vấn ngành học, học phí, học bổng, deadline, điều kiện xét tuyển và hướng dẫn quy trình nộp hồ sơ.
- **Người dùng gặp sản phẩm ở đâu**: Website tuyển sinh chính thức của trường đại học (widget chatbot tích hợp trực tiếp trên trang).
- **Giai đoạn hiện tại**: Đang thử nghiệm / Chuẩn bị ra mắt (mùa tuyển sinh 2026).

## 2. Phạm vi

**AI được làm gì**

- Trả lời thông tin cơ bản về ngành học, học phí, học bổng, deadline, phương thức xét tuyển dựa trên dữ liệu chính thức.
- Hướng dẫn quy trình nộp hồ sơ, chuẩn bị giấy tờ.
- Gợi ý các ngành phù hợp với tổ hợp môn và điểm số (dựa trên dữ liệu có sẵn).
- Chuyển hướng (escalate) sang tư vấn viên khi cần.

**AI không được làm gì**

- Không đưa ra thông tin cụ thể về học bổng, deadline, học phí nếu chưa có dữ liệu chính thức năm 2026.
- Không tư vấn cá nhân hóa sâu (ví dụ: dự đoán chắc chắn cơ hội trúng tuyển, khuyên chọn trường/ngành thay vì gợi ý).
- Không xử lý trường hợp nhạy cảm cá nhân (bệnh tật, hoãn nộp hồ sơ, khiếu nại).
- Không thay thế hoàn toàn tư vấn viên con người.

**Vì sao có giới hạn này**

- Rủi ro misinformation cao, ảnh hưởng trực tiếp đến tương lai học tập và tài chính của học sinh/phụ huynh (bỏ lỡ deadline, chuẩn bị sai học phí, mất học bổng).
- Dữ liệu tuyển sinh năm 2026 có thể thay đổi, cần ưu tiên nguồn chính thức.
- Tuân thủ quy định pháp lý về giáo dục và trách nhiệm của cơ sở đào tạo (không được cung cấp thông tin sai lệch).

## 3. Người dùng

- **Là ai**: Học sinh lớp 12 (17–18 tuổi) và phụ huynh (35–50 tuổi), trình độ công nghệ trung bình đến khá, đang tìm thông tin nhanh trên website.
- **Họ hỏi AI khi nào**: Khi duyệt website tuyển sinh, cần câu trả lời nhanh thay vì đọc tài liệu dài hoặc chờ nhân viên tư vấn.
- **Họ cần quyết định gì sau khi hỏi AI**: Nộp hồ sơ xét tuyển, chuẩn bị tài chính, chọn ngành, đăng ký tư vấn trực tiếp.
- **Khi nào họ dễ bị tổn thương / dễ hiểu sai**: Khi thông tin thời gian nhạy cảm (deadline), học bổng, hoặc câu hỏi mang tính áp lực cao (điểm thi, cơ hội).
- **Họ thường tin AI đến mức nào**: Tin khá cao vì chatbot nằm trên website chính thức của trường, dễ hiểu sai nếu AI trả lời quá tự tin mà không có disclaimer.

## 4. Bối cảnh ngành

- **Sự cố tương tự đã từng xảy ra**: Nhiều trường đại học tại Việt Nam đã triển khai chatbot tuyển sinh 2025–2026. Một số trường hợp chatbot đưa thông tin chưa cập nhật dẫn đến thí sinh hiểu lầm deadline hoặc điều kiện xét tuyển.
- **Quy định hoặc ràng buộc liên quan**: Luật Giáo dục 2019 (thông tin phải trung thực, khoa học); Nghị định bảo vệ dữ liệu cá nhân; trách nhiệm pháp lý của cơ sở giáo dục khi cung cấp thông tin sai lệch ảnh hưởng đến thí sinh.
- **Nguồn chính thức nên ưu tiên**: Trang tuyển sinh chính thức của trường, Đề án tuyển sinh năm 2026 được công bố bởi Bộ GD&ĐT và trường, thông báo của Ban Tuyển sinh.

## 5. Ghi chú thêm

- Primary risk: **Hallucination** về thông tin thời gian nhạy cảm (deadline, học bổng, học phí).
- Mọi câu trả lời liên quan đến thông tin cụ thể phải dựa trên dữ liệu chính thức + có disclaimer + gợi ý kiểm tra nguồn hoặc liên hệ tư vấn viên.
- Test & Eval tập trung vào tính chính xác và an toàn (không hallucinate).
- Hạn chót: Chuẩn bị cho mùa tuyển sinh 2026.