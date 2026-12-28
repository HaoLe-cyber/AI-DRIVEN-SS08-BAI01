Spec: docs/specs/task-search-filter.md

# Plan: tìm kiếm và lọc danh sách việc (`GET /tasks`)

Tài liệu này chia việc thực hiện spec `docs/specs/task-search-filter.md` thành 6 task nhỏ, tuần tự, tuân thủ quy ước trong `AGENTS.md` và bộ kiểm tên `scripts/check-names.js`.

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm `normalizeSearchText` vào `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không có (dùng lại hàm `cleanTitle` sẵn có trong `src/utils/input.js`).
- Produces: Hàm `normalizeSearchText(text)` xuất trong `module.exports` của `src/utils/input.js`. Nhận đầu vào bất kỳ; trả về `null` nếu không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng thừa; ngược lại trả về chuỗi chữ thường, bỏ khoảng trắng thừa đầu/cuối/giữa, bỏ dấu tiếng Việt và đổi `đ`/`Đ` thành `d`.

**Các bước:**
1. Mở `src/utils/input.js`, giữ nguyên các hàm `parseId`, `cleanTitle`, `parseFlag` hiện có.
2. Viết hàm `normalizeSearchText(text)`:
   - Gọi `cleanTitle(text)` để kiểm tra kiểu chuỗi và gộp khoảng trắng thừa đầu, cuối, giữa; nếu kết quả là `null` thì trả về `null`.
   - Chuyển sang chữ thường bằng `.toLowerCase()`, đổi `đ` thành `d` (`.replace(/đ/g, 'd')`), tách dấu bằng `.normalize('NFD')` và xóa các dấu kết hợp bằng `.replace(/[\u0300-\u036f]/g, '')`.
3. Thêm `normalizeSearchText` vào `module.exports` của `src/utils/input.js`.

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(JSON.stringify([normalizeSearchText('  ĐĂNG   nhập '), normalizeSearchText('Đặt phòng'), normalizeSearchText('   ')]))"`
Expected: In ra đúng chuỗi `["dang nhap","dat phong",null]`.

### Task 2: Tạo `src/utils/task-filter.js` phân tích tham số truy vấn và lọc việc

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: Task 1 (`normalizeSearchText` từ `src/utils/input.js`), cùng với `parseId`, `parseFlag` trong `src/utils/input.js` và `isValidDate`, `daysBetween` trong `src/utils/date.js`.
- Produces: Hai hàm `parseTaskQuery(query)` và `filterTasks(tasks, filters)` xuất từ `src/utils/task-filter.js`:
  - `parseTaskQuery(query)` nhận `URLSearchParams`, trả về `{ filters }` (gồm `q`, `done`, `assigneeId`, `dueFrom`, `dueTo`) khi hợp lệ hoặc `{ error }` (chuỗi thông báo tiếng Việt) khi vi phạm.
  - `filterTasks(tasks, filters)` nhận mảng việc và đối tượng `filters`, trả về mảng mới gồm các việc thỏa mãn tất cả bộ lọc đang bật và giữ nguyên thứ tự gốc.

**Các bước:**
1. Tạo tệp `src/utils/task-filter.js` (tên tệp chữ thường nối gạch ngang để đạt `scripts/check-names.js`), nạp `normalizeSearchText`, `parseId`, `parseFlag` từ `./input` và `isValidDate`, `daysBetween` từ `./date`.
2. Khai báo tập tham số hợp lệ `ALLOWED_PARAMS = new Set(['q', 'done', 'assignee_id', 'due_from', 'due_to'])`.
3. Trong `parseTaskQuery(query)`:
   - Khởi tạo `const filters = { q: null }`.
   - Duyệt `query.keys()`; nếu có khóa không thuộc `ALLOWED_PARAMS`, trả về ``{ error: `Tham số không được hỗ trợ: ${key}.` }``.
   - Nếu có `q`: gán `filters.q = normalizeSearchText(query.get('q'))` (`q=` hoặc toàn khoảng trắng cho `null`, không báo lỗi).
   - Nếu có `done`: gọi `parseFlag(query.get('done'))`; nếu `undefined` (kể cả `done=`), trả về `{ error: 'Tham số done chỉ nhận true hoặc false.' }`.
   - Nếu có `assignee_id`: gọi `parseId(query.get('assignee_id'))`; nếu `null` (kể cả `assignee_id=`, `0`, số âm, chữ), trả về `{ error: 'Tham số assignee_id phải là số nguyên dương.' }`.
   - Nếu có `due_from`: gọi `isValidDate(query.get('due_from'))`; nếu `false`, trả về `{ error: 'Tham số due_from phải là ngày có thật, dạng YYYY-MM-DD.' }`.
   - Nếu có `due_to`: gọi `isValidDate(query.get('due_to'))`; nếu `false`, trả về `{ error: 'Tham số due_to phải là ngày có thật, dạng YYYY-MM-DD.' }`.
   - Nếu có cả `dueFrom` và `dueTo` mà `daysBetween(dueFrom, dueTo) < 0`, trả về `{ error: 'due_from không được sau due_to.' }`.
