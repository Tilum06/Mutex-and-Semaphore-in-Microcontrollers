# Kế hoạch Chi tiết Làm Slide Canva — Phần Mutex trong RTOS (10 Slide)

> **Dự án Canva của nhóm:** [Mutex & Semaphore (ID: `DAHcBsCiaow`)](https://www.canva.com/design/DAHcBsCiaow/dpPjlczVzlrt8b0-WW8H7A/edit)  
> **Nguồn lý thuyết:** [mutex.md](./mutex.md) và 4 tài liệu gốc trong `docs/mutex/`  
> **Phạm vi:** Phần **Mutex — Người 1** (đặt ở **ĐẦU bài thuyết trình**, ngay sau Trang 1 Bìa và trước phần Semaphore)  
> **Quy mô:** **10 trang slide** (`Trang 2` đến `Trang 11` trên Canva; phần Semaphore hiện có dịch chuyển sang `Trang 12` – `Trang 22`)

---

## 1. Kết quả Review Dự án Canva Hiện có & Quy hoạch Thứ tự

### 1.1. Tóm tắt hiện trạng 12 trang đã có trên Canva (`DAHcBsCiaow`)
- **Trang 1 (Bìa chung):** Nền bìa HCMUT (`mediaId: MAHcBmRIG78`, `1920 x 1080`), tiêu đề `"Mutex & Semaphore"` (`73.3px`), thông tin GVHD Võ Tuấn Bình và 3 thành viên (Hoàng Bùi Nghĩa Dũng, Võ Chí Cương, Nguyễn Phúc Vĩnh, `43.6px`).
- **Trang 2 – Trang 12 (11 trang phần Semaphore & chuyển sang Demo):**
  - *Trang 2–3* dùng nền `MAHcBm6rxw0`, thanh Header `#462de6`, font `YACkoCjjZNk,0`.
  - *Trang 4–12* (được chuẩn hóa đồng bộ rất đẹp) dùng nền khung HCMUT `MAHcCOhzk48` (riêng Trang 6 dùng `MAHcCKjKYVk`), thanh Header `#4430df`, font chuẩn `YAGyDvJ_4Ts,0` cho văn bản và `YACkoCpVbHs,0` cho code, kèm thanh tóm tắt đáy (`#f1eeff`) và số trang góc dưới phải (`03`..`10`).
- **Ghi nhận liên kết nội dung:** Trang 11 hiện tại (*"Semaphore và Mutex"*) đã có bảng tổng hợp 3 cột *(Binary, Counting, Mutex)* và sơ đồ 3 khối *Priority inversion* ở mức tóm tắt. Do phần **Mutex** được đặt lên đầu trước **Semaphore**, 10 slide Mutex sẽ giải quyết sâu từ gốc bài toán đa nhiệm, cơ chế Token, Priority Inversion/Inheritance, Deadlock, API FreeRTOS cho đến Gatekeeper Task — còn bảng ở phần Semaphore phía sau đóng vai trò **nhắc lại và đối chiếu tổng kết** 3 cơ chế trước khi sang Demo.

### 1.2. Vị trí chèn 10 Slide Mutex trong bài thuyết trình chung

| Thứ tự trên Canva | Phần nội dung | Số trang | Mã số trang góc dưới phải |
| :---: | :--- | :---: | :---: |
| **Trang 1** | **Bìa chung:** *Mutex & Semaphore* (Giữ nguyên) | 1 | Không đánh số |
| **Trang 2 – Trang 11** | **Phần 1: MUTEX (10 slide của Người 1 — Chèn mới tại đây)** | **10** | **`01` đến `10`** |
| **Trang 12 – Trang 22** | **Phần 2: SEMAPHORE & Chuyển sang Demo** (11 slide hiện có) | 11 | *(Cập nhật lại số trang nối tiếp hoặc giữ theo phần)* |

---

## 2. Hệ thống Thiết kế Chuẩn (Canva Design System Specification)

Toàn bộ 10 slide phần Mutex phải tuân thủ tuyệt đối các thông số trích xuất từ các trang chuẩn (`Trang 4 – Trang 12`) của dự án Canva `DAHcBsCiaow`:

### 2.1. Kích thước, Ảnh nền & Vùng An toàn (Canvas & Safe Area)
- **Kích thước trang:** `1920 x 1080 px` (16:9).
- **Ảnh nền nội dung chuẩn:** Dùng nền khung HCMUT `mediaId: MAHcCOhzk48` (hoặc `MAHcCKjKYVk` cho slide so sánh 2 cột toàn màn hình như Trang 6).
- **Vùng nội dung an toàn (*Safe Content Zone*):** Vì viền trang trí và logo HCMUT chiếm dải bên trái và hai lề, toàn bộ nội dung chữ, bảng, hình, sơ đồ phải nằm trong:
  - **Chiều ngang:** `left = 346px` đến `right = 1568px` (Bề rộng chuẩn **`width = 1221px – 1223px`**).
  - **Chiều dọc:** `top = 160px` đến `bottom = 986px`.

### 2.2. Bảng màu chuẩn (Color Palette)

| Vai trò màu | Mã Hex | Áp dụng cụ thể trên Canva |
| :--- | :---: | :--- |
| **Tím chủ đạo (Brand Primary)** | `#4430df` | Thanh Header trên cùng, tiêu đề mục con (`38px bold`), khối bước kích hoạt đầu tiên trong sơ đồ, ô đánh số `1 / 2 / 3`, hàng tiêu đề bảng (`TABLE` header). |
| **Tím nhạt (Soft Lavender)** | `#f1eeff` | Nền các thẻ quy trình (*Flow Cards*), khung chứa code (*Code Box*), thẻ pill tóm tắt đầu cột, và **Thanh kết luận đáy** (*Bottom Takeaway Banner*). |
| **Trắng ánh tím (Header Text)** | `#f2f0ff` | Chữ tiêu đề slide (`64px`) nằm trên thanh Header `#4430df`. |
| **Trắng tinh (Pure White)** | `#ffffff` | Chữ trên hàng tiêu đề bảng, chữ trên khối `#4430df`, chữ số trong ô vuông `1, 2, 3`, và màu nền trang gốc. |
| **Xanh đen đậm (Navy Accent)** | `#182452` | Chữ đậm trong các thẻ `#f1eeff`, chữ thanh Takeaway đáy, chữ tiêu đề phụ giữa trang (`46px bold`), **chữ Code C**, và **số thứ tự trang** góc dưới phải. |
| **Than chì đậm (Body Text)** | `#24253b` | Toàn bộ đoạn văn giải thích chính (`32–36px`) và nội dung dữ liệu trong các ô bảng (`24–30px`). |
| **Xám xanh (Muted Caption)** | `#535572` | Dòng chú thích nhỏ dưới hình minh họa hoặc dòng ghi chú nguồn/API sát đáy (`26px`, `top: 986px`). |

### 2.3. Hệ thống Font chữ & Thang Cỡ chữ (Typography)

| Thành phần | `fontRef` trên Canva | Cỡ chữ (`fontSize`) | Trọng lượng & Kiểu | Màu sắc | `lineHeight` & Căn lề |
| :--- | :--- | :---: | :--- | :---: | :--- |
| **Tiêu đề trang (Slide Title)** | `YAGyDvJ_4Ts,0` | **`64 px`** | `normal` | `#f2f0ff` | `1.2`, căn trái (`start`) |
| **Tiêu đề nhấn giữa trang** | `YAGyDvJ_4Ts,0` | **`44 – 46 px`** | `bold` | `#182452` hoặc `#4430df` | `1.2`, căn giữa / trái |
| **Tiêu đề mục con / cột** | `YAGyDvJ_4Ts,0` | **`36 – 38 px`** | `bold` | `#4430df` | `1.2`, căn trái (`start`) |
| **Văn bản giải thích chính** | `YAGyDvJ_4Ts,0` | **`32 – 34 px`** *(chuẩn `34px`)* | `normal` | `#24253b` | `1.2`, căn trái (`start`) |
| **Chữ khối quy trình & Takeaway** | `YAGyDvJ_4Ts,0` | **`30 px`** | `bold` | `#ffffff` (nền đậm) / `#182452` (nền nhạt) | `1.2`, căn giữa (`center`) |
| **Chữ trong Bảng (`TABLE`)** | `YAGyDvJ_4Ts,0` | **`24 – 30 px`** *(nhiều dòng dùng `24–26px`)* | Header `bold`, Dữ liệu `normal` | `#ffffff` (header) / `#24253b` (body) | `1.2`, căn trái (`start`) |
| **Chú thích hình / Footnote đáy** | `YAGyDvJ_4Ts,0` | **`26 px`** | `normal` | `#535572` | `1.2`, căn giữa (`center`) |
| **Khối mã nguồn C (Code Box)** | **`YACkoCpVbHs,0`** | **`22 px`** | `normal` | `#182452` | `1.2`, căn trái (`start`) |
| **Số trang góc dưới phải** | `YAGyDvJ_4Ts,0` | **`22 px`** | `normal` | `#182452` | Căn phải (`end`) |

### 2.4. Thông số Tọa độ các Component Khuôn mẫu (Tái sử dụng trực tiếp)

1. **Thanh Header trên cùng (Header Bar):**
   - Shape chữ nhật `#4430df`: `top: -1, left: -1, width: 1922, height: 122`.
   - Khung chữ tiêu đề (`64px, #f2f0ff`): `top: 16, left: 184, width: 1570, height: 85`.
2. **Số trang góc dưới phải (Slide Number Badge):**
   - Khung chữ (`22px, #182452, align: end`): `top: 1014, left: 1695, width: 50, height: 36`.
3. **Thanh Kết luận Đáy (Bottom Takeaway Banner):**
   - Shape nền `#f1eeff`: `top: 908, left: 346, width: 1223, height: 71`.
   - Chữ kết luận (`30px bold #182452, align: center`): `top: 913, left: 367, width: 1181, height: 60`.
4. **Dòng Chú thích sát đáy (Bottom Footnote, nếu có):**
   - Khung chữ (`26px, #535572, align: center`): `top: 986, left: 338, width: 1223, height: 40`.
5. **Bố cục 2 Cột cân xứng (Two-Column Split — theo Trang 4 & 12):**
   - Cột trái: `left: 347, width: 593`. Cột phải: `left: 975, width: 593` (khe hở `35px`).
   - Mỗi cột: Tiêu đề `height: 46` (`38px bold #4430df`) + khoảng cách `13px` + Đoạn văn (`34px #24253b`).
6. **Bố cục Hình Trái + Giải thích Phải (theo Trang 7 & 8):**
   - Khung hình bên trái: `left: 346, top: 184–224, width: 651–710, height: 500–679`.
   - Cột chữ bên phải: `left: 1025–1080, width: 482–533` gồm 2–3 cụm tiêu đề `38px bold #4430df` + đoạn giải thích `34px #24253b`.
7. **Chuỗi Khối Quy trình Ngang (Horizontal Flow Cards — theo Trang 4, 9, 11):**
   - Chiều cao khối `height: 124`, nối bằng đường thẳng mũi tên `LINE` (`width: 38`, `height: 2`).
   - **3 khối / hàng:** mỗi khối `width: 382` (`left: 346, 767, 1187`).
   - **4 khối / hàng:** mỗi khối `width: 277` (`left: 346, 661, 977, 1292`).
   - **5 khối / hàng:** mỗi khối `width: 214` (`left: 346, 598, 851, 1103, 1355`).
   - Khối đầu tiên / khối nhấn mạnh tô `#4430df` chữ `#ffffff`; các khối sau tô `#f1eeff` chữ `#182452`.

---

## 3. Kế hoạch Chi tiết 10 Trang Slide Phần Mutex (`Trang 2 – Trang 11` trên Canva)

### Slide 1 (Canva Trang 2 · Badge `01`): Đa nhiệm, Tài nguyên dùng chung & Race Condition
- **Mẫu bố cục tham chiếu:** Phối hợp mẫu **Trang 6** *(2 cột + thẻ đánh số 1-2-3)* hoặc **Trang 4** *(2 cột + thanh Takeaway đáy)*, nền `MAHcCOhzk48`.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff` trên `#4430df`): `"Đa nhiệm & Bài toán Race Condition"`, Badge góc dưới: `"01"`.
  - **Nửa trên (`top: 165 – 460`):** Chia 2 cột (`left: 347, w: 593` và `left: 975, w: 593`):
    - **Cột trái — Tiêu đề `38px bold #4430df`:** `"Preemptive Multitasking"` + văn bản `34px #24253b`: *"Nhiều task chia sẻ 1 CPU. Khi task ưu tiên cao hơn chuyển sang Ready, scheduler lập tức tạm dừng task ưu tiên thấp đang chạy."*
    - **Cột phải — Tiêu đề `38px bold #4430df`:** `"3 loại tài nguyên dùng chung"` + 3 dòng có ô vuông đánh số `1, 2, 3` (`45x45px` nền `#4430df`, chữ trắng `24px bold` giống Trang 6) kèm chữ `32px #24253b`:
      - `1` Biến toàn cục, cấu trúc dữ liệu, buffer RAM.
      - `2` Ngoại vi phần cứng: UART, I2C, SPI, LCD.
      - `3` Hàm non-reentrant: `printf()`, `rand()`.
  - **Nửa dưới (`top: 520 – 870`):**
    - Tiêu đề phụ (`38px bold #4430df`, `left: 347`): `"Xung đột trong Critical Section"`
    - Hàng **3 khối quy trình ngang** (`w: 382, h: 124`, nối bằng `LINE` `w: 38`, giống Trang 11):
      - Khối 1 (`#4430df`, chữ `#ffffff`): `"Task 1 (Prio thấp)\nđang truyền UART"`
      - Khối 2 (`#f1eeff`, chữ `#182452`): `"Task 2 (Prio cao)\nPreempt giữa chừng"`
      - Khối 3 (`#f1eeff`, chữ `#182452`): `"Chuỗi UART bị trộn\n→ Race Condition"`
    - Hoặc chèn hình chụp *RTX: Preemptive Scheduling* từ `RT-Scheduling.pdf` (Trang 4) ở khung bên trái (`w: 590`) và 3 khối quy trình xếp dọc/ngang bên phải.
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Cần cơ chế Mutual Exclusion để bảo vệ Critical Section tại mỗi thời điểm chỉ 1 task truy cập."` (`30px bold #182452`).
- **Speaker Notes:** *"1 phút. Trong bare-metal super-loop các hàm chạy tuần tự nên ít xung đột. Khi lên RTOS đa nhiệm có preemptive scheduling, một task đang gửi dở chuỗi qua UART hoặc cập nhật biến nhiều byte có thể bị task ưu tiên cao hơn ngắt ngang, gây trộn dữ liệu (Race Condition). Đoạn mã chạm tài nguyên chung gọi là Critical Section."*

---

### Slide 2 (Canva Trang 3 · Badge `02`): Khái niệm Mutex & Mô hình Thẻ bài (Token Model)
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 7 / Trang 8** *(Hình minh họa lớn bên trái + Các mục giải thích bên phải + Thanh Takeaway đáy)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Khái niệm Mutex & Cơ chế Token"`, Badge: `"02"`.
  - **Cột trái (`top: 185, left: 346, w: 690, h: 610`):** Chèn ảnh chụp **`Figure 8.1: Mutual exclusion implemented using a mutex`** từ `docs/mutex/Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` — **Trang 2**.
  - **Cột phải (`left: 1065, w: 503`):** 3 cụm tiêu đề `38px bold #4430df` + văn bản `32–34px #24253b`:
    - **Cụm 1 (`top: 185`):** `"MUTual EXclusion"` — *"Dạng đặc biệt của binary semaphore, đảm bảo chỉ duy nhất 1 task giữ quyền truy cập tài nguyên tại một thời điểm."*
    - **Cụm 2 (`top: 410`):** `"Quy trình Take → Give"` — *"1. Take để nhận thẻ bài (Token Holder). 2. Task khác hỏi lấy sẽ bị Blocked. 3. Dùng xong bắt buộc Give để trả thẻ."*
    - **Cụm 3 (`top: 660`):** `"Kỷ luật lập trình viên"` — *"Mutex không khóa vật lý thanh ghi/RAM; mọi task phải tuân thủ quy ước hỏi thẻ trước khi truy cập."*
  - **Chú thích dưới hình (`top: 815, left: 346, w: 690`, `26px #535572`):** `"Figure 8.1 — Mastering the FreeRTOS Real Time Kernel (tr. 2)"`.
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Thẻ bài (Token) luôn gắn với tài nguyên: lấy được thẻ mới được phép dùng, dùng xong phải trả."`
- **Speaker Notes:** *"1 phút. Mutex viết tắt từ Mutual Exclusion. Hãy tưởng tượng Mutex như một chiếc chìa khóa hay thẻ bài (Token) gắn trước cửa Critical Section như Figure 8.1: Task 1 lấy thẻ (A) để vào dùng tài nguyên (B); Task 2 đến sau không có thẻ nên bị kernel đưa vào Blocked (C); chỉ khi Task 1 trả thẻ thì Task 2 mới được vào (D)."*

---

### Slide 3 (Canva Trang 4 · Badge `03`): Bản chất Mutex & So sánh với Binary Semaphore
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 11 / Trang 9** *(2 cột nhấn đặc tính ở trên + Bảng so sánh ở giữa + Thanh Takeaway đáy)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Bản chất Mutex & So sánh Semaphore"`, Badge: `"03"`.
  - **Hàng trên (`top: 165 – 355`) — 2 Thẻ đặc tính nổi bật (theo style cột Trang 6):**
    - **Cột trái (`left: 347, w: 593`):** Pill tiêu đề `#f1eeff` (`32px bold #182452`): `"1. Quyền sở hữu (Ownership)"` + text `30px #24253b`: *"Chỉ task đã Take thành công mới được quyền Give (trả về pdFAIL nếu sai chủ). Bắt buộc phải trả lại thẻ bài."*
    - **Cột phải (`left: 975, w: 593`):** Pill tiêu đề `#f1eeff` (`32px bold #182452`): `"2. Kế thừa ưu tiên & Cấm dùng trong ISR"` + text `30px #24253b`: *"Có Priority Inheritance. Tuyệt đối KHÔNG gọi trong ISR vì ISR không phải Task (không có TCB) và không thể Blocked."*
  - **Phần giữa (`top: 390 – 860`) — Bảng `TABLE` so sánh 6 tiêu chí (`left: 347, w: 1221`, font `26px`, header `#4430df` chữ `#ffffff bold`, body `#24253b`):**

| Tiêu chí | Mutex | Binary Semaphore |
| :--- | :--- | :--- |
| **Mục đích chính** | Bảo vệ tài nguyên (*Mutual Exclusion*) | Đồng bộ sự kiện (*Synchronization*) |
| **Chủ sở hữu (*Ownership*)** | **Có** — Chỉ task đã Take mới Give được | **Không** — Bất kỳ task/ISR nào cũng Give được |
| **Hành vi sau khi Take** | **Bắt buộc phải Give lại** | Thường **không Give lại** (tiêu thụ tín hiệu) |
| **Priority Inheritance** | **Có** | **Không** |
| **Gọi từ ngắt (ISR)** | **Không được phép** | **Có thể** (`xSemaphoreGiveFromISR()`) |
| **Hỗ trợ Recursive & Bộ nhớ** | Có (`Recursive Mutex`); nặng hơn một chút | Không; nhẹ hơn |

  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Bảo vệ tài nguyên dùng Mutex · Đồng bộ Task/ISR dùng Binary Semaphore (chi tiết ở phần sau)."`
- **Speaker Notes:** *"1 phút 15 giây. Đây là slide phân định ranh giới rất rõ giữa Mutex và Binary Semaphore (sẽ trình bày kỹ ở phần 2). Mutex luôn phải trả lại và gắn chặt với Task sở hữu, nên không bao giờ được gọi Mutex trong ISR — thay vào đó ISR phải dùng Binary Semaphore hoặc Task Notification."*

---

### Slide 4 (Canva Trang 5 · Badge `04`): Vấn đề Đảo ngược độ ưu tiên (Priority Inversion)
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 5** *(Đoạn giải thích 2 cột hoặc dòng dẫn ở trên + Hình minh họa lớn trung tâm + Thanh Takeaway đáy)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Vấn đề Đảo ngược độ ưu tiên"`, Badge: `"04"`.
  - **Hàng trên (`top: 165 – 365`) — 2 Cột phân biệt mức độ (theo mẫu Trang 4):**
    - **Cột trái (`left: 347, w: 593`):** Tiêu đề `38px bold #4430df`: `"Bounded Priority Inversion"` + text `32px #24253b`: *"Task High chờ trực tiếp Task Low đang giữ khóa. Thời gian trễ bị giới hạn bởi độ dài Critical Section của Task Low."*
    - **Cột phải (`left: 975, w: 593`):** Tiêu đề `38px bold #4430df`: `"Unbounded Priority Inversion"` + text `32px #24253b`: *"Task Medium (không dùng khóa) preempt Task Low khi Task High đang chờ → Task High bị treo vô thời hạn."*
  - **Phần giữa (`top: 385 – 840`, `left: 347, w: 1221`):**
    - Chèn ảnh chụp **`Figure 8.4: A worst case priority inversion scenario`** từ `docs/mutex/Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` — **Trang 7**.
    - *(Tùy chọn cho phần phụ lục/giảng sâu: Có thể thu gọn thành 2 hình song song: `Figure 8.4` bên trái + Timeline 4 tiến trình `a, b, c, d` từ `RT-Scheduling.pdf` Trang 42 bên phải).*
  - **Chú thích dưới hình (`top: 855`, `26px #535572`, căn giữa):** `"Figure 8.4 — Task Medium chiếm CPU của Task Low khiến Task High bị trì hoãn không giới hạn."`
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Task ưu tiên trung bình không liên quan tài nguyên lại có thể chặn đứng Task ưu tiên cao nhất."`
- **Speaker Notes:** *"1 phút 30 giây. Khi chỉ có Task High chờ Task Low thì thời gian chờ còn dự đoán được (Bounded). Nhưng thảm họa thực sự là Unbounded Priority Inversion như Figure 8.4: lúc Task Low đang giữ khóa, một Task Medium bất kỳ chạy ngang qua và preempt Task Low, khiến Task High bị kẹt không biết đến bao giờ."*

---

### Slide 5 (Canva Trang 6 · Badge `05`): Case Study NASA Mars Pathfinder & Giải pháp Priority Inheritance (PIP)
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 6 / Trang 7** *(Cột trái: Case Study thực tế kèm hình ảnh + Cột phải: Giải pháp PIP kèm Figure 8.5)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Mars Pathfinder & Priority Inheritance"`, Badge: `"05"`.
  - **Cột trái (`left: 347, w: 593`) — Case Study NASA Mars Pathfinder (1997):**
    - Tiêu đề phụ (`38px bold #4430df`, `top: 165`): `"Sự cố Mars Pathfinder (1997)"`
    - Ảnh chụp tàu tự hành sao Hỏa từ `docs/mutex/RT-Scheduling.pdf` — **Trang 52** (đặt tại `top: 225, left: 347, w: 593, h: 250`).
    - 3 bước đánh số `1, 2, 3` (`45x45px` nền `#4430df` + chữ `28–30px #24253b` đặt tại `top: 495 – 840`):
      - `1` **Meteorological (Low):** Giữ mutex bảo vệ shared bus.
      - `2` **Bus Mgmt (High):** Cần bus $\rightarrow$ bị **Blocked**.
      - `3` **Comms (Medium):** Preempt Low $\rightarrow$ High trễ deadline $\rightarrow$ **Hardware Reset**.
  - **Cột phải (`left: 975, w: 593`) — Giải pháp Priority Inheritance (PIP):**
    - Tiêu đề phụ (`38px bold #4430df`, `top: 165`): `"Cơ chế Priority Inheritance (PIP)"`
    - Ảnh chụp **`Figure 8.5: Priority inheritance minimizing the effect of priority inversion`** từ `Mastering FreeRTOS` — **Trang 8** (đặt tại `top: 225, left: 975, w: 593, h: 340`).
    - Văn bản giải thích (`30–32px #24253b`, `top: 585 – 860`):
      - **Nâng ưu tiên tạm thời:** Kernel nâng ưu tiên của *Task Low* lên bằng *Task High* đang chờ $\rightarrow$ chặn *Task Medium* chen ngang.
      - **Disinheritance:** Khi *Task Low* gọi `xSemaphoreGive()`, ưu tiên tự trả về mức gốc và *Task High* chạy ngay.
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Priority Inheritance ngăn Task Medium chen ngang, giúp Task Low sớm nhả Mutex cho Task High."`
- **Speaker Notes:** *"1 phút 30 giây. Đây không chỉ là lý thuyết suông: năm 1997 tàu Mars Pathfinder trên sao Hỏa bị reset liên tục vì chính lỗi Unbounded Priority Inversion này giữa 3 tiến trình đo khí tượng, truyền thông và quản lý bus. Giải pháp của Mutex là Priority Inheritance như Figure 8.5: nâng tạm ưu tiên Task Low lên bằng Task High để chạy cho xong và trả khóa ngay."*

---

### Slide 6 (Canva Trang 7 · Badge `06`): Phân tích Định thời, PIP trong FreeRTOS & Mở rộng OCPP/ICPP
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 4 + Trang 10** *(Nửa trên 2 cột: Công thức Blocking/Response Time & 3 lưu ý PIP FreeRTOS; Nửa dưới: Bảng so sánh ngắn PIP vs. OCPP/ICPP)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Phân tích Định thời & Mở rộng OCPP/ICPP"`, Badge: `"06"`.
  - **Cột trái (`left: 347, w: 593, top: 165`) — Phân tích Thời gian phản hồi:**
    - Tiêu đề `36px bold #4430df`: `"Thời gian phản hồi khi có Blocking"`
    - **Khung công thức nền `#f1eeff`** (`top: 225, left: 347, w: 593, h: 175`): Chèn ảnh chụp khung công thức tại `docs/mutex/RT-Scheduling.pdf` — **Trang 44** (hoặc viết rõ $R_i = C_i + B_i + \sum_{j \in hp(i)} \lceil R_i / T_j \rceil C_j$ và $B_i = \sum_{k=1}^{K} \text{usage}(k, i) C(k)$ bằng cỡ `26px bold #182452`).
    - Văn bản (`28–30px #24253b`, `top: 415`): *"PIP không xóa bỏ hoàn toàn Priority Inversion, mà đảm bảo thời gian trễ bị chặn trên (time-bounded) bởi $B_i$."*
  - **Cột phải (`left: 975, w: 593, top: 165`) — Simplified PIP trong FreeRTOS:**
    - Tiêu đề `36px bold #4430df`: `"3 lưu ý PIP rút gọn của FreeRTOS"`
    - Danh sách `1, 2, 3` (`28–30px #24253b`):
      1. Giữ nguyên mức ưu tiên kế thừa cao nhất cho tới khi **nhả hết mọi Mutex** đang nắm.
      2. Không hạ ưu tiên nếu task chờ bị **timeout**.
      3. Block qua **Queue Set** chứa Mutex sẽ **không** kích hoạt PIP.
  - **Nửa dưới (`top: 595 – 875`, `left: 347, w: 1221`) — Giao thức Trần ưu tiên (`RT-Scheduling.pdf`, tr. 46–50):**
    - Bảng `TABLE` 3 cột (`fontSize: 24–26px`):

| Giao thức | Nguyên lý nâng ưu tiên | Ưu điểm nổi bật |
| :--- | :--- | :--- |
| **PIP (FreeRTOS)** | Nâng khi thực sự có task cao hơn bị block | Tiết kiệm RAM/CPU; vẫn có thể bị Deadlock nếu khóa chéo |
| **OCPP** | Nâng khi block; chỉ cấp khóa nếu `prio > ceiling` khóa khác | Block tối đa **1 lần**; **ngăn Deadlock** & block bắc cầu |
| **ICPP** *(POSIX Protect)* | Nâng ngay lúc khóa bằng `static ceiling` của tài nguyên | Dễ cài đặt, ít context switch hơn OCPP; ngăn Deadlock |

  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"PIP giữ thời gian trễ hữu hạn B_i; ICPP/OCPP mở rộng thêm khả năng chống Deadlock bằng trần ưu tiên."`
- **Speaker Notes:** *"1 phút 15 giây. Về mặt toán học lập lịch thời gian thực, PIP không làm mất hoàn toàn việc chờ đợi mà giúp ta tính được cận trên thời gian block $B_i$ trong phương trình $R_i$. Trong FreeRTOS, PIP được rút gọn để tiết kiệm RAM nên có 3 lưu ý khi giữ nhiều mutex. Ở các RTOS lớn hoặc POSIX, ta còn có giao thức trần ưu tiên OCPP và ICPP giúp chặn tối đa 1 lần block và chống cả Deadlock."*

---

### Slide 7 (Canva Trang 8 · Badge `07`): Bế tắc (Deadlock) & Mutex Đệ quy (Recursive Mutex)
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 6 + Trang 10** *(Cột trái: Deadlock + Sơ đồ vòng chờ; Cột phải: Self-Deadlock + Hộp Code Recursive Mutex `#f1eeff` font monospace)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Deadlock & Giải pháp Recursive Mutex"`, Badge: `"07"`.
  - **Cột trái (`left: 347, w: 593, top: 165`) — Deadlock (*Deadly Embrace*):**
    - Tiêu đề `38px bold #4430df`: `"Deadlock giữa nhiều Task"`
    - **Sơ đồ vòng chờ dựng trực tiếp bằng 4 Shape + 4 Line mũi tên trên Canva (`top: 225 – 465`):**
      - 2 khối Task nền `#4430df` chữ `#ffffff` (`Task A`, `Task B`) và 2 khối Mutex nền `#f1eeff` chữ `#182452` (`Mutex 1`, `Mutex 2`).
      - Mũi tên chỉ rõ: `Task A` giữ `Mutex 1` & chờ `Mutex 2`; `Task B` giữ `Mutex 2` & chờ `Mutex 1`.
    - **Cách phòng tránh (`top: 490 – 860`, `30px #24253b`):**
      - **Lock Ordering:** Mọi task lấy nhiều Mutex theo **cùng 1 thứ tự cố định**.
      - **Timeout hữu hạn:** Tránh `portMAX_DELAY` trong code thực tế để phát hiện treo khóa.
      - Kết hợp **Watchdog Timer** hoặc kiến trúc Gatekeeper.
  - **Cột phải (`left: 975, w: 593, top: 165`) — Self-Deadlock & Recursive Mutex:**
    - Tiêu đề `38px bold #4430df`: `"Self-Deadlock & Recursive Mutex"`
    - Giải thích ngắn (`30px #24253b`, `top: 225`): *"Task giữ Mutex chuẩn rồi gọi hàm con lại Take chính Mutex đó $\rightarrow$ tự khóa chính mình. Dùng **Recursive Mutex** với bộ đếm lồng nhau (`count`)."*
    - **Hộp Code (`Code Box` nền `#f1eeff`, `top: 390, left: 975, w: 593, h: 410`)** — dùng font monospace `YACkoCpVbHs,0`, cỡ **`22px`**, màu `#182452` (trích từ `Studocu`, tr. 5 & `Mastering`, tr. 10):
      ```c
      void foo() {
          xSemaphoreTakeRecursive(xMutex, xMaxWait); // count = 2
          /* Truy cap tai nguyen dung chung */
          xSemaphoreGiveRecursive(xMutex);           // count = 1
      }
      void bar() {
          xSemaphoreTakeRecursive(xMutex, xMaxWait); // count = 1
          foo(); // Khong bi self-deadlock
          xSemaphoreGiveRecursive(xMutex);           // count = 0 -> nha khoa
      }
      ```
    - Chú thích dưới hộp code (`top: 815`, `26px #535572`): *"Chỉ nhả Mutex cho task khác khi số lần Give bằng số lần Take (count = 0)."*
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Lấy khóa đúng thứ tự để chống Deadlock · Dùng Recursive Mutex cho hàm gọi lồng nhau."`
- **Speaker Notes:** *"1 phút 15 giây. Dùng Mutex sai cách có thể làm treo hệ thống theo 2 kiểu: Deadlock chéo giữa 2 task lấy ngược thứ tự Mutex 1 và Mutex 2, và Self-Deadlock khi một hàm driver gọi lồng vào hàm khác cùng dùng 1 mutex. Cách xử lý rất rõ: luôn quy ước thứ tự lấy khóa, đặt timeout hữu hạn, và dùng Recursive Mutex khi cần gọi lồng nhau."*

---

### Slide 8 (Canva Trang 9 · Badge `08`): Cấu hình & Hệ thống API Mutex trong FreeRTOS
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 10 + Trang 11** *(Hàng trên giới thiệu Header & Macro cấu hình trong hộp `#f1eeff`; Phần chính là Bảng `TABLE` tra cứu 7 API chuẩn; Thanh Takeaway đáy)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Cấu hình & API Mutex trong FreeRTOS"`, Badge: `"08"`.
  - **Khung cấu hình trên cùng (`top: 155, left: 346, w: 1223, h: 125`, nền `#f1eeff`):**
    - Chữ `24px` (`YACkoCpVbHs,0` cho tên macro/header, `#182452`):
      - **Header & Kiểu:** `#include "FreeRTOS.h"`, `#include "semphr.h"` · Kiểu handle: `SemaphoreHandle_t`
      - **Cấu hình `FreeRTOSConfig.h`:** `configUSE_MUTEXES = 1` · `configUSE_RECURSIVE_MUTEXES = 1` · `INCLUDE_vTaskSuspend = 1` *(cho `portMAX_DELAY`)* · `INCLUDE_xSemaphoreGetMutexHolder = 1`
  - **Bảng `TABLE` tra cứu API (`top: 300, left: 347, w: 1221, h: 585`, cỡ chữ **`24px`** giống Trang 10, Header `#4430df` chữ `#ffffff bold`):**

| Nhóm | Hàm API FreeRTOS | Tham số, Giá trị trả về & Ràng buộc |
| :--- | :--- | :--- |
| **Tạo Mutex** | `xSemaphoreCreateMutex()`<br>`xSemaphoreCreateRecursiveMutex()` | Tạo trên heap ở trạng thái *Available*. Trả về handle hoặc `NULL` nếu thiếu heap (có bản tĩnh `...Static()`). |
| **Lấy khóa** | `xSemaphoreTake(xMutex, xTicksToWait)` | `0`: không chờ; `pdMS_TO_TICKS(ms)`; `portMAX_DELAY`. Trả `pdPASS` / `pdFAIL`. **Cấm** gọi từ ISR hoặc critical section. |
| **Trả khóa** | `xSemaphoreGive(xMutex)` | Trả về `pdPASS` nếu thành công; `pdFAIL` nếu task gọi không phải *Mutex Holder*. |
| **Đệ quy** | `xSemaphoreTakeRecursive(xMutex, wait)`<br>`xSemaphoreGiveRecursive(xMutex)` | Tăng/giảm bộ đếm đệ quy. **Tuyệt đối không** dùng lẫn `xSemaphoreTake`/`Give` thường. |
| **Kiểm tra** | `xSemaphoreGetMutexHolder(xMutex)` | Trả về `TaskHandle_t` của holder (hoặc `NULL`). Chỉ tin cậy khi task tự kiểm tra chính mình. |
| **Xóa** | `vSemaphoreDelete(xMutex)` | Giải phóng bộ nhớ. **Cấm** xóa khi đang có task *Blocked* chờ trên Mutex đó. |

  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Luôn kiểm tra NULL khi tạo Mutex và kiểm tra == pdPASS trước khi truy cập tài nguyên."`
- **Speaker Notes:** *"1 phút. Trên FreeRTOS, cả Semaphore và Mutex đều dùng chung kiểu SemaphoreHandle_t và header semphr.h, nhưng phải bật configUSE_MUTEXES = 1 trong FreeRTOSConfig.h. Lưu ý tránh nhầm lẫn cặp API thường với cặp API Recursive, và không được xóa Mutex khi còn task đang Blocked chờ trên nó."*

---

### Slide 9 (Canva Trang 10 · Badge `09`): Ví dụ Thực tế — Bảo vệ Ngoại vi UART / `stdout` bằng Mutex
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 10** *(Cột trái là Code C mẫu trong Code Box `#f1eeff` + giải thích ngắn; Cột phải xếp dọc 2 hình chụp `Figure 8.2` & `Figure 8.3`)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Ví dụ: Bảo vệ UART / stdout bằng Mutex"`, Badge: `"09"`.
  - **Cột trái (`left: 347, w: 620, top: 165`) — Mã nguồn C (`Example 8.1` — `Mastering FreeRTOS`, tr. 3–5):**
    - Tiêu đề `36px bold #4430df`: `"Code mẫu bảo vệ hàm in"`
    - **Code Box nền `#f1eeff`** (`top: 220, left: 347, w: 620, h: 495`, font `YACkoCpVbHs,0`, **`22px`**, `#182452`):
      ```c
      SemaphoreHandle_t xMutex;

      static void prvNewPrintString( const char *pcStr )
      {
          if( xSemaphoreTake( xMutex, pdMS_TO_TICKS(100) ) == pdPASS )
          {
              printf( "%s", pcStr ); // Hoac HAL_UART_Transmit(...)
              fflush( stdout );
              xSemaphoreGive( xMutex ); // Bat buoc tra Mutex
          }
      }

      int main( void )
      {
          xMutex = xSemaphoreCreateMutex();
          if( xMutex != NULL ) {
              xTaskCreate( prvPrintTask, "Print1", 1000, "Task 1 ***\r\n", 1, NULL );
              xTaskCreate( prvPrintTask, "Print2", 1000, "Task 2 ---\r\n", 2, NULL );
              vTaskStartScheduler();
          }
          for( ;; );
      }
      ```
    - Văn bản giải thích bên dưới Code Box (`top: 735, left: 347, w: 620`, `30px #24253b`): *"Print2 có ưu tiên cao hơn (2 > 1) nhưng vẫn phải chờ Print1 nhả Mutex mới được ghi ra terminal."*
  - **Cột phải (`left: 995, w: 573`) — Kết quả & Timeline thực thi:**
    - **Hình 1 (`top: 170, w: 573, h: 255`):** Chụp **`Figure 8.2: The output produced when Example 8.1 is executed`** (`Mastering FreeRTOS`, **Trang 6**) + chú thích `24px #535572`: *"Figure 8.2: Chuỗi in ra nguyên vẹn, không trộn chữ"*.
    - **Hình 2 (`top: 485, w: 573, h: 335`):** Chụp **`Figure 8.3: A possible sequence of execution for Example 8.1`** (`Mastering FreeRTOS`, **Trang 6**) + chú thích `24px #535572`: *"Figure 8.3: Timeline thực thi Task 1 & Task 2"*.
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Khi dùng timeout hữu hạn, chỉ truy cập ngoại vi khi xSemaphoreTake() trả về pdPASS."`
- **Speaker Notes:** *"1 phút. Đây là Example 8.1 trích từ Mastering the FreeRTOS Kernel: hai task ở hai mức ưu tiên khác nhau cùng gọi prvNewPrintString để xuất chuỗi ra stdout (tương đương UART trên STM32). Như thấy ở Figure 8.2 và timeline Figure 8.3, dù Task 2 ưu tiên cao hơn ngắt ngang khi Task 1 đang in, Task 2 vẫn bị block chờ Task 1 in trọn vẹn rồi mới đến lượt."*

---

### Slide 10 (Canva Trang 11 · Badge `10`): Lập lịch Vòng lặp chặt, Gatekeeper Task & Tổng kết
- **Mẫu bố cục tham chiếu:** **Mẫu Trang 12 / Trang 7** *(Cột trái: Vấn đề Tight Loop + Hình `Figure 8.7` + Code `Listing 8.16`; Cột phải: Kiến trúc Gatekeeper Task + 5 Nguyên tắc vàng; Thanh Takeaway đáy nối sang phần Semaphore)*.
- **Thiết kế & Trang trí trên Canva:**
  - Header (`64px #f2f0ff`): `"Tối ưu Lập lịch, Gatekeeper & Tổng kết"`, Badge: `"10"`.
  - **Cột trái (`left: 347, w: 593, top: 165`) — Tránh Starvation ở Vòng lặp chặt:**
    - Tiêu đề `36px bold #4430df`: `"Vòng lặp chặt cùng độ ưu tiên"`
    - Text tóm tắt (`28px #24253b`, `top: 215`): *"Hai task cùng ưu tiên: `Give` không gây preempt ngay. Nếu giữ Mutex lâu trong vòng lặp, task kia dễ đói CPU."*
    - **Hình chụp `Figure 8.7` (Trang 14) hoặc `Figure 8.6` (Trang 12)** từ `Mastering FreeRTOS` (`top: 325, w: 593, h: 255`).
    - **Code Box nhỏ `#f1eeff` (`top: 600, w: 593, h: 245`)** — font `YACkoCpVbHs,0`, `22px`, `#182452` (`Listing 8.16`, tr. 14–15):
      ```c
      xTimeAtWhichMutexWasTaken = xTaskGetTickCount();
      /* ... Critical Section (ghi LCD/UART) ... */
      xSemaphoreGive( xMutex );
      if( xTaskGetTickCount() != xTimeAtWhichMutexWasTaken ) {
          taskYIELD(); // Nhuong CPU neu da qua it nhat 1 tick
      }
      ```
  - **Cột phải (`left: 975, w: 593, top: 165`) — Gatekeeper Task & 5 Nguyên tắc vàng:**
    - Tiêu đề `36px bold #4430df`: `"Kiến trúc thay thế: Gatekeeper Task"`
    - Sơ đồ nhỏ bằng Shape (`top: 220`): `[Task 1 / Task 2 / ISR]` $\xrightarrow{\text{Queue}}$ `[Gatekeeper Task]` $\rightarrow$ `[UART / LCD]` + text `28px #24253b`: *"Chỉ 1 task sở hữu tài nguyên, nhận dữ liệu qua Queue → triệt tiêu Priority Inversion, Deadlock & hỗ trợ cả ISR."*
    - Tiêu đề `36px bold #4430df` (`top: 470`): `"5 Quy tắc vàng với Mutex"`
    - Danh sách `1..5` (`28px #24253b`, `top: 525`):
      1. Giữ *Critical Section* ngắn nhất có thể; mọi nhánh đều phải `Give`.
      2. Dùng timeout hữu hạn thay cho `portMAX_DELAY`.
      3. Tuyệt đối không dùng Mutex trong ISR.
      4. Quy ước thứ tự khóa cố định (hoặc dùng Recursive Mutex).
      5. Cân nhắc Gatekeeper Task + Queue khi có cả ISR cần ghi log.
  - **Thanh Takeaway đáy (`top: 908`, `#f1eeff`):** `"Mutex bảo vệ quyền độc quyền tài nguyên — Tiếp theo: Semaphore cho bài toán đồng bộ & đếm sự kiện."`
- **Speaker Notes:** *"1 phút 15 giây. Để kết thúc phần Mutex, cần nhớ hai điểm nâng cao: thứ nhất, nếu hai task cùng độ ưu tiên dùng Mutex trong vòng lặp chặt, hãy kiểm tra xTaskGetTickCount để gọi taskYIELD có điều kiện giúp chia đều CPU; thứ hai, nếu muốn triệt tiêu cả Priority Inversion, Deadlock lẫn cho phép ISR ghi log chung, hãy dùng mô hình Gatekeeper Task với Queue. Tiếp theo, bạn [Tên Người 2] sẽ trình bày về Semaphore cho bài toán đồng bộ hóa."*

---

## 4. Checklist Hình ảnh cần Chụp từ Bộ PDF (`docs/mutex/`) & Hướng dẫn Chèn vào Canva

### 4.1. Danh sách 7 ảnh chụp từ PDF (Ưu tiên cắt rõ nét, nền trắng)

| STT | Slide | Hình cần cắt | File PDF nguồn (`docs/mutex/`) | Trang PDF | Kích thước khung đích trên Canva |
| :---: | :---: | :--- | :--- | :---: | :--- |
| 1 | Slide 1 *(tùy chọn)* | Sơ đồ `RTX: Preemptive Scheduling` | `RT-Scheduling.pdf` | **Trang 4** | Nửa trái (`w: 590`) hoặc vẽ 3 khối flow |
| 2 | Slide 2 *(bắt buộc)* | `Figure 8.1: Mutual exclusion implemented using a mutex` | `Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` | **Trang 2** | `w: 690, h: 610` (Cột trái) |
| 3 | Slide 4 *(bắt buộc)* | `Figure 8.4: A worst case priority inversion scenario` | `Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` | **Trang 7** | `w: 1221, h: 455` (Trung tâm) |
| 4 | Slide 5 *(bắt buộc)* | Ảnh tàu tự hành `Mars Pathfinder` | `RT-Scheduling.pdf` | **Trang 52** | `w: 593, h: 250` (Cột trái trên) |
| 5 | Slide 5 *(bắt buộc)* | `Figure 8.5: Priority inheritance minimizing the effect...` | `Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` | **Trang 8** | `w: 593, h: 340` (Cột phải trên) |
| 6 | Slide 9 *(bắt buộc)* | `Figure 8.2` (Output) & `Figure 8.3` (Sequence) | `Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` | **Trang 6** | `w: 573, h: 255` & `w: 573, h: 335` |
| 7 | Slide 10 *(bắt buộc)* | `Figure 8.7` (Tight loop) hoặc `Figure 8.6` | `Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf` | **Trang 14** *(hoặc 12)* | `w: 593, h: 255` (Cột trái giữa) |

### 4.2. Quy trình phối hợp khi chạy Agent nối Canva (`DAHcBsCiaow`)
1. **Nhân bản trang mẫu (Duplicate / Reorder):** Trên dự án Canva `DAHcBsCiaow`, dùng trang mẫu nền `MAHcCOhzk48` (ví dụ cấu trúc Trang 4, 5, 7, 10, 11 hiện tại) để tạo 10 trang mới và dùng lệnh `reorder_page` đặt vào **ngay sau Trang 1 Bìa** (trở thành Trang 2 đến Trang 11).
2. **Áp dụng đúng Token thiết kế:** Giữ nguyên Header `#4430df` (`64px #f2f0ff`), vùng nội dung `left: 346..1568`, font `YAGyDvJ_4Ts,0` (`34px` body, `38px bold #4430df` subheading), hộp code `#f1eeff` dùng `YACkoCpVbHs,0` (`22px #182452`), thanh Takeaway đáy `#f1eeff` (`30px bold #182452`), và đánh số badge `01`..`10` ở góc dưới phải (`top: 1014, left: 1695`).
3. **Cập nhật Speaker Notes & Số trang phần Semaphore:** Ghi đầy đủ phần *Speaker Notes* vào từng trang qua `replace_speaker_notes`, đồng thời cập nhật lại số thứ tự badge của 11 trang Semaphore phía sau nếu nhóm muốn đánh số liên tục `01`–`21` (hoặc giữ đánh số riêng theo từng phần).
