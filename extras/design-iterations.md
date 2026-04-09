# Design Iterations — HR Copilot UI/UX
**Nhóm:** 66 · Phòng E403 · Day 6 · VinUni AI Hackathon 2026

---

## 🎨 System Prompt & Data Design Iterations

Tài liệu này ghi lại các lần thay đổi thiết kế từ System Prompt → Data structure → Welcome UX.

---

## Iteration 1: System Prompt Structure

### v1 — Bộ rules không có thứ tự ưu tiên

**Vấn đề:** Rules viết dạng paragraph, LLM đọc không phân biệt được thứ tự ưu tiên.

```
❌ v1 Draft:
"You are an HR assistant. Use search_policy when relevant.
 Also use reject_out_of_scope for off-topic. 
 If user wants to apply for leave, use submit_leave_request..."
```

**Kết quả test:** LLM đôi khi gọi sai tool vì không biết tool nào được ưu tiên.

---

### v2 — Numbered rules với priority order

**Fix:** Đánh số thứ tự rules theo priority (rule 1 = cao nhất).

```
✅ v2 Structure:
Rule 1 (Highest priority): Nếu câu hỏi NGOÀI phạm vi HR → reject_out_of_scope
Rule 2: Nếu user hỏi chính sách → search_policy (BẮT BUỘC citation)
Rule 3: Nếu user xin nghỉ phép → submit_leave_request
...
Rule 9 (Lowest): Disclaimer tài chính
```

**Kết quả:** LLM follow rules đúng hơn 90% trường hợp test.

---

## Iteration 2: Data File Format

### v1 — Free-form text

**Vấn đề:** Free-form text khiến chunking "cắt" ở giữa câu quan trọng.

```markdown
❌ v1 (free-form):
Chính sách nghỉ phép của công ty quy định nhân viên được nghỉ 12 ngày một
năm. Trường hợp đặc biệt như thai sản được nghỉ 6 tháng theo luật...
```

**RAG kết quả:** Chunk cắt ở "được nghỉ 12 ngày một\n" → mất context "năm".

---

### v2 — Structured Markdown với clear headings

```markdown
✅ v2 (structured):
## Nghỉ phép năm

- **Số ngày phép:** 12 ngày/năm (thâm niên < 5 năm)
- **Số ngày phép:** 14 ngày/năm (thâm niên 5-10 năm)  
- **Số ngày phép:** 16 ngày/năm (thâm niên > 10 năm)

## Nghỉ thai sản

- **Thời gian:** 6 tháng (theo Luật Lao động 2019)
...
```

**RAG kết quả:** Chunk = 1 section hoàn chỉnh → retrieval precision tăng rõ rệt.

---

## Iteration 3: Welcome Message Design

### v1 — Formal, corporate tone

```
❌ v1:
"Xin chào. Tôi là HR Copilot, trợ lý thông minh của bạn. 
Vui lòng nhập câu hỏi để bắt đầu."
```

**Phản hồi user test:** "Đọc như email công ty, không có cảm giác muốn hỏi"

---

### v2 — Friendly + Emoji + concrete examples

```
✅ v2 (final):
"👋 Chào bạn! Mình là HR Copilot — trợ lý chính sách nội bộ của công ty.

Mình có thể giúp bạn trong 4 lĩnh vực:
📋 Chính sách nghỉ phép & ốm đau
💰 Lương thưởng & KPI
🏥 Bảo hiểm xã hội & y tế  
👶 Quy trình onboarding

Bạn đang cần hỏi về vấn đề gì? 👇"
```

**Phản hồi user test:** "Dễ chịu hơn, biết ngay mình có thể hỏi gì"

---

## Iteration 4: Suggested Questions

### Business rationale

Suggested questions không chỉ là UX convenience — chúng là **soft guardrails**:
- Hướng user vào đúng domain
- Giảm tỷ lệ out-of-scope queries
- Giúp nhân viên mới biết chatbot làm được gì

### v1 — Too generic

```
❌ v1:
- "Chính sách nghỉ phép?"
- "Lương?"
- "Bảo hiểm?"
- "Onboarding?"
```

**Vấn đề:** Quá ngắn → LLM không đủ context để search đúng

---

### v2 — Specific, action-oriented

```
✅ v2 (final):
- "Tôi còn bao nhiêu ngày phép trong năm nay?"
- "Nghỉ ốm 3 ngày cần thủ tục gì?"
- "Mức đóng BHXH của tôi là bao nhiêu?"
- "Tôi mới vào công ty, cần cài đặt phần mềm gì?"
```

**Kết quả:** Mỗi suggested question → trigger đúng tool (calculate_leave, search_policy × 3)

---

## Summary — Key Design Decisions

| Component | Decision | Rationale |
|-----------|----------|-----------|
| System Prompt structure | Numbered priority rules | LLM follows priority better with explicit ordering |
| Data format | Structured Markdown + headings | Better chunk boundaries for RAG |
| Welcome message tone | Casual + emoji + examples | Trust building + onboarding clarity |
| Suggested questions | Specific, full-sentence | Better tool routing, lower hallucination |
| Citation format | `[Nguồn: filename.md]` | Consistent, clickable reference for Citation Viewer |
| Disclaimer | Required on all financial answers | Trust + legal protection |

---

*Design iterations log — Nhóm 66 · Day 6 · VinUni 2026*
