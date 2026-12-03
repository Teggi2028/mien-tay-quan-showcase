# Miền Tây Quán 🍜

**Game nấu ăn co-op online trên trình duyệt, chủ đề quán ăn miền Tây.** 1–5 người, mỗi người một máy, cùng chạy bếp: lấy nguyên liệu, thái, nấu, bày tô và giao cho khách trước khi hết giờ.

![Hai người cùng nấu trong quán hủ tiếu](images/02-dang-nau.png)

## Chơi thử

**👉 https://mien-tay-quan.onrender.com**

> Máy chủ dùng gói miễn phí nên tự "ngủ" khi không có ai vào. **Lần đầu mở có thể phải chờ khoảng 1 phút.**
> Muốn chơi cùng bạn: bấm ô **+ Mời bạn**, gửi link phòng cho người kia.

<!-- Video gameplay: dán link YouTube (Không công khai) vào đây khi quay xong -->

| | |
|---|---|
| ![Màn hình chính, 2 người trong nhóm](images/01-man-hinh-chinh.png) | ![Bản đồ chiến dịch](images/03-chien-dich.png) |
| Màn hình chính: mời bạn vào quán bằng mã phòng | Chiến dịch 3 vùng, mỗi bến dạy một điều mới |
| ![Thẻ giới thiệu bến](images/04-the-hom-nay-hoc.png) | ![Thẻ điều may, điều xui](images/05-buff-debuff.png) |
| Đầu mỗi bến: hôm nay học gì, mục tiêu theo số người | Mỗi ván quay ngẫu nhiên 1 điều may + 1 điều xui |

## Game có gì

- **Co-op online thật:** chơi chung qua mạng, tối đa 5 người; mời bạn bằng mã phòng 4 ký tự hoặc link.
- **Chiến dịch 22 bến qua 3 vùng** (Quán hủ tiếu → Lề đường → Nhà bè), đi từ dễ tới khó, 1–3 sao mỗi bến.
- **Quán ngẫu nhiên:** mỗi ván một bếp mới (món, vị trí thùng nguyên liệu, nồi, thớt), luôn đảm bảo chơi được.
- **Sự kiện và cơ chế theo vùng:** cúp điện, mưa, xe máy chạy ngang, khách mua mang về, rửa chén, quăng nguyên liệu cho bạn bắt.
- **Pixel art, nhạc và tiếng động** đều làm riêng cho game.

## Phần kỹ thuật đáng chú ý

| Vấn đề | Cách giải quyết |
|---|---|
| Nhiều người chơi chung mà không ai gian lận được | Máy chủ **Colyseus** làm trọng tài: luật chơi chạy trên máy chủ 20 lần/giây, kiểm tra lại mọi dữ liệu trình duyệt gửi lên |
| Mạng chậm thì nhân vật bị giật | **Client-side prediction**: máy mình tự cho nhân vật đi trước, rồi khớp lại theo máy chủ |
| Một bộ luật dùng cho cả máy chủ, trình duyệt và test | Luật chơi viết bằng JavaScript thuần (không phụ thuộc engine đồ hoạ), dùng chung ở cả 3 nơi |
| Bếp sinh ngẫu nhiên có thể bị kẹt (đồ nằm chỗ không ai tới được) | Ghép bếp từ các mảnh, dùng **BFS** kiểm tra mọi ô đều đi tới được, rồi chấm điểm cân bằng (2 nửa bếp đều nhau, đồ không dồn một chỗ) |
| Đặt độ khó và mốc sao sao cho hợp lý | Viết **bot chơi thử** chạy luật thật, đo 1–5 người ở mọi bến, rồi sinh tự động bảng độ khó. Chơi nhóm được giảm mốc sao 5% cho mỗi người thêm vào, vì bot phối hợp hoàn hảo hơn người thật |
| Điều khiển bằng chuột | Bấm vào sàn thì tìm đường bằng BFS; chuột chỉ giả lập phím nên phần mạng không phải sửa gì |
| Nhạc mà không dùng file âm thanh | ~40 bài nhạc ngũ cung **tổng hợp bằng Web Audio** (đàn tranh dùng thuật toán Karplus-Strong, đàn bầu, sáo trúc...), nhạc tự đổi theo diễn biến ván |
| Lưu tiến độ người chơi | Tài khoản tên + mật khẩu hoặc Google, lưu trên PostgreSQL; máy chủ không tin tiến độ trình duyệt gửi lên |

## Quy mô

- Khoảng **30.000 dòng JavaScript**, **247 commit**, làm theo **22 giai đoạn**, mỗi giai đoạn có tài liệu kế hoạch riêng.
- **400 test tự động** (luật chơi, dự đoán di chuyển, máy chủ chạy với client thật, kho tài khoản).
- Deploy lên **Render**: push lên nhánh `main` là tự build và cập nhật.

## Mình làm việc với AI thế nào

Dự án dùng AI coding tool (Claude Code) xuyên suốt. Vai trò của mình:

- **Thiết kế và quyết định:** chọn chủ đề, cơ chế, cách cân bằng; vẽ tay bản phác giao diện để AI làm theo.
- **Chia việc theo giai đoạn:** mỗi giai đoạn có tài liệu kế hoạch và các điểm cần chốt trước khi làm.
- **Kiểm tra kết quả:** chạy test, chơi thử nhiều người, gom góp ý của người chơi thử để sửa ở giai đoạn sau.
- **Đo thay vì đoán:** dùng bot chơi thử để chỉnh số (thời gian ván, mốc sao) thay vì chỉnh bằng cảm giác.

## Công nghệ

Phaser 4 · Vite · Colyseus 0.18 · Node.js 22 · PostgreSQL (Neon) · Web Audio API · node:test · Render

---

*Source code để Private. Mình sẵn sàng cho xem code và giải thích chi tiết khi phỏng vấn.*
