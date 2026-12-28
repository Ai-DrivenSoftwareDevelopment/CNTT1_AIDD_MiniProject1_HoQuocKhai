# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): `library`
Bản Antigravity: Antigravity 2.32.2 (phiên hội thoại độc lập tại thư mục repo thực thi qua Codex CLI 0.177.4, lưu minh chứng JSONL ngoài repo)
Mô hình agent đã dùng: Gemini Carbon (Medium) / Codex CLI 0.177.4
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không

## 1. Nhật ký làm việc với agent (AI-2)

Mỗi lượt gửi cho agent một dòng, đánh số 1, 2, 3... theo thứ tự gửi. Cột Bước ghi `Brainstorm`, `Plan` hoặc `Task k` (ví dụ `Task 3`). Lượt Brainstorm là các lượt hỏi đáp tới khi agent ghi spec; lượt Plan và lượt đầu của mỗi task gửi ở một hội thoại mới. Cột "Agent đáp" tóm tắt câu agent hỏi (giữ dấu ?), điều agent đề xuất, hoặc việc agent đã làm (tệp nào, lệnh nào, kết quả agent báo). Cột "Quyết định chốt" ghi điều đã chốt sau lượt đó (để trống nếu chưa chốt gì).

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi nguyên văn lời giao mở hỏi đáp đề `library`, yêu cầu đọc dự án và hỏi từng câu kèm phương án, chưa viết code. | Đã đọc `AGENTS.md`, `docs/contract.md`, `src/`, `data/` và 18 ca test; hỏi Câu 1: Chị Ngọc muốn tìm sách dựa trên thông tin nào (A. Chỉ tên sách; B. Tên sách hoặc tên tác giả - khuyên chọn; C. Chủ đề gắn riêng)? | |
| 2 | Brainstorm | Chọn B: tìm trong cả tên sách lẫn tên tác giả, gõ một chữ là ra. | Ghi nhận tìm theo tên sách hoặc tác giả; hỏi Câu 2: Khi tìm kiếm, có phân biệt chữ hoa, chữ thường và dấu tiếng Việt không (A. Không phân biệt hoa thường, có dấu; B. Không phân biệt hoa thường và dấu - khuyên chọn; C. Phân biệt cả hai)? | Tìm chuỗi con trên cả tên sách (`name`) và tên tác giả (`author`), không sửa cấu trúc `data/books.json`. |
| 3 | Brainstorm | Chọn B: không phân biệt hoa thường hay dấu tiếng Việt (kể cả `đ`/`d`), bỏ khoảng trắng thừa. | Ghi nhận bỏ dấu, coi `đ` như `d` và gộp khoảng trắng; hỏi Câu 3: Nếu nhập nhiều từ thì tìm như thế nào (A. Khớp cả cụm từ liên tiếp - khuyên chọn; B. Đủ các từ bất kỳ thứ tự; C. Chứa một trong các từ)? | So khớp không phân biệt hoa thường, dấu tiếng Việt và `đ`/`d`; cắt khoảng trắng hai đầu và gộp khoảng trắng liên tiếp ở giữa. |
| 4 | Brainstorm | Chọn A: khớp cả cụm từ liên tiếp, kể cả khi gõ nhiều từ rời không bọc ngoặc kép. | Ghi nhận khớp cụm từ liên tiếp; hỏi Câu 4: Có hiển thị sách đã hết bản khi tìm kiếm không (A. Hiển thị tất cả sách khớp kèm số bản còn như lệnh `books` - khuyên chọn; B. Chỉ sách còn bản; C. Thêm tùy chọn lọc)? | Ghép toàn bộ đối số sau `search` thành một cụm và khớp chuỗi con liên tiếp trên từng trường. |
| 5 | Brainstorm | Chọn A: hiện tất cả sách khớp kèm số bản còn theo thứ tự `books.json`, không sắp xếp, phân trang hay thêm lệnh sửa sách. | Ghi nhận định dạng như `books` và phạm vi loại trừ; hỏi Câu 5: Khi không tìm thấy sách nào thì xử lý thế nào (A. In `Không tìm thấy sách phù hợp`, mã thoát 0 - khuyên chọn; B. Kèm từ khóa; C. Báo lỗi mã thoát 1)? | Hiển thị mọi sách khớp (kể cả sách hết bản `còn 0/n`) theo thứ tự gốc `books.json`; đưa sắp xếp, phân trang, thêm/sửa sách vào Ngoài phạm vi. |
| 6 | Brainstorm | Chọn A: không thấy sách thì in `Không tìm thấy sách phù hợp` (mã thoát 0), thiếu từ khóa báo lỗi cách dùng (mã thoát 1); yêu cầu nêu cách làm và thiết kế. | Nêu 3 phương án (A. Lệnh `search <từ khóa>` dùng chung logic tính bản còn và định dạng với `books` - đề xuất; B. Tách riêng logic; C. Lập chỉ mục), trình bày thiết kế đầy đủ và hỏi: Điều gì sai hoặc còn thiếu? | Không có sách khớp thì in `Không tìm thấy sách phù hợp` ra stdout (mã thoát 0); thiếu từ khóa hoặc từ khóa chỉ gồm khoảng trắng báo `Cách dùng: node src/app.js search <từ khóa>` ra stderr (mã thoát 1). |
| 7 | Brainstorm | Chọn phương án A, xác nhận thiết kế đúng và yêu cầu ghi `docs/specs/library.md` rồi dừng. | Báo đã soạn xong nội dung spec theo phương án A nhưng phiên đang bị chặn ghi bởi sandbox chỉ đọc, đề nghị cấp quyền ghi cho thư mục workspace để lưu `docs/specs/library.md` (chưa sửa tệp nào). | Chọn phương án A: thêm lệnh `search <từ khóa>` tái sử dụng hàm tính bản còn và định dạng dòng sách của lệnh `books`. |
| 8 | Brainstorm | Cấp quyền ghi cho `docs/specs/` và gửi câu chốt xác nhận ghi `docs/specs/library.md` rồi dừng. | Tạo tệp `docs/specs/library.md` gồm đúng dòng trạng thái chờ duyệt, 3 mục (`User story`, `Tiêu chí chấp nhận` 29 tiêu chí, `Ngoài phạm vi`), không sửa tệp khác và dừng lại. | Hoàn tất bản nháp `docs/specs/library.md`; kiểm tra `git status --short` chỉ có đúng tệp spec mới để chuyển sang bước tự duyệt AI-0. |
| 9 | Plan | Mở hội thoại mới, gửi nguyên văn lời giao lập plan cho `docs/specs/library.md` đã duyệt và commit. | Đọc spec đã duyệt, `docs/contract.md`, `AGENTS.md`, tạo `docs/plans/library.md` chia 6 task nhỏ phủ đủ 27 tiêu chí kèm `Run:` và `Expected:`, không sửa tệp nào khác và dừng. | Có bản nháp kế hoạch 6 task tại `docs/plans/library.md` để chuyển sang bước tự duyệt AI-0. |
| 10 | Task 1 | Mở hội thoại mới, gửi lời giao cố định làm Task 1 trong `docs/plans/library.md`. | Tạo `src/books.js` (`availableCopies`, `formatBook`, `listBooks`), nối nhánh `books` trong `src/app.js`, chạy `node scripts/try.js books` in đủ 8 dòng đúng số bản còn với mã thoát 0 và dừng. | Hoàn thành mã nguồn Task 1 cho lệnh `books`. |
| 11 | Task 2 | Mở hội thoại mới, gửi lời giao cố định làm Task 2 trong `docs/plans/library.md`. | Tạo `src/loans.js` (`findByCode`, `isOverdue`, `borrowBook`), nối nhánh `borrow` trong `src/app.js`, chạy 9 lệnh `Run` của Task 2 qua `node scripts/try.js` đạt 9/9 và dừng. | Hoàn thành mã nguồn Task 2 cho lệnh `borrow` (sẽ gia cố thêm ép kiểu an toàn khi tự kiểm AI-0). |
| 12 | Task 3 | Mở hội thoại mới, gửi lời giao cố định làm Task 3 trong `docs/plans/library.md`. | Bổ sung `returnLoan` trong `src/loans.js`, nối nhánh `return` trong `src/app.js`, chạy đủ 6 lệnh `Run` của Task 3 qua `node scripts/try.js` đạt 6/6 và dừng. | Hoàn thành mã nguồn Task 3 cho lệnh `return`. |
| 13 | Task 4 | Mở hội thoại mới, gửi lời giao cố định làm Task 4 trong `docs/plans/library.md`. | Bổ sung `listOverdue` trong `src/loans.js`, nối nhánh `overdue` trong `src/app.js`, chạy `node scripts/try.js overdue`, chuỗi trả quá hạn và `npm test` đạt 18/18 ca hợp đồng rồi dừng. | Hoàn thành mã nguồn Task 4 cho lệnh `overdue`, đạt 18/18 ca test hợp đồng. |
| 14 | Task 5 | Mở hội thoại mới, gửi lời giao cố định làm Task 5 trong `docs/plans/library.md`. | Tạo `src/search.js` (`normalizeSearchText`, `searchBooks`), nối nhánh `search` trong `src/app.js`, chạy 8 lệnh `Run` của Task 5 qua `node scripts/try.js` đạt 8/8 và dừng. | Phát hiện lỗi `TypeError` khi gọi trực tiếp hàm xuất `searchBooks` với chuỗi/rỗng trong bước tự kiểm, cần gửi lượt `Còn lỗi:`. |
| 15 | Task 5 | Gửi lượt `Còn lỗi:` nêu bằng chứng gọi trực tiếp `searchBooks('mang')` văng `TypeError: rawTerms.join is not a function` và `normalizeSearchText(undefined)` văng `TypeError`. | Sửa `normalizeSearchText` và `searchBooks` trong `src/search.js` nhận an toàn cả mảng, chuỗi và `undefined`/`null`, chạy lại lệnh kiểm xác nhận hết `TypeError` và dừng. | Hoàn thành mã nguồn Task 5 an toàn cả qua CLI lẫn giao diện mô-đun xuất ra. |
| 16 | Task 6 | Mở hội thoại mới, gửi lời giao cố định làm Task 6 trong `docs/plans/library.md`. | Bổ sung dòng hướng dẫn lệnh `search` vào mảng `USAGE` trong `src/app.js`, thêm ví dụ `node scripts/try.js search mang` vào `AGENTS.md`, chạy `node scripts/try.js unknown` và `npm test` (18/18 pass) rồi dừng. | Hoàn thành Task 6, cập nhật đủ `USAGE` và tài liệu lệnh trong `AGENTS.md`. |

