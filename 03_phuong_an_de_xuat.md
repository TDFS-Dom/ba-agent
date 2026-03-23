# PHƯƠNG ÁN ĐỀ XUẤT THIẾT KẾ - LMS KHÓA 67
> Góc nhìn: PO/BA | Dựa trên bóc tách yêu cầu từ tài liệu gốc + phân tích thị trường

---

## I. TỔNG QUAN PHƯƠNG ÁN

### 1.1 Nguyên tắc thiết kế
1. **Đúng theo tài liệu gốc**: Ưu tiên triển khai chính xác logic từ docx, không sáng tạo thêm
2. **Progressive disclosure**: Chỉ hiện nội dung khi HV cần, phù hợp cơ chế "chốt chặn"
3. **Async & non-blocking**: Scrape link không chặn nhập liệu ô khác
4. **Inline feedback**: Mọi validation hiển thị ngay tại ô, không dùng popup cho lỗi thường
5. **Multi-role workflow**: Phân tách rõ view HV / TG / GV

### 1.2 Kiến trúc màn hình

```
+------------------------------------------------------------------+
|  TOP NAV: Logo | Khóa 67 | [Thông báo] | [Avatar - Tên user]    |
+----------+-------------------------------------------------------+
|          |                                                       |
| SIDEBAR  |     MAIN CONTENT AREA                                |
| -------- |                                                       |
| Home     |  Breadcrumb: Khóa 67 > Unit 3 > Speaking              |
| Bài tập  |                                                       |
|  Speaking|  +---------------------------------------------------+|
|  Writing |  |                                                   ||
| Tiến độ  |  |  (NỘI DUNG THAY ĐỔI THEO CONTEXT)               ||
| Điểm     |  |                                                   ||
|          |  +---------------------------------------------------+|
+----------+-------------------------------------------------------+
```

---

## II. MODULE SPEAKING - CHI TIẾT MÀN HÌNH

### 2.1 Screen: HV làm bài Speaking

```
+------------------------------------------------------------------+
| < Quay lại      SPEAKING - LUYỆN TẬP KỸ NĂNG "LÀM RÕ" - LEVEL 1|
+------------------------------------------------------------------+
|                                                                  |
| [Hướng dẫn lấy share link]                              [? Help] |
| +--------------------------------------------------------------+ |
| | Nhấn vào đây để bắt đầu luyện tập                            | |
| | (Yêu cầu đăng nhập vào ChatGPT trước khi luyện tập)          | |
| |                                                               | |
| | Yêu cầu luyện ít nhất đủ 3 phần: Danh từ - Động từ -         | |
| | Tính từ, mỗi phần ít nhất 1 câu hỏi.                         | |
| +--------------------------------------------------------------+ |
|                                                                  |
| [Hướng dẫn share link: iPhone / Android]   ← ảnh hướng dẫn      |
|                                                                  |
|  LINK LUYỆN TẬP #1 *                                            |
|  +------------------------------------------------------------+ |
|  | https://chatgpt.com/share/abc123de-...               [X]   | |
|  +------------------------------------------------------------+ |
|  [v] Hợp lệ - 7 lượt tương tác              [Nội dung chi tiết]|
|                                                                  |
|  LINK LUYỆN TẬP #2 *                                            |
|  +------------------------------------------------------------+ |
|  | Paste link ChatGPT vào đây...                               | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  +------------------------------------------------------------+ |
|  |                    [ NỘP BÀI ]                              | |
|  +------------------------------------------------------------+ |
+------------------------------------------------------------------+
```

### 2.2 Trạng thái ô Link (6 states)

