# Thiết kế RESTful API — Quản lý Công việc & Người dùng (Task / User)

> **Bài tập:** Thiết kế kiến trúc RESTful và Quy tắc đặt tên
> **Sinh viên:** Hoàng Gia Bảo — MSSV 0002568 — Lớp 68PM2
> **Nền tảng:** Spring Boot (Java 21) · Base URL: `http://localhost:8080/api`

---

## 1. Mục tiêu

- Dùng `@PostMapping` + `@RequestBody` để nhận dữ liệu JSON từ client.
- Liên kết hai thực thể `Task` ↔ `User` thông qua **ID (khóa ngoại logic)**.
- Thực hành **Validation** cơ bản khi tạo/cập nhật dữ liệu.

---

## 2. Quy tắc đặt tên & nguyên tắc thiết kế

| Nguyên tắc | Áp dụng | Ví dụ |
|---|---|---|
| **Danh từ số nhiều** cho tài nguyên | Không dùng động từ trong URL | `/tasks` ✅ · `/getAllTasks` ❌ |
| **Xác định 1 bản ghi** → đặt ID trên đường dẫn (path) | `@PathVariable` | `/tasks/5` |
| **Lọc / tìm kiếm** → dùng query parameter | `@RequestParam` | `/tasks?priority=high` |
| **Quan hệ cha–con** → lồng tài nguyên (nested) | Thể hiện "của ai" | `/users/1/tasks` |
| **HTTP Method thể hiện hành động**, không nhét vào URL | GET/POST/PATCH/DELETE | Xem bảng dưới |
| Đường dẫn viết **thường**, phân tách bằng `-` nếu cần | | `/api/tasks` |

**Ngữ nghĩa của các Method dùng trong bài:**

| Method | Ý nghĩa | An toàn (safe) | Bất biến (idempotent) |
|---|---|:---:|:---:|
| `GET` | Đọc / lấy dữ liệu | ✅ | ✅ |
| `POST` | Tạo mới bản ghi (gửi kèm body) | ❌ | ❌ |
| `PATCH` | Cập nhật **một phần** (1 vài trường) | ❌ | ✅ |
| `PUT` | Thay thế **toàn bộ** bản ghi | ❌ | ✅ |
| `DELETE` | Xóa bản ghi | ❌ | ✅ |

> **Lưu ý:** Bài yêu cầu "cập nhật *trạng thái*" và "cập nhật *vai trò*" — tức chỉ đổi **một trường** → dùng **`PATCH`** (partial update) là chuẩn nhất, thay vì `PUT` (vốn dùng để thay cả bản ghi).

---

## 3. Mô hình dữ liệu (Data Model)

### 3.1. `User` — Người dùng

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | Long | Khóa chính (PK), tự sinh | |
| `name` | String | `@NotBlank` | Tên người dùng |
| `email` | String | `@NotBlank`, `@Email` | Duy nhất |
| `role` | enum `Role` | `@NotNull` | `ADMIN`, `MEMBER` |

### 3.2. `Task` — Công việc

| Trường | Kiểu | Ràng buộc | Ghi chú |
|---|---|---|---|
| `id` | Long | Khóa chính (PK), tự sinh | |
| `title` | String | `@NotBlank` | Tên công việc |
| `description` | String | — | Mô tả |
| `priority` | enum `Priority` | `@NotNull` | `LOW`, `MEDIUM`, `HIGH` |
| `status` | enum `Status` | `@NotNull` | `TODO`, `IN_PROGRESS`, `DONE` |
| `userId` | Long | **Khóa ngoại (FK)** → `User.id` | Người được giao việc (assignee). Có thể `null` nếu chưa gán. |

### 3.3. Quan hệ (Foreign Key logic)

```
User (1) ────────< (N) Task
 id                     userId  (FK → User.id)
```

Một `User` có **nhiều** `Task`; mỗi `Task` thuộc về **một** `User`. Việc "gán công việc cho người dùng" chính là **ghi giá trị `userId`** trên `Task`.

---

## 4. Bảng tổng hợp Endpoint

