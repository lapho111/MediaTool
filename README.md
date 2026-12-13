**Tiếng Việt** | [English](README_EN.md) | [简体中文](README_ZH.md)

<div align="center">

# ☯️ MediaTool

**Thuận Thao Tác - Nghịch Rườm Rà**

<br>

[![Download Latest](https://img.shields.io/github/v/release/lapho111/MediaToolApp?label=Download&style=for-the-badge&color=2ea44f&logo=github&logoColor=white)](https://github.com/lapho111/MediaToolApp/releases/latest)
&nbsp;
![Platform](https://img.shields.io/badge/Windows-10%2F11-0078D6?style=for-the-badge&logo=windows&logoColor=white)

</div>

---

<div align="center">
  <img src="https://github.com/user-attachments/assets/97f4d653-cfc7-4c91-a27f-e1467ced3eb7" width="720" alt="MediaTool">
</div>

---

### 🍃 Bớt rườm rà, thêm thời gian cho việc đáng làm.

Vật có chỗ dùng, việc có cách làm. Ấy vậy mà đôi khi, chỉ để hoàn thành một việc nhỏ, ta lại phải đi qua không ít công đoạn.

Muốn tải một video thì mở công cụ này, muốn chuyển đổi định dạng lại tìm đến công cụ khác. Đến khi cần xem vài dòng Metadata, lại phải gọi Terminal ra, gõ thêm dăm ba câu lệnh. Việc vốn chẳng khó, chỉ là đường đi hơi nhiều ngả.

Nghĩ vậy, MediaTool ra đời.

Một nơi để những công cụ thường dùng cùng chung một mái nhà. Tải xuống, xử lý media, xem và chỉnh sửa Metadata — mỗi việc có công cụ riêng, nhưng không còn phải chạy đi chạy lại giữa nhiều ứng dụng.

Không cầu kỳ thêm thắt, không cố ôm đồm những thứ ngoài khả năng. Cái gì cần thì giữ, cái gì thừa thì bỏ. Giao diện gọn một chút, thao tác nhẹ đi một chút, thế là đủ.

- **Gọn gàng** — Nhiều công cụ, một giao diện. Đông mà không loạn.
- **Tối giản** — Không quảng cáo, không thiết lập rườm rà.
- **Tiện dụng** — Không cần thuộc lòng cú pháp hay tự mình gõ lệnh.
- **Portable** — Giải nén là dùng, chẳng cần nghi thức cài đặt.

> *Không cố gắng trở thành tất cả mọi thứ. Chỉ cần làm tốt những gì nó được tạo ra để làm.*

---

### 🧰 Công cụ & những điều còn tiếp diễn

Mỗi công cụ có một sở trường, mỗi việc có một cách giải quyết. 

Phần giao diện được dựng bằng **Python** và **PySide6**, đóng gói gọn thành bản chạy độc lập trên Windows để mở lên là dùng ngay, không cần cài đặt môi trường rườm rà.

Hiện tại, MediaTool đang sử dụng:

- **Download Media** (yt-dlp): Một link cũng tải, trăm link cũng cân. Muốn dừng thì dừng, muốn tiếp thì tiếp, đã hủy thì dọn sạch, không lưu luyến tàn dư. Chủ nhân muốn đi hay ở, công cụ đều không ý kiến. =))))
- **Edit Media** (FFmpeg): Việc nhiều thì làm nhiều, việc ít thì làm ít, không nhất thiết phải tự hành mình từng file một.
- **ExifTool:** Những gì nằm sau lớp vỏ tệp, cứ để ExifTool từ từ khai quật. Có những thứ mắt thường không thấy, nhưng không có nghĩa là chúng không tồn tại. :))))

Đường còn dài, công cụ cũng chẳng dừng lại ở đó. Trong những phiên bản tiếp theo, dự án dự kiến mở rộng thêm nhiều tiện ích khác, chẳng hạn:

`gallery-dl` · `aria2c` · `N_m3u8DL-RE` · `libvips` · `MP4Box` · `SoX` · `MediaInfo` ...

Mỗi thứ thêm vào đều có việc để làm, không nhất thiết đông đủ mới gọi là hay. Cứ gặp thứ hữu ích thì giữ lại, thấy điều gì chưa cần thì thong thả tính sau.

*Đường còn mở, việc còn dài. Cứ đi rồi sẽ đến.*

---

### 🧭 Bắt đầu sử dụng

