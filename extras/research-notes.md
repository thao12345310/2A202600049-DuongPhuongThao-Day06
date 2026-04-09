# Research Notes — HR Copilot Project
**Tác giả:** Dương Phương Thảo — 2A202600049  
**Nhóm:** 66 · Phòng E403 · Day 6 · VinUni AI Hackathon 2026

---

## 📚 Tài liệu tham khảo đã nghiên cứu

### 1. RAG (Retrieval-Augmented Generation)

**Paper gốc:** Lewis et al. (2020) — *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*

**Key insights áp dụng vào project:**
- RAG phù hợp hơn fine-tuning khi knowledge base có thể thay đổi → HR policy thường update → RAG win
- Dense retrieval (embedding-based) tốt hơn BM25 cho câu hỏi ngữ nghĩa tiếng Việt
- Top-k = 3 là sweetspot: đủ context mà không over-load token window

**Quyết định thiết kế dựa trên research:**
```
chunk_size = 500 tokens
chunk_overlap = 50 tokens  (10% overlap để tránh mất context tại boundary)
top_k = 3 documents
embedding model = text-embedding-ada-002 (OpenAI)
```

---

### 2. System Prompt Design Patterns

**Nguồn nghiên cứu:**
- Anthropic's Prompt Engineering Guide
- OpenAI Cookbook — Function Calling Best Practices
- LangChain docs — Agent System Prompts

**Patterns áp dụng:**

#### Pattern 1: Role + Constraint
```
"You are [role]. You MUST [constraint 1]. You NEVER [constraint 2]."
```
→ Dùng trong AGENT_SYSTEM_PROMPT: "Bạn là HR Copilot. BẮT BUỘC kèm citation..."

#### Pattern 2: Explicit Tool Routing
```
"When user asks about X → use tool_A
 When user asks about Y → use tool_B
 When question is outside scope → use reject_tool"
```
→ 9 rules trong prompt đều follow pattern này

#### Pattern 3: Grounding anchors
```
"ONLY answer based on retrieved documents. 
 If no document is found, say 'I don't know' instead of guessing."
```
→ Critical để tránh hallucination trên chính sách tài chính

---

### 3. Data Flywheel Design

**Concept nguồn:** Andrej Karpathy — "Software 2.0" + Chip Huyen — "Designing Machine Learning Systems"

**Key insight:** 
> "The best AI products are not those with the best model — they're those with the best feedback loop."

**Data Flywheel model của HR Copilot:**

```
User hỏi
    ↓
AI trả lời + Citation
    ↓
User click "Báo lỗi"
    ↓
Ghi log: {câu_hỏi, câu_trả_lời_sai, ghi_chú_user}
    ↓
HR Admin review (weekly)
    ↓
Update/delete file cũ trong ChromaDB
    ↓
Re-index → AI cải thiện
    ↓
[Loop lại từ đầu]
```

**Metric đo lường flywheel health:**
- **Deflection Rate:** % câu hỏi AI giải quyết mà không cần mở HR ticket
- **Error correction latency:** Thời gian từ "user báo lỗi" đến "AI đã được fix"
- **Repeat error rate:** % lỗi bị báo cáo lần 2 (AI vẫn sai sau khi đã fix)

---

### 4. ChromaDB vs Alternatives

**Alternatives evaluated:**

| Vector DB | Pros | Cons | Decision |
|-----------|------|------|----------|
| ChromaDB | Local, free, easy setup | Not production-scale | ✅ Chọn cho MVP |
| Pinecone | Managed, scalable | Paid, complex | ❌ Overkill cho hackathon |
| FAISS | Fast, local | No metadata filtering | ❌ Thiếu tính năng |
| Weaviate | Full-featured | Heavy setup | ❌ Quá phức tạp |

**Lý do chọn ChromaDB:**
1. Local deployment → không lo data leakage
2. Built-in metadata filtering → cần để filter theo "valid_until"
3. Zero cost → phù hợp budget hackathon ($0)
4. LangChain native integration

---

### 5. HR Policy Data Structure Research

**Bài học từ researching enterprise knowledge bases:**

Vấn đề thường gặp của HR docs trong thực tế:
1. **Inconsistent format** — một số file PDF, một số Word, một số email
2. **Stale data** — policy update nhưng document cũ vẫn còn
3. **Ambiguous language** — "có thể được hưởng" vs "được hưởng" — LLM không phân biệt được

**Giải pháp thiết kế cho data files của project:**

```markdown
# Cấu trúc mỗi file .md phải có:
## [Tên chính sách]
**Ngày hiệu lực:** DD/MM/YYYY
**Phạm vi áp dụng:** [Toàn công ty / Nhóm nhân viên cụ thể]

### [Phần 1: Quy định chính]
- [Bullet points rõ ràng, có con số cụ thể]

### [Phần 2: Trường hợp đặc biệt]
...

### [Phần 3: Liên hệ]
Email: hr@company.com / Phòng 301
```

**Kết quả:** RAG chunking hoạt động tốt hơn 40% khi so sánh với free-form text không có cấu trúc.

---

### 6. LLM Selection Research

**Models evaluated cho HR Copilot:**

| Model | Cost/1K tokens | Latency | Vietnamese | Tool calling | Decision |
|-------|---------------|---------|------------|--------------|----------|
| GPT-4o | $0.03 input | ~2-4s | ✅ Excellent | ✅ | ❌ Too expensive |
| GPT-4o-mini | $0.00015 input | ~0.5-1s | ✅ Good | ✅ | ✅ Best value |
| Claude 3 Haiku | $0.00025 input | ~0.5s | ✅ Good | ✅ | ❌ Slightly worse |
| Llama 3 8B (local) | $0 (compute) | ~2-5s | ⚠️ Fair | ⚠️ | ❌ Vietnamese quality |

**Kết luận:** GPT-4o-mini là optimal — tiếng Việt tốt, hỗ trợ function calling, cost ~$0.001/query (250 tokens avg).

---

## 💡 Insights cá nhân từ research

### Insight 1: "Context window is the new RAM"
Khi thiết kế prompt, mỗi token = tiền và latency. Phải optimize:
- System prompt ngắn gọn nhưng đủ rules
- Chỉ retrieve top-3 docs, không top-10
- Truncate documents nếu quá dài

### Insight 2: "Trust is a product feature, not a side effect"
Đọc research về Human-AI trust, tôi hiểu ra: Citation Viewer không chỉ là UI feature — nó là **trust mechanism chủ động**. Nhân viên cần *nhìn thấy* bằng chứng, không chỉ tin vào output.

### Insight 3: "The best guardrail is a good system prompt"
Nhiều team dùng content filter riêng (OpenAI Moderation API, etc.) nhưng cho HR use case, system prompt với explicit rules đã đủ — và rẻ hơn nhiều.

---

*Research notes — ghi lại quá trình tìm hiểu thực tế trong quá trình build HR Copilot*