| # (Yêu cầu) | Method | Endpoint | Chức năng |
|:---:|:---:|---|---|
| 1 | `GET` | `/api/tasks` | Lấy toàn bộ công việc |
| 1 | `GET` | `/api/users` | Lấy toàn bộ người dùng |
| 2 | `POST` | `/api/tasks` | Tạo mới công việc |
| 2 | `POST` | `/api/users` | Tạo mới người dùng |
| 3 | `PATCH` | `/api/tasks/{id}` | Cập nhật trạng thái công việc |
| 3 | `PATCH` | `/api/users/{id}` | Cập nhật vai trò người dùng |
| 4 | `DELETE` | `/api/tasks/{id}` | Xóa một công việc |
| 4 | `DELETE` | `/api/users/{id}` | Xóa một người dùng |
| 5 | `GET` | `/api/tasks?priority=high` | Lọc công việc ưu tiên "high" |
| 6 | `GET` | `/api/tasks?priority=high&userId=1` | Lọc "high" + của user id = 1 |
| 7 | `GET` | `/api/users/{id}/tasks` | Toàn bộ công việc của 1 người dùng |
| 8 | `PATCH` | `/api/tasks/{id}` (body `userId`) | Gắn công việc cho người dùng |

---

## 5. Chi tiết từng Endpoint

### Yêu cầu 1 — Lấy toàn bộ danh sách

#### `GET /api/tasks`
Lấy tất cả công việc.

```java
@GetMapping("/api/tasks")
public List<Task> getAllTasks() { ... }
```

**Response `200 OK`**
```json
[
  { "id": 1, "title": "Thiết kế CSDL", "priority": "HIGH", "status": "TODO", "userId": 1 },
  { "id": 2, "title": "Viết API", "priority": "MEDIUM", "status": "IN_PROGRESS", "userId": 2 }
]
```

#### `GET /api/users`
Lấy tất cả người dùng. Response `200 OK` trả về mảng `User`.

---

### Yêu cầu 2 — Tạo mới (dùng `@PostMapping` + `@RequestBody`)

#### `POST /api/tasks`
```java
@PostMapping("/api/tasks")
public ResponseEntity<Task> createTask(@Valid @RequestBody Task task) { ... }
```

**Request body**
```json
{
  "title": "Cấu hình VNPay sandbox",
  "description": "Tích hợp thanh toán Premium",
  "priority": "HIGH",
  "status": "TODO",
  "userId": 1
}
```

**Response `201 Created`** — trả về bản ghi vừa tạo (đã có `id`), kèm header `Location: /api/tasks/3`.

#### `POST /api/users`
Tương tự, body gồm `name`, `email`, `role`. Trả `201 Created`.
```json
{ "name": "Hoàng Gia Bảo", "email": "bao@example.com", "role": "ADMIN" }
```

---

### Yêu cầu 3 — Cập nhật một phần (dùng `PATCH`)

#### `PATCH /api/tasks/{id}` — cập nhật **trạng thái** công việc
```java
@PatchMapping("/api/tasks/{id}")
public Task updateTaskStatus(@PathVariable Long id,
                             @RequestBody Map<String, String> body) { ... }
```
**Request** → `PATCH /api/tasks/2`
```json
{ "status": "DONE" }
```
**Response `200 OK`** — trả về task đã cập nhật.

#### `PATCH /api/users/{id}` — cập nhật **vai trò** người dùng
**Request** → `PATCH /api/users/5`
```json
{ "role": "ADMIN" }
```
**Response `200 OK`**.

> **Biến thể rõ nghĩa hơn (tùy chọn):** có thể tách tài nguyên con
> `PATCH /api/tasks/{id}/status` và `PATCH /api/users/{id}/role`. Cả hai đều hợp lệ; bài này chọn `PATCH` trên chính tài nguyên cho gọn.

---

### Yêu cầu 4 — Xóa

#### `DELETE /api/tasks/{id}`
```java
@DeleteMapping("/api/tasks/{id}")
public ResponseEntity<Void> deleteTask(@PathVariable Long id) { ... }
```
**Response `204 No Content`** (không có body).

#### `DELETE /api/users/{id}`
Tương tự → `204 No Content`. Nếu người dùng còn công việc, tùy nghiệp vụ: chặn (trả `409 Conflict`) hoặc set `userId = null` cho các task liên quan.

---

### Yêu cầu 5 — Lọc công việc ưu tiên "high"

Dùng **query parameter**, **không** tạo path mới kiểu `/tasks/high`.

#### `GET /api/tasks?priority=high`
```java
@GetMapping("/api/tasks")
public List<Task> getTasks(
    @RequestParam(required = false) Priority priority) { ... }
```
**Response `200 OK`** — chỉ các task có `priority = HIGH`.

---

### Yêu cầu 6 — Lọc "high" + của user id = 1

Kết hợp nhiều query parameter (dùng chung endpoint với yêu cầu 5).

#### `GET /api/tasks?priority=high&userId=1`
```java
@GetMapping("/api/tasks")
public List<Task> getTasks(
    @RequestParam(required = false) Priority priority,
    @RequestParam(required = false) Long userId) { ... }
```
**Response `200 OK`** — task thỏa **cả hai** điều kiện.

