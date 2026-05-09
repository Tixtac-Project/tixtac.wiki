# Queue System

TixTac sử dụng hai hệ thống queue riêng biệt, phục vụ hai mục đích khác nhau:

| Hệ thống          | Công nghệ            | Mục đích                                                        |
| ----------------- | -------------------- | --------------------------------------------------------------- |
| **Message Queue** | CloudAMQP (RabbitMQ) | Tự động nhả ghế hết hạn sau khi giữ chỗ                         |
| **Virtual Queue** | Upstash Redis        | Giới hạn người dùng đồng thời theo từng event, chống quá tải DB |

---

## 1. Message Queue — Tự động nhả ghế hết hạn

### 1.1 Tại sao cần Message Queue?

Khi user giữ ghế (hold seat), hệ thống tạo một đơn hàng `pending` với thời hạn `SEAT_LOCK_DURATION` (mặc định 600 giây = 10 phút). Sau thời gian này, nếu user không thanh toán, ghế phải được nhả về trạng thái `available`.

**Vấn đề:** Không thể dùng `setTimeout` trong Node.js/Bun vì:

- Server restart → mất tất cả timer
- Scale nhiều instance → timer chạy trên instance nào?
- Không reliable ở scale lớn

**Giải pháp:** Dùng **Delayed Message** trong RabbitMQ — message được publish với TTL, khi TTL hết hạn sẽ được chuyển đến queue xử lý thông qua **Dead Letter Exchange (DLX)**.

### 1.2 Kiến trúc Message Queue

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CloudAMQP (RabbitMQ)                         │
│                                                                     │
│  ┌──────────────┐     ┌──────────────────┐     ┌────────────────┐  │
│  │ tixtac.main  │────▶│ tixtac.order     │────▶│ tixtac.release │  │
│  │  (exchange)  │     │   .delay         │     │   -dlx         │  │
│  │              │     │ TTL = 600s       │     │   (exchange)   │  │
│  └──────────────┘     │ DLX → release-dlx│     └───────┬────────┘  │
│                       └──────────────────┘             │           │
│                                                        ▼           │
│                       ┌──────────────────┐     ┌────────────────┐  │
│                       │ tixtac.order     │     │ tixtac.order   │  │
│                       │ .release-process │◀────│ .release-      │  │
│                       │ .retry           │     │ process        │  │
│                       │ TTL = 10s        │     │ (main queue)   │  │
│                       └──────────────────┘     └───────┬────────┘  │
│                                                        │           │
│                       ┌──────────────────┐             │           │
│                       │ tixtac.order     │◀────────────┘           │
│                       │ .release-process │  (max 3 retries)       │
│                       │ .dlq             │                         │
│                       └──────────────────┘                         │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.3 Topology chi tiết

| Thành phần                           | Loại              | Mô tả                                        |
| ------------------------------------ | ----------------- | -------------------------------------------- |
| `tixtac.main`                        | Exchange (direct) | Nhận message từ publisher                    |
| `tixtac.release-dlx`                 | Exchange (direct) | Dead-letter exchange cho delay queue         |
| `tixtac.order.delay`                 | Queue             | Delay queue, TTL = `SEAT_LOCK_DURATION` giây |
| `tixtac.order.release-process`       | Queue             | Queue xử lý chính, consumer lắng nghe        |
| `tixtac.order.release-process.retry` | Queue             | Retry queue, TTL = 10s                       |
| `tixtac.order.release-process.dlq`   | Queue             | Dead Letter Queue — lỗi sau 3 lần retry      |

### 1.4 Flow xử lý

```
1. PUBLISH (purchase.service.ts)
   User hold seats thành công
   └─▶ publishOrderTimeout(orderId)
       └─▶ Publish message { orderId } vào tixtac.main
           routing_key = "order-hold"
           expiration = SEAT_LOCK_DURATION * 1000 ms

2. DELAY (RabbitMQ)
   Message nằm trong tixtac.order.delay
   TTL hết hạn → Dead-letter đến tixtac.release-dlx
   routing_key = "release-task"

3. CONSUME (consumer.ts)
   Worker nhận message từ tixtac.order.release-process
   └─▶ orderService.releaseExpiredOrder(orderId)
       ├─ order không tồn tại? → skip (idempotent)
       ├─ status !== 'pending'? → skip (đã thanh toán/hủy)
       ├─ expiresAt > now? → skip (message đến sớm)
       └─ status = 'pending' & expiresAt <= now
           ├─ UPDATE seats SET status = 'available'
           ├─ UPDATE order SET status = 'cancelled'
           └─ Emit SSE event cho FE cập nhật realtime

4. RETRY (nếu lỗi hệ thống)
   ├─ retries < 3 → gửi vào tixtac.order.release-process.retry
   │   Sau 10s → dead-letter quay lại release-process
   └─ retries >= 3 → gửi vào DLQ (cần xử lý thủ công)

5. AUTO-RESTART (consumer.ts)
   Channel đóng → reconnect với exponential backoff (max 30s)
```

