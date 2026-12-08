# 3 · Case study 1 — Thuật toán phân bổ chăm sóc sức khỏe thiên lệch chủng tộc (Optum)

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Optum (thuộc UnitedHealth Group) · thuật toán dự đoán rủi ro sức khỏe để phân bổ bệnh nhân vào chương trình chăm sóc bổ sung (care management program) |
| 2. Thời gian, địa điểm / bối cảnh | Dữ liệu nghiên cứu từ 2013–2015, bài nghiên cứu công bố tháng 10/2019 · Mỹ · thuật toán được sử dụng rộng rãi trong hệ thống bảo hiểm y tế và bệnh viện |
| 3. AI được dùng để làm gì | Dự đoán mức độ rủi ro sức khỏe của bệnh nhân dựa trên dữ liệu y tế, từ đó xác định ai được nhận vào chương trình chăm sóc bổ sung (high-risk care management) |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Thuật toán dùng chi phí y tế (healthcare cost) làm proxy cho nhu cầu sức khỏe (health need). Do người da đen lịch sử được chi ít tiền y tế hơn với cùng mức bệnh, thuật toán đánh giá họ "khỏe hơn" thực tế, dẫn đến ít được chọn vào chương trình chăm sóc bổ sung. Đây là sự kiện đã xảy ra, được nghiên cứu và công bố trên tạp chí Science. |
| 5. Số liệu có nguồn | Thuật toán được sử dụng trên hơn 200 triệu người tại Mỹ [2]. <br> Nghiên cứu phân tích gần 50.000 bệnh nhân: 6.079 tự nhận là người da đen và 43.539 tự nhận là người da trắng [1][2]. <br> Trong nhóm bệnh nhân được xếp "rủi ro rất cao", người da đen có nhiều hơn 26,3% bệnh mãn tính so với người da trắng (dù cùng điểm rủi ro) [2]. <br> Nếu sửa thiên lệch, tỷ lệ bệnh nhân da đen được nhận vào chương trình chăm sóc bổ sung sẽ tăng từ 17,7% lên 46,5% [1]. |
| 6. Nguồn | [1] Obermeyer Z, Powers B, Vogeli C, Mullainathan S · "Dissecting racial bias in an algorithm used to manage the health of populations" · Science · 25/10/2019 · https://pubmed.ncbi.nlm.nih.gov/31649194/ <br> [2] Starre Vartan · "Racial Bias Found in a Major Health Care Risk Algorithm" · Scientific American · 24/10/2019 · https://www.scientificamerican.com/article/racial-bias-found-in-a-major-health-care-risk-algorithm/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo nguồn [1][2]): thuật toán dùng chi phí y tế làm proxy cho nhu cầu sức khỏe; ở cùng điểm rủi ro, bệnh nhân da đen bệnh nặng hơn đáng kể so với bệnh nhân da trắng; người da đen có nhiều hơn 26,3% bệnh mãn tính ở cùng ngưỡng rủi ro; sửa thiên lệch sẽ tăng tỷ lệ bệnh nhân da đen nhận chăm sóc từ 17,7% lên 46,5%. <br> **Nhận định của tôi:** việc dùng chi phí y tế làm proxy cho sức khỏe là một lựa chọn thiết kế hệ thống, có thể bắt đầu từ lớp system message/grounding (chọn biến đầu vào) chứ không chỉ từ model; đây là suy luận, nguồn không phân tích kiến trúc hệ thống cụ thể. <br> **Chưa có bằng chứng:** nguồn không công bố tên cụ thể của thuật toán hay nhà phát triển; không rõ bao nhiêu bệnh nhân da đen đã thực sự bị từ chối chăm sóc bổ sung do thuật toán; không rõ các bệnh viện và công ty bảo hiểm cụ thể nào đã sử dụng thuật toán này (nguồn [2] nói "eight of the top U.S. health insurance companies" và "two major hospitals" nhưng không nêu tên). |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc thuật toán chấm điểm rủi ro sức khỏe cho bệnh nhân và quyết định ai được đưa vào chương trình chăm sóc bổ sung **trước khi** bác sĩ hoặc nhân viên y tế xem xét |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân da đen (không được chọn vào chương trình chăm sóc dù bệnh nặng hơn); bệnh nhân da trắng (có thể nhận chăm sóc không tương xứng với mức cần thiết); bác sĩ và nhân viên y tế (ra quyết định dựa trên dữ liệu sai lệch); công ty bảo hiểm và bệnh viện (rủi ro pháp lý và uy tín); hệ thống y tế công (bất bình đẳng trong phân bổ nguồn lực) |
| 3. Failure mode | Thiên lệch (bias / fairness) — có căn cứ: nguồn [1][2] cho thấy thuật toán dùng chi phí y tế làm proxy cho nhu cầu sức khỏe, dẫn đến kết quả lệch bất lợi cho người da đen vì chi phí y tế lịch sử của họ thấp hơn dù bệnh nặng tương đương hoặc hơn |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **System message và grounding** (chọn chi phí y tế làm biến proxy cho nhu cầu sức khỏe) kết hợp với **Model và dữ liệu huấn luyện** (dữ liệu chi phí y tế phản ánh bất bình đẳng lịch sử trong tiếp cận y tế). Nguồn không công bố kiến trúc hệ thống; suy luận dựa trên mô tả của Obermeyer et al. rằng thuật toán dự đoán chi phí thay vì dự đoán bệnh |
| 5. Harm xảy ra là gì? | Bệnh nhân da đen: bị xếp hạng rủi ro thấp hơn thực tế, dẫn đến ít được chọn vào chương trình chăm sóc bổ sung — mất cơ hội điều trị (đã xảy ra, nguồn [1] xác nhận qua dữ liệu). Bác sĩ: dựa vào điểm rủi ro sai lệch để phân bổ nguồn lực chăm sóc (đã xảy ra). Công ty bảo hiểm/bệnh viện: rủi ro pháp lý về phân biệt đối xử trong chăm sóc sức khỏe (nguy cơ). Hệ thống y tế: tái tạo và khuếch đại bất bình đẳng chủng tộc có sẵn trong dữ liệu (đã xảy ra). |
| 6. Harm lens | Opportunity loss (mất cơ hội chăm sóc y tế) · Dignity loss (phân biệt đối xử dựa trên chủng tộc) |
| 7. Severity | Cao: nguồn [2] cho thấy ở cùng điểm rủi ro, người da đen có nhiều hơn 26,3% bệnh mãn tính so với người da trắng, tức bệnh nhân da đen bệnh nặng hơn đáng kể nhưng bị xếp cùng mức rủi ro — ảnh hưởng trực tiếp tới cơ hội nhận chăm sóc y tế |
| 8. Scale | Lớn: thuật toán được sử dụng trên hơn 200 triệu người tại Mỹ [2]. Nếu sửa thiên lệch, tỷ lệ bệnh nhân da đen được nhận chăm sóc bổ sung sẽ tăng từ 17,7% lên 46,5% [1], cho thấy phạm vi ảnh hưởng rất rộng |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity Cao vì nguồn [2] mô tả rõ mức chênh lệch 26,3% bệnh mãn tính ở cùng ngưỡng rủi ro, chạm trực tiếp tới sức khỏe và cơ hội điều trị. Scale dựa trên con số "hơn 200 triệu" người chịu ảnh hưởng từ Scientific American [2] và tỷ lệ 17,7% → 46,5% từ bài nghiên cứu gốc [1]. Probability và Frequency chưa đánh giá được vì nguồn không cung cấp tỷ lệ cụ thể về xác suất một bệnh nhân da đen cụ thể bị ảnh hưởng hoặc tần suất thuật toán đưa ra kết quả sai lệch. |
