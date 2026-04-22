---

## 1. Kiến trúc tổng quan (System Architecture)

### 1.1 High-Level Architecture

```mermaid
graph TB
    subgraph Client["🖥️ Browser"]
        SPA["Svelte 5 SPA<br/>(SSR + CSR)"]
    end

    subgraph SvelteKit["⚡ SvelteKit Server (Bun Runtime)"]
        Pages["Pages & Layouts<br/>(SSR)"]
        API["API Routes<br/>(+server.ts)"]
        Hooks["Hooks Middleware<br/>(Auth + Security Headers)"]
        Services["Service Layer<br/>(Business Logic)"]
        DAL["Data Access Layer<br/>(Drizzle ORM)"]
    end

    subgraph Infra["☁️ Infrastructure"]
        PG["PostgreSQL"]
        MQ["CloudAMQP<br/>(RabbitMQ)"]
    end

    SPA -- "HTTP / SSE" --> Hooks
    Hooks --> Pages
    Hooks --> API
    API --> Services
    Pages --> Services
    Services --> DAL
    DAL --> PG
    Services -. "Publish (delay)" .-> MQ
    MQ -. "Consume (release)" .-> Services
```

---

### 1.2 Request Flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as hooks.server.ts
    participant R as Route (+server.ts / +page.server.ts)
    participant G as Guards
    participant S as Service
    participant D as Database (Drizzle)

    B->>H: HTTP Request
    H->>H: Security Headers + Verify JWT cookie → locals.user
    H->>R: Forward request
    R->>G: requireAdmin / requireCustomer
    G-->>R: user (or throw 401/403)
    R->>S: Call service method
    S->>S: validateInput (Zod)
    S->>D: Query / Transaction
    D-->>S: Result
    S-->>R: Data
    R-->>B: JSON Response { data } or { error }