### 1.5 Code Reference

| File                                                                    | Vai trò                                        |
| ----------------------------------------------------------------------- | ---------------------------------------------- |
| [`src/lib/server/mq/initMQ.ts`](../src/lib/server/mq/initMQ.ts)         | Khởi tạo topology: exchanges, queues, bindings |
| [`src/lib/server/mq/connection.ts`](../src/lib/server/mq/connection.ts) | Singleton connection + channel management      |
| [`src/lib/server/mq/publisher.ts`](../src/lib/server/mq/publisher.ts)   | `publishOrderTimeout(orderId)`                 |
| [`src/lib/server/mq/consumer.ts`](../src/lib/server/mq/consumer.ts)     | Worker: consume + retry + DLQ logic            |

### 1.6 Message Payload

```json
{ "orderId": 123 }
```

Chỉ chứa `orderId` — consumer tự tra DB để lấy thông tin mới nhất, tránh stale data.

---

## 2. Virtual Queue — Per-event Semaphore

### 2.1 Tại sao cần Virtual Queue?

Khi nhiều sự kiện hot đồng thời mở bán vé, tổng số concurrent transactions `SELECT ... FOR UPDATE` có thể làm quá tải connection pool của database.

**Vấn đề với global cap:** Nếu dùng một giới hạn toàn cục (`MAX_CONCURRENT_USERS = 200`), các event hot sẽ chiếm hết toàn bộ slot — user đang book vé cho một event nhỏ, ít người quan tâm vẫn bị đẩy vào hàng chờ một cách vô lý (**cross-event starvation**). Đồng thời, một event đã gần sold-out không nên cho 200 người cùng vào tranh nhau 3 ghế còn lại.

**Giải pháp:** **Per-event semaphore với dynamic cap** — mỗi event có một cap riêng, được tính toán động dựa trên số ghế còn lại, cô lập áp lực database theo từng event và tránh lãng phí slot.

### 2.2 Cấu trúc dữ liệu Redis

| Key                            | Type   | Mô tả                                                     | TTL         |
| ------------------------------ | ------ | --------------------------------------------------------- | ----------- |
| `active_users:{eventId}`       | ZSET   | User đang active trong event (score = expiresAt)          | —           |
| `waiting_queue:{eventId}`      | ZSET   | User đang chờ trong event (score = joinTime)              | —           |
| `user_current_queue:{userId}`  | String | eventId mà user đang tham gia                             | 65s / 3600s |
| `confirmed:{eventId}:{userId}` | String | Flag user đã confirm slot                                 | 305s        |
| `queue:active_events`          | SET    | Tập hợp các eventId đang có queue (cả active lẫn waiting) | —           |
| `queue:cap:{eventId}`          | String | Dynamic cap của event này                                 | —           |

> **`queue:active_events`:** Event được thêm vào SET khi user đầu tiên join queue. Event bị xóa khỏi SET khi cả `active_users:{eventId}` lẫn `waiting_queue:{eventId}` đều rỗng. Worker sweep chỉ duyệt các event đang thực sự có hoạt động. Để tránh memory leak (event ID tồn tại mãi nếu cleanup logic bị miss), step 5 của worker sweep bao gồm cả defensive check: nếu `ZCARD` cả active lẫn waiting đều bằng 0 → force remove khỏi SET.

### 2.3 Flow — Join Queue

User gọi `POST /api/events/{eventId}/queue`:

```
queueService.joinQueue(userId, eventId)
  │  [Lua Script — Atomic, single round-trip]
  │
  ├─ 0. Cross-queue guard (user-level)
  │   GET user_current_queue:{userId}
  │   Nếu đang ở event khác → 409 QUEUE_ALREADY_JOINED
  │   Một user chỉ được join queue 1 event tại một thời điểm —
  │   constraint này độc lập với per-event cap.
  │
  ├─ 1. Already active?
  │   ZSCORE active_users:{eventId} userId
  │   Nếu score > now → return status: "active" + token
  │
  ├─ 2. Already waiting?
  │   ZRANK waiting_queue:{eventId} userId
  │   Nếu có → return status: "waiting" + position
  │
  ├─ 3. Còn slot trống trong event này?
  │   cap = GET queue:cap:{eventId} ?? DEFAULT_EVENT_CAP
  │   activeCount = ZCOUNT active_users score > now
  │   Nếu activeCount < cap → promote ngay
  │   ├─ ZADD active_users (expiresAt = now + GRACE_PERIOD)
  │   ├─ SET user_current_queue (TTL = GRACE_PERIOD + 5s)
  │   ├─ SADD queue:active_events eventId
  │   └─ return status: "active" + JWE token (GRACE_PERIOD giây)
  │
  └─ 4. Hết slot → xếp hàng
      ├─ ZADD waiting_queue (NX, score = now)
      ├─ SET user_current_queue (TTL = 3600s)
      ├─ SADD queue:active_events eventId
      └─ return status: "waiting" + position
```

