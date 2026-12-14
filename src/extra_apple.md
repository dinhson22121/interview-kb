@@@ kafka-consumer-can-cannot | Kafka consumer làm được gì và KHÔNG làm được gì? / What can and what can't a Kafka consumer do? | messaging | kafka,consumer,offset,consumer-group,rebalance,apple | qa | Kafka và messaging
### Tiếng Việt

**Trả lời ngắn:** Consumer Kafka **kéo (pull)** dữ liệu từ broker theo **offset**, và chính consumer (hoặc nhóm của nó) **tự quản vị trí đọc**. Nó đọc lại, nhảy tới offset bất kỳ, tạm dừng được; nhưng **không sửa hay xóa message**, không đọc song song một partition trong cùng group, không đảm bảo thứ tự giữa các partition, và không tự cho "đúng một lần" nếu bạn không thiết kế. Phần này theo tài liệu Kafka, chưa chạy trong môi trường này.

**1. Làm được**

- **Subscribe nhiều topic** (`subscribe`) và để group coordinator chia partition, hoặc **tự chọn partition** (`assign`, không có rebalance).
- **Quản lý offset:** commit tự động hoặc **thủ công** (`commitSync`/`commitAsync`) sau khi xử lý xong; **`seek`** tới offset bất kỳ hoặc theo thời gian (`offsetsForTimes`), nên **phát lại (replay)** dữ liệu còn trong retention.
- **`pause`/`resume`** từng partition (áp lực ngược, backpressure) mà vẫn giữ nhịp `poll()` để không bị đá khỏi group.
- **Nhiều group đọc cùng một topic độc lập**, mỗi group có offset riêng (kiểu publish/subscribe).
- Đọc theo **batch** (`max.poll.records`), tinh chỉnh `fetch.min.bytes`, `fetch.max.wait.ms` để đổi độ trễ lấy throughput.
- Với `isolation.level=read_committed` chỉ thấy message của transaction đã commit.

**2. KHÔNG làm được (và hệ quả)**

