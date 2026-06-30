# 03. Brief Case + Harm Map — CNET AI-generated Articles

## A. Brief Case

| Field | Nội dung |
|---|---|
| Tên case | CNET AI-generated finance articles |
| Ngành | Content creator |
| Tổ chức / sản phẩm | CNET / Red Ventures; AI writing tool nội bộ |
| Use case AI | Dùng AI để viết bài giải thích tài chính cá nhân / SEO content, có chỉnh sửa bởi con người. |
| Thời điểm | Cuối 2022 — đầu 2023 |
| Case xảy ra chuyện gì? | CNET âm thầm xuất bản nhiều bài viết có AI hỗ trợ trong mảng tài chính cá nhân. Sau khi bị phát hiện và kiểm tra, nhiều bài phải sửa vì lỗi fact, tính toán, diễn đạt hoặc nghi vấn đạo văn. Case này cho thấy “AI + human edit” vẫn có thể fail nếu workflow kiểm chứng, disclosure và editorial QA không đủ mạnh. |
| Stakeholder bị ảnh hưởng | Độc giả, CNET, đội ngũ biên tập, nhà báo, advertiser/affiliate partners, người dùng tìm thông tin tài chính qua Google. |
| Số liệu chính | CNET đã xuất bản 77 bài AI-written trong thử nghiệm; 41/77 bài phải có correction, tương đương khoảng 53%. |
| Trích nguồn ngắn | The Verge đưa tin CNET issued corrections on 41 of the 77 AI-generated stories. Washington Post nêu ví dụ bài compound interest tính sai: khoản gửi $10,000 với lãi 3% không tạo ra $10,300 tiền lãi sau năm đầu; tiền lãi đúng là $300. |
| Nguồn 1 | The Verge, 25/01/2023: https://www.theverge.com/2023/1/25/23571082/cnet-ai-written-stories-errors-corrections-red-ventures |
| Nguồn 2 | Washington Post, 17/01/2023: https://www.washingtonpost.com/media/2023/01/17/cnet-ai-articles-journalism-corrections/ |
| Nguồn 3 | Wired, 13/06/2023: https://www.wired.com/story/cnet-published-ai-generated-stories-then-its-staff-pushed-back |
| Ghi chú độ tin cậy | Secondary sources chất lượng cao. Case có số liệu rõ từ The Verge/Wired. Không dùng AI assistant làm nguồn. |

## B. Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| AI-generated financial explainer được publish lên website và có thể được người dùng đọc như lời giải thích đáng tin về tài chính cá nhân. | Độc giả, CNET, editor, nhà báo, người tìm kiếm qua Google. | Hallucination; factual error; over-reliance; plagiarism/provenance failure; inadequate human review. | Editorial QA; Grounding; Safety; UX disclosure. | Người đọc nhận thông tin tài chính sai; mất trust vào newsroom; tổn hại uy tín tác giả/editor; rủi ro SEO/reputation. | Misinformation; reputation harm; dignity/labor harm. | **Medium** | **Medium–High** | **High** | **High** | Severity medium vì chủ yếu là thông tin sai và trust, nhưng có thể high nếu người đọc dựa vào nội dung tài chính để ra quyết định tiền bạc. Probability high vì 41/77 bài phải sửa. Frequency high vì workflow AI content có thể lặp lỗi hàng loạt nếu không có review chuẩn. |

## C. Product implications

Nếu dùng AI để viết SEO/content marketing, không nên chỉ nói “có human edit là an toàn”. Cần một editorial safety pipeline rõ ràng:

1. AI draft chỉ là bản nháp, không phải bản publish.
2. Bắt buộc fact-check các con số, công thức, claim tài chính/sức khỏe/pháp lý.
3. Bắt buộc plagiarism check và nguồn tham chiếu.
4. Gắn disclosure rõ khi nội dung có AI hỗ trợ.
5. Tracking metric: correction rate, fact-error rate, plagiarism flag rate, user complaint rate, time-to-correction.
6. Nội dung high-stakes cần expert review, không chỉ editor tổng quát.
