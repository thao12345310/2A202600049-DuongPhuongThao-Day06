# Reflection — Nhóm 66 · Phòng E403 · Day 6 Hackathon AI Thực Chiến · VinUni 2026

---

## Thành viên: Dương Phương Thảo — 2A202600049

---

### 🎯 Role trong nhóm: System Prompt Engineer + Data Engineer

**Chức năng sở hữu (end-to-end):** System Prompt · Data Engineering · Learning Signal / Correction Flow

---

### 📋 Đóng góp cụ thể

#### 1. System Prompt Engineering (`prompts.py`)
- Viết toàn bộ `AGENT_SYSTEM_PROMPT` — bộ quy tắc bắt buộc gồm **9 rules** định nghĩa hành vi của AI Agent:
  - Khi nào gọi tool `search_policy`, `calculate_leave`, `escalate_to_hr`, `reject_out_of_scope`, `submit_leave_request`
  - Phong cách trả lời: thân thiện, ngắn gọn, luôn giữ citation `[Nguồn: ...]`
  - Disclaimer bắt buộc kèm mỗi câu trả lời liên quan lương/bảo hiểm
- Viết `WELCOME_MESSAGE` — tin nhắn chào người dùng khi mở chatbot, giới thiệu 4 nhóm chính sách hỗ trợ
- Viết `SUGGESTED_QUESTIONS` — 4 câu hỏi gợi ý giúp nhân viên mới bắt đầu tra cứu nhanh
- Tinh chỉnh prompt qua nhiều vòng test để đảm bảo Agent không hallucinate và luôn bám tài liệu nội bộ

#### 2. Data Engineering (thư mục `data/`)
- Thu thập, nghiên cứu và chuẩn hóa **4 file dữ liệu HR nội bộ** dưới dạng Markdown, đảm bảo format phù hợp để RAG chunking hoạt động hiệu quả:
  - `chinh-sach-nghi-phep.md` — Quy chế nghỉ phép, nghỉ ốm, nghỉ thai sản
  - `chinh-sach-bao-hiem.md` — BHXH, BHYT, bảo hiểm PVI Care
  - `chinh-sach-luong-thuong.md` — Cấu trúc lương, thưởng KPI, thưởng Tết
  - `quy-trinh-onboarding.md` — Checklist ngày đầu đi làm, trang thiết bị, tài khoản hệ thống
- Đảm bảo mỗi file có heading rõ ràng, số liệu chính xác để ChromaDB vector search truy xuất đúng context

#### 3. Learning Signal / Correction Flow Design
- Thiết kế toàn bộ vòng học (Data Flywheel): nhân viên bấm **"Báo lỗi"** → ghi log vào `error_reports` DB → HR Admin review → cập nhật/xóa file cũ trong ChromaDB → re-index → AI cải thiện qua từng vòng
- Mô hình hóa Correction Flow trong SPEC phần 1 (AI Product Canvas) — phần Trust & Learning Signal

#### 4. SPEC — Phần 1: AI Product Canvas
- Viết toàn bộ phần 1 SPEC:
  - **Value:** Xác định user persona, pain point (30+ phút/ngày chờ HR), giải pháp AI RAG
  - **Trust:** Thiết kế cơ chế phát hiện sai (Citation Viewer) và phục hồi (Escalate + Báo lỗi)
  - **Feasibility:** Ước tính cost (~$0.001/query), latency (<2s), risk chính (hallucination, data leakage)
  - **Learning Signal:** Phân tích loại data (Domain-specific), marginal value (Moat — tài liệu nội bộ)
  - **Automation vs Augmentation:** Lập luận tại sao chọn Augmentation

#### 5. Demo
- Viết nội dung poster và slides thuyết trình
- Phụ trách phần **Problem-Solution + Before/After + Data Flywheel** trong buổi demo

---

### 💡 Reflection cá nhân

*(Phần này dành để điền sau buổi demo — cảm nhận, bài học, điều làm được / chưa làm được)*

> **Điều tôi học được:**
> ...

> **Điều tôi muốn làm tốt hơn:**
> ...

> **Cảm nhận về trải nghiệm hackathon:**
> ...

---

*Nhóm 66 · Phòng E403 · Day 6 · VinUni AI Hackathon 2026*
