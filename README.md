# Mutex & Semaphore in Microcontrollers

Bài thuyết trình môn **Vi xử lý – Vi điều khiển**, dự kiến demo trên **STM32 + FreeRTOS**.
Nhóm làm theo workflow **Content-first, AI-generated Slides**: viết nội dung bằng Markdown,
nhờ Codex chuyển thành slide LaTeX, rồi xem PDF và góp ý. Thành viên không cần trực tiếp viết LaTeX.
Template HCMUT, theme, logo, font, màu và cấu hình build hiện tại được giữ nguyên.

## Phân công

| Thành viên | Phần | Viết nội dung tại | AI cập nhật slide tại |
| --- | --- | --- | --- |
| Người 1 | Mutex | `content/mutex.md` | `sections/mutex.tex` |
| Người 2 | Semaphore | `content/semaphore.md` | `sections/semaphore.tex` |
| Người 3 | Demo & Conclusion | `content/demo.md` | `sections/demo.tex` |

## Cấu trúc project

```text
Seminar/
├── content/
│   ├── mutex.md
│   ├── semaphore.md
│   └── demo.md
├── sections/
│   ├── opening.tex
│   ├── mutex.tex
│   ├── semaphore.tex
│   └── demo.tex
├── images/
│   ├── mutex/
│   ├── semaphore/
│   ├── demo/
│   ├── Background.pdf
│   └── FrontBackground.pdf
├── .vscode/
│   └── settings.json
├── .gitignore
├── main.tex
├── AGENTS.md
└── README.md
```

| Đường dẫn | Vai trò |
| --- | --- |
| `content/` | Nội dung/kịch bản Markdown do thành viên viết. |
| `sections/` | Slide LaTeX do Codex tạo; `opening.tex` chứa bìa chung. |
| `images/` | Hai ảnh nền HCMUT và tài nguyên bổ sung của các phần. |
| `main.tex` | Cấu hình template và ghép các phần thành bài trình chiếu. |
| `AGENTS.md` | Hướng dẫn Codex tạo và kiểm tra slide. |
| `.vscode/settings.json` | Cấu hình build dành cho LaTeX Workshop. |
| `.gitignore` | Loại PDF đầu ra, file build phụ và báo cáo cục bộ khỏi Git. |

Các file `.tex` hiện tại vẫn giữ nguyên làm skeleton. Ba file Markdown mới chỉ có gợi ý,
chưa có nội dung để tạo slide mới. Không có script chuyển đổi hay bước đồng bộ tự động.

## Cách viết nội dung Markdown

Mở file trong `content/` được phân công và viết như ghi chép hoặc kịch bản nói.
Có thể dùng tiêu đề `##`, đoạn văn, danh sách `-`, link, ảnh hoặc khối code.
Các mục gợi ý trong file có thể đổi, thêm hoặc bỏ tùy ý.
**Không cần chia theo slide, định số slide hay chọn bố cục trước.**

Nên ghi rõ ý muốn người nghe hiểu, ví dụ muốn dùng và những lưu ý cần trình bày.
Kịch bản nói có thể dài; AI sẽ chọn ý chính để hiển thị trên slide.
Nếu muốn giữ nguyên một ý hoặc có yêu cầu về hình/bảng, hãy ghi chú trực tiếp trong Markdown.

- Đính kèm nguồn tài liệu, tên API và code đã kiểm tra khi có.
- Với demo, ghi thiết bị, cách chạy và dữ liệu thực tế; phân biệt rõ kết quả mong đợi
  với kết quả đã quan sát. Chỗ chưa làm hoặc chưa xác minh ghi `TODO`.
- Lưu tài nguyên trong `images/mutex/`, `images/semaphore/` hoặc `images/demo/`
  theo phần được phân công, dùng tên không dấu có tiền tố phần mình,
  ví dụ `mutex_flow.png`, `semaphore_timeline.pdf`, `demo_uart_log.png`.
  Ghi đường dẫn tương đối từ file Markdown, ví dụ `../images/demo/demo_uart_log.png`,
  để Codex tìm đúng file. Không ghi đè `Background.pdf` và `FrontBackground.pdf`.

## Quản lý hình ảnh và sơ đồ minh họa

### Hình ảnh có sẵn

Mỗi thành viên lưu hình ảnh vào thư mục của phần mình:

| Thư mục | Thành viên |
| --- | --- |
| `images/mutex/` | Người 1 |
| `images/semaphore/` | Người 2 |
| `images/demo/` | Người 3 |

Mỗi thư mục có file `.gitkeep` để Git lưu được thư mục khi chưa có hình ảnh.

Tham chiếu ảnh bằng đường dẫn tương đối **từ file Markdown**. Ví dụ trong
`content/mutex.md`:

```markdown
## Race Condition

Hai task cùng truy cập một biến dùng chung.

![Race Condition](../images/mutex/race_condition.png)
```

- Thành viên tự thêm hình vào thư mục tương ứng trong `images/` và commit/push
  cùng nội dung Markdown. Ghi nguồn hình khi sử dụng.
- Codex phải dùng đúng hình được tham chiếu; được căn chỉnh, thay đổi kích thước
  và bố cục trên slide, nhưng không tự ý chỉnh sửa hoặc thay thế nội dung hình gốc.