## 2. Duyệt spec và plan (AI-0)

Mỗi chỗ đã đọc kỹ khi duyệt là một dòng: chỗ giữ nguyên vì đúng, chỗ tự sửa hoặc thêm. Cột Tài liệu ghi `Spec` hoặc `Plan`. Quyết định ghi `Giữ`, `Sửa` hoặc `Loại bỏ`. Lý do dẫn hợp đồng, dữ liệu hoặc lệnh đã chạy.

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Dòng trạng thái đầu tệp và mục `## User story` | Sửa | Điền `Người duyệt: Hồ Quốc Khải · Trạng thái: đã duyệt` và gộp 4 ý rời thành câu User story chuẩn khuôn "Là ..., mình muốn ..., để ..." phản ánh đúng nhu cầu quản lý mượn trả và tra cứu nhanh của chị Ngọc. |
| 2 | Spec | Các tiêu chí nhiều dòng (TC 1, 14, 15, 18, 19, 21, 28, 29 bản nháp) | Sửa | Bản nháp của agent ngắt dòng trống trước khối mã ba dấu backtick khiến trình đọc tiêu chí tự động không thu được chuỗi kết quả và mã thoát; viết lại mỗi tiêu chí trên một đoạn liền với từng dòng kết quả đặt trong dấu backtick đơn và loại bỏ các từ khóa không phải output khỏi backtick. |
| 3 | Spec | TC 10 (`borrow S02 BD05 + books`) và TC 12 (`return pm008`) | Sửa | Đối chiếu `docs/contract.md` và `data/loans.json` (`PM008` có `due_date: 2026-12-18` trùng ngày hôm nay), bổ sung TC 10 kiểm quy định "báo lỗi thì dữ liệu giữ nguyên" và TC 12 kiểm biên trả đúng ngày hạn trả không bị tính trễ kết hợp mã chữ thường `pm008`. |
| 4 | Spec | Hai tiêu chí trùng lặp `search "Dữ liệu"` và `search lieu du` trong bản nháp 29 tiêu chí | Loại bỏ | Đã có TC 21 (`search du lieu`) kiểm khớp cụm từ có dấu/không dấu và TC 23 (`search mang tinh`) kiểm từ rời không liền cụm; loại bỏ 2 tiêu chí trùng để bộ đặc tả gọn còn 27 tiêu chí rõ nghĩa. |
| 5 | Spec | Mục `## Ngoài phạm vi` (5 gạch đầu dòng) | Giữ | Phản ánh đúng tin nhắn của chị Ngọc (tự sửa tệp khi thêm/sửa sách, thư viện ít sách nên không cần phân trang hay sắp xếp) và chốt rõ không đổi cấu trúc JSON hay hợp đồng 4 lệnh gốc. |
| 6 | Plan | Mục `**Files:**` của Task 1–6 và nơi đặt mã lệnh `search` | Sửa | Bản nháp thiếu dấu hai chấm sau `Create`/`Modify` và đặt `searchBooks` chung trong `src/books.js`; sửa lại đúng cú pháp `- Create: \`src/...\`` / `- Modify: \`src/...\`` và tách `src/search.js` riêng ở Task 5 theo đúng quy ước tách mô-đun trong `AGENTS.md`. |
| 7 | Plan | Dòng `Expected:` của Task 1, Task 4 và Task 5 | Sửa | Bản nháp để dòng trống giữa `Expected:` và khối kết quả; gộp trực tiếp từng dòng kết quả mong đợi trong dấu backtick ngay trên dòng `Expected:` để đối chiếu tự động chính xác ở từng commit task. |
| 8 | Plan | Các lệnh chuyển hướng PowerShell (`1>$null`, `2>$null`) ở Task 6 | Loại bỏ | Quy trình yêu cầu mọi lệnh chạy được trong Git Bash (`1>$null` gây lỗi cú pháp trên Bash và `npm test` đã kiểm tra nghiêm ngặt stdout rỗng khi báo lỗi stderr); loại bỏ hai lệnh đó và bổ sung bước cập nhật lệnh `search` vào mục `## Lệnh` của `AGENTS.md` ở Task 6. |