1. Tải bản phát hành mới nhất tại [trang Releases](https://github.com/lapho111/MediaToolApp/releases/latest).
2. Giải nén, giữ file `.exe` và thư mục `bin` (gồm cả `exiftool_files`) trong cùng một thư mục.
3. Khởi chạy ứng dụng, vậy là xong.

---

### 🪄 Thao tác nhanh

Mở lên là thấy ngay ba góc làm việc, ai quen việc nào thì ghé góc nấy:

- **Download Media** — Dán link vào, chọn định dạng rồi bấm tải. Một link hay cả danh sách dài đều tự xếp hàng chạy lần lượt. Gặp trang khó tính đòi đăng nhập thì nhét thêm tệp `cookies.txt` cho êm chuyện. Đang tải mà đổi ý muốn dừng, chạy tiếp hay hủy dọn sạch rác đều bấm một cái là xong, không lằng nhằng.
- **Edit Media** — Thả tệp vào để đổi đuôi, tách tiếng hay nén cho nhẹ bớt. Làm lẻ một tệp thì chỉnh riêng, làm cả mớ thì gộp chung một kiểu rồi cho chạy một lượt, đỡ phải ngồi canh.
- **ExifTool** — Thả tệp vào là bao nhiêu thông tin ẩn giấu bên trong tự động hiện nguyên hình. Muốn sửa hay xóa sạch dấu vết trước khi gửi đi đâu cũng chỉ mất vài giây.
- **Nhật Ký** — Tệp vừa tải hoặc vừa xuất xong không cần phải lọ mọ mở thư mục tìm lại, đẩy thẳng sang góc khác làm tiếp cho liền mạch. Đến ngày công cụ lõi cũ kỹ lỗi thời thì ghé **Cài đặt → Chuyên sâu**, bấm cập nhật một cái là lại mới tinh.

---

### ⚠️ Đôi điều cần lưu ý

- **Windows SmartScreen**: Lần đầu khởi chạy, Windows có thể cảnh báo do ứng dụng chưa được ký số. Nếu tải từ nguồn phát hành chính thức và đã xác minh tệp, chọn More info → Run anyway để tiếp tục. Đường vào có chút trở ngại, nhưng chớ vì thế mà quên kiểm tra trước khi bước qua.

- **Thư mục bin**: Đừng tách riêng file .exe rồi mang đi nơi khác. Các công cụ cần thiết đều nằm trong thư mục này. Thiếu chúng, ứng dụng cũng đành bó tay, có muốn làm cũng chẳng có đồ nghề.

- **Lỗi tải media**: Nếu website thay đổi khiến quá trình tải gặp lỗi, hãy thử cập nhật yt-dlp tại Cài đặt → Chuyên sâu trước. Công cụ cũ gặp đường mới, đôi khi lạc lối cũng là chuyện thường.

- **Bản quyền**: Công cụ chỉ hỗ trợ thao tác với nội dung, không quyết định nội dung ấy có được phép sử dụng hay không. Tải xuống và sử dụng thế nào, người dùng tự chịu trách nhiệm.

### 🤝 Công cụ sử dụng

MediaTool không tự làm tất cả. Phía sau giao diện này là những dự án mã nguồn mở đã đảm nhiệm phần việc của chúng từ trước

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) — tải media
- [FFmpeg](https://ffmpeg.org) — chuyển đổi, nén
- [ExifTool](https://exiftool.org) — đọc/ghi metadata

<sub>*Có người dựng công cụ, có người kết nối chúng lại, mỗi bên một việc. Xin gửi lời cảm ơn đến các tác giả và cộng đồng đã tạo nên những dự án ấy.*</sub>

---

<div align="center">

*Vạn pháp quy nguyên thành một mối,*<br>
*Thuận dòng vô vi, vạn sự thông.*

┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄

<sub>Nếu thấy dự án có chút hữu ích, đạo hữu có thể để lại một ⭐ Star. Một ngôi sao chẳng làm thay đổi càn khôn, nhưng đủ khiến người viết có thêm chút vui vẻ để tiếp tục.</sub>

<br>

[![Facebook](https://img.shields.io/badge/Facebook-Lapho001-1877F2?style=flat-square&logo=facebook&logoColor=white)](https://www.facebook.com/Lapho001)
&nbsp;&nbsp;
[![Email](https://img.shields.io/badge/Gmail-Lapho0012%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:Lapho0012@gmail.com)

<br>

*Made with simplicity. Edited by Lạp Hộ.*

</div>
