# Overview

Dự án này là một kho lưu trữ kiến thức (Obsidian Vault) cá nhân phục vụ việc học tiếng Đức từ trình độ cơ bản (A1) hướng tới mục tiêu đạt trình độ B2. Kho lưu trữ bao gồm các ghi chú ngữ pháp theo cấp độ, từ vựng theo chủ đề/chữ cái, hướng dẫn phát âm, mẫu câu giao tiếp, nhật ký học tập và bài tập luyện viết có cấu trúc.

# Vault Structure

- **`01_Wörter/`**: Kho từ vựng tiếng Đức (danh sách từ A1 phân nhóm theo chữ cái và `99_Notizen.md`).
- **`02_Grammatik/`**: Ghi chú ngữ pháp tiếng Đức phân theo trình độ (`01_A1/`, `02_A2/`, `03_B1/`) và ghi chú tổng hợp (`99_Notizen.md`).
- **`03_Sätze/`**: Các mẫu câu giao tiếp và cấu trúc câu thông dụng.
- **`04_Aussprache/`**: Tài liệu và hướng dẫn phát âm tiếng Đức (nguyên âm, phụ âm, trọng âm, ngữ điệu).
- **`06_Tagesnotizen/`**: Nhật ký học tập và ghi chú tạm hằng ngày.
- **`99_Docs/`**: Tài liệu tham khảo và tổng hợp nền tảng (ví dụ: `01_Basisgrammatik.md`).
- **`100_Pdfs/`**: Giáo trình, sách bài tập và đáp án dạng PDF (lưu cục bộ, được bỏ qua bởi Git).
- **`9999_Schreibübung.md`**: Tệp chuyên dụng để luyện viết tiếng Đức (email, bài viết ngắn theo chủ đề).
- **`.agents/`**: Cấu hình cho AI agent, bao gồm `rules/` (quy tắc dự án), `skills/` (kỹ năng bổ trợ) và cấu hình MCP (`mcp_config.example.json`, `mcp_config.json` cục bộ).
- **`skills-lock.json`**: Tệp khóa phiên bản các skill đã cài đặt trong dự án.

# Working Guidelines

Khi làm việc trong workspace này, AI agent cần tuân thủ các nguyên tắc cốt lõi sau:

1. **Tôn trọng cấu trúc Obsidian Vault**: Bảo toàn cú pháp Markdown của Obsidian, liên kết nội bộ (`[[...]]`), frontmatter và cấu trúc thư mục; không tự ý đổi tên hoặc di chuyển tệp khi chưa có yêu cầu.
2. **Tra cứu tại chỗ trước, không suy đoán**: Luôn kiểm tra tài liệu sẵn có trong vault trước khi tìm nguồn bên ngoài; xác minh qua công cụ thay vì dựa vào trí nhớ, và trung thực khi chưa chắc chắn.
3. **Chuẩn hóa nội dung học tiếng Đức**:
   - Luôn giải thích bản chất ngữ pháp bằng tiếng Việt khi sửa bài viết hoặc hỗ trợ làm bài tập.
   - Luôn ghi đầy đủ mạo từ xác định số ít và dạng số nhiều đầy đủ khi giới thiệu danh từ mới (ví dụ: `das Buch, die Bücher`).
   - Tuân thủ quy ước đặt tên đánh số (`01_Ten_Tep.md`) và không thêm tiêu đề `#` (H1) trùng tên file ở đầu ghi chú.

# Project Rules

Luôn tham khảo và tuân thủ toàn bộ các quy tắc trong `.agents/rules/` trước khi thực hiện nhiệm vụ:

- **Anti-Hallucination (CRITICAL):** @.agents/rules/anti-hallucination.md — Bắt buộc xác minh thông tin qua công cụ, trích dẫn nguồn rõ ràng và thừa nhận khi chưa chắc chắn; tuyệt đối không bịa đặt hay suy đoán.
- **Source-First Documentation:** @.agents/rules/source-first-documentation.md — Ưu tiên tra cứu tài liệu chính thức trong vault trước khi dùng nguồn bên ngoài; ghi rõ nguồn tham chiếu và không âm thầm ghi đè ghi chú học tập.
- **Concise Yet Complete:** @.agents/rules/concise-yet-complete.md — Trả lời ngắn gọn, trực diện, trình bày dễ quét nhưng vẫn đầy đủ ý chính, bản chất quy tắc và các ngoại lệ quan trọng.
- **Always Explain Grammar:** @.agents/rules/always-explain-grammar.md — Luôn giải thích chi tiết ngữ pháp tiếng Đức bằng tiếng Việt khi sửa bài hoặc hỗ trợ viết (kèm cách nhớ giống danh từ theo hậu tố, ý nghĩa và mã màu).
- **Noun Gender and Plural:** @.agents/rules/noun-gender-and-plural.md — Khi giới thiệu danh từ tiếng Đức lần đầu, luôn ghi đủ mạo từ xác định ở số ít và dạng số nhiều đầy đủ (kèm `(nur Sg.)` hoặc `(nur Pl.)` khi áp dụng).
- **Remember Obsidian:** @.agents/rules/remember-obsidian.md — Luôn ghi nhớ đây là Obsidian Vault, đọc `@AGENTS.md` trước khi chỉnh sửa và giữ nguyên quy ước, liên kết cùng cấu trúc vault.
- **No Redundant H1:** @.agents/rules/no-redundant-h1.md — Không thêm Heading 1 (`#`) trùng tên file ở đầu ghi chú vì Obsidian đã tự động hiển thị tên tệp làm tiêu đề.
- **Numbered Naming Convention:** @.agents/rules/numbered-naming-convention.md — Thư mục và tệp nội dung học tập phải bắt đầu bằng số thứ tự tăng dần (`01_`, `02_`, ...), dùng `_` thay dấu cách, và chỉ thêm `__` ở cuối khi người dùng yêu cầu đánh dấu quan trọng.

# Project Skills

Các kỹ năng bổ trợ hiện có trong `.agents/skills/`:

- **Exa Search:** @.agents/skills/exa-search/SKILL.md — Tìm kiếm web và tra cứu thông tin bên ngoài qua Exa MCP khi tài liệu trong vault chưa đủ hoặc cần thông tin cập nhật.
- **German Technical Writing:** @.agents/skills/german-technical-writing/SKILL.md — Hướng dẫn viết văn bản tiếng Đức tự nhiên, tránh động từ Anh hóa (anglicism), lỗi dịch từng chữ (calque) và văn phong hành chính cứng nhắc (Amtsdeutsch).