| State | Viền | Icon | Message | Background |
|-------|-------|------|---------|------------|
| **Empty** | Xám | - | Placeholder: "Paste link ChatGPT vào đây..." | Trắng |
| **Đang kiểm tra** | Xanh dương | Spinner | "Đang kiểm tra link..." | Xanh nhạt |
| **Đang scrape** | Xanh dương | Spinner | "Đang lấy nội dung..." | Xanh nhạt |
| **Hợp lệ** | Xanh lá | Check | "Hợp lệ - X lượt tương tác" + nút [Nội dung chi tiết] | Xanh lá nhạt |
| **Sai format** | Đỏ | X | "Sai format link. Có vẻ bạn đã copy trực tiếp URL từ trình duyệt..." | Đỏ nhạt |
| **Dán nhiều link** | Đỏ | X | "Chỉ paste 1 link vào ô" | Đỏ nhạt |
| **Chat quá ít** | Đỏ | Warning | "Bạn chat quá ít. Hãy làm lại bài Speaking nhé" | Đỏ nhạt |
| **Scrape thất bại** | Cam | Warning | "Không lấy được nội dung. Vui lòng thử lại" + nút [Thử lại] | Cam nhạt |

> **Lưu ý từ tài liệu gốc**: "Chat quá ít" (≤4 lần "Học viên:") → BẮT BUỘC thay link, không cho nộp. Khác với "ô trống" vẫn cho nộp thiếu.

### 2.3 Dialog Submit - 3 trường hợp

**Case A: Có ô sai format → CHẶN NỘP**
```
+--------------------------------------------------+
|  (X) Lỗi format link                             |
|                                                  |
|  Có bài tập Speaking bị sai format link.          |
|  Hãy sửa lại.                                   |
|                                                  |
|            [ Đi tới chỗ cần sửa ]               |
|  (auto scroll + focus + highlight ô sai đầu tiên)|
+--------------------------------------------------+
```

**Case B: Ô trống (không sai format) → CẢNH BÁO, vẫn cho nộp**
```
+--------------------------------------------------+
|  (!) Bài nộp chưa đầy đủ                         |
|                                                  |
|  Vẫn còn bài tập Speaking chưa nộp.              |
|  Bạn có muốn nộp thiếu bài?                      |
|                                                  |
|  [Bổ sung bài tập Speaking]     [Nộp thiếu]     |
|  (jump ô trống đầu tiên)        (tạo submission) |
+--------------------------------------------------+
```

**Case C: Tất cả OK → Nộp thành công**

### 2.4 Screen: GV tạo bài Speaking

```
+------------------------------------------------------------------+
|  TẠO BÀI TẬP SPEAKING                                           |
+------------------------------------------------------------------+
|                                                                  |
|  1. THÔNG TIN BÀI TẬP                              [-] collapse |
|  +------------------------------------------------------------+ |
|  | Tiêu đề *    [                                     ]       | |
|  | Mô tả        [                                     ]       | |
|  | Hướng dẫn    [                                     ]       | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  2. CẤU HÌNH NỘI DUNG SPEAKING                     [-] collapse |
|  +------------------------------------------------------------+ |
|  | Số lượng ô link *  [ 2 ]  [+] [-]                          | |
|  |                                                            | |
|  | Ô #1: Prompt/Nội dung  [                         ]         | |
|  | Ô #2: Prompt/Nội dung  [                         ]         | |
|  |                                                            | |
|  | Hướng dẫn lấy share link  [                      ]         | |
|  | Link hợp lệ: https://chatgpt.com/share/{id} (auto)        | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  3. QUY ĐỊNH NỘP BÀI                               [-] collapse |
|  +------------------------------------------------------------+ |
|  | Cho phép nộp thiếu *   [v] Bật                             | |
|  |   → Thiếu link: cảnh báo + cho xác nhận                   | |
|  | Sai format: chặn nộp (auto)                                | |
|  | Cho phép nộp lại       [ ] Tắt                             | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  4. GIAO CHO AI *                                   [-] collapse |
|  5. THỜI GIAN                                       [-] collapse |
|  6. CHẤM ĐIỂM                                      [-] collapse |
|  7. THÔNG BÁO                                      [-] collapse |
|                                                                  |
|  [Xem trước]                           [Lưu nháp] [Tạo bài]   |
+------------------------------------------------------------------+
```

### 2.5 Screen: GV chấm bài Speaking

