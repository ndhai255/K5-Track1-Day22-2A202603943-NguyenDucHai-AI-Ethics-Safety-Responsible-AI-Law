# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Tìm case | AI (Claude) gợi ý 3 case thật trong ngành y tế: thuật toán Optum thiên lệch chủng tộc, NEDA Tessa chatbot, IBM Watson for Oncology | Tự tìm nguồn gốc qua web search, xác minh từng case có thật trên PubMed, Scientific American, Fortune, OECD AI Incidents Monitor | Mở từng đường dẫn và đối chiếu: bài Scientific American xác nhận con số 200 triệu, 26,3%, 17,7%→46,5%; bài Fortune xác nhận 6 nhân viên, ~200 tình nguyện viên, gần 70.000 người/năm; OECD xác nhận NEDA Tessa là AI incident |
| Đọc và tóm tắt nguồn | AI đọc và trích xuất số liệu từ bài Scientific American và Fortune (các nguồn khác bị paywall/403) | Kiểm tra từng con số AI trích ra bằng cách đối chiếu trực tiếp với nội dung bài đã fetch được | Số liệu từ Scientific American khớp. Bài Fortune khớp. Bài STAT News (IBM Watson) bị paywall nên dùng thông tin từ bài Becker's Hospital Review và Fortune làm nguồn phụ để xác nhận |
| Viết bài | AI soạn nội dung Brief Case, Harm Map Worksheet, Industry Risk Snapshot, và bảng tổng hợp dựa trên số liệu đã xác minh | Đọc lại toàn bộ bài, kiểm tra mỗi con số có gắn đúng nguồn, mục 7 có tách đủ 3 phần (đã xác nhận, nhận định, chưa có bằng chứng), Harm Map trường 7–10 chỉ chấm khi có số liệu | Giữ nguyên các trường ghi "Chưa đủ dữ liệu để đánh giá" khi nguồn không cung cấp đủ số liệu (Probability, Frequency ở cả 3 case; Scale ở case 2 và 3). Ghi rõ "giả thuyết" ở trường Layer vì không nguồn nào công bố kiến trúc hệ thống |
| Giải thích thuật ngữ | AI giải thích proxy variable, synthetic training data, escalation failure | Đọc lại định nghĩa trong slide và docs của đề bài | Khớp với 8 kiểu lỗi và 4 lớp system map trong slide |