## 3. Kiểm từng task (AI-0)

Mỗi task của plan một dòng, ghi sau khi đã tự chạy lệnh kiểm và đọc diff, trước khi commit task đó. Cột Commit ghi 7 ký tự đầu mã commit `Task k` (`git log --oneline`). Cột Ai làm ghi `Agent` hoặc `Tự làm` (khi hết hạn mức). Cột Lệnh kiểm ghi lệnh đã chạy trong dấu `` ` ``. Quyết định ghi `Giữ` (nhận bản agent), `Sửa` (sửa tay hoặc gửi một lượt `Còn lỗi:`) hoặc `Loại bỏ` (bỏ phần agent làm thừa hoặc sai). Ghi chú nói đã sửa gì, bỏ gì, vì sao.

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | 1539145 | Agent | `node scripts/try.js books` | In đúng 8 dòng từ S01 (`còn 1/2`) đến S08 (`còn 1/2`) theo thứ tự `data/books.json`, mã thoát 0. | Giữ | Đọc `git diff` và `src/books.js`: tách rõ `availableCopies`, `formatBook`, `listBooks`, đọc dữ liệu qua `readData`, không chạm `data/`, giữ nguyên bản agent. |
| Task 2 | 43237be | Agent | `node scripts/try.js borrow S03 BD05`, `node scripts/try.js borrow s03 bd05 + books`, `node scripts/try.js borrow " s99 " bd09`, `node scripts/try.js borrow S02 bd04`, `node scripts/try.js borrow S02 BD03`, `node scripts/try.js borrow S02 BD05 + books` | Tạo đúng phiếu `PM010` hạn `01/01/2027` (mã thoát 0); 6 thứ tự ưu tiên lỗi đều in đúng câu hợp đồng (mã thoát 1) và giữ nguyên số bản còn khi lỗi. | Sửa | Đọc `src/loans.js` thấy `findByCode` gọi thẳng `rawCode.trim()` dễ văng lỗi nếu tham số `undefined` và `Number(loan.code.slice(2))` có thể sinh `NaN` nếu mã có khoảng trắng/chữ thường; tự sửa tay ép kiểu `String(rawCode ?? '').trim()` và `replace(/^PM/i, '') \|\| 0` rồi chạy lại đủ lệnh kiểm trước khi commit. |
| Task 3 | 07e1c80 | Agent | `node scripts/try.js return PM004`, `node scripts/try.js return pm008`, `node scripts/try.js return PM003`, `node scripts/try.js return`, `node scripts/try.js return pm999`, `node scripts/try.js return PM001` | Trả trước hạn (`PM004`) và đúng hạn hôm nay (`pm008`) không ghi trễ, trả `PM003` ghi `(trễ 8 ngày)` (mã thoát 0); 3 ca lỗi đều ra đúng stderr (mã thoát 1). | Giữ | Đọc `git diff`: `returnLoan` kiểm đúng thứ tự 1→3, ghi `writeData('loans', loans)` chỉ khi hợp lệ và dùng `daysBetween`, `formatDate` chuẩn từ `src/dates.js`. |
| Task 4 | c42531c | Agent | `node scripts/try.js overdue`, `node scripts/try.js return PM003 + return PM009 + overdue`, `npm test` | `overdue` in đúng 2 dòng `PM003` (trễ 8 ngày) rồi `PM009` (trễ 3 ngày); sau khi trả hết in `Không có phiếu quá hạn`; `npm test` qua đủ 18/18 ca hợp đồng. | Giữ | Đọc `git diff`: `listOverdue` tái sử dụng `isOverdue(loan, currentDay)` (loại đúng `PM008` hạn hôm nay), sắp xếp hạn sớm trước rồi theo mã phiếu, không ghi dữ liệu. |
| Task 5 | 1a43293 | Agent | `node scripts/try.js search mang`, `node scripts/try.js search hung`, `node scripts/try.js search du lieu`, `node scripts/try.js search "  DO   HOANG  "`, `node scripts/try.js search mang tinh`, `node scripts/try.js search`, `node scripts/try.js borrow s03 bd05 + search mang + return pm010 + search mang` | Các lệnh CLI qua `try.js` đều khớp TC 19–26 (mã thoát 0 và 1 đúng đặc tả), số bản còn của S03 giảm xuống `1/3` sau mượn và về `2/3` sau trả. | Sửa | Khi kiểm hàm xuất mô-đun `searchBooks('mang')` và `normalizeSearchText(undefined)` thấy văng `TypeError: rawTerms.join is not a function`; gửi 1 lượt `Còn lỗi:` trong cùng hội thoại để agent chuẩn hóa nhận cả mảng, chuỗi và `undefined`/`null`, sau đó tự kiểm lại toàn bộ lệnh đạt hết rồi mới commit. |
| Task 6 | 6aedce7 | Agent | `node scripts/try.js unknown`, `node scripts/try.js search mang`, `npm test` | Lệnh lạ in khối `Cách dùng:` gồm đủ 5 lệnh (có dòng `search <từ khóa>`) ra stderr với mã thoát 1; `npm test` qua 18/18 ca; thử thêm với `TODAY=2026-12-23` cho `overdue` ra đúng 4 phiếu quá hạn. | Giữ | Đọc `git diff`: chỉ thêm đúng 1 dòng trong `USAGE` của `src/app.js` và 1 dòng lệnh chạy thử `search` trong `AGENTS.md`; kiểm tra `git status --short` sạch, `data/` nguyên vẹn. |

## 4. Yêu cầu đã gửi

Chép nguyên văn từng lượt đã gửi, mỗi lượt một mục `### Lượt n`.

