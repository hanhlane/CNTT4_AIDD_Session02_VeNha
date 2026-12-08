# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `5d52320` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thay thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `node -e` với `' Done '` ra `T3`, không truyền/`null`/`123` trả mảng mới 6 việc, `done: 'false'` và `done: 1` là chưa xong |
| 2 | B | `b857cad` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thay thân hàm `countOverdueByAssignee` ở `src/report.js`; 2 test phần B, 3 test phần A và 4 test cũ qua; thử `node -e` lúc `00:30` ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, `now` không hợp lệ ném lỗi `Thời điểm không hợp lệ`, tên thừa khoảng trắng và `done: 'false'` xử lý đúng |
| 3 | C | `b3ae2e1` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thay thân hàm `renameTask` ở `src/tasks.js`, giữ nguyên `tasks` và `markDone`; 3 test phần C và các phần trước đều qua; thử `node -e` với `'   '`, `null`, `123`, chuỗi 60 và 61 ký tự, mã `T99` và kiểm tra danh sách gốc không đổi |
| - | D | `c1af65c` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js`; toàn bộ 14/14 test qua; thử `node -e` với `'ACTIVE'`, `'  Done  '`, không truyền/`null`/`123`, mảng rỗng và dữ liệu bẩn `done: 'false'`, `done: 1` đều đúng định dạng |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong `src/filters.js`, không sửa các hàm hay tệp khác.
Quy tắc:
- Việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, thiếu `done`, `'false'`, `1`) là chưa xong.
- `status` bỏ khoảng trắng hai đầu, không phân biệt hoa thường: `'done'` lấy việc đã xong, `'active'` lấy việc chưa xong, `'all'` hoặc mọi giá trị khác (kể cả không truyền, `null`, số) lấy mọi việc, không báo lỗi.
- Luôn trả mảng mới, giữ nguyên thứ tự và không làm thay đổi danh sách hay phần tử truyền vào.

### Lượt 2

Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong `src/report.js`, không sửa các tệp khác.
Quy tắc:
- Nếu `now` không phải đối tượng `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`.
- Xác định ngày hôm nay theo giờ máy từ `now` (`getFullYear`, `getMonth`, `getDate`, định dạng `YYYY-MM-DD`) để đúng ở mọi múi giờ.
- Việc quá hạn là việc chưa xong (`done !== true`, tức `'false'`, `1`, thiếu `done` đều là chưa xong), có `due` dạng `YYYY-MM-DD` nhỏ hơn ngày hôm nay; hạn đúng hôm nay hoặc hạn trống (`null`, rỗng, thiếu `due`) không tính.
- Tên người phụ trách bỏ khoảng trắng hai đầu; nếu trống hoặc không có (`null`, rỗng, thiếu `assignee`) thì ghi `'Chưa giao'`.
- Chỉ trả về người có ít nhất 1 việc quá hạn; không có ai trả `{}`; không làm thay đổi dữ liệu đầu vào.

### Lượt 3

Chỉ sửa hàm `renameTask(list, id, newTitle)` trong `src/tasks.js`, không sửa `tasks`, `markDone` hay tệp khác.
Quy tắc:
- Nếu `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`.
- Nếu dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu thì ném `Error('Tiêu đề tối đa 60 ký tự')`.
- Nếu không có việc mang mã `id` trong `list` thì ném `Error('Không có việc ' + id)`.
- Trả danh sách mới với việc có mã `id` mang tiêu đề đã bỏ khoảng trắng hai đầu, giữ nguyên mọi trường khác và các việc khác; không làm thay đổi danh sách gốc kể cả khi có lỗi.
