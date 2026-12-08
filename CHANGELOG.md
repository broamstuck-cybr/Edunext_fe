# Changelog

Mọi thay đổi đáng chú ý của bản phát hành **EDUNEXT BAS** trên repo này.
Định dạng: [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/), phiên bản theo [SemVer](https://semver.org/lang/vi/).

Bản phát hành trên repo là **gói đã đóng gói bảo vệ**. Bản phát triển (mã nguồn đọc được) không nằm trong repo này.

---

## 1.8.1 — 08/12/2026

- **Đo trên mô phỏng 5 bài / 5 môn** (Tin, Toán, Anh, GDKTPL, Văn): trả lời lời mời “sẵn sàng →” trung bình ~0,28s, nộp đáp án 0,06–0,92s, bám bài kế 0,02s; **độ trễ lớn nhất 0,92s**, trung bình 0,31s.
- **Giảm chờ giữa hai lượt** từ 1,2s xuống 0,6s — mỗi câu bớt được gần một giây mà vẫn không gửi trùng.
- Kiểm chứng thêm trên chính bản phát hành đã đóng gói: cùng kịch bản 3 bài, độ trễ lớn nhất 0,69s, thứ tự bài đúng, kho đề chỉ nhận câu chấm đúng.

## 1.8.0 — 08/12/2026

- **Phản ứng theo sự kiện:** theo dõi DOM khung chat, AI vừa nhả tin hay chip vừa hiện là vòng giải chạy ngay (gộp trong 250ms); nhịp dự phòng 1 giây. Bỏ các khoảng ngủ 600–1500ms sau mỗi lượt gửi: điền → bấm gửi trong ~0,3 giây.
- **Đọc ý bot:** một bảng dấu hiệu (câu chữ + emoji 🚀 ✅ ❌ 🎉 + dấu hỏi) phân loại đề / lời mời sẵn sàng / mời sang bài kế / bảng điểm / chấm đúng-sai. “Chưa đúng rồi” được xử lý là SAI (trước đây khớp cả mẫu đúng), nên đáp án sai không lọt vào kho đề.
- **Chuyển bài chính xác:** chụp thứ tự bài theo id ngay khi danh sách hiện ra; chuyển bài đi theo thứ tự gốc và bỏ qua bài đã xong, không còn nhảy 1 → 3 khi widget đẩy bài vừa nộp xuống cuối danh sách. Xác nhận đúng bài đích được chọn trong 2 giây, bấm lại một lần nếu chưa.
- **Không nhầm đề với bảng điểm:** chỉ nhận “x/100” khi đi kèm chữ “điểm / kết quả / tổng kết / hoàn thành”.
- **Bản không mã hoá để đọc code:** thêm `EDUNEXT_BAS.readable.user.js` — cùng tính năng, cùng bản dựng từ `src/`, không mã hoá, tên thương hiệu đã gỡ.

## 1.7.5 — 08/12/2026

- **Trả lời lời mời “sẵn sàng” có mũi tên:** chip hành động dạng `Sẵn sàng →`, `Học bài tiếp theo ➜` hoặc chỉ một mũi tên trơn giờ được nhận đúng; trước đây chip kèm mũi tên không khớp nên widget chờ bấm và script đứng im.
- **Bám bài mới khi widget tự chuyển bài:** mỗi bài thường hỏi “sẵn sàng” hai lần, lần thứ hai widget tự mở bài kế. Script theo đúng bài đang mở, đổi hội thoại theo bài và xoá trạng thái bài cũ thay vì đọc lại tin của bài trước.
- **Nhịp nhanh hơn:** vòng hội thoại 3 giây (trước 5 giây), chip và lượt gửi được xử lý sớm hơn; lượt gọi model treo quá 3,5 phút tự mở khoá thay vì giữ khoá mãi.
- **Sổ bài gọn hơn:** rộng 430px, cao theo nội dung, khối Liên lạc thu gọn khi chưa nối relay, viên thuốc mở rộng 360px.
- **Nói rõ vì sao đứng yên:** viên thuốc và ô trạng thái hiện “Thiếu API key” / “Tab Gemini chưa nối” thay vì chỉ “Chưa chạy”.
- **Phủ thêm tên miền:** `@match` thêm `https://*.fpt.edu.vn/*` (vẫn chỉ chạy trên `*.edunext.fpt.edu.vn`), và tự bắt đầu khi đã có nút gửi/chip hành động dù khung soạn chưa dựng xong.

## 1.7.4 — 01/12/2026

- **Kho đề chỉ nhận đáp án đúng:** đáp án được giữ ở trạng thái chờ chấm; Edunext chấm “Chính xác” mới ghi vào kho, câu bị chấm sai bị bỏ. Không còn đáp án sai nằm trong kho.
- **Đẩy thẳng lên GitHub bằng token:** thêm ô nhập token trong *Phụ lục · tuỳ chọn* (quyền ghi repo) — script gộp thẳng vào `edunext_bank/shards/*.json` của repo công khai, không cần relay. Không nhập token thì vẫn dùng relay như cũ.
- **Không ghi trùng:** cùng câu + cùng đáp án chỉ tăng bộ đếm lượt, không tạo bản ghi mới.

## 1.7.3 — 01/12/2026

- **Kho đề bật mặc định:** mọi câu đã nộp được ghi vào kho máy (tối đa 800 câu); câu lặp chỉ tăng số lượt, không ghi trùng. Bật *Dò kho đề* thì script trả lời ngay từ kho trước khi gọi AI.
- Ghi rõ trong README cách kho đề công khai hoạt động và cách đóng góp.

## 1.7.2 — 01/12/2026

- **Không còn bỏ sót bài chưa làm:** hàm nhận diện “bài đã xong” từng khớp cả class `not-done`/`undone`, nên bài `0/2` bị coi như đã hoàn thành và bị nhảy qua.
- **Không tự khoá cả phiên vì 429 oan:** khoá tần suất dài bất thường (hàng giờ) bị rút về tối đa 15 phút; cầu Gemini web trả `503` khi hàng đợi bận thay vì `429`, để script phân biệt “cầu bận” với “máy chủ AI chặn”.
- **Đọc đề có hình ổn định hơn:** đóng lớp phủ xem ảnh của Gemini sau khi đính ảnh, không để nó chặn ô soạn.
- **Cầu Gemini web tự phục hồi:** giãn nhịp giữa các lượt, tự làm mới tab và thử lại một lần khi lượt trả lời lỗi.

## 1.7.0 — 30/11/2026

- **Sửa lỗi không nạp được trên GitHub:** EduNext phát `Content-Security-Policy` (`script-src` không có `unsafe-eval`, bật `require-trusted-types-for 'script'`); trên Chrome MV3, Tampermonkey chạy userscript trong ngữ cảnh bị chính sách đó áp lên nên `eval()` và `new Function()` bị chặn — bản mã hoá nhiều tầng chỉ hiện bảng đỏ *“trình quản lý userscript chặn eval”*. Bản phát hành từ 1.7.0 chạy mã trực tiếp (vẫn nén và làm rối), không dùng `eval`. Đã đo lại trên trang thật bằng Tampermonkey: script gắn được (`__EDUNEXT_BAS__`, 1 host, không bảng đỏ).
- **Chỉ tiêu mỗi lượt:** tối đa 4 bài Toán, 3 bài môn khác (đổi trong *Phụ lục · tuỳ chọn*). Khi chuyển bài, bỏ qua bài đã đủ cấu trúc (`2/2`, `3/3`, `4/4`).
- **Nhận diện kết thúc bài:** tin có `…/100` hoặc 🚀 được tính là xong bài; nếu tin đó mời làm tiếp thì tự nhắn `Sẵn sàng`. Tin mời vào bài dạng chữ cũng được trả lời tự động, không đứng im.
- **Tự chuyển bài bật mặc định** cho bản cài mới.
- Bản mã hoá 2 tầng vẫn được giữ nội bộ (`release/EDUNEXT_BAS.enc.user.js`), không phát hành.

## 1.6.4 — 30/11/2026

- Bỏ `EDUNEXT_BAS_ADMIN.user.js` khỏi repo công khai: bản quản trị là admin-only, phát hành riêng cho người vận hành.
- `SHA256SUMS.txt` chỉ còn hai tệp người dùng cài.

## 1.6.3 — 30/11/2026

- Dòng trạng thái kho đề gọn trong một dòng: chữ dài cắt bằng dấu ba chấm, rê chuột xem đủ, không đẩy lệch hàng hai nút Đẩy/Mở.

## 1.5.1 — 26/11/2026

- Chống kẹt khi AI đã chấm mà không ra đề kế: bấm nút tiếp tục của widget, tối đa hai lần nhắc "Tiếp tục" rồi mới dừng.
- Giữ nguyên đề khi cầu giải lỗi, không tính vào ba lần thất bại để tránh nhảy bài.
- Dọn cấu trúc repo: bản console vào `build/`, script ULTRA cũ vào `legacy/`, thêm `version.json` và bản quản trị.

## [1.1.3] — 2026-11-13

### Sửa

- **Icon mạng xã hội luôn mở tab mới**, không điều hướng tab đang làm bài. Nguyên nhân:
  EduNext gắn handler riêng cho thẻ `<a>` nên `target="_blank"` bị vô hiệu. Nay listener
  chạy ở pha capture trên chính thẻ `<a>`, gọi `preventDefault()` + `stopPropagation()`
  **trước**, rồi mới `window.open(url, '_blank', 'noopener,noreferrer')`. Tab mới không
  giữ được tham chiếu tới tab gốc.

### Ghi chú kỹ thuật

- Bản nháp đầu tiên của bản vá dựa vào giá trị trả về của `window.open` để quyết định
  `preventDefault`. Điều đó sai: theo spec, khi có `noopener`, `window.open` trả về
  `null`, nên bản nháp sẽ bỏ qua `preventDefault` và **vẫn điều hướng tab hiện tại**.
  Bản nháp đó bị gỡ trước khi phát hành; 1.1.3 chặn sự kiện vô điều kiện.
- Hệ quả cần biết: nếu trình duyệt chặn popup (không có cử chỉ người dùng), cú bấm sẽ
  không mở gì cả — đổi lại tab đang làm bài không bao giờ bị kéo đi.

### Kiểm chứng

- 43/43 unit test pass, `node --check` hợp lệ, self-test gói phát hành 0 lỗi runtime.
- Sửa payload / sửa khoá / đổi `@version` / đổi `@name` / sai tên miền: cả 5 đều bị từ chối nạp.
- **Chưa thử bằng trình duyệt thật** trong phiên này (không có trình duyệt mở). Phần sửa
  chỉ đổi cách bắt sự kiện click, không đổi luồng dữ liệu; cần một lần bấm thử thực tế
  để xác nhận handler của EduNext chạy ở pha bubble như dự đoán.

---

## [1.1.1] — 2026-11-13

### Thêm

- **Lớp bảo vệ 9 — manifest binding + wrapper seal:** ký `@name`, `@version`, `@namespace` và toàn bộ tham số giải mã (seed, khoá 64 byte, độ xoay bit, hằng XOR, hệ số, salt, số chunk). Lệch bất kỳ tham số nào thì gói dừng nạp.
- **Lớp bảo vệ 10 — khoá tên miền + dấu build:** bản phát hành chỉ chạy trên `*.fpt.edu.vn` và `gemini.google.com`; mỗi lần đóng gói sinh một dấu build riêng, in ra console khi nạp thành công.
- **`EDUNEXT_BAS.console.js`:** bản dán trực tiếp vào DevTools Console cho trường hợp không cài được trình quản lý userscript. Có shim `GM_*` dựa trên `localStorage`, cùng gói bảo vệ và cùng niêm phong.
- **`SHA256SUMS.txt`:** mã băm SHA-256 của hai tệp phát hành.

### Thay đổi

- Bản phát hành **không còn chú thích `//`** nào ngoài header userscript bắt buộc. Việc bỏ chú thích dùng bộ quét có nhận diện chuỗi, template literal và regex literal, nên không cắt nhầm `/^data:image\//` hay URL.
- Self-test của pipeline giờ **thất bại thật** nếu payload không nạp được (trước đây lỗi bị `try/catch` của runtime nuốt và vẫn báo thành công).
- Pipeline đổi tên phiên bản nội bộ thành v3, mô tả đúng 10 lớp.

### Kiểm chứng

- `node --test tests/logic.test.mjs` → **43/43 pass, 0 fail**.
- Giải mã và khởi chạy trong sandbox VM → **0 lỗi runtime**.
- Sửa payload, sửa khoá, đổi `@version`, đổi `@name`, chạy sai tên miền → **cả 5 trường hợp đều bị từ chối nạp**.

---

## [1.0.9] — 2026-11-12

### Thay đổi

- Mã hoá lồng **hai tầng**: gói ngoài giải ra một bộ giải mã khác (seed, khoá, độ xoay, salt riêng), bộ đó mới giải ra mã thật.
- Hoán vị chunk bằng LCG để ciphertext không nằm liền mạch.
- Băm toàn vẹn FNV-1a ở cả hai tầng.
- Watermark bản quyền mỗi 250 dòng (35 mốc, 3 kiểu xoay vòng) và canary chống dịch ngược.
- Cập nhật `edunext_ULTRA.user.js` cùng đợt.

---

## [1.0.1] — 2026-11-11

### Thêm

- Chế độ **chạy ẩn** với `Ctrl + E` làm công tắc một phím (ẩn/hiện cả sổ và nút ghim).
- Gói bảo vệ nhiều lớp đầu tiên và watermark bản quyền trong tệp phát hành.

---

## [1.0.0] — 2026-11-11

### Thêm

- Bản phát hành đầu tiên của **EDUNEXT BAS**: đọc đề trong khung chat bài học, gọi mô hình qua API key người dùng, nộp bài và theo dõi tiến độ cấu trúc.
- Giao diện sổ bài, console nội bộ, phím tắt dừng khẩn cấp.

---

## Sản phẩm cùng nhóm

`edunext_ULTRA.user.js` có lịch sử phiên bản riêng (3.x), không gộp vào tệp này.
