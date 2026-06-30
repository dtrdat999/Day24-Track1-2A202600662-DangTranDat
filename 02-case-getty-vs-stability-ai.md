# 02. Brief Case + Harm Map — Getty Images v. Stability AI

## A. Brief Case

| Field | Nội dung |
|---|---|
| Tên case | Getty Images v. Stability AI |
| Ngành | Content creator |
| Tổ chức / sản phẩm | Getty Images; Stability AI; Stable Diffusion; DreamStudio |
| Use case AI | Generative AI tạo ảnh từ prompt văn bản, được huấn luyện trên tập dữ liệu ảnh-kèm-văn-bản quy mô lớn. |
| Thời điểm | 2023 — Getty Images khởi kiện tại UK và US; vụ việc tiếp tục là case tiêu biểu về copyright trong generative AI. |
| Case xảy ra chuyện gì? | Getty Images cáo buộc Stability AI sao chép và xử lý hàng triệu hình ảnh có bản quyền cùng metadata mà không có giấy phép để huấn luyện Stable Diffusion. Getty cũng cho rằng một số output của Stable Diffusion có thể xuất hiện watermark bị biến dạng của Getty, gây rủi ro trademark/reputation. Stability AI phủ nhận hoặc tranh luận các cáo buộc; vì vậy, trong bài này các nội dung pháp lý được ghi là “alleged / cáo buộc”, không xem là kết luận cuối cùng của tòa. |
| Stakeholder bị ảnh hưởng | Nhiếp ảnh gia, creator đóng góp ảnh, Getty Images, khách hàng mua ảnh stock, thương hiệu dùng ảnh AI-generated, nhà phát triển AI image model. |
| Số liệu chính | Một số nguồn pháp lý/tổng hợp nêu Getty cáo buộc Stability AI sử dụng hơn 12 triệu ảnh, caption và metadata từ Getty để huấn luyện mô hình. |
| Trích nguồn ngắn | Getty Images cho rằng Stability AI đã sao chép và xử lý hàng triệu hình ảnh có bản quyền cùng metadata mà không xin phép để phục vụ lợi ích thương mại của Stability AI. |
| Nguồn 1 | Getty Images Statement, 17/01/2023: https://newsroom.gettyimages.com/en/getty-images/getty-images-statement |
| Nguồn 2 | Reuters, 06/02/2023: https://www.reuters.com/legal/getty-images-lawsuit-says-stability-ai-misused-photos-train-ai-2023-02-06/ |
| Nguồn 3 | Copyright Alliance — Getty Images v. Stability AI Complaint PDF: https://copyrightalliance.org/wp-content/uploads/2023/02/Getty-Images-v.-Stability-AI-Complaint.pdf |
| Ghi chú độ tin cậy | Nguồn 1 và complaint là primary/near-primary nhưng thể hiện lập luận của Getty, không phải phán quyết cuối. Reuters là high-quality secondary source. Cần diễn đạt cẩn trọng: “Getty alleges / Getty cáo buộc”. |

## B. Harm Map Worksheet

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| AI image generator được huấn luyện hoặc sinh output từ dữ liệu hình ảnh có bản quyền mà không có provenance/license rõ ràng; brand/user dùng output đó cho mục đích thương mại. | Creator, nhiếp ảnh gia, Getty Images, khách hàng dùng ảnh, thương hiệu. | Copyright/provenance failure; misuse; thiếu minh bạch nguồn dữ liệu. | Data governance; Grounding; Safety; Product policy. | Creator có thể mất quyền kiểm soát tác phẩm và cơ hội kiếm tiền; doanh nghiệp dùng ảnh có thể gặp legal exposure; nền tảng AI mất trust. | Opportunity loss; legal/reputation harm; dignity/livelihood loss. | **High** | **High** | **Medium** | **High** | Severity cao vì liên quan quyền sở hữu trí tuệ và mô hình kinh doanh của creator. Scale cao vì model ảnh có thể phục vụ rất nhiều user. Probability medium vì còn phụ thuộc dataset/model/policy. Frequency high vì một khi model/pipeline có lỗi provenance, lỗi có thể lặp lại trong nhiều generation. |

## C. Product implications

Nếu xây sản phẩm AI tạo ảnh/content cho marketing, PM nên yêu cầu:

1. Có chính sách dữ liệu huấn luyện rõ ràng: licensed, public domain, opt-in, hoặc nguồn có quyền sử dụng.
2. Có content provenance / metadata / audit trail cho asset AI-generated.
3. Có guardrail chặn tạo logo, watermark, celebrity likeness hoặc style quá giống một creator cụ thể khi không có quyền.
4. Có disclaimer rõ: ảnh AI-generated không đảm bảo an toàn pháp lý nếu user dùng prompt vi phạm quyền.
5. Với use case thương mại, cần human/legal review cho campaign lớn.
