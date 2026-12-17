<p align="center">
  <img width="100%" src=".github/atelier/cover.svg" alt="EduNext · BAS   /   Ghi chú" />
</p>

# EDUNEXT BAS

Tài liệu cho một tiện ích thử nghiệm trên EduNext.

`Tiện ích · Đọc giới hạn và giấy phép trước`

**Lối vào**

<p>
  <a href="#giới-hạn"><img src=".github/atelier/waypoint-1.svg" width="134" alt="Giới hạn" /></a>&nbsp;
  <a href="#giấy-phép"><img src=".github/atelier/waypoint-2.svg" width="134" alt="Giấy phép" /></a>
</p>

<sub>1.8.1 · Proprietary · Tampermonkey</sub>

Userscript chạy trên EduNext (FPT). Đọc đề trong bài học, lấy câu trả lời từ mô hình ngôn ngữ, điền vào ô soạn thảo và theo dõi kết quả nộp bài.

## Mục lục

<details>
<summary>Mở mục lục chi tiết</summary>

- [Cách hoạt động](#cách-hoạt-động)
- [Cài đặt](#cài-đặt)
- [Sử dụng](#sử-dụng)
- [Cấu hình](#cấu-hình)
- [Tệp trong repo](#tệp-trong-repo)
- [Giới hạn](#giới-hạn)
- [Xử lý sự cố](#xử-lý-sự-cố)
- [Giấy phép](#giấy-phép)

</details>

## Cách hoạt động

EduNext trình bày bài học dưới dạng hội thoại. Mỗi bài gồm nhiều structure (câu hỏi, bài tập, bước thực hành), mỗi structure cần đọc đề, trả lời và nộp riêng. Script chạy một vòng lặp trên các structure chưa hoàn thành:

```text
đọc đề --> chuẩn hoá --> gọi model --> định dạng --> nộp --> đọc phản hồi
   ^                                                              |
   +----------------------- structure kế tiếp -------------------+
```

**1. Xác định vị trí bài**

Script đọc `completed_structure_count` / `total_structure_count` từ endpoint `structure-progress` của EduNext. Khi endpoint không trả về, nó đọc chuỗi "x/y cấu trúc" trong widget bài học. Vòng lặp dừng khi hai số bằng nhau.

**2. Trích đề**

Đề nằm trong khung chat của widget. Script lấy theo hai đường:

- Text: đọc node con của khung chat, bỏ phần header/footer, gộp thành một khối.
- Ảnh: đề thường là hình vẽ trên `<canvas>`. Gọi `toDataURL()` trực tiếp sẽ ném `SecurityError` vì canvas bị taint bởi ảnh tải từ CDN khác origin. Script lấy `src` của ảnh nguồn, tải lại bằng `GM_xmlhttpRequest` (đi vòng qua `connect-src` của CSP trang), rồi chuyển sang data URL và gửi kèm prompt.

**3. Gọi model**

Hai tuyến, chọn trong bảng điều khiển:

| Tuyến | Cơ chế |
| --- | --- |
| API trực tiếp | `fetch` tới endpoint của nhà cung cấp, header `Authorization` lấy từ key người dùng dán vào. Có timeout và retry theo mã lỗi. |
| Cầu nối Gemini | Ghi đề vào `GM_setValue`, tab `gemini.google.com` đang mở đọc ra, chèn vào ô chat, chờ câu trả lời, ghi kết quả lại storage. Script gốc poll storage để nhận. |

**4. Định dạng câu trả lời**

Prompt được chọn theo dạng đề (trắc nghiệm, điền khuyết, tự luận ngắn). Phản hồi được cắt phần dẫn nhập, chuẩn hoá xuống dòng và ký tự đặc biệt, rồi ghi vào ô soạn thảo bằng cách set giá trị DOM và phát sự kiện `input` để framework của trang nhận giá trị mới.

**5. Nộp và đọc kết quả**

Script bấm nút nộp, chờ phản hồi của hệ thống, đọc trạng thái đúng/sai và ghi vào console nội bộ. Mỗi bước là một trạng thái có timeout riêng và điều kiện thoát riêng; không có `sleep` cố định chờ may rủi.

Toàn bộ tiến trình chạy tuần tự, một structure tại một thời điểm. `Ctrl + Shift + X` dừng ngay vòng lặp và không nộp thêm.

**6. Chỉ tiêu mỗi lượt**

Mỗi lượt chạy làm tối đa **4 bài Toán** và **3 bài** cho môn khác, đổi được trong *Phụ lục · tuỳ chọn*. Khi chuyển bài, script bỏ qua bài đã đủ cấu trúc (`2/2`, `3/3`, `4/4`) — tức bài đã xong — và đứng ở đúng bài chưa làm. Đủ chỉ tiêu thì dừng, không mở thêm bài.

**7. Tin nhắn có tên lửa hoặc `…/100`**

Đây là hai dấu hiệu kết thúc một bài. Script coi tin có `…/100` (điểm) hoặc tên lửa là **đã xong bài**; nếu chính tin đó mời làm tiếp thì tự nhắn `Sẵn sàng` để sang bài sau. Tin mời vào bài dạng chữ (`Em đã sẵn sàng chưa?`, `Bạn muốn tiếp tục thế nào?`) cũng được trả lời tự động, không đứng im. Trong đề, tên lửa vẫn được hiểu là **phương án b** như trước.

**8. Kho đề dùng chung**

Mỗi câu được Edunext chấm **Chính xác** được lưu vào kho máy (tối đa 800 câu; cùng câu, cùng đáp án chỉ tăng số lượt). Bật *Dò kho đề đã giải* thì lần sau gặp lại đề đó, script trả lời ngay từ kho, không gọi AI.

Muốn đẩy lên kho công khai `github.com/broamstuck-cybr/resourcepack/edunext_bank`, dán **GitHub token** có quyền ghi repo đó vào *Phụ lục · tuỳ chọn*. Script gộp thẳng vào shard `s_XX.json` và tăng `n` nếu câu đã có — không tạo bản ghi trùng. Không nhập token thì câu vẫn nằm trong kho máy, có thể xuất bằng nút *Xuất kho đề*.

## Cài đặt

Yêu cầu Tampermonkey hoặc Violentmonkey, Developer Mode bật trong trang quản lý tiện ích. Đã thử trên Brave và Chrome; Firefox cần bật `extensions.tampermonkey.alwaysAllowScripts` nếu CSP của trang chặn.

1. Mở `EDUNEXT_BAS.user.js`, bấm **Raw**.
2. Tampermonkey hiện trang cài đặt, bấm **Install**.
3. Mở EduNext, đăng nhập, vào một bài học.
4. Bấm `Ctrl + E` để mở bảng điều khiển.

Bản console dùng khi không cài được userscript: `F12` → **Console** → dán toàn bộ `EDUNEXT_BAS.console.js` → Enter. Bản này lưu cấu hình trong `localStorage` của trang nên không đồng bộ giữa các máy, và không dùng được tuyến cầu nối Gemini vì thiếu GM Storage.

## Sử dụng

| Tổ hợp | Chức năng |
| --- | --- |
| `Ctrl + E` | Mở hoặc đóng bảng điều khiển |
| `Ctrl + Shift + E` | Dự phòng khi trang giữ `Ctrl + E` |
| `Ctrl + Alt + E` | Dự phòng |
| `Ctrl + Shift + X` | Dừng khẩn cấp |
| `Esc` | Đóng bảng đang mở |

Bảng điều khiển có ba dạng hiển thị (bảng đầy đủ, thanh trạng thái, thanh trạng thái kèm console), đổi trong mục Giao diện. Toàn bộ thông báo đi vào console nội bộ, không bật toast đè lên trang.

Từ 1.8.0 script phản ứng theo sự kiện: AI vừa nhả tin mới hoặc chip hành động vừa hiện là vòng giải chạy ngay (gộp trong 250ms, nhịp dự phòng 1 giây) thay vì chờ nhịp 5 giây. Lời mời “sẵn sàng”, câu mời sang bài kế và bảng điểm được phân loại theo cả câu chữ lẫn emoji, nên câu hỏi ra là có nước đi ngay.

## Cấu hình

Key dán vào ô trong bảng điều khiển, lưu trong storage của trình duyệt và chỉ gửi tới nhà cung cấp tương ứng. Đã hỗ trợ: Gemini, OpenAI, Anthropic, OpenRouter, Groq, DeepSeek, xAI, Mistral, Together, Cerebras, Fireworks.

Hạn mức tính theo tài khoản nhà cung cấp, không theo số key. Nhiều key tạo từ cùng một tài khoản dùng chung hạn mức.

## Tệp trong repo

| Tệp | Nội dung |
| --- | --- |
| `EDUNEXT_BAS.user.js` | Bản userscript, cài qua Tampermonkey |
| `EDUNEXT_BAS.readable.user.js` | **Bản không mã hoá, đọc được code** (cùng tính năng, tên thương hiệu đã gỡ) — để đọc/sửa, không cần thiết để dùng |
| `version.json` | Phiên bản mới nhất để script tự cập nhật |
| `SHA256SUMS.txt` | Mã SHA-256 của các tệp phát hành |
| `build/EDUNEXT_BAS.console.js` | Bản chạy trong DevTools Console |
| `legacy/edunext_ULTRA.user.js` | Bản cũ dùng cầu nối sang tab Gemini (lưu trữ) |

```bash
sha256sum -c SHA256SUMS.txt
```

Tệp trong repo là bản đã nén và làm rối, không phải mã nguồn gốc. Mã nguồn phát triển không công khai.

Từ 1.7.0 bản phát hành **chạy mã trực tiếp, không dùng `eval`**. Lý do: EduNext phát `Content-Security-Policy` với `script-src` không có `unsafe-eval` và `require-trusted-types-for 'script'`; trên Chrome MV3, Tampermonkey chạy userscript trong ngữ cảnh bị chính sách đó áp lên nên `eval()` và `new Function()` đều bị chặn — bản mã hoá nhiều tầng trước đây không nạp được và chỉ hiện bảng đỏ *“trình quản lý userscript chặn eval”*. Gói mã hoá 2 tầng vẫn được giữ nội bộ cho môi trường cho phép `eval`, không phát hành ở đây.

<img src=".github/atelier/chapter-1.svg" width="100%" alt="" />

## Giới hạn

- Tuyến cầu nối Gemini phụ thuộc DOM của `gemini.google.com`. Google đổi cấu trúc trang là hỏng, phải sửa selector.
- Bản phát hành kiểm tra tên miền khi khởi động và chỉ chạy trên `*.fpt.edu.vn` và `gemini.google.com`.
- Đề là video, đề yêu cầu thao tác ngoài khung chat, hoặc structure chưa có nội dung: script dừng và ghi lý do, không tự suy đoán.
- Ô soạn thảo của EduNext là `contenteditable`; một số trình duyệt chặn `execCommand` khi trang chưa focus, cần bấm vào trang một lần.

## Xử lý sự cố

**Script dừng giữa bài.** Đọc dòng cuối trong console nội bộ. Thường gặp: hết hạn mức (`429`), key hết hiệu lực (`401`), hoặc trang đang chặn do nộp quá nhanh.

**Không thấy bảng điều khiển.** Kiểm tra Developer Mode đã bật, userscript đã bật trong Tampermonkey, và trang khớp `@match`. Thử `Ctrl + Shift + E` nếu trang giữ phím.

**Bảng đỏ “trình quản lý userscript chặn eval”.** Bản cũ (≤ 1.6.4) mã hoá bằng `eval` nên bị CSP của EduNext chặn trên Chrome. Cài lại bản 1.7.0 trở lên.

**Cài rồi mà không thấy bảng điều khiển.** Chrome 138+ và Brave mới mặc định tắt quyền chạy userscript cho từng extension. Mở `chrome://extensions` → Tampermonkey → bật **Allow User Scripts** (Cho phép user script), rồi tải lại trang EduNext.

**Viên thuốc báo "Thiếu API key" hoặc "Tab Gemini chưa nối".** Script đã chạy nhưng chưa có đường gọi model trên máy đó — cấu hình không đồng bộ giữa các thiết bị. Chạm vào viên thuốc, dán key ở mục *Giải bằng gì?* (hoặc bật *Tab Gemini*), rồi bấm **Bắt đầu**.

**Máy khác không thấy viên thuốc dù Tampermonkey báo đang chạy.** Kiểm tra trang có đúng tên miền `*.edunext.fpt.edu.vn` không; trên điện thoại không có `Ctrl + E` nên mở sổ bằng cách chạm viên thuốc ở giữa mép trên màn hình.

**Có nhiều bản EDUNEXT BAS cùng cài.** Mỗi bản đều nộp bài, dễ nộp trùng. Trong Tampermonkey chỉ giữ **một** bản mới nhất (`Ctrl + E` → kiểm tra số phiên bản ở console).

**Nộp xong nhưng điểm không đổi.** EduNext chấm bất đồng bộ; script đọc lại tiến độ sau một khoảng chờ. Nếu vẫn không đổi, tải lại trang rồi chạy lại bài đó.

## Giấy phép

Xem [LICENSE](LICENSE).
