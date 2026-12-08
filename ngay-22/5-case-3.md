# 5 · Case study 3 (nếu có) — IBM Watson for Oncology đưa khuyến nghị điều trị ung thư không an toàn

> Brief Case theo [Bước 3a](../docs/04-brief-case.md), rồi Harm Map Worksheet theo [Bước 3b](../docs/05-harm-map.md). Cùng ngành với các case khác, khác sự kiện. Xem [ví dụ Amazon](../docs/02-example.md).

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | IBM · Watson for Oncology — hệ thống AI hỗ trợ quyết định điều trị ung thư |
| 2. Thời gian, địa điểm / bối cảnh | Tài liệu nội bộ IBM từ tháng 6–7/2017, bài điều tra công bố tháng 7/2018 · triển khai tại hơn 55 quốc gia · hợp tác phát triển với Memorial Sloan Kettering Cancer Center |
| 3. AI được dùng để làm gì | Đưa ra khuyến nghị phác đồ điều trị ung thư cho bác sĩ, dựa trên dữ liệu huấn luyện và chuyên môn từ Memorial Sloan Kettering |
| 4. Vấn đề hoặc sự kiện đáng chú ý | Tài liệu nội bộ IBM cho thấy Watson đưa ra các khuyến nghị điều trị ung thư "không an toàn và không chính xác" (unsafe and incorrect). Hệ thống được huấn luyện chủ yếu trên các ca bệnh "giả lập" (synthetic/hypothetical), không phải dữ liệu bệnh nhân thực tế. Khuyến nghị dựa trên chuyên môn của một số ít bác sĩ chuyên khoa thay vì hướng dẫn điều trị hoặc bằng chứng y khoa. Đây là sự kiện đã xảy ra, được STAT News điều tra và công bố. |
| 5. Số liệu có nguồn | IBM triển khai Watson for Oncology tại hơn 55 quốc gia ở châu Á, Bắc Mỹ, Nam Mỹ, châu Âu và châu Úc [2]. <br> Tại Mỹ chỉ có "vài chục bệnh viện" (a few dozen hospitals) áp dụng Watson for Oncology tính đến 2017 [3]. <br> Tài liệu nội bộ IBM từ tháng 6 và 7/2017 ghi nhận Watson đưa ra khuyến nghị không an toàn [1]. <br> Không có trường hợp bệnh nhân tử vong nào được báo cáo do sử dụng Watson for Oncology [1]. |
| 6. Nguồn | [1] Casey Ross, Ike Swetlitz · "IBM's Watson recommended 'unsafe and incorrect' cancer treatments, internal documents show" · STAT News · 25/07/2018 · https://www.statnews.com/2018/07/25/ibm-watson-recommended-unsafe-incorrect-treatments/ <br> [2] "IBM: 5 insights on Watson's oncology performance" · Becker's Hospital Review · truy cập 08/12/2026 · https://www.beckershospitalreview.com/healthcare-information-technology/ibm-5-insights-on-watson-s-oncology-performance/ <br> [3] Casey Ross · "IBM pitched its Watson supercomputer as a revolution in cancer care. It's nowhere close" · STAT News · 05/09/2017 · https://www.statnews.com/2017/09/05/watson-ibm-cancer/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận** (theo nguồn [1][3]): tài liệu nội bộ IBM mô tả Watson đưa khuyến nghị "unsafe and incorrect"; Watson được huấn luyện trên ca bệnh giả lập (synthetic) thay vì dữ liệu bệnh nhân thực; IBM triển khai sản phẩm tại hơn 55 quốc gia [2]; không có trường hợp tử vong được báo cáo [1]; Memorial Sloan Kettering xác nhận an toàn bệnh nhân là ưu tiên hàng đầu và quyết định điều trị vẫn cần phán đoán của bác sĩ. <br> **Nhận định của tôi:** việc huấn luyện trên ca bệnh giả lập thay vì dữ liệu thực cho thấy vấn đề có thể bắt đầu từ lớp model và dữ liệu huấn luyện; đây là suy luận, nguồn không phân tích chi tiết kiến trúc kỹ thuật của Watson. <br> **Chưa có bằng chứng:** không rõ cụ thể bao nhiêu bác sĩ đã làm theo khuyến nghị không an toàn của Watson; không rõ bao nhiêu bệnh nhân bị ảnh hưởng bởi các khuyến nghị sai; IBM nói rằng mô tả trong tài liệu "không chính xác và không còn thời sự" nhưng không phủ nhận sự tồn tại của tài liệu. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khoảnh khắc Watson đưa ra khuyến nghị phác đồ điều trị ung thư cho bác sĩ **trước khi** bác sĩ đưa ra quyết định điều trị cuối cùng |
| 2. Stakeholder bị ảnh hưởng | Bệnh nhân ung thư (có thể nhận phác đồ điều trị không an toàn); bác sĩ chuyên khoa ung thư (nhận khuyến nghị sai từ hệ thống được quảng bá là đáng tin cậy); bệnh viện triển khai Watson (rủi ro pháp lý và uy tín, đầu tư lãng phí); IBM (tổn hại uy tín và niềm tin vào sản phẩm AI y tế) |
| 3. Failure mode | Lời khuyên gây hại (harmful advice) — có căn cứ: nguồn [1] cho thấy tài liệu nội bộ IBM mô tả Watson đưa ra khuyến nghị "unsafe and incorrect". <br> Tin AI quá mức (over-reliance) — nguy cơ: Watson được quảng bá rộng rãi như hệ thống hỗ trợ điều trị ung thư đáng tin cậy, bác sĩ có thể coi khuyến nghị là có cơ sở mà không kiểm tra kỹ; đây là nguy cơ, nguồn không xác nhận bác sĩ nào đã làm theo khuyến nghị sai |
| 4. Layer bắt đầu lỗi | Chưa đủ dữ liệu. Giả thuyết: **Model và dữ liệu huấn luyện** (Watson được huấn luyện trên ca bệnh giả lập thay vì dữ liệu bệnh nhân thực, và dựa trên chuyên môn của một số ít bác sĩ thay vì hướng dẫn điều trị dựa trên bằng chứng). Nguồn [1] mô tả việc dùng "synthetic cases" nhưng không công bố chi tiết kiến trúc kỹ thuật |
| 5. Harm xảy ra là gì? | Bệnh nhân ung thư: có thể nhận phác đồ điều trị không an toàn (nguy cơ — nguồn [1] không xác nhận bệnh nhân cụ thể nào bị hại, và ghi rõ không có trường hợp tử vong). Bác sĩ: nhận khuyến nghị sai lệch từ hệ thống được coi là đáng tin cậy, có thể ảnh hưởng tới phán đoán lâm sàng (nguy cơ). Bệnh viện: đầu tư vào hệ thống không đáng tin cậy, rủi ro pháp lý nếu bệnh nhân bị hại (nguy cơ). IBM: mất uy tín trong lĩnh vực AI y tế (đã xảy ra). |
| 6. Harm lens | Injury (nguy cơ tổn hại sức khỏe từ điều trị không an toàn) · Misinformation (khuyến nghị điều trị không chính xác) |
| 7. Severity | Cao: nguồn [1] dẫn tài liệu nội bộ IBM mô tả khuyến nghị là "unsafe and incorrect" — trong điều trị ung thư, phác đồ sai có thể đe dọa tính mạng |
| 8. Scale | Chưa đủ dữ liệu để đánh giá |
| 9. Probability | Chưa đủ dữ liệu để đánh giá |
| 10. Frequency | Chưa đủ dữ liệu để đánh giá |
| 11. Vì sao? | Severity Cao vì nguồn [1] cho thấy tài liệu nội bộ IBM xác nhận khuyến nghị "unsafe and incorrect" trong lĩnh vực điều trị ung thư — nơi sai lầm có thể đe dọa tính mạng. Scale chưa đánh giá được vì nguồn ghi Watson triển khai ở 55+ quốc gia [2] nhưng không cho biết bao nhiêu bệnh nhân thực tế được điều trị dựa trên khuyến nghị của Watson. Probability và Frequency chưa đánh giá được vì nguồn không cung cấp tỷ lệ khuyến nghị sai trên tổng số khuyến nghị, hay tần suất khuyến nghị không an toàn xuất hiện. |
