# Issue tracker dùng Local Markdown

Mỗi tính năng có một thư mục `.scratch/<feature-slug>/`. Tạo thư mục khi xuất bản đặc tả hoặc ticket đầu tiên.

- **Đặc tả triển khai** nằm ở `.scratch/<feature-slug>/spec.md`. Khi `to-spec` xuất bản, ghi `Status: ready-for-agent` gần đầu file.
- **Ticket triển khai** nằm ở `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, mỗi ticket một file. Đánh số từ `01` theo thứ tự phụ thuộc. Trong mục `Blocked by`, ghi số hoặc tên các ticket phải hoàn tất trước, hoặc ghi rõ ticket có thể bắt đầu ngay.
- **Trạng thái triage** nằm ở dòng `Status:` gần đầu file. Dùng giá trị trong [bảng nhãn](triage-labels.md).
- **Tra cứu** bằng cách mở đường dẫn được cung cấp. Nếu nhận số ticket, tìm trong thư mục của tính năng tương ứng.
- **Trao đổi** được nối tiếp theo thời gian dưới mục `## Comments` cuối file.

## Khi dùng wayfinder

Bản đồ của một đợt khảo sát nằm ở `.scratch/<effort>/map.md`. Mỗi câu hỏi có một file `.scratch/<effort>/issues/NN-<slug>.md`, đánh số từ `01`. Ghi câu hỏi trong nội dung ticket và loại công việc ở dòng `Type:` (`research`, `prototype`, `grilling` hoặc `task`).

Ghi số các ticket chặn ở dòng `Blocked by:`. Chọn ticket mở có số nhỏ nhất mà chưa ai nhận và mọi ticket chặn đều đã `resolved`. Ghi `Status: claimed` và lưu trước khi bắt đầu. Khi có câu trả lời, thêm vào mục `## Answer`, đặt `Status: resolved`, rồi thêm tóm tắt và liên kết vào phần Decisions-so-far của bản đồ.
