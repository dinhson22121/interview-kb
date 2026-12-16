@@@ c8-race-conditions | Race condition trong Java 8: read-modify-write, check-then-act và cách sửa đúng. / Race conditions in Java 8: read-modify-write, check-then-act, and the right fixes. | java | concurrency,race-condition,atomic,concurrenthashmap,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Race condition là khi kết quả phụ thuộc vào thứ tự chạy của các luồng. Code đúng khi chạy một luồng nhưng sai khi chạy nhiều luồng cùng lúc.

**Ví dụ đời thường:** hai người cùng nhìn bảng ghi "còn 1 vé", cùng nghĩ là còn, và cùng bán. Kết quả là bán 2 vé cho 1 chỗ.

**Thành phần (ba dạng hay gặp):**
- **Read-modify-write:** `count++` gồm đọc, cộng, ghi. Hai luồng cùng đọc 5, cùng ghi 6, mất một lần cộng.
- **Check-then-act:** `if (!map.containsKey(k)) map.put(k, v)`. Giữa lúc kiểm tra và lúc ghi, luồng khác đã chen vào.
- **Hành động phức hợp trên nhiều biến:** cập nhật `count` và `sum` riêng rẽ, luồng khác đọc thấy một cái đã đổi, một cái chưa.

**Nó chạy ra sao:** mỗi bước nhỏ có thể bị xen giữa bởi luồng khác. Dùng collection thread-safe không cứu được nếu bạn ghép nhiều lời gọi lại với nhau, vì mỗi lời gọi an toàn nhưng cả chuỗi thì không.

```java
// SAI: mất cập nhật
int count; count++;
// ĐÚNG
AtomicInteger a = new AtomicInteger(); a.incrementAndGet();
LongAdder adder = new LongAdder(); adder.increment();          // tốt khi tranh chấp cao

// SAI: check-then-act trên ConcurrentHashMap
if (!map.containsKey(k)) map.put(k, create());
// ĐÚNG: một thao tác nguyên tử
map.computeIfAbsent(k, key -> create());
map.merge(k, 1, Integer::sum);                                 // đếm
```

Đã chạy trên Java 8 (biên dịch `--release 8`): 8 luồng, mỗi luồng 100.000 lần `plain++` chỉ được 777.151/800.000. `AtomicInteger`, `LongAdder` và `merge` đều ra đúng 800.000. `computeIfAbsent` chỉ gọi hàm tạo đúng 1 lần.

**Ưu điểm của các cách sửa:** atomic class không khóa, nhanh khi tranh chấp thấp; `computeIfAbsent`/`merge` gom kiểm tra và ghi vào một thao tác.