> **Quan trọng:** Lua script không thể query DB. Nếu `queue:cap:{eventId}` chưa tồn tại (event vừa publish, chưa qua lần worker sweep đầu tiên), cap mặc định là `DEFAULT_EVENT_CAP`. Dynamic cap đầy đủ (`min(MAX_PER_EVENT_CAP, ceil(remaining * 0.1))`) chỉ được tính và cache trong worker sweep — không phải trong join Lua script.

### 2.4 Flow — Confirm Slot (Gia hạn)

User bấm "Vào mua vé" sau khi được promote:

```
POST /api/events/{eventId}/queue/confirm
  │
  └─ queueService.confirmSlot(userId, eventId)
      │  [Lua Script — Atomic]
      │
      ├─ ZSCORE active_users:{eventId} userId
      │   Nếu score <= now → 410 QUEUE_SESSION_EXPIRED
      │
      ├─ GET confirmed:{eventId}:{userId}
      │   Nếu đã confirm → return expiresAt hiện tại (idempotent)
      │   Lý do không extend: chống abuse — user không thể spam
      │   /confirm để kéo dài session vô hạn.
      │
      └─ Chưa confirm → gia hạn
          ├─ ZADD active_users (newExpiresAt = now + ACCESS_TOKEN_DURATION)
          ├─ SET user_current_queue (TTL = ACCESS_TOKEN_DURATION + 5s)
          ├─ SET confirmed flag (TTL = ACCESS_TOKEN_DURATION + 5s)
          └─ return JWE token (ACCESS_TOKEN_DURATION giây)
```

### 2.5 Grace Period & Token Lifecycle (Per-event)

```
Promote (auto)          Confirm (manual)        Full duration
    │                       │                       │
    ├── GRACE_PERIOD ──────┤── ACCESS_TOKEN ────────┤
    │  (mặc định 60s)       │  DURATION (mặc định   │
    │  short token          │  300s)                │
    │                       │  long token           │
    │                       │                       │
    ▼                       ▼                       ▼
  JWE token              JWE token              Hết hạn
  exp = GRACE_           exp = ACCESS_          → Worker dọn
  PERIOD                 TOKEN_DURATION
```

- **Promote:** User được tự động đưa vào active với grace period (mặc định **60 giây**).
- **Confirm:** User phải chủ động gọi API `/confirm` để được gia hạn lên `ACCESS_TOKEN_DURATION` (mặc định **300 giây** = 5 phút).
- **Hết hạn grace:** Nếu user được promote nhưng không confirm trong grace period, slot được release và worker sẽ promote người tiếp theo trong `waiting_queue` **của cùng event đó**.
- **User rời trang rồi quay lại:** Token grace period vẫn còn hiệu lực. Khi quay lại, FE gọi `GET .../queue/status` → nếu score vẫn > now → trả về `status: "active"` + token còn hạn → user tiếp tục bình thường, không mất slot. Nếu đã hết grace mà chưa confirm → slot đã bị thu hồi → user cần join queue lại từ đầu (không giữ vị trí cũ). 60 giây là đủ để cover hầu hết trường hợp accidental tab close.

### 2.6 Flow — Get Queue Status (Polling)

```
GET /api/events/{eventId}/queue/status
  │
  └─ queueService.getQueueStatus(userId, eventId)
      │
      ├─ ZSCORE active_users:{eventId} userId
      │   Nếu score > now → status: "active"
      │   ├─ Token còn ≤ 30s → mint fresh token, return
      │   └─ Token còn > 30s → return null token (re-use existing)
      │
      ├─ ZRANK waiting_queue:{eventId} userId
      │   Nếu có → status: "waiting" + position
      │
      ├─ GET user_current_queue:{userId}
      │   Nếu đang ở event khác → status: "other" + eventId
      │
      └─ status: "none" (chưa join queue)
```

