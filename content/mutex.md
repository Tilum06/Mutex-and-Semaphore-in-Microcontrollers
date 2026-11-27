# Mutex trong RTOS — Báo cáo Tổng hợp Lý thuyết & Kịch bản Thuyết trình (Người 1)

> **Môn học:** Vi xử lý – Vi điều khiển (MCPC) — Nền tảng mục tiêu: **STM32 + FreeRTOS**  
> **Mục đích tài liệu:** Nguồn nội dung lý thuyết chuyên sâu, ví dụ mã nguồn C, sơ đồ minh họa và kịch bản nói dùng làm căn cứ để biên tập slide trình chiếu tại `sections/mutex.tex`.

---

## Mạch logic thuyết trình tổng quan

Phần trình bày về **Mutex** được tổ chức theo tiến trình từ bài toán thực tế đến lý thuyết lập lịch thời gian thực và cài đặt trên FreeRTOS:

1. **Bối cảnh đa nhiệm & Bài toán tranh chấp tài nguyên:** Vì sao nhiều task chạy đồng thời trên một CPU vi điều khiển lại gây xung đột dữ liệu (*Race Condition*)?
2. **Khái niệm Mutex & Mô hình Thẻ bài (Token Model):** Cơ chế *Take/Give*, quyền sở hữu (*Ownership*) và tính kỷ luật của lập trình viên.
3. **Phân biệt chuyên sâu Mutex vs. Binary Semaphore:** Ngữ nghĩa sử dụng, cấu trúc sở hữu, kế thừa ưu tiên và lý do cấm dùng Mutex trong ISR.
4. **Các vấn đề Thời gian thực kinh điển & Giải pháp Lý thuyết:** *Priority Inversion* (Bounded & Unbounded), Case study *Mars Pathfinder*, *Priority Inheritance Protocol (PIP)*, phân tích thời gian phản hồi có blocking, *Priority Ceiling Protocols (OCPP & ICPP)*, *Deadlock* và *Recursive Mutex*.
5. **Lập trình Mutex trong FreeRTOS:** Cấu hình `FreeRTOSConfig.h`, bảng tra cứu đầy đủ chữ ký API và mã nguồn C chuẩn.
6. **Tương tác giữa Mutex với Bộ lập lịch & Kiến trúc thay thế:** Hiện tượng đói CPU (*Starvation*) ở vòng lặp chặt cùng độ ưu tiên và mô hình *Gatekeeper Task*.
7. **Checklist thực hành tốt nhất & Tài liệu tham khảo.**

---

## 1. Bối cảnh Đa nhiệm (Multitasking), Chia sẻ Tài nguyên và Bài toán Loại trừ tương hỗ

### 1.1. Đa nhiệm và Lập lịch ưu tiên có trưng dụng (Priority-driven Preemptive Scheduling)

- Trong hệ điều hành thời gian thực (**RTOS** như FreeRTOS hoặc Keil RTX), nhiều tác vụ (*tasks / processes*) hoạt động song song về mặt logic bằng cách chia sẻ thời gian thực thi trên cùng một CPU vi điều khiển. Mỗi task được gán một mức độ ưu tiên (*priority*) `[RT-Scheduling, tr. 2–5]`.
- **Cơ chế lập lịch trưng dụng (*Preemptive Scheduling*):** Khi một task có mức ưu tiên cao hơn chuyển sang trạng thái sẵn sàng (*Ready* — ví dụ do hết thời gian delay hoặc được đánh thức bởi ngắt/mailbox), bộ lập lịch (*scheduler*) sẽ lập tức tạm dừng (*preempt / suspend*) task có mức ưu tiên thấp hơn đang chạy để nhường quyền điều khiển CPU cho task ưu tiên cao hơn `[RT-Scheduling, tr. 4–5]`.

### 1.2. Tài nguyên dùng chung (Shared Resources), Critical Section và Race Condition

- **Tài nguyên dùng chung (*Shared Resources*)** trên hệ thống nhúng vi điều khiển thường bao gồm `[Studocu Overview, tr. 2]`, `[Mastering FreeRTOS, tr. 1, 3, 13]`:
  1. **Biến toàn cục / cấu trúc dữ liệu / bộ đệm dùng chung** trong RAM giữa các task.
  2. **Thiết bị ngoại vi phần cứng (*Peripherals*):** Giao tiếp UART, I2C, SPI, màn hình hiển thị (LCD / Frame Buffer), hoặc chuẩn xuất `stdout`.
  3. **Các hàm xử lý hoặc hàm thư viện không khả nhập lại (*non-reentrant functions*):** Ví dụ các hàm sử dụng biến tĩnh/toàn cục nội bộ như `printf()` hoặc `rand()`.
- **Đoạn găng (*Critical Section*):** Là đoạn mã lệnh mà tại đó task thực hiện truy cập trực tiếp vào tài nguyên dùng chung.
- **Điều kiện tranh chấp (*Race Condition*) và Hỏng dữ liệu (*Data Corruption*):** Nếu một task ưu tiên thấp đang thực thi dở dang bên trong *Critical Section* (ví dụ đang gửi từng byte của chuỗi log qua UART hoặc đang cập nhật dữ liệu nhiều bước vào Frame Buffer) mà bị một task ưu tiên cao hơn *preempt* để truy cập vào chính ngoại vi hoặc vùng nhớ đó, dữ liệu đầu ra sẽ bị ghi đè, trộn lẫn (*interleaved / corrupted strings*) hoặc làm sai lệch trạng thái phần cứng `[Mastering FreeRTOS, tr. 4–6]`, `[Studocu Overview, tr. 4]`.

### 1.3. Kịch bản nói gợi ý (Speaker Notes)

> *"Khi lập trình vi điều khiển kiểu truyền thống không có hệ điều hành (bare-metal / super-loop), các hàm chạy tuần tự nên ít khi xảy ra xung đột đồng thời giữa các tác vụ. Tuy nhiên, khi chuyển sang dùng RTOS như FreeRTOS trên STM32, ta có nhiều task chạy đa nhiệm với cơ chế preemptive scheduling. Giả sử Task 1 đang truyền một chuỗi dữ liệu ra UART thì hết thời gian hoặc bị Task 2 có ưu tiên cao hơn ngắt ngang để cũng in chuỗi ra chính cổng UART đó. Kết quả là chuỗi ký tự trên terminal bị trộn lẫn vào nhau. Đoạn code truy cập vào UART chính là một Critical Section, và để ngăn tình trạng tranh chấp này, ta cần cơ chế loại trừ tương hỗ — đó chính là Mutex."*

---

## 2. Khái niệm Mutex và Cơ chế hoạt động (Mutual Exclusion & Token Model)

### 2.1. Định nghĩa Mutex

- **Mutex** là từ viết tắt của **MUTual EXclusion** (Loại trừ tương hỗ / Loại trừ lẫn nhau) — kỹ thuật đồng bộ đảm bảo rằng **tại một thời điểm chỉ có duy nhất một task** được quyền truy cập vào một tài nguyên dùng chung `[Mastering FreeRTOS, tr. 1]`, `[Studocu Overview, tr. 2]`.
- Trong **FreeRTOS**, Mutex là một dạng đặc biệt của *Binary Semaphore* được thiết kế chuyên biệt để kiểm soát quyền truy cập tài nguyên chia sẻ giữa hai hoặc nhiều task `[Mastering FreeRTOS, tr. 1]`.
- Trong **Keil RTX / CMSIS-RTOS**, Mutex được gọi là *Mutual Exclusive Lock object* (quản lý qua `os_mut_init`, `os_mut_wait`, `os_mut_release`), cho phép task khóa tài nguyên chung; kernel sẽ block mọi task khác yêu cầu khóa cho đến khi task giữ khóa mở khóa `[RT-Scheduling, tr. 45]`.