```
+------------------------------------------------------------------+
|  CHẤM BÀI: Nguyễn Văn A - Speaking Unit 3                       |
+------------------------------------------------------------------+
|  Trạng thái: Đã nộp (đầy đủ) | 15/04/2026 14:30                |
|                                                                  |
|  Link #1: https://chatgpt.com/share/abc123                      |
|  Tương tác: 7 lượt        [Xem nội dung chi tiết]              |
|                                                                  |
|  Link #2: https://chatgpt.com/share/def456                      |
|  Tương tác: 5 lượt        [Xem nội dung chi tiết]              |
|                                                                  |
|  +------------------------------------------------------------+ |
|  | Điểm: [  ] / 10     Nhận xét: [                    ]       | |
|  +------------------------------------------------------------+ |
|  |                         [Trả bài cho HV]                   | |
|  +------------------------------------------------------------+ |
+------------------------------------------------------------------+
```

---

## III. MODULE WRITING - CHI TIẾT MÀN HÌNH

### 3.1 Screen: Writing Section 1 - "Phân tích đề và Brainstorm"

```
+------------------------------------------------------------------+
|  WRITING - Unit 4                                                |
|  [1. Phân tích đề (*)]---[2. Outline (🔒)]---[3. Viết bài (🔒)] |
|       (đang làm)           (khóa)              (khóa)           |
+------------------------------------------------------------------+
|                                                                  |
|  PHÂN TÍCH ĐỀ BÀI                                              |
|  +------------------------------------------------------------+ |
|  | Đề bài:                                                    | |
|  | Many people buy products that they do not really need and   | |
|  | replace old products with new ones unnecessarily. Why do    | |
|  | people buy things they do not need? Do you think this is    | |
|  | a good thing?                                               | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  Paste link ChatGPT "Writing Lesson 4" xuống ô dưới đây: *     |
|  +------------------------------------------------------------+ |
|  | https://chatgpt.com/share/...                               | |
|  +------------------------------------------------------------+ |
|  [v] Hợp lệ                                                    |
|  ⚠ Bắt buộc. Không có link → khóa toàn bộ ô phía sau          |
|                                                                  |
|  BẢNG PHÂN TÍCH                                                |
|  +-----------------------------------+-------------------------+ |
|  | Câu 1: Đề bài yêu cầu làm        | [ô HV điền - màu vàng] | |
|  | điều gì?                          |                         | |
|  +-----------------------------------+-------------------------+ |
|  | Câu 2: Cần làm điều này với       | [ô HV điền - màu xanh] | |
|  | phần nào trong đề?                |                         | |
|  +-----------------------------------+-------------------------+ |
|  | Làm rõ một số nội dung:           |                         | |
|  | - "this" là gì?                   | [ô HV điền - màu vàng] | |
|  | - Bài viết cần nêu điều gì?      | [ô HV điền - màu vàng] | |
|  | - Nêu ví dụ sản phẩm...          | [ô HV điền - màu vàng] | |
|  +-----------------------------------+-------------------------+ |
|  | Câu 3: Còn sót nội dung gì?      | [ô HV điền]            | |
|  |                                   | → [Xem đáp án] (hiện   | |
|  |                                   |   sau khi điền xong)    | |
|  +-----------------------------------+-------------------------+ |
|  ⚠ Bắt buộc mọi ô có nội dung. Thiếu → khóa ô phía sau       |
|                                                                  |
|  BRAINSTORM                                                     |
|  +-----------------------------------+-------------------------+ |
|  | Câu hỏi                          | Câu trả lời (idea)     | |
|  +-----------------------------------+-------------------------+ |
|  | Nguyên nhân bên trong:           | [ô HV điền]            | |
|  | (Hướng suy nghĩ Lợi - Hại)      |                         | |
|  +-----------------------------------+-------------------------+ |
|  | Nguyên nhân bên ngoài:           | [ô HV điền]            | |
|  +-----------------------------------+-------------------------+ |
|  | Lợi ích cho các bên?             | [ô HV điền]            | |
|  +-----------------------------------+-------------------------+ |
|  | Tác hại cho các bên?             | [ô HV điền]            | |
|  |                                   | → [Xem đáp án]         | |
|  +-----------------------------------+-------------------------+ |
|                                                                  |
|  CHỌN IDEA CHO BÀI VIẾT                                        |
|  +----------------------+-------+-------------------------------+ |
|  | Thân bài 1           | Idea 1| [ô HV điền]                  | |
|  |                      | Idea 2| [ô HV điền]                  | |
|  |                      | Thông | [ô HV điền] ← max 20 từ     | |
|  |                      | điệp  | Số từ: 15/20                 | |
|  |                      | chung |                               | |
|  +----------------------+-------+-------------------------------+ |
|  | Thân bài 2           | (tương tự)                         | |
|  +----------------------+-------+-------------------------------+ |
|                                                                  |
|          [ XÁC NHẬN HOÀN THÀNH SECTION 1 ]                     |
|  (check: link OK + mọi ô bắt buộc đã điền → mở khóa Section 2)|
+------------------------------------------------------------------+
```