**Nhược điểm:** atomic chỉ bảo vệ một biến; nhiều biến phải dùng khóa hoặc một object bất biến trong `AtomicReference` ([State bất biến trong AtomicReference](#i8-atomic-immutable-state)). Hàm trong `computeIfAbsent` phải ngắn và không được sửa chính map đó.

**Nên dùng khi nào:** bất kỳ biến dùng chung nào bị ghi bởi nhiều luồng. Câu hỏi đầu tiên luôn là "thao tác này có phải một bước không?". Xem thêm [Các cách làm thread-safe](#jc-thread-safety) và [CHM đếm thiếu](#jc-chm-null-lost-update).

### English

**What it is:** a race condition happens when the result depends on the order in which threads run. The code is correct on one thread and wrong on several.

**Everyday example:** two clerks both see "1 ticket left", both believe it, and both sell it. Two tickets are sold for one seat.

**Components (three common shapes):**
- **Read-modify-write:** `count++` is read, add, write. Two threads read 5, both write 6, one increment is lost.
- **Check-then-act:** `if (!map.containsKey(k)) map.put(k, v)`. Another thread slips in between the check and the write.
- **Compound actions on several variables:** updating `count` and `sum` separately lets another thread see one changed and the other not.

**How it runs:** every small step can be interleaved with another thread. A thread-safe collection does not help when you chain several calls, because each call is safe but the sequence is not.

```java
// WRONG: lost updates
int count; count++;
// RIGHT
AtomicInteger a = new AtomicInteger(); a.incrementAndGet();
LongAdder adder = new LongAdder(); adder.increment();          // good under heavy contention

// WRONG: check-then-act on a ConcurrentHashMap
if (!map.containsKey(k)) map.put(k, create());
// RIGHT: one atomic operation
map.computeIfAbsent(k, key -> create());
map.merge(k, 1, Integer::sum);                                 // counting
```

Run on Java 8 (compiled with `--release 8`): 8 threads doing 100,000 `plain++` each reached only 777,151/800,000. `AtomicInteger`, `LongAdder` and `merge` all gave exactly 800,000. `computeIfAbsent` called its factory exactly once.

**Pros of the fixes:** atomics avoid locks and are fast under low contention; `computeIfAbsent`/`merge` fuse the check and the write into one operation.

**Cons:** an atomic protects one variable only; several variables need a lock or an immutable object inside an `AtomicReference` ([Immutable state in AtomicReference](#i8-atomic-immutable-state)). The function passed to `computeIfAbsent` must be short and must not modify the same map.

**When to use:** any shared variable written by several threads. The first question is always "is this a single step?". See also [Ways to be thread-safe](#jc-thread-safety) and [CHM losing counts](#jc-chm-null-lost-update).

@@@ c8-cas-aba | CAS hoạt động thế nào? Vấn đề ABA, AtomicStampedReference, AtomicLong vs LongAdder. / How does CAS work? The ABA problem, AtomicStampedReference, AtomicLong vs LongAdder. | java | concurrency,cas,aba,atomic,longadder,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** CAS (compare-and-swap) là một lệnh CPU: "nếu giá trị hiện tại vẫn là A thì đổi thành B, nếu không thì báo thất bại". Các class `Atomic*` trong Java dựa trên lệnh này để cập nhật mà không cần khóa.

**Ví dụ đời thường:** bạn sửa một ô trong bảng tính chung với điều kiện "chỉ ghi nếu ô vẫn là 5". Nếu ai đó đã đổi, bạn đọc lại và thử lại.

**Thành phần:**
- `compareAndSet(expected, newValue)`: thao tác lõi.
- Vòng lặp thử lại: đọc, tính, CAS, thất bại thì lặp. `incrementAndGet`, `updateAndGet`, `accumulateAndGet` (Java 8) làm sẵn vòng này.
- `AtomicStampedReference`: thêm số phiên bản (stamp) để phát hiện ABA.
- `LongAdder` (Java 8): chia bộ đếm thành nhiều ô, mỗi luồng cộng vào ô riêng, `sum()` cộng lại.

**Nó chạy ra sao:**
```java
AtomicLong x = new AtomicLong();
long cur, next;
do { cur = x.get(); next = cur * 2 + 1; }
while (!x.compareAndSet(cur, next));        // thất bại thì đọc lại và thử lại
// Java 8 viết gọn:
x.updateAndGet(v -> v * 2 + 1);             // hàm phải không có tác dụng phụ, vì có thể chạy nhiều lần
```

**Vấn đề ABA:** luồng 1 đọc A. Luồng 2 đổi A thành B rồi lại về A. Luồng 1 CAS thấy vẫn là A nên thành công, dù trạng thái đã thay đổi ở giữa. Với số đếm thì vô hại; với stack hay danh sách liên kết không khóa thì có thể hỏng cấu trúc.
```java
AtomicStampedReference<String> ref = new AtomicStampedReference<>("A", 0);
int[] h = new int[1];
String v = ref.get(h); int stamp = h[0];
// ... luồng khác: A->B (stamp 1), B->A (stamp 2)
ref.compareAndSet(v, "C", stamp, stamp + 1);  // false: stamp đã đổi
```
Đã chạy trên Java 8: `AtomicReference` CAS thành công dù đã xảy ra A→B→A; `AtomicStampedReference` từ chối.

**AtomicLong vs LongAdder:** `AtomicLong` một ô, tranh chấp cao thì CAS thất bại liên tục. `LongAdder` phân tán nên nhanh hơn khi nhiều luồng ghi, nhưng `sum()` không phải ảnh chụp tức thời và không có `compareAndSet`.

**Ưu điểm:** không khóa, không deadlock, luồng không bị treo.

**Nhược điểm:** tranh chấp cao thì quay vòng tốn CPU; chỉ bảo vệ một biến; hàm trong `updateAndGet` có thể chạy nhiều lần.

**Nên dùng khi nào:** `AtomicInteger/Long` cho bộ đếm và cờ đọc-ghi; `LongAdder` cho metric ghi nhiều đọc ít; `AtomicStampedReference` khi tự viết cấu trúc không khóa.

### English

**What it is:** CAS (compare-and-swap) is a CPU instruction: "if the current value is still A, set it to B, otherwise report failure". Java's `Atomic*` classes use it to update without locks.

**Everyday example:** you edit a cell in a shared spreadsheet on the condition "only write if it still says 5". If someone changed it, you reread and try again.

**Components:**
- `compareAndSet(expected, newValue)`: the core operation.
- The retry loop: read, compute, CAS, repeat on failure. `incrementAndGet`, `updateAndGet` and `accumulateAndGet` (Java 8) contain this loop.
- `AtomicStampedReference`: adds a version stamp to detect ABA.
- `LongAdder` (Java 8): splits the counter into cells; each thread adds to its own cell and `sum()` adds them up.

**How it runs:**
```java
AtomicLong x = new AtomicLong();
long cur, next;
do { cur = x.get(); next = cur * 2 + 1; }
while (!x.compareAndSet(cur, next));        // on failure, reread and retry
// Java 8 shorthand:
x.updateAndGet(v -> v * 2 + 1);             // the function must be side-effect free; it may run several times
```

**The ABA problem:** thread 1 reads A. Thread 2 changes A to B and back to A. Thread 1's CAS sees A and succeeds, although the state changed in between. Harmless for a counter; it can corrupt a lock-free stack or linked list.
```java
AtomicStampedReference<String> ref = new AtomicStampedReference<>("A", 0);
int[] h = new int[1];
String v = ref.get(h); int stamp = h[0];
// ... another thread: A->B (stamp 1), B->A (stamp 2)
ref.compareAndSet(v, "C", stamp, stamp + 1);  // false: the stamp changed
```
Run on Java 8: the plain `AtomicReference` CAS succeeded after A→B→A; `AtomicStampedReference` rejected it.

**AtomicLong vs LongAdder:** `AtomicLong` is one cell, so heavy contention makes CAS fail repeatedly. `LongAdder` spreads writes, so it is faster with many writers, but `sum()` is not an instant snapshot and there is no `compareAndSet`.

**Pros:** no locks, no deadlock, threads never block.

**Cons:** heavy contention wastes CPU in retries; protects one variable only; the function in `updateAndGet` may run more than once.

**When to use:** `AtomicInteger/Long` for counters and flags; `LongAdder` for write-heavy metrics; `AtomicStampedReference` when building your own lock-free structure.

@@@ c8-synchronizers | CountDownLatch, CyclicBarrier, Semaphore khác nhau thế nào? Khi nào dùng cái nào? / CountDownLatch vs CyclicBarrier vs Semaphore: how do they differ and when do you use each? | java | concurrency,countdownlatch,cyclicbarrier,semaphore,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Ba công cụ phối hợp luồng trong `java.util.concurrent`, giúp các luồng chờ nhau hoặc giới hạn số luồng được làm một việc cùng lúc.

**Ví dụ đời thường:**
- **CountDownLatch:** tàu chỉ chạy khi đủ 5 hành khách lên. Đếm ngược về 0 là chạy, và không đếm lại.
- **CyclicBarrier:** nhóm 4 người hẹn ở điểm tập kết; ai đến trước chờ, đủ 4 thì cùng đi tiếp, và điểm tập kết dùng lại được cho chặng sau.
- **Semaphore:** bãi xe có 3 chỗ; xe thứ 4 phải chờ có xe ra.

**Thành phần:**
- `CountDownLatch(n)`: `countDown()`, `await()`. Dùng một lần.
- `CyclicBarrier(n, action)`: `await()`; khi đủ n luồng thì chạy `action` và mở cổng. Dùng lại được. Nếu một luồng bị ngắt hay timeout, barrier bị "vỡ" (`BrokenBarrierException`).
- `Semaphore(permits)`: `acquire()`, `release()`, `tryAcquire(timeout)`.

**Nó chạy ra sao:**
```java
// Latch: chờ N việc xong
CountDownLatch done = new CountDownLatch(tasks.size());
tasks.forEach(t -> pool.submit(() -> { try { t.run(); } finally { done.countDown(); } }));
done.await(5, TimeUnit.SECONDS);

// Semaphore: tối đa 3 lời gọi đồng thời tới API đối tác
Semaphore sem = new Semaphore(3);
sem.acquire();
try { callPartner(); } finally { sem.release(); }   // release trong finally
```
Đã chạy trên Java 8: 30 tác vụ qua `Semaphore(3)` trên pool 10 luồng, số đồng thời tối đa đo được là 3. `CyclicBarrier(4)`: cả 4 luồng sau barrier đều thấy đủ 4 lượt đến.

**Ưu điểm:** rõ ý nghĩa hơn `wait/notify`, đã kiểm chứng, có timeout.

**Nhược điểm:** latch không tái dùng; quên `countDown` trong `finally` làm `await` treo; quên `release` làm cạn permit; barrier vỡ khi một luồng lỗi.

**Nên dùng khi nào:** latch để chờ khởi động hoặc chờ nhóm việc xong (và làm "cổng xuất phát" trong test); barrier cho tính toán theo pha; semaphore để giới hạn truy cập tài nguyên (kết nối, API bên ngoài). Java 7+ còn có `Phaser` cho số bên tham gia thay đổi.

### English

**What it is:** three coordination tools in `java.util.concurrent` that let threads wait for each other or limit how many threads do something at once.

**Everyday example:**
- **CountDownLatch:** the bus leaves once 5 passengers board. It counts down to zero and never resets.
- **CyclicBarrier:** a group of 4 meets at a checkpoint; early arrivals wait, and when all 4 are there they continue. The checkpoint is reused for the next leg.
- **Semaphore:** a car park with 3 spaces; the fourth car waits until one leaves.

**Components:**
- `CountDownLatch(n)`: `countDown()`, `await()`. Single use.
- `CyclicBarrier(n, action)`: `await()`; when n threads arrive it runs `action` and opens. Reusable. If one thread is interrupted or times out, the barrier breaks (`BrokenBarrierException`).
- `Semaphore(permits)`: `acquire()`, `release()`, `tryAcquire(timeout)`.

**How it runs:**
```java
// Latch: wait for N tasks
CountDownLatch done = new CountDownLatch(tasks.size());
tasks.forEach(t -> pool.submit(() -> { try { t.run(); } finally { done.countDown(); } }));
done.await(5, TimeUnit.SECONDS);

// Semaphore: at most 3 concurrent calls to a partner API
Semaphore sem = new Semaphore(3);
sem.acquire();
try { callPartner(); } finally { sem.release(); }   // release in finally
```
Run on Java 8: 30 tasks through `Semaphore(3)` on a 10-thread pool reached a measured maximum concurrency of 3. With `CyclicBarrier(4)`, all 4 threads saw 4 arrivals after the barrier.

**Pros:** clearer than `wait/notify`, well tested, timeouts available.

**Cons:** a latch cannot be reused; forgetting `countDown` in `finally` makes `await` hang; forgetting `release` drains permits; a barrier breaks when one party fails.

**When to use:** a latch to wait for startup or a batch of work (and as a "starting gate" in tests); a barrier for phased computation; a semaphore to limit access to a resource (connections, an external API). Java 7+ also has `Phaser` for a changing number of parties.

@@@ c8-rw-stamped-lock | ReentrantReadWriteLock và StampedLock: khi nào hơn synchronized? / ReentrantReadWriteLock and StampedLock: when are they better than synchronized? | java | concurrency,readwritelock,stampedlock,lock,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Khóa đọc-ghi cho phép **nhiều luồng đọc cùng lúc**, nhưng khi ghi thì chỉ một luồng và không ai được đọc. `StampedLock` (Java 8) thêm chế độ **đọc lạc quan** không cần khóa.

**Ví dụ đời thường:** bảng thông báo. Nhiều người đứng đọc cùng lúc được. Khi có người dán thông báo mới, mọi người tạm lùi ra.

**Thành phần:**
- `ReentrantReadWriteLock`: `readLock()`, `writeLock()`, có thể chọn fair. Reentrant.
- `StampedLock`: `readLock()`, `writeLock()`, `tryOptimisticRead()` trả về stamp, `validate(stamp)` kiểm tra có ai ghi xen vào không. **Không reentrant**, không hỗ trợ `Condition`.

**Nó chạy ra sao:**
```java
private final ReadWriteLock rw = new ReentrantReadWriteLock();
private final Map<String, Rate> cache = new HashMap<>();

Rate get(String k) {
    rw.readLock().lock();
    try { return cache.get(k); } finally { rw.readLock().unlock(); }
}
void put(String k, Rate r) {
    rw.writeLock().lock();
    try { cache.put(k, r); } finally { rw.writeLock().unlock(); }
}

// StampedLock đọc lạc quan
private final StampedLock sl = new StampedLock();
private double x, y;
double distance() {
    long s = sl.tryOptimisticRead();
    double cx = x, cy = y;                  // đọc vào biến cục bộ
    if (!sl.validate(s)) {                  // có ghi xen vào: đọc lại với khóa thật
        s = sl.readLock();
        try { cx = x; cy = y; } finally { sl.unlockRead(s); }
    }
    return Math.sqrt(cx * cx + cy * cy);
}
```
Đã chạy trên Java 8: khi đang giữ read lock, luồng khác vẫn lấy được read lock nhưng không lấy được write lock; stamp lạc quan bị `validate` từ chối sau một lần ghi.

**Ưu điểm:** tăng song song khi đọc nhiều hơn ghi rất nhiều; đọc lạc quan gần như không tốn gì.

**Nhược điểm:** phức tạp hơn `synchronized`; khi ghi thường xuyên thì chậm hơn cả khóa thường; không thể nâng read lock lên write lock trong `ReentrantReadWriteLock` (sẽ tự deadlock); `StampedLock` không reentrant và dễ dùng sai.

**Nên dùng khi nào:** cache hoặc cấu hình đọc rất nhiều, ghi hiếm, và phần đọc đủ lâu để đáng chia sẻ. Nếu chỉ là một map, `ConcurrentHashMap` thường tốt hơn. Đo trước khi chọn. Xem thêm [synchronized vs ReentrantLock](#jc-sync-vs-lock).

### English

**What it is:** a read-write lock lets **many threads read at once**, but a writer gets exclusive access and blocks readers. `StampedLock` (Java 8) adds an **optimistic read** mode that takes no lock.

**Everyday example:** a notice board. Many people can read at the same time. When someone pins a new notice, everyone steps back for a moment.

**Components:**
- `ReentrantReadWriteLock`: `readLock()`, `writeLock()`, optional fairness. Reentrant.
- `StampedLock`: `readLock()`, `writeLock()`, `tryOptimisticRead()` returns a stamp, and `validate(stamp)` checks whether a write happened since. **Not reentrant**, no `Condition` support.

**How it runs:**
```java
private final ReadWriteLock rw = new ReentrantReadWriteLock();
private final Map<String, Rate> cache = new HashMap<>();

Rate get(String k) {
    rw.readLock().lock();
    try { return cache.get(k); } finally { rw.readLock().unlock(); }
}
void put(String k, Rate r) {
    rw.writeLock().lock();
    try { cache.put(k, r); } finally { rw.writeLock().unlock(); }
}

// StampedLock optimistic read
private final StampedLock sl = new StampedLock();
private double x, y;
double distance() {
    long s = sl.tryOptimisticRead();
    double cx = x, cy = y;                  // copy into locals
    if (!sl.validate(s)) {                  // a write happened: reread under a real lock
        s = sl.readLock();
        try { cx = x; cy = y; } finally { sl.unlockRead(s); }
    }
    return Math.sqrt(cx * cx + cy * cy);
}
```
Run on Java 8: while a read lock was held, another thread could take a read lock but not the write lock; an optimistic stamp failed `validate` after one write.

**Pros:** more parallelism when reads vastly outnumber writes; optimistic reads cost almost nothing.

**Cons:** more complex than `synchronized`; with frequent writes it is slower than a plain lock; upgrading a read lock to a write lock in `ReentrantReadWriteLock` deadlocks the thread; `StampedLock` is not reentrant and easy to misuse.

**When to use:** read-mostly caches or configuration where reads are long enough to be worth sharing. For a plain map, `ConcurrentHashMap` is usually better. Measure before choosing. See also [synchronized vs ReentrantLock](#jc-sync-vs-lock).

@@@ c8-completablefuture | CompletableFuture trong Java 8: thenApply vs thenCompose, xử lý lỗi, allOf, timeout không có orTimeout. / CompletableFuture in Java 8: thenApply vs thenCompose, error handling, allOf, and timeouts without orTimeout. | java | concurrency,completablefuture,async,timeout,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** `CompletableFuture` là một "phiếu hẹn" cho kết quả sẽ có sau, và cho phép nối các bước xử lý tiếp theo mà không chặn luồng.

**Ví dụ đời thường:** gọi món ở quán, nhận thẻ rung. Bạn dặn trước "khi có món thì mang ra bàn, nếu hết món thì đổi món khác". Bạn không phải đứng chờ ở quầy.

**Thành phần:**
- Khởi động: `supplyAsync(supplier, executor)`, `runAsync`.
- Biến đổi: `thenApply` (hàm trả về giá trị), `thenCompose` (hàm trả về một future khác, làm phẳng), `thenCombine` (gộp hai future độc lập), `thenAccept`.
- Lỗi: `exceptionally`, `handle`, `whenComplete`.
- Gom: `allOf`, `anyOf`, `applyToEither`.
- Lấy kết quả: `join()` (ném `CompletionException`), `get()` (ném checked exception).

**Nó chạy ra sao:**
```java
ExecutorService io = Executors.newFixedThreadPool(16);   // pool riêng cho I/O

CompletableFuture<User> user = CompletableFuture.supplyAsync(() -> userApi.get(id), io);
CompletableFuture<Order> order = user.thenCompose(u -> CompletableFuture.supplyAsync(() -> orderApi.latest(u), io));
CompletableFuture<Price> price = CompletableFuture.supplyAsync(() -> priceApi.get(sku), io);

CompletableFuture<Summary> s = order.thenCombine(price, Summary::new)
        .exceptionally(e -> Summary.empty());            // e thường là CompletionException bọc lỗi thật
```

**Timeout trong Java 8:** `orTimeout` và `completeOnTimeout` chỉ có từ Java 9. Với Java 8, dùng một scheduler để tạo một future thất bại sau N ms, rồi `applyToEither`:
```java
static final ScheduledExecutorService SCHED = Executors.newScheduledThreadPool(1);
static <T> CompletableFuture<T> within(CompletableFuture<T> f, long ms) {
    CompletableFuture<T> timeout = new CompletableFuture<>();
    SCHED.schedule(() -> timeout.completeExceptionally(new TimeoutException()), ms, TimeUnit.MILLISECONDS);
    return f.applyToEither(timeout, x -> x);
}
```
Lưu ý: cách này không hủy tác vụ gốc, nó vẫn chạy tới khi xong. `cancel(true)` trên `CompletableFuture` cũng không ngắt luồng.

**Gom danh sách:**
```java
List<CompletableFuture<Integer>> fs = ...;
CompletableFuture<List<Integer>> all = CompletableFuture.allOf(fs.toArray(new CompletableFuture[0]))
        .thenApply(v -> fs.stream().map(CompletableFuture::join).collect(Collectors.toList()));
```
Đã chạy trên Java 8: `thenApply` trả về future lồng, `thenCompose` làm phẳng; `handle` nhận `CompletionException` có cause là lỗi gốc; `allOf` gom đúng `[0, 1, 4, 9, 16]`; hàm `within` trả về fallback khi tác vụ chậm 500 ms gặp timeout 50 ms.

**Ưu điểm:** gọi song song, nối bước rõ ràng, xử lý lỗi theo chuỗi.

**Nhược điểm:** không truyền executor thì dùng `ForkJoinPool.commonPool()`, có ít luồng (số core − 1) và dùng chung toàn JVM, nên I/O chặn sẽ làm nghẽn cả parallel stream; lỗi bị bọc trong `CompletionException`; không có hủy thật; stack trace khó đọc.

**Nên dùng khi nào:** gọi nhiều dịch vụ độc lập rồi gộp kết quả. Luôn truyền executor riêng có giới hạn, luôn có timeout, luôn có nhánh xử lý lỗi. Xem thêm [Gọi song song](#concurrency-18).

### English

**What it is:** `CompletableFuture` is a "receipt" for a result that arrives later, and it lets you chain the next steps without blocking a thread.

**Everyday example:** you order at a café and get a buzzer. You leave instructions: "bring it to my table when ready; if it is sold out, swap it". You do not stand waiting at the counter.

**Components:**
- Start: `supplyAsync(supplier, executor)`, `runAsync`.
- Transform: `thenApply` (function returns a value), `thenCompose` (function returns another future, flattened), `thenCombine` (merge two independent futures), `thenAccept`.
- Errors: `exceptionally`, `handle`, `whenComplete`.
- Gather: `allOf`, `anyOf`, `applyToEither`.
- Get the result: `join()` (throws `CompletionException`), `get()` (throws checked exceptions).

**How it runs:**
```java
ExecutorService io = Executors.newFixedThreadPool(16);   // dedicated I/O pool

CompletableFuture<User> user = CompletableFuture.supplyAsync(() -> userApi.get(id), io);
CompletableFuture<Order> order = user.thenCompose(u -> CompletableFuture.supplyAsync(() -> orderApi.latest(u), io));
CompletableFuture<Price> price = CompletableFuture.supplyAsync(() -> priceApi.get(sku), io);

CompletableFuture<Summary> s = order.thenCombine(price, Summary::new)
        .exceptionally(e -> Summary.empty());            // e is usually a CompletionException wrapping the real error
```

**Timeouts in Java 8:** `orTimeout` and `completeOnTimeout` arrived in Java 9. On Java 8, use a scheduler to fail a second future after N ms, then `applyToEither`:
```java
static final ScheduledExecutorService SCHED = Executors.newScheduledThreadPool(1);
static <T> CompletableFuture<T> within(CompletableFuture<T> f, long ms) {
    CompletableFuture<T> timeout = new CompletableFuture<>();
    SCHED.schedule(() -> timeout.completeExceptionally(new TimeoutException()), ms, TimeUnit.MILLISECONDS);
    return f.applyToEither(timeout, x -> x);
}
```
Note: this does not cancel the original task, which keeps running. `cancel(true)` on a `CompletableFuture` does not interrupt the thread either.

**Gathering a list:**
```java
List<CompletableFuture<Integer>> fs = ...;
CompletableFuture<List<Integer>> all = CompletableFuture.allOf(fs.toArray(new CompletableFuture[0]))
        .thenApply(v -> fs.stream().map(CompletableFuture::join).collect(Collectors.toList()));
```
Run on Java 8: `thenApply` produced a nested future and `thenCompose` flattened it; `handle` received a `CompletionException` whose cause was the original error; `allOf` gathered exactly `[0, 1, 4, 9, 16]`; `within` returned the fallback when a 500 ms task hit a 50 ms timeout.

**Pros:** parallel calls, clear chaining, error handling along the chain.

**Cons:** without an executor it uses `ForkJoinPool.commonPool()`, which has few threads (cores − 1) shared by the whole JVM, so blocking I/O there starves parallel streams too; errors are wrapped in `CompletionException`; there is no real cancellation; stack traces are hard to read.

**When to use:** calling several independent services and merging results. Always pass a bounded executor of your own, always add a timeout, always add an error branch. See also [Parallel remote calls](#concurrency-18).

@@@ c8-concurrent-collections | Fail-fast và fail-safe iterator; CopyOnWriteArrayList, ConcurrentLinkedQueue, ConcurrentSkipListMap dùng khi nào? / Fail-fast vs fail-safe iterators; when to use CopyOnWriteArrayList, ConcurrentLinkedQueue, ConcurrentSkipListMap? | java | concurrency,collections,copyonwrite,concurrentmodificationexception,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Collection đồng thời là các collection cho phép nhiều luồng dùng cùng lúc mà không cần khóa bên ngoài. Chúng khác collection thường ở cách iterator phản ứng khi collection bị sửa.

**Ví dụ đời thường:**
- **Fail-fast:** bạn đang đếm hàng trên kệ, ai đó thêm hàng vào. Bạn dừng lại và báo "đếm sai rồi".
- **Fail-safe (snapshot):** bạn chụp ảnh kệ rồi đếm theo ảnh. Hàng thêm sau không ảnh hưởng lần đếm này.

**Thành phần:**
- **Fail-fast:** `ArrayList`, `HashMap`... ném `ConcurrentModificationException` khi bị sửa trong lúc duyệt (kể cả trong cùng một luồng). Đây là cơ chế phát hiện lỗi nỗ lực tốt nhất, không phải đảm bảo.
- **`CopyOnWriteArrayList/Set`:** mỗi lần ghi copy toàn bộ mảng; iterator duyệt bản chụp.
- **`ConcurrentHashMap`:** iterator "weakly consistent", không ném CME, có thể thấy hoặc không thấy thay đổi mới.
- **`ConcurrentLinkedQueue/Deque`:** hàng đợi không khóa, không chặn.
- **`ConcurrentSkipListMap/Set`:** map có sắp xếp, đồng thời (thay cho `TreeMap`).
- **`BlockingQueue`:** cho producer-consumer ([BlockingQueue](#jc-blocking-queues)).

**Nó chạy ra sao:**
```java
List<Integer> al = new ArrayList<>(Arrays.asList(1, 2, 3));
for (Integer i : al) if (i == 1) al.add(4);          // ConcurrentModificationException

List<Integer> cow = new CopyOnWriteArrayList<>(Arrays.asList(1, 2, 3));
for (Integer i : cow) if (i == 1) cow.add(4);        // duyệt 3 phần tử của bản chụp, list thành 4

al.removeIf(i -> i % 2 == 0);                        // Java 8: xóa an toàn khi cần lọc
```
Đã chạy trên Java 8: `ArrayList` ném CME; `CopyOnWriteArrayList` duyệt đúng 3 phần tử và list có 4 phần tử sau đó.

**Ưu điểm:** không phải tự khóa; iterator không ném lỗi; `CopyOnWrite` đọc cực nhanh.

**Nhược điểm:** `CopyOnWrite` ghi rất tốn (copy cả mảng) nên không hợp với list lớn ghi thường xuyên; iterator snapshot có thể thấy dữ liệu cũ; `size()` của collection đồng thời chỉ là xấp xỉ khi đang có ghi.

**Nên dùng khi nào:** `CopyOnWriteArrayList` cho danh sách listener hoặc cấu hình đọc nhiều ghi hiếm; `ConcurrentLinkedQueue` cho hàng đợi không chặn; `ConcurrentSkipListMap` khi cần thứ tự; `Collections.synchronizedList` chỉ khi tải thấp, và nhớ khóa khi duyệt.

### English

**What it is:** concurrent collections let several threads use them at once without external locking. They differ from ordinary collections in how their iterators react when the collection changes.

**Everyday example:**
- **Fail-fast:** you are counting items on a shelf and someone adds one. You stop and say "my count is wrong".
- **Fail-safe (snapshot):** you photograph the shelf and count from the photo. Items added later do not affect this count.

**Components:**
- **Fail-fast:** `ArrayList`, `HashMap` and friends throw `ConcurrentModificationException` when modified during iteration (even from the same thread). It is best-effort detection, not a guarantee.
- **`CopyOnWriteArrayList/Set`:** every write copies the whole array; iterators walk a snapshot.
- **`ConcurrentHashMap`:** weakly consistent iterators, no CME, may or may not see recent changes.
- **`ConcurrentLinkedQueue/Deque`:** lock-free, non-blocking queues.
- **`ConcurrentSkipListMap/Set`:** sorted concurrent maps (instead of `TreeMap`).
- **`BlockingQueue`:** for producer-consumer ([BlockingQueue](#jc-blocking-queues)).

**How it runs:**
```java
List<Integer> al = new ArrayList<>(Arrays.asList(1, 2, 3));
for (Integer i : al) if (i == 1) al.add(4);          // ConcurrentModificationException

List<Integer> cow = new CopyOnWriteArrayList<>(Arrays.asList(1, 2, 3));
for (Integer i : cow) if (i == 1) cow.add(4);        // iterates the 3-element snapshot; list becomes 4

al.removeIf(i -> i % 2 == 0);                        // Java 8: safe filtering removal
```
Run on Java 8: `ArrayList` threw CME; `CopyOnWriteArrayList` iterated exactly 3 elements and had 4 afterwards.

**Pros:** no manual locking; iterators do not throw; `CopyOnWrite` reads are very fast.

**Cons:** `CopyOnWrite` writes are expensive (full copy), so it is a poor fit for large, frequently written lists; snapshot iterators can see stale data; `size()` of a concurrent collection is approximate while writes are happening.

**When to use:** `CopyOnWriteArrayList` for listener lists or read-mostly configuration; `ConcurrentLinkedQueue` for a non-blocking queue; `ConcurrentSkipListMap` when order matters; `Collections.synchronizedList` only under low load, and lock it while iterating.

@@@ c8-interrupt-shutdown | Xử lý InterruptedException đúng cách và tắt ExecutorService an toàn. / Handling InterruptedException correctly and shutting down an ExecutorService safely. | java | concurrency,interrupt,executor,shutdown,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Interrupt là cách Java "nhờ" một luồng dừng lại. Đó là yêu cầu hợp tác, không phải lệnh giết: luồng phải tự kiểm tra và tự dừng.

**Ví dụ đời thường:** quản lý gõ cửa bảo "hết giờ, thu dọn đi". Nhân viên nghe thấy thì dọn và về. Nếu nhân viên đeo tai nghe và không bao giờ kiểm tra, họ cứ làm tiếp.

**Thành phần:**
- `thread.interrupt()`: bật cờ interrupt.
- `Thread.currentThread().isInterrupted()`: đọc cờ. `Thread.interrupted()` đọc và **xóa** cờ.
- Các method chặn (`sleep`, `wait`, `join`, `BlockingQueue.take`, `Future.get`) ném `InterruptedException` và **xóa cờ**.
- `ExecutorService.shutdown()` (không nhận việc mới, làm nốt việc cũ), `shutdownNow()` (interrupt các luồng, trả về việc chưa chạy), `awaitTermination`.

**Nó chạy ra sao:**
```java
// SAI: nuốt interrupt, người gọi không bao giờ biết
try { Thread.sleep(1000); } catch (InterruptedException e) { }

// ĐÚNG: khôi phục cờ (hoặc ném tiếp)
try { Thread.sleep(1000); }
catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;                                       // hoặc throw new RuntimeException(e)
}

// Vòng lặp hợp tác
while (!Thread.currentThread().isInterrupted()) { doChunk(); }

// Tắt pool đúng cách
pool.shutdown();
try {
    if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
        pool.shutdownNow();
        pool.awaitTermination(10, TimeUnit.SECONDS);
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
```
Đã chạy trên Java 8: luồng đang `sleep(10_000)` bị interrupt thì thoát ngay và cờ được khôi phục; vòng lặp kiểm tra cờ dừng sau `shutdownNow()`.

**Ưu điểm:** dừng có kiểm soát, không để dữ liệu dở dang như `Thread.stop()` (đã deprecated).

**Nhược điểm:** code không kiểm tra cờ hoặc bị chặn ở I/O socket cổ điển sẽ không dừng; nuốt `InterruptedException` làm pool không tắt được.

**Nên dùng khi nào:** mọi tác vụ dài hoặc có chặn. Không bao giờ catch rỗng `InterruptedException`. Với Spring, đăng ký pool là bean để Spring tự gọi shutdown khi app tắt.

### English

**What it is:** interruption is how Java asks a thread to stop. It is a cooperative request, not a kill: the thread must check and stop itself.

**Everyday example:** the manager knocks and says "time's up, pack up". An employee who hears it tidies up and leaves. One wearing headphones who never checks keeps working.

**Components:**
- `thread.interrupt()`: sets the interrupt flag.
- `Thread.currentThread().isInterrupted()`: reads the flag. `Thread.interrupted()` reads and **clears** it.
- Blocking methods (`sleep`, `wait`, `join`, `BlockingQueue.take`, `Future.get`) throw `InterruptedException` and **clear the flag**.
- `ExecutorService.shutdown()` (no new tasks, finish existing ones), `shutdownNow()` (interrupt workers, return queued tasks), `awaitTermination`.

**How it runs:**
```java
// WRONG: swallows the interrupt; the caller never finds out
try { Thread.sleep(1000); } catch (InterruptedException e) { }

// RIGHT: restore the flag (or rethrow)
try { Thread.sleep(1000); }
catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;                                       // or throw new RuntimeException(e)
}

// Cooperative loop
while (!Thread.currentThread().isInterrupted()) { doChunk(); }

// Proper pool shutdown
pool.shutdown();
try {
    if (!pool.awaitTermination(30, TimeUnit.SECONDS)) {
        pool.shutdownNow();
        pool.awaitTermination(10, TimeUnit.SECONDS);
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
```
Run on Java 8: a thread in `sleep(10_000)` exited immediately on interrupt with the flag restored; a loop checking the flag stopped after `shutdownNow()`.

**Pros:** controlled stopping, without leaving half-updated data as `Thread.stop()` (deprecated) does.

**Cons:** code that never checks the flag, or blocks in classic socket I/O, will not stop; swallowing `InterruptedException` keeps a pool from shutting down.

**When to use:** every long or blocking task. Never write an empty catch for `InterruptedException`. In Spring, register pools as beans so Spring shuts them down with the application.

@@@ c8-parallel-stream-pitfalls | Parallel stream trong Java 8: khi nào nhanh, khi nào sai, khi nào chậm? / Parallel streams in Java 8: when are they fast, wrong, or slow? | java | concurrency,parallel-stream,forkjoin,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** `parallelStream()` chia dữ liệu thành nhiều phần và xử lý song song trên `ForkJoinPool.commonPool()`.

**Ví dụ đời thường:** chia một chồng bài kiểm tra cho 4 giáo viên chấm. Nhanh nếu mỗi bài chấm lâu và giáo viên không cần trao đổi. Chậm nếu chỉ có 10 bài, và sai nếu cả 4 cùng ghi điểm vào một cuốn sổ không ai giữ trật tự.

**Thành phần:** spliterator (chia dữ liệu), common pool (số luồng = số core − 1), collector (gộp kết quả an toàn).

**Nó chạy ra sao và sai ở đâu:**
```java
// SAI: ghi vào ArrayList chung từ nhiều luồng
List<Integer> out = new ArrayList<>();
IntStream.range(0, 10_000).parallel().forEach(out::add);   // mất phần tử hoặc ArrayIndexOutOfBoundsException

// ĐÚNG: để collector gộp
List<Integer> ok = IntStream.range(0, 10_000).parallel().boxed().collect(Collectors.toList());
```
Đã chạy trên Java 8: `forEach` vào `ArrayList` chung bị hỏng 12/20 lần chạy (thiếu phần tử hoặc exception); `collect` luôn đủ 10.000 và giữ đúng thứ tự.

**Những bẫy khác:**
- I/O chặn trong parallel stream làm nghẽn common pool, ảnh hưởng cả `CompletableFuture` không truyền executor.
- `forEach` không giữ thứ tự; cần thứ tự thì dùng `forEachOrdered` (mất bớt lợi ích).
- Nguồn chia kém (`LinkedList`, `Stream.iterate`) hoặc dữ liệu nhỏ thì chậm hơn tuần tự.
- `reduce` với identity sai hoặc phép toán không kết hợp cho kết quả sai.

**Ưu điểm:** tăng tốc dễ dàng cho tác vụ CPU-bound trên dữ liệu lớn chia đều được.

**Nhược điểm:** pool dùng chung toàn JVM; khó dự đoán; dễ sai nếu có tác dụng phụ.

**Nên dùng khi nào:** dữ liệu lớn (hàng chục nghìn phần tử trở lên), mỗi phần tử tính nặng, không có trạng thái chung, nguồn là `ArrayList` hoặc mảng. Luôn đo trước. Trong service web thường không nên dùng. Xem thêm [Fork/Join](#jc-forkjoin).

### English

**What it is:** `parallelStream()` splits the data and processes the parts in parallel on `ForkJoinPool.commonPool()`.

**Everyday example:** splitting a pile of exams among 4 teachers. Fast if each exam takes long and teachers need not talk. Slow if there are only 10 exams, and wrong if all 4 write scores into one notebook with nobody keeping order.

**Components:** a spliterator (splits the data), the common pool (threads = cores − 1), and a collector (combines results safely).

**How it runs and where it goes wrong:**
```java
// WRONG: writing to a shared ArrayList from many threads
List<Integer> out = new ArrayList<>();
IntStream.range(0, 10_000).parallel().forEach(out::add);   // lost elements or ArrayIndexOutOfBoundsException

// RIGHT: let the collector combine
List<Integer> ok = IntStream.range(0, 10_000).parallel().boxed().collect(Collectors.toList());
```
Run on Java 8: `forEach` into a shared `ArrayList` broke in 12 of 20 runs (missing elements or an exception); `collect` always produced all 10,000 in order.

**Other traps:**
- Blocking I/O inside a parallel stream starves the common pool, which also affects `CompletableFuture` calls without an executor.
- `forEach` does not keep order; use `forEachOrdered` if needed (losing some benefit).
- Sources that split poorly (`LinkedList`, `Stream.iterate`) or small data are slower than sequential.
- `reduce` with a wrong identity or a non-associative operation gives wrong results.

**Pros:** an easy speed-up for CPU-bound work on large, evenly splittable data.

**Cons:** the pool is shared JVM-wide; behaviour is hard to predict; side effects make it wrong.

**When to use:** large data (tens of thousands of elements or more), heavy per-element work, no shared state, an `ArrayList` or array source. Always measure. Usually avoid it inside web services. See also [Fork/Join](#jc-forkjoin).

@@@ c8-safe-publication | Safe publication là gì? Vì sao final field quan trọng và "this escape" nguy hiểm thế nào? / What is safe publication? Why do final fields matter, and why is "this escape" dangerous? | java | concurrency,jmm,safe-publication,final,immutable,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Safe publication là cách đưa một object cho luồng khác sao cho luồng đó thấy object **đã khởi tạo xong**. Nếu publish không an toàn, luồng khác có thể thấy tham chiếu tới object nhưng các trường vẫn là giá trị mặc định (0, null).

**Ví dụ đời thường:** bạn đưa chìa khóa phòng cho khách trước khi dọn phòng xong. Khách vào thấy phòng bừa bộn, dù bạn "định" dọn rồi mới đưa.

**Thành phần (các cách publish an toàn theo Java Memory Model):**
- Gán vào trường `final` trong constructor: JMM đảm bảo luồng khác thấy giá trị đã gán sau khi constructor xong (nếu `this` không bị lộ ra trong constructor).
- Gán vào trường `volatile` hoặc `AtomicReference`.
- Gán trong khối `synchronized` (và đọc cũng trong khối cùng khóa).
- Đưa vào collection thread-safe (`ConcurrentHashMap`, `BlockingQueue`).
- Khởi tạo trong static initializer.

**Nó chạy ra sao:**
```java
// KHÔNG an toàn: trường thường, publish qua trường thường
class Holder { int n; Holder(int n) { this.n = n; } }
static Holder shared;                    // luồng khác có thể thấy shared != null nhưng n == 0

// AN TOÀN
class Holder { final int n; Holder(int n) { this.n = n; } }   // final
static volatile Holder shared;                                // hoặc volatile

// "this escape": lộ this trước khi constructor xong
class Listener {
    private final int threshold;
    Listener(EventBus bus) {
        bus.register(this);             // SAI: luồng khác có thể gọi onEvent khi threshold chưa gán
        this.threshold = 10;
    }
}
// ĐÚNG: constructor private + factory đăng ký sau khi tạo xong
static Listener create(EventBus bus) { Listener l = new Listener(); bus.register(l); return l; }
```
Lỗi publish không an toàn hiếm khi tái hiện trên máy x86 và khó tạo bằng test thường; cần công cụ như jcstress. Ví dụ trên giải thích theo đặc tả JMM, không có lần chạy nào trong bài này chứng minh lỗi.

**Ưu điểm của việc nắm điều này:** object bất biến có trường `final` tự động được publish an toàn, nên chia sẻ thoải mái giữa luồng. Đây là lý do thật sự khiến immutable "thread-safe".

**Nhược điểm:** lỗi không xuất hiện trong test, chỉ xuất hiện thi thoảng trên production hoặc phần cứng khác.

**Nên dùng khi nào:** mọi object chia sẻ giữa luồng. Ưu tiên `final` field; không start thread hay đăng ký listener trong constructor. Xem [Java Memory Model](#jc-jmm).

### English

**What it is:** safe publication is handing an object to another thread so that the thread sees it **fully constructed**. With unsafe publication, another thread can see the reference while the fields still hold default values (0, null).

**Everyday example:** handing a guest the room key before the room is cleaned. They walk in to a mess, even though you "meant" to clean first.

**Components (safe publication routes under the Java Memory Model):**
- Assigning a `final` field in the constructor: the JMM guarantees other threads see it after construction, provided `this` does not escape during construction.
- Storing into a `volatile` field or an `AtomicReference`.
- Storing inside a `synchronized` block (and reading under the same lock).
- Putting it into a thread-safe collection (`ConcurrentHashMap`, `BlockingQueue`).
- Initialising it in a static initializer.

**How it runs:**
```java
// UNSAFE: plain field, published through a plain field
class Holder { int n; Holder(int n) { this.n = n; } }
static Holder shared;                    // another thread may see shared != null with n == 0

// SAFE
class Holder { final int n; Holder(int n) { this.n = n; } }   // final
static volatile Holder shared;                                // or volatile

// "this escape": leaking this before the constructor finishes
class Listener {
    private final int threshold;
    Listener(EventBus bus) {
        bus.register(this);             // WRONG: another thread may call onEvent before threshold is set
        this.threshold = 10;
    }
}
// RIGHT: private constructor + factory that registers after construction
static Listener create(EventBus bus) { Listener l = new Listener(); bus.register(l); return l; }
```
Unsafe-publication bugs rarely reproduce on x86 and are hard to trigger with ordinary tests; you need a tool such as jcstress. The example follows the JMM specification; no run in this article demonstrates the failure.

**Pros of knowing this:** an immutable object with `final` fields is published safely by itself, so it can be shared freely. That is the real reason immutable objects are "thread-safe".

**Cons:** the bug does not show in tests, only occasionally in production or on different hardware.

**When to use:** every object shared between threads. Prefer `final` fields; never start threads or register listeners in a constructor. See [Java Memory Model](#jc-jmm).

@@@ c8-liveness | Deadlock, livelock, starvation khác nhau thế nào? Fair lock giải quyết được gì? / Deadlock, livelock and starvation: how do they differ, and what does a fair lock fix? | java | concurrency,deadlock,livelock,starvation,fairness,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Ba lỗi "liveness": chương trình không sai dữ liệu nhưng không tiến lên được.

**Ví dụ đời thường:**
- **Deadlock:** hai xe đối đầu trên cầu hẹp, không ai lùi. Cả hai đứng yên mãi.
- **Livelock:** hai người gặp nhau ở hành lang, cùng tránh sang trái, rồi cùng tránh sang phải, lặp mãi. Cả hai đều bận nhưng không ai qua được.
- **Starvation:** một người xếp hàng nhưng người khác cứ được ưu tiên chen trước. Người đó không bao giờ tới lượt.

**Thành phần:**
- Deadlock cần bốn điều kiện cùng lúc: loại trừ lẫn nhau, giữ và chờ, không cướp được khóa, chờ vòng tròn.
- Livelock thường do các luồng cùng phản ứng giống nhau với nhau (cùng retry cùng lúc).
- Starvation do khóa không công bằng, độ ưu tiên luồng, hoặc một luồng giữ khóa quá lâu.

**Nó chạy ra sao và cách xử lý:**
```java
// Chống deadlock: luôn khóa theo thứ tự cố định (ví dụ theo id)
Account first = a.id < b.id ? a : b, second = a.id < b.id ? b : a;
synchronized (first) { synchronized (second) { transfer(a, b, amount); } }

// Hoặc tryLock có timeout, thất bại thì nhả hết và thử lại sau một khoảng ngẫu nhiên (chống livelock)
if (l1.tryLock(50, MILLISECONDS)) {
    try { if (l2.tryLock(50, MILLISECONDS)) { try { work(); } finally { l2.unlock(); } } }
    finally { l1.unlock(); }
}
Thread.sleep(ThreadLocalRandom.current().nextInt(10, 50));   // jitter

// Chống starvation: khóa công bằng
ReentrantLock fair = new ReentrantLock(true);
```
Đã chạy trên Java 8: `tryLock(50 ms)` trả về `false` khi luồng khác giữ khóa, thay vì chờ mãi. Ví dụ chuyển tiền có test đầy đủ ở [Live coding chuyển tiền](#lc-wallet-transfer).

**Ưu điểm của fair lock:** mọi luồng lần lượt được phục vụ, không ai bị bỏ đói.

**Nhược điểm:** fair lock giảm thông lượng đáng kể; `tryLock` làm code phức tạp hơn; jitter làm tăng độ trễ.

**Nên dùng khi nào:** thứ tự khóa cố định là cách đầu tiên; `tryLock` khi không thể cố định thứ tự; fair lock chỉ khi đã đo được starvation. Chẩn đoán deadlock bằng `jstack` ([Deadlock](#concurrency-17)).

### English

**What it is:** three "liveness" failures: the data is not corrupted, but the program stops making progress.

**Everyday example:**
- **Deadlock:** two cars meet on a narrow bridge and neither reverses. Both wait forever.
- **Livelock:** two people in a corridor both step left, then both step right, forever. Both are busy, nobody passes.
- **Starvation:** someone in a queue keeps being skipped by others who are favoured. Their turn never comes.

**Components:**
- Deadlock needs four conditions together: mutual exclusion, hold and wait, no preemption, circular wait.
- Livelock usually comes from threads reacting to each other identically (retrying at the same moment).
- Starvation comes from unfair locks, thread priorities, or one thread holding a lock too long.

**How it runs and how to deal with it:**
```java
// Prevent deadlock: always lock in a fixed order (for example by id)
Account first = a.id < b.id ? a : b, second = a.id < b.id ? b : a;
synchronized (first) { synchronized (second) { transfer(a, b, amount); } }

// Or tryLock with a timeout; on failure release everything and retry after a random pause (prevents livelock)
if (l1.tryLock(50, MILLISECONDS)) {
    try { if (l2.tryLock(50, MILLISECONDS)) { try { work(); } finally { l2.unlock(); } } }
    finally { l1.unlock(); }
}
Thread.sleep(ThreadLocalRandom.current().nextInt(10, 50));   // jitter

// Prevent starvation: a fair lock
ReentrantLock fair = new ReentrantLock(true);
```
Run on Java 8: `tryLock(50 ms)` returned `false` while another thread held the lock, instead of waiting forever. A fully tested transfer example is in [Live coding: wallet transfer](#lc-wallet-transfer).

**Pros of a fair lock:** every thread is served in turn; nobody starves.

**Cons:** fair locks cut throughput noticeably; `tryLock` complicates code; jitter adds latency.

**When to use:** a fixed lock order first; `tryLock` when the order cannot be fixed; a fair lock only after you have measured starvation. Diagnose deadlocks with `jstack` ([Deadlock](#concurrency-17)).

@@@ c8-testing-concurrency | Làm sao test code đồng thời? Cổng xuất phát, lặp nhiều lần, jcstress. / How do you test concurrent code? Starting gates, many repetitions, jcstress. | java | concurrency,testing,countdownlatch,jcstress,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Test đồng thời là cố tình cho nhiều luồng chạm vào cùng một trạng thái cùng lúc, rồi kiểm tra một **bất biến** (invariant) vẫn đúng. Một lần pass không chứng minh gì; test phải tăng tối đa khả năng xen kẽ.

**Ví dụ đời thường:** kiểm tra cửa xoay của tòa nhà. Không thể chỉ cho một người đi qua; phải cho cả đám đông ùa vào cùng lúc nhiều lần.

**Thành phần:**
- **Cổng xuất phát:** `CountDownLatch(1)` giữ mọi luồng lại rồi thả cùng lúc, để chúng thật sự tranh chấp.
- **Nhiều luồng, nhiều vòng lặp, chạy lặp lại** nhiều lần.
- **Bất biến rõ ràng:** tổng tiền không đổi, bộ đếm bằng số lần gọi, không có phần tử trùng.
- **Timeout** cho mọi lần chờ để test treo thì fail thay vì chạy mãi.
- Công cụ: jcstress (OpenJDK) cho lỗi memory model; `jstack` khi test treo.

**Nó chạy ra sao:**
```java
static int hammer(int threads, int perThread, Runnable action) throws Exception {
    ExecutorService ex = Executors.newFixedThreadPool(threads);
    CountDownLatch start = new CountDownLatch(1);
    List<Future<?>> fs = new ArrayList<>();
    for (int t = 0; t < threads; t++)
        fs.add(ex.submit(() -> { start.await(); for (int i = 0; i < perThread; i++) action.run(); return null; }));
    start.countDown();                                  // thả tất cả cùng lúc
    for (Future<?> f : fs) f.get(10, TimeUnit.SECONDS); // ném lại exception trong luồng
    ex.shutdown();
    return threads * perThread;
}

@Test
public void counterIsExact() throws Exception {
    AtomicInteger c = new AtomicInteger();
    int expected = hammer(8, 100_000, c::incrementAndGet);
    assertEquals(expected, c.get());
}
```
Đúng harness này được dùng trong các bài Java 8 ở mục này, và đã bắt được `plain++` mất cập nhật (777.151/800.000). Lưu ý: cùng harness đó, với check-then-act trên `ConcurrentHashMap`, có lần chạy không hề lộ lỗi. Test pass không có nghĩa là code đúng.

**Ưu điểm:** bắt được phần lớn lỗi race thô; chạy được trong CI.

**Nhược điểm:** không xác định; lỗi hiếm vẫn lọt; lỗi safe publication gần như không bắt được nếu không có jcstress.

**Nên dùng khi nào:** cho mọi class tự quản lý trạng thái chia sẻ. Kết hợp với code review theo checklist: biến chia sẻ nào, ai ghi, bảo vệ bằng gì.

### English

**What it is:** testing concurrent code means deliberately making many threads touch the same state at once, then checking that an **invariant** still holds. One pass proves nothing; the test must maximise interleavings.

**Everyday example:** testing a revolving door. One person walking through is not enough; a crowd must rush it at once, many times.

**Components:**
- **A starting gate:** `CountDownLatch(1)` holds all threads and releases them together, so they truly contend.
- **Many threads, many iterations, repeated runs.**
- **A clear invariant:** total money unchanged, counter equals number of calls, no duplicates.
- **Timeouts** on every wait so a hang fails the test instead of running forever.
- Tools: jcstress (OpenJDK) for memory-model bugs; `jstack` when a test hangs.

**How it runs:**
```java
static int hammer(int threads, int perThread, Runnable action) throws Exception {
    ExecutorService ex = Executors.newFixedThreadPool(threads);
    CountDownLatch start = new CountDownLatch(1);
    List<Future<?>> fs = new ArrayList<>();
    for (int t = 0; t < threads; t++)
        fs.add(ex.submit(() -> { start.await(); for (int i = 0; i < perThread; i++) action.run(); return null; }));
    start.countDown();                                  // release everyone together
    for (Future<?> f : fs) f.get(10, TimeUnit.SECONDS); // rethrows exceptions from workers
    ex.shutdown();
    return threads * perThread;
}

@Test
public void counterIsExact() throws Exception {
    AtomicInteger c = new AtomicInteger();
    int expected = hammer(8, 100_000, c::incrementAndGet);
    assertEquals(expected, c.get());
}
```
This exact harness was used for the Java 8 articles in this section and caught `plain++` losing updates (777,151/800,000). Note: with the same harness, a check-then-act on a `ConcurrentHashMap` ran once without exposing the bug. A passing test does not mean correct code.

**Pros:** catches most crude races; runs in CI.

**Cons:** non-deterministic; rare bugs still slip through; safe-publication bugs are almost impossible to catch without jcstress.

**When to use:** for every class that manages shared state. Combine with a review checklist: which variables are shared, who writes them, what protects them.

@@@ c8-thread-confinement | Cô lập dữ liệu giữa các luồng: thread confinement, stack confinement, single-writer, ThreadLocal. / Isolating data between threads: thread confinement, stack confinement, single writer, ThreadLocal. | java | concurrency,thread-confinement,isolation,threadlocal,single-writer,agapi,java8 | qa | Concurrency (Java 8)
### Tiếng Việt

**Nó là gì?** Cách an toàn nhất với dữ liệu dùng chung là **không dùng chung**. Thread confinement là thiết kế sao cho mỗi dữ liệu chỉ thuộc về một luồng; luồng khác không thể chạm vào nên không cần khóa.

**Ví dụ đời thường:** mỗi nhân viên ngân hàng có ngăn kéo tiền riêng. Không ai lấy tiền từ ngăn của người khác, nên không cần khóa giữa họ. Cuối ngày mới gộp sổ.

**Thành phần:**
- **Stack confinement:** biến cục bộ chỉ tồn tại trên stack của một luồng. Object tạo trong method và không thoát ra ngoài thì tự động an toàn.
- **Đối tượng theo request:** mỗi request tạo object riêng (ví dụ `SimpleDateFormat`, builder, DTO) thay vì dùng chung.
- **`ThreadLocal`:** mỗi luồng một bản sao. Phải `remove()` khi dùng thread pool ([Rò rỉ ThreadLocal](#jc-threadlocal-leak)).
- **Single-writer:** chỉ một luồng được ghi một trạng thái; các luồng khác gửi yêu cầu qua hàng đợi. Đây là mô hình actor hoặc event loop.
- **Phân vùng theo khóa:** dữ liệu của tài khoản X luôn đi vào cùng một luồng hoặc cùng một partition Kafka, nên không có hai luồng cùng sửa X.
- **Chia sẻ bằng object bất biến:** khi buộc phải chia sẻ, chia sẻ bản không thể sửa.

**Nó chạy ra sao:**
```java
// Stack confinement: không có trạng thái chung, không cần khóa
String format(LocalDate d) {
    StringBuilder sb = new StringBuilder();            // cục bộ, không thoát ra ngoài
    sb.append(d.getYear()).append('-').append(d.getMonthValue());
    return sb.toString();
}

// SAI ở Java 8: SimpleDateFormat dùng chung không thread-safe
static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd");
// ĐÚNG: java.time.DateTimeFormatter bất biến, thread-safe
static final DateTimeFormatter FMT2 = DateTimeFormatter.ofPattern("yyyy-MM-dd");

// Single-writer theo khóa: mỗi tài khoản luôn vào cùng một luồng
ExecutorService[] lanes = new ExecutorService[8];
for (int i = 0; i < lanes.length; i++) lanes[i] = Executors.newSingleThreadExecutor();
void submit(long accountId, Runnable op) {
    lanes[(int) Math.floorMod(accountId, (long) lanes.length)].submit(op);  // cùng tài khoản = cùng luồng, đúng thứ tự
}
```
Đã chạy trên Java 8: 1.000 thao tác trên 5 tài khoản (có cả id âm, nhờ `floorMod`) qua 8 lane, thao tác của mỗi tài khoản được xử lý đúng thứ tự gửi.

**Ưu điểm:** không khóa, không deadlock, dễ hiểu, thứ tự xử lý theo từng khóa được giữ.

**Nhược điểm:** phải thiết kế từ đầu; single-writer có thể thành nút cổ chai nếu một khóa quá nóng; `ThreadLocal` dễ rò rỉ trong pool.

**Nên dùng khi nào:** thứ tự ưu tiên khi thiết kế: (1) không chia sẻ, (2) chia sẻ bản bất biến, (3) chỉ một luồng ghi, (4) cuối cùng mới khóa. Khi phỏng vấn về "cô lập dữ liệu", nói rõ cả hai tầng: cô lập giữa luồng trong một JVM (bài này), và cô lập giữa tenant hay giao dịch ở tầng database.

### English

**What it is:** the safest way to handle shared data is **not to share it**. Thread confinement designs the system so each piece of data belongs to one thread; no other thread can touch it, so no lock is needed.

**Everyday example:** each bank teller has their own cash drawer. Nobody takes money from another drawer, so no locking is needed between them. The books are merged at the end of the day.

**Components:**
- **Stack confinement:** local variables live on one thread's stack. An object created in a method that never escapes is automatically safe.
- **Per-request objects:** each request creates its own objects (for example `SimpleDateFormat`, builders, DTOs) instead of sharing them.
- **`ThreadLocal`:** one copy per thread. Must call `remove()` with thread pools ([ThreadLocal leaks](#jc-threadlocal-leak)).
- **Single writer:** only one thread writes a piece of state; other threads send requests through a queue. This is the actor or event-loop model.
- **Partition by key:** account X's operations always go to the same thread or the same Kafka partition, so no two threads change X at once.
- **Share immutable objects:** when you must share, share something that cannot be changed.

**How it runs:**
```java
// Stack confinement: no shared state, no lock
String format(LocalDate d) {
    StringBuilder sb = new StringBuilder();            // local, never escapes
    sb.append(d.getYear()).append('-').append(d.getMonthValue());
    return sb.toString();
}

// WRONG in Java 8: a shared SimpleDateFormat is not thread-safe
static final SimpleDateFormat FMT = new SimpleDateFormat("yyyy-MM-dd");
// RIGHT: java.time.DateTimeFormatter is immutable and thread-safe
static final DateTimeFormatter FMT2 = DateTimeFormatter.ofPattern("yyyy-MM-dd");

// Single writer per key: each account always goes to the same thread
ExecutorService[] lanes = new ExecutorService[8];
for (int i = 0; i < lanes.length; i++) lanes[i] = Executors.newSingleThreadExecutor();
void submit(long accountId, Runnable op) {
    lanes[(int) Math.floorMod(accountId, (long) lanes.length)].submit(op);  // same account = same thread, in order
}
```
Run on Java 8: 1,000 operations on 5 accounts (including negative ids, handled by `floorMod`) through 8 lanes; each account's operations ran in submission order.

**Pros:** no locks, no deadlocks, easy to reason about, per-key ordering preserved.

**Cons:** must be designed in from the start; a single writer can bottleneck on a hot key; `ThreadLocal` leaks easily in pools.

**When to use:** in this order of preference: (1) do not share, (2) share immutable copies, (3) single writer, (4) only then lock. When asked about "data isolation" in an interview, cover both layers: isolation between threads within one JVM (this article) and isolation between tenants or transactions at the database layer.

@@@ i8-unmodifiable-vs-immutable | Unmodifiable và immutable khác nhau thế nào? Shallow vs deep immutability trong Java 8. / Unmodifiable vs immutable: what is the difference? Shallow vs deep immutability in Java 8. | java | immutable,unmodifiable,defensive-copy,collections,java8 | qa | Immutability (Java 8)
### Tiếng Việt

**Nó là gì?**
- **Unmodifiable:** bạn không sửa được **qua tham chiếu này**, nhưng dữ liệu bên dưới vẫn có thể bị người khác sửa.
- **Immutable:** không ai sửa được, bằng bất kỳ đường nào, sau khi tạo.

**Ví dụ đời thường:** unmodifiable là cửa sổ kính nhìn vào kho; bạn không với tay vào được, nhưng thủ kho vẫn thay đồ trong kho và bạn thấy nó thay đổi. Immutable là ảnh chụp kho; chụp xong thì không đổi nữa.

**Thành phần trong Java 8:**
- `Collections.unmodifiableList/Set/Map(x)`: trả về **view** bọc quanh `x`. Sửa `x` thì view thay đổi theo.
- `Collections.unmodifiableList(new ArrayList<>(x))`: copy rồi bọc, đây mới là bản immutable thật (ở mức collection).
- `Arrays.asList(...)`: kích thước cố định nhưng **vẫn `set` được**, và ghi xuyên vào mảng gốc. Không phải immutable.
- `Collections.emptyList()`, `singletonList(x)`: bất biến.
- Guava `ImmutableList.copyOf(x)` nếu dự án có Guava.
- (`List.of`, `List.copyOf` chỉ có từ Java 9/10, không dùng được ở Java 8.)

**Nó chạy ra sao:**
```java
List<String> src = new ArrayList<>(Arrays.asList("HN", "HCM"));
List<String> view = Collections.unmodifiableList(src);
src.add("DN");                       // view.size() == 3: view thấy thay đổi
view.add("x");                       // UnsupportedOperationException

List<String> copy = Collections.unmodifiableList(new ArrayList<>(src));
src.add("CT");                       // copy.size() vẫn 3

// Shallow: list bất biến nhưng phần tử thì không
List<Address> addrs = Collections.unmodifiableList(new ArrayList<>(Arrays.asList(new Address("HN"))));
addrs.get(0).city = "HCM";           // vẫn sửa được
```
Đã chạy trên Java 8: view thấy phần tử thêm vào nguồn và từ chối `add`; bản copy không đổi; phần tử `Address` trong list bất biến vẫn sửa được; `Arrays.asList` cho phép `set`; `Date` được giữ tham chiếu thì thay đổi theo `setTime`.

**Shallow vs deep:** immutable ở tầng collection chưa đủ. Nếu phần tử là object có thể thay đổi (`Date`, `Address` có setter, mảng), cần copy sâu hoặc làm cho phần tử cũng bất biến.

**Ưu điểm của immutable thật:** chia sẻ giữa luồng an toàn, không cần copy phòng thủ khi đọc.

**Nhược điểm:** copy tốn bộ nhớ và thời gian; deep copy có thể đắt với cấu trúc lớn.

**Nên dùng khi nào:** trong constructor và getter của class bất biến luôn copy rồi bọc, không chỉ bọc. Chỉ trả view khi bạn chủ động muốn người gọi thấy thay đổi và đã ghi rõ trong tài liệu.

### English

**What it is:**
- **Unmodifiable:** you cannot change it **through this reference**, but someone else can still change the underlying data.
- **Immutable:** nobody can change it, by any route, after creation.

**Everyday example:** unmodifiable is a glass window into a storeroom; you cannot reach in, but the keeper still swaps items and you see them change. Immutable is a photograph of the storeroom; once taken, it never changes.

**Components in Java 8:**
- `Collections.unmodifiableList/Set/Map(x)`: returns a **view** wrapping `x`. Changing `x` changes the view.
- `Collections.unmodifiableList(new ArrayList<>(x))`: copy then wrap. This is the truly immutable version (at the collection level).
- `Arrays.asList(...)`: fixed size but **still settable**, writing through to the backing array. Not immutable.
- `Collections.emptyList()`, `singletonList(x)`: immutable.
- Guava `ImmutableList.copyOf(x)` if the project has Guava.
- (`List.of` and `List.copyOf` are Java 9/10 only, not available in Java 8.)

**How it runs:**
```java
List<String> src = new ArrayList<>(Arrays.asList("HN", "HCM"));
List<String> view = Collections.unmodifiableList(src);
src.add("DN");                       // view.size() == 3: the view sees the change
view.add("x");                       // UnsupportedOperationException

List<String> copy = Collections.unmodifiableList(new ArrayList<>(src));
src.add("CT");                       // copy.size() is still 3

// Shallow: the list is immutable, the elements are not
List<Address> addrs = Collections.unmodifiableList(new ArrayList<>(Arrays.asList(new Address("HN"))));
addrs.get(0).city = "HCM";           // still modifiable
```
Run on Java 8: the view saw an element added to the source and rejected `add`; the copy stayed the same; an `Address` inside the immutable list could still be modified; `Arrays.asList` allowed `set`; a retained `Date` reference changed with `setTime`.

**Shallow vs deep:** immutability at the collection level is not enough. If elements are mutable (`Date`, an `Address` with setters, arrays), copy them deeply or make the elements immutable too.

**Pros of true immutability:** safe sharing between threads; no defensive copies when reading.

**Cons:** copying costs memory and time; deep copies can be expensive for large structures.

**When to use:** in constructors and getters of immutable classes, always copy then wrap, never just wrap. Return a view only when you deliberately want callers to see changes, and document it.

@@@ i8-immutable-class-java8 | Viết class bất biến hoàn chỉnh bằng Java 8: builder, wither, equals/hashCode, field kiểu Date và mảng. / A complete immutable class in Java 8: builder, withers, equals/hashCode, Date and array fields. | java | immutable,builder,defensive-copy,java-time,java8 | qa | Immutability (Java 8)
### Tiếng Việt

**Nó là gì?** Một class bất biến viết bằng Java 8 (không có `record`), đủ để dùng thật trong dự án: tạo dễ, "sửa" bằng cách tạo bản mới, so sánh đúng, an toàn khi chia sẻ.

**Ví dụ đời thường:** một hợp đồng đã ký. Muốn thay đổi thì làm phụ lục mới (bản mới), không ai tẩy xóa bản đã ký.

**Thành phần (checklist):**
1. `final class`, hoặc constructor `private` cộng factory/builder.
2. Mọi field `private final`, không setter.
3. Copy phòng thủ khi nhận vào: collection, mảng, `Date`.
4. Không trả ra tham chiếu nội bộ có thể sửa.
5. Ưu tiên kiểu bất biến cho field: `String`, `BigDecimal`, `LocalDate`, `Instant` thay vì `Date`.
6. `equals`, `hashCode`, `toString` dựa trên các field.
7. Method `withX` trả về bản mới; builder khi nhiều field.

**Nó chạy ra sao:**
```java
public final class Payment {
    private final String id;
    private final BigDecimal amount;
    private final Instant createdAt;            // bất biến, không cần copy
    private final List<String> tags;
    private final byte[] signature;             // mảng luôn có thể sửa

    private Payment(Builder b) {
        this.id = Objects.requireNonNull(b.id);
        this.amount = Objects.requireNonNull(b.amount);
        this.createdAt = b.createdAt;
        this.tags = Collections.unmodifiableList(new ArrayList<>(b.tags));
        this.signature = b.signature == null ? null : b.signature.clone();
    }

    public String getId() { return id; }
    public BigDecimal getAmount() { return amount; }
    public Instant getCreatedAt() { return createdAt; }
    public List<String> getTags() { return tags; }                     // đã bất biến
    public byte[] getSignature() { return signature == null ? null : signature.clone(); }

    public Payment withAmount(BigDecimal newAmount) { return toBuilder().amount(newAmount).build(); }
    public Builder toBuilder() { return new Builder().id(id).amount(amount).createdAt(createdAt).tags(tags).signature(signature); }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Payment)) return false;
        Payment p = (Payment) o;
        return id.equals(p.id) && amount.compareTo(p.amount) == 0
            && Objects.equals(createdAt, p.createdAt) && tags.equals(p.tags) && Arrays.equals(signature, p.signature);
    }
    @Override public int hashCode() {
        return Objects.hash(id, amount.stripTrailingZeros(), createdAt, tags) * 31 + Arrays.hashCode(signature);
    }

    public static final class Builder {
        private String id; private BigDecimal amount; private Instant createdAt;
        private List<String> tags = new ArrayList<>(); private byte[] signature;
        public Builder id(String v) { id = v; return this; }
        public Builder amount(BigDecimal v) { amount = v; return this; }
        public Builder createdAt(Instant v) { createdAt = v; return this; }
        public Builder tags(List<String> v) { tags = new ArrayList<>(v); return this; }
        public Builder signature(byte[] v) { signature = v; return this; }
        public Payment build() { return new Payment(this); }
    }
}
```
Lưu ý về `BigDecimal`: `equals` của nó coi `1.0` và `1.00` là khác nhau, nên ở đây dùng `compareTo` và `stripTrailingZeros()` trong `hashCode` để hai cách so sánh khớp nhau. Đã biên dịch và chạy trên Java 8: sửa list và mảng gốc sau khi build không ảnh hưởng `Payment`; sửa mảng trả về từ getter cũng không; `getTags().add` ném `UnsupportedOperationException`; `1.0` và `1.00` cho `equals` và `hashCode` khớp nhau; `withAmount` tạo bản mới, bản cũ giữ nguyên.

**Ưu điểm:** an toàn khi chia sẻ, dùng làm key được, dễ suy luận.

**Nhược điểm:** code dài ở Java 8 (Lombok `@Value` + `@Builder(toBuilder = true)` giúp rút gọn); mỗi lần "sửa" tạo object mới.

**Nên dùng khi nào:** DTO, value object (tiền, giao dịch, sự kiện), cấu hình, key của map, message gửi giữa luồng. Xem thêm [Thiết kế class bất biến](#jc-immutable-class-design) và [Vì sao String bất biến](#java-core-4).

### English

**What it is:** an immutable class written in Java 8 (no `record`), complete enough for real projects: easy to create, "changed" by creating a new copy, compared correctly, safe to share.

**Everyday example:** a signed contract. To change it you sign an amendment (a new copy); nobody erases the signed version.

**Components (checklist):**
1. `final class`, or a `private` constructor with a factory or builder.
2. Every field `private final`, no setters.
3. Defensive copies on input: collections, arrays, `Date`.
4. Never return a modifiable internal reference.
5. Prefer immutable field types: `String`, `BigDecimal`, `LocalDate`, `Instant` instead of `Date`.
6. `equals`, `hashCode`, `toString` based on the fields.
7. `withX` methods return a new copy; a builder when there are many fields.

**How it runs:**
```java
public final class Payment {
    private final String id;
    private final BigDecimal amount;
    private final Instant createdAt;            // immutable, no copy needed
    private final List<String> tags;
    private final byte[] signature;             // arrays are always mutable

    private Payment(Builder b) {
        this.id = Objects.requireNonNull(b.id);
        this.amount = Objects.requireNonNull(b.amount);
        this.createdAt = b.createdAt;
        this.tags = Collections.unmodifiableList(new ArrayList<>(b.tags));
        this.signature = b.signature == null ? null : b.signature.clone();
    }

    public String getId() { return id; }
    public BigDecimal getAmount() { return amount; }
    public Instant getCreatedAt() { return createdAt; }
    public List<String> getTags() { return tags; }                     // already immutable
    public byte[] getSignature() { return signature == null ? null : signature.clone(); }

    public Payment withAmount(BigDecimal newAmount) { return toBuilder().amount(newAmount).build(); }
    public Builder toBuilder() { return new Builder().id(id).amount(amount).createdAt(createdAt).tags(tags).signature(signature); }

    @Override public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Payment)) return false;
        Payment p = (Payment) o;
        return id.equals(p.id) && amount.compareTo(p.amount) == 0
            && Objects.equals(createdAt, p.createdAt) && tags.equals(p.tags) && Arrays.equals(signature, p.signature);
    }
    @Override public int hashCode() {
        return Objects.hash(id, amount.stripTrailingZeros(), createdAt, tags) * 31 + Arrays.hashCode(signature);
    }

    public static final class Builder {
        private String id; private BigDecimal amount; private Instant createdAt;
        private List<String> tags = new ArrayList<>(); private byte[] signature;
        public Builder id(String v) { id = v; return this; }
        public Builder amount(BigDecimal v) { amount = v; return this; }
        public Builder createdAt(Instant v) { createdAt = v; return this; }
        public Builder tags(List<String> v) { tags = new ArrayList<>(v); return this; }
        public Builder signature(byte[] v) { signature = v; return this; }
        public Payment build() { return new Payment(this); }
    }
}
```
A note on `BigDecimal`: its `equals` treats `1.0` and `1.00` as different, so this class uses `compareTo` and `stripTrailingZeros()` in `hashCode` to keep the two consistent. Compiled and run on Java 8: changing the source list and array after `build` did not affect the `Payment`, nor did changing an array returned by the getter; `getTags().add` threw `UnsupportedOperationException`; `1.0` and `1.00` gave matching `equals` and `hashCode`; `withAmount` produced a new copy and left the original unchanged.

**Pros:** safe to share, usable as a key, easy to reason about.

**Cons:** verbose in Java 8 (Lombok `@Value` + `@Builder(toBuilder = true)` shortens it); every "change" allocates a new object.

**When to use:** DTOs, value objects (money, transactions, events), configuration, map keys, messages passed between threads. See also [Designing an immutable class](#jc-immutable-class-design) and [Why String is immutable](#java-core-4).

@@@ i8-atomic-immutable-state | Kết hợp bất biến và đồng thời: giữ state bất biến trong AtomicReference (copy-on-write). / Combining immutability and concurrency: immutable state inside an AtomicReference (copy-on-write). | java | immutable,atomicreference,cas,copy-on-write,concurrency,java8 | qa | Immutability (Java 8)
### Tiếng Việt

**Nó là gì?** Một mẫu thiết kế: giữ toàn bộ trạng thái trong **một object bất biến**, đặt object đó trong `AtomicReference`. Muốn cập nhật thì tạo object mới từ object cũ rồi CAS thay thế. Nhiều biến được đổi cùng lúc như một khối, mà không cần khóa.

**Ví dụ đời thường:** bảng tỷ giá dán trên tường. Không ai sửa từng con số trên bảng đang treo; người ta in một bảng mới hoàn chỉnh rồi thay cả bảng. Ai nhìn cũng thấy hoặc bảng cũ đầy đủ, hoặc bảng mới đầy đủ, không bao giờ thấy nửa cũ nửa mới.

**Thành phần:**
- Một class bất biến chứa trạng thái (`Stats` với `count` và `sum`).
- `AtomicReference<Stats>`.
- `updateAndGet(fn)` hoặc vòng `compareAndSet`; `fn` tạo object mới, không sửa object cũ.

**Nó chạy ra sao:**
```java
static final class Stats {
    final long count; final long sum;
    Stats(long count, long sum) { this.count = count; this.sum = sum; }
    Stats add(long v) { return new Stats(count + 1, sum + v); }
    double avg() { return count == 0 ? 0 : (double) sum / count; }
}

private final AtomicReference<Stats> stats = new AtomicReference<>(new Stats(0, 0));

void record(long latencyMs) { stats.updateAndGet(s -> s.add(latencyMs)); }
Stats snapshot() { return stats.get(); }           // count và sum luôn khớp nhau
```
Đã chạy trên Java 8: 8 luồng × 10.000 lần `add(2)` cho đúng `count = 80.000` và `sum = 160.000`. Nếu dùng hai `AtomicLong` riêng, người đọc có thể thấy `count` đã tăng mà `sum` chưa.

**Ưu điểm:** cập nhật nhiều trường nguyên tử mà không khóa; người đọc không bao giờ bị chặn và luôn thấy trạng thái nhất quán; dễ chụp snapshot.

**Nhược điểm:** mỗi lần cập nhật tạo một object; tranh chấp cao thì CAS thất bại và tạo lại nhiều lần; hàm cập nhật phải không có tác dụng phụ vì có thể chạy lại; không phù hợp với trạng thái lớn (copy tốn).

**Nên dùng khi nào:** cấu hình nạp lại nóng, bảng định tuyến, snapshot thống kê, cache nhỏ thay cả khối. Đây là câu trả lời mạnh khi được hỏi "kết hợp immutability và concurrency thế nào". Xem thêm [CAS và ABA](#c8-cas-aba).

### English

**What it is:** a design pattern: keep the whole state in **one immutable object** stored in an `AtomicReference`. To update, build a new object from the old one and CAS it in. Several fields change together as one unit, without locks.

**Everyday example:** an exchange-rate board on a wall. Nobody edits individual numbers on the board in use; a complete new board is printed and the whole board is swapped. Viewers see either the full old board or the full new one, never half of each.

**Components:**
- An immutable class holding the state (`Stats` with `count` and `sum`).
- An `AtomicReference<Stats>`.
- `updateAndGet(fn)` or a `compareAndSet` loop; `fn` builds a new object and never modifies the old one.

**How it runs:**
```java
static final class Stats {
    final long count; final long sum;
    Stats(long count, long sum) { this.count = count; this.sum = sum; }
    Stats add(long v) { return new Stats(count + 1, sum + v); }
    double avg() { return count == 0 ? 0 : (double) sum / count; }
}

private final AtomicReference<Stats> stats = new AtomicReference<>(new Stats(0, 0));

void record(long latencyMs) { stats.updateAndGet(s -> s.add(latencyMs)); }
Stats snapshot() { return stats.get(); }           // count and sum always agree
```
Run on Java 8: 8 threads × 10,000 `add(2)` calls gave exactly `count = 80,000` and `sum = 160,000`. With two separate `AtomicLong`s, a reader could see `count` incremented before `sum`.

**Pros:** atomic multi-field updates without locks; readers never block and always see a consistent state; snapshots are free.

**Cons:** every update allocates; under heavy contention CAS fails and rebuilds repeatedly; the update function must be side-effect free because it may rerun; unsuitable for large state (copying is costly).

**When to use:** hot-reloaded configuration, routing tables, statistics snapshots, small caches replaced as a whole. It is a strong answer to "how do you combine immutability and concurrency?". See also [CAS and ABA](#c8-cas-aba).

@@@ i8-immutability-pitfalls | Những bẫy khi làm bất biến trong Java 8: Date, mảng, getter lộ tham chiếu, key thay đổi, lambda, reflection. / Immutability pitfalls in Java 8: Date, arrays, leaking getters, mutable keys, lambdas, reflection. | java | immutable,pitfalls,date,arrays,lambda,effectively-final,java8 | qa | Immutability (Java 8)
### Tiếng Việt

**Nó là gì?** Danh sách những chỗ khiến một class "trông bất biến" nhưng thực tế vẫn bị thay đổi được, hay gặp trong code Java 8.

**Ví dụ đời thường:** két sắt có khóa tốt nhưng bạn đưa luôn chìa dự phòng cho người khác. Két vẫn "khóa", nhưng không còn an toàn.

**Thành phần (các bẫy):**
1. **`java.util.Date`/`Calendar` có thể sửa.** Giữ tham chiếu người gọi đưa vào thì họ `setTime` là object của bạn đổi theo. Dùng `Instant`, `LocalDate` (Java 8) hoặc copy `new Date(d.getTime())`.
2. **Mảng luôn có thể sửa.** `final int[] a` chỉ cấm gán lại, không cấm `a[0] = 9`. Copy bằng `clone()` khi nhận và khi trả.
3. **Getter trả về collection nội bộ.** Người gọi `getItems().add(...)`. Trả về bản bất biến.
4. **Chỉ bọc mà không copy.** `Collections.unmodifiableList(input)` vẫn đổi theo `input` ([Unmodifiable vs immutable](#i8-unmodifiable-vs-immutable)).
5. **Class không `final`.** Lớp con thêm field thay đổi hoặc override getter.
6. **Object thay đổi làm key của `HashMap`.** Đổi field sau khi put thì không tìm lại được ([equals/hashCode](#java-core-3)).
7. **`final` không có nghĩa là bất biến.** `final List<String> list` vẫn `add` được.
8. **Lambda và biến "effectively final".** Lambda chỉ bắt được biến cục bộ không bị gán lại; nhưng object được bắt vẫn có thể bị sửa bên trong lambda, ví dụ `list.add` từ parallel stream.
9. **Reflection và deserialization** có thể ghi vào field `final`. Với Java serialization, dùng `readResolve` hoặc kiểm tra lại trong `readObject`; với Jackson, dùng constructor có `@JsonCreator`.
10. **`this` lộ ra trong constructor** làm luồng khác thấy object chưa khởi tạo xong ([Safe publication](#c8-safe-publication)).

**Nó chạy ra sao:**
```java
// Bẫy 1 và 2
public final class Window {
    private final Date start;
    private final int[] slots;
    public Window(Date start, int[] slots) {
        this.start = new Date(start.getTime());    // copy
        this.slots = slots.clone();                // copy
    }
    public Date getStart() { return new Date(start.getTime()); }
    public int[] getSlots() { return slots.clone(); }
}
// Tốt hơn ở Java 8: dùng Instant và List<Integer> bất biến, khỏi phải copy khi trả ra.

// Bẫy 8
List<Integer> out = new ArrayList<>();             // "effectively final" nhưng vẫn bị sửa
IntStream.range(0, 1000).parallel().forEach(out::add);   // race
```
Đã chạy trên Java 8: `Date` bị giữ tham chiếu thay đổi theo `setTime`; `Arrays.asList` cho `set`; ghi vào `ArrayList` chung từ parallel stream hỏng 12/20 lần chạy.

**Ưu điểm của việc tránh các bẫy này:** bất biến thật, nên thread-safe thật.

**Nhược điểm:** thêm copy, code dài hơn.

**Nên dùng khi nào:** dùng làm checklist khi review bất kỳ class nào được gọi là "immutable", và khi trả lời câu hỏi "class này đã bất biến chưa?" trong phỏng vấn.

### English

**What it is:** a list of the things that make a class "look immutable" while it can still change, as commonly seen in Java 8 code.

**Everyday example:** a safe with a good lock, but you also handed someone the spare key. The safe is "locked", but no longer secure.

**Components (the pitfalls):**
1. **`java.util.Date`/`Calendar` are mutable.** If you keep the caller's reference, their `setTime` changes your object. Use `Instant` or `LocalDate` (Java 8), or copy with `new Date(d.getTime())`.
2. **Arrays are always mutable.** `final int[] a` only forbids reassignment, not `a[0] = 9`. Copy with `clone()` on the way in and out.
3. **Getters returning internal collections.** The caller does `getItems().add(...)`. Return an immutable copy.
4. **Wrapping without copying.** `Collections.unmodifiableList(input)` still changes with `input` ([Unmodifiable vs immutable](#i8-unmodifiable-vs-immutable)).
5. **A non-`final` class.** A subclass adds mutable fields or overrides getters.
6. **A mutable object used as a `HashMap` key.** Changing a field after `put` makes it unreachable ([equals/hashCode](#java-core-3)).
7. **`final` does not mean immutable.** `final List<String> list` can still `add`.
8. **Lambdas and "effectively final" variables.** Lambdas can capture only locals that are never reassigned; but the captured object can still be mutated inside the lambda, for example `list.add` from a parallel stream.
9. **Reflection and deserialization** can write to `final` fields. With Java serialization, use `readResolve` or re-validate in `readObject`; with Jackson, use a `@JsonCreator` constructor.
10. **`this` escaping from the constructor** lets other threads see an unfinished object ([Safe publication](#c8-safe-publication)).

**How it runs:**
```java
// Pitfalls 1 and 2
public final class Window {
    private final Date start;
    private final int[] slots;
    public Window(Date start, int[] slots) {
        this.start = new Date(start.getTime());    // copy
        this.slots = slots.clone();                // copy
    }
    public Date getStart() { return new Date(start.getTime()); }
    public int[] getSlots() { return slots.clone(); }
}
// Better in Java 8: use Instant and an immutable List<Integer>, so nothing needs copying on the way out.

// Pitfall 8
List<Integer> out = new ArrayList<>();             // "effectively final" but still mutated
IntStream.range(0, 1000).parallel().forEach(out::add);   // race
```
Run on Java 8: a retained `Date` changed with `setTime`; `Arrays.asList` allowed `set`; writing to a shared `ArrayList` from a parallel stream broke in 12 of 20 runs.

**Pros of avoiding these:** real immutability, therefore real thread safety.

**Cons:** extra copies, longer code.

**When to use:** as a checklist when reviewing any class called "immutable", and when answering "is this class immutable yet?" in an interview.