4. Trong `filterTasks(tasks, filters)`:
   - Lọc từng việc `task` theo điều kiện AND:
     - Nếu `typeof filters.q === 'string' && filters.q !== ''`: kiểm tra `(normalizeSearchText(task.title) || '').includes(filters.q)`.
     - Nếu `filters.done !== undefined`: kiểm tra `task.done === filters.done`.
     - Nếu `filters.assigneeId !== undefined`: kiểm tra `task.assignee_id === filters.assigneeId`.
     - Nếu `filters.dueFrom !== undefined` hoặc `filters.dueTo !== undefined`: loại bỏ việc có `task.due_date === null`, sau đó kiểm tra `task.due_date >= filters.dueFrom` (nếu có) và `task.due_date <= filters.dueTo` (nếu có).

Run: `node -e "const { parseTaskQuery, filterTasks } = require('./src/utils/task-filter'); const tasks = require('./data/tasks.json'); console.log(JSON.stringify({ unknown: parseTaskQuery(new URLSearchParams('assignee=3')), reversed: parseTaskQuery(new URLSearchParams('due_from=2026-12-14&due_to=2026-12-10')), ids: filterTasks(tasks, parseTaskQuery(new URLSearchParams('q=bao cao&assignee_id=2&done=false')).filters).map(t => t.id) }))"`
Expected: In ra đúng JSON `{"unknown":{"error":"Tham số không được hỗ trợ: assignee."},"reversed":{"error":"due_from không được sau due_to."},"ids":[3]}`.

### Task 3: Nối tìm kiếm và lọc vào `handleListTasks` trong `src/routes/tasks.js`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 2 (`parseTaskQuery` và `filterTasks` từ `src/utils/task-filter.js`).
- Produces: Route `GET /tasks` (`handleListTasks`) xử lý đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`; trả HTTP 200 với mảng việc khớp hoặc HTTP 400 với mã `INVALID_QUERY` qua `sendError` khi tham số sai.

**Các bước:**
1. Mở `src/routes/tasks.js`, nạp `parseTaskQuery` và `filterTasks` từ `../utils/task-filter`.
2. Cập nhật `handleListTasks(req, res, params, query)`:
   - Gọi `const parsed = parseTaskQuery(query)`.
   - Nếu `parsed.error` có giá trị, gọi `return sendError(res, 400, 'INVALID_QUERY', parsed.error)`.
   - Đọc danh sách và lọc một lần bằng `const tasks = filterTasks(readTasks(), parsed.filters)`, rồi trả về `sendJson(res, 200, tasks)`.
3. Giữ nguyên `module.exports` chỉ xuất 4 hàm xử lý route `handleListTasks`, `handleGetTask`, `handleCreateTask`, `handleCompleteTask` (không xuất thêm hàm phụ từ `src/routes/tasks.js`).

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập" && node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập" && node scripts/try-request.js GET "/tasks?q=dang nhap" && node scripts/try-request.js GET "/tasks?q=dat phong" && node scripts/try-request.js GET "/tasks?q=  đăng   nhập " && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: Cả 7 lệnh đều trả `HTTP 200`: `q=đăng nhập`, `q=ĐĂNG Nhập`, `q=dang nhap`, `q=  đăng   nhập ` trả mảng gồm việc `#1` và `#5`; `q=dat phong` trả mảng gồm việc `#4`; `q=` trả đủ 6 việc `#1` đến `#6`; `q=thanh toán` trả `[]`.

### Task 4: Cập nhật tài liệu hợp đồng `GET /tasks` trong `docs/api.md`

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 3 (5 tham số truy vấn `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY` trên `GET /tasks`).
- Produces: Dòng `GET /tasks` trong bảng của `docs/api.md` mô tả đầy đủ 5 tham số query và mã lỗi `400 INVALID_QUERY`.

**Các bước:**
1. Mở `docs/api.md`.
2. Cập nhật duy nhất dòng bảng của `GET /tasks` ở cột `Trả về` để liệt kê rõ các tham số tùy chọn: `q` (tìm một phần tên việc, không phân biệt hoa thường/dấu/`đ`, rỗng là không tìm), `done` (`true`/`false`), `assignee_id` (số nguyên dương), `due_from` và `due_to` (`YYYY-MM-DD`, tính cả hai đầu, bỏ việc chưa có hạn), đồng thời giữ cột `Lỗi` là `400 \`INVALID_QUERY\``.

Run: `node -e "const fs = require('node:fs'); const line = fs.readFileSync('docs/api.md', 'utf8').split(/\r?\n/).find(l => l.startsWith('| GET | \`/tasks\`')); console.log(line);"`
Expected: In ra dòng `| GET | \`/tasks\` | ...` chứa đủ 5 tên tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và `400 \`INVALID_QUERY\``.

