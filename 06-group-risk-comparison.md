# 06. So sánh Risk Profile giữa các ngành (Bài tập Nhóm)

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| **HR / tuyển dụng** | Opportunity loss, dignity loss, fairness/legal harm | Bias/fairness, proxy discrimination, over-reliance vào score | Data, Model, UX, Policy | **High** | AI có thể ảnh hưởng cơ hội nghề nghiệp. Sai lệch trong ranking/filtering có thể làm ứng viên mất cơ hội và tạo rủi ro pháp lý. |
| **Giáo dục / AI tutor** | Misinformation, over-reliance, unequal support | Hallucination, sycophancy, harmful learning shortcut | Model, UX, Grounding | **Medium—High** | AI tutor có thể giúp học tốt hơn nhưng cũng có thể làm học sinh học sai, phụ thuộc, hoặc nhận hỗ trợ không đồng đều. |
| **Y tế / symptom checker / health assistant** | Injury, delayed intervention, privacy loss | Harmful advice, hallucination, escalation failure | Safety, Grounding, Model, UX | **Critical** | Lỗi có thể khiến người dùng trì hoãn đi khám, tự xử lý sai hoặc lộ dữ liệu sức khỏe. Cần bar ship rất cao và human escalation. |
| **Mobility / autonomous driving** | Physical injury, system reliability harm | Perception failure, planning failure, escalation/fail-safe failure | Sensor, Model, Safety, System architecture | **Critical** | Lỗi có thể gây hại thể chất trực tiếp. Hệ thống hoạt động trong môi trường phức tạp, cần fail-safe và monitoring nghiêm ngặt. |
| **Media / news / social / political assistant** | Misinformation, manipulation, public trust harm | Hallucination, bias, prompt injection, synthetic media misuse | Grounding, Model, Safety, Platform moderation | **High—Critical** | Nội dung sai có thể lan rộng, ảnh hưởng dư luận, bầu cử, niềm tin xã hội. Scale và blast radius rất lớn. |
| **Content creator** | Copyright harm, reputation harm, misinformation, privacy/dignity loss | Hallucination, plagiarism/provenance failure, misuse/deepfake, over-reliance | Data governance, Grounding, Editorial QA, Safety | **High** | AI content có thể scale rất nhanh. Rủi ro lớn nằm ở quyền sở hữu nội dung, chất lượng fact, consent và uy tín thương hiệu. |

## Câu hỏi thảo luận

### 1. Ngành nào có Severity tiềm năng cao nhất?

**Y tế** và **Mobility** cao nhất vì lỗi có thể gây hại thể chất (physical harm) trực tiếp hoặc để lại hậu quả về sức khỏe, sinh mạng cực kỳ khó đảo ngược.

### 2. Ngành nào có Scale tiềm năng lớn nhất?

**Media/news/social/political assistant** và **Content creator** vì nội dung có thể lan rộng trên nền tảng số, social media, search, ads và automation trong tíc tắc, tiếp cận hàng triệu người cùng lúc.

### 3. Ngành nào có Probability hoặc Frequency cao nhất?

**Content creator** có frequency cao vì AI content được tạo và xuất bản liên tục hàng ngày, hàng giờ. **Giáo dục/AI tutor** cũng có frequency cao nếu học sinh dùng hàng ngày để giải bài tập, dẫn đến lặp lại hallucination/sycophancy.

### 4. Ngành nào xử lý dữ liệu nhạy cảm rõ nhất?

**Y tế** xử lý dữ liệu sức khỏe bệnh án (HIPAA). **HR** xử lý dữ liệu thu nhập, hồ sơ nghề nghiệp, nhân khẩu học. **Content creator** có thể xử lý hình ảnh cá nhân riêng tư, giọng nói (deepfake), likeness và audience data.

### 5. Ngành nào cần human-in-the-loop rõ nhất?

**Y tế, HR, Mobility** cần human-in-the-loop mạnh nhất để chốt quyết định cuối cùng (chẩn đoán, tuyển người, can thiệp vô lăng/phanh). Với **Content creator**, human review cần thiết trước khi publish nội dung high-risk (brand-critical, báo cáo tài chính, pháp lý).

### 6. Ngành nào cần bar “được ship” (Release bar) cao nhất?

**Y tế** và **Mobility** cần bar ship cao nhất (Critical) do dính dáng tới physical harm. **HR** và **Media/political assistant** cũng cần bar rất cao vì liên quan pháp lý, tính công bằng (fairness) và an ninh xã hội.
