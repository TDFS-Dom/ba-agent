# BÓC TÁCH YÊU CẦU - THIẾT KẾ LMS KHÓA 67 MỚI
> Góc nhìn: PO/BA | Nguồn: Thiết kế LMS khóa 67 mới.docx

---

## I. TỔNG QUAN DỰ ÁN

**Mục tiêu:** Xây dựng hệ thống LMS hỗ trợ 2 loại bài tập **Speaking** và **Writing** cho khóa IELTS 67, tích hợp ChatGPT làm công cụ luyện tập bắt buộc, chấm bài tự động qua n8n workflow.

**Actors (Vai trò người dùng):**

| Actor | Vai trò | Hành động chính |
|-------|---------|-----------------|
| Học viên (HV) | Làm bài, nộp bài | Paste link ChatGPT, điền bảng, viết essay, sửa bài |
| Giảng viên (GV) | Tạo bài, chấm điểm, trả bài | Cấu hình bài tập, review, nhấn "Trả bài" |
| Trợ giảng (TG) | Verify bài chấm AI | Edit bài chấm AI, nhấn "Done" để verify |
| Hệ thống (System) | Validate, scrape, chấm auto | Validate link, scrape ChatGPT, gọi n8n, đếm word |
| n8n (External) | Chấm bài tự động | Nhận webhook, trả JSON kết quả chấm |

---

## II. MODULE SPEAKING

### 2.1 Mô tả tổng quan
Học viên luyện tập trên app ChatGPT, sau đó share link hội thoại vào ô "Link luyện tập". Hệ thống validate link, scrape nội dung, kiểm tra mức độ tương tác trước khi cho nộp bài.

### 2.2 Yêu cầu chức năng - Phía HV

| ID | Chức năng | Mô tả chi tiết | Bắt buộc |
|----|-----------|-----------------|----------|
| SP-01 | Hiển thị danh sách ô link | Hiển thị N ô "Link luyện tập" (N do GV cấu hình) + hướng dẫn cách lấy share link | Co |
| SP-02 | Paste link ChatGPT | HV paste link vào ô "Link luyện tập" | Co |
| SP-03 | Validate on blur - Chuẩn hóa | Trim khoảng trắng đầu/cuối, gom nhiều dòng | Co |
| SP-04 | Validate on blur - Detect nhiều link | Quét URL trong ô, nếu >1 URL: trạng thái "Dán nhiều link", cảnh báo "Chỉ paste 1 link vào ô", KHÔNG scrape | Co |
| SP-05 | Validate on blur - Check format | Chỉ chấp nhận `https://chatgpt.com/share/{id}`. Sai format: cảnh báo "Sai format link. Có vẻ bạn đã copy trực tiếp URL từ trình duyệt. Hãy sử dụng chức năng share link của ChatGPT đúng theo hướng dẫn." | Co |
| SP-06 | Scrape nội dung (async) | Link hợp lệ → trigger scrape async, KHÔNG block HV nhập ô khác. Trạng thái từng ô cập nhật riêng | Co |
| SP-07 | Scrape thành công | Lưu "Nội dung hội thoại", UI cập nhật: "Đã lấy nội dung" (icon thành công) | Co |
| SP-08 | Scrape thất bại | UI hiển thị: "Không lấy được nội dung từ link. Vui lòng thử lại hoặc tạo lại share link." Cho phép HV sửa link hoặc bấm "Thử lại" | Co |
| SP-09 | Đếm tương tác | Đếm chuỗi "Học viên:" trong nội dung scrape. Nếu <= 4 lần: cảnh báo "Bạn chat quá ít. Hãy làm lại bài Speaking nhé". **BẮT BUỘC** thay link khác, >4 lần mới cho nộp | Co |
| SP-10 | Nút "Nội dung chi tiết" | GV khi chấm bài có thể nhấn xem full cuộc hội thoại đã scrape | Co |

### 2.3 Luồng Submit (Final Validation) - Theo mức ưu tiên

| Ưu tiên | Điều kiện | Hành vi | Cho nộp? |
|----------|-----------|---------|----------|
| A (Cao nhất) | Còn ô "Sai format" hoặc "Dán nhiều link" | Dialog: "Có bài tập Speaking bị sai format link. Hãy sửa lại" + nút "Đi tới chỗ cần sửa" → auto scroll/jump + focus + highlight ô sai đầu tiên | **KHÔNG** |
| B (Trung bình) | Không lỗi format, nhưng còn ô trống | Dialog: "Vẫn còn bài tập Speaking chưa nộp. Bạn có muốn nộp thiếu bài?" + 2 nút: "Bổ sung bài tập Speaking" (jump ô trống đầu tiên) / "Nộp thiếu" | **CÓ** (nếu HV xác nhận) |
| C (Thấp nhất) | Tất cả ô hợp lệ, đã nhập đủ | Tạo submission bình thường | **CÓ** |

