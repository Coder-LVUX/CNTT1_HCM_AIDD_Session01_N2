# Bài N2 — "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### Trước khi sửa
`package.json` cấu hình `"test": "node --test test/*.spec.js"`, không khớp với 3 tệp test hiện có (`filters.test.js`, `render.test.js`, `tasks.test.js`).

```text
> test
> node --test test/*.spec.js

ℹ tests 0
ℹ suites 0
ℹ pass 0
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 17.114
```

- Tóm tắt: `# tests 0`, `# pass 0`, `# fail 0`.

### Sau lần sửa 1 (sửa `package.json`: đổi `test/*.spec.js` thành `test/*.test.js`)
Lệnh `npm test` đã tìm và chạy đủ 4 test trong 3 tệp `test/*.test.js`, phát hiện lỗi thực sự trong `src/render.js` (hàm `renderTitle(tasks, now)` gọi `overdue(tasks)` thiếu tham số `now`).

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.6214ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.213ms)
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.6808ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.4776ms)
ℹ tests 4
ℹ suites 0
ℹ pass 3
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 116.5734

✖ failing tests:

test at test\render.test.js:5:1
✖ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.6808ms)
  TypeError: Cannot read properties of undefined (reading 'getFullYear')
      at todayLocal (C:\Users\ASUS\Documents\Rekkei\AI Driven\N2\N2\starter\todo-app\src\filters.js:2:17)
      at overdue (C:\Users\ASUS\Documents\Rekkei\AI Driven\N2\N2\starter\todo-app\src\filters.js:8:17)
      at renderTitle (C:\Users\ASUS\Documents\Rekkei\AI Driven\N2\N2\starter\todo-app\src\render.js:3:13)
```

- Tóm tắt: `# tests 4`, `# pass 3`, `# fail 1`.

### Sau lần sửa 2 (sửa `src/render.js`: truyền `now` vào `overdue(tasks, now)`)

```text
> test
> node --test test/*.test.js

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.2773ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.3019ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (2.925ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (1.4689ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 614.6416
```

- Tóm tắt: `# tests 4`, `# pass 4`, `# fail 0`.

---

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

1. **Đúng về mặt chữ:** Khi chạy `npm test` ban đầu, kết quả thực sự là `fail 0` và tiến trình thoát với mã `0`, nên nói "không có test nào lỗi" không sai sự thật.
2. **Không đủ để nhận (nghiệm thu):**
   - **Chưa có test nào được chạy (`tests 0`):** Lệnh test dùng pattern `test/*.spec.js` trong khi các tệp test của dự án đặt tên `*.test.js`, nên bộ chạy test không chạy bất kỳ test nào trong 4 test sẵn có. Khi `tests 0`, việc `fail 0` không chứng minh được mã nguồn hoạt động đúng (thực tế `src/render.js` đang bị `TypeError` vì thiếu tham số `now` khi gọi `overdue(tasks)`).
   - **Thiếu bước kiểm tra số test đã chạy trước số lỗi:** Trong vòng lặp làm việc với agent (Lesson 02), chặng kiểm tra bắt buộc phải xem tổng số test đã chạy (`tests`) và đối chiếu với số test kỳ vọng của dự án (3 tệp, 4 test) trước khi nhìn `fail 0`. Nếu chỉ nghe kết luận "không có test nào lỗi" mà không kiểm tra `tests 4` và `pass 4`, người nhận sẽ bỏ sót lỗi thật.
