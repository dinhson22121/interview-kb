@@@ jc-chm-internals | ConcurrentHashMap hoạt động bên trong thế nào? (CAS, khóa theo bucket, resize, size) / How does ConcurrentHashMap work internally? (CAS, per-bin locking, resize, size) | java | concurrenthashmap,concurrency,internals,cas,java-guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** Từ Java 8, `ConcurrentHashMap` là một **mảng bucket** như `HashMap`, nhưng **không khóa cả map**. Thêm vào bucket **rỗng** dùng **CAS** (không khóa). Bucket **đã có phần tử** thì `synchronized` trên **node đầu của bucket đó**, nên các bucket khác vẫn ghi song song. **Đọc (`get`) không khóa**, dựa vào `volatile`. Khi đầy thì **resize cộng tác** (nhiều thread cùng chuyển bucket), và `size()` được đếm bằng **bộ đếm phân mảnh** giống `LongAdder`.

**1. Cấu trúc**

- Mảng `Node<K,V>[] table`; mỗi bucket là **danh sách liên kết**, và khi bucket dài (≥ 8 phần tử **và** bảng ≥ 64 bucket) thì chuyển sang **cây đỏ-đen** (`TreeBin`) để tra cứu O(log n). Nếu bảng còn nhỏ hơn 64, nó **resize** thay vì tạo cây.
- Giá trị `val` và con trỏ `next` của node là `volatile`, đây là cơ sở để `get` đọc không cần khóa mà vẫn thấy dữ liệu đã được ghi xong.
- Mặc định bảng 16 bucket, load factor 0.75. Hash được "trải" (`h ^ (h >>> 16)`) để giảm va chạm, giống `HashMap`.

**2. Ghi (`put`) từng bước**

1. Tính hash, chọn bucket `i`.
2. Nếu bảng chưa tạo: khởi tạo (chỉ một thread thắng bằng CAS trên `sizeCtl`).
3. Nếu bucket `i` **rỗng**: thử **CAS** đặt node mới vào; thất bại thì lặp lại.
4. Nếu bucket đang **chuyển (resize)**: thread hiện tại **giúp chuyển** rồi thử lại.
5. Ngược lại: `synchronized (nodeĐầu)`, duyệt danh sách/cây để thay giá trị hoặc thêm cuối.
6. Nếu độ dài bucket vượt ngưỡng: chuyển sang cây. Cuối cùng cập nhật bộ đếm và kiểm tra có cần resize không.

So sánh với Java 7: dùng **16 segment**, mỗi segment là một `ReentrantLock` bọc một bảng nhỏ, nên mức song song tối đa bằng số segment. Java 8 khóa ở **mức bucket**, mịn hơn nhiều.

**3. Đọc (`get`) không khóa**

`get` tính hash, đọc node đầu bucket (đọc `volatile`), duyệt tiếp. Nó không bao giờ chặn dù có thread đang ghi, nên đọc nhanh và không bị lock contention. Đổi lại, `get` có thể thấy trạng thái trước hoặc sau một lần ghi đang chạy, nhưng không bao giờ thấy dữ liệu "nửa vời".

**4. Resize cộng tác**

Khi số phần tử vượt `0.75 × số bucket`, bảng được nhân đôi. Việc chuyển bucket được **chia thành các đoạn**, mỗi thread (kể cả thread đang `put`) nhận một đoạn để chuyển. Bucket đã chuyển xong được đánh dấu bằng một node đặc biệt `ForwardingNode`; ai gặp nó sẽ **đọc sang bảng mới**. Nhờ vậy map **vẫn phục vụ đọc/ghi trong lúc resize** và không có một thread "gánh" cả công việc.

**5. `size()` hoạt động ra sao**

Không có một biến đếm chung (sẽ là điểm nghẽn CAS). Thay vào đó có `baseCount` và mảng `CounterCell[]` (cùng ý tưởng với `LongAdder`): mỗi thread cộng vào ô "của nó", ai tranh chấp thì rải ra nhiều ô. `size()` **cộng tất cả các ô lại**. Khi đang có thread ghi, kết quả chỉ là **ước lượng** tại một thời điểm, nên không nên dùng `size()` để ra quyết định logic. Dùng `mappingCount()` nếu map có thể vượt `Integer.MAX_VALUE`.

**6. Iterator "weakly consistent" (fail-safe)**