### 2.4 Xử lý sau khi "Nộp thiếu"

Hệ thống tạo 2 thứ:
1. **Submission:** Trạng thái "Đã nộp (thiếu bài)", lưu ô đã có + ô thiếu
2. **Log bảng tổng hợp:** Ghi thông tin để nhắc GV xử lý:
   - Lớp
   - Bài homework / Unit
   - Học viên
   - Danh sách ô thiếu (vị trí/nhãn)
   - Thời điểm nộp

### 2.5 Form tạo bài Speaking (GV)

| Nhóm | Field | Required | Ghi chú |
|------|-------|----------|---------|
| **1. Thông tin** | Tiêu đề bài tập | Co | |
| | Mô tả / Yêu cầu | Không | |
| | Hướng dẫn làm bài | Không | |
| **2. Cấu hình** | Số lượng ô "Link luyện tập" | Co | |
| | Nội dung/Prompt cho từng ô | Không | |
| | Hướng dẫn lấy share link | Không | |
| | Quy định link hợp lệ | Auto | Read-only, fixed: `https://chatgpt.com/share/{id}` |
| **3. Quy định nộp** | Cho phép nộp thiếu (toggle) | Co | Bật: cảnh báo + cho xác nhận. Tắt: thiếu → chặn nộp |
| | Xử lý sai format | Auto | Fixed: sai format → chặn nộp |
| | Cho phép nộp lại | Không | Không / Có |
| | Số lần nộp tối đa | Không | Chỉ hiện nếu cho nộp lại |
| **4. Giao cho ai** | Đối tượng giao bài | Co | Tất cả / Nhóm / Cá nhân |
| | Danh sách nhóm/HV | Co* | *Nếu chọn Nhóm/Cá nhân |
| **5. Thời gian** | Thời gian mở bài | Không | |
| | Hạn nộp | Không | |
| | Cho phép nộp muộn (toggle) | Không | |
| | Hạn nộp muộn | Không | Chỉ hiện nếu bật nộp muộn |
| **6. Chấm điểm** | Có chấm điểm (toggle) | Không | |
| | Điểm tối đa | Không | Chỉ hiện nếu bật |
| | Tiêu chí chấm / Rubric | Không | |
| | GV xem nội dung chi tiết hội thoại | Auto | Fixed: luôn có |
| **7. Thông báo** | Gửi thông báo khi giao bài (toggle) | Không | |
| | Nhắc hạn nộp (toggle) | Không | |
| | Thời điểm nhắc hạn | Không | |

---

## III. MODULE WRITING

### 3.1 Mô tả tổng quan
1 Unit Writing gồm **3 Section tuần tự** với cơ chế "chốt chặn" (gating). Nội dung trong bảng là **Formatted Text** (in đậm, nghiêng, gạch chân, bullet point, hyperlink).

**2 kiểu Writing:**
- **Writing Basic:** Gõ bài → nộp (đơn giản)
- **Writing 3 Section:** Phân tích & Brainstorm → Outline → Viết & Sửa (phức tạp, có gating)

### 3.2 Đặc điểm chung các Section
- Nội dung dạng **bảng** với Formatted Text
- Cơ chế **chốt chặn**: chưa thỏa mãn điều kiện → khóa edit ô/section sau
- HV click ô bị khóa → cảnh báo: "Bạn cần hoàn thành toàn bộ các nội dung phía trước để bắt đầu làm phần này"
- **Autosave** theo nhịp gõ (debounce) hoặc khi blur khỏi cell
- Hiển thị trạng thái "Đã lưu" / "Đang lưu..."

### 3.3 Section 1: "Phân tích đề và Brainstorm"

