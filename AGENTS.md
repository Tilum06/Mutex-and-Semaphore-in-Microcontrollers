# Hướng dẫn AI làm việc với project

## Workflow và phạm vi

Project dùng workflow **Content-first, AI-generated Slides**: thành viên viết
nội dung/kịch bản trong Markdown; AI trực tiếp biên tập thành LaTeX Beamer.
Không tạo script, pipeline hay bộ chuyển Markdown sang LaTeX.

| Phần | Nội dung đầu vào | Slide đầu ra |
| --- | --- | --- |
| Mutex — Người 1 | `content/mutex.md` | `sections/mutex.tex` |
| Semaphore — Người 2 | `content/semaphore.md` | `sections/semaphore.tex` |
| Demo — Người 3 | `content/demo.md` | `sections/demo.tex` |

- Trước khi tạo/cập nhật slide, đọc toàn bộ Markdown tương ứng và file `.tex`
  đầu ra hiện tại. Markdown là nguồn nội dung; `.tex` là đầu ra do AI tạo.
- Chỉ sửa file `.tex` của phần được yêu cầu và tài nguyên liên quan đến phần đó.
  Không sửa Markdown gốc trừ khi người dùng yêu cầu chỉnh nội dung.
- Không sửa nội dung của thành viên khác hoặc file chung: `main.tex`,
  `sections/opening.tex`, `.vscode/`, `.gitignore`, hai ảnh nền HCMUT.
  Chỉ thay đổi file chung khi người dùng yêu cầu rõ ràng trong tác vụ đó.
- Markdown hiện chỉ là khung gợi ý. Nếu chưa có nội dung thực tế, giữ skeleton,
  ghi rõ phần thiếu trong phản hồi hoặc comment `% TODO:`; không tự viết lý thuyết.
- Khi cập nhật, giữ các thay đổi hiện có của người dùng ngoài phạm vi được yêu cầu.

## Biên tập và bố cục

- Giữ nguyên template HCMUT, theme Madrid, tỉ lệ 16:9, font, màu, logo, ảnh nền,
  header/footer và cấu hình build hiện tại. Không thiết kế lại template.
- Tự chọn bố cục theo nội dung. Có thể thêm, xóa, gộp, tách và sắp xếp lại frame
  trong phần được giao; không ép số slide, số bullet hay ánh xạ một mục Markdown
  thành một slide. Giữ thứ tự ba phần Mutex, Semaphore, Demo trong bài chung.
- Rút gọn kịch bản thành ý chính trên slide; không chép toàn bộ lời nói lên slide.
  Lời giải thích dài vẫn nằm trong Markdown, không phải nội dung hiển thị.
- Ưu tiên hình ảnh, sơ đồ, timeline hoặc bảng so sánh khi giúp giải thích rõ hơn
  thay vì chỉ dùng bullet. Không ép thêm hình nếu nội dung chưa cần hoặc chưa đủ dữ liệu.
- Dùng source đơn giản: `frame`, `itemize`, `columns`, `tabular`, `\includegraphics`;
  tận dụng `booktabs`, TikZ và `listings` đã có. Không thêm package hay custom macro
  phức tạp khi chưa cần; slide có `lstlisting` phải dùng `[fragile]`.
- Dùng tài nguyên đúng phần trong `images/`, tên không dấu có tiền tố `mutex_`,
  `semaphore_` hoặc `demo_`. Chỉ chèn file tồn tại; không ghi đè tài nguyên phần khác.
  Ghi nguồn hình/tài liệu khi sử dụng.

## Độ chính xác

- Không bịa thông tin kỹ thuật, tên/chữ ký API, code, cấu hình STM32/FreeRTOS,
  số đo hoặc kết quả demo. Dựa trên nội dung và nguồn đã cung cấp/kiểm chứng.
- Khi thiếu căn cứ hoặc có mâu thuẫn, đánh dấu TODO và nêu rõ điều cần làm rõ;
  không biến giả định hay kết quả mong đợi thành kết quả đã quan sát.
- Không bổ sung khẳng định kỹ thuật mới chỉ để làm slide đầy hơn. Nếu cần tra cứu
  cho tác vụ, dùng nguồn chính thức và ghi nguồn liên quan trong source hoặc slide.

## Kiểm tra trước khi bàn giao

1. Build từ thư mục project, giữ recipe pdfLaTeX hiện có:

   ```powershell
   latexmk -pdf -synctex=1 -interaction=nonstopmode -file-line-error -halt-on-error main.tex
   ```

2. Sửa lỗi LaTeX, tham chiếu tài nguyên và cảnh báo tràn khung do phần vừa tạo.
3. Khi thay đổi slide, mở hoặc render PDF để kiểm tra chữ, hình, bảng, code,
   tiêu đề, logo và footer không bị tràn, cắt hoặc chồng lấn.
4. Đối chiếu lại Markdown để bảo đảm không bỏ ý cần thiết, không thêm dữ kiện
   không có căn cứ; xác nhận chỉ sửa đúng phạm vi.
5. Báo ngắn gọn file đã sửa và kết quả kiểm tra. Nếu không chạy được compiler
   hoặc không xem được PDF, nói rõ giới hạn; không tuyên bố đã kiểm tra bước đó.