```

---

## 2. Phân lớp ứng dụng (Application Layers)

### 2.1 Tổng quan các lớp

```mermaid
graph TD
    A["<b>Presentation Layer</b><br/>Svelte Pages + Layouts + Components"]
    B["<b>API Layer</b><br/>+server.ts route handlers wrapped by apiHandler"]
    C["<b>Middleware Layer</b><br/>hooks.server.ts — Auth (JWT) + Security Headers"]
    D["<b>Service Layer</b><br/>*.service.ts — Business Logic, DB Transactions, Validation"]
    E["<b>Data Access Layer</b><br/>Drizzle ORM — schema.ts + db client"]
    F["<b>Infrastructure Layer</b><br/>PostgreSQL · CloudAMQP · SSE EventBus"]
    G["<b>Shared Layer</b><br/>Zod Schemas — Single source of truth cho FE & BE"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    G -. "dùng chung bởi" .-> A
    G -. "dùng chung bởi" .-> D
```

### 2.2 Chi tiết từng lớp

### Presentation Layer

```
src/routes/
├── (admin)/admin/                # Layout group cho Admin
│   ├── +layout.svelte            # Sidebar + Header
│   ├── +layout.server.ts         # Guard: requireAdmin
│   ├── +page.svelte              # Dashboard
│   └── events/
│       ├── +page.svelte          # Danh sách sự kiện
│       └── [id]/
│           └── +page.svelte      # Chi tiết Event + Quản lý Shows & Seatmap
├── (customer)/                   # Layout group cho Customer
│   ├── +layout.svelte            # Navbar + Footer
│   ├── +page.svelte              # Trang chủ (danh sách sự kiện)
│   ├── events/
│   │   └── [id]/
│   │       └── +page.svelte      # Chi tiết sự kiện + chọn Show
│   └── me/
│       └── tickets/+page.svelte  # Vé của tôi
├── (auth)/
│   ├── login/+page.svelte
│   └── register/+page.svelte
└── +error.svelte
```

**Nguyên tắc:**

- Page chỉ lo **hiển thị** và **tương tác**
- Dữ liệu load qua `+page.server.ts` hoặc `+page.ts`
- Không gọi DB trực tiếp trong page

---

### API Layer

```
src/routes/api/
├── auth/
│   ├── register/+server.ts       # POST
│   ├── login/+server.ts          # POST
│   └── logout/+server.ts         # POST
├── categories/
│   ├── +server.ts                # GET list
│   └── [id]/+server.ts           # GET/PATCH/DELETE
├── events/
│   ├── +server.ts                # GET list+search
│   ├── [id]/
│   │   ├── +server.ts            # GET detail
│   │   ├── checkout/+server.ts   # POST purchase (hold seats)
│   │   ├── publish/+server.ts    # PATCH draft → published
│   │   ├── sections/+server.ts   # PUT replace sections (admin, draft only)
│   │   └── shows/
│   │       └── [showId]/
│   │           ├── +server.ts    # PATCH/DELETE show
│   │           └── seats/+server.ts  # GET seat map
│   └── create/
│       ├── basic-info/+server.ts # POST/PATCH step 1
│       ├── shows/+server.ts      # POST/PUT step 2
│       └── seatmap/+server.ts    # POST step 3
├── orders/
│   └── [id]/
│       └── checkout/+server.ts   # POST payment
└── me/
    └── tickets/+server.ts        # GET
```

**Nguyên tắc:**

- Dùng wrapper `apiHandler` cho toàn bộ các route, **KHÔNG sử dụng try/catch** thủ công.
- Chỉ chứa logic điều hướng: gọi Guards (phân quyền) → parse input (nếu cần) → gọi Service → trả response { data }.
- Phân quyền bằng các hàm Guard (VD: `requireAdmin(locals)`), Guard sẽ tự ném lỗi nếu không hợp lệ.

**Pattern chuẩn:**

```tsx
// src/routes/api/events/[id]/checkout/+server.ts
import { apiHandler } from '$lib/server/handler';
import { requireCustomer } from '$lib/server/auth/guards';

export const POST = apiHandler(async ({ request, params, locals }) => {
  // 1. Guard check (Tự động ném AppError 401/403 nếu lỗi)
  const user = requireCustomer(locals);

  const body = await request.json();
  const eventId = Number(params.id);

  // 2. Gọi Service (Service tự lo validation và ném lỗi nghiệp vụ)
  const result = await purchaseService.purchaseTickets(user.id, eventId, body);

  // 3. Trả về thành công
  return json({ data: result }, { status: 200 });
});
```

---

### Service Layer

```
src/lib/server/services/
├── auth.service.ts        # Register, login, verify
├── category.service.ts    # CRUD danh mục sự kiện
├── event.service.ts       # Tạo sự kiện (3-step flow), lấy danh sách, publish
├── show.service.ts        # CRUD suất diễn (shows/sessions)
├── seatmap.service.ts     # Tạo/cập nhật seatmap (sections + seats) cho show
├── seat.service.ts        # Lấy sơ đồ ghế cho customer
├── purchase.service.ts    # Hold seats (row lock), cart replacement, idempotency
├── order.service.ts       # Checkout (payment), my tickets
├── queue.service.ts       # (Planned) Virtual queue: join, check status, grant access
└── stats.service.ts       # (Planned) Revenue, occupancy, demographics
```

**Nguyên tắc:**

- Chứa **toàn bộ business logic** và quản lý **database transactions**.
- Sử dụng hàm `validateInput(schema, data)` để kiểm tra dữ liệu đầu vào.
- Bắt buộc throw lỗi thông qua class `AppError` hoặc danh mục `Errors` (VD: `throwError(Errors.NO_SEATS)`, `throw Errors.VALIDATION(details)`).
- Gọi MQ producer khi cần và Emit SSE events khi data thay đổi.

---

### Infrastructure Layer

```
src/lib/server/
├── db/
│   ├── index.ts           # Drizzle client singleton
│   ├── schema.ts          # Table definitions + relations
│   ├── seed.ts            # Seed runner
│   ├── seed-data.ts       # Event/Show/Section seed data
│   ├── seed-admin.ts      # Admin user seed
│   └── seed-tickets.ts    # Ticket seed data
├── auth/
│   ├── jwt.ts             # Sign / verify auth token (jose)
│   ├── password.ts        # Hash / compare (argon2id)
│   └── guards.ts          # requireAuth, requireAdmin, requireCustomer
├── mq/
│   └── connection.ts      # AMQP connection (CloudAMQP) — basic publish
├── validators/
│   ├── seat-overlap.validator.ts   # Section overlap & requirement checks
│   └── disabled-seats.validator.ts # Disabled seat validation
├── config.ts              # Env validation via Zod (fail-fast)
├── errors.ts              # AppError class + predefined error catalog
└── handler.ts             # apiHandler wrapper (centralized error catching)
```

---

### Shared Layer (Validation)

```
src/lib/shared/
├── schemas/
│   ├── auth.schema.ts     # Zod schema cho login, register
│   ├── event.schema.ts    # Zod schema tạo/sửa event, show, section, seatmap
│   ├── booking.schema.ts  # Zod schema cho purchase/checkout
│   ├── category.schema.ts # Zod schema cho categories
│   └── index.ts           # Re-export all schemas
├── validation.ts          # validateInput() helper
└── format-errors.ts       # Error formatting utilities
```

**Nguyên tắc:**

- **Single Source of Truth:** Khai báo rule validation 1 lần bằng Zod.
- **Backend (API/Service):** Không gọi `schema.safeParse` thủ công. Dùng hàm dùng chung `validateInput(schema, data)`. Nếu lỗi, hàm này sẽ tự động throw `Errors.VALIDATION(details)` với format chuẩn.
- **Frontend (Svelte Pages):** Dùng schema kết hợp với custom logic để validate form ở client-side, hiển thị lỗi ngay lập tức.

---

## 3. Thiết kế CSDL chi tiết (Database Design)

### 3.1 Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ events : "creates (created_by)"
    users ||--o{ orders : "places (user_id)"
    users ||--o{ seats : "locks (locked_by, nullable)"

    categories ||--o{ events : "classifies"

    events ||--o{ event_shows : "has shows"

    event_shows ||--o{ seat_sections : "contains sections"
    event_shows ||--o{ seats : "contains seats (denormalized)"

    seat_sections ||--o{ seats : "groups seats"

    orders ||--o{ order_items : "contains items"
    seats ||--o{ order_items : "referenced by"

    users ||--o{ idempotency_keys : "owns"
```

**Quan hệ tổng quan:**

```
users 1──N events           (created_by)
users 1──N orders           (user_id)
users 1──N seats            (locked_by, nullable)

categories 1──N events      (category_id)

events 1──N event_shows     (event_id)

event_shows 1──N seat_sections  (show_id)
event_shows 1──N seats          (show_id, denormalized)

seat_sections 1──N seats    (section_id)

orders 1──N order_items     (order_id)

seats 1──N order_items      (seat_id)
```

---

### 3.2 Chi tiết từng bảng

### `users`

| Cột           | Kiểu         | Ràng buộc                    | Mô tả                    |
| ------------- | ------------ | ---------------------------- | ------------------------ |
| id            | SERIAL       | PK                           | incremental              |
| email         | VARCHAR(255) | UNIQUE, NOT NULL             | Đăng nhập                |
| password_hash | VARCHAR(255) | NOT NULL                     | argon2id                 |
| full_name     | VARCHAR(100) | NOT NULL                     |                          |
| phone         | VARCHAR(20)  | NULLABLE                     | Future: SMS notification |
| date_of_birth | DATE         | NOT NULL                     | Tính demographics (tuổi) |
| gender        | gender_enum  | NOT NULL                     | male / female / other    |
| avatar_url    | VARCHAR(500) | NULLABLE                     | Future: user profile     |
| role          | role_enum    | NOT NULL, DEFAULT 'customer' | admin / customer         |
| is_active     | BOOLEAN      | NOT NULL, DEFAULT true       | Future: ban/deactivate   |
| created_at    | TIMESTAMPTZ  | NOT NULL, DEFAULT NOW()      |                          |
| updated_at    | TIMESTAMPTZ  | NOT NULL, DEFAULT NOW()      |                          |

### `categories`

| Cột        | Kiểu         | Ràng buộc           | Mô tả                        |
| ---------- | ------------ | ------------------- | ---------------------------- |
| id         | SERIAL       | PK                  |                              |
| name       | VARCHAR(100) | NOT NULL            | Tên danh mục (VD: Nhạc sống) |
| slug       | VARCHAR(100) | UNIQUE, NOT NULL    | URL-friendly (VD: nhac-song) |
| sort_order | INT          | NOT NULL, DEFAULT 0 | Thứ tự hiển thị              |

### `events`

| Cột                  | Kiểu              | Ràng buộc                                  | Mô tả                                             |
| -------------------- | ----------------- | ------------------------------------------ | ------------------------------------------------- |
| id                   | SERIAL            | PK                                         |                                                   |
| category_id          | INT               | FK → categories.id, NOT NULL               | Danh mục sự kiện                                  |
| title                | VARCHAR(200)      | NOT NULL                                   |                                                   |
| description          | TEXT              | NOT NULL                                   | Mô tả (Markdown)                                  |
| terms_and_conditions | TEXT              | NULLABLE                                   | Điều khoản                                        |
| venue                | VARCHAR(200)      | NOT NULL                                   |                                                   |
| banner_image_url     | VARCHAR(500)      | NULLABLE                                   | URL ảnh banner                                    |
| static_map_image_url | VARCHAR(500)      | NULLABLE                                   | URL ảnh sơ đồ tĩnh                                |
| min_age              | INTEGER           | NOT NULL, DEFAULT 0, CHECK >= 0            |                                                   |
| max_tickets_per_user | INTEGER           | NOT NULL, DEFAULT 0, CHECK >= 0            | Số vé tối đa một tài khoản mua được trong sự kiện |
| map_config           | JSONB             | DEFAULT {width,height,gridSize,snapToGrid} | Config Canvas cho Map Builder                     |
| stage_layout         | JSONB             | DEFAULT []                                 | Objects hướng dẫn (Sân khấu, Lối vào, FOH)        |
| amenities            | TEXT[]            | NOT NULL, DEFAULT '{}'                     | Tiện ích (wifi, parking, etc.)                    |
| organizer_info       | JSONB             | DEFAULT {}                                 | Thông tin ban tổ chức                             |
| status               | event_status_enum | NOT NULL, DEFAULT 'draft'                  | draft / published / completed / cancelled         |
| created_by           | INT               | FK → users.id, NOT NULL                    | Admin tạo event                                   |
| created_at           | TIMESTAMPTZ       | NOT NULL, DEFAULT NOW()                    |                                                   |
| updated_at           | TIMESTAMPTZ       | NOT NULL, DEFAULT NOW()                    |                                                   |

### `event_shows`

| Cột        | Kiểu             | Ràng buộc                          | Mô tả                                     |
| ---------- | ---------------- | ---------------------------------- | ----------------------------------------- |
| id         | SERIAL           | PK                                 |                                           |
| event_id   | INT              | FK → events.id (CASCADE), NOT NULL | Sự kiện cha                               |
| title      | VARCHAR(200)     | NULLABLE                           | Tên suất diễn (VD: "Đêm 1")               |
| show_date  | DATE             | NOT NULL                           | Ngày diễn                                 |
| start_time | TIMESTAMPTZ      | NOT NULL                           | Giờ bắt đầu                               |
| end_time   | TIMESTAMPTZ      | NULLABLE                           | Giờ kết thúc, CHECK > start_time          |
| itinerary  | JSONB            | DEFAULT []                         | Lịch trình chi tiết                       |
| status     | show_status_enum | NOT NULL, DEFAULT 'draft'          | draft / published / completed / cancelled |
| created_at | TIMESTAMPTZ      | NOT NULL, DEFAULT NOW()            |                                           |
| updated_at | TIMESTAMPTZ      | NOT NULL, DEFAULT NOW()            |                                           |

**Indexes:**

```sql
INDEX idx_event_shows_event ON event_shows(event_id)
```

### `seat_sections`

| Cột            | Kiểu           | Ràng buộc                                  | Mô tả                                   |
| -------------- | -------------- | ------------------------------------------ | --------------------------------------- |
| id             | SERIAL         | PK                                         |                                         |
| show_id        | INT            | FK → event_shows.id (CASCADE), NOT NULL    | Thuộc suất diễn nào                     |
| name           | VARCHAR(50)    | NOT NULL                                   | VIP, Standard, Diamond,...              |
| type           | seat_type_enum | NOT NULL, DEFAULT 'assigned'               | assigned (ghế ngồi) / general (vé đứng) |
| price          | DECIMAL(12,2)  | NOT NULL                                   | Giá mỗi vé trong khu                    |
| capacity       | INT            | NOT NULL, DEFAULT 0                        | Bắt buộc cho vé đứng (general)          |
| sort_order     | INT            | NOT NULL, DEFAULT 0                        | Thứ tự hiển thị                         |
| layout_config  | JSONB          | NOT NULL, DEFAULT {x,y,w,h,rotation,color} | Tọa độ & kích thước trên Canvas         |
| seat_config    | JSONB          | DEFAULT {rows,cols,prefix,rowFormat,...}   | Rule sinh tự động ghế (chỉ assigned)    |
| sales_start_at | TIMESTAMPTZ    | NULLABLE                                   | Thời gian mở bán                        |
| sales_end_at   | TIMESTAMPTZ    | NULLABLE                                   | Thời gian ngừng bán                     |
| created_at     | TIMESTAMPTZ    | NOT NULL, DEFAULT NOW()                    |                                         |

**JSONB Schemas:**

```ts
// layout_config — Vị trí trên Canvas
{ x: number, y: number, width: number, height: number, rotation: number, color: string }

// seat_config — Rule sinh ghế
{ rows: number, cols: number, prefix: string|null,
  rowFormat: 'alphabetic'|'numeric', colDirection: 'ltr'|'rtl',
  startRowIndex: number, startColIndex: number }
```

**Indexes:**

```sql
INDEX idx_seat_sections_show ON seat_sections(show_id)
```

### `seats`

| Cột        | Kiểu             | Ràng buộc                                 | Mô tả                                   |
| ---------- | ---------------- | ----------------------------------------- | --------------------------------------- |
| id         | SERIAL           | PK                                        |                                         |
| section_id | INT              | FK → seat_sections.id (CASCADE), NOT NULL | Khu vực                                 |
| show_id    | INT              | FK → event_shows.id (CASCADE), NOT NULL   | **Denormalized** — tránh JOIN khi query |
| prefix     | VARCHAR(10)      | NOT NULL                                  | Denormalized từ section (VD: VIP, STD)  |
| row_label  | VARCHAR(5)       | NOT NULL                                  | A, B, C, AA... (hoặc "1" cho GA)        |
| col_number | INT              | NOT NULL                                  | 1, 2, 3,...                             |
| status     | seat_status_enum | NOT NULL, DEFAULT 'available'             | available/locked/sold/**disabled**      |
| locked_by  | INT              | FK → users.id (SET NULL), NULLABLE        | Ai đang giữ chỗ                         |
| locked_at  | TIMESTAMPTZ      | NULLABLE                                  | Thời điểm bắt đầu giữ                   |

**Constraints:**

```sql
-- Không trùng label ghế trong cùng một suất diễn
UNIQUE (show_id, prefix, row_label, col_number)
```

**Indexes:**

```sql
INDEX idx_seats_show_status ON seats(show_id, status)   -- Query ghế theo show
INDEX idx_seats_section ON seats(section_id)             -- Query ghế theo section
```

### `orders`

| Cột          | Kiểu              | Ràng buộc                          | Mô tả                             |
| ------------ | ----------------- | ---------------------------------- | --------------------------------- |
| id           | SERIAL            | PK                                 |                                   |
| user_id      | INT               | FK → users.id (RESTRICT), NOT NULL | Người đặt                         |
| total_amount | DECIMAL(12,2)     | NOT NULL                           | Tổng tiền đơn hàng                |
| status       | order_status_enum | NOT NULL, DEFAULT 'pending'        | pending / paid / cancelled        |
| expires_at   | TIMESTAMPTZ       | NOT NULL                           | = created_at + SEAT_LOCK_DURATION |
| created_at   | TIMESTAMPTZ       | NOT NULL, DEFAULT NOW()            |                                   |
| paid_at      | TIMESTAMPTZ       | NULLABLE                           | Thời điểm thanh toán              |
| updated_at   | TIMESTAMPTZ       | NOT NULL, DEFAULT NOW()            |                                   |

> **Lưu ý:** `orders` không có `event_id`. Một order có thể chứa vé từ nhiều show khác nhau trong cùng sự kiện (multi-show cart).

**Indexes:**

```sql
INDEX idx_orders_user ON orders(user_id, status)             -- Vé của tôi
INDEX idx_orders_expires ON orders(status, expires_at)       -- Worker nhả ghế
  WHERE status = 'pending'                                    -- Partial index
```

### `order_items`

| Cột            | Kiểu          | Ràng buộc                          | Mô tả                         |
| -------------- | ------------- | ---------------------------------- | ----------------------------- |
| id             | SERIAL        | PK                                 |                               |
| order_id       | INT           | FK → orders.id (CASCADE), NOT NULL |                               |
| seat_id        | INT           | FK → seats.id (RESTRICT), NOT NULL |                               |
| price_snapshot | DECIMAL(12,2) | NOT NULL                           | Giá ghế **tại thời điểm mua** |
| ticket_code    | VARCHAR(20)   | UNIQUE, NOT NULL                   | Mã vé (VD: "TIX-A3F8K2")      |
| qr_code        | TEXT          | NULLABLE                           | (Planned) Base64 QR           |
| is_checked_in  | BOOLEAN       | NOT NULL, DEFAULT false            | Đã check-in chưa              |
| checked_in_at  | TIMESTAMPTZ   | NULLABLE                           | Thời điểm check-in            |
| created_at     | TIMESTAMPTZ   | NOT NULL, DEFAULT NOW()            |                               |

**Constraints:**

```sql
UNIQUE (ticket_code)
CHECK (is_checked_in = (checked_in_at IS NOT NULL))   -- Consistency check
```

> **Tại sao `price_snapshot`?** Admin đổi giá section sau → đơn hàng cũ vẫn hiển thị đúng giá lúc mua.

### `idempotency_keys`

| Cột        | Kiểu        | Ràng buộc                         | Mô tả                            |
| ---------- | ----------- | --------------------------------- | -------------------------------- |
| key        | TEXT        | PK                                | Client-generated idempotency key |
| user_id    | INT         | FK → users.id (CASCADE), NOT NULL | Scoped to user                   |
| status     | TEXT        | NOT NULL                          | 'processing' / 'completed'       |
| response   | JSONB       | NULLABLE                          | Cached response for replay       |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT NOW()           |                                  |

**Indexes:**

```sql
INDEX idx_idempotency_keys_created_at ON idempotency_keys(created_at)
```

---

### 3.3 Enum Definitions

```sql
CREATE TYPE role           AS ENUM ('admin', 'customer');
CREATE TYPE gender         AS ENUM ('male', 'female', 'other');
CREATE TYPE event_status   AS ENUM ('draft', 'published', 'completed', 'cancelled');
CREATE TYPE show_status    AS ENUM ('draft', 'published', 'completed', 'cancelled');
CREATE TYPE seat_type      AS ENUM ('assigned', 'general');        -- assigned = Ngồi, general = Đứng
CREATE TYPE seat_status    AS ENUM ('available', 'locked', 'sold', 'disabled');
CREATE TYPE order_status   AS ENUM ('pending', 'paid', 'cancelled');
```

> **Lưu ý:** `event_status` không có `sold_out` — đó là trạng thái tính toán (derived) từ seat counts.

---

### 3.4 Index Strategy

| Index                             | Bảng             | Cột                                             | Mục đích                         |
| --------------------------------- | ---------------- | ----------------------------------------------- | -------------------------------- |
| `users_email_unique`              | users            | email (UNIQUE)                                  | Đăng nhập, check trùng           |
| `idx_event_shows_event`           | event_shows      | (event_id)                                      | Lấy shows theo event             |
| `idx_seat_sections_show`          | seat_sections    | (show_id)                                       | Lấy sections theo show           |
| `uq_seat_label_per_show`          | seats            | (show_id, prefix, row_label, col_number) UNIQUE | Không trùng label ghế trong show |
| `idx_seats_show_status`           | seats            | (show_id, status)                               | Lấy sơ đồ ghế theo show          |
| `idx_seats_section`               | seats            | (section_id)                                    | Lấy ghế theo section             |
| `idx_orders_user`                 | orders           | (user_id, status)                               | "Vé của tôi"                     |
| `idx_orders_expires`              | orders           | (status, expires_at) WHERE pending              | Worker nhả ghế hết hạn           |
| `uq_ticket_code`                  | order_items      | (ticket_code) UNIQUE                            | Lookup vé theo mã                |
| `idx_idempotency_keys_created_at` | idempotency_keys | (created_at)                                    | Cleanup old keys                 |

**Tại sao chọn những index này:**

```
Query phổ biến nhất:
──────────────────────────────────────────────────────────────
1. Lấy ghế theo show      → idx_seats_show_status
   SELECT * FROM seats WHERE show_id = 5 AND status = 'available'

2. Worker nhả ghế          → idx_orders_expires (partial)
   SELECT * FROM orders WHERE status = 'pending' AND expires_at < NOW()

3. Vé của tôi              → idx_orders_user
   SELECT * FROM orders WHERE user_id = 123 AND status = 'paid'

4. Đăng nhập               → users_email_unique
   SELECT * FROM users WHERE email = 'alice@gmail.com'
```

---

### 3.5 Naming Convention & Seat Metrics

Để giải quyết bài toán có các ghế bị vô hiệu hóa (`disabled`) trong ma trận lưới, hệ thống KHÔNG sử dụng từ khóa `total_seats` gây nhầm lẫn. Thay vào đó, API và Frontend thống nhất sử dụng bộ từ vựng sau cho việc thống kê ghế:

| Tên biến chuẩn  | Ý nghĩa nghiệp vụ                                                                                 | Cách tính (Logic Database)             |
| --------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------- |
| **`capacity`**  | **Sức chứa vật lý:** Tổng toàn bộ số ghế sinh ra từ ma trận lưới (bao gồm cả ghế hỏng/vướng cột). | `COUNT(id)` (hoặc `rows * cols`)       |
| **`sellable`**  | **Ghế mở bán:** Tổng số ghế thực tế có thể bán cho khách.                                         | `COUNT(id) WHERE status != 'disabled'` |
| **`disabled`**  | **Ghế vô hiệu hóa:** Số ghế bị khóa cứng bởi Admin.                                               | `COUNT(id) WHERE status = 'disabled'`  |
| **`available`** | **Ghế trống:** Số ghế hiện tại khách có thể click mua.                                            | `COUNT(id) WHERE status = 'available'` |
| **`locked`**    | **Ghế đang giữ:** Số ghế đang nằm trong đơn hàng `pending`.                                       | `COUNT(id) WHERE status = 'locked'`    |
| **`sold`**      | **Ghế đã bán:** Số ghế đã thanh toán thành công.                                                  | `COUNT(id) WHERE status = 'sold'`      |

**Công thức toàn vẹn dữ liệu:**

- `capacity` = `sellable` + `disabled`
- `sellable` = `available` + `locked` + `sold`

_(Lưu ý: Output của các API như `GET /api/events/[id]` và `GET /api/stats/occupancy` bắt buộc phải trả về object chứa các keys này thay vì mảng đếm gộp)._

---

### 3.6 Seed Data

**Tài khoản seed để demo:**

| Email              | Password | Role     |
| ------------------ | -------- | -------- |
| admin@tixtac.io.vn | 12345678 | Admin    |
| alice@gmail.com    | 12345678 | Customer |
| bob@gmail.com      | 12345678 | Customer |
| charlie@gmail.com  | 12345678 | Customer |
| diana@gmail.com    | 12345678 | Customer |
| eve@gmail.com      | 12345678 | Customer |

---

## 4. Thiết kế các luồng kỹ thuật trọng tâm

### 4.1 Purchase Flow — Hold Seats (Cart-based, Idempotent)

Hệ thống áp dụng mô hình **Cart Replacement** (Ghi đè giỏ hàng) nhằm đảm bảo mỗi khách hàng chỉ giữ duy nhất một đơn hàng ở trạng thái "Chờ thanh toán" (Pending) cho mỗi sự kiện. Quy trình được thiết kế để tối ưu hóa việc giải phóng ghế và chống đầu cơ vé (hoarding).

#### **Cơ chế hoạt động chính:**
Mỗi khi khách hàng gửi yêu cầu Checkout (`POST /api/events/[id]/checkout`), hệ thống không tạo thêm đơn hàng mới một cách mù quáng mà thực hiện quy trình **"Dọn dẹp - Cập nhật"** trong một Transaction ngắn:

*   **Đồng bộ hóa trạng thái:** Hệ thống so sánh danh sách vé trong yêu cầu mới với đơn hàng `pending` hiện có của người dùng cho sự kiện đó.
*   **Giải phóng vé cũ (Release):** Toàn bộ các ghế/vé đã được giữ (locked) từ yêu cầu trước đó sẽ được trả về trạng thái "Trống" (available) ngay lập tức. Các dòng dữ liệu chi tiết đơn hàng cũ (`order_items`) sẽ bị xóa bỏ.
*   **Chiếm giữ vé mới (Locking):** Hệ thống thực hiện quy trình chiếm giữ các ghế mới dựa trên giỏ hàng hiện tại:
    *   **Đối với ghế chỉ định (Assigned Seats):** Sử dụng `SELECT FOR UPDATE` để khóa cứng ID ghế, ngăn chặn xung đột.
    *   **Đối với vé tự do (General Admission):** Sử dụng `SELECT FOR UPDATE SKIP LOCKED` kết hợp với kho vé đã tạo sẵn (Pre-generated rows) để chiếm giữ số lượng vé yêu cầu mà không gây nghẽn database (Row Lock Contention).
*   **Tái sử dụng đơn hàng:** Nếu người dùng đã có đơn hàng `pending`, hệ thống sẽ cập nhật lại `total_amount` (tổng tiền) và `expires_at` (thời gian hết hạn) của chính đơn hàng đó thay vì tạo bản ghi mới. Nếu chưa có, một đơn hàng mới sẽ được khởi tạo.
```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Handler
    participant PS as purchase.service
    participant DB as PostgreSQL

    C->>API: POST /checkout {cart_items, idempotencyKey}
    API->>PS: purchaseTickets()

    Note over PS, DB: 🟦 PHASE 1: READ & VALIDATE (NO TRANSACTION)
    
    opt Has Idempotency Key
        PS->>DB: INSERT INTO idempotency_keys (ON CONFLICT DO NOTHING)
        alt Key exists
            PS->>DB: SELECT existing key
            PS-->>C: Return cached response / Throw Processing/Conflict
        end
    end

    PS->>DB: SELECT user (Validate active & role)
    PS->>DB: SELECT event (Validate published)
    PS->>DB: SELECT eventShows (Validate shows exist)
    Note over PS: Parse & Group cart_items (Assigned vs GA)<br/>Check duplicate seats in request

    Note over PS, DB: 🟥 PHASE 2: CRITICAL PATH (SHORT TRANSACTION)
    PS->>DB: BEGIN TRANSACTION

    %% Cart Replacement
    PS->>DB: SELECT existing pending order FOR UPDATE (Limit 1)
    opt User has old pending order
        PS->>DB: UPDATE seats SET status='available' (Release old seats)
        PS->>DB: DELETE FROM order_items
    end

    %% Limit Check
    PS->>DB: SELECT COUNT(paid tickets) for user
    Note over PS: Throw if (paid + requested) > maxTicketsPerUser

    %% Lock Assigned Seats
    opt Has Assigned Seats
        PS->>DB: SELECT seats + sections WHERE status='available' FOR UPDATE
        Note over PS: Throw if locked seats < requested seats
        Note over PS: Calculate Assigned Total Price
    end

    %% Grab GA Seats
    opt Has GA Seats (Loop per section)
        PS->>DB: SELECT seats + sections LIMIT N FOR UPDATE SKIP LOCKED
        Note over PS: Throw if grabbed seats < requested N
        Note over PS: Calculate GA Total Price
    end

    %% State Update
    PS->>DB: UPDATE seats SET status='locked', lockedBy=userId
    
    alt Had old pending order
        PS->>DB: UPDATE orders SET totalAmount, expiresAt
    else No pending order
        PS->>DB: INSERT INTO orders (status='pending')
    end

    %% Insert Items & Codes
    Note over PS: Generate Ticket Codes (Hash)
    PS->>DB: INSERT INTO order_items (seatId, ticketCode, priceSnapshot)

    opt Has Idempotency Key
        PS->>DB: UPDATE idempotency_keys SET status='completed', response
    end

    PS->>DB: COMMIT TRANSACTION

    PS-->>API: { order_id, total_amount, expires_at, locked_items, is_appended }
    API-->>C: 200 OK

    %% Error Handling
    Note over PS, DB: 🟨 ERROR HANDLING
    opt If Any Error Occurs
        PS->>DB: ROLLBACK TRANSACTION (Auto by Drizzle)
        opt Has Idempotency Key
            PS->>DB: DELETE idempotency_key (Allow retry)
        end
        PS-->>API: Throw Custom Error
        API-->>C: 4xx / 500 Error Response
    end
```

### 4.2 Checkout (Payment)

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API Handler
    participant OS as order.service
    participant DB as PostgreSQL

    C->>API: POST /api/orders/[id]/checkout
    API->>OS: checkout(orderId, customerId)

    OS->>DB: SELECT order FOR UPDATE
    OS->>DB: Verify ownership, status, expiry
    Note over OS,DB: If already paid → return cached result (idempotent)
    OS->>DB: UPDATE seats SET status='sold', lockedBy=null
    OS->>DB: UPDATE order SET status='paid', paid_at=now
    OS-->>API: { order_id, status: 'paid', items }
    API-->>C: 200 OK
```

---

### 4.3 Auto-Release — Message Queue

```mermaid
graph LR
    subgraph Producer["Hold Seat (Producer)"]
        P["purchase.service<br/>publish message"]
    end

    subgraph CloudAMQP["CloudAMQP (RabbitMQ)"]
        EX["main-exchange<br/>(direct)"]
        DQ["delay-queue<br/>TTL = 10 min<br/>DLX = main-exchange<br/>DLK = process"]
        PQ["process-queue<br/>(consumer listens)"]
    end

    subgraph Consumer["Worker (Consumer)"]
        W["Check order status:<br/>pending → Release seats + SSE<br/>paid → Skip"]
    end

    P -->|"routing_key=delay"| EX
    EX --> DQ
    DQ -->|"10 min expires<br/>(dead-letter)"| PQ
    PQ -->|"consume"| W
```

Sử dụng CloudAMQP với cơ chế **Dead Letter Exchange (DLX)**. Không dùng `setTimeout` vì sẽ mất data nếu server restart.

- **Hold Queue:** Không có consumer. Cấu hình `x-message-ttl: 600000` (10 phút) và `x-dead-letter-exchange: release_exchange`.
- **Release Queue:** Bind với `release_exchange`. Worker (Consumer) luôn lắng nghe queue này.
- **Flow:** Message gửi vào Hold Queue → Nằm im 10 phút → Chết (Expired) → Bị thảy sang Release Queue → Worker nhặt được → Check DB (Nếu Order vẫn `pending`)→ Hủy order, update ghế về `available`, bắn SSE update.

---

### 4.4 Server-Sent Events (SSE)

```mermaid
graph TB
    subgraph Server["SvelteKit Server"]
        SVC["Services<br/>(seat, order, consumer)"]
        EB["EventBus<br/>(EventEmitter)"]
        SSE["SSE Endpoint<br/>GET /api/events/[id]/<br/>shows/[showId]/seats/stream"]

        SVC -->|"emit('show:5', data)"| EB
        EB -->|"push to listeners"| SSE
    end

    subgraph Clients["Connected Browsers"]
        C1["Client 1 (Tab A)"]
        C2["Client 2 (Tab B)"]
        C3["Client 3 (Admin)"]
    end

    SSE -->|"SSE stream"| C1
    SSE -->|"SSE stream"| C2
    SSE -->|"SSE stream"| C3
```

Để đồng bộ trạng thái sơ đồ ghế cho hàng ngàn trình duyệt mà không cần F5.

- **Tại sao cần Redis Pub/Sub?** Nếu Server A nhận request giữ chỗ, chỉ Server A biết. Nhưng User B có thể đang kết nối SSE tới Server B. Redis Pub/Sub làm cầu nối giữa các server.
- **Flow:**
  1. User kết nối `GET /api/events/[id]/shows/[showId]/seats/stream`. Server mở luồng `ReadableStream` và subscribe Redis channel `show:{showId}:updates`.
  2. Khi có request Hold ghế thành công, Service gọi: `redis.publish('show:5:updates', JSON.stringify({ seatIds: [1,2], status: 'locked' }))`.
  3. Mọi server nhận message từ Redis → Bắn data xuống tất cả client đang giữ kết nối SSE.

---

### 4.5 Virtual Queue

Sử dụng Upstash Redis để quản lý state tập trung. Hàng chờ được quản lý theo **Sự kiện (Event)** để hỗ trợ luồng mua vé Multi-show.

1. **Cấu trúc Redis:**
   - active_users:{eventId}: Redis SET chứa ID các user đang được phép mua vé trong sự kiện này.
   - waiting_queue:{eventId}: Redis Sorted Set (ZSET) chứa ID user đang xếp hàng.
2. **Access Token Flow:**
   - Khi tới lượt, user được cấp **Event Access Token**.
   - Token này cho phép user gọi API POST /seats/hold cho **bất kỳ suất diễn (show) nào** thuộc eventId đó.
3. **Luồng vào (Gatekeeper):**
   - User truy cập → Check size của `active_users`.
   - Nếu < `MAX_CONCURRENT` → Cho vào thẳng.
   - Nếu ≥ `MAX_CONCURRENT` → `ZADD waiting_queue {timestamp} {userId}` → Trả về FE trạng thái "Đang chờ".
4. **Luồng xả (Cron/Worker):**
   - Chạy mỗi 3s: Check số slot trống = `MAX - active_users`.
   - Nếu có slot: `ZPOPMIN waiting_queue {số_slot}` → Chuyển user sang `active_users` → Cấp **Seat Access Token (JWT hạn 5 phút)**.
   - User dùng token này để gọi API lấy ghế và giữ chỗ.

```mermaid
graph TB
    subgraph Redis["Upstash Redis"]
        AU["active_users:{eventId}<br/>SET of userIds"]
        WQ["waiting_queue:{eventId}<br/>ZSET (score = timestamp)"]
    end

    subgraph Gatekeeper["Luồng vào (Gatekeeper)"]
        G1["User truy cập"]
        G2{"active_users.size<br/>< MAX_CONCURRENT?"}
        G3["Cho vào thẳng<br/>→ SADD active_users"]
        G4["Xếp hàng chờ<br/>→ ZADD waiting_queue"]
    end

    subgraph Worker["Luồng xả (Cron mỗi 3s)"]
        W1["slots = MAX - active_users.size"]
        W2["ZPOPMIN waiting_queue {slots}"]
        W3["SADD active_users<br/>+ Cấp Seat Access Token (JWT 5 min)"]
    end

    G1 --> G2
    G2 -->|"Yes"| G3
    G2 -->|"No"| G4
    G3 --> AU
    G4 --> WQ

    W1 --> W2
    W2 --> W3
    W3 --> AU
```

**Access Token Flow:**

```mermaid
graph TD
    T["Seat Access Token<br/>{sub: 123, event_id: 5,<br/>type: seat_access, exp: 5min}"]
    T -->|"Stored in cookie/header"| V["Verify token on each request"]
    V --> A["POST /checkout"]
    V --> B["GET /seats"]
    V --> C["GET /seats/stream"]
```

---

## 5. Thiết kế xác thực & phân quyền (Auth)

### 5.1 JWT Token Structure

```
┌──────────────────────────────────┐
│         Auth Token               │
│──────────────────────────────────│
│  Header:  { alg: HS256 }        │
│  Payload: {                      │
│    sub: 123,        // user_id   │
│    role: "customer",             │
│    iat: 1716000000,              │
│    exp: 1716086400  // 24 giờ    │
│  }                               │
│  Signature: HMAC-SHA256          │
└──────────────────────────────────┘

┌──────────────────────────────────┐
│      Seat Access Token           │
│──────────────────────────────────│
│  Payload: {                      │
│    sub: 123,                     │
│    event_id: 5,                  │
│    type: "seat_access",          │
│    exp: 1716000300  // 5 phút    │
│  }                               │
└──────────────────────────────────┘
```

### 5.2 Auth Flow

```mermaid
graph LR
    A["Every Request"] --> B["hooks.server.ts<br/>(sequence middleware)"]
    B --> S["Security Headers<br/>nosniff, DENY, strict-origin"]
    S --> C{"auth_token<br/>cookie?"}
    C -- "Yes" --> D["verifyAuthToken (jose)"]
    D -- "Valid" --> E["locals.user = { id, role }"]
    D -- "Invalid/Malformed" --> F["Delete cookie<br/>locals.user = null"]
    C -- "No" --> F
    E --> G["Route Handler"]
    F --> G
```

```tsx
// src/hooks.server.ts
const securityHeaders: Handle = async ({ event, resolve }) => {
  const response = await resolve(event);
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  return response;
};

const auth: Handle = async ({ event, resolve }) => {
  const token = event.cookies.get('auth_token');
  if (token) {
    try {
      const payload = await verifyAuthToken(token);
      event.locals.user = { id: payload.sub, role: payload.role };
    } catch {
      event.cookies.delete('auth_token', { path: '/' });
      event.locals.user = null;
    }
  }
  return resolve(event);
};

export const handle = sequence(securityHeaders, auth);
```

### 5.3 Route Protection

| Route                             | Protection                       |
| --------------------------------- | -------------------------------- |
| `/`                               | Public                           |
| `/events/[id]`                    | Public                           |
| `/login`                          | Public (redirect if logged in)   |
| `/register`                       | Public (redirect if logged in)   |
| `/events/[id]/seats`              | Customer + Access Token          |
| `/events/[id]/queue`              | Customer                         |
| `/me/tickets`                     | Customer                         |
| `/admin/*`                        | Admin only (layout server guard) |
| `/api/auth/*`                     | Public                           |
| `/api/events` (GET)               | Public                           |
| `/api/events/[id]` (GET)          | Public                           |
| `/api/categories`                 | Public                           |
| `/api/events/[id]/checkout`       | Customer                         |
| `/api/orders/[id]/checkout`       | Customer (own order)             |
| `/api/events/create/*`            | Admin only                       |
| `/api/events/[id]/publish`        | Admin only                       |
| `/api/events/[id]/shows/[showId]` | Admin only                       |
| `/api/me/tickets`                 | Customer                         |

---

## 6. API Endpoints Summary

### 6.1 Public

| Method | Endpoint             | Mô tả                       |
| ------ | -------------------- | --------------------------- |
| POST   | `/api/auth/register` | Đăng ký                     |
| POST   | `/api/auth/login`    | Đăng nhập                   |
| POST   | `/api/auth/logout`   | Đăng xuất (xóa auth cookie) |
| GET    | `/api/events`        | Danh sách + tìm kiếm        |
| GET    | `/api/events/[id]`   | Chi tiết sự kiện            |
| GET    | `/api/categories`    | Danh sách danh mục          |

### 6.2 Customer

| Method | Endpoint                                | Mô tả                                             |
| ------ | --------------------------------------- | ------------------------------------------------- |
| GET    | `/api/events/[id]/shows/[showId]/seats` | Lấy sơ đồ ghế cho suất diễn                       |
| POST   | `/api/events/[id]/checkout`             | Mua vé (hold seats, cart replacement, idempotent) |
| POST   | `/api/orders/[id]/checkout`             | Thanh toán đơn hàng                               |
| GET    | `/api/me/tickets`                       | Vé của tôi (pending orders + paid tickets)        |

### 6.3 Admin — Event Creation (3-Step Flow)

| Method | Endpoint                        | Mô tả                                            |
| ------ | ------------------------------- | ------------------------------------------------ |
| POST   | `/api/events/create/basic-info` | Step 1: Tạo draft event (thông tin cơ bản)       |
| PATCH  | `/api/events/create/basic-info` | Step 1: Cập nhật thông tin cơ bản                |
| POST   | `/api/events/create/shows`      | Step 2: Thêm suất diễn                           |
| PUT    | `/api/events/create/shows`      | Step 2: Cập nhật suất diễn (add/remove/update)   |
| POST   | `/api/events/create/seatmap`    | Step 3: Thêm seatmap (sections + seats) cho show |

### 6.4 Admin — Event Management

| Method | Endpoint                          | Mô tả                                           |
| ------ | --------------------------------- | ----------------------------------------------- |
| PATCH  | `/api/events/[id]/publish`        | Chuyển event từ draft → published               |
| PUT    | `/api/events/[id]/shows/[showId]` | Thay thế sections & seats cho show (draft only) |
| PATCH  | `/api/events/[id]/shows/[showId]` | Cập nhật metadata show (date, time, itinerary)  |
| DELETE | `/api/events/[id]/shows/[showId]` | Xóa show (cascade sections & seats)             |
| PUT    | `/api/events/[id]/sections`       | Thay thế toàn bộ sections & seats (draft only)  |

### 6.5 Planned

| Method | Endpoint                                       | Mô tả                                   |
| ------ | ---------------------------------------------- | --------------------------------------- |
| POST   | `/api/events/[id]/queue`                       | Đăng ký hàng chờ chung cho toàn sự kiện |
| GET    | `/api/events/[id]/queue`                       | Check vị trí hàng chờ (Polling)         |
| GET    | `/api/events/[id]/shows/[showId]/seats/stream` | SSE realtime cho suất diễn đang xem     |
| GET    | `/api/stats/revenue`                           | Doanh thu (admin)                       |
| GET    | `/api/stats/occupancy`                         | Tỉ lệ lấp đầy (admin)                   |
| GET    | `/api/stats/demographics`                      | Demographics (admin)                    |

---

## 7. Chiến lược Error Handling tập trung

Hệ thống sử dụng cơ chế xử lý lỗi thống nhất từ Client đến Database, đảm bảo mã nguồn gọn gàng, không lặp lại `try/catch` và trả về format chuẩn cho mọi API.

### 7.1 Flow xử lý lỗi tổng quan

```mermaid
graph TD
    A["Client (Browser)"] <-->|"{ data } or { error }"| B["apiHandler (handler.ts)"]
    B <-->|"Catches all errors automatically"| C["API Route (+server.ts)<br/>KHÔNG dùng try/catch"]
    C --> D["Guards (guards.ts)<br/>requireAuth / requireAdmin / requireCustomer"]
    C --> E["Service (*.service.ts)"]
    E --> F["validateInput() — Zod schema"]
    E --> G["throwError(Errors.XXX) — Business logic"]

    B -->|"SyntaxError"| H["400 VALIDATION_ERROR"]
    B -->|"AppError"| I["4xx from error catalog"]
    B -->|"Unknown Error"| J["500 INTERNAL_ERROR + log"]
```

### 7.2 Định nghĩa lỗi (`AppError` & `Errors` Catalog)

Tất cả lỗi nghiệp vụ sử dụng class `AppError` và được định nghĩa sẵn tại `src/lib/server/errors.ts`:

- **Static Errors:** Lỗi cố định không cần chi tiết. Cách gọi: `throwError(Errors.UNAUTHORIZED)`. (Ví dụ: `UNAUTHORIZED`, `FORBIDDEN`, `NO_SEATS`, `SEAT_NOT_AVAILABLE`, `LOCK_EXPIRED`).
- **Dynamic Errors:** Lỗi cần truyền thêm data chi tiết. Cách gọi: `throw Errors.VALIDATION(details)`, `throw Errors.CART_CONFLICT(details)`.

### 7.3 `apiHandler` - Bắt lỗi tự động

Tất cả API Routes bắt buộc bọc trong `apiHandler`. Handler này tự động map lỗi thành Response HTTP:

- `SyntaxError` (lỗi parse JSON) → HTTP 400 (VALIDATION_ERROR).
- `AppError` → HTTP 4xx (Tuỳ thuộc status code định nghĩa).
- `Unknown Error` (Lỗi DB, Lỗi hệ thống) → HTTP 500 (INTERNAL_ERROR) và ghi log server.

### 7.4 Format Response thống nhất

**✅ Thành công (2xx):**

```json
{
  "data": { "id": 1, "status": "success" }
}
```

**❌ Lỗi thông thường (4xx, 5xx):**

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Vui lòng đăng nhập"
  }
}
```

**❌ Lỗi Validation (400 - Có details từng field):**

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Dữ liệu không hợp lệ",
    "details": {
      "seat_ids": "Vui lòng chọn ít nhất 1 ghế"
    }
  }
}
```

**❌ Lỗi Cart Conflict (409 - Có chi tiết ghế không khả dụng):**

```json
{
  "error": {
    "code": "CART_CONFLICT",
    "message": "Một số vé trong giỏ hàng đã bị người khác mua hoặc không đủ số lượng",
    "details": { ... }
  }
}
```

### 7.5 Ví dụ tích hợp hoàn chỉnh (Purchase Tickets)

**1. Service (Xử lý logic & Validation):**

```tsx
// src/lib/server/services/purchase.service.ts
export const purchaseService = {
  async purchaseTickets(userId: number, eventId: number, body: PurchaseBody, idempotencyKey?: string) {
    return await db.transaction(async (tx) => {
      // Idempotency check (INSERT ON CONFLICT)
      // 1. Validate user & event
      // 2. Validate cart items (shows, sections, sales window)
      // 3. Resolve existing pending orders
      // 4. Clean up expired orders (release seats, restore GA capacity)
      // 5. Cart replacement (remove items no longer in cart)
      // 6. Check per-user ticket limit
      // 7. Lock seats (FOR UPDATE / FOR UPDATE SKIP LOCKED for GA)
      // 8. Deduct GA capacity
      // 9. Create/update order + order_items
      // 10. Return response & save idempotency
    });
  },
};
```

**2. API Route (Cực kỳ mỏng, không try/catch):**

```tsx
// src/routes/api/events/[id]/checkout/+server.ts
import { apiHandler } from '$lib/server/handler';
import { requireCustomer } from '$lib/server/auth/guards';

export const POST = apiHandler(async ({ request, params, locals }) => {
  const user = requireCustomer(locals); // Tự throw nếu chưa login
  const body = await request.json();    // apiHandler tự bắt SyntaxError

  const result = await purchaseService.purchaseTickets(user.id, Number(params.id), body);

  return json({ data: result }, { status: 200 });
});
```

---

## 8. Cấu hình môi trường (Environment Config)

```tsx
// src/lib/server/config.ts
import { dev } from '$app/environment';
import { env } from '$env/dynamic/private';
import { z } from 'zod';

// Schema: single source of truth for env validation + type coercion
const envSchema = z.object({
  JWT_SECRET: z.string().min(1, 'JWT_SECRET is required'),
  JWT_EXPIRES_IN: z.string().default('24h'),
  SEAT_LOCK_DURATION: z.coerce.number().int().positive().default(600),
  MAX_CONCURRENT_USERS: z.coerce.number().int().positive().default(200),
  ACCESS_TOKEN_DURATION: z.coerce.number().int().positive().default(300),
});

// Parse & validate (fail fast in ALL environments)
const result = envSchema.safeParse({
  JWT_SECRET: env.JWT_SECRET,
  JWT_EXPIRES_IN: env.JWT_EXPIRES_IN,
  SEAT_LOCK_DURATION: env.SEAT_LOCK_DURATION,
  MAX_CONCURRENT_USERS: env.MAX_CONCURRENT_USERS,
  ACCESS_TOKEN_DURATION: env.ACCESS_TOKEN_DURATION,
});

if (!result.success) {
  // Startup error → plain Error, NOT AppError (no HTTP context here)
  throw new Error(`❌ Invalid environment configuration:\n  • ${message}`);
}

const parsed = result.data;

// ─── Export typed, camelCase-only config ───
export const config = {
  isDev: dev,
  jwtSecret: parsed.JWT_SECRET,
  jwtExpiresIn: parsed.JWT_EXPIRES_IN,
  seatLockDuration: parsed.SEAT_LOCK_DURATION,
  maxConcurrentUsers: parsed.MAX_CONCURRENT_USERS,
  accessTokenDuration: parsed.ACCESS_TOKEN_DURATION,
} as const;
```

---

## 9. Deployment Architecture

```mermaid
graph TB
    subgraph Render["Render ☁️"]
        WS["SvelteKit Web Service<br/>(Bun Runtime via svelte-adapter-bun)"]
        WS --- SSR["SSR Pages"]
        WS --- APIr["API Routes (+server.ts)"]
        WS --- SSE["SSE Endpoints (long-lived)"]
        WS --- MQC["MQ Consumer (background)"]
    end

    subgraph External["External Services"]
        PG["PostgreSQL"]
        AMQP["CloudAMQP<br/>(RabbitMQ)"]
    end

    WS --> PG
    WS --> AMQP
```

---

```
MQ Consumer Lifecycle:
──────────────────────────────────────────────────
Startup:
  SvelteKit hooks.server.ts hoặc server init
  → Import consumer.ts
  → Connect to CloudAMQP
  → Start consuming 'seat-release-process' queue

Reconnect:
  amqplib auto-reconnect on connection drop
  Consumer re-attach to queue after reconnect

Shutdown:
  Graceful: close channel → close connection
  (Render sends SIGTERM → process.on('SIGTERM', cleanup))

Lưu ý:
  Consumer chạy CÙNG process với web server (không tách worker)
  → Đơn giản, phù hợp single instance Render
  → Nếu scale ra nhiều instance → cần tách consumer riêng
```

---

## 10. Tech Stack

| Concern          | Technology                               |
| ---------------- | ---------------------------------------- |
| Framework        | SvelteKit (Svelte 5)                     |
| Runtime          | Bun                                      |
| Language         | TypeScript                               |
| Database         | PostgreSQL + Drizzle ORM                 |
| Auth             | JWT (jose) + argon2 password hashing     |
| Validation       | Zod (shared FE/BE schemas)               |
| Message Queue    | CloudAMQP (RabbitMQ via amqplib)         |
| UI Components    | Tailwind CSS 4 + shadcn-svelte + bits-ui |
| Icons            | Lucide                                   |
| Seat Map Builder | Konva (svelte-konva)                     |
| Charts           | LayerChart                               |
| Carousel         | Embla Carousel                           |
| Deployment       | Render (svelte-adapter-bun)              |

---

## 11. Project Structure

```
src/
├── routes/
│   ├── (admin)/admin/          # Admin layout group (sidebar + header)
│   ├── (auth)/                 # Login / Register
│   ├── (customer)/             # Customer-facing pages (navbar + footer)
│   └── api/                    # REST API endpoints
├── lib/
│   ├── components/
│   │   ├── admin/              # Admin-specific components (event editor, seatmap builder)
│   │   ├── customer/           # Customer-specific components (event cards, ticket cards)
│   │   ├── seat-map/           # Shared seat map viewer (SeatItem, SectionBlock, SummaryBar)
│   │   └── ui/                 # shadcn-svelte primitives (button, badge, popover, etc.)
│   ├── server/
│   │   ├── auth/               # JWT, password hashing, guards
│   │   ├── db/                 # Drizzle schema, client, seed scripts
│   │   ├── mq/                 # AMQP connection (CloudAMQP)
│   │   ├── services/           # Business logic layer
│   │   ├── validators/         # Domain validators (seat overlap, disabled seats)
│   │   ├── config.ts           # Env validation (Zod, fail-fast)
│   │   ├── errors.ts           # AppError class + error catalog
│   │   └── handler.ts          # apiHandler wrapper
│   ├── shared/
│   │   └── schemas/            # Zod schemas (shared FE/BE)
│   ├── stores/                 # Svelte 5 runes stores (event-create, seat-selection, toast)
│   ├── types/                  # TypeScript types (db, event-detail, purchase, seat-map)
│   └── utils/                  # Utilities (api, datetime, price, seat-label, ticket-code)
├── hooks.server.ts             # Auth + Security Headers middleware (sequence)
└── app.html                    # HTML shell

```