### 2.2. Mô hình Thẻ bài (Token Analogy) — Cơ chế Take/Give

Theo `[Mastering FreeRTOS, tr. 1–2, Figure 8.1]`, Mutex có thể hình dung như một **thẻ bài (token)** duy nhất gắn liền với tài nguyên dùng chung:

1. **Lấy thẻ bài (*Take / Lock*):** Trước khi truy cập tài nguyên, task bắt buộc phải gọi API lấy Mutex (`xSemaphoreTake()`). Nếu thẻ bài đang rảnh, task lấy thành công và trở thành **chủ sở hữu thẻ bài (*Token Holder / Mutex Holder*)**.
2. **Chờ đợi (*Blocked*):** Nếu thẻ bài đang nằm trong tay một task khác, task đến sau sẽ được kernel chuyển sang trạng thái **Blocked** để chờ cho đến khi thẻ bài được trả lại (hoặc hết thời gian chờ `xTicksToWait`).
3. **Trả thẻ bài (*Give / Unlock*):** Ngay sau khi sử dụng xong tài nguyên, *Mutex Holder* **bắt buộc phải trả lại thẻ bài** (`xSemaphoreGive()`). Chỉ khi thẻ bài được trả về, một task khác đang chờ mới có thể lấy thẻ bài và tiếp tục truy cập tài nguyên an toàn.

