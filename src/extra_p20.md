@@@ jc-hashmap-1m-degrading | HashMap có 1 triệu phần tử, hiệu năng giảm dần: nguyên nhân và cách xử lý. / HashMap with 1 million entries is degrading: causes and fixes. | java | hashmap,performance,hashcode,resize,production,p20 | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** HashMap chậm dần khi lớn thường do một trong bốn nguyên nhân: **`hashCode()` phân bố tệ** (nhiều key dồn vào một bucket), **resize lặp lại** (bảng tăng gấp đôi và băm lại nhiều lần), **áp lực bộ nhớ/GC** (mỗi entry tốn object `Node` + key + value), hoặc **bị dùng sai** (nhiều thread không đồng bộ, key mutable). Việc đầu tiên là **đo**, không đoán.

**1. Đo trước**

- Profiler hoặc `jcmd <pid> Thread.print` nhiều lần: thread có kẹt trong `HashMap.get/put`, `TreeNode.find`, hay `resize`? Heap histogram (`jcmd <pid> GC.class_histogram`): bao nhiêu `HashMap$Node`, `TreeNode`?
- Log GC: pause tăng theo kích thước map không? Xem [JVM memory](#jvm-10) · [GC](#jvm-11).

**2. Nguyên nhân và cách sửa**

- **`hashCode` tệ.** Mọi key cùng mã băm thì cùng một bucket. Từ Java 8, bucket dài (≥ 8 phần tử, và bảng ≥ 64 bucket) chuyển thành **cây đỏ-đen** nên tìm kiếm là O(log n) chứ không O(n), **nhưng chỉ khi key so sánh được (`Comparable`)**. Mình đã chạy thử với 20.000 key cùng `hashCode = 42` (một lần chạy, máy 2 CPU, JDK 21): key tốt (hash đều) mất khoảng **8 ms** cho put + get; key hash xấu **có** `Comparable` mất khoảng **49 ms**; key hash xấu **không** `Comparable` mất khoảng **4.100 ms**. Con số chỉ có ý nghĩa tương đối, nhưng chênh lệch cỡ ba bậc độ lớn. Sửa: viết `hashCode` đúng (`Objects.hash(...)` hoặc record), cùng với `equals` nhất quán. Xem [Va chạm và load factor](#jc-hashmap-collision).
- **Resize lặp lại.** Mặc định dung lượng 16, load factor 0,75; vượt ngưỡng thì bảng **nhân đôi và băm lại mọi entry**. Với 1 triệu phần tử có khoảng 17 lần resize, mỗi lần là một đợt đột biến CPU và cấp phát. Sửa: **cấp trước dung lượng** `new HashMap<>((int) (expected / 0.75f) + 1)` (hoặc `HashMap.newHashMap(expected)` từ Java 19).
- **Bộ nhớ và GC.** Mỗi entry tốn object `Node` (khoảng 32 byte) cộng key và value; với `Integer`/`Long` còn bị boxing. 1 triệu entry là hàng chục MB, và map sống lâu bị đẩy vào old gen làm GC chậm đi. Cân nhắc cấu trúc gọn hơn: primitive map (fastutil, Eclipse Collections), mảng/`BitSet` khi key là số nguyên nhỏ, hoặc đưa ra ngoài heap (Redis, Caffeine với giới hạn kích thước).
- **Dùng sai.** `HashMap` không an toàn đa luồng: nhiều thread `put` cùng lúc có thể mất dữ liệu hoặc hỏng cấu trúc; dùng [ConcurrentHashMap](#jc-chm-internals). **Key mutable** làm entry "biến mất" ([Mutable key](#jc-mutable-hashmap-key)). Map **chỉ tăng, không bao giờ xóa** (dùng như cache không giới hạn) là rò rỉ bộ nhớ: đặt giới hạn và TTL (Caffeine).
- **Duyệt toàn bộ map trong đường nóng.** `keySet()` hay `entrySet()` là O(dung lượng), kể cả khi ít phần tử.

**3. Câu trả lời tốt**

"Mình đo trước bằng thread dump và heap histogram. Nếu thấy dồn bucket thì sửa `hashCode`; nếu có nhiều resize thì cấp trước dung lượng; nếu áp lực GC thì thu nhỏ dữ liệu hoặc đổi cấu trúc; và loại trừ lỗi dùng sai như đa luồng hay map phình mãi." Xem [HashMap hoạt động bên trong](#java-core-1).

*Ghi chú: thời gian đo trong một lần chạy trên máy nhỏ, chỉ để so sánh tương đối.*

### English

**Short answer:** A HashMap slowing as it grows usually has one of four causes: a **poor `hashCode()` distribution** (many keys in one bucket), **repeated resizing** (the table doubles and rehashes many times), **memory/GC pressure** (each entry costs a `Node` object plus key and value), or **misuse** (unsynchronised multi-threading, mutable keys). The first step is to **measure**, not guess.

**1. Measure first**

- A profiler or repeated `jcmd <pid> Thread.print`: are threads stuck in `HashMap.get/put`, `TreeNode.find` or `resize`? A heap histogram (`jcmd <pid> GC.class_histogram`): how many `HashMap$Node` and `TreeNode` instances?
- GC logs: do pauses grow with map size? See [JVM memory](#jvm-10) · [GC](#jvm-11).

**2. Causes and fixes**

- **Poor `hashCode`.** Keys sharing a hash land in one bucket. Since Java 8 a long bucket (≥ 8 entries and a table ≥ 64 buckets) becomes a **red-black tree**, so lookup is O(log n) rather than O(n), **but only if keys are `Comparable`**. I ran 20,000 keys with the same `hashCode = 42` (one run, 2-CPU machine, JDK 21): keys with a good hash took about **8 ms** for put + get; bad hash **with** `Comparable` about **49 ms**; bad hash **without** `Comparable` about **4,100 ms**. The numbers only matter relatively, but the gap is three orders of magnitude. Fix: write a correct `hashCode` (`Objects.hash(...)` or a record) consistent with `equals`. See [Collisions and load factor](#jc-hashmap-collision).
- **Repeated resizing.** Default capacity 16, load factor 0.75; past the threshold the table **doubles and rehashes every entry**. For 1 million entries that is about 17 resizes, each a CPU and allocation spike. Fix: **presize** `new HashMap<>((int) (expected / 0.75f) + 1)` (or `HashMap.newHashMap(expected)` since Java 19).
- **Memory and GC.** Each entry costs a `Node` object (about 32 bytes) plus key and value, with boxing for `Integer`/`Long`. 1 million entries is tens of MB, and a long-lived map is promoted to the old generation, slowing GC. Consider tighter structures: primitive maps (fastutil, Eclipse Collections), arrays/`BitSet` for small integer keys, or moving off-heap (Redis, Caffeine with a size bound).
- **Misuse.** `HashMap` is not thread-safe: concurrent `put`s can lose data or corrupt the structure; use [ConcurrentHashMap](#jc-chm-internals). **Mutable keys** make entries "disappear" ([Mutable key](#jc-mutable-hashmap-key)). A map that **only grows and never evicts** (used as an unbounded cache) is a memory leak: set a size bound and TTL (Caffeine).
- **Iterating the whole map on a hot path.** `keySet()`/`entrySet()` is O(capacity), even when few entries exist.

**3. A good answer**

"I measure first with thread dumps and a heap histogram. If I see bucket clustering I fix `hashCode`; if there are many resizes I presize; if GC is under pressure I shrink the data or change the structure; and I rule out misuse such as multi-threading or an ever-growing map." See [How HashMap works internally](#java-core-1).

*Note: timings come from a single run on a small machine and are for relative comparison only.*

@@@ jc-synchronized-contention | Dùng synchronized khắp nơi nên ứng dụng chậm: sai ở đâu và sửa thế nào? / synchronized everywhere makes the application slow: what is wrong and how to fix it? | java | synchronized,contention,locks,performance,longadder,p20 | qa | Concurrency
### Tiếng Việt

**Trả lời ngắn:** `synchronized` không chậm vì "khóa", mà chậm vì **tranh chấp (contention)**: khi nhiều thread cùng cần một khóa, chúng **xếp hàng và chạy tuần tự**, nên thêm thread không thêm throughput, thậm chí còn chậm hơn do chuyển ngữ cảnh. Sai lầm thường gặp là **khóa quá rộng** (cả method dài, cả I/O bên trong khóa), **một khóa chung cho mọi thứ**, và đồng bộ cả dữ liệu **không hề dùng chung**. Cách sửa: giảm **phạm vi** và **thời gian giữ khóa**, **chia nhỏ khóa**, hoặc **bỏ khóa** bằng cấu trúc không cần khóa.

**1. Dấu hiệu và cách đo**

- Thread dump (`jcmd <pid> Thread.print` vài lần cách nhau vài giây): nhiều thread ở trạng thái **BLOCKED** chờ cùng một monitor là bằng chứng. CPU thấp nhưng throughput thấp cũng là dấu hiệu (thread đang chờ, không chạy).
- Profiler (JFR, async-profiler) có chế độ **lock contention**.

**2. Thử nghiệm đã chạy (JDK 21, máy 2 CPU, một lần chạy)**

8 thread, mỗi thread tăng một bộ đếm chung 2 triệu lần:

- `synchronized (LOCK) { count++; }`: khoảng **1.190 ms**.
- `LongAdder.increment()`: khoảng **142 ms**, cùng kết quả đúng 16.000.000.

Chênh lệch cỡ 8 lần chỉ với 2 CPU; càng nhiều lõi và tranh chấp càng nặng thì khoảng cách càng lớn. Con số chỉ mang tính tương đối.

**3. Cách sửa (theo thứ tự nên thử)**

1. **Thu hẹp vùng khóa:** chỉ bao đúng đoạn đọc-sửa-ghi dữ liệu dùng chung. **Không gọi I/O, gọi mạng, truy vấn DB hay code lạ bên trong khóa.** Tính toán nặng làm **ngoài** khóa rồi mới khóa để ghi kết quả.
2. **Chia nhỏ khóa (lock splitting/striping):** mỗi dữ liệu độc lập một khóa riêng. `ConcurrentHashMap` khóa theo bucket chứ không khóa cả map ([Bên trong ConcurrentHashMap](#jc-chm-internals)).
3. **Bỏ khóa khi được:** `AtomicInteger/AtomicLong`, **`LongAdder`** cho bộ đếm tranh chấp cao, `ConcurrentHashMap`, `CopyOnWriteArrayList` (đọc nhiều, ghi hiếm), `ConcurrentLinkedQueue`. Xem [volatile, synchronized, Atomic](#concurrency-14).
4. **Dùng khóa phù hợp:** `ReadWriteLock`/`StampedLock` khi đọc áp đảo ghi; `ReentrantLock` khi cần `tryLock` với timeout ([synchronized và ReentrantLock](#jc-sync-vs-lock)).
5. **Tránh dùng chung ngay từ thiết kế:** dữ liệu **bất biến** ([Class immutable](#jc-immutable-class-design)), dữ liệu theo từng thread/từng request, hoặc **phân vùng** để mỗi thread sở hữu một phần (như actor, partition của Kafka).
6. **Cẩn thận bẫy khác:** `synchronized` trên `this` hoặc trên đối tượng công khai cho code ngoài khóa theo; khóa lồng nhau không theo thứ tự cố định gây **deadlock** ([Deadlock](#concurrency-17)); với virtual thread cần chú ý việc bị "ghim" (pinning) khi giữ monitor lúc chặn I/O ở một số phiên bản JDK, nên kiểm tra theo bản Java bạn dùng.

**4. Câu trả lời tốt**

"Mình xác nhận bằng thread dump xem có nhiều thread BLOCKED trên cùng monitor không. Sau đó thu hẹp phạm vi khóa và đưa I/O ra ngoài, chia nhỏ khóa, và thay bằng cấu trúc không khóa như `LongAdder` hoặc `ConcurrentHashMap` nơi có thể. Đo lại sau mỗi thay đổi."

### English

**Short answer:** `synchronized` is not slow because it "locks"; it is slow because of **contention**: when many threads need one lock they **queue and run one at a time**, so adding threads adds no throughput and can even hurt through context switching. The usual mistakes are **locking too much** (a whole long method, I/O inside the lock), **one global lock for everything**, and synchronising data that is **not actually shared**. Fixes: reduce the **scope** and **hold time** of locks, **split locks**, or **remove locks** with lock-free structures.

**1. Symptoms and measurement**

- Thread dumps (`jcmd <pid> Thread.print` a few times, seconds apart): many threads **BLOCKED** on the same monitor is the evidence. Low CPU yet low throughput is another sign (threads waiting, not running).
- Profilers (JFR, async-profiler) have a **lock contention** mode.

**2. Experiment (run on JDK 21, 2-CPU machine, one run)**

8 threads, each incrementing a shared counter 2 million times:

- `synchronized (LOCK) { count++; }`: about **1,190 ms**.
- `LongAdder.increment()`: about **142 ms**, same correct total of 16,000,000.

About an 8x difference with just 2 CPUs; with more cores and heavier contention the gap grows. The numbers are relative only.

**3. Fixes (in the order to try)**

1. **Shrink the critical section:** wrap only the shared read-modify-write. **No I/O, network calls, DB queries or foreign code inside a lock.** Do heavy computation **outside** the lock and lock only to publish the result.
2. **Split locks (lock striping):** one lock per independent piece of data. `ConcurrentHashMap` locks per bucket, not the whole map ([ConcurrentHashMap internals](#jc-chm-internals)).
3. **Remove locks where possible:** `AtomicInteger/AtomicLong`, **`LongAdder`** for highly contended counters, `ConcurrentHashMap`, `CopyOnWriteArrayList` (read-mostly), `ConcurrentLinkedQueue`. See [volatile, synchronized, Atomic](#concurrency-14).
4. **Use the right lock:** `ReadWriteLock`/`StampedLock` when reads dominate writes; `ReentrantLock` when you need `tryLock` with a timeout ([synchronized vs ReentrantLock](#jc-sync-vs-lock)).
5. **Avoid sharing by design:** **immutable** data ([Immutable classes](#jc-immutable-class-design)), per-thread/per-request data, or **partitioning** so each thread owns a slice (like actors, Kafka partitions).
6. **Other traps:** `synchronized` on `this` or a public object lets outside code take the lock too; nested locks in inconsistent order cause **deadlock** ([Deadlock](#concurrency-17)); with virtual threads watch for "pinning" when holding a monitor during blocking I/O in some JDK versions, so check against the Java version you use.

**4. A good answer**

"I confirm with a thread dump whether many threads are BLOCKED on one monitor. Then I narrow lock scope and move I/O out, split locks, and replace them with lock-free structures like `LongAdder` or `ConcurrentHashMap` where possible. I re-measure after each change."

@@@ jc-threadlocal-leak | ThreadLocal gây rò rỉ bộ nhớ như thế nào? Cách phòng tránh. / How does ThreadLocal cause a memory leak? How to prevent it. | java | threadlocal,memory-leak,thread-pool,classloader,p20 | qa | Concurrency
### Tiếng Việt

**Trả lời ngắn:** Giá trị `ThreadLocal` được lưu **trong chính đối tượng `Thread`** (map `ThreadLocalMap`). Với **thread pool**, thread **sống rất lâu** và được **tái sử dụng**, nên giá trị bạn `set` vẫn nằm đó sau khi task xong: nó **không bị thu gom** và còn có thể **lộ sang request kế tiếp**. Cách phòng: **luôn `remove()` trong `finally`**.

**1. Cơ chế**

- Mỗi `Thread` có một `ThreadLocalMap`. **Khóa** là tham chiếu **yếu (weak)** tới đối tượng `ThreadLocal`, nhưng **giá trị** là tham chiếu **mạnh**.
- Nếu `ThreadLocal` không còn được tham chiếu ở đâu khác, khóa có thể bị GC thu thành `null`, nhưng **giá trị vẫn bị giữ** bởi `Thread` cho tới khi map dọn entry "cũ" (việc này chỉ xảy ra khi bạn gọi lại `get/set/remove` trên thread đó, nên không đảm bảo).
- Thread dùng chung trong pool (Tomcat, `ExecutorService`) tồn tại suốt vòng đời ứng dụng, nên entry cũng tồn tại suốt.

**2. Thử nghiệm đã chạy (JDK 21)**

Pool một thread: task 1 `set(new byte[1024])`. Task 2 (cùng thread) đọc `get()` và vẫn thấy **giá trị của task 1** (`true`). Sau khi một task gọi `remove()`, task sau `get()` được `null` (`false`). Tức là nếu quên `remove()`, dữ liệu **tồn tại và rò sang request khác**.

**3. Hai hậu quả**

- **Rò rỉ bộ nhớ:** nếu giá trị lớn (buffer, `SimpleDateFormat`, kết nối, object cache theo request) nhân với số thread, heap phình ra. Trường hợp nặng hơn: giá trị giữ tham chiếu tới **class do classloader tải** (ứng dụng redeploy trên Tomcat) thì **cả classloader không giải phóng được** (rò rỉ Metaspace sau mỗi lần deploy lại).
- **Rò rỉ dữ liệu (lỗi bảo mật/nghiệp vụ):** thông tin người dùng, tenant hoặc `SecurityContext` của request trước còn lại cho request sau trên cùng thread. Đây thường nguy hiểm hơn rò bộ nhớ.

**4. Cách dùng đúng**

```java
private static final ThreadLocal<Context> CTX = new ThreadLocal<>();

void handle(Request r) {
    CTX.set(buildContext(r));
    try {
        process(r);
    } finally {
        CTX.remove();            // BẮT BUỘC, kể cả khi có exception
    }
}
```

- Khai báo `static final`, gói set/remove trong cùng một khối (hoặc filter/interceptor), không rải rác.
- Giá trị nên **nhỏ và không giữ tham chiếu tới class của ứng dụng**.
- Spring dùng ThreadLocal cho transaction, `SecurityContextHolder`, `RequestContextHolder` và dọn trong filter/interceptor; **tự dùng thì tự dọn**. Truyền ngữ cảnh sang thread khác (`@Async`, executor) **không tự động** có ([@Async](#sp-async-exceptions)).
- Thay thế: **truyền tham số tường minh**, hoặc với Java 21+ cân nhắc **Scoped Values** (preview ở JDK 21, giới hạn trong một phạm vi, không có vấn đề quên dọn); với virtual thread, ThreadLocal vẫn dùng được nhưng mỗi virtual thread có bản riêng nên dữ liệu nặng nhân lên nhiều. Xem [Virtual threads](#jn-virtual-threads).

**5. Cách phát hiện**

Heap dump (`jcmd <pid> GC.heap_dump`) rồi phân tích bằng Eclipse MAT: tìm `ThreadLocalMap$Entry` giữ nhiều bộ nhớ. Xem [Tìm memory leak](#jvm-12) · [OOM trên production](#jvm-oom-production) · [Thread safety](#jc-thread-safety).

### English

**Short answer:** `ThreadLocal` values are stored **inside the `Thread` object itself** (a `ThreadLocalMap`). With **thread pools**, threads **live a long time** and are **reused**, so a value you `set` stays after the task ends: it is **not garbage collected** and can **leak into the next request**. Prevention: **always `remove()` in a `finally` block**.

**1. Mechanism**

- Each `Thread` has a `ThreadLocalMap`. The **key** is a **weak** reference to the `ThreadLocal` object, but the **value** is a **strong** reference.
- If nothing else references the `ThreadLocal`, the key may be collected to `null`, but the **value stays reachable** through the `Thread` until the map cleans "stale" entries (which only happens when you call `get/set/remove` on that thread again, so it is not guaranteed).
- Pooled threads (Tomcat, `ExecutorService`) live for the whole application lifetime, so the entries do too.

**2. Experiment (run on JDK 21)**

A one-thread pool: task 1 does `set(new byte[1024])`. Task 2 (same thread) calls `get()` and still sees **task 1's value** (`true`). After a task calls `remove()`, the next `get()` returns `null` (`false`). So if you forget `remove()`, data **persists and leaks into other requests**.

**3. Two consequences**

- **Memory leak:** if values are large (buffers, `SimpleDateFormat`, connections, per-request caches) times the thread count, the heap grows. Worse: if a value references a **class loaded by a classloader** (app redeploys on Tomcat), **the whole classloader cannot be freed** (a Metaspace leak after each redeploy).
- **Data leak (security/business bug):** the previous request's user, tenant or `SecurityContext` remains for the next request on the same thread. This is often worse than a memory leak.

**4. Correct usage**

```java
private static final ThreadLocal<Context> CTX = new ThreadLocal<>();

void handle(Request r) {
    CTX.set(buildContext(r));
    try {
        process(r);
    } finally {
        CTX.remove();            // MANDATORY, even on exceptions
    }
}
```

- Declare it `static final`; keep set/remove together in one block (or a filter/interceptor), not scattered.
- Keep values **small and free of references to application classes**.
- Spring uses ThreadLocal for transactions, `SecurityContextHolder`, `RequestContextHolder` and cleans up in filters/interceptors; **if you use it, you clean it**. Context is **not propagated automatically** to other threads (`@Async`, executors) ([@Async](#sp-async-exceptions)).
- Alternatives: **pass parameters explicitly**, or on Java 21+ consider **Scoped Values** (preview in JDK 21; bounded to a scope, no forgetting to clean up); with virtual threads ThreadLocal still works but each virtual thread has its own copy so heavy data multiplies. See [Virtual threads](#jn-virtual-threads).

**5. How to detect it**

A heap dump (`jcmd <pid> GC.heap_dump`) analysed with Eclipse MAT: look for `ThreadLocalMap$Entry` retaining lots of memory. See [Finding a memory leak](#jvm-12) · [OOM in production](#jvm-oom-production) · [Thread safety](#jc-thread-safety).

@@@ jc-wait-vs-sleep | wait() và sleep() khác nhau thế nào? Mỗi cái có thể gây deadlock ở đâu? / wait() vs sleep(): what is the difference and where can each cause a deadlock? | java | wait,sleep,notify,monitor,deadlock,p20 | qa | Concurrency
### Tiếng Việt

**Trả lời ngắn:** **`Thread.sleep(ms)`** tạm dừng thread hiện tại trong một khoảng thời gian và **KHÔNG nhả khóa** đang giữ. **`Object.wait()`** làm thread **chờ một điều kiện**, **nhả monitor** của đối tượng đó, và chỉ chạy tiếp khi có `notify/notifyAll` (hoặc hết timeout, hoặc bị interrupt). `wait()` **phải gọi trong `synchronized`** trên chính đối tượng đó.

| | `sleep` | `wait` |
|---|---|---|
| Lớp | `Thread` (static) | `Object` (instance) |
| Nhả khóa | **Không** | **Có** (monitor của đối tượng) |
| Cần trong `synchronized` | Không | **Có**, nếu không ném `IllegalMonitorStateException` |
| Thức dậy khi | Hết thời gian (hoặc interrupt) | `notify/notifyAll`, timeout, interrupt, hoặc **thức giả (spurious wakeup)** |
| Mục đích | Tạm dừng, chờ thời gian | **Phối hợp giữa các thread** theo điều kiện |

**1. Thử nghiệm đã chạy (JDK 21)**

- Gọi `m.wait()` ngoài `synchronized` ném **`IllegalMonitorStateException`**.
- Thread A giữ `synchronized (m)` rồi `sleep(300)`: thread B cố vào `synchronized (m)` **phải đợi ≥ 200 ms** (A vẫn giữ khóa trong lúc ngủ).
- Thread A giữ `synchronized (m)` rồi `m.wait(300)`: thread B vào được `synchronized (m)` **gần như ngay (< 50 ms)** vì `wait` đã nhả khóa.

**2. Deadlock và treo ở đâu**

- **`sleep` trong `synchronized`:** giữ khóa trong khi ngủ làm mọi thread khác cần khóa đó bị chặn; nếu thread ngủ lại đợi thứ mà thread bị chặn nắm giữ, hoặc nếu sleep dài, ứng dụng **treo hoặc chậm nghiêm trọng** (liên quan [synchronized chậm](#jc-synchronized-contention)). Cách sửa: không `sleep` khi đang giữ khóa; dùng `wait(timeout)` hoặc `Condition.await`.
- **`wait` sai cách:** (1) **mất tín hiệu (lost wakeup):** `notify` xảy ra **trước** khi thread kia `wait` thì nó chờ mãi; (2) dùng `if` thay vì **`while`** kiểm tra điều kiện, nên bị **thức giả** hoặc điều kiện đã đổi vẫn chạy tiếp; (3) `notify` thay cho `notifyAll` khi nhiều thread chờ các điều kiện khác nhau, đánh thức sai thread; (4) `wait` trong khi còn giữ **khóa khác** (khóa lồng nhau): `wait` chỉ nhả monitor của chính đối tượng, **các khóa khác vẫn giữ**, dễ gây deadlock.
- **Mẫu đúng:**

```java
synchronized (lock) {
    while (!condition) {          // luôn dùng while
        lock.wait();
    }
    // làm việc khi điều kiện đúng
}
// bên kia:
synchronized (lock) {
    condition = true;
    lock.notifyAll();
}
```

**3. Thực tế nên dùng gì**

Thay vì tự viết `wait/notify`, hãy dùng **`BlockingQueue`** ([Blocking queues](#jc-blocking-queues)), `CountDownLatch`, `Semaphore`, `CompletableFuture`, hoặc `ReentrantLock` + `Condition` ([synchronized và ReentrantLock](#jc-sync-vs-lock)). Chúng ít lỗi hơn. Về deadlock nói chung xem [Deadlock](#concurrency-17).

**4. Câu trả lời tốt**

"`sleep` chỉ dừng thread và giữ nguyên khóa; `wait` nhả monitor và chờ tín hiệu, phải nằm trong `synchronized` và đặt trong vòng `while`. `sleep` trong khóa làm người khác bị chặn; `wait` sai cách gây mất tín hiệu hoặc deadlock khi còn giữ khóa khác."

### English

**Short answer:** **`Thread.sleep(ms)`** pauses the current thread for a time and **does NOT release** any locks it holds. **`Object.wait()`** makes a thread **wait for a condition**, **releases the monitor** of that object, and resumes only on `notify/notifyAll` (or timeout, or interrupt). `wait()` **must be called inside `synchronized`** on that same object.

| | `sleep` | `wait` |
|---|---|---|
| Class | `Thread` (static) | `Object` (instance) |
| Releases lock | **No** | **Yes** (the object's monitor) |
| Needs `synchronized` | No | **Yes**, otherwise `IllegalMonitorStateException` |
| Wakes when | Time elapses (or interrupt) | `notify/notifyAll`, timeout, interrupt, or a **spurious wakeup** |
| Purpose | Pause, wait for time | **Coordinate threads** around a condition |

**1. Experiment (run on JDK 21)**

- Calling `m.wait()` outside `synchronized` throws **`IllegalMonitorStateException`**.
- Thread A holds `synchronized (m)` and `sleep(300)`: thread B trying `synchronized (m)` **waits ≥ 200 ms** (A still holds the lock while asleep).
- Thread A holds `synchronized (m)` and calls `m.wait(300)`: thread B enters `synchronized (m)` **almost immediately (< 50 ms)** because `wait` released the lock.

**2. Where deadlocks and hangs come from**

- **`sleep` inside `synchronized`:** holding the lock while asleep blocks every other thread needing it; if the sleeper waits for something a blocked thread holds, or the sleep is long, the app **hangs or slows badly** (see [slow synchronized](#jc-synchronized-contention)). Fix: never `sleep` while holding a lock; use `wait(timeout)` or `Condition.await`.
- **Misusing `wait`:** (1) **lost wakeup:** `notify` happens **before** the other thread calls `wait`, so it waits forever; (2) using `if` instead of a **`while`** condition loop, so a **spurious wakeup** or changed condition proceeds wrongly; (3) `notify` instead of `notifyAll` when several threads wait on different conditions, waking the wrong one; (4) calling `wait` while holding **another lock** (nested locks): `wait` releases only that object's monitor, **other locks stay held**, a classic deadlock.
- **The correct pattern:**

```java
synchronized (lock) {
    while (!condition) {          // always a while loop
        lock.wait();
    }
    // act when the condition holds
}
// other side:
synchronized (lock) {
    condition = true;
    lock.notifyAll();
}
```

**3. What to use in practice**

Instead of hand-writing `wait/notify`, use **`BlockingQueue`** ([Blocking queues](#jc-blocking-queues)), `CountDownLatch`, `Semaphore`, `CompletableFuture`, or `ReentrantLock` + `Condition` ([synchronized vs ReentrantLock](#jc-sync-vs-lock)). They are less error-prone. For deadlocks in general see [Deadlock](#concurrency-17).

**4. A good answer**

"`sleep` only pauses the thread and keeps its locks; `wait` releases the monitor and waits for a signal, must be inside `synchronized` and in a `while` loop. `sleep` inside a lock blocks others; misusing `wait` causes lost signals or deadlocks when another lock is still held."

@@@ jvm-gc-pauses-g1-zgc | GC chạy mỗi 30 giây và ứng dụng đứng 2 giây mỗi lần: chẩn đoán và sửa. Khi nào chọn G1 thay vì ZGC? / GC runs every 30 seconds and the app pauses 2 seconds each time: diagnose and fix. When to choose G1 over ZGC? | java | gc,g1,zgc,pause,tuning,p20 | qa | JVM
### Tiếng Việt

**Trả lời ngắn:** Pause 2 giây là quá dài cho G1 (mục tiêu mặc định 200 ms), nên thường có điều gì **bất thường**: heap quá nhỏ hoặc đầy, **Full GC**, **evacuation failure**, **humongous allocation** (object lớn), một **rò rỉ** làm old gen đầy dần, hoặc swap/CPU throttling. Làm theo thứ tự: **bật log GC, đọc nó, rồi mới chỉnh**, không đổi cờ JVM theo cảm giác. Phần này là nguyên lý; hành vi cụ thể phụ thuộc phiên bản JDK, hãy kiểm tra với bản bạn đang dùng.

**1. Thu thập dữ liệu**

```
-Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

Xem: loại pause (Young/Mixed/**Full**), nguyên nhân (`Allocation Failure`, `G1 Evacuation Pause`, `Humongous Allocation`, `Metadata GC Threshold`), thời gian từng pha (phần `Pause Young ... 2000ms`), heap **trước/sau** GC. Công cụ: GCeasy, JFR/JMC.

**2. Đọc kết quả và hướng sửa**

- **Sau mỗi GC heap vẫn còn rất đầy** (old gen không giảm): **rò rỉ hoặc heap quá nhỏ**. Chụp heap dump, xem [Tìm memory leak](#jvm-12) · [OOM](#jvm-oom-production). Tăng `-Xmx` chỉ **trì hoãn**, không chữa.
- **Full GC lặp lại:** thường do old gen đầy, hoặc phân mảnh/humongous. G1 Full GC là tuần tự nên pause rất dài. Sửa: tăng heap hợp lý, giảm tốc độ tạo object lâu sống, tránh cấp phát mảng/chuỗi rất lớn (≥ nửa kích thước region), có thể tăng `-XX:G1HeapRegionSize`.
- **Young pause dài:** quá nhiều object sống sót mỗi lần (cache lớn, kết quả tạm khổng lồ), hoặc tập gốc lớn, hoặc nhiều thread GC bị thiếu CPU. Giảm lượng sống sót (đừng giữ cả tập dữ liệu trong bộ nhớ), kiểm tra CPU container.
- **Mỗi 30 giây đều đặn:** gợi ý tốc độ cấp phát cao lấp đầy young gen đúng chu kỳ, hoặc một tác vụ định kỳ (job, flush cache) sinh rác lớn. Tìm tác vụ đó; giảm cấp phát (tái sử dụng buffer, tránh boxing, stream tạm lớn).
- **Môi trường:** container giới hạn CPU (cgroup) làm GC thread chậm; heap bị **swap** ra đĩa; `-Xms` khác `-Xmx` gây resize heap; JVM không nhận đúng giới hạn bộ nhớ container.
- Chỉ **sau cùng** mới tinh chỉnh G1 (`-XX:MaxGCPauseMillis`, `-XX:InitiatingHeapOccupancyPercent`) hoặc **đổi collector**.

**3. G1 hay ZGC?**

| | **G1** | **ZGC** |
|---|---|---|
| Mục tiêu | Cân bằng throughput và pause (mặc định từ JDK 9) | **Pause rất thấp** (thường dưới vài ms) bất kể kích thước heap |
| Phù hợp | Đa số dịch vụ, heap vừa, pause vài chục đến vài trăm ms chấp nhận được | Dịch vụ **nhạy độ trễ** (p99 thấp), heap lớn (hàng chục GB đến TB) |
| Đánh đổi | Pause tăng theo tập sống sót; Full GC khi sai cấu hình | Tốn **CPU và bộ nhớ** hơn (xử lý đồng thời), throughput thô thường thấp hơn một chút |
| Phiên bản | Mặc định | ZGC **thế hệ (generational)** có từ JDK 21 (`-XX:+UseZGC -XX:+ZGenerational`); các bản sau mặc định theo hướng này, hãy kiểm tra tài liệu bản bạn dùng |

**Chọn G1** khi: throughput quan trọng hơn độ trễ cực thấp, heap nhỏ/vừa, bạn muốn mặc định đã được kiểm chứng rộng và ít cần chỉnh, CPU/bộ nhớ hạn chế. **Chọn ZGC** khi: yêu cầu độ trễ (SLO p99) mà pause G1 vẫn vi phạm sau khi đã chẩn đoán, heap lớn, và có dư CPU/bộ nhớ. **Quan trọng:** đổi sang ZGC **không chữa rò rỉ** hay cấp phát quá mức; nó chỉ làm pause ngắn hơn. Luôn **đo lại bằng tải thật** trước khi đổi.

**4. Câu trả lời tốt**

"Mình bật log GC trước, xem đó là loại pause nào và heap sau GC còn bao nhiêu. Nếu old gen không giảm thì là rò rỉ, nếu là Full GC hay humongous thì sửa cấp phát và kích thước heap. Chỉ khi đã loại trừ các lỗi đó mà SLO độ trễ vẫn không đạt thì mình cân nhắc ZGC, và đo bằng tải thật." Xem [GC](#jvm-11) · [JVM memory](#jvm-10).

*Ghi chú: cờ JVM và hành vi mặc định đổi theo phiên bản JDK; phần này chưa chạy thử trong môi trường hiện tại.*

### English

**Short answer:** A 2-second pause is far too long for G1 (default target 200 ms), so something is usually **abnormal**: a heap that is too small or full, **Full GC**, **evacuation failure**, **humongous allocations** (large objects), a **leak** slowly filling the old generation, or swapping/CPU throttling. Work in order: **enable GC logs, read them, then tune**; do not change JVM flags by feel. This is principle-level; specifics depend on the JDK version, so check against the one you run.

**1. Collect data**

```
-Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags:filecount=5,filesize=20m
```

Look at: pause type (Young/Mixed/**Full**), cause (`Allocation Failure`, `G1 Evacuation Pause`, `Humongous Allocation`, `Metadata GC Threshold`), time per phase, and heap **before/after** each GC. Tools: GCeasy, JFR/JMC.

**2. Reading the result and fixes**

- **Heap is still very full after every GC** (old gen not shrinking): **a leak or a too-small heap**. Take a heap dump, see [Finding a memory leak](#jvm-12) · [OOM](#jvm-oom-production). Raising `-Xmx` only **delays** the problem.
- **Repeated Full GCs:** usually a full old generation, or fragmentation/humongous objects. G1 Full GC is single-phase stop-the-world so pauses are very long. Fix: size the heap sensibly, reduce long-lived object creation rate, avoid very large arrays/strings (≥ half a region), possibly raise `-XX:G1HeapRegionSize`.
- **Long young pauses:** too many survivors per cycle (large caches, huge temporary results), a large root set, or GC threads starved of CPU. Reduce survivors (do not hold whole datasets in memory), check container CPU.
- **Regularly every 30 seconds:** suggests a high allocation rate filling the young generation on schedule, or a periodic task (a job, a cache flush) producing lots of garbage. Find that task; reduce allocation (reuse buffers, avoid boxing, big temporary streams).
- **Environment:** CPU-limited containers (cgroups) slow GC threads; the heap being **swapped** to disk; `-Xms` differing from `-Xmx` causing heap resizing; the JVM not seeing the container memory limit correctly.
- Only **last** tune G1 (`-XX:MaxGCPauseMillis`, `-XX:InitiatingHeapOccupancyPercent`) or **change collector**.

**3. G1 or ZGC?**

| | **G1** | **ZGC** |
|---|---|---|
| Goal | Balance throughput and pause (default since JDK 9) | **Very low pauses** (typically under a few ms) regardless of heap size |
| Suits | Most services, moderate heaps, pauses of tens to hundreds of ms acceptable | **Latency-sensitive** services (low p99), large heaps (tens of GB to TB) |
| Trade-off | Pauses grow with the live set; Full GC if misconfigured | Costs more **CPU and memory** (concurrent work), raw throughput often slightly lower |
| Version | The default | **Generational** ZGC exists since JDK 21 (`-XX:+UseZGC -XX:+ZGenerational`); later releases move toward making it the default, so check the docs for your version |

**Choose G1** when: throughput matters more than ultra-low latency, the heap is small/medium, you want the widely proven default with little tuning, or CPU/memory are tight. **Choose ZGC** when: you have a latency SLO (p99) that G1 pauses still violate after diagnosis, the heap is large, and you have spare CPU/memory. **Important:** switching to ZGC **does not fix a leak** or excessive allocation; it only shortens pauses. Always **re-measure under real load** before switching.

**4. A good answer**

"I enable GC logs first and see which pause type it is and how much heap remains after GC. If the old generation does not shrink it is a leak; if it is Full GC or humongous allocation I fix allocation and heap sizing. Only when those are ruled out and the latency SLO is still missed do I consider ZGC, measured under real load." See [GC](#jvm-11) · [JVM memory](#jvm-10).

*Note: JVM flags and defaults change across JDK versions; this was not run in this environment.*

@@@ sp-async-exceptions | @Async ném exception mà không ai bắt: chuyện gì xảy ra? / An @Async method throws an exception and nobody catches it: what happens? | spring | async,exception,executor,asyncuncaughtexceptionhandler,p20 | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** Exception **không về tới caller** vì method chạy trên **thread khác**. Kết quả phụ thuộc kiểu trả về: nếu `void`, Spring chuyển exception cho **`AsyncUncaughtExceptionHandler`** (mặc định chỉ **ghi log mức ERROR** rồi bỏ qua), nên rất dễ **âm thầm mất lỗi**; nếu trả về `Future`/`CompletableFuture`, exception được **lưu trong future** và chỉ lộ ra khi caller gọi `get()`/`join()` hoặc xử lý bằng `exceptionally/handle`. Nếu không ai đọc future thì cũng **mất lỗi** như không có.

**1. Minh họa phần Java thuần (đã chạy, JDK 21)**

- `executor.submit(() -> { throw ... })`: **không có thông báo lỗi nào** cho tới khi gọi `future.get()`, lúc đó ném `ExecutionException` bọc exception gốc (kết quả chạy: `get() -> IllegalStateException: boom`).
- `executor.execute(() -> { throw ... })`: exception đi tới **uncaught exception handler** của thread (kết quả chạy: handler nhận `boom2`).

`@Async` của Spring hoạt động tương tự ở tầng trên: `void` ≈ kiểu "bắn rồi quên", trả `Future` ≈ kiểu `submit`.

**2. Cách xử lý đúng (Spring, chưa chạy trong môi trường này)**

```java
@Configuration
@EnableAsync
class AsyncConfig implements AsyncConfigurer {
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(8); ex.setMaxPoolSize(16); ex.setQueueCapacity(200);
        ex.setThreadNamePrefix("async-");
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.initialize();
        return ex;
    }
    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) -> log.error("Async {} failed", method.getName(), ex);
        // và cảnh báo/metric/đẩy vào hàng đợi thử lại hoặc DLQ nếu việc quan trọng
    }
}

@Async
public CompletableFuture<Result> work(Input in) {          // nên trả future nếu cần biết kết quả/lỗi
    return CompletableFuture.supplyAsync(() -> doWork(in))  // hoặc try/catch bên trong
            .exceptionally(t -> { log.error("failed", t); return Result.failed(); });
}
```

- **Trả `CompletableFuture`** khi caller cần kết quả hoặc lỗi; **bắt lỗi trong method** (`try/catch`) cho việc "bắn rồi quên" và ghi log/metric/thử lại.
- **Cấu hình executor có giới hạn** (queue, rejection policy). Mặc định không có cấu hình đúng có thể tạo hàng đợi vô hạn hoặc thread không kiểm soát ([Thread pool đầy](#jc-threadpool-queue-full)).

**3. Các bẫy khác của `@Async`**

- **Self-invocation:** gọi method `@Async` từ cùng class thì **không bất đồng bộ** (proxy bị bỏ qua), giống [@Transactional](#sp-tx-self-invocation). Method cũng phải `public`.
- Thiếu `@EnableAsync` thì chạy **đồng bộ** mà không báo.
- **Transaction, SecurityContext, MDC (log correlation) không tự động truyền** sang thread mới ([ThreadLocal](#jc-threadlocal-leak)); cần `TaskDecorator` hoặc wrapper.
- Việc quan trọng (thanh toán, gửi tiền) **không nên** dựa vào `@Async` trong bộ nhớ: nếu tiến trình chết, việc mất. Dùng hàng đợi bền vững (Kafka, outbox) và xử lý idempotent ([Idempotency](#microservices-5)).

**4. Câu trả lời tốt**

"Với `void`, exception đi tới `AsyncUncaughtExceptionHandler`, mặc định chỉ log nên dễ mất lỗi; với `CompletableFuture`, lỗi nằm trong future và chỉ lộ khi có người đọc. Mình cấu hình handler có cảnh báo, executor có giới hạn, trả future khi cần kết quả, và với việc quan trọng thì dùng hàng đợi bền vững." Xem [Đồng bộ và bất đồng bộ](#sync-async-code) · [Xử lý exception toàn cục](#sp-global-exception-handling).

*Ghi chú: phần Java thuần đã chạy; cấu hình Spring theo tài liệu, chưa chạy ở đây.*

### English

**Short answer:** The exception **never reaches the caller** because the method runs on **another thread**. The outcome depends on the return type: for `void`, Spring passes it to the **`AsyncUncaughtExceptionHandler`** (by default only **logs at ERROR** then moves on), so errors are easily **lost silently**; for `Future`/`CompletableFuture`, the exception is **stored in the future** and only surfaces when the caller calls `get()`/`join()` or handles it with `exceptionally/handle`. If nobody reads the future the error is **lost** as well.

**1. Plain-Java illustration (run on JDK 21)**

- `executor.submit(() -> { throw ... })`: **no error is visible** until `future.get()`, which then throws `ExecutionException` wrapping the original (run result: `get() -> IllegalStateException: boom`).
- `executor.execute(() -> { throw ... })`: the exception goes to the thread's **uncaught exception handler** (run result: the handler received `boom2`).

Spring's `@Async` behaves analogously at a higher level: `void` ≈ fire-and-forget, returning a `Future` ≈ `submit`.

**2. Handling it properly (Spring, not run in this environment)**

```java
@Configuration
@EnableAsync
class AsyncConfig implements AsyncConfigurer {
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(8); ex.setMaxPoolSize(16); ex.setQueueCapacity(200);
        ex.setThreadNamePrefix("async-");
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.initialize();
        return ex;
    }
    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) -> log.error("Async {} failed", method.getName(), ex);
        // plus alert/metric/push to a retry queue or DLQ if the work matters
    }
}

@Async
public CompletableFuture<Result> work(Input in) {          // return a future if the caller needs the result/error
    return CompletableFuture.supplyAsync(() -> doWork(in))  // or try/catch inside
            .exceptionally(t -> { log.error("failed", t); return Result.failed(); });
}
```

- **Return `CompletableFuture`** when the caller needs the result or the error; **catch inside the method** (`try/catch`) for fire-and-forget work and log/metric/retry.
- **Configure a bounded executor** (queue, rejection policy). Without proper configuration you can get an unbounded queue or uncontrolled threads ([Full thread pool](#jc-threadpool-queue-full)).

**3. Other `@Async` traps**

- **Self-invocation:** calling an `@Async` method from the same class is **not asynchronous** (the proxy is bypassed), like [@Transactional](#sp-tx-self-invocation). The method must also be `public`.
- Missing `@EnableAsync` means it runs **synchronously** with no warning.
- **Transactions, SecurityContext and MDC (log correlation) are not propagated** to the new thread ([ThreadLocal](#jc-threadlocal-leak)); you need a `TaskDecorator` or wrapper.
- Important work (payments, money movement) **should not** rely on in-memory `@Async`: if the process dies the work is lost. Use a durable queue (Kafka, outbox) with idempotent processing ([Idempotency](#microservices-5)).

**4. A good answer**

"For `void`, the exception goes to the `AsyncUncaughtExceptionHandler`, which by default only logs, so errors get lost; with `CompletableFuture` the error sits in the future and only shows when someone reads it. I configure a handler that alerts, a bounded executor, return a future when I need the result, and use a durable queue for important work." See [Sync vs async](#sync-async-code) · [Global exception handling](#sp-global-exception-handling).

*Note: the plain-Java part was run; the Spring configuration follows the documentation and was not run here.*

@@@ sp-startup-slow-diagnose | Spring Boot khởi động mất 45 giây: chẩn đoán và sửa thế nào? / Spring Boot takes 45 seconds to start: how do you diagnose and fix it? | spring | startup,performance,diagnosis,lazy-init,p20 | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** Đừng đoán "do Spring chậm". Hãy **đo từng giai đoạn khởi động** để thấy thời gian nằm ở đâu. 45 giây thường không do chính Spring mà do **thứ ứng dụng làm khi khởi động**: kết nối tới dịch vụ ngoài chậm hoặc không phản hồi, **migration DB** (Flyway/Liquibase) hoặc `ddl-auto`, bean khởi tạo nặng (`@PostConstruct` làm việc nặng, nạp cache lớn), quét class path quá rộng, hay **môi trường giới hạn CPU**. Phần này là phương pháp chẩn đoán; chưa chạy trong môi trường hiện tại.

**1. Đo, theo thứ tự rẻ đến đắt**

1. **Log thời gian khởi động và thời điểm từng giai đoạn:** dòng `Started App in X seconds (process running for Y)`. So sánh X (Spring) với Y (cả JVM). Bật `logging.level.org.springframework=DEBUG` tạm thời, xem khoảng nào log "đứng".
2. **Thread dump khi đang khởi động** (`jcmd <pid> Thread.print`, lặp vài lần): thread chính đang ở đâu? Thường thấy ngay đang chờ `Socket.connect/read` (một dịch vụ ngoài), `HikariPool` (chờ DB), hay trong một `@PostConstruct` cụ thể.
3. **`ApplicationStartup`**: dùng `BufferingApplicationStartup` và endpoint actuator `startup` để thấy **thời gian từng bean và bước** (`spring.beans.instantiate`, `spring.context.refresh`).
4. **Report điều kiện auto-configuration** (`--debug`) để biết bean nào được tạo, loại bỏ auto-configuration không dùng.
5. **Profiler/JFR** nếu cần số liệu CPU: khởi động chủ yếu bị CPU hay bị chờ I/O?

**2. Nguyên nhân thường gặp và cách sửa**

- **Chờ dịch vụ ngoài khi khởi động:** gọi API, Eureka/Config Server, Kafka, kiểm tra kết nối DB với timeout dài; DNS chậm. Sửa: đặt **timeout ngắn**, **không chặn khởi động** bằng việc không thiết yếu (làm sau khi sẵn sàng, `ApplicationReadyEvent`, hoặc bất đồng bộ), fail-fast có chủ đích khi thật sự bắt buộc.
- **Migration DB / Hibernate:** Flyway/Liquibase chạy nhiều migration, `spring.jpa.hibernate.ddl-auto=update` hoặc `validate` trên schema lớn. Sửa: chạy migration **ở bước deploy riêng** (job) thay vì mỗi lần pod khởi động; tránh `update` ở production.
- **Bean nặng:** `@PostConstruct`/constructor nạp dữ liệu lớn, tạo client tốn kém. Sửa: nạp **lười hoặc bất đồng bộ**, hoặc nạp sau khi sẵn sàng; dùng `@Lazy` cho bean ít dùng; `spring.main.lazy-initialization=true` giảm thời gian khởi động nhưng **đẩy lỗi cấu hình sang lúc chạy** và làm request đầu chậm, nên cân nhắc.
- **Quét class path:** `@ComponentScan` quá rộng, nhiều thư viện, nhiều auto-configuration thừa. Sửa: thu hẹp package quét, loại `spring-boot-starter` không dùng, `spring.autoconfigure.exclude`.
- **Môi trường:** container giới hạn CPU (ví dụ 0,5 vCPU) làm khởi động chậm đi nhiều lần (JIT, quét class, tạo bean đều cần CPU); thiếu bộ nhớ gây GC nhiều khi khởi động; đĩa chậm. Thử cho nhiều CPU hơn lúc khởi động để kiểm chứng.
- **Kỹ thuật tăng tốc có hệ thống:** **AppCDS** (chia sẻ class đã nạp), **Spring AOT/GraalVM native** (khởi động tính bằng giây thấp nhưng build phức tạp hơn), hoặc **CRaC/checkpoint** nếu hạ tầng hỗ trợ. Xem [Khởi động nhanh](#sn-startup).

**3. Khi 45 giây là chấp nhận được**

Điều quan trọng là **readiness probe** đặt đúng và rollout không hạ dịch vụ trước khi bản mới sẵn sàng; ứng dụng khởi động chậm vẫn chạy ổn nếu có `startupProbe`/`initialDelay` hợp lý. Chỉ tối ưu mạnh khi ảnh hưởng thật (autoscaling phải đợi lâu, deploy quá chậm, chi phí). Xem [Spring Boot khởi động thế nào](#sp-boot-startup) · [Khởi động nhanh](#sn-startup).

**4. Câu trả lời tốt**

"Mình đo trước: thread dump lúc khởi động và actuator `startup` để thấy bước nào chiếm thời gian. Thường phát hiện chờ dịch vụ ngoài, migration, hoặc bean nạp dữ liệu nặng, rồi sửa đúng chỗ. Mình cũng kiểm tra giới hạn CPU của container và chỉ dùng lazy init hoặc AOT khi đã hiểu đánh đổi."

### English

**Short answer:** Do not guess "Spring is slow". **Measure each startup phase** to see where the time goes. 45 seconds is rarely Spring itself; it is usually **what the application does at startup**: slow or unresponsive external services, **DB migrations** (Flyway/Liquibase) or `ddl-auto`, heavy bean initialisation (`@PostConstruct` doing real work, loading big caches), over-broad classpath scanning, or a **CPU-limited environment**. This is a diagnostic method; not run in this environment.

**1. Measure, from cheap to expensive**

1. **Log the startup time and phase timestamps:** the `Started App in X seconds (process running for Y)` line. Compare X (Spring) with Y (whole JVM). Temporarily enable `logging.level.org.springframework=DEBUG` and see where the log "stalls".
2. **A thread dump during startup** (`jcmd <pid> Thread.print`, repeated): where is the main thread? Often right away it is waiting in `Socket.connect/read` (an external service), `HikariPool` (waiting for the DB) or inside a specific `@PostConstruct`.
3. **`ApplicationStartup`**: use `BufferingApplicationStartup` and the actuator `startup` endpoint to see **per-bean and per-step times** (`spring.beans.instantiate`, `spring.context.refresh`).
4. **The auto-configuration conditions report** (`--debug`) to see which beans are created and drop unused auto-configurations.
5. **A profiler/JFR** if you need CPU numbers: is startup CPU-bound or waiting on I/O?

**2. Common causes and fixes**

- **Waiting on external services at startup:** API calls, Eureka/Config Server, Kafka, DB connectivity checks with long timeouts; slow DNS. Fix: set **short timeouts**, **do not block startup** on non-essential work (do it after ready, `ApplicationReadyEvent`, or asynchronously), and fail fast deliberately only when truly required.
- **DB migration / Hibernate:** Flyway/Liquibase running many migrations, `spring.jpa.hibernate.ddl-auto=update` or `validate` on a large schema. Fix: run migrations **in a separate deploy step** (a job) rather than on every pod start; avoid `update` in production.
- **Heavy beans:** `@PostConstruct`/constructors loading large data, building expensive clients. Fix: load **lazily or asynchronously**, or after readiness; `@Lazy` for rarely used beans; `spring.main.lazy-initialization=true` shortens startup but **moves configuration errors to runtime** and slows first requests, so weigh it.
- **Classpath scanning:** an over-broad `@ComponentScan`, many libraries, many unneeded auto-configurations. Fix: narrow scanned packages, drop unused starters, `spring.autoconfigure.exclude`.
- **Environment:** a CPU-limited container (say 0.5 vCPU) can slow startup several-fold (JIT, class scanning and bean creation all need CPU); low memory causes heavy GC during startup; slow disks. Test with more CPU at startup to confirm.
- **Systematic speed-ups:** **AppCDS** (shared loaded classes), **Spring AOT/GraalVM native** (startup in seconds-or-less but a more complex build), or **CRaC/checkpointing** if your platform supports it. See [Fast startup](#sn-startup).

**3. When 45 seconds is acceptable**

What matters is a correct **readiness probe** and a rollout that does not take the old version down before the new one is ready; a slow-starting app is fine with a sensible `startupProbe`/`initialDelay`. Optimise hard only when it really hurts (autoscaling waits too long, deploys are too slow, cost). See [How Spring Boot starts](#sp-boot-startup) · [Fast startup](#sn-startup).

**4. A good answer**

"I measure first: a thread dump during startup and the actuator `startup` endpoint to see which step takes the time. I usually find waits on external services, migrations or beans loading heavy data, and fix that specifically. I also check the container's CPU limit and only use lazy init or AOT once I understand the trade-offs."

@@@ jpa-lazy-prod-only | LazyInitializationException chỉ xảy ra ở production mà không xảy ra ở dev: vì sao? / LazyInitializationException appears in production but not in dev: why? | spring | jpa,hibernate,lazy,open-in-view,transactions,testing,p20 | qa | Database và JPA
### Tiếng Việt

**Trả lời ngắn:** `LazyInitializationException` xảy ra khi bạn **đụng vào một quan hệ lazy sau khi Hibernate session đã đóng**. Chuyện "dev ổn, production lỗi" nghĩa là **session còn mở ở dev nhưng đã đóng ở production**, hoặc dữ liệu/đường chạy khác nhau khiến lỗi không bao giờ lộ. Các nguyên nhân hay gặp nhất: **cấu hình khác nhau** (`spring.jpa.open-in-view`), **test bọc trong `@Transactional`**, **dữ liệu dev quá ít** để chạm đường rẽ lỗi, và **cache cấp 1/2** che mất việc nạp lười. Cách bền vững là **không phụ thuộc session mở**: nạp đủ dữ liệu cần trong tầng service. Phần Spring/Hibernate dưới đây theo tài liệu, chưa chạy trong môi trường này.

**1. Vì sao dev và production khác nhau**

- **Open Session in View (OSIV):** Spring Boot **bật mặc định** `spring.jpa.open-in-view=true` (kèm cảnh báo lúc khởi động), giữ session mở **suốt request web**, kể cả khi serialize JSON ở controller. Nếu dev để mặc định còn production (hoặc cấu hình theo profile) tắt `open-in-view=false`, lỗi chỉ xuất hiện ở production. Ngược lại, **ở dev lỗi bị che** vì session luôn mở.
- **Test bọc trong `@Transactional`:** test tích hợp có `@Transactional` giữ **một transaction và session mở cho cả test**, nên truy cập lazy ở test luôn "ổn", còn production chạy ngoài transaction đó. Test vì thế **không phát hiện được lỗi**.
- **Luồng không có transaction:** truy cập lazy trong **thread khác** (`@Async`, scheduler, listener sự kiện), trong **cache/serialization**, hoặc ngoài method `@Transactional` ([Ranh giới transaction](#sp-tx-boundaries)). Dev có thể chỉ chạy đường đồng bộ.
- **Dữ liệu và đường rẽ:** dev có vài dòng, đường dẫn hiếm (collection rỗng thì không cần nạp, hoặc chỉ một nhánh `if` chạm tới quan hệ lazy) chưa từng chạy ở dev. Production có dữ liệu thật nên chạm tới.
- **Cache:** thực thể đã có trong **cache cấp 1 (session) hoặc cấp 2** ở dev nên không cần nạp thêm, còn production thiếu cache nên proxy lười chưa nạp ([Entity states và cache](#jpa-18)).
- **Khác biệt cấu hình khác:** profile/phiên bản Hibernate, `hibernate.enable_lazy_load_no_trans` (cờ nguy hiểm, **không nên bật**).

**2. Cách sửa bền vững**

- **Nạp đủ dữ liệu trong tầng service, trong transaction:** `JOIN FETCH` trong JPQL, **`@EntityGraph`**, hoặc truy vấn trả thẳng **DTO/projection** (đáp án tốt nhất cho API: chỉ lấy cột cần, không cần session mở). Controller chỉ nhận DTO.
- **Không "sửa" bằng `FetchType.EAGER` toàn cục:** nó làm **mọi** truy vấn nạp thêm dữ liệu, dễ gây [N+1](#jpa-16) và chậm. Nạp có chủ đích theo từng use case.
- **Tắt OSIV (`open-in-view=false`) ở mọi môi trường, kể cả dev,** để lỗi lộ ngay khi phát triển thay vì ở production. Hãy làm cùng cấu hình dev/test/prod (**dev-prod parity**).
- **Test phải tái hiện production:** đừng bọc `@Transactional` cho test cần kiểm tra ranh giới transaction; viết test gọi qua tầng thực và kiểm tra response serialize được.
- Truyền **id** (không phải entity) sang thread/luồng khác rồi tải lại bên trong transaction của luồng đó.

**3. Câu trả lời tốt**

"Lỗi nghĩa là chạm quan hệ lazy sau khi session đóng. Dev ổn thường vì OSIV bật mặc định hoặc test bọc `@Transactional` giữ session mở, còn production thì không. Mình tắt OSIV ở mọi môi trường, nạp đủ dữ liệu bằng fetch join, `@EntityGraph` hoặc DTO trong tầng service, và không dùng EAGER toàn cục." Xem [Lazy và eager](#jpa-17) · [N+1](#jpa-16).

### English

**Short answer:** `LazyInitializationException` happens when you **touch a lazy association after the Hibernate session has closed**. "Fine in dev, broken in production" means the **session is still open in dev but closed in production**, or data/code paths differ so the bug never shows up. The most common causes: **different configuration** (`spring.jpa.open-in-view`), **tests wrapped in `@Transactional`**, **too little dev data** to hit the failing branch, and **first/second-level caches** masking the lazy load. The durable fix is to **not depend on an open session**: load everything needed in the service layer. The Spring/Hibernate parts below follow the documentation and were not run in this environment.

**1. Why dev and production differ**

- **Open Session in View (OSIV):** Spring Boot **enables by default** `spring.jpa.open-in-view=true` (with a startup warning), keeping the session open **for the whole web request**, even while serialising JSON in the controller. If dev keeps the default while production (or a profile) sets `open-in-view=false`, the error appears only in production. Conversely, **in dev the bug is hidden** because the session is always open.
- **Tests wrapped in `@Transactional`:** an integration test with `@Transactional` holds **one transaction and session open for the whole test**, so lazy access in the test is always "fine", whereas production runs outside that transaction. The test therefore **cannot detect the bug**.
- **Paths without a transaction:** lazy access in **another thread** (`@Async`, schedulers, event listeners), in **caches/serialisation**, or outside a `@Transactional` method ([Transaction boundaries](#sp-tx-boundaries)). Dev may only exercise the synchronous path.
- **Data and branches:** dev has a few rows, and rare paths (an empty collection needs no load, or only one `if` branch touches the lazy association) were never run in dev. Production has real data and hits it.
- **Caches:** the entity is already in the **first-level (session) or second-level cache** in dev so nothing more needs loading, while production lacks the cache and the lazy proxy is uninitialised ([Entity states and caches](#jpa-18)).
- **Other configuration differences:** profiles/Hibernate versions, `hibernate.enable_lazy_load_no_trans` (a dangerous flag you **should not enable**).

**2. Durable fixes**

- **Load all needed data in the service layer, within the transaction:** `JOIN FETCH` in JPQL, **`@EntityGraph`**, or queries returning **DTOs/projections** directly (the best answer for APIs: only the needed columns, no open session needed). Controllers receive DTOs only.
- **Do not "fix" it with global `FetchType.EAGER`:** it makes **every** query load extra data and invites [N+1](#jpa-16) and slowness. Load deliberately per use case.
- **Disable OSIV (`open-in-view=false`) in every environment, including dev,** so the failure appears during development instead of in production. Keep dev/test/prod configuration the same (**dev-prod parity**).
- **Tests must reproduce production:** do not wrap tests in `@Transactional` when they should verify transaction boundaries; write tests that go through the real layers and check that the response serialises.
- Pass **ids** (not entities) to other threads/flows and reload inside that flow's own transaction.

**3. A good answer**

"The error means a lazy association was touched after the session closed. Dev works usually because OSIV is on by default or tests wrapped in `@Transactional` keep the session open, whereas production does not. I disable OSIV in every environment, load needed data with fetch join, `@EntityGraph` or DTOs in the service layer, and avoid global EAGER." See [Lazy vs eager](#jpa-17) · [N+1](#jpa-16).

@@@ jpa-lost-update | Hai transaction cập nhật cùng một dòng, một bên ghi đè bên kia mà không báo lỗi: ngăn thế nào? / Two transactions update the same row and one silently overwrites the other: how do you prevent it? | spring | lost-update,optimistic-locking,pessimistic-locking,version,transactions,p20 | qa | Database và JPA
### Tiếng Việt

**Trả lời ngắn:** Đây là **lost update**: hai bên cùng **đọc** giá trị cũ, mỗi bên **tính** giá trị mới rồi **ghi**, nên bên ghi sau đè bên ghi trước. Có ba cách ngăn: **cập nhật nguyên tử bằng biểu thức** (`SET balance = balance + ?`), **khóa lạc quan** (cột `version`, ghi chỉ thành công nếu version chưa đổi), hoặc **khóa bi quan** (`SELECT ... FOR UPDATE`). Chọn theo mức tranh chấp. Mọi kết quả SQL dưới đây đã chạy thật trên SQLite; phần JPA theo tài liệu, chưa chạy ở đây.

**1. Tái hiện lỗi (đã chạy)**

Số dư 100. Hai "transaction" cùng đọc 100; một bên cộng 10, bên kia cộng 20, mỗi bên ghi giá trị tính sẵn. Kết quả: **120**, đáng lẽ **130**. Không có lỗi nào được báo.

**2. Ba cách ngăn**

**a) Cập nhật nguyên tử bằng biểu thức** (đơn giản nhất khi phép tính làm được trong SQL):

```sql
UPDATE acct SET balance = balance + 10 WHERE id = 1;
UPDATE acct SET balance = balance + 20 WHERE id = 1;   -- kết quả đã chạy: 130
```

Cơ sở dữ liệu khóa dòng trong lúc cập nhật nên không mất phần nào. Không cần đọc trước.

**b) Khóa lạc quan (optimistic):** thêm cột `version`; mỗi lần ghi kiểm tra version lúc đọc.

```sql
UPDATE acct SET balance = ?, version = version + 1 WHERE id = 1 AND version = ?;
```

Đã chạy: hai bên cùng đọc version 0; bên đầu **ảnh hưởng 1 dòng** (thành công, số dư 110), bên sau **0 dòng** (version đã đổi) nên phải **báo lỗi/đọc lại và thử lại**. Trong JPA chỉ cần:

```java
@Entity class Account {
    @Id Long id;
    long balance;
    @Version long version;       // Hibernate tự thêm điều kiện version và tăng nó
}
// Bên ghi sau nhận ObjectOptimisticLockingFailureException (Spring) / OptimisticLockException (JPA)
```

Xử lý ngoại lệ bằng **thử lại** (đọc lại, tính lại, ghi, giới hạn số lần) hoặc trả **409 Conflict** cho client. Hợp khi **tranh chấp thấp** và xung đột hiếm; không giữ khóa nên mở rộng tốt, nhưng khi tranh chấp cao sẽ thử lại nhiều.

**c) Khóa bi quan (pessimistic):** khóa dòng ngay khi đọc.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from Account a where a.id = :id")
Account findForUpdate(@Param("id") Long id);     // tương đương SELECT ... FOR UPDATE
```

Bên sau **chờ** tới khi bên trước commit. Hợp khi **tranh chấp cao** hoặc thao tác không thể thử lại dễ dàng (tiền, tồn kho). Đánh đổi: giữ khóa làm giảm throughput, có thể **deadlock** (luôn khóa theo thứ tự cố định, đặt timeout, giữ transaction ngắn) ([Optimistic vs pessimistic](#database-14)).

**3. Isolation level có giúp không?**

Mức cách ly mặc định không tự ngăn lost update trong mọi cơ sở dữ liệu: ví dụ PostgreSQL ở `REPEATABLE READ` sẽ **báo lỗi serialization** khi phát hiện ghi chồng, còn các engine/mức khác có thể cho phép đè. Hành vi **khác nhau tùy DB và mức**, nên không nên chỉ dựa vào isolation; hãy dùng version hoặc khóa một cách tường minh. Xem [Isolation trong PostgreSQL](#pg-isolation) · [Propagation và isolation](#spring-4).

**4. Mở rộng ra nhiều instance**

Khóa `synchronized` trong ứng dụng **không đủ** khi chạy nhiều pod; phải dựa vào **ràng buộc ở DB** (version, `FOR UPDATE`, unique constraint) hoặc khóa phân tán ([Distributed lock](#sd-distributed-lock)). Thao tác tiền nên có thêm [idempotency](#microservices-5) và [sổ cái bút toán kép](#sd-double-entry).

**5. Câu trả lời tốt**

"Đây là lost update do đọc-tính-ghi. Nếu tính được trong SQL thì mình cập nhật nguyên tử; nếu tranh chấp thấp thì dùng `@Version` và thử lại hoặc trả 409; nếu tranh chấp cao hoặc không thể thử lại thì dùng khóa bi quan với thứ tự khóa cố định. Mình không dựa vào khóa trong bộ nhớ vì có nhiều instance."

### English

**Short answer:** This is a **lost update**: both sides **read** the old value, each **computes** a new value and **writes**, so the later write overwrites the earlier. Three ways to prevent it: **an atomic update with an expression** (`SET balance = balance + ?`), **optimistic locking** (a `version` column, the write only succeeds if the version is unchanged), or **pessimistic locking** (`SELECT ... FOR UPDATE`). Choose by contention level. All SQL results below were actually run on SQLite; the JPA parts follow the documentation and were not run here.

**1. Reproducing the bug (run)**

Balance 100. Two "transactions" both read 100; one adds 10, the other adds 20, each writing its precomputed value. Result: **120**, should be **130**. No error is raised.

**2. Three ways to prevent it**

**a) Atomic update with an expression** (simplest when the computation can be done in SQL):

```sql
UPDATE acct SET balance = balance + 10 WHERE id = 1;
UPDATE acct SET balance = balance + 20 WHERE id = 1;   -- run result: 130
```

The database locks the row during the update so nothing is lost. No prior read needed.

**b) Optimistic locking:** add a `version` column; each write checks the version it read.

```sql
UPDATE acct SET balance = ?, version = version + 1 WHERE id = 1 AND version = ?;
```

Run result: both read version 0; the first **affects 1 row** (success, balance 110), the second **0 rows** (version already changed) so it must **fail/re-read and retry**. In JPA you only need:

```java
@Entity class Account {
    @Id Long id;
    long balance;
    @Version long version;       // Hibernate adds the version predicate and increments it
}
// The later writer gets ObjectOptimisticLockingFailureException (Spring) / OptimisticLockException (JPA)
```

Handle the exception by **retrying** (re-read, recompute, write, bounded attempts) or returning **409 Conflict** to the client. It suits **low contention** with rare conflicts; it holds no locks so it scales well, but under high contention it retries a lot.

**c) Pessimistic locking:** lock the row as you read it.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from Account a where a.id = :id")
Account findForUpdate(@Param("id") Long id);     // equivalent to SELECT ... FOR UPDATE
```

The later transaction **waits** until the first commits. It suits **high contention** or operations that cannot easily be retried (money, inventory). Trade-off: holding locks lowers throughput and can cause **deadlocks** (always lock in a fixed order, set timeouts, keep transactions short) ([Optimistic vs pessimistic](#database-14)).

**3. Does the isolation level help?**

The default isolation level does not automatically prevent lost updates in every database: for example PostgreSQL at `REPEATABLE READ` **raises a serialization error** when it detects overlapping writes, while other engines/levels may allow the overwrite. Behaviour **differs by DB and level**, so do not rely on isolation alone; use a version or locks explicitly. See [Isolation in PostgreSQL](#pg-isolation) · [Propagation and isolation](#spring-4).

**4. Scaling to several instances**

An in-process `synchronized` lock is **not enough** with multiple pods; rely on **DB-level constraints** (version, `FOR UPDATE`, unique constraints) or a distributed lock ([Distributed lock](#sd-distributed-lock)). Money operations should also have [idempotency](#microservices-5) and a [double-entry ledger](#sd-double-entry).

**5. A good answer**

"This is a lost update from read-compute-write. If it can be computed in SQL I update atomically; with low contention I use `@Version` and retry or return 409; with high contention or no safe retry I use pessimistic locking with a fixed lock order. I do not rely on in-memory locks because there are multiple instances."

@@@ cache-db-still-100 | Redis cache chạy bình thường nhưng database vẫn 100% tải: sai ở đâu? / Redis cache is working but the database is still at 100% load: what is wrong? | data | cache,redis,hit-ratio,database,stampede,p20 | qa | Cache và Redis
### Tiếng Việt

**Trả lời ngắn:** "Cache chạy" chỉ nghĩa là Redis phản hồi, **không** nghĩa là nó đang giảm tải cho database. Việc đầu tiên là **đo tỷ lệ cache hit và xem câu truy vấn nào đang đè DB**; thường tỷ lệ hit thấp, hoặc cache **không che đường gây tải thật**. Phần này là phương pháp chẩn đoán; chưa chạy trong môi trường hiện tại.

**1. Đo trước**

- **Tỷ lệ hit** của cache (`keyspace_hits` và `keyspace_misses` từ `INFO stats` của Redis, hoặc metric của ứng dụng) **theo từng loại key/endpoint**, không chỉ tổng. Tổng cao có thể che một endpoint có hit gần 0.
- **Truy vấn nào đang chiếm DB:** `pg_stat_statements` (PostgreSQL) hoặc slow query log/performance schema (MySQL), sắp xếp theo tổng thời gian và số lần gọi. Truy vấn đó có đi qua cache không?
- Số lần gọi DB **trên mỗi request** (dấu hiệu N+1), số kết nối đang dùng, câu lệnh nào đang chờ khóa.

**2. Các nguyên nhân thường gặp**

- **Tỷ lệ hit thấp:** TTL quá ngắn; **khóa chứa tham số biến thiên** (timestamp, id phiên, tham số lọc tùy ý) nên gần như mỗi yêu cầu một key riêng; bộ nhớ Redis **đầy và đang loại bỏ (eviction)** key sớm; cache **mới khởi động/vừa bị xóa** (cache lạnh).
- **Cache không che đường nặng:** chỉ cache vài endpoint dễ, còn **truy vấn tìm kiếm/báo cáo/tổng hợp/ghi** vẫn đi thẳng DB; hoặc cache theo từng thực thể nhưng truy vấn danh sách/phân trang thì không.
- **`@Cacheable` không hoạt động:** gọi từ **cùng class** (self-invocation, proxy bị bỏ qua, như [@Transactional](#sp-tx-self-invocation)), method không `public`, thiếu `@EnableCaching`, khóa sinh ra khác nhau mỗi lần. Ứng dụng "có cache" nhưng thực tế luôn gọi DB. Xem [Cache với Spring và Redis](#cache-spring-redis).
- **Cache penetration:** truy vấn key **không tồn tại** (id sai, tấn công) nên không bao giờ được cache và luôn xuống DB. Sửa: cache giá trị rỗng với TTL ngắn, Bloom filter, validate đầu vào.
- **Cache stampede (breakdown) và avalanche:** key nóng hết hạn, hàng nghìn request cùng xuống DB một lúc; nhiều key cùng TTL hết hạn đồng thời. Sửa: khóa/single-flight khi nạp lại, **TTL ngẫu nhiên (jitter)**, làm mới sớm hoặc trả giá trị cũ khi đang nạp. Xem [Penetration, breakdown, avalanche](#cache-problems).
- **Redis lỗi hoặc timeout mà ứng dụng "nuốt lỗi" và fallback xuống DB:** DB gánh toàn bộ tải khi Redis chậm. Cần timeout ngắn và **circuit breaker** cho cache, cộng bảo vệ DB (rate limit, giới hạn kết nối) ([Circuit breaker](#prod-circuit-breaker)).
- **Ghi nhiều, đọc ít:** mỗi lần ghi **vô hiệu hóa** cache nên hit rate thấp; hoặc chiến lược nhất quán xóa cache quá rộng ([Giữ cache nhất quán](#cache-consistency)).
- **N+1 khi cache miss:** cache theo từng thực thể nhưng khi miss, mỗi phần tử xuống DB riêng lẻ; dùng đọc theo lô.
- **Vấn đề không nằm ở đọc:** DB bị đè bởi **ghi, job nền, báo cáo**, truy vấn thiếu index, hoặc kết nối bị rò. Cache không giúp gì ở đó. Xem [Query chậm](#database-13).

**3. Cách xử lý**

Tìm truy vấn tốn nhất rồi hỏi: nó có cache được không (dữ liệu đọc nhiều, ít đổi), key có ổn định không, TTL hợp lý không; cải thiện **hit ratio trước**, rồi bảo vệ DB (đọc replica, [chiến lược cache](#cache-patterns), giới hạn tốc độ). Nếu cache không phải giải pháp (ghi nặng, truy vấn kém), **tối ưu truy vấn và index** trước ([Tối ưu SQL](#db-query-optimization)).

**4. Câu trả lời tốt**

"Mình không tin 'cache chạy' mà đo hit ratio theo từng key và xem truy vấn nào đè DB. Rồi kiểm tra cache có thực sự được dùng (proxy, key, TTL), có bị penetration/stampede, có bị eviction, và liệu đây có phải tải ghi hay truy vấn kém mà cache không giải quyết."

### English

**Short answer:** "The cache is working" only means Redis responds; it does **not** mean it is relieving the database. First **measure the cache hit ratio and see which queries are hammering the DB**; usually the hit ratio is low, or the cache **does not cover the path that creates the real load**. This is a diagnostic method; not run in this environment.

**1. Measure first**

- The cache **hit ratio** (`keyspace_hits` and `keyspace_misses` from Redis `INFO stats`, or application metrics) **per key type/endpoint**, not just overall. A high overall number can hide an endpoint with near-zero hits.
- **Which queries dominate the DB:** `pg_stat_statements` (PostgreSQL) or the slow query log/performance schema (MySQL), sorted by total time and call count. Does that query go through the cache at all?
- DB calls **per request** (a sign of N+1), connections in use, statements waiting on locks.

**2. Common causes**

- **Low hit ratio:** TTL too short; **keys containing varying parameters** (timestamps, session ids, arbitrary filters) so almost every request has its own key; Redis memory **full and evicting** keys early; a **cold cache** (just started or flushed).
- **The cache does not cover the heavy path:** only a few easy endpoints cached while **search/report/aggregate/write queries** still hit the DB directly; or per-entity caching while list/pagination queries are not cached.
- **`@Cacheable` not taking effect:** called from the **same class** (self-invocation, the proxy is bypassed, like [@Transactional](#sp-tx-self-invocation)), a non-`public` method, missing `@EnableCaching`, keys generated differently each time. The app "has a cache" but always calls the DB. See [Caching with Spring and Redis](#cache-spring-redis).
- **Cache penetration:** queries for **non-existent keys** (bad ids, attacks) are never cached so they always reach the DB. Fix: cache empty results with a short TTL, a Bloom filter, input validation.
- **Cache stampede (breakdown) and avalanche:** a hot key expires and thousands of requests hit the DB at once; many keys with the same TTL expire together. Fix: lock/single-flight on refill, **randomised TTL (jitter)**, early refresh or serving stale values while reloading. See [Penetration, breakdown, avalanche](#cache-problems).
- **Redis fails or times out and the app "swallows the error" and falls back to the DB:** the DB carries all the load when Redis is slow. You need short timeouts and a **circuit breaker** for the cache, plus DB protection (rate limits, connection caps) ([Circuit breaker](#prod-circuit-breaker)).
- **Write-heavy, read-light:** every write **invalidates** the cache so the hit rate is low; or the consistency strategy deletes too broadly ([Keeping cache consistent](#cache-consistency)).
- **N+1 on cache miss:** per-entity caching, but on a miss each item hits the DB individually; use batch reads.
- **The problem is not reads:** the DB is crushed by **writes, background jobs, reports**, queries missing indexes, or leaked connections. A cache does not help there. See [Slow query](#database-13).

**3. What to do**

Find the costliest queries and ask: can they be cached (read-heavy, rarely changing), are the keys stable, is the TTL sensible; improve the **hit ratio first**, then protect the DB (read replicas, [cache strategies](#cache-patterns), rate limiting). If a cache is not the answer (heavy writes, bad queries), **optimise queries and indexes** first ([SQL optimisation](#db-query-optimization)).

**4. A good answer**

"I do not trust 'the cache is working'; I measure the hit ratio per key and see which queries hit the DB. Then I check whether the cache is really used (proxy, key, TTL), whether there is penetration/stampede or eviction, and whether this is write load or bad queries that a cache cannot solve."

@@@ prod-latency-spikes | API bình thường 20 ms nhưng có lúc vọt lên 8 giây khi tải tăng, log không có lỗi: bắt đầu từ đâu? / API normally takes 20 ms but spikes to 8 seconds under load with no errors in the logs: where do you start? | devops | latency,p99,thread-pool,connection-pool,gc,troubleshooting,p20 | qa | Production troubleshooting
### Tiếng Việt

**Trả lời ngắn:** "Không có lỗi" gợi ý các request **đang chờ**, chưa thất bại: thường là **hàng đợi** ở đâu đó (thread pool, connection pool, khóa, GC, dịch vụ phụ thuộc chậm không có timeout). Cách làm: xem **phân vị (p95/p99), không phải trung bình**; tìm **tài nguyên đang cạn** theo phương pháp **USE** (Utilization, Saturation, Errors) và **trace một request chậm** để thấy thời gian nằm ở đâu. Phần này là phương pháp chẩn đoán, chưa chạy trong môi trường hiện tại.

**1. Bước đầu (vài phút)**

1. **Xác định phạm vi:** mọi endpoint hay một? mọi instance hay một? bắt đầu từ lúc nào, có trùng deploy/tải/cron không? Spike ngẫu nhiên hay đều đặn (đều đặn gợi ý một job định kỳ, GC, hoặc hết hạn cache)?
2. **Nhìn phân vị và biểu đồ độ trễ**, không chỉ trung bình. Con số tròn như **8 giây** (hoặc 3, 5, 10 giây) gợi ý một **timeout hoặc retry** cố định ở đâu đó (client gọi lại sau 5 giây rồi tốn thêm 3 giây, v.v.).
3. **Distributed tracing** của một request chậm ([Tracing](#prod-distributed-tracing)): span nào dài? Nếu không có trace, **thread dump** khi đang chậm (`jcmd <pid> Thread.print`, lặp vài lần).

**2. Những chỗ "chờ mà không lỗi" cần kiểm tra**

- **Cạn connection pool (HikariCP):** thread chờ lấy kết nối từ DB; metric `hikaricp.connections.pending` > 0 và `connections.acquire` tăng. Dấu hiệu: nhiều thread dừng ở `HikariPool.getConnection`. Nguyên nhân: pool nhỏ, **transaction giữ kết nối lâu** (gọi HTTP bên trong transaction), kết nối **bị rò**, truy vấn chậm. Mặc định thời gian chờ lấy kết nối khá dài (30 giây) nên phải đợi lâu rồi mới lỗi ([PgBouncer và pool](#pg-pooling)).
- **Cạn thread pool/hàng đợi:** thread của Tomcat hoặc executor đã dùng hết, request xếp hàng ([Thread pool đầy](#jc-threadpool-queue-full)). Metric: số thread bận, độ dài queue.
- **Dịch vụ phụ thuộc chậm mà không có timeout hoặc timeout quá dài:** các lời gọi HTTP/DB/Redis treo lâu; kèm **retry** khuếch đại tải ("retry storm"). Cần timeout và [circuit breaker](#prod-circuit-breaker).
- **Tranh chấp khóa:** nhiều thread BLOCKED ([synchronized chậm](#jc-synchronized-contention)), hoặc **khóa dòng trong DB** (một transaction dài chặn các transaction khác).
- **GC pause:** log GC có pause dài trùng thời điểm spike ([GC pause](#jvm-gc-pauses-g1-zgc)).
- **CPU bị giới hạn (container throttling):** CPU của container chạm giới hạn cgroup nên bị "tạm dừng" từng quãng, độ trễ vọt dù CPU trung bình không cao (xem metric `cpu throttled`).
- **Cache stampede/hết hạn cùng lúc** ([Cache](#cache-db-still-100)), **N+1** theo kích thước dữ liệu ([JPA N+1](#jpa-16)).
- **Mạng/hạ tầng:** DNS chậm, TCP retransmit, load balancer/keep-alive, kết nối bị đóng lại và phải bắt tay lại, noisy neighbor, autoscaling chưa kịp khởi động thêm pod.

**3. Vì sao "không có lỗi trong log"**

Vì hệ thống **chậm chứ không hỏng**: request vẫn hoàn thành sau 8 giây nên không có exception. Hãy **thêm khả năng quan sát**: log request chậm (ngưỡng), metric thời gian chờ từng pool, trace. Nhiều hệ thống cũng cần **ngưỡng timeout hợp lý** để biến "treo lâu" thành "lỗi rõ ràng, nhanh".

**4. Sửa và phòng ngừa**

Giải quyết nguyên nhân gốc đã tìm ra; thêm **timeout, giới hạn đồng thời (bulkhead), circuit breaker, backpressure**; kích thước pool dựa trên đo đạc; **load test** để thấy điểm gãy trước production; cảnh báo theo **p99 và độ bão hòa**, không chỉ lỗi. Xem [Điểm nghẽn khi tải tăng](#sd-bottleneck) · [10 phút đầu khi production chậm](#troubleshoot-10min) · [Ứng dụng Spring Boot chậm](#sp-slow-app).

**5. Câu trả lời tốt**

"Mình xem phân vị và phạm vi trước, rồi trace một request chậm hoặc lấy thread dump. 'Không lỗi' thường nghĩa là chờ: cạn connection pool hoặc thread pool, dịch vụ phụ thuộc chậm không timeout, tranh chấp khóa, GC hoặc CPU throttling. Mình xác nhận bằng metric độ bão hòa rồi sửa gốc, và thêm timeout, bulkhead cùng cảnh báo p99."

### English

**Short answer:** "No errors" suggests the requests are **waiting**, not failing: usually a **queue** somewhere (thread pool, connection pool, a lock, GC, a slow dependency with no timeout). Method: look at **percentiles (p95/p99), not the average**; find the **exhausted resource** with the **USE** method (Utilization, Saturation, Errors) and **trace one slow request** to see where the time goes. This is a diagnostic method, not run in this environment.

**1. First steps (minutes)**

1. **Scope it:** every endpoint or one? every instance or one? since when, and does it coincide with a deploy/load/cron? Random spikes or regular ones (regular suggests a periodic job, GC or cache expiry)?
2. **Look at percentiles and the latency graph**, not just the mean. A round number like **8 seconds** (or 3, 5, 10) suggests a fixed **timeout or retry** somewhere (a client retrying after 5 seconds plus 3 more, etc.).
3. **Distributed tracing** of a slow request ([Tracing](#prod-distributed-tracing)): which span is long? Without traces, take a **thread dump** while it is slow (`jcmd <pid> Thread.print`, repeated).

**2. Places that "wait without error" to check**

- **Connection pool exhaustion (HikariCP):** threads wait for a DB connection; metric `hikaricp.connections.pending` > 0 and `connections.acquire` rising. Sign: many threads stopped in `HikariPool.getConnection`. Causes: a small pool, **transactions holding connections long** (HTTP calls inside a transaction), **leaked connections**, slow queries. The default wait for a connection is fairly long (30 seconds) so requests wait a long time before failing ([PgBouncer and pooling](#pg-pooling)).
- **Thread pool/queue exhaustion:** Tomcat or executor threads are all busy, requests queue ([Full thread pool](#jc-threadpool-queue-full)). Metrics: busy threads, queue length.
- **A slow dependency with no timeout or too long a timeout:** HTTP/DB/Redis calls hang; combined with **retries** that amplify load ("retry storm"). You need timeouts and a [circuit breaker](#prod-circuit-breaker).
- **Lock contention:** many threads BLOCKED ([slow synchronized](#jc-synchronized-contention)), or **DB row locks** (one long transaction blocks others).
- **GC pauses:** GC logs show long pauses coinciding with spikes ([GC pauses](#jvm-gc-pauses-g1-zgc)).
- **CPU limits (container throttling):** the container hits its cgroup CPU limit and is "paused" in slices, so latency jumps even though average CPU is not high (see the `cpu throttled` metric).
- **Cache stampede/synchronised expiry** ([Cache](#cache-db-still-100)), **N+1** growing with data size ([JPA N+1](#jpa-16)).
- **Network/infrastructure:** slow DNS, TCP retransmits, load balancer/keep-alive, connections closed and re-handshaken, noisy neighbours, autoscaling that has not started more pods in time.

**3. Why "no errors in the log"**

Because the system is **slow, not broken**: requests still finish after 8 seconds so there is no exception. **Add observability**: slow-request logging (threshold), per-pool wait metrics, traces. Many systems also need **sensible timeouts** to turn "hang for a long time" into "a clear, fast error".

**4. Fix and prevention**

Fix the root cause you found; add **timeouts, concurrency limits (bulkheads), circuit breakers, backpressure**; size pools from measurements; **load test** to find the breaking point before production; alert on **p99 and saturation**, not only errors. See [Bottlenecks under load](#sd-bottleneck) · [First 10 minutes when production is slow](#troubleshoot-10min) · [A slow Spring Boot application](#sp-slow-app).

**5. A good answer**

"I look at percentiles and scope first, then trace a slow request or take a thread dump. 'No errors' usually means waiting: connection or thread pool exhaustion, a slow dependency without a timeout, lock contention, GC or CPU throttling. I confirm with saturation metrics, fix the root cause, and add timeouts, bulkheads and p99 alerts."

@@@ prod-slow-after-deploy | Deploy tối thứ Sáu, sáng thứ Hai mọi thứ chậm, cuối tuần không ai đụng vào code: chuyện gì đã xảy ra? / Deployed Friday evening, by Monday morning everything is slow, nobody touched the code over the weekend: what happened? | devops | incident,deployment,memory-leak,data-growth,troubleshooting,p20 | qa | Production troubleshooting
### Tiếng Việt

**Trả lời ngắn:** Hệ thống chậm **dần** sau deploy, không phải ngay lập tức, thường vì **một thứ tích lũy theo thời gian** (rò rỉ bộ nhớ/kết nối/thread, dữ liệu hoặc hàng đợi phình ra, đĩa đầy), hoặc vì **tải thứ Hai khác cuối tuần** (traffic, job theo lịch), hoặc một **bom hẹn giờ** (token/chứng chỉ hết hạn, cache hết TTL, dữ liệu đã tăng quá ngưỡng index). "Không ai đụng code" không có nghĩa là "không có gì thay đổi": **thời gian, dữ liệu và tải đều thay đổi**. Phần này là phương pháp chẩn đoán, chưa chạy trong môi trường hiện tại.

**1. Quy trình**

1. **Giảm thiệt hại trước:** nếu rollback an toàn và rẻ (không có migration không thể đảo ngược), cân nhắc rollback hoặc tắt tính năng mới bằng **feature flag** để khôi phục dịch vụ; đồng thời **giữ lại bằng chứng** (heap dump, thread dump, log, metric) trước khi khởi động lại.
2. **So sánh theo thời gian:** vẽ dashboard từ **trước deploy tới giờ**: độ trễ, lỗi, CPU, bộ nhớ heap, GC, số kết nối DB, độ sâu hàng đợi, dung lượng đĩa, kích thước bảng. Đường đi lên dần đều (heap, số kết nối, disk) thường chỉ thẳng nguyên nhân.
3. **Xem chính thay đổi đã deploy:** diff mã, **cấu hình, biến môi trường, phụ thuộc nâng phiên bản, migration DB, feature flag, thay đổi hạ tầng** đi kèm. Câu hỏi "thay đổi nào gắn với dấu hiệu này".
4. **Xem cả những thứ không phải code đổi theo thời gian:** lịch cron, traffic thứ Hai, dữ liệu mới.

**2. Danh sách nghi phạm "chạy chậm dần"**

- **Rò rỉ bộ nhớ:** heap tăng dần, GC ngày càng thường xuyên và lâu rồi gần như không giải phóng được (thrashing) ([Tìm memory leak](#jvm-12) · [OOM](#jvm-oom-production) · [ThreadLocal](#jc-threadlocal-leak) · [GC pause](#jvm-gc-pauses-g1-zgc)). Cache/map **không giới hạn** là thủ phạm quen thuộc ([HashMap phình mãi](#jc-hashmap-1m-degrading)).
- **Rò rỉ kết nối hoặc thread:** connection DB/HTTP không được trả, thread tạo ra không kết thúc; pool cạn dần cho tới khi mọi request phải chờ ([Latency tăng đột biến](#prod-latency-spikes)).
- **Dữ liệu tăng:** bảng lớn dần vượt ngưỡng mà kế hoạch truy vấn đổi (quét toàn bảng, thiếu index, **thống kê cũ**), truy vấn "không phân trang" trả ngày càng nhiều dòng ([Query chậm](#database-13) · [Tối ưu SQL](#db-query-optimization)). Một migration/tính năng mới ghi nhiều dữ liệu hơn dự tính.
- **Hàng đợi/lag tích tụ:** consumer Kafka xử lý chậm hơn tốc độ vào nên **lag tăng** suốt cuối tuần ([Consumer Kafka](#kafka-consumer-crash-idempotent)); thread pool queue dài ra.
- **Đĩa hoặc log đầy:** log mức DEBUG mới bật, tệp tạm, WAL/binlog; đĩa đầy hoặc I/O chậm làm mọi thứ chậm.
- **Tải thứ Hai:** traffic đầu tuần cao hơn cuối tuần; job/báo cáo/ETL chạy theo lịch đè lên giờ cao điểm; hết thời gian "ấm" của cache sau cuối tuần ít người dùng nên cache lạnh.
- **Bom hẹn giờ:** TTL cache/session, **token/chứng chỉ/mật khẩu hết hạn**, giới hạn rate của dịch vụ ngoài, quota; múi giờ/đổi ngày kích hoạt logic.
- **Cấu hình mới:** thread/pool/timeout đặt sai nhưng chỉ lộ khi tải thật; autoscaling hoặc giới hạn tài nguyên khác bản cũ.
- **Phụ thuộc bên ngoài:** dịch vụ khác cũng đổi hoặc chậm; không phải lỗi của bạn nhưng bạn cần timeout và circuit breaker ([Circuit breaker](#prod-circuit-breaker)).

**3. Chẩn đoán ngược khi chưa rõ**

Dùng nhị phân: nếu có nhiều thay đổi, **tắt/rollback từng phần** (feature flag, cấu hình) xem dấu hiệu có hết không. Lấy **heap histogram so sánh hai thời điểm**, thread dump, `EXPLAIN` của truy vấn nặng nhất, và trace. Xem [10 phút đầu khi production chậm](#troubleshoot-10min) · [Điểm nghẽn khi tải tăng](#sd-bottleneck).

**4. Phòng ngừa**

- Deploy **có canary/từng phần** và theo dõi **xu hướng dài hơn vài phút** (soak test); **không deploy chiều thứ Sáu** nếu không có người trực và cơ chế rollback.
- Dashboard và **cảnh báo theo xu hướng** (heap, kết nối, lag, đĩa tăng bất thường), không chỉ ngưỡng lỗi.
- Giới hạn cache/hàng đợi/kết nối bằng cấu hình rõ ràng; kiểm tra rò rỉ trong test dài.
- **Postmortem không đổ lỗi** sau sự cố ([Kể về một sự cố production](#behavioral-2)).

**5. Câu trả lời tốt**

"Mình giữ bằng chứng và cân nhắc rollback hoặc tắt feature flag để khôi phục trước. Rồi so sánh dashboard từ trước deploy: xu hướng tăng dần của heap, kết nối, lag hoặc đĩa thường chỉ ra rò rỉ hoặc tích tụ; mình cũng kiểm tra tải thứ Hai, job theo lịch, dữ liệu tăng và các thứ hết hạn. Sau đó thêm cảnh báo theo xu hướng và deploy canary."

### English

**Short answer:** The system got slow **gradually** after the deploy, not immediately, usually because **something accumulates over time** (a leak of memory/connections/threads, growing data or queues, a full disk), or because **Monday's load differs from the weekend's** (traffic, scheduled jobs), or a **time bomb** (token/certificate expiry, cache TTL, data growing past an index threshold). "Nobody touched the code" does not mean "nothing changed": **time, data and load all changed**. This is a diagnostic method, not run in this environment.

**1. Process**

1. **Limit the damage first:** if a rollback is safe and cheap (no irreversible migration), consider rolling back or turning off the new feature via a **feature flag** to restore service; also **preserve evidence** (heap dump, thread dump, logs, metrics) before restarting.
2. **Compare over time:** chart dashboards from **before the deploy until now**: latency, errors, CPU, heap, GC, DB connections, queue depth, disk usage, table sizes. A steadily rising line (heap, connection count, disk) often points straight at the cause.
3. **Look at what was actually deployed:** code diff, **configuration, environment variables, upgraded dependencies, DB migrations, feature flags, accompanying infrastructure changes**. The question: which change correlates with this symptom.
4. **Also look at things that change with time rather than code:** cron schedules, Monday traffic, new data.

**2. Suspects for "slows down gradually"**

- **Memory leak:** heap rising, GC getting more frequent and longer, eventually freeing almost nothing (thrashing) ([Finding a memory leak](#jvm-12) · [OOM](#jvm-oom-production) · [ThreadLocal](#jc-threadlocal-leak) · [GC pauses](#jvm-gc-pauses-g1-zgc)). An **unbounded** cache/map is a classic culprit ([A growing HashMap](#jc-hashmap-1m-degrading)).
- **Connection or thread leak:** DB/HTTP connections not returned, threads created that never end; the pool drains until every request waits ([Latency spikes](#prod-latency-spikes)).
- **Growing data:** tables crossing a threshold where the query plan changes (full scan, missing index, **stale statistics**), "unpaginated" queries returning ever more rows ([Slow query](#database-13) · [SQL optimisation](#db-query-optimization)). A migration/new feature writing more data than expected.
- **Accumulating queues/lag:** a Kafka consumer slower than the inflow so **lag grows** all weekend ([Kafka consumer](#kafka-consumer-crash-idempotent)); thread pool queues lengthening.
- **Full disk or logs:** newly enabled DEBUG logging, temp files, WAL/binlog; a full disk or slow I/O slows everything.
- **Monday load:** start-of-week traffic is higher than the weekend's; scheduled jobs/reports/ETL collide with peak hours; the cache went cold after a quiet weekend.
- **Time bombs:** cache/session TTLs, **expiring tokens/certificates/passwords**, third-party rate limits, quotas; time-zone/day-change triggering logic.
- **New configuration:** wrong thread/pool/timeout settings that only show under real load; autoscaling or resource limits different from the old version.
- **External dependencies:** another service also changed or slowed; not your fault but you need timeouts and circuit breakers ([Circuit breaker](#prod-circuit-breaker)).

**3. Working backwards when unclear**

Use bisection: with several changes, **turn off/roll back parts** (feature flags, configuration) and see whether the symptom disappears. Take a **heap histogram compared across two points in time**, a thread dump, the `EXPLAIN` of the heaviest query, and traces. See [First 10 minutes when production is slow](#troubleshoot-10min) · [Bottlenecks under load](#sd-bottleneck).

**4. Prevention**

- Deploy **gradually (canary)** and watch **trends over longer than a few minutes** (soak test); **do not deploy on Friday evening** without on-call cover and a rollback path.
- Dashboards and **trend-based alerts** (heap, connections, lag, disk growing abnormally), not just error thresholds.
- Bound caches/queues/connections explicitly; test for leaks in long-running tests.
- A **blameless postmortem** after incidents ([Describing a production incident](#behavioral-2)).

**5. A good answer**

"I preserve evidence and consider a rollback or flag-off to restore service first. Then I compare dashboards from before the deploy: a steadily rising heap, connection count, lag or disk usually reveals a leak or accumulation; I also check Monday load, scheduled jobs, data growth and anything expiring. After that I add trend alerts and canary deployments."

@@@ co-java-p20 | 20 câu phỏng vấn Java Backend vòng 1 (kịch bản production 2026) | company | java-backend,production,scenarios | guide
Bộ 20 câu được chia sẻ là **kịch bản production**, không phải lý thuyết: người hỏi muốn thấy **cách bạn chẩn đoán** (đo trước, giả thuyết, kiểm chứng) rồi mới đến cách sửa. Khung trả lời chung: **làm rõ triệu chứng, đo, nêu nguyên nhân khả dĩ theo mức xác suất, sửa gốc, phòng ngừa**. Nguồn là danh sách câu hỏi được chia sẻ, không kèm đáp án; các đáp án trong KB do mình biên soạn, đã chạy thử code Java/SQL trên JDK 21 và SQLite, còn cấu hình Spring/JPA theo tài liệu, **chưa chạy**.

### Core Java

- [ ] **1. HashMap 1 triệu phần tử, hiệu năng giảm:** [Nguyên nhân và cách xử lý](#jc-hashmap-1m-degrading) · [HashMap bên trong](#java-core-1) · [Va chạm](#jc-hashmap-collision) · [Mutable key](#jc-mutable-hashmap-key)
- [ ] **2. synchronized khắp nơi nên chậm:** [Tranh chấp khóa](#jc-synchronized-contention) · [synchronized và ReentrantLock](#jc-sync-vs-lock) · [volatile, synchronized, Atomic](#concurrency-14)
- [ ] **3. Double-checked locking và vì sao cần volatile:** [Singleton: DCL, holder, enum](#jc-singleton-patterns) · [Java Memory Model](#jc-jmm)
- [ ] **4. ThreadLocal gây rò rỉ bộ nhớ:** [ThreadLocal leak](#jc-threadlocal-leak) · [Thread safety](#jc-thread-safety)
- [ ] **5. wait() và sleep(), deadlock ở đâu:** [wait vs sleep](#jc-wait-vs-sleep) · [Deadlock](#concurrency-17)

### JVM và bộ nhớ

- [ ] **6. Chạy ổn 30 ngày rồi OutOfMemoryError, không đổi code:** [OOM trên production](#jvm-oom-production) · [Tìm memory leak](#jvm-12) · [Deploy xong chậm dần](#prod-slow-after-deploy) (gợi ý: rò rỉ tích lũy, dữ liệu tăng, cache không giới hạn)
- [ ] **7. GC mỗi 30 giây, đứng 2 giây:** [Chẩn đoán pause GC](#jvm-gc-pauses-g1-zgc) · [GC](#jvm-11)
- [ ] **8. G1 hay ZGC:** [G1 và ZGC trong cùng bài](#jvm-gc-pauses-g1-zgc)

### Spring Boot

- [ ] **9. @Transactional trên private method, vì sao im lặng không có tác dụng:** [Cơ chế proxy và các trường hợp không có tác dụng](#spring-3) · [Self-invocation](#sp-tx-self-invocation) (proxy chỉ chặn lời gọi từ bên ngoài tới method public)
- [ ] **10. Hai bean cùng kiểu, Spring chọn thế nào:** [@Primary, @Qualifier](#sp-primary-qualifier-conditional-circular)
- [ ] **11. @Async ném exception không ai bắt:** [Chuyện gì xảy ra](#sp-async-exceptions) · [Đồng bộ và bất đồng bộ](#sync-async-code)
- [ ] **12. Khởi động 45 giây:** [Chẩn đoán](#sp-startup-slow-diagnose) · [Khởi động nhanh](#sn-startup) · [Khởi động thế nào](#sp-boot-startup)

### Database và JPA

- [ ] **13. LazyInitializationException chỉ ở production:** [Vì sao dev ổn, prod lỗi](#jpa-lazy-prod-only) · [Lazy và eager](#jpa-17)
- [ ] **14. Truy vấn 100 dòng ổn, 1 triệu dòng 45 giây:** [Tối ưu truy vấn nạp nhiều dòng](#db-load-thousands-rows) · [N+1](#jpa-16) · [Tối ưu SQL](#db-query-optimization) · [Query chậm ở production](#database-13)
- [ ] **15. Hai transaction ghi đè nhau:** [Lost update](#jpa-lost-update) · [Optimistic và pessimistic](#database-14)

### System design và production

- [ ] **16. Thanh toán nhận hai lần cùng request:** [Idempotency](#microservices-5) · [Hệ thống thanh toán](#sd-payment-system) · [Đối soát](#fin-reconciliation)
- [ ] **17. Service B chết, A cứ retry:** [Circuit breaker](#prod-circuit-breaker) (cùng timeout, backoff có jitter, bulkhead; xem thêm [Circuit breaker mở quá lâu](#arch-cb-open))
- [ ] **18. Redis chạy mà DB vẫn 100%:** [Chẩn đoán](#cache-db-still-100) · [Penetration, breakdown, avalanche](#cache-problems)
- [ ] **19. Độ trễ 20 ms vọt lên 8 giây, không có lỗi:** [Latency spikes](#prod-latency-spikes) · [Điểm nghẽn khi tải tăng](#sd-bottleneck) · [10 phút đầu](#troubleshoot-10min)
- [ ] **20. Deploy thứ Sáu, thứ Hai chậm:** [Chậm dần sau deploy](#prod-slow-after-deploy)

### Cách trả lời kiểu "kịch bản production"

- Nói **giả thuyết và cách kiểm chứng** ("mình sẽ xem thread dump để biết có nhiều thread BLOCKED không"), không nhảy thẳng vào giải pháp.
- Phân biệt **triệu chứng và nguyên nhân gốc**; nói rõ **đo bằng công cụ nào** (log GC, thread dump, heap histogram, `EXPLAIN`, trace, metric pool).
- Nêu **cách phòng ngừa** (giới hạn, timeout, cảnh báo xu hướng, test tải) và **đánh đổi** của mỗi cách sửa.
- Có sẵn **một câu chuyện thật** từ Opswat hoặc DXC cho từng nhóm (chậm, rò rỉ, trùng lặp thanh toán) ([Kể về sự cố](#behavioral-2)).