### 3.2 Screen: Writing Section 2 - "Bảng Outline"

**Trạng thái khóa:**
```
+------------------------------------------------------------------+
|  [1. Phân tích đề (v)]---[2. Outline (*)]---[3. Viết bài (🔒)]  |
+------------------------------------------------------------------+
|                                                                  |
|  🔒 BẢNG OUTLINE                                                |
|  +------------------------------------------------------------+ |
|  |                                                            | |
|  |  (overlay mờ + icon lock)                                  | |
|  |                                                            | |
|  |  Bạn cần hoàn thành toàn bộ các nội dung phía trước       | |
|  |  để bắt đầu làm phần này.                                 | |
|  |                                                            | |
|  |  [← Quay lại Phân tích đề]                                | |
|  +------------------------------------------------------------+ |
+------------------------------------------------------------------+
```

**Trạng thái mở khóa (Section 1 đã xác nhận):**
```
+------------------------------------------------------------------+
|  [1. Phân tích đề (v)]---[2. Outline (*)]---[3. Viết bài (🔒)]  |
+------------------------------------------------------------------+
|                                                                  |
|  XÂY DỰNG DÒNG LẬP LUẬN CHO THÂN BÀI SỐ 1                    |
|  +--------------------+----------------------------------------+ |
|  | Nội dung           | Dòng lập luận                          | |
|  +--------------------+--------------------+-------------------+ |
|  | Trọng tâm bàn luận:                    | Thông điệp chung: | |
|  |        (1) ← đang active               |       (2) 🔒      | |
|  +--------------------+--------+----------+-------------------+ |
|  | Supporting idea 1  | Đ.đầu | Đ.giữa  | Đ.cuối            | |
|  |                    | (1)🔒 | (5)🔒   | (3)🔒             | |
|  +--------------------+--------+----------+-------------------+ |
|  | Supporting idea 2  | Đ.đầu | Đ.giữa  | Đ.cuối            | |
|  |                    | (1)🔒 | (6)🔒   | (4)🔒             | |
|  +--------------------+--------+----------+-------------------+ |
|                                                                  |
|  (Bảng tương tự cho Thân bài số 2)                              |
|                                                                  |
|  ⚠ Điền tuần tự theo số thứ tự (1) → (2) → (3)...             |
|  ⚠ Nhảy cóc → cảnh báo "Hãy hoàn thành các ô theo đúng        |
|    thứ tự quy định, không được nhảy cóc"                        |
|  ⚠ Điền xong mỗi ô → popup confirm với thông điệp từ GV       |
|                                                                  |
|  +------------------------------------------------------------+ |
|  | Comment GV: [                                     ]         | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  [Nộp Outline]                                                  |
|  ⚠ Còn ô trống mà nộp → "Nếu không làm đủ bảng outline thì   |
|    GV không thể chỉnh sửa... Hãy bổ sung đầy đủ nhé."         |
|                                                                  |
|  --- Sau khi HV nộp, GV nhìn thấy: ---                         |
|  [GV: Nhận xét outline]  [GV: THÔNG QUA] ← nhấn = mở Section 3|
+------------------------------------------------------------------+
```