- **Không sửa hoặc xóa message:** log chỉ ghi nối thêm; dữ liệu hết hạn theo retention hoặc compaction ([Retention](#kafka-retention)).
- **Trong một group, một partition chỉ có một consumer:** thêm consumer **vượt số partition** thì consumer thừa **ngồi không**. Muốn song song hơn phải tăng số partition ([Topic, partition, group](#kafka-10)).
- **Không có thứ tự toàn cục:** chỉ **trong một partition** mới có thứ tự; giữ thứ tự theo khóa bằng cách cùng key vào cùng partition ([Key](#kafka-11) · [Thứ tự và retry](#kafka-ordering-retry)).
- **Không xác nhận (ack) từng message riêng lẻ:** commit là **một vị trí** (offset). Message lỗi ở giữa không thể "bỏ qua" mà không đẩy sang DLQ hoặc retry topic ([DLQ](#kafka-13)).
- **Không an toàn đa luồng:** `KafkaConsumer` **không thread-safe** (trừ `wakeup()`); mô hình đúng là một consumer một luồng, rồi giao việc cho thread pool cẩn thận về thứ tự và commit.
- **Không bị đẩy (push):** nếu xử lý giữa hai lần `poll()` lâu hơn **`max.poll.interval.ms`**, consumer bị coi là chết và **rebalance**; sai `session.timeout.ms`/heartbeat cũng vậy ([Rebalance và lag](#kafka-14)).
- **Không đọc được dữ liệu đã hết retention**, và với `read_committed` không đọc quá **last stable offset**.
- **Không tự đảm bảo "exactly-once":** mặc định là **at-least-once** nếu commit sau xử lý (có thể trùng khi consumer chết giữa chừng), **at-most-once** nếu commit trước (có thể mất). Cần consumer idempotent hoặc transaction ([Giao hàng](#kafka-12) · [Consumer chết giữa chừng](#kafka-consumer-crash-idempotent)).
- **Không biết lag của mình nếu không đo:** theo dõi consumer lag bằng công cụ hoặc metric.

**3. Câu trả lời tốt**

"Consumer kéo dữ liệu theo offset, tự quản vị trí nên replay và seek được, pause/resume để chịu tải. Nhưng nó không sửa dữ liệu, mỗi partition chỉ một consumer trong group nên song song bị chặn bởi số partition, thứ tự chỉ trong partition, commit là một vị trí chứ không phải ack từng message, và exactly-once phải do mình thiết kế bằng idempotency."

### English

**Short answer:** A Kafka consumer **pulls** data from the broker by **offset**, and the consumer (or its group) **manages its own read position**. It can re-read, jump to any offset and pause; but it **cannot modify or delete messages**, cannot read one partition in parallel within a group, does not guarantee order across partitions, and does not give "exactly once" unless you design for it. This follows the Kafka documentation and was not run in this environment.

**1. What it can do**

- **Subscribe to several topics** (`subscribe`) and let the group coordinator assign partitions, or **pick partitions itself** (`assign`, no rebalance).
- **Manage offsets:** commit automatically or **manually** (`commitSync`/`commitAsync`) after processing; **`seek`** to any offset or a timestamp (`offsetsForTimes`), so it can **replay** data still inside retention.
- **`pause`/`resume`** individual partitions (backpressure) while still calling `poll()` regularly so the group does not evict it.
- **Several groups read the same topic independently**, each with its own offsets (publish/subscribe style).
- Read in **batches** (`max.poll.records`), tune `fetch.min.bytes` and `fetch.max.wait.ms` to trade latency for throughput.
- With `isolation.level=read_committed` it only sees committed transactions.

**2. What it cannot do (and the consequences)**

- **Cannot modify or delete messages:** the log is append-only; data expires through retention or compaction ([Retention](#kafka-retention)).
- **Within a group a partition has exactly one consumer:** adding consumers **beyond the partition count** leaves the extras **idle**. More parallelism needs more partitions ([Topics, partitions, groups](#kafka-10)).
- **No global ordering:** order exists **only within a partition**; keep per-key order by sending the same key to the same partition ([Key](#kafka-11) · [Ordering and retry](#kafka-ordering-retry)).
- **Cannot ack individual messages:** a commit is **a single position** (offset). A failing message in the middle cannot be "skipped" without sending it to a DLQ or retry topic ([DLQ](#kafka-13)).
- **Not thread-safe:** `KafkaConsumer` is **not thread-safe** (except `wakeup()`); the right model is one consumer per thread, handing work to a thread pool with care for ordering and commits.
- **No push:** if processing between two `poll()` calls exceeds **`max.poll.interval.ms`**, the consumer is considered dead and the group **rebalances**; wrong `session.timeout.ms`/heartbeat settings have the same effect ([Rebalance and lag](#kafka-14)).
- **Cannot read data past retention**, and with `read_committed` cannot read beyond the **last stable offset**.
- **Does not give "exactly once" by itself:** the default is **at-least-once** if you commit after processing (duplicates when it dies midway), **at-most-once** if you commit before (possible loss). You need idempotent consumers or transactions ([Delivery guarantees](#kafka-12) · [Consumer dying midway](#kafka-consumer-crash-idempotent)).
- **Does not tell you its own lag unless you measure it:** monitor consumer lag with tools or metrics.

**3. A good answer**

"A consumer pulls by offset and manages its own position, so it can replay, seek, and pause/resume under load. But it cannot change data, each partition has one consumer per group so parallelism is capped by partition count, ordering holds only inside a partition, a commit is a position rather than a per-message ack, and exactly-once is something I design with idempotency."

@@@ redis-internals | Redis được xây dựng bên trong thế nào? Vòng lặp sự kiện đơn luồng, cấu trúc dữ liệu, hết hạn, lưu trữ. / How is Redis built inside? Single-threaded event loop, data structures, expiry, persistence. | data | redis,internals,event-loop,skiplist,rdb,aof,apple | qa | Cache và Redis
### Tiếng Việt

**Trả lời ngắn:** Redis là **kho dữ liệu trong bộ nhớ** với **một luồng chính chạy các lệnh tuần tự** qua **vòng lặp sự kiện** (I/O multiplexing như epoll). Vì không có khóa tranh chấp, dữ liệu nằm trong RAM và cấu trúc dữ liệu được chọn cẩn thận, mỗi lệnh thường mất micro giây. Phần này theo tài liệu Redis; chi tiết thay đổi theo phiên bản, hãy kiểm tra bản bạn dùng; chưa chạy trong môi trường này.

**1. Luồng thực thi**

- **Một luồng thực thi lệnh**: nhận lệnh từ nhiều kết nối nhờ **epoll/kqueue**, chạy lần lượt rồi trả kết quả. Mỗi lệnh **nguyên tử** vì không có lệnh nào chen giữa, nên `INCR` không cần khóa.
- Từ **Redis 6** có thể bật **I/O threads** để đọc/ghi socket song song, **nhưng lệnh vẫn thực thi trên luồng chính**. Một số việc nền (đóng file, giải phóng bộ nhớ lazy-free, fsync AOF) chạy ở luồng riêng.
- Hệ quả: **một lệnh chậm chặn tất cả**: `KEYS *`, xóa key khổng lồ bằng `DEL`, `SORT`/`SMEMBERS` trên tập lớn, script Lua dài. Dùng `SCAN`, `UNLINK`, chia nhỏ key lớn.

**2. Cấu trúc dữ liệu bên dưới (mã hóa tiết kiệm bộ nhớ)**

| Kiểu | Biểu diễn bên trong (tùy kích thước) |
|---|---|
| String | **SDS** (simple dynamic string) kèm độ dài, an toàn nhị phân; số nguyên và chuỗi ngắn được mã hóa gọn (`int`, `embstr`, `raw`) |
| Hash | **listpack** khi nhỏ, **bảng băm** (`dict`) khi lớn |
| List | **quicklist** (danh sách liên kết các listpack) |
| Set | **intset** khi toàn số nguyên nhỏ, nếu không thì bảng băm |
| Sorted set | **listpack** khi nhỏ; khi lớn là **skiplist + bảng băm**: skiplist cho thứ tự và truy vấn khoảng `O(log n)`, bảng băm cho tra cứu theo member `O(1)` |
| Stream | **radix tree** chứa các listpack |

- **Bảng băm** dùng **rehash tăng dần**: giữ hai bảng và chuyển dần từng bucket, tránh một lần rehash chặn cả luồng.
- Nhỏ thì dùng listpack (mảng liên tục, ít con trỏ) vì tiết kiệm bộ nhớ và thân thiện cache CPU; vượt ngưỡng cấu hình thì chuyển sang cấu trúc lớn.
- Bộ cấp phát bộ nhớ thường là **jemalloc**.

**3. Hết hạn và đẩy dữ liệu ra khi đầy**

- **Hết hạn kiểu lười + chủ động:** key bị xóa khi **truy cập thấy đã hết hạn** (lazy), và một tác vụ định kỳ **lấy mẫu ngẫu nhiên** các key có TTL để xóa (active). Nên key hết hạn có thể tồn tại một lúc trước khi bị dọn.
- Khi chạm `maxmemory`, **chính sách eviction** quyết định (`allkeys-lru`, `volatile-lfu`, `noeviction`...) và dùng **LRU/LFU xấp xỉ** (lấy mẫu) thay vì danh sách LRU chính xác để tiết kiệm bộ nhớ ([HA và bộ nhớ đầy](#redis-ha)).

**4. Lưu trữ và nhân bản**

- **RDB:** chụp ảnh toàn bộ dữ liệu theo chu kỳ bằng **`fork()`**; tiến trình con ghi file, nhờ **copy-on-write** nên luồng chính vẫn phục vụ. Gọn, khôi phục nhanh, nhưng có thể **mất dữ liệu từ lần chụp cuối**; `fork` trên dữ liệu rất lớn có thể gây **gián đoạn ngắn**.
- **AOF:** ghi nối thêm từng lệnh ghi; `appendfsync` là `always` (an toàn nhất, chậm), `everysec` (mất tối đa khoảng 1 giây, thường dùng) hoặc `no`. AOF được **viết lại (rewrite)** định kỳ để không phình mãi. Có thể dùng **cả hai**.
- **Nhân bản bất đồng bộ** master-replica; **Sentinel** cho failover, **Cluster** chia dữ liệu theo **16.384 hash slot** ([Redis HA](#redis-ha)). Vì bất đồng bộ nên failover có thể **mất vài ghi gần nhất**.

**5. Vì sao nhanh và đánh đổi**

Dữ liệu trong RAM, không khóa, cấu trúc phù hợp, giao thức đơn giản, I/O multiplexing ([Kiểu dữ liệu và vì sao nhanh](#redis-structures)). Đánh đổi: **dung lượng bị giới hạn bởi RAM**, một lệnh nặng làm chậm tất cả, và độ bền phụ thuộc cấu hình persistence.

**6. Câu trả lời tốt**

"Redis chạy lệnh trên một luồng bằng event loop nên mỗi lệnh nguyên tử và không cần khóa; I/O threads chỉ để đọc ghi socket. Dữ liệu dùng mã hóa nhỏ gọn (listpack, skiplist cho sorted set), key hết hạn theo cách lazy cộng lấy mẫu chủ động, và độ bền qua RDB fork copy-on-write hoặc AOF. Cái giá là một lệnh chậm chặn tất cả."

### English

**Short answer:** Redis is an **in-memory data store** with **one main thread executing commands sequentially** through an **event loop** (I/O multiplexing such as epoll). With no lock contention, data in RAM and carefully chosen data structures, a command usually takes microseconds. This follows the Redis documentation; details vary by version, so check the one you use; not run in this environment.

**1. Execution model**

- **One thread executes commands**: it receives commands from many connections via **epoll/kqueue**, runs them one by one and replies. Each command is **atomic** because nothing interleaves, so `INCR` needs no lock.
- Since **Redis 6** you can enable **I/O threads** to read/write sockets in parallel, **but commands still execute on the main thread**. Some background work (closing files, lazy-free memory release, AOF fsync) runs on separate threads.
- Consequence: **one slow command blocks everything**: `KEYS *`, deleting a huge key with `DEL`, `SORT`/`SMEMBERS` on large sets, long Lua scripts. Use `SCAN`, `UNLINK`, and split big keys.

**2. Underlying data structures (memory-efficient encodings)**

| Type | Internal representation (depends on size) |
|---|---|
| String | **SDS** (simple dynamic string) with a length, binary-safe; integers and short strings are encoded compactly (`int`, `embstr`, `raw`) |
| Hash | **listpack** when small, **hash table** (`dict`) when large |
| List | **quicklist** (a linked list of listpacks) |
| Set | **intset** when all small integers, otherwise a hash table |
| Sorted set | **listpack** when small; when large a **skiplist + hash table**: the skiplist gives ordering and range queries in `O(log n)`, the hash table gives member lookup in `O(1)` |
| Stream | a **radix tree** holding listpacks |

- The **hash table** uses **incremental rehashing**: it keeps two tables and moves buckets gradually, so no single rehash blocks the thread.
- Small values use listpack (a contiguous array with few pointers) which saves memory and is CPU-cache friendly; above configured thresholds they convert to the bigger structure.
- The memory allocator is usually **jemalloc**.

**3. Expiry and eviction when full**

- **Expiry is lazy plus active:** a key is removed when **an access finds it expired** (lazy), and a periodic task **randomly samples** keys with TTLs to delete (active). So an expired key may linger briefly before cleanup.
- At `maxmemory`, the **eviction policy** decides (`allkeys-lru`, `volatile-lfu`, `noeviction`...) and uses **approximate LRU/LFU** (sampling) rather than an exact LRU list to save memory ([HA and full memory](#redis-ha)).

**4. Persistence and replication**

- **RDB:** periodic full snapshots using **`fork()`**; the child process writes the file, and thanks to **copy-on-write** the main thread keeps serving. Compact, fast to restore, but you may **lose data since the last snapshot**; `fork` on very large datasets can cause a **short pause**.
- **AOF:** appends every write command; `appendfsync` is `always` (safest, slow), `everysec` (lose at most about 1 second, the common choice) or `no`. AOF is **rewritten** periodically so it does not grow forever. You can use **both**.
- **Asynchronous replication** master-replica; **Sentinel** for failover, **Cluster** shards data over **16,384 hash slots** ([Redis HA](#redis-ha)). Being asynchronous, failover can **lose the last few writes**.

**5. Why it is fast, and the trade-offs**

Data in RAM, no locks, fitting structures, a simple protocol, I/O multiplexing ([Data types and why it is fast](#redis-structures)). Trade-offs: **capacity is bounded by RAM**, one heavy command slows everything, and durability depends on persistence settings.

**6. A good answer**

"Redis runs commands on one thread via an event loop, so each command is atomic with no locks; I/O threads only help with socket reads and writes. It uses compact encodings (listpack, a skiplist for sorted sets), expires keys lazily plus active sampling, and gets durability from RDB fork with copy-on-write or AOF. The price is that one slow command blocks everything."

@@@ prod-slow-low-traffic | Dịch vụ chậm dù lưu lượng thấp: debug thế nào? / A service is slow even under low traffic: how do you debug it? | devops | latency,debugging,warm-up,jit,timeouts,dns,apple | qa | Production troubleshooting
### Tiếng Việt

**Trả lời ngắn:** Chậm khi **tải thấp** nghĩa là nguyên nhân **không phải cạn tài nguyên do đông người**, mà là **mỗi request tự nó chậm** (làm việc thừa, chờ thứ chậm) hoặc **hệ thống "lạnh"** (cache, JIT, kết nối). Làm khác với bài chậm khi tải cao ([Latency vọt lên](#prod-latency-spikes)). Phương pháp: **tái hiện một request chậm, trace nó, xem thời gian nằm ở đâu**. Phần này là phương pháp, chưa chạy trong môi trường này.

**1. Bắt đầu**

1. **Xác định phạm vi và quy luật:** chậm với mọi request hay một loại? mọi instance hay một? **mọi lúc hay chỉ request đầu sau lúc yên tĩnh** (dấu hiệu "lạnh")? bắt đầu từ khi nào, có trùng deploy hoặc thay đổi cấu hình?
2. **Trace một request chậm** ([Tracing](#prod-distributed-tracing)): span nào dài nhất, tách thời gian **ứng dụng, DB, gọi dịch vụ khác, mạng**. Không có trace thì log thời gian từng bước hoặc thread dump khi đang chậm.
3. **So sánh với một request nhanh** cùng endpoint: khác tham số, khác dữ liệu, khác đường mã?

**2. Nguyên nhân hay gặp khi tải thấp**

- **Cold start / "lạnh":** JVM chưa **warm-up** (JIT chưa biên dịch, lớp chưa nạp), **cache trống**, **connection pool chưa có kết nối** (phải bắt tay TCP/TLS và xác thực), **lazy initialization** làm request đầu tiên gánh việc khởi tạo. Gặp nhiều với scale-to-zero, serverless, instance mới. Cách xử lý: warm-up chủ động, kết nối tối thiểu (`minimumIdle`), readiness chỉ báo sẵn sàng khi đã khởi động xong ([Khởi động chậm](#sp-startup-slow-diagnose)).
- **Câu truy vấn kém:** **thiếu index, N+1** ([N+1](#jpa-16)), `SELECT *` kéo dữ liệu thừa, truy vấn chậm **ngay cả khi ít người dùng** vì bản thân nó nặng; kế hoạch thực thi sai ([Query chậm](#database-13) · [Tối ưu SQL](#db-query-optimization)).
- **Phụ thuộc chậm:** dịch vụ khác, API ngoài, DNS chậm, **timeout dài** hoặc chờ retry; mỗi request đều trả giá đó ([Cascading failures](#prod-cascading-failures)).
- **Gọi đồng bộ tuần tự** những việc có thể song song; ghi log đồng bộ ra đĩa chậm; serialize/deserialize payload quá lớn.
- **Cấu hình sai tài nguyên:** container bị **giới hạn CPU (throttling)** nên chậm dù tải thấp; heap quá nhỏ gây GC thường xuyên; thread pool quá nhỏ hoặc có `sleep` cố định.
- **Tác vụ nền cạnh tranh:** job theo lịch, batch, backup chạy giữa giờ làm tài nguyên bị chiếm; **GC pause** định kỳ ([GC pause](#jvm-gc-pauses-g1-zgc)).
- **Mạng:** DNS chậm, **keep-alive tắt** nên mỗi request mở kết nối mới, TLS handshake, proxy hoặc cross-region (gọi xa).
- **Khóa:** khóa dòng DB hoặc khóa trong ứng dụng giữ lâu dù ít request ([synchronized chậm](#jc-synchronized-contention)).

**3. Công cụ**

Tracing và metric theo từng bước, **profiler** (JFR, async-profiler) chạy khi chậm, `EXPLAIN ANALYZE` cho truy vấn, `curl -w` để tách thời gian DNS, kết nối, TLS, byte đầu tiên, thread dump, log GC. **Đo trước, sửa sau.**

**4. Câu trả lời tốt**

"Tải thấp mà chậm thì mình không nghĩ tới cạn tài nguyên mà tới việc mỗi request chậm hoặc hệ thống lạnh. Mình xem phạm vi, trace một request chậm để thấy thời gian nằm ở app, DB hay dịch vụ khác, rồi kiểm tra warm-up, kết nối mới, truy vấn thiếu index, timeout của dịch vụ phụ thuộc và giới hạn CPU của container."

### English

**Short answer:** Slow under **low traffic** means the cause is **not resource exhaustion from many users**, but that **each request is itself slow** (extra work, waiting on something slow) or that the **system is "cold"** (cache, JIT, connections). It is a different approach from slowness under high load ([Latency spikes](#prod-latency-spikes)). Method: **reproduce a slow request, trace it, and see where the time goes**. This is a method, not run in this environment.

**1. Start here**

1. **Scope and pattern:** slow for all requests or one kind? all instances or one? **always, or only the first request after a quiet period** (a sign of "cold")? since when, and does it match a deploy or configuration change?
2. **Trace one slow request** ([Tracing](#prod-distributed-tracing)): which span is longest, splitting time across **the application, DB, other service calls, network**. Without traces, log per-step timings or take a thread dump while it is slow.
3. **Compare with a fast request** to the same endpoint: different parameters, different data, different code path?

**2. Common causes under low traffic**

- **Cold start / "cold":** the JVM has not **warmed up** (JIT not compiled, classes not loaded), **empty caches**, **connection pool without connections** (needing TCP/TLS handshake and authentication), **lazy initialization** making the first request pay for setup. Common with scale-to-zero, serverless and new instances. Fixes: proactive warm-up, minimum connections (`minimumIdle`), readiness that only reports ready after startup completes ([Slow startup](#sp-startup-slow-diagnose)).
- **Poor queries:** **missing index, N+1** ([N+1](#jpa-16)), `SELECT *` pulling extra data; the query is slow **even for one user** because it is heavy itself; a bad execution plan ([Slow query](#database-13) · [SQL optimisation](#db-query-optimization)).
- **Slow dependencies:** another service, an external API, slow DNS, **long timeouts** or retry waits; every request pays that cost ([Cascading failures](#prod-cascading-failures)).
- **Sequential synchronous calls** that could run in parallel; synchronous logging to a slow disk; serialising/deserialising oversized payloads.
- **Wrong resource configuration:** a container with a **CPU limit (throttling)** is slow even at low load; a heap too small causes frequent GC; a thread pool too small or a fixed `sleep`.
- **Competing background work:** scheduled jobs, batches, backups running mid-day take resources; periodic **GC pauses** ([GC pauses](#jvm-gc-pauses-g1-zgc)).
- **Network:** slow DNS, **keep-alive disabled** so every request opens a new connection, TLS handshakes, a proxy or cross-region calls (far away).
- **Locks:** DB row locks or application locks held long even with few requests ([slow synchronized](#jc-synchronized-contention)).

**3. Tools**

Tracing and per-step metrics, a **profiler** (JFR, async-profiler) run while it is slow, `EXPLAIN ANALYZE` for queries, `curl -w` to split DNS, connect, TLS and first-byte time, thread dumps, GC logs. **Measure first, fix second.**

**4. A good answer**

"Slow under low load makes me think not of exhaustion but of each request being slow or the system being cold. I check scope, trace one slow request to see whether the time is in the app, DB or another service, then check warm-up, new connections, queries missing indexes, dependency timeouts and the container's CPU limit."

@@@ prod-cascading-failures | Cascading failure (lỗi lan truyền) là gì? Phòng thế nào ngoài circuit breaker? / What is a cascading failure and how do you prevent it beyond a circuit breaker? | devops | cascading-failure,timeouts,bulkhead,load-shedding,retry-storm,resilience,apple | qa | Production troubleshooting
### Tiếng Việt

**Trả lời ngắn:** **Cascading failure** là khi **một thành phần chậm hoặc hỏng làm các thành phần phụ thuộc vào nó cạn tài nguyên rồi hỏng theo**, lan ra cả hệ thống. Nguyên nhân gốc thường nhỏ (một dịch vụ chậm) nhưng bị **khuếch đại** bởi timeout dài, retry, và thread/connection bị giữ. **Circuit breaker là một lớp**, cần kèm **timeout, bulkhead, backoff có jitter, load shedding, backpressure**. Phần này theo thực hành phổ biến, chưa chạy trong môi trường này.

**1. Cơ chế lan truyền**

Service B chậm (không hỏng hẳn). Service A gọi B **không có timeout hoặc timeout dài** nên mỗi request của A **giữ một thread và một kết nối** chờ B. Thread pool của A cạn, A cũng **không phục vụ được request khác** (kể cả không liên quan B). Các service gọi A cạn theo. Thêm **retry**: mỗi client thử lại làm B (đang yếu) chịu **nhiều tải hơn** ("retry storm"), nên B không hồi phục được. Một dịch vụ chậm đã kéo cả chuỗi xuống.

**2. Các lớp phòng thủ**

- **Timeout cho mọi lời gọi ra ngoài** (kết nối và đọc), **ngắn và có chủ đích**, đặt theo p99 của phụ thuộc. Không timeout là nguyên nhân số một.
- **Circuit breaker:** sau ngưỡng lỗi/chậm thì **ngắt mạch**, trả lỗi ngay hoặc fallback, cho B thời gian hồi phục; thử lại thăm dò (half-open) ([Circuit breaker](#prod-circuit-breaker) · [Mở quá lâu](#arch-cb-open)).
- **Bulkhead (vách ngăn):** **tách pool thread/kết nối cho từng phụ thuộc**, để B chậm chỉ làm cạn pool của B chứ không nuốt toàn bộ thread của A.
- **Retry đúng cách:** **giới hạn số lần**, **exponential backoff có jitter**, chỉ retry thao tác **idempotent** và lỗi tạm thời, kèm **ngân sách retry** (retry budget) để không nhân tải; retry chỉ ở **một tầng** thay vì mọi tầng cùng retry (nhân thành ba, chín lần...).
- **Load shedding và rate limiting:** khi quá tải thì **từ chối sớm** request ít quan trọng (trả 429/503 kèm `Retry-After`) để bảo vệ phần cốt lõi ([Rate limiter](#lld-rate-limiter-optimize)).
- **Backpressure và hàng đợi có giới hạn:** không để hàng đợi vô hạn tích tụ độ trễ và bộ nhớ ([Hàng đợi và backpressure](#sd-queue-backpressure)).
- **Suy giảm có kiểm soát (graceful degradation):** trả dữ liệu cache cũ, bỏ tính năng phụ (gợi ý, đánh giá) thay vì lỗi cả trang.
- **Cô lập lỗi theo kiến trúc:** tách theo cell/khu vực, dịch vụ tới hạn không phụ thuộc đồng bộ vào dịch vụ phụ.
- **Autoscaling thận trọng:** scale ra có thể **dồn thêm tải** vào phụ thuộc đang yếu hoặc chậm khởi động ([Autoscaling](#sd-autoscaling)).
- **Phát hiện và thử nghiệm:** cảnh báo theo **p99 và độ bão hòa** ([Latency vọt lên](#prod-latency-spikes)), **chaos/load test** để thấy điểm gãy trước production.

**3. Khi sự cố đang xảy ra**

Giảm tải trước: tắt tính năng phụ (feature flag), tăng ngắt mạch, giảm retry, **không restart hàng loạt** (khởi động lại đồng loạt tạo đợt tải mới), khôi phục phụ thuộc cốt lõi trước rồi mở lại dần. Sau đó viết postmortem không đổ lỗi ([Sự cố production](#behavioral-2)).

**4. Câu trả lời tốt**

"Lan truyền xảy ra khi một phụ thuộc chậm làm cạn thread của người gọi và retry nhân tải lên. Mình phòng bằng timeout ngắn cho mọi lời gọi, circuit breaker, bulkhead tách pool, retry có giới hạn với backoff và jitter, load shedding với 429/503, cùng suy giảm có kiểm soát, và kiểm chứng bằng load test."

### English

**Short answer:** A **cascading failure** is when **one slow or failed component exhausts the resources of its dependents, which then fail too**, spreading across the system. The root cause is often small (one slow service) but is **amplified** by long timeouts, retries, and held threads/connections. **A circuit breaker is one layer**; it must be combined with **timeouts, bulkheads, backoff with jitter, load shedding and backpressure**. This follows common practice and was not run in this environment.

**1. How it spreads**

Service B gets slow (not fully down). Service A calls B **with no timeout or a long one**, so each A request **holds a thread and a connection** waiting on B. A's thread pool is exhausted, so A also **cannot serve other requests** (even ones unrelated to B). Callers of A are exhausted in turn. Add **retries**: each client retries, putting **more load** on the already weak B ("retry storm"), so B cannot recover. One slow service drags down the whole chain.

**2. Layers of defence**

- **Timeouts on every outbound call** (connect and read), **short and deliberate**, set from the dependency's p99. Missing timeouts are the number one cause.
- **Circuit breaker:** after an error/slowness threshold it **opens**, failing fast or using a fallback, giving B time to recover; probing retries (half-open) ([Circuit breaker](#prod-circuit-breaker) · [Open too long](#arch-cb-open)).
- **Bulkhead:** **separate thread/connection pools per dependency**, so a slow B only exhausts B's pool and does not swallow all of A's threads.
- **Retry correctly:** **bounded attempts**, **exponential backoff with jitter**, only for **idempotent** operations and transient errors, with a **retry budget** so load is not multiplied; retry at **one layer** rather than every layer retrying (three times, nine times...).
- **Load shedding and rate limiting:** when overloaded, **reject early** the less important requests (429/503 with `Retry-After`) to protect the core ([Rate limiter](#lld-rate-limiter-optimize)).
- **Backpressure and bounded queues:** do not let unbounded queues accumulate latency and memory ([Queues and backpressure](#sd-queue-backpressure)).
- **Graceful degradation:** serve stale cached data, drop secondary features (recommendations, reviews) rather than failing the whole page.
- **Architectural fault isolation:** split by cell/region, and keep critical services from depending synchronously on secondary ones.
- **Careful autoscaling:** scaling out can **push more load** onto a weak dependency or start slowly ([Autoscaling](#sd-autoscaling)).
- **Detection and testing:** alert on **p99 and saturation** ([Latency spikes](#prod-latency-spikes)), and run **chaos/load tests** to find the breaking point before production.

**3. While an incident is happening**

Reduce load first: switch off secondary features (feature flags), tighten the breaker, cut retries, **do not restart everything at once** (a mass restart creates a new load wave), restore the core dependency first and reopen gradually. Then write a blameless postmortem ([Production incident](#behavioral-2)).

**4. A good answer**

"Cascades happen when a slow dependency exhausts the caller's threads and retries multiply load. I prevent them with short timeouts on every call, circuit breakers, bulkheads that separate pools, bounded retries with backoff and jitter, load shedding with 429/503, and graceful degradation, verified with load tests."

@@@ lld-rate-limiter-optimize | Rate limiter: từ bản đơn giản tới bản tối ưu (token bucket O(1), lazy refill, nhiều key, thread-safe, giải phóng bộ nhớ). / Rate limiter: from the simple version to the optimized one (O(1) token bucket, lazy refill, many keys, thread-safe, memory cleanup). | coding | rate-limiter,token-bucket,concurrency,lld,apple | qa | Coding
### Tiếng Việt

**Đề:** thiết kế hàm rate limiter, rồi **tối ưu**. Bài [LLD rate limiter](#lld-rate-limiter) đã có bản **sliding window log** cho giới hạn nhỏ; bài này là **bước tối ưu** thường được hỏi tiếp, và xem [Thiết kế rate limiter (hệ thống)](#system-design-18) cho phần phân tán.

**1. Vòng tối ưu nên đi (nói to khi phỏng vấn)**

| Bước | Cách làm | Vấn đề |
|---|---|---|
| 1 | **Fixed window counter**: đếm trong mỗi phút | **Bùng nổ ở ranh giới**: 5 request cuối phút + 5 đầu phút kế = 10 trong 2 giây |
| 2 | **Sliding window log**: lưu mọi timestamp | Chính xác nhưng **O(limit) bộ nhớ mỗi key** và dọn timestamp cũ mỗi lần |
| 3 | **Token bucket**: giữ **số token và thời điểm cập nhật cuối**, **nạp lười** khi có request | **O(1) thời gian và bộ nhớ mỗi key**, cho phép **burst có kiểm soát** |

Token bucket: xô chứa tối đa `capacity` token, nạp `refillPerSec` token mỗi giây. Mỗi request lấy 1 token; hết thì từ chối. **Nạp lười** (không cần luồng timer): mỗi lần gọi tính `tokens = min(capacity, tokens + (now - last) × rate)`.

**2. Code (Java 21, đã chạy)**

```java
static final class TokenBucket {
    private final long capacity; private final double refillPerNano; private final LongSupplier nanos;
    private double tokens; private long last;
    TokenBucket(long capacity, double refillPerSec, LongSupplier nanos) {
        this.capacity = capacity; this.refillPerNano = refillPerSec / 1_000_000_000.0;
        this.nanos = nanos; this.tokens = capacity; this.last = nanos.getAsLong(); }
    synchronized boolean tryAcquire() {
        long now = nanos.getAsLong();
        tokens = Math.min(capacity, tokens + (now - last) * refillPerNano); last = now;   // nạp lười
        if (tokens >= 1) { tokens -= 1; return true; }
        return false;
    }
    synchronized boolean idle(long now, long idleNanos) { return now - last > idleNanos; }
}
static final class RateLimiter {
    private final ConcurrentHashMap<String, TokenBucket> buckets = new ConcurrentHashMap<>();
    private final long cap; private final double rate; private final LongSupplier clk;
    RateLimiter(long cap, double ratePerSec, LongSupplier clk) { this.cap = cap; this.rate = ratePerSec; this.clk = clk; }
    boolean allow(String key) { return buckets.computeIfAbsent(key, k -> new TokenBucket(cap, rate, clk)).tryAcquire(); }
    int evictIdle(long idleNanos) {            // gọi định kỳ để bộ nhớ không phình theo số key
        long now = clk.getAsLong(); int n = 0;
        for (var e : buckets.entrySet()) if (e.getValue().idle(now, idleNanos) && buckets.remove(e.getKey(), e.getValue())) n++;
        return n;
    }
}
```

Dùng **đồng hồ tiêm vào** (`LongSupplier`) để test được mà không cần `sleep` ([Chiến lược test](#test-backend-strategy)).

**3. Kết quả kiểm chứng (đã chạy, 16 ca đều qua)**

- 5 request mỗi phút: tại t=0 chỉ **5** request đầu qua (burst bằng dung lượng); sau 12 giây có đúng **1** token nạp lại (5/60 mỗi giây); sau thời gian rất dài token **không vượt capacity**.
- **Ranh giới cửa sổ:** thử 10 request ở giây 59 và 10 ở giây 61: **fixed window cho qua 10**, **token bucket chỉ 5**.
- **Hai key độc lập**; `evictIdle` giải phóng các bucket không dùng.
- **Đồng thời:** 8 thread × 5.000 lần gọi, đồng hồ đứng yên, capacity 1000: **đúng 1000** được phép.

**4. Điểm cần nói thêm**

- **Chọn `idleNanos` ≥ thời gian để bucket đầy lại** (capacity ÷ rate), nếu không việc xóa bucket "reset" giới hạn sớm và cho dư request.
- **Khóa:** `synchronized` trên từng bucket nên hai key không tranh nhau; có thể thay bằng CAS với trạng thái bất biến nếu cần nhanh hơn ([Tranh chấp khóa](#jc-synchronized-contention)).
- **Phân tán nhiều instance:** trạng thái phải chung, thường là **Redis** với script Lua để kiểm tra và trừ token **nguyên tử**; hoặc giới hạn cục bộ chia theo số instance (xấp xỉ). Dùng `Retry-After` và trả **429** ([Mã trạng thái HTTP](#api-http-status-codes)).
- **Chính xác hay nhanh:** sliding window counter (hai cửa sổ có trọng số) là lựa chọn xấp xỉ nằm giữa.
- Dữ liệu key của bạn (IP, user, API key) là tham số thiết kế quan trọng; kẻ tấn công có thể **sinh vô số key** để làm đầy bộ nhớ, nên cần giới hạn số bucket.

### English

**Task:** design a rate-limiter function, then **optimise** it. The [LLD rate limiter](#lld-rate-limiter) article already has a **sliding window log** for small limits; this one is the **optimisation step** usually asked next, and see [Design a rate limiter (system)](#system-design-18) for the distributed side.

**1. The optimisation path (say it out loud in the interview)**

| Step | Approach | Problem |
|---|---|---|
| 1 | **Fixed window counter**: count per minute | **Burst at the boundary**: 5 requests at the end of one minute + 5 at the start of the next = 10 within 2 seconds |
| 2 | **Sliding window log**: store every timestamp | Exact but **O(limit) memory per key** and old timestamps must be pruned each call |
| 3 | **Token bucket**: keep the **token count and last update time**, **refill lazily** on each request | **O(1) time and memory per key**, allows a **controlled burst** |

Token bucket: a bucket holds at most `capacity` tokens and refills `refillPerSec` tokens per second. Each request takes 1 token; when empty it is rejected. **Lazy refill** (no timer thread): on each call compute `tokens = min(capacity, tokens + (now - last) × rate)`.

**2. Code (Java 21, run)**

```java
static final class TokenBucket {
    private final long capacity; private final double refillPerNano; private final LongSupplier nanos;
    private double tokens; private long last;
    TokenBucket(long capacity, double refillPerSec, LongSupplier nanos) {
        this.capacity = capacity; this.refillPerNano = refillPerSec / 1_000_000_000.0;
        this.nanos = nanos; this.tokens = capacity; this.last = nanos.getAsLong(); }
    synchronized boolean tryAcquire() {
        long now = nanos.getAsLong();
        tokens = Math.min(capacity, tokens + (now - last) * refillPerNano); last = now;   // lazy refill
        if (tokens >= 1) { tokens -= 1; return true; }
        return false;
    }
    synchronized boolean idle(long now, long idleNanos) { return now - last > idleNanos; }
}
static final class RateLimiter {
    private final ConcurrentHashMap<String, TokenBucket> buckets = new ConcurrentHashMap<>();
    private final long cap; private final double rate; private final LongSupplier clk;
    RateLimiter(long cap, double ratePerSec, LongSupplier clk) { this.cap = cap; this.rate = ratePerSec; this.clk = clk; }
    boolean allow(String key) { return buckets.computeIfAbsent(key, k -> new TokenBucket(cap, rate, clk)).tryAcquire(); }
    int evictIdle(long idleNanos) {            // call periodically so memory does not grow with the number of keys
        long now = clk.getAsLong(); int n = 0;
        for (var e : buckets.entrySet()) if (e.getValue().idle(now, idleNanos) && buckets.remove(e.getKey(), e.getValue())) n++;
        return n;
    }
}
```

Use an **injected clock** (`LongSupplier`) so it is testable without `sleep` ([Testing strategy](#test-backend-strategy)).

**3. Verification (run, all 16 checks passed)**

- 5 requests per minute: at t=0 only the first **5** pass (burst equals capacity); after 12 seconds exactly **1** token has refilled (5/60 per second); after a very long idle the tokens **never exceed capacity**.
- **Window boundary:** 10 requests at second 59 and 10 at second 61: **fixed window lets 10 through**, **token bucket only 5**.
- **Two independent keys**; `evictIdle` frees unused buckets.
- **Concurrency:** 8 threads × 5,000 calls, frozen clock, capacity 1000: **exactly 1000** allowed.

**4. Points to add**

- **Choose `idleNanos` ≥ the time for a bucket to refill completely** (capacity ÷ rate); otherwise deleting a bucket "resets" the limit early and lets extra requests through.
- **Locking:** `synchronized` per bucket means two keys do not contend; you can use CAS over an immutable state if you need more speed ([Lock contention](#jc-synchronized-contention)).
- **Distributed, many instances:** the state must be shared, typically **Redis** with a Lua script that checks and takes a token **atomically**; or local limits divided by the number of instances (approximate). Use `Retry-After` and return **429** ([HTTP status codes](#api-http-status-codes)).
- **Exact versus fast:** a sliding window counter (two weighted windows) is an approximate middle ground.
- The key you choose (IP, user, API key) is an important design parameter; an attacker can **generate endless keys** to fill memory, so cap the number of buckets.

@@@ lld-dynamic-pricing-strategy | Dynamic pricing với Strategy pattern: thiết kế, code và test. / Dynamic pricing with the Strategy pattern: design, code and tests. | coding | strategy-pattern,pricing,lld,solid,open-closed,apple | qa | Coding
### Tiếng Việt

**Đề:** tính giá động (giờ cao điểm, mức cầu, giảm giá thành viên...) bằng **Strategy pattern**. Người phỏng vấn muốn thấy bạn **tách thuật toán thành đối tượng thay thế được**, thêm quy tắc mới **không sửa code cũ** (Open/Closed), và tự nghĩ ra các ràng buộc thực tế (làm tròn, giá sàn và trần, thứ tự quy tắc). Xem thêm [SOLID bằng ví dụ](#jc-solid-examples) · [Design pattern đã dùng](#spring-9).

**1. Thiết kế**

- **`PricingStrategy`**: interface `apply(giáHiệnTại, ngữCảnh) → giáMới` và `name()`. Mỗi quy tắc là **một lớp nhỏ** (`PeakHour`, `DemandBased`, `LoyaltyDiscount`).
- **`PricingEngine`**: giữ **registry** các strategy theo tên; nhận **danh sách quy tắc áp dụng** (khác nhau theo sản phẩm hoặc thị trường) và áp dụng lần lượt. Engine **không biết** chi tiết từng quy tắc.
- **Ngữ cảnh (`Ctx`)** bất biến: giá gốc, giờ, hệ số tải, hạng thành viên.
- **Guard rails:** **giá sàn** (không bán lỗ) và **trần** (ví dụ tối đa 3 lần giá gốc) để tránh giá vô lý khi nhiều quy tắc cộng dồn.
- **Tiền là số nguyên đơn vị nhỏ nhất** (xu), làm tròn rõ ràng bằng `Math.round`, tránh `double` cho tiền.
- **Thứ tự quy tắc quan trọng** (tăng giá rồi giảm khác giảm rồi tăng); thông số hóa thứ tự, đừng cài cứng.

**2. Code (Java 21, đã chạy)**

```java
record Ctx(long baseCents, int hour, double loadFactor, String tier) {}
interface PricingStrategy { long apply(long priceCents, Ctx c); String name(); }

static final class PeakHour implements PricingStrategy {
    public long apply(long p, Ctx c) { return (c.hour() >= 17 && c.hour() <= 20) ? Math.round(p * 1.25) : p; }
    public String name() { return "peak"; } }
static final class DemandBased implements PricingStrategy {
    public long apply(long p, Ctx c) { double m = c.loadFactor() >= 0.9 ? 1.5 : c.loadFactor() >= 0.7 ? 1.2 : 1.0; return Math.round(p * m); }
    public String name() { return "demand"; } }
static final class LoyaltyDiscount implements PricingStrategy {
    public long apply(long p, Ctx c) { return switch (c.tier()) { case "GOLD" -> Math.round(p * 0.90); case "SILVER" -> Math.round(p * 0.95); default -> p; }; }
    public String name() { return "loyalty"; } }

static final class PricingEngine {
    private final Map<String, PricingStrategy> registry = new LinkedHashMap<>(); private final long floor, ceilMult;
    PricingEngine(long floorCents, long ceilMult, PricingStrategy... all) { for (var s : all) registry.put(s.name(), s); this.floor = floorCents; this.ceilMult = ceilMult; }
    long price(Ctx c, List<String> rules) {
        long p = c.baseCents();
        for (String r : rules) { PricingStrategy s = registry.get(r); if (s == null) throw new IllegalArgumentException("unknown strategy " + r); p = s.apply(p, c); }
        return Math.max(floor, Math.min(p, c.baseCents() * ceilMult));          // giá sàn và trần
    }
}
```

**3. Kết quả kiểm chứng (đã chạy, 9 ca đều qua)**

Giá gốc 1000, 18 giờ, tải 0,95, hạng GOLD: chỉ `peak` ra **1250**; `peak` rồi `demand` ra **1875**; thêm `loyalty` ra **1688** (1875 × 0,9 làm tròn); ngoài giờ cao điểm, tải thấp, không hạng ra **1000**; chỉ `loyalty` ra **900**; **sàn** 500 giữ giá khi áp giảm giá lặp 8 lần; **trần** 3000 giữ giá khi áp `demand` nhiều lần; **tên strategy không tồn tại ném lỗi ngay**; thêm một strategy mới (`fee`, +100) vào engine **mà không sửa engine** (1000 ra 1100).

**4. Điểm nói thêm khi phỏng vấn**

- **Vì sao Strategy:** thay vì `if/else` hoặc `switch` khổng lồ trong một hàm, mỗi quy tắc độc lập, test riêng, thêm hoặc bỏ không đụng code khác (**Open/Closed**). Nó khác **Decorator/Chain of Responsibility** ở chỗ chọn thuật toán theo ngữ cảnh; ở đây ta **kết hợp** nhiều strategy theo một chuỗi.
- **Chọn strategy theo ngữ cảnh:** `Map<String, Strategy>` hoặc **tiêm danh sách bean trong Spring** (`Map<String, PricingStrategy>`), cấu hình quy tắc theo sản phẩm trong DB/file để **đổi giá không cần deploy** ([Nhiều implementation cho một interface](#sp-primary-qualifier-conditional-circular)).
- **Mở rộng:** quy tắc có **điều kiện bật/tắt**, **khoảng thời gian hiệu lực**, **kiểm toán** (ghi lại quy tắc nào đã đổi giá bao nhiêu để giải thích với khách), **A/B test giá**, và **đa tiền tệ**.
- **Pháp lý và đạo đức:** giá động cần minh bạch; một số thị trường quy định giá tối đa khi có khủng hoảng.
- **Test:** mỗi strategy một test nhỏ, engine test thứ tự và guard rails, **đồng hồ tiêm vào** thay vì `LocalTime.now()` ([Chiến lược test](#test-backend-strategy)).

### English

**Task:** compute dynamic prices (peak hours, demand, member discounts...) with the **Strategy pattern**. The interviewer wants to see you **split the algorithm into interchangeable objects**, add new rules **without editing old code** (Open/Closed), and raise real constraints yourself (rounding, floor and cap, rule order). See also [SOLID by example](#jc-solid-examples) · [Design patterns used](#spring-9).

**1. Design**

- **`PricingStrategy`**: an interface `apply(currentPrice, context) → newPrice` and `name()`. Each rule is **a small class** (`PeakHour`, `DemandBased`, `LoyaltyDiscount`).
- **`PricingEngine`**: holds a **registry** of strategies by name; takes a **list of rules to apply** (different per product or market) and applies them in order. The engine **knows nothing** about the individual rules.
- An immutable **context (`Ctx`)**: base price, hour, load factor, membership tier.
- **Guard rails:** a **floor** (no selling at a loss) and a **cap** (for example at most 3x the base price) to avoid absurd prices when rules stack.
- **Money as integer minor units** (cents), explicit rounding with `Math.round`, no `double` for money.
- **Rule order matters** (raise then discount differs from discount then raise); make the order a parameter, do not hard-code it.

**2. Code (Java 21, run)**

```java
record Ctx(long baseCents, int hour, double loadFactor, String tier) {}
interface PricingStrategy { long apply(long priceCents, Ctx c); String name(); }

static final class PeakHour implements PricingStrategy {
    public long apply(long p, Ctx c) { return (c.hour() >= 17 && c.hour() <= 20) ? Math.round(p * 1.25) : p; }
    public String name() { return "peak"; } }
static final class DemandBased implements PricingStrategy {
    public long apply(long p, Ctx c) { double m = c.loadFactor() >= 0.9 ? 1.5 : c.loadFactor() >= 0.7 ? 1.2 : 1.0; return Math.round(p * m); }
    public String name() { return "demand"; } }
static final class LoyaltyDiscount implements PricingStrategy {
    public long apply(long p, Ctx c) { return switch (c.tier()) { case "GOLD" -> Math.round(p * 0.90); case "SILVER" -> Math.round(p * 0.95); default -> p; }; }
    public String name() { return "loyalty"; } }

static final class PricingEngine {
    private final Map<String, PricingStrategy> registry = new LinkedHashMap<>(); private final long floor, ceilMult;
    PricingEngine(long floorCents, long ceilMult, PricingStrategy... all) { for (var s : all) registry.put(s.name(), s); this.floor = floorCents; this.ceilMult = ceilMult; }
    long price(Ctx c, List<String> rules) {
        long p = c.baseCents();
        for (String r : rules) { PricingStrategy s = registry.get(r); if (s == null) throw new IllegalArgumentException("unknown strategy " + r); p = s.apply(p, c); }
        return Math.max(floor, Math.min(p, c.baseCents() * ceilMult));          // floor and cap
    }
}
```

**3. Verification (run, all 9 checks passed)**

Base price 1000, hour 18, load 0.95, tier GOLD: `peak` alone gives **1250**; `peak` then `demand` gives **1875**; adding `loyalty` gives **1688** (1875 × 0.9 rounded); off-peak, low load, no tier gives **1000**; `loyalty` alone gives **900**; the **floor** of 500 holds when the discount is applied 8 times; the **cap** of 3000 holds when `demand` is applied several times; an **unknown strategy name fails immediately**; adding a new strategy (`fee`, +100) to the engine **without changing the engine** turns 1000 into 1100.

**4. Points to add in the interview**

- **Why Strategy:** instead of a giant `if/else` or `switch` in one function, each rule is independent, tested alone, and added or removed without touching other code (**Open/Closed**). It differs from **Decorator/Chain of Responsibility** in choosing an algorithm by context; here we **compose** several strategies in a sequence.
- **Choosing strategies by context:** a `Map<String, Strategy>` or **injecting a map of beans in Spring** (`Map<String, PricingStrategy>`), with per-product rules held in a DB/file so **prices change without a deploy** ([Several implementations of an interface](#sp-primary-qualifier-conditional-circular)).
- **Extensions:** rules with **on/off conditions**, **validity periods**, **audit trail** (record which rule changed the price by how much, to explain it to customers), **price A/B tests**, and **multiple currencies**.
- **Legal and ethical:** dynamic pricing needs transparency; some markets cap prices during emergencies.
- **Testing:** one small test per strategy, engine tests for order and guard rails, and an **injected clock** instead of `LocalTime.now()` ([Testing strategy](#test-backend-strategy)).

@@@ api-http-status-codes | Mã trạng thái HTTP: thành công, lỗi client, lỗi server và cách dùng đúng trong API. / HTTP status codes: success, client errors, server errors and using them properly in an API. | spring | http,status-codes,rest,api-design,idempotency,apple | qa | REST và API
### Tiếng Việt

**Trả lời ngắn:** Mã trạng thái cho client biết **kết quả và ai chịu trách nhiệm**: **2xx** thành công, **3xx** chuyển hướng hoặc dùng cache, **4xx lỗi do client** (sửa request rồi mới thử lại), **5xx lỗi do server** (có thể thử lại sau). Dùng đúng mã giúp client, proxy, cache, công cụ giám sát và retry hành xử đúng. Nội dung theo đặc tả HTTP, không cần chạy.

**1. Thành công (2xx)**

- **200 OK:** thành công, có nội dung. **201 Created:** tạo tài nguyên mới (POST), kèm header **`Location`** trỏ tới nó. **202 Accepted:** đã nhận nhưng **xử lý bất đồng bộ**, chưa xong (trả về URL để theo dõi trạng thái). **204 No Content:** thành công, không có body (DELETE, PUT/PATCH không trả dữ liệu).

**2. Chuyển hướng và cache (3xx)**

- **301/308:** chuyển vĩnh viễn; **302/307:** tạm thời (307/308 **giữ nguyên phương thức** và body). **304 Not Modified:** dùng bản cache khi `If-None-Match` (ETag) hoặc `If-Modified-Since` khớp.

**3. Lỗi client (4xx)**

- **400 Bad Request:** request sai cú pháp hoặc tham số sai. **401 Unauthorized:** **chưa xác thực** (thiếu hoặc sai thông tin đăng nhập, token hết hạn). **403 Forbidden:** **đã xác thực nhưng không đủ quyền** ([401 hay 403](#sp-security-401-403)).
- **404 Not Found:** không có tài nguyên (đôi khi dùng cả khi muốn che giấu sự tồn tại). **405 Method Not Allowed:** sai phương thức (kèm `Allow`). **409 Conflict:** xung đột trạng thái, ví dụ **trùng khóa duy nhất, sai phiên bản (optimistic lock), thao tác lặp** ([Lost update](#jpa-lost-update)). **410 Gone:** đã xóa vĩnh viễn.
- **415 Unsupported Media Type:** sai `Content-Type`. **422 Unprocessable Content:** đúng cú pháp nhưng **sai nghiệp vụ hoặc dữ liệu** (nhiều API dùng 422 hoặc 400 cho lỗi validation; hãy **nhất quán**). **429 Too Many Requests:** bị **giới hạn tốc độ**, kèm **`Retry-After`** ([Rate limiter](#lld-rate-limiter-optimize)).

**4. Lỗi server (5xx)**

- **500 Internal Server Error:** lỗi không lường trước. **502 Bad Gateway:** gateway nhận phản hồi **sai từ upstream**. **503 Service Unavailable:** **tạm thời quá tải hoặc bảo trì**, nên kèm `Retry-After`. **504 Gateway Timeout:** upstream **không trả lời kịp**.

**5. Dùng đúng trong API**

- **Không trả 200 kèm lỗi trong body.** Proxy, cache, giám sát và retry dựa vào mã; 200 che lỗi nên số liệu sai và client không biết phải làm gì.
- **Body lỗi nhất quán:** dùng **Problem Details (RFC 9457, kế thừa RFC 7807)** với `type`, `title`, `status`, `detail`; Spring hỗ trợ `ProblemDetail` ([Xử lý exception toàn cục](#sp-global-exception-handling)).
- **Đừng lộ chi tiết nội bộ** (stack trace, SQL) trong 5xx; ghi vào log với **correlation id** và trả id đó cho client.
- **Phân biệt để client biết có nên retry:** **4xx thường không retry** (trừ 408, 429 sau `Retry-After`), **5xx tạm thời (502/503/504) thì retry** có backoff, và chỉ với thao tác **idempotent** hoặc có idempotency key ([Idempotency](#microservices-5)). **GET, PUT, DELETE là idempotent theo thiết kế; POST thì không.**
- **Ví dụ thanh toán:** gọi lại cùng idempotency key trả **kết quả cũ** (200/201) thay vì tạo thêm; cùng key nhưng khác nội dung thì **409 hoặc 422**; thiếu tiền là lỗi nghiệp vụ (**422/402** tùy quy ước) chứ không phải 500.
- Mã trong dải 1xx (ví dụ `100 Continue`, `101 Switching Protocols` cho WebSocket) hiếm khi cần xử lý thủ công.

**6. Câu trả lời tốt**

"2xx thành công (201 kèm Location, 202 cho xử lý bất đồng bộ, 204 không body), 3xx chuyển hướng hoặc 304 cho cache, 4xx lỗi client (400, 401 chưa xác thực, 403 không đủ quyền, 404, 409 xung đột, 422 nghiệp vụ, 429 kèm Retry-After), 5xx lỗi server (500, 502, 503, 504). Mình không trả 200 kèm lỗi, dùng body Problem Details và chỉ retry các lỗi tạm thời với thao tác idempotent."

### English

**Short answer:** Status codes tell the client **the outcome and who is responsible**: **2xx** success, **3xx** redirect or use cache, **4xx client error** (fix the request before retrying), **5xx server error** (may be retried later). Using them correctly makes clients, proxies, caches, monitoring and retries behave properly. This follows the HTTP specification and needs no run.

**1. Success (2xx)**

- **200 OK:** success with content. **201 Created:** a new resource was created (POST), with a **`Location`** header pointing to it. **202 Accepted:** received but **processed asynchronously**, not finished (return a URL to track status). **204 No Content:** success with no body (DELETE, PUT/PATCH returning no data).

**2. Redirects and caching (3xx)**

- **301/308:** permanent redirect; **302/307:** temporary (307/308 **preserve the method** and body). **304 Not Modified:** use the cached copy when `If-None-Match` (ETag) or `If-Modified-Since` matches.

**3. Client errors (4xx)**

- **400 Bad Request:** malformed syntax or bad parameters. **401 Unauthorized:** **not authenticated** (missing or wrong credentials, expired token). **403 Forbidden:** **authenticated but not allowed** ([401 or 403](#sp-security-401-403)).
- **404 Not Found:** no such resource (sometimes also used to hide existence). **405 Method Not Allowed:** wrong method (with `Allow`). **409 Conflict:** state conflict, for example **duplicate unique key, wrong version (optimistic lock), repeated operation** ([Lost update](#jpa-lost-update)). **410 Gone:** permanently deleted.
- **415 Unsupported Media Type:** wrong `Content-Type`. **422 Unprocessable Content:** syntactically valid but **semantically or business-wise invalid** (many APIs use 422 or 400 for validation errors; be **consistent**). **429 Too Many Requests:** **rate limited**, with **`Retry-After`** ([Rate limiter](#lld-rate-limiter-optimize)).

**4. Server errors (5xx)**

- **500 Internal Server Error:** an unexpected failure. **502 Bad Gateway:** the gateway got an **invalid response from upstream**. **503 Service Unavailable:** **temporarily overloaded or in maintenance**, ideally with `Retry-After`. **504 Gateway Timeout:** upstream **did not answer in time**.

**5. Using them properly in an API**

- **Never return 200 with an error in the body.** Proxies, caches, monitoring and retries depend on the code; a 200 hides failures so metrics are wrong and clients do not know what to do.
- **A consistent error body:** use **Problem Details (RFC 9457, superseding RFC 7807)** with `type`, `title`, `status`, `detail`; Spring supports `ProblemDetail` ([Global exception handling](#sp-global-exception-handling)).
- **Do not leak internals** (stack traces, SQL) in 5xx; log them with a **correlation id** and return that id to the client.
- **Help clients decide whether to retry:** **4xx are usually not retried** (except 408 and 429 after `Retry-After`), **transient 5xx (502/503/504) are retried** with backoff, and only for **idempotent** operations or with an idempotency key ([Idempotency](#microservices-5)). **GET, PUT and DELETE are idempotent by design; POST is not.**
- **Payments example:** repeating the same idempotency key returns the **earlier result** (200/201) instead of creating another; the same key with different content gives **409 or 422**; insufficient funds is a business error (**422/402** depending on convention), not a 500.
- Codes in the 1xx range (for example `100 Continue`, `101 Switching Protocols` for WebSocket) rarely need manual handling.

**6. A good answer**

"2xx is success (201 with Location, 202 for asynchronous work, 204 with no body), 3xx redirects or 304 for caching, 4xx client errors (400, 401 unauthenticated, 403 forbidden, 404, 409 conflict, 422 business error, 429 with Retry-After), 5xx server errors (500, 502, 503, 504). I never return 200 with an error, I use a Problem Details body, and I retry only transient errors for idempotent operations."

@@@ sd-video-upload | System design: hệ thống tải lên, lưu trữ và phát video (kiểu YouTube/TikTok). / System design: a video upload, storage and streaming system (YouTube/TikTok style). | arch | video,upload,s3,transcoding,hls,cdn,system-design,apple | qa | System design
### Tiếng Việt

**Trả lời ngắn:** Tách thành hai đường: **đường ghi** (upload, xử lý, lưu) và **đường đọc** (phát). Video **không đi qua API server**: client tải **trực tiếp lên object storage bằng URL ký sẵn**, có **chia mảnh và tiếp tục được**; sự kiện hoàn tất đẩy vào **hàng đợi** cho **worker chuyển mã** (nhiều độ phân giải, cắt đoạn HLS/DASH); video đã xử lý nằm trong object storage và **phát qua CDN** với **adaptive bitrate**. Metadata nằm trong DB. Phần này là thiết kế theo thực hành phổ biến, con số chỉ là giả định để luyện, chưa chạy trong môi trường này.

**1. Làm rõ yêu cầu (nói to)**

Chức năng: upload, xem, tìm kiếm cơ bản? Kích thước tối đa, định dạng, độ dài? Bao nhiêu video/ngày, lượt xem/ngày, **tỷ lệ đọc/ghi** (đọc áp đảo)? Phát trực tiếp có không (ở đây không)? Yêu cầu độ trễ từ lúc upload tới lúc xem được? Quyền riêng tư, kiểm duyệt nội dung, bản quyền? **Phi chức năng:** sẵn sàng cao, tải lên không mất dữ liệu, chi phí lưu trữ và băng thông.

**2. Ước lượng thô (giả định minh họa)**

Ví dụ 1 triệu video mới/ngày, trung bình 100 MB gốc: **100 TB/ngày** dữ liệu vào, sau chuyển mã nhiều độ phân giải còn nhân lên vài lần; lưu trữ tăng **hàng chục PB/năm**; băng thông xem lớn hơn nhiều lần băng thông tải lên. Kết luận: **lưu trữ rẻ (object storage + phân tầng), băng thông xem do CDN gánh, chuyển mã là phần tính toán tốn nhất** ([Ước lượng](#sd-estimation)).

**3. Kiến trúc (đường ghi)**

1. **Client xin phiên upload:** gọi API (đã xác thực) → server tạo bản ghi `video` trạng thái `UPLOADING` và trả **URL ký sẵn (pre-signed)** hoặc các URL cho từng mảnh của **multipart upload**; URL **hết hạn ngắn** và gắn đúng đối tượng.
2. **Client tải thẳng lên object storage** (S3 hoặc tương đương), **chia mảnh** (ví dụ 5 đến 20 MB), **song song và thử lại từng mảnh**; hỗ trợ **tiếp tục sau khi mất mạng** bằng cách hỏi danh sách mảnh đã có (hoặc giao thức tus). Server ứng dụng **không phải gánh băng thông video** ([S3](#aws-s3)).
3. **Hoàn tất:** client gọi "complete" (hoặc storage phát sự kiện); server kiểm tra kích thước/checksum rồi đổi trạng thái `UPLOADED` và **gửi một sự kiện vào hàng đợi** (Kafka/SQS) bằng **outbox** để không mất ([Outbox](#microservices-4)).
4. **Pipeline xử lý bất đồng bộ (worker):** kiểm tra định dạng và virus, **kiểm duyệt nội dung** (model/người duyệt), **chuyển mã** ra nhiều độ phân giải và bitrate, **cắt thành đoạn ngắn HLS/DASH** kèm file manifest, tạo **thumbnail**, trích metadata. Việc chuyển mã chia thành nhiều tác vụ nhỏ (theo đoạn) chạy song song, scale theo độ sâu hàng đợi.
5. **Lưu kết quả:** các đoạn và manifest vào object storage; cập nhật trạng thái `READY`; thông báo cho người dùng.
6. **Độ tin cậy:** **at-least-once** nên mỗi tác vụ **idempotent** (ghi theo khóa xác định), **retry có giới hạn** và **DLQ** cho video lỗi; trạng thái hiển thị rõ cho người dùng ([Kafka consumer idempotent](#kafka-consumer-crash-idempotent) · [Hàng đợi và backpressure](#sd-queue-backpressure)).

**4. Đường đọc (phát)**

- Client lấy **manifest** rồi tải từng đoạn qua **CDN**, **tự chọn độ phân giải theo băng thông** (adaptive bitrate). Video phổ biến nằm sẵn ở edge; video lạnh kéo từ origin (object storage) khi cần ([CDN](#sd-cdn)).
- **Quyền riêng tư:** video riêng tư dùng **URL ký có hạn** hoặc token ở CDN; có thể thêm DRM nếu cần.
- **Metadata và tìm kiếm:** DB (tiêu đề, chủ sở hữu, trạng thái, đường dẫn manifest) có cache; **chỉ mục tìm kiếm** riêng (Elasticsearch/OpenSearch) cập nhật qua sự kiện; **bộ đếm lượt xem** ghi theo lô qua hàng đợi chứ không `UPDATE` mỗi lượt xem.

**5. Mô hình dữ liệu tối thiểu**

`video(id, owner_id, title, status, size, checksum, created_at, manifest_url)`, `upload_session(id, video_id, parts, expires_at)`, `rendition(video_id, resolution, bitrate, path)`. Khóa tìm theo `owner_id` và thời gian; **không lưu nhị phân video trong DB**.

**6. Đánh đổi và câu hỏi mở rộng**

- **Nhiều độ phân giải tốn lưu trữ nhưng giảm giật lag**; có thể chuyển mã **lười** các độ phân giải ít dùng, và **phân tầng lưu trữ** (nóng, lạnh, archive) theo độ phổ biến để giảm chi phí.
- **Tải lớn đột biến** (video viral): CDN gánh; bảo vệ origin bằng cache nhiều tầng và **request collapsing**.
- **Đồng nhất một phần:** người dùng upload xong chưa xem được ngay (xử lý bất đồng bộ) nên giao diện hiển thị "đang xử lý" ([Eventual consistency](#sd-eventual)).
- **Bảo mật:** URL ký ngắn hạn, kiểm tra loại tệp phía server (đừng tin phần mở rộng), giới hạn kích thước và rate limit ([Rate limiter](#lld-rate-limiter-optimize)), quét virus.
- **Xóa và tuân thủ:** xóa video phải xóa mọi bản chuyển mã, thumbnail, và vô hiệu hóa cache CDN.

**7. Câu trả lời tốt**

"Mình tách đường ghi và đường đọc. Client tải thẳng lên object storage bằng URL ký chia mảnh, có tiếp tục được; sự kiện hoàn tất vào hàng đợi cho worker chuyển mã ra nhiều độ phân giải kèm manifest HLS, lưu lại object storage, và phát qua CDN với adaptive bitrate. Metadata ở DB, mọi bước idempotent với DLQ, và mình tính tới chi phí lưu trữ cùng bảo vệ origin khi viral."

### English

**Short answer:** Split it into two paths: the **write path** (upload, process, store) and the **read path** (playback). Video **does not flow through the API server**: the client uploads **directly to object storage with a pre-signed URL**, in **resumable chunks**; the completion event goes into a **queue** for **transcoding workers** (several resolutions, HLS/DASH segments); processed video lives in object storage and is **served through a CDN** with **adaptive bitrate**. Metadata lives in a DB. This is a design following common practice; the figures are illustrative assumptions for practice, not run in this environment.

**1. Clarify requirements (say it out loud)**

Features: upload, watch, basic search? Maximum size, formats, length? How many videos per day, views per day, the **read/write ratio** (reads dominate)? Live streaming (not here)? Latency requirement from upload to watchable? Privacy, content moderation, copyright? **Non-functional:** high availability, no data loss on upload, storage and bandwidth cost.

**2. Rough estimate (illustrative assumptions)**

For example 1 million new videos per day at 100 MB original average: **100 TB per day** coming in, multiplied several times after transcoding to multiple resolutions; storage grows by **tens of PB per year**; viewing bandwidth is many times upload bandwidth. Conclusions: **cheap storage (object storage plus tiering), viewing bandwidth carried by the CDN, transcoding is the most compute-heavy part** ([Estimation](#sd-estimation)).

**3. Architecture (write path)**

1. **The client requests an upload session:** it calls an (authenticated) API → the server creates a `video` row in `UPLOADING` state and returns a **pre-signed URL** or per-part URLs for a **multipart upload**; URLs **expire shortly** and are scoped to the exact object.
2. **The client uploads straight to object storage** (S3 or equivalent), **in chunks** (for example 5 to 20 MB), **in parallel with per-chunk retry**; **resume after a network loss** by asking which parts already exist (or the tus protocol). The application server **does not carry the video bandwidth** ([S3](#aws-s3)).
3. **Completion:** the client calls "complete" (or storage emits an event); the server verifies size/checksum, sets `UPLOADED` and **publishes an event to a queue** (Kafka/SQS) via the **outbox** so it is not lost ([Outbox](#microservices-4)).
4. **Asynchronous processing pipeline (workers):** validate format and scan for viruses, **content moderation** (models/reviewers), **transcode** into several resolutions and bitrates, **cut into short HLS/DASH segments** with a manifest file, generate **thumbnails**, extract metadata. Transcoding is split into many small tasks (per segment) run in parallel, scaled by queue depth.
5. **Store results:** segments and manifest go to object storage; set status `READY`; notify the user.
6. **Reliability:** delivery is **at-least-once** so every task is **idempotent** (write under deterministic keys), with **bounded retries** and a **DLQ** for failing videos; show status clearly to the user ([Idempotent Kafka consumer](#kafka-consumer-crash-idempotent) · [Queues and backpressure](#sd-queue-backpressure)).

**4. Read path (playback)**

- The client fetches the **manifest** then downloads segments through the **CDN**, **choosing the resolution by bandwidth** (adaptive bitrate). Popular videos sit at the edge; cold ones are pulled from the origin (object storage) on demand ([CDN](#sd-cdn)).
- **Privacy:** private videos use **expiring signed URLs** or CDN tokens; add DRM if needed.
- **Metadata and search:** a DB (title, owner, status, manifest path) with caching; a separate **search index** (Elasticsearch/OpenSearch) updated via events; **view counters** written in batches through a queue rather than an `UPDATE` per view.

**5. Minimal data model**

`video(id, owner_id, title, status, size, checksum, created_at, manifest_url)`, `upload_session(id, video_id, parts, expires_at)`, `rendition(video_id, resolution, bitrate, path)`. Index by `owner_id` and time; **never store the video binary in the DB**.

**6. Trade-offs and follow-ups**

- **Many resolutions cost storage but reduce buffering**; you can transcode rarely used resolutions **lazily** and **tier storage** (hot, cold, archive) by popularity to cut cost.
- **Huge spikes** (a viral video): the CDN absorbs them; protect the origin with multi-level caching and **request collapsing**.
- **Partial consistency:** a user cannot watch the video the instant the upload ends (asynchronous processing), so the UI shows "processing" ([Eventual consistency](#sd-eventual)).
- **Security:** short-lived signed URLs, server-side file type checks (never trust the extension), size limits and rate limiting ([Rate limiter](#lld-rate-limiter-optimize)), virus scanning.
- **Deletion and compliance:** deleting a video must delete all transcodes and thumbnails and invalidate CDN caches.

**7. A good answer**

"I separate the write and read paths. The client uploads straight to object storage with chunked, resumable pre-signed URLs; the completion event goes to a queue for transcoding workers that produce multiple resolutions with an HLS manifest, stored back in object storage and served through a CDN with adaptive bitrate. Metadata lives in a DB, every step is idempotent with a DLQ, and I account for storage cost and protecting the origin during a viral spike."

@@@ co-apple | Apple (SDE Java, Spring Boot, microservices): 5 vòng phỏng vấn | company | apple,java,spring-boot,microservices,system-design | guide
Bài chia sẻ mô tả **5 vòng** cho vị trí **SDE Java, Spring Boot và microservices** (nguồn là một bài đăng trên mạng xã hội; mức lương và đáp án trong bài **không được kiểm chứng** và **không có ở đây**; bài nói đáp án nằm ở phần bình luận ghim, mình không xem được). Các mục dưới đây trỏ tới bài trong KB; 7 bài mới (Kafka consumer, Redis bên trong, chậm khi tải thấp, lan truyền lỗi, tối ưu rate limiter, Strategy với giá động, mã HTTP, upload video) được viết để lấp chỗ trống. Code ở các bài rate limiter và Strategy **đã chạy thật**; các bài còn lại theo tài liệu hoặc thực hành phổ biến, chưa chạy.

### Vòng 1: DSA và nền tảng backend

- [ ] **Kiểm tra ngoặc cân bằng:** [Ngoặc hợp lệ](#coding-5) · [Ngoặc với dấu sao](#dsa-valid-paren-star) · [Đếm object JSON lồng nhau](#dsa-json-nested-objects)
- [ ] **Kafka internals, consumer làm được và không làm được gì:** [Consumer làm được gì](#kafka-consumer-can-cannot) · [Topic, partition, group](#kafka-10) · [Rebalance và lag](#kafka-14) · [Giao hàng](#kafka-12) · [Kafka nhanh vì sao, ISR](#kafka-internals)
- [ ] **SQL JOIN và cái nào hiệu quả hơn khi nào:** [Các loại JOIN](#sql-joins) · [WHERE/HAVING, INNER/LEFT](#sql-10) · [Index](#database-11) · [Tối ưu SQL](#db-query-optimization)
- [ ] **Redis bên trong:** [Redis bên trong](#redis-internals) · [Kiểu dữ liệu và vì sao nhanh](#redis-structures) · [Persistence và HA](#redis-ha)

### Vòng 2: DSA, khái niệm hệ thống và CV

- [ ] **Thiết kế hàm rate limiter, rồi tối ưu:** [Tối ưu rate limiter](#lld-rate-limiter-optimize) · [LLD rate limiter](#lld-rate-limiter) · [Thiết kế rate limiter](#system-design-18)
- [ ] **Phát hiện và debug memory leak, heap dump là gì, khi nào lấy:** [Tìm memory leak](#jvm-12) · [OOM production](#jvm-oom-production) · [ThreadLocal rò rỉ](#jc-threadlocal-leak) · [GC pause](#jvm-gc-pauses-g1-zgc)
- [ ] **Dịch vụ chậm dù tải thấp:** [Chậm khi tải thấp](#prod-slow-low-traffic) · [Latency vọt lên](#prod-latency-spikes) · [Ứng dụng Spring chậm](#sp-slow-app) · [10 phút đầu](#troubleshoot-10min)
- [ ] **Xử lý tải cao, rate limiting, scaling:** [Điểm nghẽn khi tải tăng](#sd-bottleneck) · [Scale dọc và ngang](#sd-scale-up-out) · [Autoscaling](#sd-autoscaling) · [Hàng đợi chịu tải](#sd-queue-backpressure) · [1 triệu giao dịch mỗi giờ](#sd-1m-tx-per-hour)
- [ ] **Tối ưu SQL:** [Tối ưu SQL](#db-query-optimization) · [Query chậm ở production](#database-13) · [Load hàng nghìn dòng](#db-load-thousands-rows) · [Covering index](#database-12)
- [ ] **Cascading failure và circuit breaker:** [Lan truyền lỗi](#prod-cascading-failures) · [Circuit breaker](#prod-circuit-breaker) · [Mở quá lâu](#arch-cb-open)
- [ ] **CV và công việc cũ:** [Giới thiệu bản thân](#hr-screening-1) · [Mô tả một dự án](#behavioral-project-walkthrough) · [Dự án khó nhất](#behavioral-1) · [Kiến trúc dự án gần nhất](#system-design-16)

### Vòng 3 (tại văn phòng): DSA và concurrency

- [ ] **Java concurrency:** [volatile, synchronized, Atomic](#concurrency-14) · [Thread pool](#concurrency-15) · [Virtual threads](#concurrency-16) · [Deadlock](#concurrency-17) · [Tranh chấp synchronized](#jc-synchronized-contention) · [wait và sleep](#jc-wait-vs-sleep) · [Blocking queue](#jc-blocking-queues)
- [ ] **Thiết kế database:** [Chuẩn hóa](#sql-normalization) · [ACID và NoSQL](#database-15) · [Replication và sharding](#db-replication-sharding) · [Index](#database-11)
- [ ] **Giá động với Strategy pattern:** [Giá động với Strategy](#lld-dynamic-pricing-strategy) · [SOLID bằng ví dụ](#jc-solid-examples) · [Design pattern đã dùng](#spring-9)
- [ ] **Luyện thêm:** [Bài chuyển tiền thread-safe](#lc-wallet-transfer) · [Segment tree](#dsa-segment-tree)

### Vòng 4 (tại văn phòng): thiết kế hệ thống

- [ ] **Mã trạng thái HTTP:** [Mã trạng thái HTTP](#api-http-status-codes) · [401 hay 403](#sp-security-401-403) · [Thiết kế và version REST API](#spring-8)
- [ ] **Thiết kế hệ thống upload video:** [Upload video](#sd-video-upload) · [CDN](#sd-cdn) · [S3](#aws-s3) · [Khung 45 phút](#sd-checklist) · [Ước lượng](#sd-estimation)

### Vòng 5 (tại văn phòng): hiring manager

- [ ] **Vì sao muốn đổi việc:** [Vì sao rời công ty](#hr-screening-2) · [Vì sao muốn vào công ty này](#hr-screening-3)
- [ ] **Dự án trước đây:** [Mô tả dự án](#behavioral-project-walkthrough) · [Kiến trúc dự án](#system-design-16) · [Bug khó nhất](#behavioral-hard-bug)
- [ ] **Xử lý sự mơ hồ:** [Yêu cầu không rõ hoặc thay đổi](#behavioral-4) · [Học miền mới nhanh](#behavioral-11)
- [ ] **Xung đột trong nhóm, có ví dụ:** [Bất đồng với đồng nghiệp](#behavioral-3) · [Từ chối khách hàng](#behavioral-5) · [Sự cố production](#behavioral-2)

### Lưu ý

- Số tiền (34,8 LPA) và độ khó thật chỉ là lời người đăng; đừng dựa vào đó để chuẩn bị. Hãy **tập trung hiểu cơ chế bên trong**, nói to suy nghĩ và nêu đánh đổi.
- Dùng khung chung cho câu hỏi kiểu tình huống: **làm rõ, đo trước, nêu giả thuyết, sửa gốc, phòng ngừa** ([20 câu Java kiểu production](#co-java-p20)).
- Các bài trả lời trong bài đăng gốc không có ở đây; các câu trả lời trong KB do mình biên soạn.