| ID | Chức năng | Mô tả | Bắt buộc |
|----|-----------|-------|----------|
| WR-01 | Hiển thị đề bài | Đề bài IELTS Writing (text tĩnh từ GV) | Co |
| WR-02 | Link ChatGPT phân tích đề | Bắt buộc paste link. Validate giống Speaking (blur validate + scrape). Không có link → khóa TOÀN BỘ ô phía sau | Co |
| WR-03 | Bảng phân tích đề | Bảng câu hỏi-trả lời có cấu trúc cố định. Ô màu vàng = ô HV cần điền. Ô màu xanh lam = ô đặc biệt | Co |
| WR-04 | Word count trên ô "Thông điệp chung" | Kiểm soát: nếu quá 20 từ → cảnh báo "Thông điệp chung của bạn quá dài, hãy khái quát 2 idea trong đoạn và đưa ra điểm chung..." | Co |
| WR-05 | Nút "Xem đáp án" | Xuất hiện sau khi HV điền xong ô chỉ định. Nhấn → popup đáp án mẫu | Co |
| WR-06 | Bảng Brainstorm | Bảng 2 cột (Câu hỏi - Câu trả lời/idea), có gợi ý khía cạnh suy nghĩ | Co |
| WR-07 | Chốt chặn Section 1 | Bắt buộc MỌI ô phải có nội dung. Không đủ → khóa toàn bộ ô phía sau | Co |
| WR-08 | Bảng chọn idea cho Thân bài | Thân bài 1: Idea 1 + Idea 2 + Thông điệp chung. Thân bài 2: tương tự | Co |
| WR-09 | Nút "Xác nhận Section 1" | Hệ thống check: link OK + ô bắt buộc không trống. Pass → đánh dấu hoàn thành, mở khóa Section 2. Fail → highlight ô thiếu + thông báo lỗi | Co |

### 3.4 Section 2: "Bảng Outline"

**Lưu ý:** Thường nằm ở Homework khác, khác buổi so với Section 1.

| ID | Chức năng | Mô tả | Bắt buộc |
|----|-----------|-------|----------|
| WR-10 | Bảng outline có cấu trúc | 2 bảng (Thân bài 1 + Thân bài 2), mỗi bảng có: Trọng tâm, Thông điệp chung, Supporting idea 1-2 (Điểm đầu/giữa/cuối) | Co |
| WR-11 | Ô điền tuần tự bắt buộc | Các ô đánh số (1), (2), (3)... PHẢI điền theo thứ tự. Nhảy cóc → cảnh báo "Hãy hoàn thành nội dung các ô theo đúng thứ tự quy định, không được nhảy cóc" | Co |
| WR-12 | Confirm popup sau mỗi ô | Điền xong 1 ô, nhấn sang ô khác → popup confirm với thông điệp tùy chỉnh (GV nhập khi tạo bài) + nút Confirm | Co |
| WR-13 | Cảnh báo nộp thiếu outline | Còn ô trống mà nhấn nộp: "Nếu không làm đủ bảng outline thì giảng viên không thể chỉnh sửa cho bạn và thông qua để bạn chính thức viết bài. Hãy bổ sung đầy đủ nhé." | Co |
| WR-14 | Ô comment GV | GV gõ comment vào outline đã nộp | Co |
| WR-15 | Nút "Thông qua" (GV) | GV nhấn → mở khóa Section 3. **Chưa nhấn = Section 3 chưa hiện** | Co |

### 3.5 Section 3: "Viết bài và sửa lại"

| ID | Chức năng | Mô tả | Bắt buộc |
|----|-----------|-------|----------|
| WR-16 | Nhiều link ChatGPT review | Mỗi bước review 1 link riêng (check mở bài, check Topic Sentence, check lập luận, check ngôn từ, check kết bài). Mỗi link bắt buộc, không có → khóa ô phía sau. Validate format giống Speaking | Co |
| WR-17 | Ô "HV Viết bài" | Formatted text editor, HV paste/gõ full essay | Co |
| WR-18 | Word count real-time | Cập nhật số từ realtime theo nội dung HV gõ | Co |
| WR-19 | Kiểm tra word limit | Min/max (GV cấu hình). Vượt/thiếu → warn hoặc block (tùy policy) | Co |
| WR-20 | Ô "Comment của GV" | Hiển thị bài chấm (từ n8n + TG + GV edit) | Co |
| WR-21 | Ô "HV Sửa lại theo comment" | GV quy định bắt buộc hay không. Nếu bắt buộc mà HV không sửa → bài chưa hoàn thành | Tùy GV |

### 3.6 Luồng chấm bài Writing

```
HV nhấn Nộp bài (ô "HV Viết bài")
    |
    v
Hệ thống gửi webhook n8n:
  - Nội dung đề bài
  - Bài viết HV
  - Ảnh biểu đồ (nếu Task 1)
  - Tên Homework + Tên GV + Tên HV
    |
    v
n8n trả JSON bài chấm (xem cấu trúc bên dưới)
    |
    v
Hệ thống parse JSON → hiển thị giao diện chấm
    |
    v
Trợ giảng vào edit bài chấm → nhấn "Done"
  → Hệ thống gửi webhook n8n (tính khối lượng TG)
  → Trạng thái: "Đã verified"
    |
    v
Giảng viên review bài chấm
  - Thấy trạng thái verified/chưa
  - Có quyền trả bài LUÔN mà không cần verify
    |
    v
GV nhấn "Trả bài" → HV nhận bài chấm
```

