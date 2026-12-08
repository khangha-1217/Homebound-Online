# Hướng dẫn cho AI coding agents

## Quy trình phát triển

1. **[brainstorming](.agents/skills/brainstorming/SKILL.md)**. Cùng người dùng làm rõ mục tiêu, phạm vi và các phương án. Nếu cần chọn công nghệ hoặc kiến trúc, đưa lựa chọn vào thảo luận. Lưu Design Specification tại `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` và gửi người dùng duyệt. Khi người dùng phê duyệt chính tài liệu đó, cung cấp đường dẫn để bàn giao và kết thúc phiên brainstorming.
2. **[to-spec](.agents/skills/to-spec/SKILL.md)**. Bắt đầu trong **một phiên làm việc mới** với đường dẫn tới Design Specification đã duyệt. Đọc tài liệu đó làm đầu vào, xác nhận với người dùng sẽ kiểm thử hành vi ở đâu, rồi xuất bản đặc tả triển khai vào Local Markdown. Ghi liên kết về bản thiết kế trong đặc tả để giữ ngữ cảnh cho các bước sau.
3. **[to-tickets](.agents/skills/to-tickets/SKILL.md)**. Đọc đặc tả triển khai, đề xuất các ticket theo từng phần hành vi có thể kiểm thử và chỉ rõ phụ thuộc. Khi người dùng duyệt cách chia, ghi từng ticket vào tracker.
4. **[implement](.agents/skills/implement/SKILL.md)**. Chọn ticket đã sẵn sàng mà mọi công việc trong mục `Blocked by` đều đã hoàn tất. Triển khai theo tiêu chí nghiệm thu và kiểm thử tại các điểm đã thống nhất.
5. **[code-review](.agents/skills/code-review/SKILL.md)**. Khi hoàn tất phần triển khai, review thay đổi so với mốc Git đầu vào. Đối chiếu với tiêu chuẩn của repo, ticket và đặc tả của tính năng.

## Agent skills

### Issue tracker

Đọc [quy ước Local Markdown](docs/agents/issue-tracker.md) khi tạo, tra cứu hoặc cập nhật đặc tả và ticket trong `.scratch/`.

### Triage labels

Dùng [bảng nhãn triage](docs/agents/triage-labels.md) khi đọc hoặc ghi trạng thái.

### Domain docs

Khi tìm hiểu một tính năng, dùng [quy ước tài liệu miền](docs/agents/domain.md) để tra thuật ngữ chung và các quyết định kiến trúc liên quan.
