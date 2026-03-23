# PHÂN TÍCH THIẾT KẾ THỊ TRƯỜNG & ĐỐI CHIẾU VỚI YÊU CẦU LMS KHÓA 67
> Góc nhìn: PO/BA | Tập trung vào các pattern UX phù hợp với bài toán IELTS Writing/Speaking + ChatGPT integration

---

## I. BENCHMARK CÁC NỀN TẢNG IELTS / EDTECH TƯƠNG TỰ

### 1.1 Các nền tảng luyện IELTS có tích hợp AI

| Nền tảng | Cách xử lý bài Writing | Cách xử lý bài Speaking | Điểm nổi bật |
|----------|------------------------|------------------------|--------------|
| **ELSA Speak** | Không có Writing | Ghi âm + AI chấm real-time | Feedback instant, highlight lỗi phát âm |
| **Write & Improve (Cambridge)** | Gõ bài → AI chấm → highlight lỗi inline | Không có | Inline annotation, color-coded severity |
| **Grammarly** | Gõ bài → real-time suggestion sidebar | Không có | Sidebar suggestion, click-to-fix |
| **IELTS Liz / IELTS Simon** | Blog hướng dẫn + bài mẫu tĩnh | Không có | Structured approach (phân tích đề → outline → viết) |
| **Preply / italki** | Giao bài qua chat → GV chấm manual | Live session → GV chấm | Không có auto-grading |

**Nhận xét từ PO:**
- Chưa có nền tảng nào kết hợp **ChatGPT link submission + auto-scrape + gating 3 section** như yêu cầu. Đây là điểm khác biệt lớn.
- Pattern **phân tích đề → brainstorm → outline → viết** là quy trình chuẩn IELTS (IELTS Liz, Simon đều dạy), nhưng chưa nền tảng nào số hóa thành form có chốt chặn.

### 1.2 Các LMS tổng quát

| Nền tảng | Điểm mạnh áp dụng được | Hạn chế |
|----------|------------------------|---------|
| **Google Classroom** | Card-based assignment list, simple submit flow, trạng thái nộp bài rõ ràng | Không có multi-step form, không có gating |
| **Canvas LMS** | Rich text editor, rubric grading, multi-step assignment stepper, inline feedback | Complex UI, learning curve cao |
| **Moodle** | Flexible assignment types, checkpoint confirm, quiz branching logic | UI lỗi thời, UX nặng nề |
| **Coursera** | Sequential module unlock (gating), progress tracking, peer review | Không có real-time validation |
| **Notion** | Block-based editor, table editing, autosave, loading states | Không phải LMS, không có grading |

---

## II. PHÂN TÍCH PATTERN UX THEO TỪNG BÀI TOÁN CỤ THỂ

### 2.1 Bài toán: Paste link ChatGPT + Validate + Scrape

**Không có tiền lệ trực tiếp** trên thị trường. Các pattern gần nhất:

| Pattern | Nguồn tham khảo | Áp dụng thế nào |
|---------|-----------------|-----------------|
| URL input + preview card | Slack, Twitter/X (khi paste link → preview) | Paste link → hiện preview card trạng thái (loading → success/error) |
| Inline validation on blur | Stripe Checkout, GitHub form | Validate ngay khi blur, lỗi hiện dưới input |
| Async status per item | GitHub Actions (mỗi job có status riêng) | Mỗi ô link có spinner/check/error riêng, không block ô khác |
| Multi-input cards | Typeform, Google Forms (nhiều field) | Mỗi link 1 card riêng với trạng thái + hành động |

**Đề xuất pattern cho dự án:**
```
+------------------------------------------+
| Link luyện tập #1                    [?] |
| +--------------------------------------+ |
| | https://chatgpt.com/share/abc123     | |
| +--------------------------------------+ |
| [v] Hợp lệ - 7 lượt tương tác    [Chi tiết] |
+------------------------------------------+
| Link luyện tập #2                    [?] |
| +--------------------------------------+ |
| | (đang kiểm tra...)              [o]  | |
| +--------------------------------------+ |
| [spinner] Đang lấy nội dung...          |
+------------------------------------------+
| Link luyện tập #3                    [?] |
| +--------------------------------------+ |
| | https://chatgpt.com/share/xyz        | |
| +--------------------------------------+ |
| [!] Bạn chat quá ít (3 lượt). Cần >4   |
+------------------------------------------+
```

### 2.2 Bài toán: Bảng Formatted Text với chốt chặn (Gating)

| Pattern | Nguồn tham khảo | Áp dụng |
|---------|-----------------|---------|
| Locked content + overlay | Coursera (module bị khóa: mờ + icon lock) | Section bị khóa: mờ opacity + lock icon + tooltip lý do |
| Sequential form steps | TurboTax, Stripe onboarding | Stepper ngang hiển thị section 1-2-3, active/done/locked |
| Editable table cells | Notion, Airtable (click cell → edit) | Click ô vàng → mở formatted text editor inline |
| Autosave indicator | Google Docs ("Đã lưu" / "Đang lưu") | Hiển thị nhỏ gọn ở góc hoặc dưới bảng |
| Confirm checkpoint | Moodle (submission confirmation dialog) | Sau khi điền xong section → popup confirm + nút xác nhận |