### Lượt 1

```text
Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.
```

### Lượt 2

```text
Chọn B: tìm trong cả tên sách lẫn tên tác giả. Các bạn hay hỏi kiểu có sách nào về mạng không, có sách của thầy Hùng không, chị cần gõ một chữ là ra.
```

### Lượt 3

```text
Chọn B: nhiều bạn gõ không dấu và chữ thường nên không phân biệt hoa thường hay dấu tiếng Việt (kể cả chữ đ gõ thành d), bỏ khoảng trắng thừa.
```

### Lượt 4

```text
Chọn A: khớp cả cụm từ liên tiếp (kể cả khi gõ nhiều từ rời không bọc ngoặc kép trên dòng lệnh).
```

### Lượt 5

```text
Chọn A: hiện tất cả sách khớp kèm số bản còn như lệnh books để chị Ngọc trả lời còn hay hết luôn; giữ thứ tự trong books.json, không cần sắp xếp, phân trang hay lệnh thêm sửa sách.
```

### Lượt 6

```text
Chọn A: in Không tìm thấy sách phù hợp ra stdout với mã thoát 0; thiếu từ khóa thì báo lỗi cách dùng mã thoát 1. Mời bạn nêu cách làm và trình bày thiết kế.
```

### Lượt 7

```text
Chọn phương án A. Thiết kế đúng rồi, không thiếu gì. Hãy ghi spec vào docs/specs/library.md ngay rồi dừng.
```

### Lượt 8

```text
Đủ rồi, mình xác nhận. Chốt theo các ý đã trả lời, phần còn lại bạn chọn cách đơn giản nhất. Ghi spec vào docs/specs/library.md ngay theo đúng các mục đã dặn ở lượt 1, mỗi tiêu chí ghi lệnh, kết quả in ra đúng từng chữ, mã thoát. Ghi xong thì dừng.
```

### Lượt 9

```text
Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.
```

### Lượt 10

```text
Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 11

```text
Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 12

```text
Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 13

```text
Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 14

```text
Làm Task 5 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```

### Lượt 15

```text
Còn lỗi: khi kiểm giao diện hàm đã xuất bằng lệnh node -e "const { searchBooks } = require('./src/search'); console.log(searchBooks('mang'))" thì văng lỗi TypeError: rawTerms.join is not a function (và normalizeSearchText(undefined) văng TypeError). Sửa đúng chỗ đó trong src/search.js để xử lý an toàn khi tham số là mảng, chuỗi hoặc rỗng, chạy lại lệnh kiểm, không làm thêm việc khác.
```

### Lượt 16

```text
Làm Task 6 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
```