### 3.3 Screen: Writing Section 3 - "Viết bài và sửa lại"

```
+------------------------------------------------------------------+
|  [1. Phân tích đề (v)]---[2. Outline (v)]---[3. Viết bài (*)]   |
+------------------------------------------------------------------+
|                                                                  |
|  Viết Full bài essay ở bảng outline trên vào ô dưới đây         |
|  Tham khảo: [List paraphrase]                                   |
|                                                                  |
|  --- BƯỚC REVIEW (5 link ChatGPT) ---                           |
|                                                                  |
|  1. Viết xong mở bài → check ở [link này]:                      |
|  +------------------------------------------------------------+ |
|  | Paste link ChatGPT...                                      | |
|  +------------------------------------------------------------+ |
|  ⚠ Bắt buộc. Không có → khóa ô tiếp theo                      |
|                                                                  |
|  2. Viết xong thân bài → check Topic Sentence ở [link này]:    |
|  +------------------------------------------------------------+ |
|  | Paste link ChatGPT...                                🔒    | |
|  +------------------------------------------------------------+ |
|                                                                  |
|  3. Check cách triển khai lập luận ở [link này]:                |
|  4. Check độ rõ ràng ngôn từ ở [link này]:                      |
|  5. Viết xong kết bài → check ở [link này]:                    |
|  (Tất cả đều bắt buộc, validate format giống Speaking)          |
|                                                                  |
|  --- VIẾT BÀI ---                                               |
|                                                                  |
|  HV VIẾT BÀI                                                    |
|  [B] [I] [U] [H1] [H2] [• List] [1. List] [Link]              |
|  +------------------------------------------------------------+ |
|  |                                                            | |
|  |  (Rich text editor - formatted text)                       | |
|  |                                                            | |
|  +------------------------------------------------------------+ |
|  Số từ: 247 / min: 250 - max: 400                              |
|  [=========================-----]  62%                           |
|  (!) Cần tối thiểu 250 từ để nộp bài                           |
|                                                                  |
|  [Lưu nháp]                               [ NỘP BÀI WRITING ] |
+------------------------------------------------------------------+
|                                                                  |
|  --- SAU KHI CHẤM (hiện thêm phần dưới) ---                    |
|                                                                  |
|  COMMENT CỦA GV (bài chấm AI + TG/GV edit)                    |
|  +------------------------------------------------------------+ |
|  | "The maps illustrate the main changes                      | |
|  |  [which have taken place] ← highlight đỏ                   | |
|  |  → Sửa: "that took place"                                 | |
|  |  → Lý do: Lỗi thì động từ. Khoảng thời gian đã           | |
|  |    kết thúc trong quá khứ..."                              | |
|  +------------------------------------------------------------+ |
|  Trạng thái: [Đã verified bởi TG] / [Chưa verified]           |
|                                                                  |
|  HV SỬA LẠI THEO COMMENT                                       |
|  +------------------------------------------------------------+ |
|  | (Rich text editor - HV viết lại lần 2)                     | |
|  +------------------------------------------------------------+ |
|  ⚠ GV quy định bắt buộc sửa → không sửa = bài chưa hoàn thành|
+------------------------------------------------------------------+
```

### 3.4 Screen: Luồng chấm bài (TG + GV)

