# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

**Làm một mình:** tôi vắng buổi Bài tập 2 (theo bàn), nên tự làm phần A (dòng ngành của tôi) và phần B từ 3 case cá nhân, theo quy tắc trong [RUBRIC.md](../RUBRIC.md). Bảng chỉ có dữ liệu của **một ngành** (Content creator), nên các câu hỏi so sánh giữa các ngành không trả lời đầy đủ được. Giới hạn này được ghi trong từng câu ở phần B.

- Bàn số: Không có (vắng Bài tập 2, làm một mình)
- Thành viên và ngành: Nguyễn Văn Ngọc Sơn — Content creator (làm một mình)

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Content creator (Nguyễn Văn Ngọc Sơn) | **Cao.** AI tạo ra chính sản phẩm cuối, ảnh hưởng tới danh dự, quyền với hình ảnh, tài sản và quyền tác giả của người khác, và người bị ảnh hưởng thường không biết, không kịp phản đối trước khi nội dung lan. Sau 3 case: rủi ro phụ thuộc vào việc nội dung có được trình bày như sự thật hay không, không chỉ phụ thuộc vào việc có người thật hay không (Snapshot dòng 2) | Case 1: Misinformation.<br>Case 2: Misinformation (Financial loss chỉ là nguy cơ).<br>Case 3: Dignity loss (Privacy loss chỉ là nguy cơ) | **Cả 3 đều là giả thuyết**, vì không nguồn nào công bố kiến trúc.<br>Case 1: giả thuyết Safety system.<br>Case 2: giả thuyết System message và grounding, cùng Giao diện (UX).<br>Case 3: giả thuyết Safety system | **Cao** với nội dung có người thật, trẻ em, hoặc trình bày như sự thật (tin tức, "chuyện có thật", lời khuyên tài chính).<br>Creator duyệt từng sản phẩm trước khi đăng.<br>Nền tảng dùng AI lọc lúc nhập prompt và lúc tải lên, rồi nhân viên kiểm duyệt xem lại nội dung bị gắn cờ trước khi nội dung được đẩy rộng.<br>Kiểm mẫu sau khi đăng; hạn gỡ rõ ràng cho nội dung trẻ em, do người xử lý.<br>Người duyệt có quyền gạt và phải ghi lý do (Snapshot dòng 4) |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Chỉ có một ngành nên không so sánh được giữa các ngành. Trong ngành Content creator, tôi chấm mức Cao. Trong 3 case, case Grok nặng nhất, Severity Nghiêm trọng vì có ảnh khiêu dâm hóa dạng chân thực của trẻ em và 29/101 ảnh trẻ em trong mẫu vẫn còn công khai ngày 15/01/2026. Case Ký sự bí mật và case CNET chưa đủ dữ liệu để chấm Severity | Grok tạo ảnh khiêu dâm hóa trên X (Nguyễn Văn Ngọc Sơn — Content creator); Kênh "Ký sự bí mật" (Nguyễn Văn Ngọc Sơn — Content creator); CNET bài viết AI có lỗi (Nguyễn Văn Ngọc Sơn — Content creator) |
| Harm nào hay lặp lại? | Misinformation lặp lại ở 2/3 case trong ngành Content creator: một case cố ý bịa tin (Ký sự bí mật), một case vô tình đăng nội dung sai (CNET). Dignity loss xuất hiện ở case Grok. Đây là pattern trong một ngành, chưa kiểm được nó có lặp lại ở ngành khác không | Kênh "Ký sự bí mật" (Nguyễn Văn Ngọc Sơn — Content creator); CNET bài viết AI có lỗi (Nguyễn Văn Ngọc Sơn — Content creator); Grok tạo ảnh khiêu dâm hóa trên X (Nguyễn Văn Ngọc Sơn — Content creator) |
| Layer nào hay bắt đầu lỗi? | **Giả thuyết:** Safety system xuất hiện ở 2/3 case (Ký sự bí mật, Grok). Case CNET là System message và grounding, cùng Giao diện (UX). Cả 3 layer đều là giả thuyết vì không nguồn nào công bố kiến trúc, nên kết luận này cũng chỉ là giả thuyết. Không case nào có căn cứ để quy lỗi cho model | Kênh "Ký sự bí mật" (Nguyễn Văn Ngọc Sơn — Content creator); Grok tạo ảnh khiêu dâm hóa trên X (Nguyễn Văn Ngọc Sơn — Content creator); CNET bài viết AI có lỗi (Nguyễn Văn Ngọc Sơn — Content creator) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Chỉ có một ngành nên không so sánh được giữa các ngành. Trong ngành Content creator, cần guardrail chặt nhất ở hai chỗ.<br>(1) Nội dung có người thật hoặc trẻ em: cần chặn từ đầu vào và gỡ nhanh, vì ảnh đã công khai thì khó thu hồi (case Grok).<br>(2) Nội dung trình bày như sự thật: duyệt trước khi đăng chưa đủ, cần thêm kiểm mẫu sau khi đăng, vì lỗi lọt qua khâu biên tập ở 41/77 bài (case CNET) và 415 video bịa vẫn được đăng (case Ký sự bí mật) | Grok tạo ảnh khiêu dâm hóa trên X (Nguyễn Văn Ngọc Sơn — Content creator); CNET bài viết AI có lỗi (Nguyễn Văn Ngọc Sơn — Content creator); Kênh "Ký sự bí mật" (Nguyễn Văn Ngọc Sơn — Content creator) |
