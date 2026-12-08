# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề và tóm tắt cách chấm | Claude (VS Code) đọc README, RUBRIC, docs và script kiểm, tóm tắt các file phải nộp, thang 100 điểm và các lỗi bị trừ nặng | Đọc lại RUBRIC.md để đối chiếu | Phát hiện mã học viên tôi gõ trong prompt (2A203603600) lệch với tên repo. Tôi xác nhận mã đúng là 2A202603600 |
| README mục 1 và Industry Risk Snapshot | Claude soạn bản nháp 4 dòng Snapshot cho ngành Content creator, dựa trên gợi ý trong docs/03 (3 câu hỏi high stakes, các nhóm dữ liệu của NĐ 356/2025 Đ.4, 6 lĩnh vực của QĐ 33/2026) | Duyệt bản nháp, chọn giữ mức Cao | Snapshot không chứa con số. Sau khi có 3 case, Claude đề xuất sửa: bỏ ngoại lệ "nội dung không có người thật thì Trung bình", và bổ sung kiểm mẫu sau khi đăng, hạn gỡ nội dung. Lý do sửa được ghi ngay trong ô |
| Tìm case và kiểm nguồn | Không dùng AI | Tôi tự tìm 4 case ngành Content creator, tự mở nguồn gốc và chọn 3. Bỏ case Taylor Swift vì hai nguồn lệch số (45 triệu và 47 triệu lượt xem) | Tôi tự mở từng link và đối chiếu số: <!-- Sơn tự điền: đã mở link nào, khớp số nào --> |
| Điền Brief Case và Harm Map (case 1–3) | Claude (VS Code) soạn 7 mục Brief Case và 11 trường Harm Map, **chỉ từ dữ kiện tôi đã kiểm và gửi vào**, không thêm số hay link mới | Cung cấp dữ kiện, nguồn và hướng phân tích, rồi duyệt bản soạn | Claude tự ghi rõ các phép tính của nó là "phép tính của tôi" (41 ÷ 77 ≈ 53%; 415 video ÷ 7 tháng ≈ 59 video mỗi tháng). Claude bỏ nơi ở của chủ kênh ở case 1 để hạn chế thông tin cá nhân. Ở case 1, Severity ghi "Chưa đủ dữ liệu để đánh giá" vì mức phạt không phải số đo tác hại. Ở case 3, Probability dùng tỷ lệ 65% trên mẫu thay vì ghi "Chưa đủ dữ liệu để đánh giá", vì mục 5 đã có số này |
| Chạy script tự kiểm | Claude chạy `python3 scripts/kiem_nop_bai.py` và giải thích các dòng ✗ và ! | Đọc kết quả | Sửa theo các dòng ✗. Các dòng ! được giải thích trong lần duyệt |
