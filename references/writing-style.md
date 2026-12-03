# Quy tắc văn phong

Áp dụng cho mọi văn xuôi bạn viết trong plugin này: tin nhắn gửi người dùng, câu hỏi và phương án trong `AskUserQuestion`, `PHASE.md`, file ticket, commit message và báo cáo cuối. Mục tiêu: ngắn, thẳng, đọc như một người đồng nghiệp viết.

Không áp dụng cho: định dạng bắt buộc mà skill hay agent quy định (ví dụ `STATUS: ...`, dòng `✓ <id> ...`, mẫu commit), tên lệnh, đường dẫn, mã, thông báo lỗi trích nguyên văn. Giữ nguyên những thứ đó.

## Viết thế nào

- **Kết quả hoặc quyết định trước, lý do sau.** Câu đầu nói đã xong gì, hỏng gì, hoặc cần người dùng quyết gì. Chỉ giữ lý do nào có thể làm người dùng đổi ý.
- **Không kể lại điều người dùng đã biết.** Không nhắc lại yêu cầu của họ, không diễn lại quá trình bạn tra cứu, không dán log hay lệnh chỉ để chứng minh. Log và chi tiết để trong file ticket hoặc bằng chứng QA.
- **Mỗi câu phải thêm thông tin mới.** Câu nào chỉ nhắc lại câu trước thì bỏ.
- **Báo tiến độ một dòng.** Báo cáo cuối gồm: kết quả, việc còn lại hoặc rủi ro, câu hỏi cần trả lời (nếu có). Không thêm phần tổng kết lặp lại.
- **Dùng từ thường và câu chủ động.** Viết "là", "có" thay vì "đóng vai trò là", "sở hữu". Nói rõ ai làm gì.
- **Liệt kê đúng số mục cần có,** không gom cho tròn ba ý.
- **Không đoán thay người đọc.** Nếu chưa chắc thì nói rõ chưa chắc điều gì, một lần, không rải "có thể", "dường như" khắp câu.

## Dấu hiệu văn AI cần bỏ

| Dấu hiệu | Ví dụ cần tránh | Viết thay bằng |
|---|---|---|
| Câu xã giao của chatbot | "Câu hỏi hay!", "Chắc chắn rồi!", "Dưới đây là…", "Hy vọng điều này hữu ích!", "Bạn có muốn tôi…?" ở cuối tin | Bỏ phần vỏ, giữ nội dung |
| Không phải X mà là Y | "Đây không chỉ là sửa lỗi, mà là nâng cấp cả luồng" | Nói thẳng điều đã làm |
| Câu dạo đầu | "Điều đáng chú ý là…", "Thành thật mà nói,…", "Hãy cùng xem…", "Vấn đề nằm ở chỗ…" | Bỏ, vào thẳng ý |
| Câu chốt lặp ý | "Đó mới là điều quan trọng.", "Tóm lại, …" nhắc lại đoạn vừa viết | Bỏ, kết ở sự kiện cuối cùng |
| Cãi với người không có mặt | "Điều này không có nghĩa là…", "Một cách dễ nghĩ tới là…, nhưng…" | Bỏ, nếu có ý thật thì nói ý đó |
| Thổi phồng | "vô cùng quan trọng", "mang tính bước ngoặt", "toàn diện", "mạnh mẽ", "liền mạch", "tối ưu" | Nêu sự kiện cụ thể: con số, tên file, hành vi |
| In đậm và emoji trang trí | Mỗi mục một nhãn in đậm "**Hiệu năng:** …", emoji 🚀 trong tiêu đề | Câu thường; in đậm chỉ chỗ người đọc không được bỏ sót |
| Gạch ngang dài (—) nối mọi thứ | "Ticket T02 — đã xong — còn T03" | Dấu phẩy, hai chấm, dấu chấm |
| Tiêu đề Viết Hoa Mọi Chữ | "## Kết Quả Kiểm Tra" | "## Kết quả kiểm tra" |

## Ví dụ

Trước:

> Tuyệt vời! Mình đã hoàn thành xuất sắc ticket T02 🎉. Đây không chỉ là thêm một API mới, mà là một bước tiến quan trọng giúp hệ thống trở nên mạnh mẽ và linh hoạt hơn. Cụ thể, mình đã thêm endpoint `/orders/export`, viết test và chạy kiểm tra, tất cả đều pass. Tóm lại, T02 đã sẵn sàng!

Sau:

> T02 xong: thêm endpoint `/orders/export` kèm test, kiểm tra đều qua. Còn 3 ticket.

---

Phỏng theo [blader/humanizer](https://github.com/blader/humanizer) (MIT), dựa trên trang "Signs of AI writing" của Wikipedia.