Iterator của `ConcurrentHashMap` **không ném `ConcurrentModificationException`**. Nó phản ánh trạng thái map tại hoặc sau lúc tạo iterator và có thể thấy hoặc không thấy các thay đổi sau đó. Đây là kiểu **fail-safe / weakly consistent**, trái với iterator **fail-fast** của `HashMap`/`ArrayList` (ném CME khi bị sửa trong lúc duyệt). `CopyOnWriteArrayList` thì duyệt trên **bản chụp (snapshot)**. Xem thêm [Các Collection bên trong và fail-fast iterator](#jc-collections-internals).

**7. Bẫy hay gặp**

- **Không cho null key/value** (xem [vì sao](#jc-chm-null-lost-update)).
- Từng thao tác an toàn, nhưng **chuỗi get rồi put thì không**; dùng `merge`, `compute`, `putIfAbsent`.
- Hàm truyền vào `compute`/`merge`/`computeIfAbsent` chạy **khi đang giữ khóa bucket**: phải ngắn, không gọi I/O chậm và **không sửa chính map đó**.
- Hash kém (nhiều key trùng hash) vẫn làm bucket dài; key nên có `hashCode` phân bố tốt.

Xem thêm: [HashMap, ConcurrentHashMap, synchronizedMap](#java-core-2) · [Các cách đảm bảo thread safety](#jc-thread-safety).

### English

**Short answer:** Since Java 8, `ConcurrentHashMap` is an **array of bins** like `HashMap`, but it **does not lock the whole map**. Inserting into an **empty** bin uses **CAS** (no lock). A **non-empty** bin is updated under `synchronized` on **that bin's head node**, so other bins keep accepting writes in parallel. **Reads (`get`) take no lock** and rely on `volatile`. When the table fills up it does a **cooperative resize** (many threads help move bins), and `size()` is computed from **striped counters** much like `LongAdder`.

**1. Structure**

- An array `Node<K,V>[] table`; each bin is a **linked list**, and when a bin gets long (≥ 8 entries **and** the table has ≥ 64 bins) it becomes a **red-black tree** (`TreeBin`) for O(log n) lookups. If the table is smaller than 64 it **resizes** instead of treeifying.
- A node's `val` and `next` are `volatile`, which is why `get` can read without locking and still see completed writes.
- Default table size 16, load factor 0.75. The hash is "spread" (`h ^ (h >>> 16)`) to reduce collisions, as in `HashMap`.

**2. A `put`, step by step**

1. Compute the hash and pick bin `i`.
2. If the table is not created yet: initialise it (one thread wins via CAS on `sizeCtl`).
3. If bin `i` is **empty**: try to **CAS** the new node in; on failure, loop.
4. If the bin is **being moved (resize)**: this thread **helps transfer**, then retries.
5. Otherwise: `synchronized (headNode)`, walk the list/tree to replace the value or append.
6. If the bin length passes the threshold: treeify. Finally update the counter and check whether a resize is needed.

Compared with Java 7: it used **16 segments**, each a `ReentrantLock` guarding a small table, so maximum parallelism was the segment count. Java 8 locks at **bin level**, which is much finer.

**3. Lock-free reads (`get`)**

`get` computes the hash, reads the bin's head node (a `volatile` read) and walks on. It never blocks even while writers are active, so reads are fast and free of lock contention. The price: `get` may observe the state just before or just after a write in progress, but never a "half-written" value.

**4. Cooperative resize**

When the entry count exceeds `0.75 × bins`, the table doubles. Moving bins is **split into ranges**, and every thread (including threads calling `put`) grabs a range. A moved bin is marked with a special `ForwardingNode`; anyone who meets it **reads from the new table**. So the map **keeps serving reads and writes during a resize** and no single thread carries all the work.

**5. How `size()` works**

There is no single shared counter (it would be a CAS hot spot). Instead there is a `baseCount` and an array `CounterCell[]` (the same idea as `LongAdder`): each thread adds to its "own" cell and contending threads spread over several cells. `size()` **sums all cells**. While writers are active the result is only an **estimate** at one moment, so do not base logic on it. Use `mappingCount()` if the map may exceed `Integer.MAX_VALUE`.

**6. "Weakly consistent" iterators (fail-safe)**

A `ConcurrentHashMap` iterator **never throws `ConcurrentModificationException`**. It reflects the map at or after creation and may or may not see later changes. This is the **fail-safe / weakly consistent** style, as opposed to the **fail-fast** iterators of `HashMap`/`ArrayList` (they throw CME if modified during iteration). `CopyOnWriteArrayList` iterates over a **snapshot**. See [Collections internals and fail-fast iterators](#jc-collections-internals).

**7. Common traps**

- **No null keys/values** (see [why](#jc-chm-null-lost-update)).
- Each operation is safe, but **get-then-put is not**; use `merge`, `compute`, `putIfAbsent`.
- Functions passed to `compute`/`merge`/`computeIfAbsent` run **while holding the bin lock**: keep them short, avoid slow I/O and **never modify the same map**.
- Bad hashing (many keys with the same hash) still makes bins long; keys need a well-distributed `hashCode`.

See also: [HashMap, ConcurrentHashMap, synchronizedMap](#java-core-2) · [Ways to guarantee thread safety](#jc-thread-safety).

@@@ jc-threadpool-queue-full | Thread pool xử lý thế nào khi hàng đợi đầy? Các RejectedExecutionHandler. / What does a thread pool do when its work queue is full? The RejectedExecutionHandler policies. | java | threadpool,executor,rejection,backpressure,java-guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** `ThreadPoolExecutor` xử lý một task mới theo thứ tự: (1) nếu số thread **< corePoolSize** thì **tạo thread mới**; (2) nếu không thì **đưa vào hàng đợi**; (3) nếu **hàng đợi đầy** và số thread **< maximumPoolSize** thì **tạo thêm thread**; (4) nếu vẫn không được thì **từ chối** bằng `RejectedExecutionHandler`. Điểm mọi người hay nhầm: pool **chỉ tạo thread vượt core khi hàng đợi đã đầy**, không phải khi các thread core đang bận.

**1. Thử nghiệm đã chạy trên JDK 21** (core=2, max=4, queue=2, 6 task đều bị chặn)

```
after task1: pool=1 queue=0
after task2: pool=2 queue=0      <- đủ core
after task3: pool=2 queue=1      <- vào hàng đợi
after task4: pool=2 queue=2      <- hàng đợi đầy
after task5: pool=3 queue=2      <- mới tạo thread thứ 3
after task6: pool=4 queue=2      <- đạt max; task 7 sẽ bị từ chối
```

**2. Bốn chính sách từ chối mặc định**

Thử với core=1, max=2, queue=1 và 4 task (task 4 bị từ chối):

| Chính sách | Hành vi | Kết quả thực tế |
|---|---|---|
| `AbortPolicy` (mặc định) | Ném `RejectedExecutionException` | task 1-3 chạy, task 4 ném lỗi |
| `CallerRunsPolicy` | **Thread gọi `execute` tự chạy task** | cả 4 chạy; task 4 chạy trên thread **main** |
| `DiscardPolicy` | Bỏ task **âm thầm** | task 1-3 chạy, task 4 mất, không lỗi |
| `DiscardOldestPolicy` | Bỏ task **cũ nhất trong hàng đợi**, thử lại | task 2 bị bỏ; chạy 1, 3, 4 |

- **`CallerRunsPolicy`** tạo **backpressure tự nhiên**: thread gọi bị bận chạy task nên chậm lại, giảm tốc độ gửi thêm. Nhưng nếu thread gọi là thread xử lý request hoặc event loop thì sẽ làm **chậm cả request đó**; đừng dùng khi thread gọi không được phép bị chặn.
- **Discard**/`DiscardOldest` làm **mất việc không cảnh báo**, chỉ hợp với tác vụ "tốt nhất có thể" như metric.
- Có thể tự viết handler: ghi log, đo metric, đẩy vào hàng đợi phụ (Kafka, DB) hoặc trả 429/503 cho client.

**3. Cạm bẫy cấu hình hàng đợi**

- `Executors.newFixedThreadPool(n)` dùng **`LinkedBlockingQueue` không giới hạn**: hàng đợi không bao giờ đầy nên **không có từ chối**, task chồng chất trong bộ nhớ và cuối cùng là **`OutOfMemoryError`**. Tham số `maximumPoolSize` của loại pool này cũng vô nghĩa.
- `newCachedThreadPool()` dùng `SynchronousQueue` và max = `Integer.MAX_VALUE`: có thể tạo **hàng nghìn thread** khi tải tăng.
- Vì vậy production nên **tự tạo `ThreadPoolExecutor`** với hàng đợi **có giới hạn**, tên thread rõ ràng, và chính sách từ chối được chọn có chủ đích.
- Muốn pool tạo thread tới max **trước khi** xếp hàng thì dùng hàng đợi `SynchronousQueue`, hoặc `allowCoreThreadTimeOut`; còn `ThreadPoolExecutor` chuẩn luôn ưu tiên xếp hàng.

**4. Chọn kích thước**

- Tác vụ **CPU-bound**: số thread ≈ số core (hoặc core + 1).
- Tác vụ **I/O-bound**: nhiều hơn, ước lượng theo `core × (1 + thời gian chờ / thời gian tính toán)`, rồi **đo thực tế**.
- Hàng đợi nên đủ để hấp thụ đỉnh ngắn, nhưng không lớn đến mức che giấu việc hệ thống đang quá tải. Quá tải thật thì phải **từ chối sớm** và báo cho phía gọi. Xem [Hàng đợi và backpressure](#sd-queue-backpressure).
- Luôn **theo dõi**: số thread active, độ dài hàng đợi, số task bị từ chối, thời gian chờ trong hàng đợi.

Xem thêm: [ThreadPoolExecutor quyết định tạo thread thế nào](#concurrency-15) · [Virtual threads](#jn-virtual-threads).

### English

**Short answer:** A `ThreadPoolExecutor` handles a new task in this order: (1) if running threads **< corePoolSize**, **start a new thread**; (2) otherwise **enqueue** the task; (3) if the **queue is full** and threads **< maximumPoolSize**, **start an extra thread**; (4) otherwise **reject** it through the `RejectedExecutionHandler`. A common misunderstanding: the pool **only creates threads beyond the core when the queue is already full**, not when the core threads are merely busy.

**1. Experiment run on JDK 21** (core=2, max=4, queue=2, six blocking tasks)

```
after task1: pool=1 queue=0
after task2: pool=2 queue=0      <- core filled
after task3: pool=2 queue=1      <- goes to the queue
after task4: pool=2 queue=2      <- queue full
after task5: pool=3 queue=2      <- only now a 3rd thread is created
after task6: pool=4 queue=2      <- max reached; task 7 would be rejected
```

**2. The four built-in rejection policies**

Tested with core=1, max=2, queue=1 and 4 tasks (task 4 is rejected):

| Policy | Behaviour | Observed result |
|---|---|---|
| `AbortPolicy` (default) | Throws `RejectedExecutionException` | tasks 1-3 run, task 4 throws |
| `CallerRunsPolicy` | **The calling thread runs the task itself** | all 4 run; task 4 ran on the **main** thread |
| `DiscardPolicy` | Drops the task **silently** | tasks 1-3 run, task 4 lost, no error |
| `DiscardOldestPolicy` | Drops the **oldest queued** task and retries | task 2 dropped; 1, 3, 4 run |

- **`CallerRunsPolicy`** gives **natural backpressure**: the caller is busy running the task so it slows down and submits less. But if the caller is a request-handling thread or an event loop, that **request becomes slow**; do not use it where the caller must never block.
- **Discard**/`DiscardOldest` **lose work without warning**; fine only for best-effort jobs like metrics.
- You can write your own handler: log, record a metric, push to an overflow queue (Kafka, DB), or return 429/503 to the client.

**3. Queue configuration traps**

- `Executors.newFixedThreadPool(n)` uses an **unbounded `LinkedBlockingQueue`**: the queue never fills so **nothing is rejected**; tasks pile up in memory and you eventually get **`OutOfMemoryError`**. `maximumPoolSize` is meaningless for this pool.
- `newCachedThreadPool()` uses a `SynchronousQueue` with max = `Integer.MAX_VALUE`: under load it can create **thousands of threads**.
- So in production **build a `ThreadPoolExecutor` yourself** with a **bounded** queue, meaningful thread names, and a deliberately chosen rejection policy.
- To make the pool grow to max **before** queueing, use a `SynchronousQueue` or `allowCoreThreadTimeOut`; the standard `ThreadPoolExecutor` always prefers queueing.

**4. Sizing**

- **CPU-bound** work: threads ≈ number of cores (or cores + 1).
- **I/O-bound** work: more, estimated as `cores × (1 + wait time / compute time)`, then **measure**.
- The queue should absorb short bursts, but not be so large that it hides real overload. Under true overload you should **reject early** and tell the caller. See [Queues and backpressure](#sd-queue-backpressure).
- Always **monitor**: active threads, queue length, rejected task count, queue wait time.

See also: [How ThreadPoolExecutor decides to create threads](#concurrency-15) · [Virtual threads](#jn-virtual-threads).

@@@ jc-mutable-hashmap-key | Dùng object có thể thay đổi (mutable) làm key của HashMap thì hậu quả gì? / What happens if you use a mutable object as a HashMap key? | java | hashmap,mutable,hashcode,equals,java-guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** `HashMap` chọn bucket bằng `hashCode()` **tại lúc `put`**. Nếu sau đó bạn **sửa field tham gia vào `hashCode`/`equals`**, hash đổi nhưng entry vẫn nằm ở **bucket cũ**. Khi `get` bằng chính object đó, map tìm ở **bucket mới** và không thấy gì. Entry **còn trong map nhưng không thể truy cập**: dữ liệu "mồ côi", `size()` vẫn đếm, và là một dạng **memory leak**.

**1. Tái hiện (đã chạy trên JDK 21)**

```java
class Key {
    int id;
    Key(int id) { this.id = id; }
    @Override public boolean equals(Object o) { return o instanceof Key k && k.id == id; }
    @Override public int hashCode() { return Integer.hashCode(id); }
}

Map<Key, String> m = new HashMap<>();
Key k = new Key(1);
m.put(k, "v");
m.get(k);                 // "v"
k.id = 2;                 // đổi key sau khi đã put
m.get(k);                 // null  (hash mới -> bucket khác)
m.get(new Key(2));        // null
m.get(new Key(1));        // null  (đúng bucket nhưng equals(1) với key đã đổi là false)
m.size();                 // 1     (entry vẫn còn)
m.containsKey(k);         // false
```

Cả ba cách tìm đều thất bại: tìm bằng `k` (đã đổi) tới sai bucket; tìm bằng `Key(2)` cũng tới sai bucket (entry nằm ở bucket của hash(1)); tìm bằng `Key(1)` tới đúng bucket nhưng `equals` so với `k.id == 2` là false.

**2. Hậu quả thực tế**

- **Mất dữ liệu logic:** `get`/`containsKey`/`remove` không còn tìm thấy, cache "miss" ngẫu nhiên, hoặc **thêm trùng** vì map không nhận ra key đã có.
- **Memory leak:** entry mồ côi không thể `remove`, chỉ hết khi cả map bị bỏ.
- Với `HashSet`: cũng tương tự, vì nó dựa trên `HashMap`.
- **`TreeMap`/`TreeSet`:** sửa trường dùng để so sánh làm cây mất thứ tự, `contains`/`remove` có thể sai.
- Lỗi này **không ném exception**, chỉ cho kết quả sai, nên rất khó debug.

**3. Cách phòng tránh**

- Dùng key **immutable**: `String`, `Integer`, `UUID`, `LocalDate`, enum, hoặc **`record`** (field `final`).
- Nếu bắt buộc dùng class của bạn: field `final`, không có setter cho các field tham gia `equals`/`hashCode`, và **sao chép phòng thủ** (`List.copyOf`) với field là collection.
- Nếu `hashCode` phụ thuộc field có thể đổi, **không đưa vào map**; hoặc **remove trước, sửa, rồi put lại**.
- Đừng để `hashCode` phụ thuộc vào trạng thái biến động (ví dụ số lần truy cập, timestamp cập nhật).
- Với entity JPA, **không dùng toàn bộ field** (đặc biệt là `id` tự sinh, null trước khi persist) làm `hashCode` một cách ngây thơ; dùng business key ổn định hoặc `id` cố định sau khi persist.

**4. Quy tắc `equals` và `hashCode`**

Hai object `equals` thì **phải** cùng `hashCode`; `hashCode` phải **ổn định** trong suốt thời gian object nằm trong một Collection dựa trên hash. Xem [equals và hashCode](#java-core-3) · [Vì sao String immutable](#java-core-4) · [HashMap bên trong](#java-core-1).

### English

**Short answer:** `HashMap` picks the bucket from `hashCode()` **at `put` time**. If you later **modify a field used by `hashCode`/`equals`**, the hash changes but the entry stays in the **old bucket**. Looking it up with that same object goes to the **new bucket** and finds nothing. The entry is **still in the map but unreachable**: orphaned data, still counted by `size()`, and effectively a **memory leak**.

**1. Reproduction (run on JDK 21)**

```java
class Key {
    int id;
    Key(int id) { this.id = id; }
    @Override public boolean equals(Object o) { return o instanceof Key k && k.id == id; }
    @Override public int hashCode() { return Integer.hashCode(id); }
}

Map<Key, String> m = new HashMap<>();
Key k = new Key(1);
m.put(k, "v");
m.get(k);                 // "v"
k.id = 2;                 // mutate the key after put
m.get(k);                 // null  (new hash -> different bucket)
m.get(new Key(2));        // null
m.get(new Key(1));        // null  (right bucket, but equals(1) vs the mutated key is false)
m.size();                 // 1     (the entry is still there)
m.containsKey(k);         // false
```

All three lookups fail: using `k` (now mutated) goes to the wrong bucket; `Key(2)` also goes to the wrong bucket (the entry sits in the bucket of hash(1)); `Key(1)` reaches the right bucket but `equals` against `k.id == 2` is false.

**2. Real consequences**

- **Logical data loss:** `get`/`containsKey`/`remove` no longer find it, caches "miss" randomly, or you get **duplicates** because the map does not recognise the existing key.
- **Memory leak:** the orphaned entry cannot be `remove`d; it only goes away when the whole map is dropped.
- `HashSet` behaves the same, since it is built on `HashMap`.
- **`TreeMap`/`TreeSet`:** changing the comparison field breaks the tree's ordering, so `contains`/`remove` may be wrong.
- No exception is thrown, only wrong results, which makes it very hard to debug.

**3. How to prevent it**

- Use **immutable** keys: `String`, `Integer`, `UUID`, `LocalDate`, enums, or a **`record`** (`final` fields).
- If you must use your own class: `final` fields, no setters for fields used in `equals`/`hashCode`, and **defensive copies** (`List.copyOf`) for collection fields.
- If `hashCode` depends on a field that can change, **do not put it in a map**; or **remove, modify, then put again**.
- Do not make `hashCode` depend on volatile state (access counters, last-updated timestamps).
- For JPA entities, do not naively hash **all fields** (especially a generated `id`, which is null before persist); use a stable business key, or an `id` that is fixed after persist.

**4. The `equals`/`hashCode` rules**

Two objects that are `equals` **must** have the same `hashCode`; `hashCode` must be **stable** for as long as the object sits in a hash-based collection. See [equals and hashCode](#java-core-3) · [Why String is immutable](#java-core-4) · [HashMap internals](#java-core-1).

@@@ jc-solid-examples | Giải thích SOLID bằng ví dụ thực tế (đơn hàng, thanh toán, thông báo). / Explain the SOLID principles with a real-world example (orders, payments, notifications). | java | solid,oop,design,clean-code,java-guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** SOLID là 5 nguyên tắc giúp code **dễ sửa mà không vỡ chỗ khác**: **S**ingle Responsibility (một lý do để thay đổi), **O**pen/Closed (mở rộng không phải sửa), **L**iskov Substitution (lớp con thay được lớp cha mà không làm sai hành vi), **I**nterface Segregation (interface nhỏ, đúng nhu cầu), **D**ependency Inversion (phụ thuộc vào abstraction, không phụ thuộc cài đặt cụ thể). Ví dụ xuyên suốt: hệ thống **đặt hàng và thanh toán**.

**S: Single Responsibility.** Một class chỉ nên có **một lý do để thay đổi**.

Xấu: `OrderService` vừa tính tiền, vừa lưu DB, vừa gửi email, vừa sinh PDF hóa đơn. Đổi mẫu email cũng phải sửa class tính tiền.

```java
class OrderService {            // chỉ điều phối nghiệp vụ đơn hàng
    private final PricingCalculator pricing;
    private final OrderRepository orders;
    private final OrderNotifier notifier;
    // ...
    Order place(Cart cart) {
        Order o = new Order(cart, pricing.total(cart));
        orders.save(o);
        notifier.orderPlaced(o);
        return o;
    }
}
```

**O: Open/Closed.** Mở để **mở rộng**, đóng để **sửa**. Thay chuỗi `if/else` theo loại bằng đa hình.

Xấu: `if (type == CARD) ... else if (type == MOMO) ...` ở khắp nơi; thêm phương thức thanh toán mới phải sửa code cũ đã test.

```java
interface PaymentMethod { PaymentResult pay(Money amount); }
class CardPayment implements PaymentMethod { /* ... */ }
class WalletPayment implements PaymentMethod { /* ... */ }
// Thêm BankTransferPayment: chỉ thêm class mới, OrderService không đổi.
```

Trong Spring, inject `Map<String, PaymentMethod>` hoặc `List<PaymentMethod>` để chọn theo loại mà không có `if`.

**L: Liskov Substitution.** Mọi chỗ dùng `Parent` phải chạy đúng khi đưa vào `Child`.

Vi phạm kinh điển: `ReadOnlyOrderRepository extends OrderRepository` nhưng `save()` ném `UnsupportedOperationException`. Code gọi `repo.save(...)` trên kiểu cha sẽ vỡ lúc chạy. Cách sửa: tách interface (`OrderReader` và `OrderWriter`), không bắt lớp con "giả vờ" làm việc nó không làm được. Dấu hiệu khác: lớp con **siết chặt điều kiện đầu vào**, **nới lỏng đầu ra**, hoặc ném exception mà lớp cha không khai báo.

**I: Interface Segregation.** Đừng ép client phụ thuộc vào method nó không dùng.

Xấu: `interface Notifier { sendEmail(); sendSms(); sendPush(); }` và một class chỉ gửi email vẫn phải cài cả SMS và push (ném lỗi). Tốt hơn: `EmailSender`, `SmsSender`, `PushSender` riêng; class nào cần gì thì nhận interface đó.

**D: Dependency Inversion.** Module cấp cao không phụ thuộc module cấp thấp; **cả hai cùng phụ thuộc abstraction**.

```java
// Xấu: new cứng, không test được, không đổi được nhà cung cấp
class OrderService { private final StripeClient stripe = new StripeClient(); }

// Tốt: phụ thuộc interface, được inject
class OrderService {
    private final PaymentGateway gateway;          // interface
    OrderService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

Spring IoC chính là công cụ thực hiện D (constructor injection). Lợi ích: **unit test bằng mock/fake**, đổi nhà cung cấp mà không sửa nghiệp vụ.

**Cách trả lời phỏng vấn tốt**

- Với mỗi chữ cái: **một câu định nghĩa, một dấu hiệu vi phạm, một ví dụ sửa**.
- Nêu **mặt trái**: áp dụng máy móc dẫn đến quá nhiều class/interface (over-engineering). Chỉ tách khi thấy **thật sự có lý do thay đổi khác nhau** hoặc cần mở rộng.
- Gắn với kinh nghiệm: ví dụ `PaymentMethod` strategy, repository interface, mock trong test. Xem thêm [Design pattern đã dùng và SOLID](#spring-9).

### English

**Short answer:** SOLID is five principles for code that is **easy to change without breaking other parts**: **S**ingle Responsibility (one reason to change), **O**pen/Closed (extend without modifying), **L**iskov Substitution (a subclass can replace its parent without breaking behaviour), **I**nterface Segregation (small, focused interfaces), **D**ependency Inversion (depend on abstractions, not concrete implementations). Running example: an **order and payment** system.

**S: Single Responsibility.** A class should have **one reason to change**.

Bad: `OrderService` calculates prices, saves to the DB, sends email and renders the PDF invoice. Changing the email template means touching the pricing class.

```java
class OrderService {            // only orchestrates the order use case
    private final PricingCalculator pricing;
    private final OrderRepository orders;
    private final OrderNotifier notifier;
    // ...
    Order place(Cart cart) {
        Order o = new Order(cart, pricing.total(cart));
        orders.save(o);
        notifier.orderPlaced(o);
        return o;
    }
}
```

**O: Open/Closed.** Open for **extension**, closed for **modification**. Replace type-based `if/else` chains with polymorphism.

Bad: `if (type == CARD) ... else if (type == MOMO) ...` everywhere; adding a payment method means editing tested code.

```java
interface PaymentMethod { PaymentResult pay(Money amount); }
class CardPayment implements PaymentMethod { /* ... */ }
class WalletPayment implements PaymentMethod { /* ... */ }
// Add BankTransferPayment: just a new class, OrderService is unchanged.
```

In Spring, inject a `Map<String, PaymentMethod>` or `List<PaymentMethod>` to pick by type without `if`.

**L: Liskov Substitution.** Anywhere `Parent` is used must still work with `Child`.

Classic violation: `ReadOnlyOrderRepository extends OrderRepository` but `save()` throws `UnsupportedOperationException`. Code calling `repo.save(...)` on the parent type breaks at runtime. Fix: split the interface (`OrderReader` and `OrderWriter`) and do not make a subclass "pretend" to do something it cannot. Other signs: the subclass **tightens preconditions**, **weakens postconditions**, or throws exceptions the parent does not declare.

**I: Interface Segregation.** Do not force clients to depend on methods they do not use.

Bad: `interface Notifier { sendEmail(); sendSms(); sendPush(); }` and a class that only sends email must still implement SMS and push (throwing errors). Better: separate `EmailSender`, `SmsSender`, `PushSender`; each class receives only what it needs.

**D: Dependency Inversion.** High-level modules should not depend on low-level modules; **both depend on abstractions**.

```java
// Bad: hard-coded new, untestable, cannot swap providers
class OrderService { private final StripeClient stripe = new StripeClient(); }

// Good: depends on an interface and is injected
class OrderService {
    private final PaymentGateway gateway;          // interface
    OrderService(PaymentGateway gateway) { this.gateway = gateway; }
}
```

Spring IoC is the tool that implements D (constructor injection). Benefits: **unit tests with mocks/fakes**, and swapping providers without touching business logic.

**How to answer well in an interview**

- For each letter: **one-sentence definition, one sign of violation, one fix**.
- State the **downside**: applying it mechanically produces too many classes/interfaces (over-engineering). Split only when there are **genuinely different reasons to change** or you need extension.
- Tie it to your experience: the `PaymentMethod` strategy, repository interfaces, mocks in tests. See also [Design patterns used and SOLID](#spring-9).

@@@ jc-optional-orelse | Optional: orElse() khác orElseGet() thế nào? Dùng sai ra sao? / Optional: how do orElse() and orElseGet() differ, and how do you misuse them? | java | optional,orelse,orelseget,lazy-evaluation,java-guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** `orElse(x)` nhận **một giá trị đã được tính sẵn**, nên biểu thức `x` **luôn chạy**, kể cả khi Optional **có giá trị**. `orElseGet(supplier)` nhận **một Supplier**, chỉ được gọi **khi Optional rỗng** (lazy). Vì vậy nếu giá trị mặc định **tốn kém hoặc có tác dụng phụ** (gọi DB, gọi API, tạo object nặng, ghi log), hãy dùng `orElseGet`.

**1. Kết quả đã chạy trên JDK 21**

```java
static String expensive() { System.out.println("  expensive() called"); return "db"; }

Optional.of("x").orElse(expensive());        // in "expensive() called"  <- vẫn gọi dù có giá trị!
Optional.of("x").orElseGet(Main::expensive); // không in gì
Optional.empty().orElseGet(Main::expensive); // in "expensive() called"  (rỗng nên mới gọi)
```

Lý do: trong Java, tham số được **tính trước khi gọi method**. `orElse(expensive())` gọi `expensive()` trước, rồi mới truyền kết quả vào `orElse`. Còn `orElseGet(Main::expensive)` chỉ truyền **tham chiếu hàm**, không tính gì cho tới khi cần.

**2. Lỗi thực tế hay gặp**

```java
// Sai: luôn truy vấn DB dù cache đã có giá trị
User u = cache.find(id).orElse(userRepository.findById(id).orElseThrow());

// Đúng
User u = cache.find(id).orElseGet(() -> userRepository.findById(id).orElseThrow());
```

Biến thể tệ hơn: `orElse(createAndSaveDefault())` **luôn tạo và lưu** một bản ghi mặc định, kể cả khi đã có dữ liệu thật.

**3. Khi nào dùng cái nào**

- `orElse(CONSTANT)`: giá trị mặc định là **hằng số/biểu thức rẻ** (`""`, `0`, `Collections.emptyList()`). Đơn giản, đọc dễ.
- `orElseGet(() -> ...)`: giá trị phải **tính toán**, tạo object mới, hoặc có I/O.
- `orElseThrow(() -> new NotFoundException(id))`: khi thiếu giá trị là **lỗi nghiệp vụ**. Supplier cũng lazy nên không tạo exception khi không cần. (Từ Java 10 có `orElseThrow()` không tham số, ném `NoSuchElementException`.)
- `or(() -> Optional...)` (Java 9): thử một Optional khác khi rỗng, cũng lazy.

**4. Các cách dùng Optional sai (nối với bài [Optional dùng để làm gì](#java-modern-9))**

- Gọi `.get()` mà không kiểm tra: dễ ném `NoSuchElementException`.
- `if (opt.isPresent()) { opt.get() }` thay cho `map`/`orElseGet`: dài dòng, mất lợi ích.
- Dùng Optional làm **field hoặc tham số method** hoặc trong DTO/entity: chủ yếu nên là **kiểu trả về** của method.
- Trả về `Optional<List<T>>`: hãy trả về **danh sách rỗng**.
- Đặt `Optional` rồi gọi `.orElse(null)` khắp nơi: chuyển lại thành null, mất ý nghĩa.

### English

**Short answer:** `orElse(x)` takes **an already-computed value**, so the expression `x` **always runs**, even when the Optional **has a value**. `orElseGet(supplier)` takes **a Supplier** that is only called **when the Optional is empty** (lazy). So if the default is **expensive or has side effects** (DB call, API call, heavy object, logging), use `orElseGet`.

**1. Results (run on JDK 21)**

```java
static String expensive() { System.out.println("  expensive() called"); return "db"; }

Optional.of("x").orElse(expensive());        // prints "expensive() called"  <- called even with a value!
Optional.of("x").orElseGet(Main::expensive); // prints nothing
Optional.empty().orElseGet(Main::expensive); // prints "expensive() called"  (empty, so it runs)
```

Reason: in Java, arguments are **evaluated before the method call**. `orElse(expensive())` calls `expensive()` first and then passes the result. `orElseGet(Main::expensive)` only passes a **function reference** and computes nothing until needed.

**2. A real-world bug**

```java
// Wrong: always queries the DB even when the cache has a value
User u = cache.find(id).orElse(userRepository.findById(id).orElseThrow());

// Right
User u = cache.find(id).orElseGet(() -> userRepository.findById(id).orElseThrow());
```

A worse variant: `orElse(createAndSaveDefault())` **always creates and saves** a default record, even when real data exists.

**3. Which one to use**

- `orElse(CONSTANT)`: the default is a **constant or cheap expression** (`""`, `0`, `Collections.emptyList()`). Simple and readable.
- `orElseGet(() -> ...)`: the value must be **computed**, creates a new object, or does I/O.
- `orElseThrow(() -> new NotFoundException(id))`: when absence is a **business error**. The supplier is lazy too, so no exception is created unless needed. (Since Java 10 there is a no-arg `orElseThrow()` throwing `NoSuchElementException`.)
- `or(() -> Optional...)` (Java 9): try another Optional when empty, also lazy.

**4. Other ways Optional is misused (see [What is Optional for](#java-modern-9))**

- Calling `.get()` without checking: easily throws `NoSuchElementException`.
- `if (opt.isPresent()) { opt.get() }` instead of `map`/`orElseGet`: verbose and loses the benefit.
- Using Optional as a **field or method parameter**, or in DTOs/entities: it is mainly meant as a **return type**.
- Returning `Optional<List<T>>`: return an **empty list** instead.
- Wrapping in Optional and then `.orElse(null)` everywhere: back to null, the meaning is lost.

@@@ jvm-oom-production | OutOfMemoryError trên production: điều tra gì trước tiên? / OutOfMemoryError in production: what do you investigate first? | java | oom,jvm,heap-dump,memory-leak,troubleshooting,java-guide | qa | JVM và bộ nhớ
### Tiếng Việt

**Trả lời ngắn:** Việc đầu tiên là **đọc đúng loại OOM** (thông điệp sau `OutOfMemoryError:`) và **giữ lại bằng chứng (heap dump, GC log) trước khi restart**. Mỗi loại OOM chỉ về một vùng bộ nhớ khác nhau, nên đừng vội tăng `-Xmx`. Sau đó dùng heap dump để tìm **cái gì đang giữ bộ nhớ** (dominator tree), rồi sửa nguyên nhân thật (leak, cache không giới hạn, truy vấn quá lớn).

**1. Bước 0: giảm thiệt hại và giữ bằng chứng**

- Nếu dịch vụ đang chết: **rollback** bản deploy gần nhất, hoặc restart/scale thêm instance để phục vụ, nhưng **lấy heap dump trước** nếu process còn sống (`jcmd <pid> GC.heap_dump /tmp/heap.hprof`).
- Chuẩn bị sẵn từ trước, rất quan trọng: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`, `-Xlog:gc*:file=gc.log`, và cân nhắc `-XX:+ExitOnOutOfMemoryError` để process **chết hẳn và được orchestrator khởi động lại** thay vì chạy trong trạng thái hỏng. Trong container, nhớ gắn **volume** cho thư mục dump.

**2. Phân loại theo thông điệp**

| Thông điệp | Nghĩa là gì | Hướng điều tra |
|---|---|---|
| `Java heap space` | Heap đầy dữ liệu còn sống | Heap dump: ai giữ? leak hay tải thật sự lớn? |
| `GC overhead limit exceeded` | JVM tốn >98% thời gian cho GC mà thu hồi <2% | Cùng hướng với heap space; xem GC log |
| `Metaspace` | Quá nhiều class (classloader leak, sinh class động, hot redeploy) | Đếm class, tìm classloader bị giữ lại |
| `unable to create native thread` | Hết thread hoặc bộ nhớ native/giới hạn OS | Đếm thread (`jcmd Thread.print`), giới hạn `ulimit -u`, pool không giới hạn |
| `Direct buffer memory` | Hết bộ nhớ direct (Netty, NIO) | `-XX:MaxDirectMemorySize`, buffer không release |
| `Requested array size exceeds VM limit` | Cấp phát mảng quá lớn | Tìm đoạn đọc cả file/result set vào RAM |

**Khác biệt quan trọng:** trong Kubernetes, pod bị **`OOMKilled` (exit 137)** là **kernel/cgroup** giết process vì vượt giới hạn bộ nhớ của container, **không phải** `OutOfMemoryError` của Java. Heap + Metaspace + thread stack + direct memory + code cache đều tính vào giới hạn đó. Đặt `-XX:MaxRAMPercentage` (ví dụ 70) để chừa chỗ cho phần ngoài heap.

**3. Phân tích heap dump**

1. Mở bằng **Eclipse MAT** (hoặc VisualVM / IntelliJ profiler), chạy **Leak Suspects**.
2. Xem **Dominator Tree**: object nào giữ nhiều bộ nhớ nhất (retained size).
3. Xem **Path to GC Roots** của object nghi ngờ: chuỗi tham chiếu nào khiến nó không được thu gom.
4. Dùng **histogram** (`jcmd <pid> GC.class_histogram`): lớp nào có số lượng/kích thước bất thường.
5. So sánh **hai dump** cách nhau một khoảng thời gian: cái gì tăng liên tục là nghi phạm chính.

**4. Thủ phạm thường gặp**

- **Cache hoặc `Map` static không giới hạn** (không TTL, không eviction); dùng Caffeine với `maximumSize`/`expireAfterWrite`.
- **`ThreadLocal` không `remove()`** trong thread pool, giữ object theo thread suốt đời.
- **Listener/callback không hủy đăng ký**; collection static chỉ thêm không bớt.
- **Đọc cả tập dữ liệu lớn vào bộ nhớ**: `findAll()` không phân trang, đọc file lớn một lần, JSON khổng lồ; dùng phân trang/stream/cursor.
- **Hàng đợi không giới hạn** (xem [Thread pool đầy](#jc-threadpool-queue-full)).
- **Kết nối/stream không đóng**; session HTTP quá lớn; bộ đệm Netty rò rỉ.
- **Tải thật sự lớn hơn dự kiến**: khi đó mới tăng heap hoặc scale ngang, sau khi đã loại trừ leak.

**5. Sau khi tìm ra nguyên nhân**

Viết test hoặc benchmark tái hiện, sửa gốc rễ, thêm **cảnh báo** (heap sau GC đầy > 80%, tần suất GC, số thread), và ghi lại postmortem. Xem [Các vùng nhớ của JVM](#jvm-10) · [Tìm memory leak](#jvm-12) · [Điều tra ứng dụng chạy chậm](#sp-slow-app).

### English

**Short answer:** First **read the exact type of OOM** (the message after `OutOfMemoryError:`) and **preserve evidence (heap dump, GC log) before restarting**. Each variant points to a different memory area, so do not just raise `-Xmx`. Then use the heap dump to find **what is holding the memory** (dominator tree) and fix the real cause (leak, unbounded cache, oversized query).

**1. Step 0: limit damage and keep evidence**

- If the service is down: **roll back** the latest deploy, or restart/scale out to keep serving, but **take a heap dump first** if the process is still alive (`jcmd <pid> GC.heap_dump /tmp/heap.hprof`).
- Prepare in advance, which matters a lot: `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps`, `-Xlog:gc*:file=gc.log`, and consider `-XX:+ExitOnOutOfMemoryError` so the process **dies and the orchestrator restarts it** rather than running in a broken state. In containers, mount a **volume** for the dump directory.

**2. Classify by message**

| Message | Meaning | Where to look |
|---|---|---|
| `Java heap space` | Heap full of live data | Heap dump: who holds it? leak or genuinely large load? |
| `GC overhead limit exceeded` | JVM spends >98% of time in GC recovering <2% | Same as heap space; check GC logs |
| `Metaspace` | Too many classes (classloader leak, dynamic class generation, hot redeploys) | Count classes, find retained classloaders |
| `unable to create native thread` | Out of threads or native memory/OS limits | Count threads (`jcmd Thread.print`), `ulimit -u`, unbounded pools |
| `Direct buffer memory` | Out of direct memory (Netty, NIO) | `-XX:MaxDirectMemorySize`, buffers not released |
| `Requested array size exceeds VM limit` | Allocating an enormous array | Find code reading a whole file/result set into RAM |

**Important difference:** in Kubernetes a pod that is **`OOMKilled` (exit 137)** was killed by the **kernel/cgroup** for exceeding the container's memory limit; it is **not** a Java `OutOfMemoryError`. Heap + Metaspace + thread stacks + direct memory + code cache all count toward that limit. Set `-XX:MaxRAMPercentage` (for example 70) to leave room for non-heap memory.

**3. Analysing the heap dump**

1. Open it in **Eclipse MAT** (or VisualVM / the IntelliJ profiler) and run **Leak Suspects**.
2. Check the **Dominator Tree**: which objects retain the most memory.
3. For a suspect, view **Path to GC Roots**: which reference chain keeps it alive.
4. Use the **histogram** (`jcmd <pid> GC.class_histogram`): which classes have abnormal counts/sizes.
5. Compare **two dumps** taken some time apart: whatever keeps growing is the prime suspect.

**4. Usual culprits**

- **Unbounded caches or static `Map`s** (no TTL, no eviction); use Caffeine with `maximumSize`/`expireAfterWrite`.
- **`ThreadLocal` without `remove()`** in thread pools, keeping objects per thread forever.
- **Listeners/callbacks never unregistered**; static collections that only grow.
- **Loading a whole large dataset into memory**: `findAll()` without pagination, reading a huge file at once, giant JSON; use pagination/streaming/cursors.
- **Unbounded queues** (see [Thread pool queue full](#jc-threadpool-queue-full)).
- **Unclosed connections/streams**; oversized HTTP sessions; leaking Netty buffers.
- **Genuinely larger load than planned**: only then raise the heap or scale out, after ruling out a leak.

**5. Once you find the cause**

Write a test or benchmark that reproduces it, fix the root cause, add **alerts** (post-GC heap > 80%, GC frequency, thread count) and write a postmortem. See [JVM memory areas](#jvm-10) · [Finding a memory leak](#jvm-12) · [Investigating a slow application](#sp-slow-app).

@@@ sp-global-exception-handling | Xử lý exception toàn cục trong Spring Boot: @RestControllerAdvice và ProblemDetail. / Global exception handling in Spring Boot: @RestControllerAdvice and ProblemDetail. | spring | exception,controlleradvice,problemdetail,validation,rest,java-guide | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** Dùng một class **`@RestControllerAdvice`** chứa các method **`@ExceptionHandler`**, mỗi method biến một loại exception thành **response lỗi nhất quán** (mã HTTP, mã lỗi, thông điệp, correlation id). Controller và service chỉ **ném exception nghiệp vụ**, không tự build response lỗi. Với Spring 6 / Spring Boot 3 nên trả về **`ProblemDetail`** (chuẩn RFC 7807/9457, `application/problem+json`).

**1. Mẫu cài đặt**

```java
@RestControllerAdvice
class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    ProblemDetail notFound(NotFoundException ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        p.setTitle("Resource not found");
        p.setProperty("code", "RESOURCE_NOT_FOUND");
        return p;
    }

    @ExceptionHandler(BusinessRuleException.class)
    ProblemDetail business(BusinessRuleException ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        p.setProperty("code", ex.getCode());
        return p;
    }

    @ExceptionHandler(Exception.class)        // lưới an toàn cuối cùng
    ProblemDetail unexpected(Exception ex) {
        log.error("Unhandled exception", ex);  // log đầy đủ stack trace PHÍA SERVER
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR,
                "An unexpected error occurred");   // KHÔNG lộ chi tiết nội bộ cho client
    }
}
```

- Kế thừa `ResponseEntityExceptionHandler` để có sẵn xử lý các lỗi chuẩn của Spring MVC (sai kiểu tham số, body không đọc được, method không hỗ trợ...) và **ghi đè** `handleMethodArgumentNotValid` để trả lỗi validation theo từng field.
- Bật `spring.mvc.problemdetails.enabled=true` để Spring tự trả `ProblemDetail` cho các lỗi MVC chuẩn.

**2. Lỗi validation**

```java
@Override
protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex,
        HttpHeaders headers, HttpStatusCode status, WebRequest request) {
    Map<String, String> errors = new LinkedHashMap<>();
    ex.getBindingResult().getFieldErrors()
      .forEach(f -> errors.put(f.getField(), f.getDefaultMessage()));
    ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
    p.setProperty("errors", errors);
    return ResponseEntity.badRequest().body(p);
}
```

`@Valid @RequestBody` ném `MethodArgumentNotValidException`; `@Validated` trên `@PathVariable`/`@RequestParam` ném `ConstraintViolationException`: cần handler riêng cho cả hai.

**3. Quy tắc thiết kế**

- Ánh xạ rõ: **400** dữ liệu sai, **401/403** xác thực/quyền, **404** không có, **409** xung đột (ví dụ trùng, sai version), **422** vi phạm quy tắc nghiệp vụ, **429** quá giới hạn, **500** lỗi không lường trước, **503** phụ thuộc đang hỏng.
- Dùng **mã lỗi ổn định** (`code`) cho client xử lý, không bắt client parse thông điệp.
- **Không** trả stack trace, tên bảng, câu SQL cho client; chỉ log phía server kèm **correlation/trace id** và trả id đó cho client để hỗ trợ tra cứu.
- Exception nghiệp vụ thường kế thừa `RuntimeException` (unchecked) để không phải khai báo khắp nơi, và để `@Transactional` **rollback** theo mặc định. Xem [Checked và unchecked](#java-core-6).
- Handler được chọn theo **exception cụ thể nhất khớp**; `Exception.class` là chốt cuối. Có thể giới hạn phạm vi advice bằng `basePackages`.

**4. Những chỗ `@ControllerAdvice` KHÔNG bắt được**

- Lỗi xảy ra **ở Servlet Filter** hoặc ở **Spring Security** (trước `DispatcherServlet`): 401/403 do `AuthenticationEntryPoint` và `AccessDeniedHandler` xử lý. Xem [401 vs 403](#sp-security-401-403). Chú ý: handler `Exception.class` chung có thể **nuốt `AccessDeniedException`** của method security và trả 500, hãy xử lý riêng hoặc ném lại.
- Lỗi trong code **bất đồng bộ** (`@Async`, thread khác) không về controller; cần `AsyncUncaughtExceptionHandler`.
- Lỗi ở consumer Kafka/message: dùng error handler và DLQ của chính listener container (xem [DLQ](#kafka-13)).

### English

**Short answer:** Use a **`@RestControllerAdvice`** class holding **`@ExceptionHandler`** methods, each turning one exception type into a **consistent error response** (HTTP status, error code, message, correlation id). Controllers and services only **throw business exceptions** and never build error responses themselves. With Spring 6 / Spring Boot 3 prefer returning **`ProblemDetail`** (the RFC 7807/9457 standard, `application/problem+json`).

**1. Implementation pattern**

```java
@RestControllerAdvice
class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(NotFoundException.class)
    ProblemDetail notFound(NotFoundException ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        p.setTitle("Resource not found");
        p.setProperty("code", "RESOURCE_NOT_FOUND");
        return p;
    }

    @ExceptionHandler(BusinessRuleException.class)
    ProblemDetail business(BusinessRuleException ex) {
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage());
        p.setProperty("code", ex.getCode());
        return p;
    }

    @ExceptionHandler(Exception.class)        // the final safety net
    ProblemDetail unexpected(Exception ex) {
        log.error("Unhandled exception", ex);  // full stack trace stays SERVER-SIDE
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR,
                "An unexpected error occurred");   // do NOT leak internals to the client
    }
}
```

- Extend `ResponseEntityExceptionHandler` to get ready-made handling of Spring MVC's standard errors (wrong parameter type, unreadable body, unsupported method...) and **override** `handleMethodArgumentNotValid` to return per-field validation errors.
- Set `spring.mvc.problemdetails.enabled=true` so Spring returns `ProblemDetail` for the standard MVC errors automatically.

**2. Validation errors**

```java
@Override
protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex,
        HttpHeaders headers, HttpStatusCode status, WebRequest request) {
    Map<String, String> errors = new LinkedHashMap<>();
    ex.getBindingResult().getFieldErrors()
      .forEach(f -> errors.put(f.getField(), f.getDefaultMessage()));
    ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
    p.setProperty("errors", errors);
    return ResponseEntity.badRequest().body(p);
}
```

`@Valid @RequestBody` throws `MethodArgumentNotValidException`; `@Validated` on `@PathVariable`/`@RequestParam` throws `ConstraintViolationException`: handle both.

**3. Design rules**

- Map clearly: **400** bad input, **401/403** authentication/permission, **404** not found, **409** conflict (duplicate, wrong version), **422** business-rule violation, **429** rate limited, **500** unexpected error, **503** a dependency is down.
- Use **stable error codes** (`code`) that clients can switch on, instead of making them parse messages.
- **Never** return stack traces, table names or SQL to clients; log server-side with a **correlation/trace id** and give that id to the client for support.
- Business exceptions usually extend `RuntimeException` (unchecked) so they need not be declared everywhere and so `@Transactional` **rolls back** by default. See [Checked vs unchecked](#java-core-6).
- The handler chosen is the **most specific matching exception**; `Exception.class` is the last resort. You can scope the advice with `basePackages`.

**4. What `@ControllerAdvice` does NOT catch**

- Errors raised **in Servlet Filters** or **Spring Security** (before the `DispatcherServlet`): 401/403 are handled by `AuthenticationEntryPoint` and `AccessDeniedHandler`. See [401 vs 403](#sp-security-401-403). Beware: a generic `Exception.class` handler can **swallow method-security `AccessDeniedException`** and return 500; handle it separately or rethrow.
- Errors in **asynchronous** code (`@Async`, other threads) never reach the controller; use an `AsyncUncaughtExceptionHandler`.
- Errors in Kafka/message consumers: use the listener container's own error handler and DLQ (see [DLQ](#kafka-13)).

@@@ sp-tx-self-invocation | Vì sao @Transactional không có tác dụng khi gọi method trong cùng một class (self-invocation)? / Why does @Transactional fail on self-invocation within the same class? | spring | transactional,proxy,self-invocation,aop,java-guide | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** `@Transactional` hoạt động nhờ **proxy**: Spring tạo một object bao quanh bean của bạn, và **proxy mới là nơi mở/commit/rollback transaction**. Khi code **bên ngoài** gọi method, nó đi qua proxy nên có transaction. Nhưng khi một method trong class **gọi method khác của chính class đó** (`this.other()`), lời gọi **đi thẳng vào object thật, bỏ qua proxy**, nên annotation trên method được gọi **không có hiệu lực**.

**1. Mô phỏng bằng JDK Proxy thuần (đã chạy trên JDK 21)**

```java
interface Svc { void outer(); void inner(); }
class Impl implements Svc {
    public void outer() { System.out.println("  outer"); this.inner(); }   // self-invocation
    public void inner() { System.out.println("  inner"); }
}
Svc target = new Impl();
Svc proxy = (Svc) Proxy.newProxyInstance(Svc.class.getClassLoader(), new Class<?>[]{Svc.class},
    (p, m, args) -> {
        System.out.println("  [proxy] BEGIN tx before " + m.getName());
        Object r = m.invoke(target, args);
        System.out.println("  [proxy] COMMIT after " + m.getName());
        return r;
    });
```

```
proxy.outer():              proxy.inner():
  [proxy] BEGIN tx before outer     [proxy] BEGIN tx before inner
  outer                             inner
  inner      <- KHÔNG có BEGIN      [proxy] COMMIT after inner
  [proxy] COMMIT after outer
```

Khi gọi `proxy.outer()`, transaction chỉ bao quanh **`outer`**; lời gọi `this.inner()` bên trong không qua proxy nên **không có bước nào** liên quan đến `inner`. Spring làm đúng như vậy (với CGLIB subclass proxy, ý tưởng giống nhau).

**2. Hệ quả trong Spring**

```java
@Service
class OrderService {
    public void placeOrder(Order o) {       // không có @Transactional
        this.save(o);                       // self-invocation
    }
    @Transactional
    public void save(Order o) { ... }       // KHÔNG chạy trong transaction nào!
}
```

Tương tự: `@Transactional(propagation = REQUIRES_NEW)`, `@Cacheable`, `@Async`, `@Retryable`, `@PreAuthorize` đều **không có tác dụng** khi tự gọi trong cùng class vì cùng dùng cơ chế proxy. Lỗi này **không ném exception**, chỉ lặng lẽ không có transaction, nên rất khó thấy.

**3. Các cách khắc phục**

1. **Tách ra bean khác** (cách tốt nhất): chuyển method cần transaction sang một `@Service` riêng và inject vào; lời gọi giữa hai bean đi qua proxy.
2. **Đặt `@Transactional` ở method public được gọi từ bên ngoài** (thường là điểm vào của use case), để mọi thứ bên trong đã nằm chung transaction.
3. **`TransactionTemplate`**: bao đoạn code cần transaction bằng lập trình, không phụ thuộc proxy:

```java
transactionTemplate.executeWithoutResult(status -> save(o));
```

4. **Inject chính mình** (`@Lazy @Autowired OrderService self;` rồi `self.save(o)`): chạy được nhưng là mẹo, làm class khó hiểu hơn.
5. **AspectJ weaving** (`@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)`): dệt mã vào bytecode nên tự gọi cũng được tính; đổi lại cần cấu hình build/agent phức tạp hơn.

**4. Các lý do khác khiến `@Transactional` không hiệu lực**

- Method **`private`**, **`final`** hoặc **`static`** (proxy không chặn được).
- Class **không phải Spring bean** (tự `new`).
- Exception bị **bắt và nuốt** trong method, hoặc là **checked exception** (mặc định chỉ rollback với `RuntimeException`/`Error`; dùng `rollbackFor`).
- Gọi trong **thread khác** (transaction gắn với thread).
- Dùng sai `propagation` hoặc không có `TransactionManager` đúng.

Xem thêm: [@Transactional bên trong và các bẫy](#spring-3) · [Propagation và isolation](#spring-4) · [Ranh giới transaction, TransactionTemplate](#sp-tx-boundaries).

### English

**Short answer:** `@Transactional` works through a **proxy**: Spring wraps your bean in another object, and **the proxy is what begins/commits/rolls back the transaction**. When **outside** code calls a method it goes through the proxy, so a transaction exists. But when a method **calls another method of the same class** (`this.other()`), the call **goes straight to the real object and bypasses the proxy**, so the annotation on the called method **has no effect**.

**1. Simulated with a plain JDK Proxy (run on JDK 21)**

```java
interface Svc { void outer(); void inner(); }
class Impl implements Svc {
    public void outer() { System.out.println("  outer"); this.inner(); }   // self-invocation
    public void inner() { System.out.println("  inner"); }
}
Svc target = new Impl();
Svc proxy = (Svc) Proxy.newProxyInstance(Svc.class.getClassLoader(), new Class<?>[]{Svc.class},
    (p, m, args) -> {
        System.out.println("  [proxy] BEGIN tx before " + m.getName());
        Object r = m.invoke(target, args);
        System.out.println("  [proxy] COMMIT after " + m.getName());
        return r;
    });
```

```
proxy.outer():              proxy.inner():
  [proxy] BEGIN tx before outer     [proxy] BEGIN tx before inner
  outer                             inner
  inner      <- NO BEGIN here       [proxy] COMMIT after inner
  [proxy] COMMIT after outer
```

Calling `proxy.outer()` wraps a transaction only around **`outer`**; the inner `this.inner()` does not pass through the proxy, so **nothing** is applied for `inner`. Spring behaves exactly like this (with a CGLIB subclass proxy the idea is the same).

**2. Consequence in Spring**

```java
@Service
class OrderService {
    public void placeOrder(Order o) {       // no @Transactional
        this.save(o);                       // self-invocation
    }
    @Transactional
    public void save(Order o) { ... }       // runs in NO transaction!
}
```

Likewise `@Transactional(propagation = REQUIRES_NEW)`, `@Cacheable`, `@Async`, `@Retryable` and `@PreAuthorize` are **ineffective** on a self-call because they all use the same proxy mechanism. This **throws no exception**; there is just silently no transaction, which makes it hard to notice.

**3. Fixes**

1. **Move it to another bean** (best): put the transactional method in a separate `@Service` and inject it; calls between two beans go through the proxy.
2. **Put `@Transactional` on the public method called from outside** (usually the use-case entry point) so everything inside already shares one transaction.
3. **`TransactionTemplate`**: wrap the code programmatically, independent of proxies:

```java
transactionTemplate.executeWithoutResult(status -> save(o));
```

4. **Inject yourself** (`@Lazy @Autowired OrderService self;` then `self.save(o)`): works but is a trick that makes the class harder to understand.
5. **AspectJ weaving** (`@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)`): weaves into bytecode so self-calls count; the price is more complex build/agent setup.

**4. Other reasons `@Transactional` does nothing**

- The method is **`private`**, **`final`** or **`static`** (the proxy cannot intercept it).
- The class is **not a Spring bean** (created with `new`).
- The exception is **caught and swallowed** inside the method, or it is a **checked exception** (by default only `RuntimeException`/`Error` roll back; use `rollbackFor`).
- The call happens on **another thread** (transactions are thread-bound).
- Wrong `propagation` or no suitable `TransactionManager`.

See also: [@Transactional internals and traps](#spring-3) · [Propagation and isolation](#spring-4) · [Transaction boundaries, TransactionTemplate](#sp-tx-boundaries).

@@@ kafka-consumer-crash-idempotent | Consumer Kafka chết giữa chừng khi đang xử lý một batch thì điều gì xảy ra? Thiết kế idempotent consumer thế nào? / What happens when a Kafka consumer crashes mid-batch, and how do you design an idempotent consumer? | messaging | kafka,consumer,offset,idempotency,at-least-once,java-guide | qa | Kafka và messaging
### Tiếng Việt

**Trả lời ngắn:** Kafka lưu **offset đã commit** cho mỗi consumer group. Nếu consumer **chết trước khi commit offset** của batch, group sẽ **rebalance** và consumer khác (hoặc chính nó sau khi khởi động lại) **đọc lại từ offset đã commit gần nhất**. Hệ quả: các message đã xử lý một phần được **xử lý lại**, đây là ngữ nghĩa **at-least-once** (ít nhất một lần). Kafka không tránh được trùng lặp một cách "thần kỳ", nên **consumer phải idempotent** (xử lý lại cùng một message không gây hậu quả sai).

**1. Dòng thời gian khi crash**

```
poll() trả về batch offset 100..109
xử lý 100..104 (đã ghi DB, gửi email)   <- đã có tác dụng phụ
CRASH (chưa commit offset 110)
rebalance -> consumer khác bắt đầu từ offset committed = 100
xử lý lại 100..104   <- TRÙNG nếu không idempotent
```

Nếu **commit trước khi xử lý** (hoặc `enable.auto.commit=true` với commit tự động theo chu kỳ), crash giữa chừng lại dẫn đến **mất message** (at-most-once): offset đã commit nhưng việc chưa xong. Vì vậy mặc định an toàn là: **xử lý xong rồi mới commit** và chấp nhận trùng.

**2. Các tham số liên quan**

- `enable.auto.commit=false`, commit thủ công (`commitSync` hoặc `AckMode.MANUAL`/`BATCH` của Spring Kafka) **sau khi** xử lý và ghi DB xong.
- `max.poll.records`: batch nhỏ thì phần bị lặp lại khi crash cũng nhỏ.
- `max.poll.interval.ms`: nếu xử lý một batch lâu hơn mức này, consumer bị coi là chết và **bị rebalance dù chưa crash**, gây trùng lặp. `session.timeout.ms`/`heartbeat.interval.ms` quyết định phát hiện crash nhanh hay chậm.
- Cooperative rebalancing (`CooperativeStickyAssignor`) giảm gián đoạn cho các partition không đổi chủ. Xem [Rebalance và consumer lag](#kafka-14).

**3. Thiết kế idempotent consumer**

Ý tưởng: mỗi message có một **khóa nhận dạng ổn định** (`eventId` do producer tạo, hoặc tổ hợp `topic-partition-offset`), và consumer **ghi lại những id đã xử lý** trong **cùng transaction DB** với thay đổi nghiệp vụ.

```java
@Transactional
void handle(PaymentEvent e) {
    // unique constraint trên processed_event(event_id) -> chỉ một lần thành công
    if (!processedRepo.tryInsert(e.eventId())) {   // INSERT ... ON CONFLICT DO NOTHING
        return;                                    // đã xử lý rồi, bỏ qua
    }
    ledger.apply(e);                               // thay đổi nghiệp vụ trong cùng transaction
}
```

Các kỹ thuật bổ sung:

- **Upsert/trạng thái đích**: `UPDATE ... SET status='PAID' WHERE id=? AND status='PENDING'` (đặt về cùng trạng thái hai lần vẫn đúng).
- **Optimistic version**: chỉ áp dụng event có `version` lớn hơn version hiện có.
- **Tác dụng phụ bên ngoài** (gửi email, gọi API trả tiền): dùng **idempotency key** của nhà cung cấp, hoặc ghi vào bảng outbox rồi gửi riêng. Xem [Idempotent operation](#microservices-5) · [Outbox](#microservices-4).
- Dọn bảng `processed_event` theo TTL phù hợp với thời gian lưu giữ message của topic.

**4. Exactly-once thì sao?**

Kafka có **producer idempotent** (`enable.idempotence=true`) và **transaction** (đọc-xử lý-ghi trong Kafka, consumer `isolation.level=read_committed`) cho luồng **Kafka → Kafka**. Nhưng khi tác dụng phụ nằm ngoài Kafka (DB, email, API) bạn **vẫn cần idempotent consumer**. Trong thực tế: **at-least-once + idempotent = hiệu quả như exactly-once**.

**5. Lỗi xử lý không phải crash**

Message "độc" (poison) làm listener ném exception mãi sẽ chặn partition. Dùng `DefaultErrorHandler` với retry có giới hạn rồi chuyển sang **dead letter topic** (xem [DLQ](#kafka-13)), và giữ thứ tự khi retry theo [Kafka đảm bảo thứ tự](#kafka-ordering-retry).

### English

**Short answer:** Kafka stores a **committed offset** per consumer group. If the consumer **dies before committing** the batch's offset, the group **rebalances** and another consumer (or the same one after a restart) **re-reads from the last committed offset**. Result: messages that were partly processed are **processed again**, which is **at-least-once** semantics. Kafka cannot magically avoid duplicates, so **the consumer must be idempotent** (processing the same message again must not cause wrong results).

**1. Timeline of a crash**

```
poll() returns a batch of offsets 100..109
process 100..104 (DB written, email sent)   <- side effects already happened
CRASH (offset 110 not committed)
rebalance -> another consumer starts from committed offset = 100
process 100..104 again   <- DUPLICATES unless idempotent
```

If you **commit before processing** (or use `enable.auto.commit=true` with periodic auto-commit), a crash mid-way can instead **lose messages** (at-most-once): the offset is committed but the work is unfinished. So the safe default is: **process first, commit after**, and accept duplicates.

**2. Relevant settings**

- `enable.auto.commit=false`, commit manually (`commitSync` or Spring Kafka's `AckMode.MANUAL`/`BATCH`) **after** processing and writing to the DB.
- `max.poll.records`: a smaller batch means less to repeat after a crash.
- `max.poll.interval.ms`: if processing one batch takes longer, the consumer is considered dead and **gets rebalanced even without crashing**, causing duplicates. `session.timeout.ms`/`heartbeat.interval.ms` control how fast a crash is detected.
- Cooperative rebalancing (`CooperativeStickyAssignor`) reduces disruption for partitions that do not change owner. See [Rebalance and consumer lag](#kafka-14).

**3. Designing an idempotent consumer**

Idea: every message carries a **stable identifier** (an `eventId` created by the producer, or `topic-partition-offset`), and the consumer **records processed ids** in the **same DB transaction** as the business change.

```java
@Transactional
void handle(PaymentEvent e) {
    // unique constraint on processed_event(event_id) -> only one attempt succeeds
    if (!processedRepo.tryInsert(e.eventId())) {   // INSERT ... ON CONFLICT DO NOTHING
        return;                                    // already processed, skip
    }
    ledger.apply(e);                               // business change in the same transaction
}
```

Additional techniques:

- **Upsert/target state**: `UPDATE ... SET status='PAID' WHERE id=? AND status='PENDING'` (setting the same state twice is still correct).
- **Optimistic version**: apply an event only if its `version` is newer than the current one.
- **External side effects** (sending email, calling a payment API): use the provider's **idempotency key**, or write to an outbox table and send separately. See [Idempotent operations](#microservices-5) · [Outbox](#microservices-4).
- Purge `processed_event` by a TTL matching the topic's retention.

**4. What about exactly-once?**

Kafka has **idempotent producers** (`enable.idempotence=true`) and **transactions** (read-process-write inside Kafka, consumers with `isolation.level=read_committed`) for **Kafka → Kafka** flows. When side effects live outside Kafka (DB, email, API) you **still need an idempotent consumer**. In practice: **at-least-once + idempotent = effectively exactly-once**.

**5. Processing failures that are not crashes**

A "poison" message that keeps throwing in the listener blocks the partition. Use `DefaultErrorHandler` with bounded retries and then a **dead letter topic** (see [DLQ](#kafka-13)), and keep ordering during retries as in [How Kafka guarantees ordering](#kafka-ordering-retry).