**Đặc thù riêng cần thiết kế mới:**
- **Bảng outline điền tuần tự**: Ô (1) → (2) → (3)... không được nhảy cóc. Pattern này ít thấy trên thị trường. Gần nhất là guided wizard trong TurboTax.
- **Popup confirm sau mỗi ô**: Cũng hiếm. Cần balance giữa "đảm bảo HV suy nghĩ" vs "gây khó chịu nếu quá nhiều popup".

### 2.3 Bài toán: Chấm bài AI + TG verify + GV trả bài

| Pattern | Nguồn tham khảo | Áp dụng |
|---------|-----------------|---------|
| Inline text annotation | Grammarly, Write & Improve | Highlight lỗi trong bài viết + popup giải thích |
| Track changes / diff | Google Docs suggestion mode, GitHub diff | So sánh original vs revised (có thể dùng diff highlight) |
| Multi-role review workflow | Jira (Dev → QA → PM), GitHub PR (Author → Reviewer → Approver) | HV nộp → AI chấm → TG edit → GV approve |
| Version history | Google Docs version history | 3 version: AI gốc / sau TG / sau GV |

**Đề xuất pattern chấm bài:**
```
+------------------------------------------+
| Câu gốc: "The maps illustrate the main  |
|  changes which have taken place..."      |
|           ^^^^^^^^^^^^^^^^^^^^^^^^       |
|           (highlight đỏ: lỗi)           |
| Sửa thành: "that took place"            |
| Lý do: "Đây là lỗi về thì của động từ..."|
+------------------------------------------+
```

### 2.4 Bài toán: Form cấu hình GV (7-8 nhóm settings)

| Pattern | Nguồn tham khảo | Áp dụng |
|---------|-----------------|---------|
| Grouped form sections | Canvas LMS assignment settings | Chia form thành accordion/tab theo nhóm |
| Conditional fields | Typeform (hiện field dựa trên câu trả lời trước) | VD: chọn "Writing 3 Section" → hiện config cho 3 section |
| Toggle-controlled sections | Stripe Dashboard settings | Toggle bật/tắt → expand/collapse chi tiết |
| Preview alongside config | Webflow (editor + preview song song) | GV config bên trái, preview bài tập bên phải |

---

## III. FIGMA UI KITS & DESIGN SYSTEM THAM KHẢO

| Kit / Resource | Đặc điểm | Lấy gì |
|----------------|-----------|--------|
| **Shadcn/ui** (Figma) | Component library modern, Tailwind-based | Button, Input, Dialog, Table, Stepper, Toast |
| **Ant Design 5** (Figma) | Enterprise-grade, form patterns phong phú | Form layout, conditional fields, table editing |
| **EduVerse LMS** (Figma Community) | 100+ screens, assignment + quiz + dashboard | Layout tổng thể, student/teacher views |
| **Academe Dashboard** (Figma Community) | Teacher analytics, grading interface | Grading UI, student progress tracking |
| **Notion-style Editor** (Open source) | Block editor, table editing, slash commands | Inline formatted text editing pattern |

---

## IV. XU HƯỚNG THIẾT KẾ EDTECH 2024-2025

1. **AI-assisted feedback UI**: Inline annotation thay vì full-page feedback (Write & Improve, Grammarly)
2. **Progressive disclosure**: Chỉ hiện thông tin cần thiết tại thời điểm đó (phù hợp gating)
3. **Micro-interactions**: Animation nhỏ khi complete task, validate thành công
4. **Color coding trạng thái rõ ràng**: Xanh = done, vàng = in-progress, đỏ = error, xám = locked
5. **Autosave + status indicator**: Không cần nút "Lưu", chỉ hiện "Đã lưu" / "Đang lưu"
6. **Stepper cho multi-step form**: Thanh progress ngang, cho phép quay lại step trước
7. **Mobile-responsive table**: Bảng phức tạp → scroll ngang hoặc stack dọc trên mobile

---

## V. KẾT LUẬN - ÁNH XẠ PATTERN VÀO DỰ ÁN

| Bài toán dự án | Pattern UX chọn | Độ khó thiết kế |
|----------------|-----------------|-----------------|
| Paste link + validate + scrape | URL input card + inline status + async spinner | Trung bình |
| Bảng formatted text (Section 1, 2) | Notion-style editable table + autosave | Cao |
| Chốt chặn / Gating | Coursera locked overlay + stepper | Trung bình |
| Outline điền tuần tự + confirm popup | Guided wizard (TurboTax) - CẦN THIẾT KẾ MỚI | Cao |
| Chấm bài AI + highlight lỗi | Grammarly-style inline annotation + JSON parsing | Cao |
| TG verify + GV approve workflow | Jira-style multi-role review | Trung bình |
| 3 version bài chấm | Google Docs version history | Thấp |
| Form GV 7-8 nhóm | Canvas LMS grouped form + conditional fields | Trung bình |
| Word count real-time | Google Docs bottom bar | Thấp |
| HV sửa bài lần 2 | Track changes diff view | Trung bình |

**Điểm cần thiết kế mới hoàn toàn (chưa có pattern sẵn):**
1. Outline table với ô điền tuần tự bắt buộc + confirm popup mỗi ô
2. Section 3 Writing có 5 link ChatGPT review xen kẽ hướng dẫn
3. Kết hợp gating mechanism + GV "Thông qua" trước khi mở Section 3
