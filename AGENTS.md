# Quy ước dự án device-api

## Lệnh
- `npm start`: chạy API ở cổng 3000 (xem thiết bị tại http://localhost:3000/devices).
- `npm test`: chạy toàn bộ bộ test của dự án.
- `npm run check`: chạy kiểm đầy đủ của nhóm (chạy test và kiểm quy ước đặt tên).
- `node scripts/check_names.js`: chạy riêng bước kiểm tên tệp, đường dẫn route và tên hàm xử lý.

## Cấu trúc thư mục
- `src/server.js`: khởi tạo máy chủ HTTP (`createServer`) và bảng khai báo `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi tệp dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm dùng chung xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON thống nhất (`reply`, `replyError`, `readBody`).
- `data/devices.json`: tệp dữ liệu sổ mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: script tự động kiểm tên tệp, đường dẫn route và tên hàm xử lý.
- `test/start_server.js`: hàm `startServer` chép dữ liệu ra thư mục tạm và mở API cho các tệp test (`test/devices.test.js`, `test/text.test.js`).

## Quy ước code
- Tên tệp (kể cả tệp test) dùng chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`; không dùng camelCase hay dấu gạch ngang.
- Đường dẫn route API dùng chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js` (đặt đường dẫn cố định trước đường dẫn có `:code`).
- Chuẩn hóa mã, xếp mã và so tên người phải dùng sẵn `normalizeCode`, `compareCode` (`LT-2` trước `LT-10`), `sameName` trong `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Trả kết quả thành công qua `reply` (`{ "ok": true, "data": ... }`) và trả lỗi qua `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.
- Khi viết test API, mở máy chủ qua `startServer` ở `test/start_server.js` để chạy trên bản sao dữ liệu tạm.

## Không được làm
- Không sửa tay hay để mã hoặc test ghi vào `data/devices.json`: đây là sổ mượn thiết bị thật của nhóm.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: đây là luật kiểm tên chung của nhóm, sai tên thì sửa tên.
- Không cài thêm gói npm (không chạy `npm install`): dự án viết bằng Node thuần (`node:http`), không dùng gói ngoài.
- Không tự commit: Nam cần đọc diff kiểm tra rồi mới commit.
