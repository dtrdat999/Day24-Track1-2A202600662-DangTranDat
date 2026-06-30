# 04. Brief Case + Harm Map — Taylor Swift AI Deepfake Images

## A. Brief Case

| Field | Nội dung |
|---|---|
| Tên case | Taylor Swift AI deepfake images on X |
| Ngành | Content creator |
| Tổ chức / sản phẩm | Người tạo nội dung giả; nền tảng X; công cụ generative image/deepfake; Taylor Swift là người bị ảnh hưởng trực tiếp |
| Use case AI | Tạo synthetic media / deepfake image mô phỏng người thật mà không có consent. |
| Thời điểm | Tháng 01/2024 |
| Case xảy ra chuyện gì? | Các hình ảnh AI-generated không đồng thuận liên quan đến Taylor Swift lan truyền trên X và một số nền tảng khác. Sự việc tạo phản ứng mạnh từ công chúng, fan, White House, tổ chức bảo vệ diễn viên/nghệ sĩ và các nhà lập pháp. X sau đó chặn một số tìm kiếm liên quan đến tên Taylor Swift để hạn chế lan truyền. |
| Stakeholder bị ảnh hưởng | Taylor Swift, phụ nữ/người nổi tiếng bị deepfake, fan/audience, social platforms, nhà quảng cáo, nhà lập pháp, cộng đồng creator. |
| Số liệu chính | Một số nguồn học thuật/tổng hợp ghi nhận một số hình ảnh đã được xem hơn 45 triệu lần trong vài giờ; nhiều nguồn báo chí nêu hình ảnh đã được xem hàng triệu lần trước khi bị gỡ. |
| Trích nguồn ngắn | Reuters đưa tin White House gọi các hình ảnh giả là đáng báo động và nhấn mạnh vai trò của mạng xã hội trong việc thực thi quy tắc để ngăn lan truyền misinformation/non-consensual content. AP đưa tin X đã tạm chặn một số tìm kiếm liên quan đến Taylor Swift sau vụ việc. |
| Nguồn 1 | Reuters, 26/01/2024: https://www.reuters.com/technology/fake-online-images-taylor-swift-alarm-white-house-2024-01-26/ |
| Nguồn 2 | AP News, 28/01/2024: https://apnews.com/article/6e5f9d086d1923a1cf5f5cde39fc890a |
| Nguồn 3 | Georgetown Journal of Gender and the Law PDF, 2024: https://www.law.georgetown.edu/gender-journal/wp-content/uploads/sites/20/2024/05/Julia-Sturges-Taylor-Swift-Deep-Fakes-and-the-First-Amendment-.pdf |
| Ghi chú độ tin cậy | Reuters/AP là high-quality secondary sources. Georgetown PDF là academic/legal commentary, hữu ích cho bối cảnh pháp lý và số liệu lan truyền, nhưng nên ghi rõ đây là nguồn phân tích, không phải platform transparency report. |

## B. Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Công cụ AI hoặc nền tảng social cho phép tạo, upload và lan truyền synthetic media mô phỏng người thật mà không có consent; moderation/takedown đến chậm sau khi nội dung đã viral. | Người bị deepfake, phụ nữ/người nổi tiếng, fan, nền tảng social, nhà quảng cáo. | Misuse/jailbreak; privacy leak/consent violation; safety failure; moderation delay. | Safety; UX; Model; Platform moderation. | Xâm phạm quyền riêng tư và dignity; gây quấy rối, tổn thương danh tiếng, tâm lý; tạo tiền lệ cho lạm dụng synthetic media ở quy mô lớn. | Privacy loss; dignity loss; reputation harm. | **High** | **High** | **Medium–High** | **Medium–High** | Severity high vì liên quan non-consensual synthetic media và dignity/privacy. Scale high vì nội dung viral rất nhanh. Probability medium-high vì công cụ tạo ảnh ngày càng dễ dùng và có thể bị jailbreak. Frequency medium-high vì deepfake abuse không phải sự kiện đơn lẻ mà là pattern lặp lại trên nền tảng xã hội. |

## C. Product implications

Nếu xây AI image/video/creative assistant, team cần có guardrails mạnh hơn so với chatbot thường:

1. Chặn prompt tạo nội dung mô phỏng người thật trong ngữ cảnh nhạy cảm.
2. Có classifier/moderation cho input và output.
3. Có policy rõ về celebrity likeness, face/voice cloning, non-consensual synthetic media.
4. Có takedown flow nhanh, escalation cho người bị ảnh hưởng.
5. Có watermark/content credential cho synthetic media.
6. Tracking metric: blocked unsafe prompt rate, moderation escape rate, takedown time, repeat offender rate, victim report rate.