> Cùng một endpoint `/api/tasks` phục vụ yêu cầu 1, 5, 6 — chỉ khác nhau ở query param. Đây chính là ưu điểm của việc lọc bằng query.

---

### Yêu cầu 7 — Toàn bộ công việc của 1 người dùng

Dùng **tài nguyên lồng nhau (nested)** để thể hiện quan hệ "của ai".

#### `GET /api/users/{id}/tasks`
```java
@GetMapping("/api/users/{id}/tasks")
public List<Task> getTasksByUser(@PathVariable Long id) { ... }
```
**Ví dụ:** `GET /api/users/1/tasks` → mọi task có `userId = 1`.
**Response `200 OK`** (mảng task). Nếu user không tồn tại → `404 Not Found`.

> *Cách thay thế:* `GET /api/tasks?userId=1` cũng cho kết quả tương tự. Bản nested đọc tự nhiên hơn khi trọng tâm là "người dùng".

---

### Yêu cầu 8 — Gắn công việc cho người dùng

Bản chất là **ghi khóa ngoại `userId`** lên task → cập nhật một phần bằng `PATCH`.

#### `PATCH /api/tasks/{id}` (body chứa `userId`)
```java
@PatchMapping("/api/tasks/{id}")
public Task assignTask(@PathVariable Long id,
                       @RequestBody Map<String, Long> body) { ... }
```
**Request** → `PATCH /api/tasks/3`
```json
{ "userId": 1 }
```
**Response `200 OK`** — task với `userId` đã được gán.
Nếu `userId` không tồn tại → `400 Bad Request` (hoặc `404`).

> *Cách thay thế (hướng quan hệ):* `PUT /api/users/{userId}/tasks/{taskId}` — "đặt task này vào giỏ việc của user này". Cả hai đều chấp nhận được; bài này chọn `PATCH` vì gán việc = sửa 1 trường FK.

---

## 6. Validation (kiểm tra dữ liệu)

**Bước 1** — Gắn ràng buộc trên model:
```java
public class Task {
    @NotBlank(message = "Tiêu đề không được để trống")
    private String title;

    @NotNull(message = "Ưu tiên là bắt buộc")
    private Priority priority;     // LOW | MEDIUM | HIGH

    @NotNull
    private Status status;         // TODO | IN_PROGRESS | DONE
}
```

**Bước 2** — Kích hoạt bằng `@Valid` tại Controller:
```java
@PostMapping("/api/tasks")
public ResponseEntity<Task> create(@Valid @RequestBody Task task) { ... }
```

**Các annotation validation hay dùng:**

| Annotation | Ý nghĩa |
|---|---|
| `@NotBlank` | Chuỗi không rỗng, không toàn khoảng trắng |
| `@NotNull` | Không được `null` |
| `@Email` | Đúng định dạng email |
| `@Size(min=…, max=…)` | Giới hạn độ dài |
| `@Positive` | Số dương (ví dụ cho `userId`) |

**Khi dữ liệu sai** → trả `400 Bad Request` kèm chi tiết lỗi:
```json
{
  "timestamp": "2026-07-05T10:00:00",
  "status": 400,
  "errors": [
    { "field": "title", "message": "Tiêu đề không được để trống" },
    { "field": "priority", "message": "Ưu tiên là bắt buộc" }
  ]
}
```

> Giá trị enum sai (vd `priority = "urgent"`) cũng tự động bị chặn ở tầng deserialize → `400 Bad Request`.

---

## 7. Bảng mã trạng thái HTTP (HTTP Status Codes)

| Tình huống | Mã trả về |
|---|---|
| GET / PATCH thành công | `200 OK` |
| POST tạo mới thành công | `201 Created` |
| DELETE thành công | `204 No Content` |
| Dữ liệu gửi lên không hợp lệ (validation) | `400 Bad Request` |
| Không tìm thấy tài nguyên (id sai) | `404 Not Found` |
| Xung đột dữ liệu (email trùng, xóa user còn task…) | `409 Conflict` |

---

## 8. Tổng kết ánh xạ annotation Spring Boot

| Việc cần làm | Annotation |
|---|---|
| Định tuyến theo Method | `@GetMapping` `@PostMapping` `@PatchMapping` `@DeleteMapping` |
| Nhận JSON từ body | `@RequestBody` |
| Lấy ID trên đường dẫn | `@PathVariable` |
| Lấy tham số lọc trên URL | `@RequestParam` |
| Bật kiểm tra dữ liệu | `@Valid` |
| Gom nhóm endpoint chung tiền tố | `@RequestMapping("/api")` trên class |
