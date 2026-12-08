# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: Làm một mình (không có nhóm bàn)
- Thành viên và ngành: Nguyễn Đức Hải — Y tế / symptom checker / health assistant

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Y tế / symptom checker / health assistant (Nguyễn Đức Hải) | Cao. AI ảnh hưởng trực tiếp tới sức khỏe và tính mạng; bệnh nhân khó phản đối khi không có chuyên môn y khoa | Opportunity loss (mất cơ hội chăm sóc y tế — case Optum), Injury (tổn hại sức khỏe — case NEDA Tessa), Dignity loss (phân biệt chủng tộc — case Optum), Misinformation (khuyến nghị sai — case IBM Watson) | System message và grounding + Model và dữ liệu huấn luyện (giả thuyết — case Optum); Safety system + System message (giả thuyết — case NEDA Tessa); Model và dữ liệu huấn luyện (giả thuyết — case IBM Watson) | Cao. Bác sĩ cần review trước khi áp dụng quyết định điều trị; chatbot sức khỏe cần cơ chế chuyển người khi gặp triệu chứng nghiêm trọng hoặc câu hỏi ngoài phạm vi |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Y tế là ngành high stakes cao nhất trong các case đã phân tích vì AI trực tiếp ảnh hưởng tới sức khỏe và tính mạng. Quyết định sai của AI y tế có thể dẫn đến bệnh nhân không được điều trị kịp thời (case Optum), nhận lời khuyên có hại cho sức khỏe tâm thần (case NEDA Tessa), hoặc nhận phác đồ điều trị ung thư không an toàn (case IBM Watson). | Thuật toán Optum thiên lệch chủng tộc, ảnh hưởng hơn 200 triệu người tại Mỹ (Nguyễn Đức Hải — Y tế); NEDA Tessa đưa lời khuyên ăn kiêng có hại cho người mắc rối loạn ăn uống (Nguyễn Đức Hải — Y tế) |
| Harm nào hay lặp lại? | Opportunity loss (mất cơ hội) và Injury (tổn hại sức khỏe) là hai loại harm xuất hiện ở nhiều case nhất. Opportunity loss xuất hiện ở cả case Optum (mất cơ hội chăm sóc) và case NEDA (mất nguồn hỗ trợ tâm lý). Injury/harmful advice xuất hiện ở case NEDA và case IBM Watson. | Optum — bệnh nhân da đen mất cơ hội nhận chăm sóc bổ sung (Nguyễn Đức Hải — Y tế); NEDA Tessa — lời khuyên có hại cho sức khỏe tâm thần (Nguyễn Đức Hải — Y tế); IBM Watson — khuyến nghị điều trị không an toàn (Nguyễn Đức Hải — Y tế) |
| Layer nào hay bắt đầu lỗi? | Model và dữ liệu huấn luyện là layer xuất hiện nhiều nhất (cả 3 case đều có, dù đều là giả thuyết do nguồn không công bố kiến trúc). System message và grounding cũng xuất hiện ở 2/3 case (Optum, NEDA). Safety system xuất hiện ở case NEDA (thiếu quy tắc chặn lời khuyên về calo). Lưu ý: tất cả đều là giả thuyết vì không có nguồn nào công bố chi tiết kiến trúc kỹ thuật. | Optum — dữ liệu chi phí y tế phản ánh bất bình đẳng lịch sử, giả thuyết (Nguyễn Đức Hải — Y tế); NEDA Tessa — thiếu quy tắc chặn lời khuyên về calo, giả thuyết (Nguyễn Đức Hải — Y tế); IBM Watson — huấn luyện trên ca bệnh giả lập, giả thuyết (Nguyễn Đức Hải — Y tế) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Y tế cần human-in-the-loop chặt nhất vì sai một lần là khó sửa lại: bệnh nhân đã bỏ lỡ điều trị vì thuật toán thiên lệch (case Optum), người mắc rối loạn ăn uống đã nhận lời khuyên có hại khi không có chuyên gia kiểm tra (case NEDA Tessa). Đặc biệt, case NEDA cho thấy rõ nhất hậu quả của việc thay thế hoàn toàn con người bằng AI: gỡ bỏ nhân viên tư vấn → chatbot đưa lời khuyên sai → gỡ chatbot → không còn nguồn hỗ trợ nào cho gần 70.000 người/năm. | NEDA Tessa — thay thế hoàn toàn nhân viên tư vấn bằng chatbot, chatbot đưa lời khuyên sai, phải gỡ, không còn nguồn hỗ trợ (Nguyễn Đức Hải — Y tế); Optum — thuật toán quyết định trước khi bác sĩ xem xét, bệnh nhân da đen bị bỏ lỡ (Nguyễn Đức Hải — Y tế) |