### 3.7 Cấu trúc JSON bài chấm từ n8n

```json
{
  "original_text": "Câu gốc của thí sinh",
  "revised_text": "Câu đã sửa",
  "original": "Đoạn nội dung có vấn đề",
  "improved": "Phiên bản sửa lỗi/nâng cấp",
  "reason": "Giải thích chi tiết (tiếng Việt)",
  "original_next_word": "Từ đứng sau original trong original_text (e_o_s nếu cuối câu)",
  "improved_next_word": "Từ đứng sau improved trong revised_text (e_o_s nếu cuối câu)"
}
```
> **Quan trọng:** `original_next_word` và `improved_next_word` là tọa độ vị trí để xác định chỗ highlight trong giao diện.

### 3.8 Yêu cầu lưu version bài chấm

Cần lưu **3 version** (phục vụ tính lương thưởng, biết TG/GV đã can thiệp gì):
1. **Version gốc:** AI tạo ra (từ n8n)
2. **Version sau TG:** Sau khi Trợ giảng nhấn "Done"
3. **Version sau GV:** Sau khi Giảng viên nhấn "Trả bài"

### 3.9 Form tạo bài Writing (GV)

| Nhóm | Field | Required | Ghi chú |
|------|-------|----------|---------|
| **1. Thông tin** | Tiêu đề bài tập | Co | |
| | Mô tả / Yêu cầu | Không | |
| | Hướng dẫn làm bài | Không | |
| **2. Cấu hình** | Kiểu Writing | Co | Writing Basic / Writing 3 Section |
| *Nếu Basic* | Đề bài | Không | |
| | Giới hạn từ min | Không | |
| | Giới hạn từ max | Không | |
| | Chính sách giới hạn từ | Không | Cảnh báo / Chặn nộp |
| | Tiêu chí chấm / Rubric | Không | |
| *Nếu 3 Section* | Section 1: Link ChatGPT + Bảng Brainstorm | Auto | Fixed theo thiết kế |
| | Section 1: Nút "Xác nhận" (toggle) | Không | |
| | Section 2: Bảng Outline | Auto | Fixed |
| | Section 2: Nút "Xác nhận outline" (toggle) | Không | |
| | Section 3: Đề bài | Không | |
| | Section 3: Giới hạn từ min/max | Không | |
| | Section 3: Chính sách giới hạn từ | Không | Cảnh báo / Chặn nộp |
| | Section 3: Tiêu chí chấm / Rubric | Không | |
| **3. Chốt chặn** | Bật chốt chặn theo section (toggle) | Không | Chỉ cho 3 Section |
| | Điều kiện mở Section 2 | Không | VD: hoàn thành ô bắt buộc + xác nhận S1 |
| | Điều kiện mở Section 3 | Không | VD: hoàn thành outline + xác nhận + GV thông qua |
| | Hành vi click phần bị khóa | Auto | Fixed: hiện cảnh báo |
| **4. Quy định nộp** | Cho phép nộp lại | Không | Không / Có |
| | Số lần nộp tối đa | Không | Nếu cho nộp lại |
| | Cho phép sửa bài sau nộp (toggle) | Không | |
| **5. Giao cho ai** | Đối tượng giao bài | Co | Tất cả / Nhóm / Cá nhân |
| | Danh sách nhóm/HV | Co* | |
| **6. Thời gian** | Thời gian mở bài | Không | |
| | Hạn nộp | Không | |
| | Cho phép nộp muộn (toggle) | Không | |
| | Hạn nộp muộn | Không | |
| **7. Chấm điểm** | Có chấm điểm (toggle) | Không | |
| | Điểm tối đa | Không | |
| | Tiêu chí chấm / Rubric | Không | |
| | Công bố điểm ngay sau chấm (toggle) | Không | |
| | Thời điểm công bố điểm | Không | |
| **8. Thông báo** | Gửi thông báo khi giao bài (toggle) | Không | |
| | Nhắc hạn nộp (toggle) | Không | |
| | Thời điểm nhắc hạn | Không | |

---

## IV. YÊU CẦU CHUNG (CROSS-MODULE)

### 4.1 Formatted Text Editor
- Hỗ trợ: **in đậm, nghiêng, gạch chân, bullet point, hyperlink**
- Mở editor khi click vào cell
- Autosave debounce hoặc on blur
- Hiển thị trạng thái lưu