- Ưu tiên PNG, JPG hoặc PDF để tương thích pdfLaTeX.
- Không dùng URL trực tiếp làm đường dẫn hình khi biên dịch slide.

### Sơ đồ cần Codex vẽ

Nếu chưa có hình, mô tả chi tiết sơ đồ mong muốn ngay trong Markdown. Codex sẽ
tự vẽ bằng TikZ hoặc phương pháp phù hợp với template. Ví dụ:

```markdown
## Mutex Working Mechanism

Giải thích cách Mutex bảo vệ Critical Section.

### Hình minh họa mong muốn

- Loại hình: Timeline.
- Thành phần: Task A, Task B và Mutex.
- Ban đầu Mutex đang available.
- Task A lấy Mutex và vào Critical Section.
- Task B yêu cầu Mutex nhưng phải chờ.
- Task A giải phóng Mutex.
- Task B lấy Mutex và tiếp tục thực thi.

Yêu cầu:
- Timeline nằm ngang, thời gian từ trái sang phải.
- Thể hiện rõ thời điểm Take/Give.
- Phân biệt trạng thái đang thực thi và đang chờ.
```

- Mô tả các thành phần, mối quan hệ và trình tự hoạt động; có thể thêm yêu cầu
  về bố cục, màu sắc hoặc nhãn.
- Codex phải bảo đảm sơ đồ chính xác về mặt kỹ thuật. Nếu thiếu thông tin quan trọng,
  ghi `TODO` hoặc nêu rõ điểm cần làm rõ, không tự bịa chi tiết.
- Không bắt buộc có hình minh họa trên mọi slide.

### Nguyên tắc chung

- `content/*.md` chủ yếu chứa nội dung và kịch bản thuyết trình, không phải bản thiết kế slide.
- Hình có sẵn được tham chiếu bằng Markdown; sơ đồ chưa có được mô tả bằng ngôn ngữ
  tự nhiên để Codex tự vẽ.
- Codex tự quyết định cách bố trí hình phù hợp với nội dung slide, giữ nguyên theme
  và phong cách thiết kế HCMUT.
- Không tự tạo hình ảnh kết quả demo hoặc số liệu thực nghiệm chưa được cung cấp.
- Khi cập nhật slide, giữ lại những hình ảnh đã được thành viên xác nhận.

## Nhờ Codex tạo hoặc cập nhật slide

1. Viết và lưu Markdown của phần mình.
2. Yêu cầu Codex đọc nội dung và cập nhật file `.tex` tương ứng, ví dụ:

   > Đọc AGENTS.md và content/mutex.md, tạo/cập nhật sections/mutex.tex theo nội dung đó.
   > Tự chọn số slide và bố cục phù hợp, giữ template HCMUT. Chỉ sửa phần Mutex.
   > Không bịa dữ liệu còn thiếu. Compile và kiểm tra hiển thị PDF sau khi tạo.

   Với phần Semaphore hoặc Demo, thay hai đường dẫn tương ứng trong yêu cầu.
3. Xem `main.pdf`, kiểm tra ý chính, tính chính xác và cách trình bày.
4. Sửa/bổ sung Markdown rồi nhờ Codex cập nhật lại. Góp ý bố cục trực tiếp trong yêu cầu
   nếu cần; thay đổi nội dung lâu dài nên được ghi lại trong Markdown.

AI được thêm, xóa, gộp, tách và sắp xếp slide trong phần được giao.
Markdown là nguồn nội dung; `.tex` là đầu ra. Nếu sửa nội dung trực tiếp trong `.tex`,
hãy cập nhật lại Markdown để lần tạo sau không mất ý đó.
Các file chung như `main.tex`, `sections/opening.tex` và `.vscode/` chỉ sửa khi nhóm thống nhất.

## Compile và xem PDF

Dùng MiKTeX hoặc TeX Live có `latexmk`, pdfLaTeX và các package của template.
Trên Windows, `latexmk` cần Perl; các lệnh phải có trong `PATH`.

Trong VS Code, mở cả thư mục project với extension **LaTeX Workshop**.
Cấu hình hiện tại tự build khi lưu `.tex`; **Ctrl+Alt+B** để build, **Ctrl+Alt+V** để xem PDF.
Lưu Markdown không tự tạo hoặc cập nhật slide — cần yêu cầu Codex thực hiện.

Hoặc chạy từ thư mục project:

```powershell
latexmk -pdf -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex
```

Đầu ra là `main.pdf`. Luôn build `main.tex`, không build riêng từng file trong `sections/`.

## Phối hợp qua Git

- Mỗi người dùng nhánh riêng, ví dụ `content/mutex`, `content/semaphore`, `content/demo`;
  cập nhật nhánh từ nhánh chính trước khi làm.
- Chỉ chỉnh Markdown phần mình và yêu cầu AI cập nhật đúng phần tương ứng.
  Commit Markdown, LaTeX đầu ra và tài nguyên liên quan cùng nhau sau khi xem PDF.
- Thống nhất một người phụ trách file chung; review và build trước khi merge.
- Giữ `.gitignore` hiện có để bỏ qua PDF đầu ra và file build phụ; vẫn theo dõi ảnh nền.
