# Bài 3: Nhật ký tái hiện, sửa và chống quay lại

- Họ tên: Mai Huy
- Lớp: CNTT1
- Phiên bản Node (`node --version`): v22.18.0

Mức AI: AI-0 (không hỏi agent ở cả bốn bước).

Mỗi bước một dòng. Cột "Lệnh" ghi lệnh đã chạy (trong dấu backtick); cột cuối chép kết quả đọc được (dòng tổng kết, số tiền, dòng lỗi).

| Bước | Việc đã làm | Lệnh | Kết quả đọc được |
|---|---|---|---|
| 1. Giả thuyết | Chạy lệnh chị Ba và thử khoảng kết thúc 14/12 có đơn trả buổi sáng; đọc `src/routes/report.js:14` và nêu giả thuyết mã so `returned_at` dạng datetime với `to` dạng ngày bằng `<= ?` nên loại mọi đơn ngày cuối | `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-15"` | Ra 156000đ với 2 đơn (6, 7), thiếu đơn 8, 9; khoảng `from=2026-12-14&to=2026-12-14` ra 0 đơn dù đơn 6 trả 09:05 |
| 2. Tái hiện | Chép template thành `test/revenue-last-day.test.js`, đếm tay từ dữ liệu mẫu được các đơn [6, 7, 8, 9] tổng 382000, chạy lệnh red rồi commit test trước khi sửa | `node ../check.mjs red test/revenue-last-day.test.js` | tests 1, pass 0, fail 1; AssertionError, Đỏ đúng lý do; đã commit Tái hiện b9568fe |
| 3. Sửa đúng gốc | Sửa đúng một dòng ở `src/routes/report.js`: đổi điều kiện cuối thành `returned_at < date(?, '+1 day')`, không sửa test, kiểm diff chỉ một tệp | `npm test` và `git diff --stat` | tests 10, pass 10, fail 0; git diff --stat chỉ 1 tệp src/routes/report.js, 1 dòng thêm 1 dòng bớt |
| 4. Chống quay lại | Cất bản sửa bằng git stash rồi chạy riêng test tái hiện (phải đỏ), lấy bản sửa lại bằng git stash pop rồi chạy lại (phải xanh) | `git stash push -- src/routes/report.js` rồi `node --test test/revenue-last-day.test.js`, sau đó `git stash pop` | Khi cất bản sửa: tests 1, fail 1 (đỏ); sau khi pop: tests 1, pass 1, fail 0 (xanh) |

- Lời đoán "giờ quốc tế" của anh thợ đúng hay sai, lệnh nào cho thấy: Sai, lệnh `node scripts/try-api.js GET "/reports/revenue?from=2026-12-14&to=2026-12-14"` ra 0 đơn dù đơn 6 trả lúc 09:05 buổi sáng ngày 14/12, nên không phải chỉ đơn buổi tối bị tính sang hôm sau.
- Mã hai commit của em (`git log --oneline -2`): aecc98e Sửa lỗi: dùng returned_at < date(to, '+1 day') để tính cả ngày cuối; b9568fe Tái hiện: báo cáo doanh thu thiếu đơn trả trong ngày cuối
