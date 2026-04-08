# UX exercise — VN Airlines Chatbot Neo

## Sản phẩm: Chatbot Neo — VN Airlines (Trợ lý hỗ trợ khách hàng)

## 4 paths

### 1. Khi AI đúng
- **Trường hợp:** Người dùng hỏi các câu đơn giản với đầy đủ thông tin như "Lịch bay Hà Nội đi Phú Quốc số hiệu VN1237".
- **Hành động:** AI xử lý được, trả về đúng thông tin.


### 2. Khi AI không chắc
- **Trường hợp:** Người dùng không nhớ mã số vé hoặc cung cấp thông tin không đầy đủ.
- **Vấn đề:** AI không đưa ra đề xuất (suggestion) mà chỉ liên tục hỏi lại những thông tin về mã số vé/ mã số hiệu máy bay còn thiếu.
- **UI:** Hiện thông báo yêu cầu nhập lại, dễ gây vòng lặp luẩn quẩn.

### 3. Khi AI sai
- **Trường hợp:** Người dùng hỏi về giá vé hiện tại nhưng AI trả về dữ liệu cũ (ví dụ: giá tiền từ năm 2025).
- **Vấn đề:** AI chưa cập nhật dữ liệu thời gian thực hoặc lấy nhầm nguồn dữ liệu lỗi thời.
- **Hậu quả:** Cung cấp thông tin sai lệch cho khách hàng.

### 4. Khi mất niềm tin
- **Trường hợp:** Sau khi nhận thông tin sai hoặc bị hỏi lại nhiều lần, người dùng rời bỏ chatbot.
- **Giải pháp:** Cần có nút "Fallback" để kết nối trực tiếp với tư vấn viên (người thật).

## Path yếu nhất: Path 2 (AI không chắc)
- **Lý do:** Khi không chắc chắn, AI không có khả năng suy luận để gợi ý hướng giải quyết khác mà chỉ lặp lại câu hỏi, khiến người dùng cảm thấy máy móc và bế tắc.
- **Thiếu hụt:** Chưa có cơ chế gợi ý thông minh dựa trên các dữ liệu liên quan.

## Gap marketing vs thực tế
- **Marketing:** Quảng cáo là "Trợ lý số thông minh", hỗ trợ 24/7 cho check-in, mua vé, tra cứu dặm bay.
- **Thực tế:** Hệ thống vẫn hoạt động chủ yếu theo dạng rule-based (dựa trên các nút bấm/menu có sẵn) kết hợp NLP cơ bản. 
- **Gap lớn nhất:** Người dùng kỳ vọng một AI có khả năng hiểu ngôn ngữ tự nhiên (LLM) và xử lý linh hoạt, nhưng thực tế chatbot vẫn còn phụ thuộc nhiều vào các kịch bản cứng nhắc.

## Sketch
![](sketch.jpg)

- **As-is (Hiện tại):** Người dùng hỏi → Hỏi lại thông tin (nếu thiếu) → Tra cứu (Lịch bay/Số vé) → Trả kết quả → Nếu không hiểu: User bị kẹt trong vòng lặp hỏi lại.

- **To-be (Cải tiến):** Người dùng hỏi → Nếu thông tin thiếu/không chắc chắn: AI hiện gợi ý hoặc lựa chọn thay thế → Nếu vẫn không giải quyết được: Hiện nút **Fallback** kết nối tư vấn viên ngay lập tức → AI học từ phản hồi của tư vấn viên để cải thiện lần sau.