> **Lưu ý quan trọng về tính kỷ luật (*Application Writer's Discipline*):**  
> Mutex không tạo ra hàng rào phần cứng khóa vùng nhớ hay thanh ghi ngoại vi. Về mặt kỹ thuật, không có gì ngăn cản một task truy cập thẳng vào tài nguyên mà không cần hỏi Mutex. Cơ chế hoạt động hoàn toàn dựa trên **kỷ luật thiết kế của lập trình viên**: mọi task truy cập tài nguyên chia sẻ đều phải tuân thủ quy tắc lấy Mutex trước và trả Mutex sau `[Mastering FreeRTOS, tr. 2]`.

### 2.3. Hai đặc tính cốt lõi làm nên bản chất của Mutex

1. **Khái niệm Chủ sở hữu (*Ownership*):** Chỉ có task nào đã gọi `xSemaphoreTake()` thành công mới là chủ sở hữu hợp lệ và mới có quyền gọi `xSemaphoreGive()` để giải phóng Mutex đó. Nếu một task khác cố tình gọi `xSemaphoreGive()`, thao tác sẽ thất bại và trả về `pdFAIL` `[Studocu Overview, tr. 2]`, `[FreeRTOS Ref Manual, tr. 191–192]`.
2. **Cơ chế Kế thừa mức ưu tiên (*Priority Inheritance*):** Khi một task ưu tiên cao bị block khi chờ Mutex đang bị task ưu tiên thấp nắm giữ, kernel sẽ tạm thời nâng độ ưu tiên của task giữ Mutex lên bằng với task đang chờ để tránh sự cố đảo ngược ưu tiên kéo dài `[Mastering FreeRTOS, tr. 7]`, `[Studocu Overview, tr. 3]`.

### 2.4. Hình minh họa mong muốn (Cho giai đoạn vẽ sơ đồ TikZ trên slide)

- **Loại hình:** Sơ đồ chuỗi / Timeline (*Sequence / Timeline Diagram*) dựa theo `[Mastering FreeRTOS, tr. 2, Figure 8.1 & tr. 6, Figure 8.3]`.
- **Thành phần:** `Task 1` (ưu tiên thấp), `Task 2` (ưu tiên cao), đối tượng `Mutex (Token)` và `Shared Resource (UART / stdout)`.
- **Trình tự thể hiện:**
  1. Ban đầu `Mutex` ở trạng thái *Available*.
  2. `Task 1` gọi `xSemaphoreTake(xMutex)` thành công $\rightarrow$ trở thành *Mutex Holder*, đi vào *Critical Section* truy cập `Shared Resource`.
  3. Giữa chừng, `Task 2` (ưu tiên cao hơn) chuyển sang *Ready* và *preempt* `Task 1`.
  4. `Task 2` gọi `xSemaphoreTake(xMutex, timeout)` nhưng `Mutex` đang bị `Task 1` giữ $\rightarrow$ `Task 2` chuyển sang trạng thái *Blocked*.
  5. `Task 1` được phục hồi thực thi, hoàn tất *Critical Section* và gọi `xSemaphoreGive(xMutex)`.
  6. Ngay khi `Mutex` được trả, `Task 2` lập tức được đánh thức, nhận `Mutex` và preempt `Task 1` để truy cập `Shared Resource`, sau đó trả `Mutex` khi hoàn tất.
- **Yêu cầu hiển thị:** Trục thời gian rõ ràng, phân biệt trạng thái *Running*, *Preempted*, *Blocked* và thời điểm chuyển giao thẻ bài (*Token*).

---

## 3. Phân biệt chuyên sâu Mutex và Binary Semaphore

### 3.1. Khác biệt về bản chất ngữ nghĩa (Mutual Exclusion vs. Synchronization)

Dù Mutex và Binary Semaphore đều sử dụng chung kiểu dữ liệu `SemaphoreHandle_t` và có nhiều nét tương đồng về mặt cài đặt trong FreeRTOS, mục đích và vòng đời sử dụng của chúng hoàn toàn trái ngược nhau `[Mastering FreeRTOS, tr. 1]`, `[FreeRTOS Ref Manual, tr. 179, 185–186]`:

- **Mutex dùng cho Loại trừ tương hỗ (*Mutual Exclusion*):**  
  - Một semaphore dùng để bảo vệ tài nguyên dùng chung **luôn luôn phải được trả lại (*must always be returned*)** sau khi task sử dụng xong tài nguyên.
  - Khi mới tạo bằng `xSemaphoreCreateMutex()`, Mutex mặc định ở trạng thái **Available** (sẵn sàng) để cuộc gọi `xSemaphoreTake()` đầu tiên thành công ngay `[FreeRTOS Ref Manual, tr. 186]`.
- **Binary Semaphore dùng cho Đồng bộ hóa (*Synchronization*):**  
  - Thường dùng để báo hiệu sự kiện giữa *Task – Task* hoặc *ISR – Task* (một bên *Give* để phát tín hiệu, bên kia *Take* để chờ sự kiện xảy ra).
  - Một semaphore dùng để đồng bộ thường **bị tiêu thụ luôn và không cần trả lại (*normally discarded and not returned*)** sau khi bên nhận đã *Take* thành công `[Mastering FreeRTOS, tr. 1]`, `[FreeRTOS Ref Manual, tr. 179, 185]`.

### 3.2. Bảng so sánh toàn diện Mutex vs. Binary Semaphore

| Tiêu chí so sánh | Mutex | Binary Semaphore | Nguồn trích dẫn |
| :--- | :--- | :--- | :--- |
| **Mục đích chính** | Bảo vệ tài nguyên dùng chung (*Mutual Exclusion*) | Đồng bộ hóa sự kiện giữa các Task hoặc ISR $\rightarrow$ Task (*Synchronization*) | `[Mastering FreeRTOS, tr. 1]`, `[Studocu Overview, tr. 4]` |
| **Khái niệm chủ sở hữu (*Ownership*)** | **Có:** Chỉ task nào đã *Take* thành công mới có quyền *Give* lại | **Không:** Bất kỳ task hoặc ISR nào cũng có thể gọi *Give* | `[Studocu Overview, tr. 2, 4]`, `[FreeRTOS Ref Manual, tr. 191]` |
| **Hành vi sau khi Take** | **Bắt buộc phải Give lại** sau khi rời khỏi *Critical Section* | Thường **không Give lại** (tiêu thụ tín hiệu sự kiện) | `[Mastering FreeRTOS, tr. 1]`, `[FreeRTOS Ref Manual, tr. 185–186]` |
| **Kế thừa ưu tiên (*Priority Inheritance*)** | **Có** (chống *Unbounded Priority Inversion*) | **Không** | `[Mastering FreeRTOS, tr. 7]`, `[FreeRTOS Ref Manual, tr. 185]` |
| **Gọi từ ngắt (ISR)** | **Không được phép** | **Có thể** (qua `xSemaphoreGiveFromISR()` / `xSemaphoreTakeFromISR()`) | `[Mastering FreeRTOS, tr. 8]`, `[Studocu Overview, tr. 4]` |
| **Hỗ trợ đệ quy (*Recursive*)** | **Có** (phiên bản `Recursive Mutex`) | **Không** | `[Studocu Overview, tr. 4]`, `[FreeRTOS Ref Manual, tr. 187]` |
| **Chi phí bộ nhớ & CPU** | Nặng hơn một chút (do lưu trữ holder và xử lý nâng/hạ ưu tiên) | Nhẹ hơn | `[Studocu Overview, tr. 4]`, `[Mastering FreeRTOS, tr. 8]` |

*(Ghi chú thêm từ `[FreeRTOS Ref Manual, tr. 186]`: Trong bản hướng dẫn V8.2.1, cả mutex tạo bằng `xSemaphoreCreateMutex()` lẫn semaphore tạo bằng macro cũ `vSemaphoreCreateBinary()` đều khởi tạo ở trạng thái cho phép cuộc gọi `xSemaphoreTake()` đầu tiên thành công; riêng `xSemaphoreCreateBinary()` trong các bản mới tạo ở trạng thái empty cần Give trước khi Take — người thuyết trình cần thống nhất rõ với phần Semaphore của Người 2.)*

### 3.3. Tại sao tuyệt đối không dùng Mutex trong ISR (Interrupt Service Routine)?

Không bao giờ được gọi các API của Mutex bên trong một trình phục vụ ngắt (ISR) vì 2 lý do kỹ thuật cốt lõi `[Mastering FreeRTOS, tr. 8]`, `[Studocu Overview, tr. 4]`:

1. **Không có ngữ cảnh Task cho cơ chế Sở hữu và Kế thừa ưu tiên:** Mutex gắn với khái niệm chủ sở hữu (*Mutex Holder*) và cơ chế *Priority Inheritance* vốn trực tiếp thay đổi độ ưu tiên của một task. ISR là ngắt phần cứng, không phải một RTOS Task nên không có *Task Handle* / khối điều khiển tác vụ (*TCB*) để ghi nhận chủ sở hữu hoặc thực hiện nâng/hạ độ ưu tiên.
2. **Không được phép Block trong ISR:** Thao tác *Take* Mutex là thao tác chờ chiếm quyền tài nguyên (có thể đưa người gọi vào trạng thái *Blocked*), trong khi ISR không bao giờ được phép rơi vào trạng thái *Blocked*. Nếu cần báo hiệu từ ISR về Task, hãy dùng **Binary Semaphore** (`xSemaphoreGiveFromISR()`) hoặc **Direct To Task Notification** (`vTaskNotifyGiveFromISR()`) `[Studocu Overview, tr. 4]`.

---

## 4. Các vấn đề Thời gian thực kinh điển khi dùng Mutex và Giải pháp Lý thuyết

### 4.1. Đảo ngược độ ưu tiên (Priority Inversion)

#### 4.1.1. Định nghĩa và Phân loại

- **Khái niệm:** *Priority Inversion* xảy ra khi một task có độ ưu tiên cao bị buộc phải chờ (*blocked*) một task có độ ưu tiên thấp hơn hoàn tất đoạn mã sử dụng tài nguyên chung và trả lại Mutex, làm mô hình lập lịch theo độ ưu tiên bị đảo lộn tạm thời `[Mastering FreeRTOS, tr. 6–7]`, `[RT-Scheduling, tr. 40]`.
- **Phân loại theo `[RT-Scheduling, tr. 40]` và `[Mastering FreeRTOS, tr. 7]`:**
  1. **Bounded Priority Inversion (Đảo ngược ưu tiên có giới hạn):** Chỉ có *Task High* chờ *Task Low* đang giữ Mutex. Thời gian *Task High* bị trì hoãn bị chặn trên bởi độ dài *Critical Section* của *Task Low*.
  2. **Unbounded Priority Inversion (Đảo ngược ưu tiên không giới hạn — Kịch bản tồi tệ nhất / Figure 8.4):** Xảy ra khi có thêm sự xuất hiện của một **Task Medium** (ưu tiên trung bình, hoàn toàn không dùng Mutex). Khi *Task Low* đang giữ Mutex và *Task High* đang bị block để chờ Mutex đó, *Task Medium* chuyển sang trạng thái *Ready*. Vì `Priority(Medium) > Priority(Low)`, *Task Medium* chiếm quyền CPU (*preempt* *Task Low*). Hệ quả là *Task Low* không thể chạy để trả lại Mutex, làm cho *Task High* bị trì hoãn gián tiếp bởi *Task Medium* trong một khoảng thời gian **không xác định** (có thể kéo dài vô hạn nếu liên tục có các task trung bình chạy).

#### 4.1.2. Ví dụ học thuật 4 tiến trình và 2 tài nguyên từ `[RT-Scheduling, tr. 41–42]`

Xét hệ thống gồm 4 tiến trình định kỳ $a, b, c, d$ (độ ưu tiên $1$ thấp nhất, $4$ cao nhất) và 2 tài nguyên chia sẻ $Q, V$ (ký hiệu `E`: thực thi bình thường, `Q`: thực thi khi khóa $Q$, `V`: thực thi khi khóa $V$, mỗi ký tự tương ứng $1$ đơn vị thời gian):

| Tiến trình | Độ ưu tiên ($P$) | Chuỗi thực thi (*Execution Sequence*) | Thời điểm phát hành (*Release Time*) |
| :---: | :---: | :--- | :---: |
| **$a$** | 1 (Thấp nhất) | `E Q Q Q Q E` | $t = 0$ |
| **$b$** | 2 | `E E` | $t = 2$ |
| **$c$** | 3 | `E V V E` | $t = 2$ |
| **$d$** | 4 (Cao nhất) | `E E Q V E` | $t = 4$ |

- **Diễn biến khi không có cơ chế chống đảo ngược ưu tiên (`[RT-Scheduling, tr. 42]`):**
  - $t = 0 \rightarrow 2$: $a$ chạy `E` rồi khóa tài nguyên $Q$ (`Q`).
  - $t = 2$: $b$ và $c$ cùng được phát hành; $c$ (prio 3) có ưu tiên cao hơn $b$ (prio 2) và $a$ (prio 1) nên $c$ *preempt* $a$, chạy `E` và khóa tài nguyên $V$ (`V`).
  - $t = 4$: $d$ (prio 4, cao nhất) được phát hành, *preempt* $c$ và chạy hai đơn vị đầu `E E`.
  - $t = 6$: $d$ yêu cầu khóa tài nguyên $Q$ nhưng $Q$ đang bị $a$ giữ $\rightarrow$ $d$ bị **Blocked**.
  - Thay vì $a$ được chạy để nhanh chóng giải phóng $Q$, CPU lại chuyển cho $c$ (prio 3) thực thi nốt `V E` đến khi xong, sau đó chuyển cho $b$ (prio 2) thực thi hết `E E`! Mãi đến khi cả $c$ và $b$ hoàn tất, $a$ mới được quay lại thực thi 3 đơn vị `Q Q Q` để giải phóng $Q$ cho $d$. Kết quả là $d$ bị trễ nặng nề vì phải chờ gián tiếp cả hai tiến trình ưu tiên thấp hơn là $c$ và $b$.

#### 4.1.3. Case Study thực tế: Sự cố tàu tự hành NASA Mars Pathfinder (1997) `[RT-Scheduling, tr. 51–52]`

Đây là ví dụ lịch sử kinh điển minh họa hậu quả của *Unbounded Priority Inversion* trong hệ thống nhúng thực tế:

- **Ba tiến trình liên quan trên hệ điều hành thời gian thực của tàu:**
  1. **Low-priority Meteorological Process** (tiến trình đo đạc khí tượng ưu tiên thấp): Chiếm giữ mutex bảo vệ *shared information bus* (bus thông tin dùng chung).
  2. **High-priority Bus Management Process** (tiến trình quản lý bus ưu tiên cao): Thức dậy để làm việc, cần truy cập bus nhưng bị **Blocked** vì bus đang bị tiến trình khí tượng giữ.
  3. **Medium-priority, Long-running Communications Process** (tiến trình truyền thông ưu tiên trung bình, thời gian chạy dài): Thức dậy và *preempt* tiến trình khí tượng.
- **Hậu quả:** Tiến trình truyền thông chạy kéo dài ngăn tiến trình khí tượng hoàn thành công việc để nhả bus; tiến trình quản lý bus ưu tiên cao bị treo quá hạn định thời (*missed deadline*). Hệ thống phát hiện trễ hạn và kích hoạt **hardware reset** khởi động lại toàn bộ máy tính điều khiển của tàu trên sao Hỏa.

---

### 4.2. Kế thừa độ ưu tiên (Priority Inheritance Protocol — PIP)

#### 4.2.1. Nguyên lý hoạt động `[Mastering FreeRTOS, tr. 7–8]`, `[RT-Scheduling, tr. 43, 45]`

- **Cơ chế:** Khi một task ưu tiên cao (ví dụ *Task High*) bị block khi cố lấy một Mutex đang bị giữ bởi task ưu tiên thấp (*Task Low*), hệ điều hành sẽ **tạm thời nâng độ ưu tiên của *Task Low* lên bằng với độ ưu tiên của task cao nhất đang chờ Mutex đó** (*Task Low "kế thừa" độ ưu tiên của Task High*).
- **Tác dụng:** Nhờ được nâng mức ưu tiên ngang *Task High*, *Task Low* sẽ không thể bị các *Task Medium* chen ngang (*preempt*). Nó có thể hoàn tất *Critical Section* và gọi `xSemaphoreGive()` trả Mutex trong thời gian ngắn nhất.
- **Hoàn trả ưu tiên (*Disinheritance*):** Ngay tại thời điểm *Task Low* trả lại Mutex, độ ưu tiên của nó tự động được khôi phục về mức ban đầu (*reset to its original value*), và *Task High* lập tức *preempt* để nhận Mutex và chạy tiếp `[FreeRTOS Ref Manual, tr. 186]`, `[Mastering FreeRTOS, tr. 7]`.
- **Áp dụng lại vào ví dụ 4 tiến trình $a, b, c, d$ (`[RT-Scheduling, tr. 43]`):**
  - Tại $t = 6$, khi $d$ (prio 4) bị block do yêu cầu $Q$ đang bị $a$ giữ, $a$ lập tức **kế thừa mức ưu tiên 4** của $d$. Do $4 > 3 > 2$, cả $c$ và $b$ không thể preempt $a$.
  - $a$ chạy tiếp $Q$ từ $t = 6 \rightarrow 9$ và mở khóa $Q$, trả lại ưu tiên 1; $d$ lập tức chạy `Q`.
  - Khi $d$ cần $V$ (đang bị $c$ giữ), $c$ lại kế thừa mức ưu tiên 4 của $d$ để chạy nốt phần khóa $V$ rồi mở khóa, giúp $d$ hoàn thành đúng hạn (*Deadline Met*) trước khi đến lượt $b$ chạy.

#### 4.2.2. Phân tích Thời gian phản hồi khi có Blocking (Response-Time Analysis with Blocking) `[RT-Scheduling, tr. 44]`

- Trong hệ thống lập lịch ưu tiên cố định (*Fixed-Priority Scheduling*), khi một tiến trình $i$ có thể bị block bởi các tiến trình ưu tiên thấp hơn dùng chung tài nguyên, thời gian phản hồi xấu nhất (*Worst-Case Response Time*) $R_i$ phải cộng thêm thành phần thời gian bị block tối đa $B_i$:

$$R_i = C_i + B_i + I_i = C_i + B_i + \sum_{j \in hp(i)} \left\lceil \frac{R_i}{T_j} \right\rceil C_j$$

- Trong đó:
  - $C_i$: Thời gian tính toán xấu nhất (*WCET*) của tiến trình $i$.
  - $hp(i)$: Tập các tiến trình có độ ưu tiên cao hơn tiến trình $i$, với chu kỳ $T_j$ và thời gian tính toán $C_j$.
  - Nếu tiến trình $i$ có $m$ đoạn găng (*critical sections*) có thể dẫn đến blocking, thì số lần tối đa nó có thể bị block là $m$.
  - Với $K$ đoạn găng trong hệ thống, cận trên thời gian bị block $B_i$ là:

$$B_i = \sum_{k=1}^{K} \text{usage}(k, i)\, C(k)$$

  - Giá trị $R_i$ được giải bằng quan hệ truy hồi tìm điểm bất động:

$$w_i^{n+1} = C_i + B_i + \sum_{j \in hp(i)} \left\lceil \frac{w_i^n}{T_j} \right\rceil C_j$$

> **Nhận định quan trọng từ `[Mastering FreeRTOS, tr. 7]`:**  
> *Priority Inheritance* **không "sửa" triệt để** được *Priority Inversion* (task ưu tiên cao vẫn phải đợi task ưu tiên thấp chạy xong *Critical Section*), mà chỉ **giảm thiểu tác động** bằng cách đảm bảo thời gian đảo ngược ưu tiên luôn bị chặn trên theo thời gian (*time-bounded* bởi $B_i$). Tuy nhiên, nó làm phức tạp việc phân tích định thời hệ thống, vì vậy người thiết kế vẫn không nên ỷ lại vào nó mà cần thiết kế sao cho *Critical Section* càng ngắn càng tốt.

#### 4.2.3. Cơ chế Kế thừa ưu tiên rút gọn (Simplified Priority Inheritance) trong FreeRTOS

Để tiết kiệm dung lượng RAM và chu kỳ CPU trên vi điều khiển, FreeRTOS cài đặt cơ chế *Priority Inheritance* tối giản (giả định thông thường mỗi task chỉ giữ một mutex tại một thời điểm) với **3 hành vi đặc thù** cần ghi nhớ khi một task giữ nhiều mutex cùng lúc `[Mastering FreeRTOS, tr. 8]`, `[FreeRTOS Ref Manual, tr. 186]`:

1. Một task có thể được nâng mức ưu tiên kế thừa lên cao hơn nữa nếu nó tiếp tục lấy thêm một mutex khác khi chưa giải phóng các mutex đang nắm giữ.
2. Task sẽ **duy trì ở mức ưu tiên kế thừa cao nhất** cho đến khi nó **giải phóng toàn bộ tất cả các mutex** mà nó đang giữ, bất kể thứ tự giải phóng các mutex đó ra sao.
3. Nếu task đang giữ nhiều mutex, nó vẫn giữ nguyên mức ưu tiên kế thừa cao nhất ngay cả khi một task ưu tiên cao đang chờ một trong các mutex đó bị hết thời gian chờ (*timeout*) và rời khỏi trạng thái Blocked.

- **Lưu ý với Queue Sets `[FreeRTOS Ref Manual, tr. 165]`:** Nếu một task bị block trên một *Queue Set* có chứa Mutex, hành động này sẽ **không** kích hoạt cơ chế *Priority Inheritance* cho task đang giữ Mutex đó.

---

### 4.3. Giao thức Trần độ ưu tiên (Priority Ceiling Protocols — OCPP & ICPP) `[RT-Scheduling, tr. 46–50]`

Bên cạnh *Priority Inheritance* cơ bản, lý thuyết hệ thống thời gian thực còn định nghĩa **Giao thức Trần độ ưu tiên (*Priority Ceiling Protocols*)**, trong đó mỗi tài nguyên được gán trước một giá trị **Static Ceiling** bằng mức ưu tiên cao nhất trong tất cả các tiến trình có sử dụng tài nguyên đó:

1. **OCPP (*Original Ceiling Priority Protocol*) `[RT-Scheduling, tr. 46–47]`:**
   - Mỗi tiến trình có một độ ưu tiên tĩnh mặc định và một độ ưu tiên động bằng $\max(\text{ưu tiên tĩnh}, \text{ưu tiên kế thừa từ các tiến trình cao hơn đang bị nó block})$.
   - Quy tắc cấp khóa: Một tiến trình chỉ được phép khóa một tài nguyên nếu độ ưu tiên động của nó **cao hơn hoàn toàn** trần ưu tiên (*ceiling*) của mọi tài nguyên đang bị các tiến trình khác khóa (ngoại trừ các tài nguyên do chính nó đã khóa).
2. **ICPP (*Immediate Ceiling Priority Protocol* — còn gọi là *Priority Protect Protocol* trong POSIX) `[RT-Scheduling, tr. 48–50]`:**
   - Ngay khi một tiến trình khóa một tài nguyên, độ ưu tiên động của nó lập tức được nâng lên bằng $\max(\text{ưu tiên tĩnh}, \text{trần ưu tiên của các tài nguyên nó đang khóa})$.
   - Hệ quả: Một tiến trình chỉ có thể bị block ngay tại thời điểm bắt đầu thực thi (*prior to first execution*); một khi đã bắt đầu chạy thì chắc chắn mọi tài nguyên nó cần đều đang tự do.

- **So sánh OCPP, ICPP và PIP cơ bản `[RT-Scheduling, tr. 50]`:**
  - **Ưu điểm của OCPP & ICPP:**
    - Đảm bảo tiến trình ưu tiên cao bị block **tối đa 1 lần** duy nhất trong suốt thời gian thực thi bởi các tiến trình ưu tiên thấp hơn.
    - **Ngăn chặn hoàn toàn Deadlock** (*Deadlocks are prevented*) và **ngăn chặn block bắc cầu** (*Transitive blocking is prevented*).
  - **Khác biệt giữa OCPP và ICPP:** Cả hai có hành vi trường hợp xấu nhất (*worst-case scheduling*) giống hệt nhau; tuy nhiên **ICPP** dễ cài đặt hơn (không phải theo dõi đồ thị quan hệ blocking) và ít chuyển ngữ cảnh (*context switches*) hơn vì việc block xảy ra trước khi bắt đầu chạy, dù tốn nhiều lần đổi ưu tiên hơn vì mọi thao tác khóa đều đổi ưu tiên (trong khi OCPP chỉ nâng ưu tiên khi thực sự xảy ra blocking).

---

### 4.4. Bế tắc (Deadlock / Deadly Embrace) và Tự khóa chính mình (Self-Deadlock)

#### 4.4.1. Deadlock giữa hai hay nhiều Task (Deadly Embrace) `[Mastering FreeRTOS, tr. 8–9]`, `[Studocu Overview, tr. 5]`

*Deadlock* (còn gọi là *Deadly Embrace*) xảy ra khi hai hoặc nhiều task bị treo vĩnh viễn vì mỗi task đang giữ một tài nguyên và đồng thời chờ tài nguyên mà task kia đang nắm giữ.

- **Kịch bản minh họa với `Task A`, `Task B` và hai mutex `Mutex X`, `Mutex Y`:**
  1. `Task A` chạy và lấy thành công `Mutex X`.
  2. `Task A` bị *preempt* bởi `Task B`.
  3. `Task B` lấy thành công `Mutex Y`, sau đó cố gắng lấy `Mutex X` — nhưng `Mutex X` đang bị `Task A` giữ nên `Task B` chuyển sang trạng thái *Blocked* để chờ `Mutex X`.
  4. `Task A` được chạy tiếp và cố gắng lấy `Mutex Y` — nhưng `Mutex Y` đang bị `Task B` giữ nên `Task A` cũng chuyển sang trạng thái *Blocked* để chờ `Mutex Y`.
  - **Kết quả:** `Task A` chờ `Task B`, `Task B` chờ `Task A` $\rightarrow$ cả hai đứng im mãi mãi.

```c
// Minh họa đoạn mã gây Deadlock [Studocu Overview, tr. 5]
// Task A:
xSemaphoreTake(Mutex1, portMAX_DELAY);
xSemaphoreTake(Mutex2, portMAX_DELAY); // Bị kẹt nếu Mutex2 đang bị Task B giữ

// Task B:
xSemaphoreTake(Mutex2, portMAX_DELAY);
xSemaphoreTake(Mutex1, portMAX_DELAY); // Bị kẹt nếu Mutex1 đang bị Task A giữ
```

- **Các giải pháp phòng tránh và phát hiện Deadlock `[Mastering FreeRTOS, tr. 9]`, `[Studocu Overview, tr. 5]`:**
  1. **Quy định thứ tự lấy Mutex nhất quán (*Lock Ordering*):** Mọi task khi cần nhiều Mutex phải lấy theo cùng một thứ tự cố định (ví dụ tất cả đều phải lấy `Mutex1` trước rồi mới lấy `Mutex2`).
  2. **Không chờ vô hạn (`portMAX_DELAY`) trong code sản phẩm thực tế (*Production Code*):** Dùng giá trị timeout lớn hơn một chút so với thời gian chờ tối đa dự kiến. Nếu `xSemaphoreTake()` trả về `pdFAIL` do hết timeout, đó là dấu hiệu phát hiện lỗi thiết kế / deadlock để hệ thống xử lý phục hồi.
  3. **Thiết kế tránh khóa lồng nhau & dùng Watchdog:** Kết hợp mô hình *Gatekeeper Task* hoặc giao thức trần ưu tiên (ICPP/OCPP), đồng thời dùng *Watchdog Timer* để phát hiện treo hệ thống.

#### 4.4.2. Self-Deadlock và Giải pháp Mutex Đệ quy (Recursive Mutex)

- **Kịch bản Self-Deadlock (Task tự khóa chính mình) `[Mastering FreeRTOS, tr. 9]`, `[Studocu Overview, tr. 5]`:**
  1. Một task lấy thành công một Mutex chuẩn (`xSemaphoreTake`).
  2. Trong khi đang giữ Mutex, task gọi một hàm con hoặc hàm thư viện (*library function*).
  3. Bên trong hàm con đó lại tiếp tục gọi `xSemaphoreTake()` trên chính Mutex nói trên.
  - Vì Mutex chuẩn không cho phép lấy lại khi đang bị giữ (kể cả bởi chính chủ sở hữu), task sẽ tự đưa mình vào trạng thái *Blocked* để chờ... chính mình trả Mutex $\rightarrow$ **Self-Deadlock**.
- **Cơ chế của Recursive Mutex `[Mastering FreeRTOS, tr. 9–11]`, `[FreeRTOS Ref Manual, tr. 187–188, 196–198, 204–206]`:**
  - *Recursive Mutex* cho phép **cùng một task đang là chủ sở hữu** có thể gọi `xSemaphoreTakeRecursive()` nhiều lần liên tiếp nhờ một **bộ đếm đệ quy nội bộ (*Recursive Call Count*)**.
  - Lần gọi *Take* đầu tiên đặt bộ đếm bằng $1$ và gán quyền sở hữu. Các lần gọi lồng nhau sau đó từ chính task đó đều thành công ngay và tăng bộ đếm lên ($2, 3, \dots$).
  - Khi trả khóa bằng `xSemaphoreGiveRecursive()`, mỗi lần gọi chỉ giảm bộ đếm đi $1$. Mutex **chỉ thực sự được giải phóng cho các task khác** khi số lần gọi `xSemaphoreGiveRecursive()` khớp chính xác với số lần gọi `xSemaphoreTakeRecursive()` trước đó (bộ đếm về $0$).
  - *Recursive Mutex* vẫn chỉ cho phép 1 task sở hữu tại một thời điểm và **vẫn hỗ trợ đầy đủ Priority Inheritance** `[FreeRTOS Ref Manual, tr. 188]`.

---

### 4.5. Hình minh họa mong muốn cho Mục 4

1. **Hình 4.1 — So sánh Timeline Unbounded Priority Inversion vs. Priority Inheritance:**
   - **Loại hình:** 2 biểu đồ Timeline nằm ngang đặt song song hoặc trên/dưới (dựa theo `Figure 8.4` & `Figure 8.5` trong `[Mastering FreeRTOS, tr. 7–8]`, hoặc `tr. 42–43` trong `[RT-Scheduling]`).
   - **Thành phần:** 3 thanh ngang tương ứng `Task Low (Prio 1)`, `Task Med (Prio 2)`, `Task High (Prio 3)`.
   - **Biểu đồ trên (Không có PIP / Dùng Binary Semaphore):** `Task Low` giữ khóa $\rightarrow$ `Task High` xin khóa bị *Blocked* $\rightarrow$ `Task Med` xuất hiện *preempt* `Task Low` kéo dài $\rightarrow$ `Task High` phải chờ cả `Task Med` chạy xong.
   - **Biểu đồ dưới (Có PIP / Dùng Mutex):** Ngay khi `Task High` bị *Blocked* chờ Mutex của `Task Low`, `Task Low` được tô màu/gắn nhãn kế thừa `Prio 3` $\rightarrow$ `Task Med` không thể *preempt* `Task Low` $\rightarrow$ `Task Low` nhanh chóng *Give* Mutex $\rightarrow$ hạ về `Prio 1` $\rightarrow$ `Task High` lập tức chạy ngay.

2. **Hình 4.2 — Sơ đồ Deadlock (Deadly Embrace):**
   - **Loại hình:** Sơ đồ khối quan hệ sở hữu & chờ đợi (*Resource Allocation Graph*).
   - **Thành phần:** `Task A`, `Task B`, `Mutex X`, `Mutex Y`.
   - **Mối quan hệ:** Mũi tên liền nét "Đang giữ (*Holds*)" từ `Mutex X` $\rightarrow$ `Task A` và từ `Mutex Y` $\rightarrow$ `Task B`; mũi tên nét đứt "Đang chờ (*Waits for*)" từ `Task A` $\rightarrow$ `Mutex Y` và từ `Task B` $\rightarrow$ `Mutex X`, tạo thành một chu trình khép kín.

---

## 5. Lập trình Mutex trong FreeRTOS (Cấu hình, Hệ thống API và Ví dụ chuẩn)

### 5.1. Header, Kiểu dữ liệu và Cấu hình `FreeRTOSConfig.h`

- **Header cần nạp:** `#include "FreeRTOS.h"` và `#include "semphr.h"` `[FreeRTOS Ref Manual, tr. 185]`.
- **Kiểu biến quản lý (Handle):** `SemaphoreHandle_t` — dùng chung cho cả Binary Semaphore, Counting Semaphore, Mutex và Recursive Mutex `[Mastering FreeRTOS, tr. 3]`.
- **Các hằng số cấu hình trong `FreeRTOSConfig.h`:**
  - `configUSE_MUTEXES` = `1`: Bắt buộc để bật tính năng Mutex chuẩn và các API `xSemaphoreCreateMutex()` `[Mastering FreeRTOS, tr. 1]`, `[FreeRTOS Ref Manual, tr. 190]`.
  - `configUSE_RECURSIVE_MUTEXES` = `1`: Bật khi sử dụng Recursive Mutex.
  - `INCLUDE_vTaskSuspend` = `1`: Cần thiết nếu muốn sử dụng hằng số `portMAX_DELAY` để chờ vô thời hạn trong `xSemaphoreTake()` hoặc `xSemaphoreTakeRecursive()` `[FreeRTOS Ref Manual, tr. 199, 204]`.
  - `INCLUDE_xSemaphoreGetMutexHolder` = `1` (cùng với `configUSE_MUTEXES` = `1`): Cần thiết để sử dụng hàm `xSemaphoreGetMutexHolder()` `[FreeRTOS Ref Manual, tr. 190]`.

### 5.2. Bảng tra cứu đầy đủ chữ ký API Mutex trong FreeRTOS `[FreeRTOS Ref Manual, tr. 185–206]`

| Nhóm | Chữ ký hàm (API Prototype) | Mô tả, Giá trị trả về & Ràng buộc sử dụng |
| :--- | :--- | :--- |
| **Khởi tạo Mutex chuẩn** | `SemaphoreHandle_t xSemaphoreCreateMutex( void );`<br>*(Bản tĩnh: `xSemaphoreCreateMutexStatic(...)`)* | Cấp phát bộ nhớ trên FreeRTOS heap để tạo Mutex ở trạng thái **Available**. Trả về `NULL` nếu không đủ heap; trả về handle khác `NULL` nếu thành công `[Ref Manual, tr. 185–186]`, `[Mastering, tr. 3]`. |
| **Khởi tạo Recursive Mutex** | `SemaphoreHandle_t xSemaphoreCreateRecursiveMutex( void );` | Tạo Recursive Mutex trên heap. Trả về `NULL` nếu thiếu heap, ngược lại trả về handle hợp lệ `[Ref Manual, tr. 187]`. |
| **Lấy Mutex chuẩn** | `BaseType_t xSemaphoreTake( SemaphoreHandle_t xSemaphore, TickType_t xTicksToWait );` | Lấy Mutex. `xTicksToWait = 0`: trả về ngay nếu bận; `pdMS_TO_TICKS(ms)`: đổi ms sang tick; `portMAX_DELAY`: chờ vô hạn (nếu `INCLUDE_vTaskSuspend == 1`). Trả về `pdPASS` (`pdTRUE`) nếu lấy thành công, `pdFAIL` (`pdFALSE`) nếu hết thời gian chờ. **Không** gọi trước khi scheduler chạy, trong critical section, khi scheduler đang suspend hoặc từ ISR `[Ref Manual, tr. 199–200]`. |
| **Trả Mutex chuẩn** | `BaseType_t xSemaphoreGive( SemaphoreHandle_t xSemaphore );` | Trả lại Mutex đã lấy. Trả về `pdPASS` nếu thành công; trả về `pdFAIL` nếu task gọi không phải là *Mutex Holder* `[Ref Manual, tr. 191]`. |
| **Lấy / Trả Recursive Mutex** | `BaseType_t xSemaphoreTakeRecursive( SemaphoreHandle_t xMutex, TickType_t xTicksToWait );`<br>`BaseType_t xSemaphoreGiveRecursive( SemaphoreHandle_t xMutex );` | Dùng riêng cho Recursive Mutex (tăng/giảm bộ đếm đệ quy). Trả về `pdPASS` hoặc `pdFAIL`. **Tuyệt đối không** dùng lẫn `xSemaphoreTake()` / `xSemaphoreGive()` trên Recursive Mutex. Chỉ gọi từ executing task (không gọi từ ISR, critical section, khi suspend scheduler hay trước khi scheduler chạy) `[Ref Manual, tr. 196–197, 204–205]`. |
| **Truy vấn chủ sở hữu** | `TaskHandle_t xSemaphoreGetMutexHolder( SemaphoreHandle_t xMutex );` | Trả về `TaskHandle_t` của task đang giữ Mutex, hoặc `NULL` nếu không phải mutex / đang rảnh. **Lưu ý:** Chỉ đáng tin cậy khi task tự kiểm tra xem chính mình có phải là holder hay không (nếu kiểm tra task khác, holder có thể thay đổi ngay sau khi hàm trả về) `[Ref Manual, tr. 190]`. |
| **Xóa Mutex** | `void vSemaphoreDelete( SemaphoreHandle_t xSemaphore );` | Giải phóng tài nguyên của Mutex/Semaphore. **Cảnh báo:** Tuyệt đối không xóa nếu đang có bất kỳ task nào ở trạng thái *Blocked* chờ trên Mutex đó `[Ref Manual, tr. 189]`. |

### 5.3. Các đoạn mã C chuẩn (Verified Code Examples)

#### Ví dụ 1: Bảo vệ ngoại vi xuất chuỗi / UART từ nhiều Task (`Example 8.1` — `[Mastering FreeRTOS, tr. 3–5]`)

Đoạn mã minh họa hai task có mức ưu tiên khác nhau (`1` và `2`) cùng gọi hàm `prvNewPrintString()` để xuất chuỗi ra `stdout` (hoặc UART trong hệ thống STM32) mà không làm trộn lẫn ký tự nhờ Mutex `xMutex`:

```c
/* Listing 8.11: Hàm in chuỗi được bảo vệ bởi Mutex [Mastering FreeRTOS, tr. 3-4] */
static void prvNewPrintString( const char *pcString )
{
    /* Chờ vô hạn cho tới khi lấy được Mutex (trong code thực tế nên dùng timeout hữu hạn) */
    xSemaphoreTake( xMutex, portMAX_DELAY );
    {
        /* Đoạn găng (Critical Section): chỉ 1 task được truy cập stdout tại 1 thời điểm */
        printf( "%s", pcString );
        fflush( stdout );
    }
    /* Bắt buộc phải trả lại Mutex sau khi dùng xong tài nguyên */
    xSemaphoreGive( xMutex );
}

/* Listing 8.12: Task gọi hàm in với độ trễ ngẫu nhiên [Mastering FreeRTOS, tr. 4] */
static void prvPrintTask( void *pvParameters )
{
    char *pcStringToPrint;
    const TickType_t xMaxBlockTimeTicks = 0x20;

    pcStringToPrint = ( char * ) pvParameters;

    for( ;; )
    {
        prvNewPrintString( pcStringToPrint );
        vTaskDelay( ( rand() % xMaxBlockTimeTicks ) );
    }
}

/* Listing 8.13: Khởi tạo Mutex và các Task trong main() [Mastering FreeRTOS, tr. 5] */
int main( void )
{
    /* Tạo Mutex trước khi khởi chạy scheduler */
    xMutex = xSemaphoreCreateMutex();

    if( xMutex != NULL )
    {
        xTaskCreate( prvPrintTask, "Print1", 1000,
                     "Task 1 ***************************************\r\n",
                     1, NULL );

        xTaskCreate( prvPrintTask, "Print2", 1000,
                     "Task 2 ---------------------------------------\r\n",
                     2, NULL );

        vTaskStartScheduler();
    }

    for( ;; );
}
```

*(Tương tự trong bối cảnh ghi log qua UART trên vi điều khiển `[Studocu Overview, tr. 4]`: nhiều instance của `vLogTask` dùng `if (xSemaphoreTake(xMutex, portMAX_DELAY) == pdTRUE)` để bảo vệ hàm ghi UART/printf rồi gọi `xSemaphoreGive(xMutex)` trước khi `vTaskDelay(pdMS_TO_TICKS(500))`.)*

#### Ví dụ 2: Sử dụng Recursive Mutex cho các lời gọi hàm lồng nhau (`Listing 8.14` — `[Mastering FreeRTOS, tr. 10–11]`)

```c
/* Listing 8.14: Tạo và sử dụng Recursive Mutex [Mastering FreeRTOS, tr. 10-11] */
SemaphoreHandle_t xRecursiveMutex;

void vTaskFunction( void *pvParameters )
{
    const TickType_t xMaxBlock20ms = pdMS_TO_TICKS( 20 );

    xRecursiveMutex = xSemaphoreCreateRecursiveMutex();
    configASSERT( xRecursiveMutex );

    for( ;; )
    {
        /* Lần Take thứ 1: recursive call count = 1 */
        if( xSemaphoreTakeRecursive( xRecursiveMutex, xMaxBlock20ms ) == pdPASS )
        {
            /* Đang giữ mutex, tiếp tục gọi hàm con hoặc take lồng nhau:
               recursive call count tăng lên 2 (không bị self-deadlock) */
            xSemaphoreTakeRecursive( xRecursiveMutex, xMaxBlock20ms );

            /* ... Truy cập tài nguyên dùng chung ... */

            /* Lần Give thứ 1: count giảm từ 2 về 1 (mutex VẪN đang bị giữ) */
            xSemaphoreGiveRecursive( xRecursiveMutex );

            /* Lần Give thứ 2: count giảm từ 1 về 0 -> mutex được giải phóng hoàn toàn */
            xSemaphoreGiveRecursive( xRecursiveMutex );
        }
    }
}
```

---

## 6. Tương tác giữa Mutex với Bộ lập lịch và Kiến trúc Thay thế (Gatekeeper Task)

### 6.1. Hiện tượng đói CPU (Starvation) khi các Task cùng độ ưu tiên dùng Mutex trong vòng lặp chặt

- **Hiểu lầm thường gặp `[Mastering FreeRTOS, tr. 11–12, Figure 8.6]`:**
  - Nếu hai task **khác độ ưu tiên** dùng chung Mutex, ngay khi task thấp gọi `xSemaphoreGive()`, task cao sẽ lập tức *preempt* task thấp để chạy.
  - Tuy nhiên, nếu `Task 1` và `Task 2` có **cùng độ ưu tiên**, và `Task 1` đang *Blocked* chờ Mutex của `Task 2`, thì khi `Task 2` gọi `xSemaphoreGive()`, **`Task 1` không *preempt* `Task 2` ngay lập tức**. `Task 1` chỉ chuyển từ *Blocked* sang *Ready*, còn `Task 2` tiếp tục giữ CPU cho đến ngắt **Tick** tiếp theo (giả sử `configUSE_TIME_SLICING = 1` trong `FreeRTOSConfig.h`).
- **Hệ quả trong vòng lặp chặt (*Tight Loop* — `Listing 8.15` & `Figure 8.7`) `[Mastering FreeRTOS, tr. 12–14]`:**
  - Xét một task lặp liên tục: tạo chuỗi nhanh trong buffer cục bộ (`vGenerateTextInALocalBuffer()`), lấy Mutex, ghi ra màn hình rất chậm (`vCopyTextToFrameBuffer()`), rồi trả Mutex. Do thao tác ghi màn hình chậm, task nắm giữ Mutex trong **phần lớn thời gian chạy**.
  - Khi ngắt Tick xảy ra để chia lát cắt thời gian (*time slice*) cho `Task 1`, gần như chắc chắn `Task 2` đang giữ Mutex. `Task 1` vừa chạy gọi `xSemaphoreTake()` sẽ lập tức bị *Blocked* trở lại và nhường CPU về cho `Task 2`!
  - Kết quả: `Task 1` bị đói tài nguyên, không lấy được Mutex trừ khi thời điểm chuyển lát cắt thời gian tình cờ rơi đúng vào khe hở cực ngắn lúc `Task 2` vừa nhả Mutex.
- **Giải pháp tối ưu với `xTaskGetTickCount()` và `taskYIELD()` (`Listing 8.16`) `[Mastering FreeRTOS, tr. 14–15]`:**
  - Nếu gọi `taskYIELD()` sau *mỗi* lần `xSemaphoreGive()`, CPU sẽ bị lãng phí do chuyển ngữ cảnh (*context switch*) quá nhanh khi phần giữ Mutex ngắn.
  - Cách giải quyết chuẩn: Ghi lại tick lúc vừa lấy được Mutex; chỉ gọi `taskYIELD()` sau khi trả Mutex nếu giá trị tick đã thay đổi trong lúc giữ Mutex:

```c
/* Listing 8.16: Cân bằng thời gian xử lý cho các task cùng ưu tiên dùng Mutex trong vòng lặp [Mastering, tr. 14-15] */
void vFunction( void *pvParameter )
{
    extern SemaphoreHandle_t xMutex;
    char cTextBuffer[ 128 ];
    TickType_t xTimeAtWhichMutexWasTaken;

    for( ;; )
    {
        /* Thao tác nhanh */
        vGenerateTextInALocalBuffer( cTextBuffer );

        xSemaphoreTake( xMutex, portMAX_DELAY );

        /* Ghi lại thời điểm lấy được Mutex */
        xTimeAtWhichMutexWasTaken = xTaskGetTickCount();

        /* Thao tác chậm: giữ Mutex qua phần lớn thời gian */
        vCopyTextToFrameBuffer( cTextBuffer );

        xSemaphoreGive( xMutex );

        /* Chỉ nhường CPU nếu đã xảy ra ít nhất 1 tick trong thời gian giữ Mutex */
        if( xTaskGetTickCount() != xTimeAtWhichMutexWasTaken )
        {
            taskYIELD();
        }
    }
}
```

- **Hình minh họa mong muốn (cho Figure 8.6 & 8.7):**
  - Timeline gồm `Task 1 (Prio 1)` và `Task 2 (Prio 1)` với các vạch đứng biểu diễn ngắt Tick (*Tick Interrupts*). Thể hiện cảnh `Task 2` gọi `xSemaphoreGive()` nhưng vẫn tiếp tục chạy cho tới vạch Tick tiếp theo, và cảnh `Task 1` vừa được chuyển vào chạy ở đầu Time Slice thì gọi `xSemaphoreTake()` rồi bị *Blocked* ngay vì `Task 2` chưa trả khóa.

### 6.2. Kiến trúc Gatekeeper Task — Giải pháp thay thế Mutex triệt tiêu Priority Inversion và Deadlock

- **Khái niệm `[Mastering FreeRTOS, tr. 15, Mục 8.4]`:** *Gatekeeper Task* là một task chuyên biệt nắm **quyền sở hữu duy nhất (*sole ownership*)** đối với một tài nguyên dùng chung (như `stdout`, UART, màn hình LCD).
- **Cơ chế hoạt động:**
  - Không bất kỳ task nào khác được phép truy cập trực tiếp vào tài nguyên; mọi task cần sử dụng tài nguyên chỉ được gửi thông điệp/dữ liệu gián tiếp qua một **FreeRTOS Queue** tới Gatekeeper Task.
  - Gatekeeper Task dành phần lớn thời gian ở trạng thái *Blocked* chờ dữ liệu trên Queue. Khi có thông điệp đến, nó lần lượt lấy ra và ghi tuần tự (*serialize*) ra tài nguyên mà không cần dùng bất kỳ Mutex nào.
- **Ưu điểm vượt trội:**
  1. Loại bỏ hoàn toàn nguy cơ **Priority Inversion** và **Deadlock**.
  2. Không cần bảo vệ đa luồng bên trong logic truy cập tài nguyên vì chỉ có 1 task duy nhất chạm vào phần cứng.
  3. **Hỗ trợ cả ISR:** Ngắt (ISR) cũng có thể gửi dữ liệu (ví dụ log lỗi) về Gatekeeper Task thông qua `xQueueSendFromISR()`, khắc phục hạn chế "cấm dùng Mutex trong ISR".

---

## 7. Checklist Nguyên tắc Thiết kế & Tài liệu Tham khảo

### 7.1. Bảng tóm tắt Best Practices khi dùng Mutex trên STM32 + FreeRTOS

- **Dùng Mutex khi:** Bảo vệ tài nguyên chia sẻ giữa các Task (UART, I2C, SPI, LCD, biến toàn cục phức tạp) và cần cơ chế *Priority Inheritance*.
- **KHÔNG dùng Mutex khi:**
  - Đồng bộ sự kiện Task–Task hoặc ISR–Task $\rightarrow$ dùng **Binary Semaphore** hoặc **Task Notification**.
  - Gọi từ bên trong **ISR**, **Critical Section**, khi scheduler bị **suspend**, hoặc **trước** `vTaskStartScheduler()`.
  - Tài nguyên có thể quy về một **Gatekeeper Task + Queue** duy nhất.
- **Quy tắc an toàn bắt buộc:**
  1. Luôn giữ *Critical Section* bên trong cặp `Take` / `Give` **ngắn nhất có thể**.
  2. Luôn đảm bảo mọi nhánh rẽ (`return`, `break`, xử lý lỗi) đều gọi `xSemaphoreGive()` tương ứng để tránh quên trả khóa.
  3. Tránh dùng `portMAX_DELAY` trong code sản phẩm thực tế; dùng timeout hữu hạn và kiểm tra giá trị trả về `pdPASS` trước khi chạm vào tài nguyên.
  4. Nếu dùng nhiều Mutex, bắt buộc mọi task phải lấy theo **cùng một thứ tự cố định** để tránh *Deadlock*.
  5. Dùng **Recursive Mutex** nếu các hàm lồng nhau buộc phải *Take* lại cùng một Mutex trong cùng một task.

### 7.2. Nguồn tài liệu tham khảo (trong `docs/mutex/`)

1. **`[Mastering FreeRTOS]`:** Richard Barry, *Mastering the FreeRTOS™ Real Time Kernel*, v1.1.0 — Chương 8: *Resource Management* (Mục 8.3 *Mutexes (and Binary Semaphores)* & Mục 8.4 *Gatekeeper Tasks*, 15 trang trích đoạn) — [Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf](../docs/mutex/Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0-trang.pdf).
2. **`[FreeRTOS Ref Manual]`:** Real Time Engineers Ltd., *The FreeRTOS™ Reference Manual: API Functions and Configuration Options*, V8.2.1 — Chương 4: *Semaphore API* (tr. 177–206) & *Queue Sets* (tr. 165) — [FreeRTOS_Reference_Manual_V8.2.1.pdf](../docs/mutex/FreeRTOS_Reference_Manual_V8.2.1.pdf).
3. **`[RT-Scheduling]`:** G. Khan, *Embedded Computer Systems – EE8205: Real-time Scheduling* (tr. 1–9 & tr. 40–54: *Priority Inversion, Priority Inheritance, Response-Time Analysis, OCPP/ICPP, Mars Pathfinder*) — [RT-Scheduling.pdf](../docs/mutex/RT-Scheduling.pdf).
4. **`[Studocu Overview]`:** `@delinux`, *Hiểu rõ về Mutex trong FreeRTOS* — Lập trình Hệ thống nhúng, Trường ĐH Bách Khoa – ĐHQG TP.HCM (tr. 1–5) — [[studocu.com] - Hiểu rõ về Mutex trong FreeRTOS.pdf](../docs/mutex/%5Bstudocu.com%5D%20-%20Hi%E1%BB%83u%20r%C3%B5%20v%E1%BB%81%20Mutex%20trong%20FreeRTOS.pdf).