> **Wait time estimation (future):** Với per-event model, có thể estimate thời gian chờ từ `position` và `cap`: `estimatedWait = ceil(position / cap) * AVG_SESSION_DURATION`. Hiện chưa implement — FE hiển thị số thứ tự (`Bạn đứng thứ 12 trong hàng chờ`).

### 2.7 Flow — Leave Queue

```
DELETE /api/events/{eventId}/queue
  │
  └─ queueService.leaveQueue(userId, eventId)
      │  [Lua Script — Atomic]
      │
      ├─ GET user_current_queue:{userId}
      │   Chỉ xóa nếu vẫn mapping đến eventId này
      │   (chống race condition: user đã join event khác)
      │
      ├─ DEL user_current_queue:{userId}
      ├─ ZREM active_users:{eventId} userId
      ├─ ZREM waiting_queue:{eventId} userId
      ├─ DEL confirmed:{eventId}:{userId}
      └─ return { success: true }
```

> **Khi nào FE gọi leave?**
>
> - User bấm nút "Rời hàng chờ" trên waiting screen
> - User chủ động thoát khỏi trang chọn ghế (đã confirm)
> - Worker sweep cũng tự dọn user hết hạn — không cần FE gọi `beforeunload`

### 2.8 Token (JWE Encrypted)

Access token cho khu vực chọn ghế được mã hóa bằng JWE (JSON Web Encryption):

```
Header:  { alg: "dir", enc: "A256GCM" }
Payload: {
  sub: 123,           // userId
  event_id: 5,        // eventId
  type: "seat_access",
  iat: 1716000000,
  exp: 1716000300     // 5 phút
}
```

**Tại sao JWE thay vì JWT?** Payload được mã hóa hoàn toàn, không thể đọc được từ phía client — bảo vệ thông tin người dùng và chống giả mạo token.

### 2.9 Frontend Reconnect Flow

Khi user load/reload trang chọn ghế (từ URL trực tiếp, back button, hoặc resume sau khi close tab):

```
1. Gọi GET /api/events/{eventId}/queue/status
   │
   ├─ status = "active" + token còn hạn
   │   → vào thẳng seat selection UI
   │
   ├─ status = "active" + token hết hạn (< 30s)
   │   → tự động gọi /confirm để gia hạn
   │   → nếu confirm thành công → vào seat selection
   │   → nếu confirm thất bại (session expired) → join lại từ đầu
   │
   ├─ status = "waiting" + position
   │   → hiện waiting screen, polling định kỳ (mỗi 3–5s)
   │
   ├─ status = "other"
   │   → user đang có queue ở event khác
   │   → hiện thông báo + lựa chọn rời queue cũ để join event này
   │
   └─ status = "none"
       → gọi POST .../queue để join (hoặc hiện nút "Tham gia hàng chờ")
```

> **Polling interval:** Khi đang `waiting`, FE poll `GET .../queue/status` mỗi 3–5 giây. Khi status chuyển thành `active`, tự động chuyển sang seat selection. Tránh poll quá nhanh gây tải Redis không cần thiết.

### 2.10 Worker Sweep — Dọn dẹp & Recalculate Cap (mỗi 5 giây)

```
for (const eventId of SMEMBERS queue:active_events) {
  // 1. Dọn user hết hạn khỏi active_users
  ZREMRANGEBYSCORE active_users:{eventId} -inf {now}

  // 2. Tính lại dynamic cap dựa trên ghế còn lại
  const remaining = SELECT COUNT(*) FROM seats
    JOIN event_shows ON seats.show_id = event_shows.id
    WHERE event_shows.event_id = {eventId}
      AND seats.status = 'available'
  const cap = Math.min(MAX_PER_EVENT_CAP, Math.ceil(remaining * 0.1)) || DEFAULT_EVENT_CAP
  SET queue:cap:{eventId} {cap}

  // 3. Đếm slot trống sau khi dọn
  const activeCount = ZCOUNT active_users:{eventId} {now} +inf
  const slots = cap - activeCount

  // 4. Promote user từ waiting_queue của event này
  if (slots > 0) {
    const promoted = ZPOPMIN waiting_queue:{eventId} {slots}
    for (const userId of promoted) {
      ZADD active_users:{eventId} (expiresAt = now + GRACE_PERIOD * 1000)
      SET user_current_queue:{userId} {eventId} EX {GRACE_PERIOD + 5}
    }
  }

  // 5. Cleanup + defensive memory-leak guard
  if (activeCount === 0 && ZCARD waiting_queue:{eventId} === 0) {
    SREM queue:active_events {eventId}
    DEL queue:cap:{eventId}
  }
}
```