### 4.2 Tích hợp n8n
- Gửi webhook khi HV nộp bài Writing → nhận JSON bài chấm
- Gửi webhook khi TG nhấn "Done" → tính khối lượng TG
- Parse JSON highlight bài chấm thay vì render Markdown thô (đổi mới so với version cũ)

### 4.3 Scrape ChatGPT
- Async, không block UI
- Trạng thái từng ô cập nhật riêng biệt
- Logic scrape theo n8n Workflow có sẵn

---

## V. CÁC ĐIỂM CẦN LÀM RÕ (PO/BA FLAG)

| # | Câu hỏi | Liên quan | Mức ảnh hưởng |
|---|---------|-----------|---------------|
| Q1 | Section 2 (Outline) thường ở Homework khác buổi → cần cơ chế liên kết dữ liệu giữa các Homework? Hay là 1 Homework chứa cả 3 section nhưng GV mở theo đợt? | Writing Section 2 | Cao |
| Q2 | Nút "Thông qua" của GV cho outline: chỉ GV có quyền hay TG cũng được? | WR-15 | Trung bình |
| Q3 | "Bắt buộc HV sửa lại" (viết lần 2) — GV cấu hình ở đâu? Ở form tạo bài hay ở từng bài đã chấm? | WR-21 | Trung bình |
| Q4 | Scrape ChatGPT: nếu ChatGPT thay đổi cấu trúc share link → fallback plan là gì? | SP-06, WR-02 | Cao |
| Q5 | 3 version bài chấm: cần UI so sánh diff giữa các version? Hay chỉ lưu lại? | Version tracking | Trung bình |
| Q6 | Bảng tổng hợp HV nộp thiếu: UI riêng cho GV? Export được? Có cảnh báo tự động? | SP sau nộp thiếu | Thấp |
| Q7 | Writing Basic vs 3 Section: GV có thể đổi kiểu sau khi đã tạo bài chưa? | Form GV | Trung bình |
| Q8 | Các ô popup confirm trong Outline (WR-12): nội dung thông điệp do GV tùy chỉnh cho từng ô hay cố định? | WR-12 | Thấp |
| Q9 | Section 3 có tới 5 link ChatGPT review (mở bài, Topic Sentence, lập luận, ngôn từ, kết bài): link này bắt buộc hay optional? Nếu thiếu 1 link thì sao? | WR-16 | Cao |
| Q10 | HV xem bài chấm: ngoài highlight lỗi còn cần hiển thị điểm số, band score không? | Grading UI | Trung bình |

---

## VI. MA TRẬN TÍNH NĂNG THEO ĐỘ ƯU TIÊN

| Ưu tiên | Tính năng | Module | Phụ thuộc |
|----------|-----------|--------|-----------|
| **P0 - Must** | Validate link ChatGPT (blur pipeline) | Speaking + Writing | - |
| **P0 - Must** | Scrape nội dung hội thoại async | Speaking + Writing | Validate link |
| **P0 - Must** | Đếm tương tác "Học viên:" ≤4 → block | Speaking | Scrape |
| **P0 - Must** | Final validation & submit flow | Speaking | Validate + Scrape |
| **P0 - Must** | Gating mechanism (chốt chặn) | Writing 3 Section | - |
| **P0 - Must** | Bảng phân tích đề + Brainstorm (Section 1) | Writing | Gating |
| **P0 - Must** | Bảng Outline tuần tự (Section 2) | Writing | Gating |
| **P0 - Must** | Editor viết essay + word count (Section 3) | Writing | Gating |
| **P0 - Must** | Nút "Thông qua" GV cho outline | Writing | Section 2 |
| **P0 - Must** | Formatted Text Editor trong bảng | Writing | - |
| **P1 - Should** | Form GV tạo bài Speaking (7 nhóm config) | Speaking | - |
| **P1 - Should** | Form GV tạo bài Writing (8 nhóm config) | Writing | - |
| **P1 - Should** | Tích hợp n8n chấm bài + parse JSON highlight | Writing | n8n workflow |
| **P1 - Should** | Luồng TG verify + GV trả bài | Writing | n8n |
| **P1 - Should** | 3 version bài chấm | Writing | Grading flow |
| **P1 - Should** | Bảng tổng hợp HV nộp thiếu | Speaking | Submit flow |
| **P1 - Should** | Nút "Xem đáp án" popup | Writing Section 1 | Gating |
| **P2 - Nice** | HV sửa bài theo comment (viết lần 2) | Writing | Grading |
| **P2 - Nice** | Writing Basic mode | Writing | - |
| **P2 - Nice** | Thông báo + nhắc hạn nộp | Cả hai | - |
| **P2 - Nice** | Cho phép nộp lại + giới hạn lần | Cả hai | - |