```
LUỒNG: HV nộp → AI chấm → TG verify → GV trả bài

+------------------------------------------------------------------+
|  CHẤM BÀI: Nguyễn Văn A - Writing Unit 4                        |
|  Trạng thái: [Đang chờ verify]                                  |
+------------------------------------------------------------------+
|                                                                  |
|  BÀI VIẾT GỐC CỦA HV                     BÀI CHẤM             |
|  (bên trái, read-only)                   (bên phải, editable)  |
|  +---------------------------+ +-------------------------------+ |
|  | The maps illustrate the  | | original: "which have taken  | |
|  | main changes which have  | | place"                       | |
|  | taken place in...        | | improved: "that took place"  | |
|  |                          | | reason: "Lỗi thì động từ..."| |
|  |                          | |                               | |
|  |                          | | [Edit] [Xóa comment này]    | |
|  +---------------------------+ +-------------------------------+ |
|                                                                  |
|  Version: [v1 AI gốc] [v2 Sau TG] [v3 Sau GV] ← tab chuyển đổi|
|                                                                  |
|  --- Nếu là Trợ giảng: ---                                      |
|  [DONE - Xác nhận đã verify]                                    |
|  → webhook n8n (tính khối lượng TG)                              |
|  → trạng thái chuyển "Đã verified"                              |
|                                                                  |
|  --- Nếu là Giảng viên: ---                                     |
|  Trạng thái verify: [Đã verified bởi TG Lê Thị B]              |
|  [TRẢ BÀI CHO HV]     (GV có thể trả bài luôn dù chưa verify) |
+------------------------------------------------------------------+
```

---

## IV. DESIGN SYSTEM

### 4.1 Color Palette

| Token | Hex | Sử dụng |
|-------|-----|---------|
| Primary | #2563EB | Buttons chính, links, active states |
| Primary Light | #DBEAFE | Background ô đang active |
| Success | #16A34A | Hợp lệ, hoàn thành, verified |
| Success Light | #DCFCE7 | Background ô hợp lệ |
| Warning | #F59E0B | Cảnh báo nhẹ, gần limit |
| Warning Light | #FEF3C7 | Background warning |
| Error | #DC2626 | Sai format, block, lỗi |
| Error Light | #FEE2E2 | Background lỗi |
| Locked | #9CA3AF | Ô bị khóa, disabled |
| Locked Light | #F3F4F6 | Background ô khóa |
| Yellow Cell | #FFF9C4 | Ô HV cần điền (màu vàng theo tài liệu gốc) |
| Blue Cell | #BBDEFB | Ô đặc biệt (màu xanh lam theo tài liệu gốc) |
| Neutral 900 | #111827 | Text chính |
| Neutral 500 | #6B7280 | Text phụ, caption |
| White | #FFFFFF | Card, ô trống |

### 4.2 Typography

| Element | Font | Size | Weight |
|---------|------|------|--------|
| Page Title | Be Vietnam Pro | 24px | 700 |
| Section Title | Be Vietnam Pro | 20px | 600 |
| Table Header | Be Vietnam Pro | 14px | 600 |
| Body / Cell | Be Vietnam Pro | 14px | 400 |
| Caption / Status | Be Vietnam Pro | 12px | 400 |
| Button | Be Vietnam Pro | 14px | 600 |

### 4.3 Components cần thiết kế

| Component | Variants | Đặc thù dự án |
|-----------|----------|----------------|
| **LinkInput** | Empty, Loading, Scraping, Valid, Error-format, Error-multi, Error-ít-tương-tác, Scrape-fail | Component riêng cho ô link ChatGPT |
| **EditableCell** | Locked, Active, Filled, Error-empty | Click → mở formatted text editor |
| **CellEditor** | Toolbar (B/I/U/List/Link) + editable area + autosave indicator | Inline trong cell |
| **Stepper** | Active, Completed, Locked (3 bước) | Cho Writing 3 Section |
| **GatingOverlay** | Locked overlay + message + back button | Phủ lên section bị khóa |
| **ConfirmPopup** | Thông điệp tùy chỉnh + nút Confirm | Popup sau mỗi ô outline |
| **WordCounter** | Under-min (đỏ), In-range (xanh), Near-max (vàng), Over-max (đỏ) | Thanh progress + số |
| **SubmitDialog** | Block (sai format), Warn (thiếu bài), Success | 3 loại dialog |
| **GradeCard** | Original highlight + improved + reason | Parse từ JSON n8n |
| **VersionTabs** | v1 AI / v2 TG / v3 GV | Chuyển đổi version bài chấm |
| **StatusBadge** | Submitted, Incomplete, Graded, Verified, Returned | Trạng thái bài |
| **FormSection** | Collapsible accordion cho form GV | 7-8 nhóm config |