> **Tại sao tính lại cap trong worker?** Khi ghế dần bán hết, cap tự thu hẹp lại theo tỉ lệ 10% — tránh promote nhiều người vào một event chỉ còn vài ghế. Ngược lại, nếu admin tăng capacity (thêm suất diễn mới), cap cũng tự mở rộng.

> **Multi-instance safety:** Nếu scale lên 2+ instances, chỉ **một instance** được chạy worker sweep (set `ENABLE_QUEUE_WORKER=true` trên duy nhất 1 pod). Nếu cần chạy trên nhiều instance, phải thêm distributed lock trước khi sweep mỗi event (`SET queue:sweep_lock:{eventId} 1 NX EX 6`). Document hiện tại giả định single-worker deployment.

### 2.11 Code Reference

| File                                                                                      | Vai trò                                        |
| ----------------------------------------------------------------------------------------- | ---------------------------------------------- |
| [`src/lib/server/services/queue.service.ts`](../src/lib/server/services/queue.service.ts) | Core queue logic: join, confirm, leave, status |
| [`src/lib/server/redis.ts`](../src/lib/server/redis.ts)                                   | Upstash Redis client singleton                 |
| [`src/lib/server/config.ts`](../src/lib/server/config.ts)                                 | Queue tuning: cap, durations, feature flags    |

---

## 3. Rate Limiting (Bảo vệ API)

### 3.1 Architecture

```typescript
// src/lib/server/config.ts
RATE_LIMITER_ENABLED: z.enum(['true', 'false'])
  .default(dev ? 'false' : 'true') // Dev: off, Prod: on
  .transform((v) => v === 'true');
```

### 3.2 Dev/Prod Behavior

| Environment | Default       | Override                                                      |
| ----------- | ------------- | ------------------------------------------------------------- |
| Development | `false` (tắt) | Set `RATE_LIMITER_ENABLED=true` trong `.env` để test          |
| Production  | `true` (bật)  | Set `RATE_LIMITER_ENABLED=false` trong `.env` để tắt khẩn cấp |

### 3.3 Current Limiters

| Limiter                   | Scope | Limit              | Redis Key Prefix      |
| ------------------------- | ----- | ------------------ | --------------------- |
| `forgotPasswordLimiter`   | Email | 3 requests / 1 giờ | `ratelimit:{hash}`    |
| `forgotPasswordIpLimiter` | IP    | 5 requests / 1 giờ | `forgot-pw-ip:{hash}` |

---

## 4. Dev Mode Behavior

Khi chạy local development (`NODE_ENV=development`):

| Component        | Dev Behavior                                                |
| ---------------- | ----------------------------------------------------------- |
| **MQ Worker**    | Tắt (`ENABLE_BACKGROUND_WORKERS` mặc định false trong dev)  |
| **Rate Limiter** | Tắt (`RATE_LIMITER_ENABLED` mặc định false)                 |
| **Redis**        | Cho phép fallback URL rỗng (không crash khi không có Redis) |
| **Resend Email** | Log reset link ra console thay vì gửi thật                  |

> **Tip:** Set `DEFAULT_EVENT_CAP=2` và `MAX_PER_EVENT_CAP=3` trong `.env` dev để dễ test queue behavior (chỉ cần mở 2–3 tab là trigger được hàng chờ) mà không cần tạo nhiều concurrent session.

---

## 5. Environment Variables

```bash
# .env.example

# Message Queue (CloudAMQP)
CLOUDAMQP_URL=amqps://user:password@host/vhost

# Redis (Upstash)
UPSTASH_REDIS_REST_URL=https://xxx.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-token

# Virtual Queue — Per-event semaphore
MAX_PER_EVENT_CAP=50           # Ceiling per event (dynamic cap không vượt quá giá trị này)
DEFAULT_EVENT_CAP=10           # Fallback khi queue:cap:{eventId} chưa được tính
QUEUE_GRACE_PERIOD=60          # Thời gian grace sau khi promote (giây), trước khi phải confirm
ACCESS_TOKEN_DURATION=300      # Thời hạn access token sau khi confirm (giây)

# Seat Lock & Auto-release
SEAT_LOCK_DURATION=600         # Thời gian giữ ghế (giây), 600 = 10 phút

# Feature Flags
ENABLE_QUEUE_WORKER=true       # Bật/tắt virtual queue worker sweep (chỉ 1 instance)
ENABLE_BACKGROUND_WORKERS=true # Bật/tắt MQ consumer (order auto-release)
RATE_LIMITER_ENABLED=true      # Bật/tắt rate limiter (dev mặc định false)
```