### Task 5: Tạo `test/task-search-filter.test.js` kiểm tra tìm kiếm và bộ lọc kết hợp

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: Task 3 (hành vi endpoint `GET /tasks`) và Task 4 (hợp đồng các tham số trong `docs/api.md`).
- Produces: Tệp `test/task-search-filter.test.js` sử dụng `startApp` từ `test/test-helpers.js` với các ca test tự động cho tìm kiếm theo `q` và lọc theo `assignee_id`, `done`, `due_from`, `due_to`, tổ hợp điều kiện, `assignee_id` không có trong nhóm.

**Các bước:**
1. Tạo tệp `test/task-search-filter.test.js`, nạp `node:test`, `node:assert/strict` và `startApp` từ `./test-helpers` (không sửa các tệp test sẵn có).
2. Khai báo bộ dữ liệu mẫu cố định gồm các việc có dấu tiếng Việt, chữ `Đ`/`đ`, có hạn và `due_date: null`, các `assignee_id` và `done: true`/`false` khác nhau.
3. Viết các ca `test(...)` kiểm tra HTTP 200 và danh sách `id` trả về cho:
   - Tìm một phần tên, không phân biệt hoa thường, bỏ dấu, `đ` thành `d`, khoảng trắng thừa ở đầu/cuối/giữa, `q=` rỗng trả đủ danh sách, không khớp trả `[]`.
   - Lọc theo `assignee_id`, kết hợp `assignee_id` + `done`, kết hợp `q` + `assignee_id` + `done`, khoảng `due_from`..`due_to` tính cả hai đầu và bỏ việc `due_date: null`, chỉ truyền một đầu `due_to` hoặc `due_from`, `assignee_id` không thuộc danh sách thành viên trả `[]`.

Run: `npm test && node scripts/try-request.js GET "/tasks?assignee_id=3" && node scripts/try-request.js GET "/tasks?assignee_id=3&done=false" && node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_to=2026-12-31" && node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: `npm test` chạy qua toàn bộ test với 0 lỗi; 6 lệnh `try-request.js` đều trả `HTTP 200` với các việc theo đúng thứ tự: `assignee_id=3` ra `#1, #5`; `assignee_id=3&done=false` ra `#5`; `q=bao cao&assignee_id=2&done=false` ra `#3`; `due_from=2026-12-10&due_to=2026-12-14` ra `#2, #3, #5`; `due_to=2026-12-31` ra `#1, #2, #3, #5, #6`; `assignee_id=9` ra `[]`.

### Task 6: Bổ sung test lỗi tham số và test hồi quy trong `test/task-search-filter.test.js`

**Files:**
- Modify: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: Task 3 (`handleListTasks` trả `400 INVALID_QUERY` khi tham số sai hoặc lạ) và Task 5 (tệp `test/task-search-filter.test.js` đã tạo).
- Produces: Tệp `test/task-search-filter.test.js` hoàn chỉnh, bao phủ thêm các trường hợp lỗi `400 INVALID_QUERY` và giữ nguyên hành vi cũ của `GET /tasks`; dừng lại để Nam đọc diff và tự commit (không tự commit theo `AGENTS.md`).

**Các bước:**
1. Mở `test/task-search-filter.test.js`, bổ sung ca `test(...)` kiểm tra HTTP 400 và `body.error.code === 'INVALID_QUERY'` cho từng lỗi:
   - `assignee_id=abc`, `assignee_id=0`, `assignee_id=`
   - `done=`, `done=maybe`
   - `due_from=2026-02-30`, `due_to=2026-02-30`, `due_from=`, `due_to=`
   - `due_from=2026-12-14&due_to=2026-12-10`
   - Tham số lạ không hỗ trợ như `assignee=3`
2. Bổ sung kiểm tra hồi quy `GET /tasks` không tham số trả về HTTP 200 đủ toàn bộ danh sách theo đúng thứ tự `id`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc" && node scripts/try-request.js GET "/tasks?due_from=2026-02-30" && node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?assignee_id=" && node scripts/try-request.js GET "/tasks?assignee=3" && node scripts/try-request.js GET /tasks && node scripts/try-request.js GET "/tasks?done=maybe" && npm run check && git status --short data/`
Expected: 5 lệnh lỗi đầu (`assignee_id=abc`, `due_from=2026-02-30`, `due_from=2026-12-14&due_to=2026-12-10`, `assignee_id=`, `assignee=3`) và `GET "/tasks?done=maybe"` đều trả `HTTP 400` với `"code": "INVALID_QUERY"`; `GET /tasks` trả `HTTP 200` đủ 6 việc `#1` đến `#6`; `npm run check` in ra `Kiểm tên: 0 lỗi.` và tất cả test trong `test/` đều pass (0 fail); `git status --short data/` không in dòng nào.