---

## V. USER FLOWS CHI TIẾT

### 5.1 Flow Speaking (đầy đủ theo tài liệu gốc)

```
HV mở bài Speaking
    |
    v
Hiển thị: hướng dẫn + N ô "Link luyện tập" (N từ config GV)
    |
    v
HV paste link vào ô → click ra ngoài (blur)
    |
    v
[Bước 1: Chuẩn hóa] Trim + gom dòng
    |
    v
[Bước 2: Detect nhiều link]
    |-- >1 URL → "Dán nhiều link" + "Chỉ paste 1 link" → DỪNG
    |
    v
[Bước 3: Check format]
    |-- Sai format → "Sai format link..." → DỪNG
    |-- Đúng format → Set "Hợp lệ" → Trigger scrape (ASYNC)
    |
    v
[Scrape async] (không block ô khác)
    |-- Thành công → Lưu nội dung + icon thành công
    |   |
    |   v
    |   [Đếm "Học viên:"]
    |   |-- ≤4 lần → "Bạn chat quá ít" → BẮT thay link
    |   |-- >4 lần → Ô hoàn tất
    |
    |-- Thất bại → "Không lấy được nội dung" + [Thử lại]
    |
    v
HV nhấn [Nộp bài]
    |
    v
[Final validation theo ưu tiên]
    |-- (A) Có ô sai format/nhiều link → CHẶN + jump to error
    |-- (B) Có ô trống → Dialog cảnh báo nộp thiếu
    |   |-- [Bổ sung] → jump ô trống đầu tiên
    |   |-- [Nộp thiếu] → tạo submission + log bảng tổng hợp
    |-- (C) Đủ hết → tạo submission thành công
```

### 5.2 Flow Writing 3 Section (đầy đủ)

```
HV mở bài Writing → Load trạng thái lock/unlock
    |
    v
SECTION 1: Phân tích đề & Brainstorm (luôn mở)
    |
    ├─ Paste link ChatGPT → validate giống Speaking
    |   Không có link → KHÓA toàn bộ ô phía sau
    |
    ├─ Điền bảng phân tích (formatted text, autosave)
    |   Mọi ô bắt buộc phải có nội dung
    |
    ├─ Điền bảng brainstorm
    |
    ├─ Chọn idea cho Thân bài 1 + 2
    |   "Thông điệp chung" max 20 từ
    |
    ├─ Điền xong ô chỉ định → hiện [Xem đáp án]
    |
    └─ Nhấn [Xác nhận Section 1]
        |-- Fail (thiếu ô/link) → highlight ô + lỗi
        |-- Pass → đánh dấu hoàn thành → MỞ KHÓA Section 2
    |
    v
SECTION 2: Bảng Outline
    |
    ├─ Điền ô tuần tự (1) → (2) → (3) → ... (không nhảy cóc)
    |   Mỗi ô xong → popup confirm với thông điệp GV
    |
    ├─ Nhấn [Nộp Outline]
    |   Còn ô trống → cảnh báo bổ sung
    |
    └─ GV review outline
        ├─ GV gõ comment
        └─ GV nhấn [Thông qua] → MỞ KHÓA Section 3
    |
    v
SECTION 3: Viết bài & sửa lại
    |
    ├─ 5 link ChatGPT review (tuần tự, mỗi link bắt buộc)
    |   Không có link → khóa ô tiếp
    |
    ├─ Gõ bài vào "HV Viết bài" (word count real-time)
    |
    ├─ Nhấn [Nộp bài]
    |   Check: Section 1+2 đã xác nhận? Word limit OK?
    |
    └─ Hệ thống gửi webhook n8n:
        {đề bài, bài viết, ảnh biểu đồ (Task 1), tên HW/GV/HV}
    |
    v
n8n trả JSON bài chấm → Hệ thống parse + hiển thị
    |
    v
TG vào edit bài chấm → nhấn [Done]
    → webhook n8n (tính khối lượng TG)
    → Trạng thái: "Đã verified"
    → Lưu Version 2
    |
    v
GV review → nhấn [Trả bài]
    → Lưu Version 3
    → HV nhận bài chấm
    |
    v
HV sửa bài (nếu GV bắt buộc) → viết vào "HV Sửa lại"
    Không sửa → bài chưa hoàn thành (hiện ở tổng hợp)
```

