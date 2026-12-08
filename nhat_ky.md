# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 6f3cc7b | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js` (+8/-1); 3 test phần A và 4 test cũ qua; thử `filterByStatus(tasks, ' Done ')` ra `['T3']`, `filterByStatus(bad, 'active')` giữ việc `done: 'false'` và `done: 1`, trả mảng mới. |
| 2 | B | 0823f87 | Hỏi trước (Manual) | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa thân hàm `countOverdueByAssignee` trong `src/report.js` (+18/-1); 2 test phần B qua; thử `new Date(2026, 11, 8, 0, 30)` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, dữ liệu bẩn `done: 'false'` và `assignee: '   '` ra `{ An: 1, 'Chưa giao': 1 }`, `new Date('bad')` ném lỗi `Thời điểm không hợp lệ`. |
| 3 | C | 6bb2552 | Hỏi trước (Manual) | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js` (+14/-1); 3 test phần C qua; thử `'   '` và `null` ném `Tiêu đề phải là chuỗi khác rỗng`, chuỗi 61 ký tự ném `Tiêu đề tối đa 60 ký tự`, `T9` ném `Không có việc T9`, 60 ký tự có khoảng trắng hai đầu được trim đúng. |
| - | D | 185e441 | Không dùng agent | src/tabs.js | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js` (+16/-1); toàn bộ 14/14 test qua; thử `renderTabs(tasks, 'ACTIVE')` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `null` chọn `Tất cả`, `done: 'false'` tính vào `Đang làm`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa tệp `src/filters.js`, cài đặt hàm `filterByStatus(tasks, status)` theo quy ước: việc xong khi và chỉ khi `done === true`; `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường (`all`, `active`, `done`), giá trị khác (kể cả không truyền, `null`, số) thì trả mọi việc không báo lỗi; luôn trả mảng mới giữ nguyên thứ tự và không làm đổi danh sách hay từng việc truyền vào.

### Lượt 2
Chỉ sửa tệp `src/report.js`, cài đặt hàm `countOverdueByAssignee(tasks, now)`: kiểm tra `now` là `Date` hợp lệ (không hợp lệ ném `Error('Thời điểm không hợp lệ')`); đếm việc chưa xong (`done !== true`) có hạn `due` (`YYYY-MM-DD`, bỏ qua rỗng/`null`/thiếu) nhỏ hơn ngày của `now` theo giờ máy; tên người bỏ khoảng trắng hai đầu, rỗng/`null`/thiếu ghi `'Chưa giao'`; chỉ trả người có ít nhất 1 việc quá hạn, không ai trả `{}`.

### Lượt 3
Chỉ sửa tệp `src/tasks.js`, cài đặt hàm `renameTask(list, id, newTitle)`: không đổi `list` hay phần tử gốc; kiểm tra `newTitle` là chuỗi khác rỗng sau khi bỏ khoảng trắng hai đầu (lỗi `'Tiêu đề phải là chuỗi khác rỗng'`), tối đa 60 ký tự sau khi trim (lỗi `'Tiêu đề tối đa 60 ký tự'`), tồn tại việc mã `id` (lỗi `'Không có việc ' + id`); trả mảng mới với tiêu đề đã trim cho việc khớp `id`.