---

## VI. PHÂN KỲ PHÁT TRIỂN ĐỀ XUẤT

### Phase 1: Core Flow (ưu tiên cao nhất)
- Speaking: ô link + validate pipeline (blur) + scrape async + đếm tương tác + submit 3 case
- Writing Section 1: link ChatGPT + bảng phân tích + brainstorm + chọn idea + xác nhận
- Gating mechanism: khóa/mở section
- Formatted text editor trong cell (B/I/U/bullet/link)
- Autosave

### Phase 2: Outline + Grading
- Writing Section 2: bảng outline tuần tự + confirm popup + GV comment + nút Thông qua
- Writing Section 3: 5 link review + viết bài + word count + submit
- Tích hợp n8n: gửi webhook + parse JSON bài chấm + hiển thị highlight
- Luồng TG verify + GV trả bài
- 3 version bài chấm

### Phase 3: GV Tools + Polish
- Form GV tạo bài Speaking (7 nhóm)
- Form GV tạo bài Writing (8 nhóm) + Writing Basic mode
- Bảng tổng hợp HV nộp thiếu
- HV sửa bài lần 2
- Nút "Xem đáp án" popup
- Thông báo + nhắc hạn

---

## VII. TECH STACK ĐỀ XUẤT

| Layer | Công nghệ | Lý do chọn |
|-------|-----------|------------|
| Frontend | Next.js + TypeScript | SSR, routing tốt, phù hợp LMS |
| UI Library | Tailwind CSS + Shadcn/ui | Component sẵn, dễ customize, đẹp |
| Rich Text Editor | TipTap (headless) | Extensible, hỗ trợ table editing, autosave |
| State | Zustand | Lightweight, đủ cho multi-section state |
| Backend | Next.js API Routes hoặc NestJS | Tùy scale team |
| Scraper | n8n Workflow (đã có sẵn) | Theo tài liệu gốc: "logic như ở Workflow này" |
| Auto-grading | n8n Webhook | Nhận bài → chấm → trả JSON |
| Database | PostgreSQL | Relational, lưu version, submission |
| Realtime | WebSocket hoặc SSE | Cập nhật trạng thái scrape async |

---

## VIII. TÓM TẮT QUYẾT ĐỊNH

| Hạng mục | Quyết định | Cơ sở |
|----------|------------|-------|
| Validate link | On blur, pipeline 3 bước (chuẩn hóa → detect multi → check format) | Tài liệu gốc quy định rõ |
| Scrape | Async, không block, mỗi ô status riêng | Tài liệu gốc: "scrape async không block" |
| Đếm tương tác | ≤4 lần "Học viên:" → BẮT thay link | Tài liệu gốc: "Bắt phải thay link khác" |
| Submit Speaking | 3 mức ưu tiên A/B/C | Tài liệu gốc quy định thứ tự |
| Gating Writing | Section lock/unlock, link → ô → section | Tài liệu gốc: "chốt chặn" |
| Outline | Điền tuần tự, không nhảy cóc, confirm popup | Tài liệu gốc quy định rõ |
| Mở Section 3 | GV nhấn "Thông qua" | Tài liệu gốc: "chưa nhấn thông qua thì chưa hiện" |
| Chấm bài | JSON parse thay Markdown thô | Tài liệu gốc: "đổi lại: parse JSON" |
| Version bài chấm | 3 version (AI / TG / GV) | Tài liệu gốc: phục vụ tính lương |
| Cell background | Vàng = HV điền, Xanh lam = đặc biệt | Theo mẫu bài trong tài liệu gốc |
