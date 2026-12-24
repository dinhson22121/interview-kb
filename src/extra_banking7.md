@@@ co-banking-java-7 | 7 trụ cột Java cho phỏng vấn ngân hàng và fintech / The 7 banking Java pillars for bank and fintech interviews | company | banking,fintech,java,concurrency,jvm,sql,kafka,system-design | guide
### Tiếng Việt

**Bối cảnh:** một bài đăng gom 7 nhóm kiến thức mà vòng phỏng vấn Java ở ngân hàng và fintech hay xoáy vào. Điểm chung của cả 7 nhóm: **đúng tuyệt đối khi có nhiều luồng và nhiều instance**, và **không mất hay đếm trùng một đồng nào**. Trang này nối từng trụ cột với các bài đã có trong KB, kèm 6 bài mới viết cho những phần còn thiếu. Mọi đoạn code trong 6 bài mới đều đã được chạy trên JDK 21 và PostgreSQL 16.

| Trụ cột | Đọc gì | Bài mới |
|---|---|---|
| 1. Java core | [HashMap](#java-core-1) · [Va chạm và treeify](#jc-hashmap-collision) · [ConcurrentHashMap](#jc-chm-internals) · [CHM: null và lost update](#jc-chm-null-lost-update) · [equals và hashCode](#java-core-3) · [String bất biến](#java-core-4) · [Class bất biến](#jc-immutable-class-design) | [String Pool](#bj-string-pool) |
| 2. Đa luồng | [volatile, synchronized, Atomic](#concurrency-14) · [CAS và ABA](#c8-cas-aba) · [synchronized và ReentrantLock](#jc-sync-vs-lock) · [ThreadPoolExecutor](#concurrency-15) · [Hàng đợi đầy](#jc-threadpool-queue-full) · [Deadlock](#concurrency-17) · [Livelock, starvation](#c8-liveness) · [CompletableFuture](#c8-completablefuture) | |
| 3. JVM và GC | [Vùng nhớ JVM](#jvm-10) · [G1 và ZGC](#jvm-gc-pauses-g1-zgc) · [Tìm memory leak](#jvm-12) · [ThreadLocal leak](#jc-threadlocal-leak) | [Thread dump và heap dump](#bj-thread-heap-dump) |
| 4. Độ chính xác tài chính | [Double-entry](#sd-double-entry) · [Ví và sổ cái](#sd-wallet) · [Đối soát](#fin-reconciliation) | [BigDecimal và làm tròn](#bj-bigdecimal) |
| 5. SQL và khóa | [Window function](#sql-window) · [Index](#database-11) · [Covering index](#database-12) · [Optimistic và pessimistic](#database-14) · [Isolation trong PostgreSQL](#pg-isolation) · [Propagation và isolation](#spring-4) | [Composite index](#bj-composite-index) · [SELECT FOR UPDATE](#bj-select-for-update) |
| 6. Spring Boot và Kafka | [@Transactional bên trong](#spring-3) · [Self-invocation](#sp-tx-self-invocation) · [Spring AOP](#spring-6) · [Idempotent consumer](#kafka-consumer-crash-idempotent) · [Delivery guarantees](#kafka-12) · [DLQ](#kafka-13) · [Idempotency](#microservices-5) | |
| 7. LLD và HLD | [Chuyển tiền giữa hai ví](#lc-wallet-transfer) · [Payment system](#sd-payment-system) · [Notification](#sd-notification) · [Rate limiter](#lld-rate-limiter) · [Rate limiter tối ưu](#lld-rate-limiter-optimize) | [Order Book](#sd-order-book) |

**Thứ tự ôn nếu chỉ có một buổi tối:** trụ cột 4 và 5 trước (đây là chỗ ngân hàng khác hẳn công ty thường), rồi 2, rồi 7 (luyện Order Book và Transfer Service thành tiếng), cuối cùng là 1, 3, 6.

**Câu hỏi nối các trụ cột hay gặp:** "Chuyển 100 từ A sang B, chạy trên 3 instance, đảm bảo không mất tiền, không trừ hai lần." Một câu trả lời tốt dùng gần hết 7 trụ cột:
- `BigDecimal` hoặc số nguyên đơn vị nhỏ nhất (4).
- Bút toán kép trong một transaction (4).
- Khóa hai tài khoản bằng `SELECT ... FOR UPDATE` theo thứ tự ID tăng dần để không deadlock (5).
- Idempotency key có ràng buộc unique (6).
- Outbox để phát sự kiện ra Kafka (6).
- Consumer idempotent cùng DLQ (6).

### English

**Context:** a post collecting the 7 knowledge areas that Java interviews at banks and fintechs focus on. What all 7 share: **being exactly right under many threads and many instances**, and **never losing or double-counting money**. This page maps each pillar to existing KB articles, plus 6 new articles for the gaps. Every snippet in the 6 new articles was run on JDK 21 and PostgreSQL 16.

| Pillar | Read | New |
|---|---|---|
| 1. Core Java | [HashMap](#java-core-1) · [Collisions and treeify](#jc-hashmap-collision) · [ConcurrentHashMap](#jc-chm-internals) · [CHM: nulls and lost updates](#jc-chm-null-lost-update) · [equals and hashCode](#java-core-3) · [Immutable String](#java-core-4) · [Immutable classes](#jc-immutable-class-design) | [String Pool](#bj-string-pool) |
| 2. Multithreading | [volatile, synchronized, Atomic](#concurrency-14) · [CAS and ABA](#c8-cas-aba) · [synchronized vs ReentrantLock](#jc-sync-vs-lock) · [ThreadPoolExecutor](#concurrency-15) · [Full queues](#jc-threadpool-queue-full) · [Deadlock](#concurrency-17) · [Livelock, starvation](#c8-liveness) · [CompletableFuture](#c8-completablefuture) | |
| 3. JVM and GC | [JVM memory areas](#jvm-10) · [G1 vs ZGC](#jvm-gc-pauses-g1-zgc) · [Finding memory leaks](#jvm-12) · [ThreadLocal leaks](#jc-threadlocal-leak) | [Thread and heap dumps](#bj-thread-heap-dump) |
| 4. Financial precision | [Double-entry](#sd-double-entry) · [Wallet and ledger](#sd-wallet) · [Reconciliation](#fin-reconciliation) | [BigDecimal and rounding](#bj-bigdecimal) |
| 5. SQL and locking | [Window functions](#sql-window) · [Indexes](#database-11) · [Covering indexes](#database-12) · [Optimistic vs pessimistic](#database-14) · [PostgreSQL isolation](#pg-isolation) · [Propagation and isolation](#spring-4) | [Composite indexes](#bj-composite-index) · [SELECT FOR UPDATE](#bj-select-for-update) |
| 6. Spring Boot and Kafka | [@Transactional internals](#spring-3) · [Self-invocation](#sp-tx-self-invocation) · [Spring AOP](#spring-6) · [Idempotent consumers](#kafka-consumer-crash-idempotent) · [Delivery guarantees](#kafka-12) · [DLQ](#kafka-13) · [Idempotency](#microservices-5) | |
| 7. LLD and HLD | [Wallet-to-wallet transfer](#lc-wallet-transfer) · [Payment system](#sd-payment-system) · [Notification](#sd-notification) · [Rate limiter](#lld-rate-limiter) · [Optimised rate limiter](#lld-rate-limiter-optimize) | [Order Book](#sd-order-book) |

**Review order with only one evening:** pillars 4 and 5 first (where banks differ most from ordinary companies), then 2, then 7 (practise Order Book and Transfer Service aloud), and finally 1, 3, 6.

**A common question tying the pillars together:** "Transfer 100 from A to B, running on 3 instances, with no money lost and no double debit." A good answer uses almost all seven:
- `BigDecimal` or integer minor units (4).
- Double-entry postings in one transaction (4).
- Locking both accounts with `SELECT ... FOR UPDATE` in ascending ID order to avoid deadlock (5).
- An idempotency key with a unique constraint (6).
- An outbox to publish events to Kafka (6).
- Idempotent consumers with a DLQ (6).

@@@ bj-string-pool | String Pool trong Java hoạt động thế nào? intern(), == và equals, nối chuỗi lúc biên dịch. / How does the Java String Pool work? intern(), == vs equals, compile-time concatenation. | java | java,string,string-pool,intern,memory | qa | Collections và ngôn ngữ
### Tiếng Việt

**Nó là gì?** String Pool là một bảng trong JVM giữ **một bản duy nhất** cho mỗi chuỗi literal. Hai literal giống nhau trong code trỏ tới **cùng một object**. Việc dùng chung này an toàn chỉ vì String là **bất biến** ([vì sao String bất biến](#java-core-4)).

**Ví dụ đời thường:** cả lớp dùng chung một cuốn từ điển trên kệ thay vì mỗi người mua một cuốn. Không ai được viết vào sách (bất biến), nên dùng chung không sợ hỏng.

**Thành phần:**
- **Literal** như `"hello"` được đưa vào pool khi class được nạp.
- `new String("hello")` luôn tạo **object mới trên heap**, không lấy từ pool.
- `s.intern()` trả về bản trong pool (thêm vào pool nếu chưa có).
- Từ Java 7, pool nằm **trên heap** (trước đó ở PermGen, dễ gây `OutOfMemoryError: PermGen`), nên chuỗi trong pool cũng được GC thu hồi. Kích thước bảng chỉnh bằng `-XX:StringTableSize`.

**Nó chạy ra sao:**
```java
String s1 = "hello", s2 = "hello";
String s3 = new String("hello");
final String fin = "hel";
String part = "hel";

s1 == s2                 // true: cùng object trong pool
s1 == s3                 // false: s3 là object mới trên heap
s1 == s3.intern()        // true
s1 == "hel" + "lo"       // true: hằng số, compiler nối sẵn
s1 == fin + "lo"         // true: final là hằng số lúc biên dịch
s1 == part + "lo"        // false: nối lúc chạy tạo object mới
s1.equals(part + "lo")   // true
```
Đã chạy trên JDK 21, kết quả đúng như chú thích. Bẫy tương tự: `Integer a = 127, b = 127` thì `a == b` là `true` (cache -128 tới 127), nhưng với 128 thì là `false`.

**Ưu điểm:** tiết kiệm bộ nhớ khi có nhiều chuỗi trùng; so sánh `==` giữa hai chuỗi đã intern rất nhanh.

**Nhược điểm và bẫy:**
- **Dùng `==` để so sánh chuỗi là bug**: chạy đúng với literal, sai với chuỗi đọc từ request, database hoặc tạo lúc chạy. Luôn dùng `equals` ([== và equals](#jc-equals-operator)).
- `intern()` mọi chuỗi đầu vào (ID người dùng, số tài khoản) làm bảng pool phình to, tốn CPU, và mở đường cho tấn công làm cạn bộ nhớ.

**Khi nào dùng:** gần như không cần gọi `intern()` bằng tay. Nếu heap dump cho thấy nhiều chuỗi trùng (mã tiền tệ, mã chi nhánh lặp hàng triệu lần), dùng **G1 String Deduplication** (`-XX:+UseStringDeduplication`), hoặc một `Map` hay `enum` của riêng bạn.

**Câu nói ngắn:** "String Pool giữ một bản duy nhất cho mỗi literal, và dùng chung an toàn vì String bất biến. new String luôn tạo object mới, intern trả về bản trong pool; nối hằng số lúc biên dịch thì vào pool, nối lúc chạy thì không. Từ Java 7 pool nằm trên heap. Tôi không bao giờ so sánh chuỗi bằng ==, và nếu cần giảm chuỗi trùng thì dùng String Deduplication của G1 thay vì intern bằng tay."

### English

**What it is:** the String Pool is a table in the JVM holding **one copy** of each string literal. Two identical literals in code point to **the same object**. Sharing is safe only because String is **immutable** ([why String is immutable](#java-core-4)).

**Everyday example:** the class shares one dictionary on the shelf instead of everyone buying their own. Nobody may write in it (immutable), so sharing is harmless.

**Components:**
- **Literals** such as `"hello"` go into the pool when the class is loaded.
- `new String("hello")` always creates a **new heap object**, not the pooled one.
- `s.intern()` returns the pooled copy (adding it if absent).
- Since Java 7 the pool lives **on the heap** (before that in PermGen, a common source of `OutOfMemoryError: PermGen`), so pooled strings can be garbage collected. The table size is set with `-XX:StringTableSize`.

**How it runs:**
```java
String s1 = "hello", s2 = "hello";
String s3 = new String("hello");
final String fin = "hel";
String part = "hel";

s1 == s2                 // true: the same pooled object
s1 == s3                 // false: s3 is a new heap object
s1 == s3.intern()        // true
s1 == "hel" + "lo"       // true: a constant, concatenated by the compiler
s1 == fin + "lo"         // true: final makes it a compile-time constant
s1 == part + "lo"        // false: runtime concatenation creates a new object
s1.equals(part + "lo")   // true
```
Run on JDK 21, with the results in the comments. A similar trap: `Integer a = 127, b = 127` gives `a == b` true (the -128 to 127 cache), but 128 gives false.

**Pros:** saves memory when many strings repeat; `==` between two interned strings is very fast.

**Cons and traps:**
- **Comparing strings with `==` is a bug**: it works for literals and fails for strings from requests, the database, or built at runtime. Always use `equals` ([== vs equals](#jc-equals-operator)).
- Calling `intern()` on every input string (user IDs, account numbers) bloats the pool table, costs CPU, and opens the door to memory-exhaustion attacks.

**When to use:** you almost never need to call `intern()` yourself. If a heap dump shows many duplicate strings (currency or branch codes repeated millions of times), use **G1 String Deduplication** (`-XX:+UseStringDeduplication`), or your own `Map` or an `enum`.

**One-line summary:** "The String Pool keeps one copy of each literal, and sharing is safe because String is immutable. new String always creates a new object and intern returns the pooled one; compile-time constant concatenation is pooled, runtime concatenation is not. Since Java 7 the pool is on the heap. I never compare strings with ==, and to cut duplicate strings I use G1 String Deduplication rather than manual intern."

@@@ bj-thread-heap-dump | Phân tích thread dump và heap dump thế nào? Tìm deadlock, thread bị kẹt và memory leak. / How do you analyse thread dumps and heap dumps? Finding deadlocks, stuck threads and memory leaks. | java | java,jvm,thread-dump,heap-dump,jstack,jcmd,memory-leak,production | qa | JVM và bộ nhớ
### Tiếng Việt

**Nó là gì?**
- **Thread dump:** ảnh chụp **stack của mọi thread** tại một thời điểm: thread đang chạy dòng nào, đang giữ khóa nào, đang chờ khóa nào. Dùng khi ứng dụng **treo, chậm, CPU cao**.
- **Heap dump:** ảnh chụp **mọi object trên heap** và ai tham chiếu tới chúng. Dùng khi **bộ nhớ tăng dần** hoặc gặp `OutOfMemoryError`.

**Ví dụ đời thường:** thread dump như chụp ảnh cả văn phòng cùng lúc để xem ai đang làm gì, ai đang đứng chờ ai. Heap dump như kiểm kê toàn bộ kho để xem thứ gì chất đống và ai đang giữ không cho vứt.

**Lấy thread dump:**
```bash
jcmd <pid> Thread.print        # hoặc: jstack <pid>, hoặc kill -3 <pid> (in ra stdout)
```
Lấy **3 lần, cách nhau 5 tới 10 giây**: thread nào đứng yên ở cùng một dòng qua cả 3 lần mới thật sự là bị kẹt.

**Đọc thread dump:**
- **Trạng thái:** `RUNNABLE` (đang chạy hoặc đang chờ I/O), `BLOCKED` (chờ vào `synchronized`), `WAITING` / `TIMED_WAITING` (chờ `wait`, `park`, `sleep`).
- **Deadlock:** JVM tự phát hiện và in ở cuối. Đã tạo thật hai thread chuyển tiền khóa chéo, và `jstack` in ra:
```text
Found one Java-level deadlock:
"transfer-1to2":
  waiting to lock monitor ... (a java.lang.Object), which is held by "transfer-2to1"
"transfer-2to1":
  waiting to lock monitor ... (a java.lang.Object), which is held by "transfer-1to2"
...
	at Dead.lambda$main$0(Dead.java:6)
	- waiting to lock <0x...0428>
	- locked <0x...d218>
Found 1 deadlock.
```
  Cách sửa: khóa theo thứ tự cố định, ví dụ ID tài khoản nhỏ hơn trước ([Deadlock](#concurrency-17)).
- **Pool cạn:** cả 200 thread Tomcat đều ở `WAITING` trong `HikariPool.getConnection`, nghĩa là pool database cạn hoặc có connection bị giữ quá lâu.
- **CPU cao:** `top -H -p <pid>` tìm thread tốn CPU, đổi thread ID sang hệ hex, rồi tìm `nid=0x...` tương ứng trong dump.
- **Đặt tên thread** (`transfer-worker-1` thay vì `pool-3-thread-7`) giúp đọc dump nhanh hơn nhiều.

**Lấy heap dump:**
```bash
jcmd <pid> GC.class_histogram | head -20    # nhanh, nhẹ: đếm object theo class
jcmd <pid> GC.heap_dump /tmp/heap.hprof      # đầy đủ, nặng; dừng ứng dụng một lúc
# luôn bật sẵn trên production:
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps
```
**Cảnh báo:** heap dump chứa **mọi dữ liệu trong bộ nhớ**, gồm số tài khoản, token và dữ liệu khách hàng. Ở ngân hàng, phải xử lý file này như dữ liệu nhạy cảm: lưu có mã hóa, giới hạn người truy cập, xóa sau khi phân tích.

**Đọc heap dump (Eclipse MAT, VisualVM, IntelliJ):**
- **Histogram:** class nào chiếm nhiều nhất. Đã tạo một cache `HashMap` không bao giờ xóa với 20.000 entry; histogram cho `[B` (mảng byte) 21,8 MB và 21.025 `HashMap$Node`.
- **Dominator tree / retained size:** object nào **giữ** nhiều bộ nhớ nhất nếu nó bị thu hồi.
- **Path to GC roots:** chuỗi tham chiếu từ gốc (biến `static`, thread, `ThreadLocal`) tới object bị rò rỉ. Đây là câu trả lời cho "ai đang giữ nó".
- So sánh **hai dump cách nhau một khoảng**: class nào tăng liên tục là nghi phạm.

**Nguyên nhân rò rỉ hay gặp:** map hoặc cache `static` không có giới hạn hay TTL; listener đăng ký mà không hủy; `ThreadLocal` không `remove()` trong thread pool ([ThreadLocal leak](#jc-threadlocal-leak)); key của `HashMap` bị đổi sau khi đưa vào.

**Câu nói ngắn:** "Thread dump bằng jcmd Thread.print, lấy ba lần cách nhau vài giây; JVM tự in deadlock kèm thread nào giữ khóa nào, còn pool cạn thì thấy hàng trăm thread WAITING cùng một chỗ. Heap dump bằng jcmd GC.heap_dump, luôn bật HeapDumpOnOutOfMemoryError; tôi đọc histogram, dominator tree và path to GC roots để biết ai đang giữ object. Ở ngân hàng, heap dump là dữ liệu nhạy cảm và phải được bảo vệ như dữ liệu khách hàng."

### English

**What it is:**
- **Thread dump:** a snapshot of **every thread's stack** at one moment: which line each runs, which locks it holds and waits for. Used when the app **hangs, is slow, or burns CPU**.
- **Heap dump:** a snapshot of **every object on the heap** and who references it. Used when **memory keeps growing** or on `OutOfMemoryError`.

**Everyday example:** a thread dump is a photo of the whole office at one instant, showing who is working on what and who is waiting for whom. A heap dump is a full stock-take of the warehouse, showing what is piling up and who is keeping it from being thrown out.

**Taking a thread dump:**
```bash
jcmd <pid> Thread.print        # or: jstack <pid>, or kill -3 <pid> (printed to stdout)
```
Take **3, 5 to 10 seconds apart**: only a thread stuck on the same line in all 3 is really stuck.

**Reading a thread dump:**
- **States:** `RUNNABLE` (running or waiting on I/O), `BLOCKED` (waiting to enter `synchronized`), `WAITING` / `TIMED_WAITING` (in `wait`, `park`, `sleep`).
- **Deadlock:** the JVM detects it and prints it at the end. Two transfer threads were made to lock in opposite order, and `jstack` printed:
```text
Found one Java-level deadlock:
"transfer-1to2":
  waiting to lock monitor ... (a java.lang.Object), which is held by "transfer-2to1"
"transfer-2to1":
  waiting to lock monitor ... (a java.lang.Object), which is held by "transfer-1to2"
...
	at Dead.lambda$main$0(Dead.java:6)
	- waiting to lock <0x...0428>
	- locked <0x...d218>
Found 1 deadlock.
```
  Fix: lock in a fixed order, for example the smaller account ID first ([Deadlock](#concurrency-17)).
- **Pool exhaustion:** all 200 Tomcat threads `WAITING` in `HikariPool.getConnection` means the database pool is exhausted or connections are held too long.
- **High CPU:** `top -H -p <pid>` finds the hot thread; convert its ID to hex and find the matching `nid=0x...` in the dump.
- **Name your threads** (`transfer-worker-1`, not `pool-3-thread-7`) to make dumps far easier to read.

**Taking a heap dump:**
```bash
jcmd <pid> GC.class_histogram | head -20    # fast and light: object counts per class
jcmd <pid> GC.heap_dump /tmp/heap.hprof      # complete and heavy; pauses the app briefly
# always enabled in production:
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps
```
**Warning:** a heap dump contains **everything in memory**, including account numbers, tokens and customer data. At a bank, treat the file as sensitive data: store it encrypted, restrict access, delete it after analysis.

**Reading a heap dump (Eclipse MAT, VisualVM, IntelliJ):**
- **Histogram:** which classes take the most space. A never-evicted `HashMap` cache with 20,000 entries showed `[B` (byte arrays) at 21.8 MB and 21,025 `HashMap$Node`.
- **Dominator tree / retained size:** which object would free the most memory if it were collected.
- **Path to GC roots:** the reference chain from a root (a `static` field, a thread, a `ThreadLocal`) to the leaked object. This answers "who is holding it".
- Compare **two dumps taken some time apart**: classes that keep growing are the suspects.

**Common leak causes:** unbounded `static` maps or caches with no limit or TTL; listeners registered and never removed; `ThreadLocal` without `remove()` in thread pools ([ThreadLocal leaks](#jc-threadlocal-leak)); `HashMap` keys mutated after insertion.

**One-line summary:** "Thread dumps with jcmd Thread.print, three of them a few seconds apart; the JVM prints deadlocks with which thread holds which lock, and an exhausted pool shows hundreds of threads WAITING in the same place. Heap dumps with jcmd GC.heap_dump, with HeapDumpOnOutOfMemoryError always on; I read the histogram, the dominator tree and the path to GC roots to see who holds the objects. At a bank, a heap dump is sensitive data and must be protected like customer data."

@@@ bj-bigdecimal | BigDecimal và double trong Java: tạo, so sánh, chia, làm tròn tiền tệ và chia tiền không mất xu. / BigDecimal vs double in Java: creating, comparing, dividing, rounding currency and splitting without losing a cent. | java | java,bigdecimal,money,rounding,fintech,banking | qa | Collections và ngôn ngữ
### Tiếng Việt

**Nó là gì?** `double` là số nhị phân dấu phẩy động: nhanh, nhưng **không biểu diễn chính xác** được phần lớn số thập phân như 0,1. `BigDecimal` lưu **số nguyên tùy ý kèm scale** (số chữ số sau dấu phẩy), nên tính toán thập phân **chính xác** và cho bạn chọn cách làm tròn.

**Ví dụ đời thường:** `double` như đo vải bằng gang tay: mỗi lần lệch một chút, cộng một triệu lần thì lệch thấy rõ. `BigDecimal` như đếm từng đồng xu.

**Nó chạy ra sao (đã chạy trên JDK 21):**
```java
0.1 + 0.2                          // 0.30000000000000004
// cộng 0.1 một triệu lần bằng double   // 100000.00000133288
new BigDecimal(0.1)                // 0.1000000000000000055511151231257827021181583404541015625
BigDecimal.valueOf(0.1)            // 0.1
new BigDecimal("0.1")              // 0.1  <- cách đúng: tạo từ chuỗi
```

**Năm bẫy của BigDecimal:**
1. **`new BigDecimal(double)`** mang theo sai số của double. Dùng `new BigDecimal("...")` hoặc `BigDecimal.valueOf(double)`.
2. **`equals` so cả scale:** `2.0` và `2.00` có `equals` là `false` nhưng `compareTo` là `0`. Hệ quả: `HashSet` chứa cả hai thành **2 phần tử**. So sánh giá trị luôn dùng `compareTo`; key của map thì chuẩn hóa scale trước (`setScale(2)`), cẩn thận với `stripTrailingZeros` vì `100` thành `1E+2`.
3. **`divide` không có scale** với kết quả vô hạn (1/3) ném `ArithmeticException: Non-terminating decimal expansion`. Luôn ghi rõ: `a.divide(b, 2, RoundingMode.HALF_EVEN)`.
4. **Bất biến:** `a.add(b)` trả object mới; viết `a.add(b);` mà không gán là không có tác dụng.
5. **Chậm và tốn bộ nhớ** hơn `long` nhiều lần; trên đường nóng (khớp lệnh, tính toán hàng triệu dòng) thì dùng `long` theo đơn vị nhỏ nhất.

**Làm tròn: HALF_UP và HALF_EVEN:**

| Giá trị | HALF_UP | HALF_EVEN (banker's) |
|---|---|---|
| 2.345 | 2.35 | 2.34 |
| 2.355 | 2.36 | 2.36 |
| 2.365 | 2.37 | 2.36 |

HALF_UP luôn làm tròn số 5 lên, nên **lệch có hệ thống**. Đã kiểm chứng: cộng 100 giá trị 0.005, 0.015, …, 0.995 (tổng thật là 50,000), làm tròn từng giá trị tới 2 chữ số rồi cộng lại thì **HALF_UP được 50.50, HALF_EVEN được đúng 50.00**. Dùng chế độ mà nghiệp vụ hoặc quy định yêu cầu; không có thì HALF_EVEN là lựa chọn an toàn cho các phép tính lặp lại.

**Tiền tệ có số chữ số thập phân khác nhau:** `Currency.getInstance("VND").getDefaultFractionDigits()` là **0**, JPY là 0, USD là 2. Không bao giờ hard-code 2 chữ số; lưu mã tiền tệ cạnh số tiền, hoặc dùng thư viện Money and Currency API (JSR 354, cài đặt Moneta).

**Chia tiền không mất xu:**
```java
static List<BigDecimal> split(BigDecimal total, int n) {
    long cents = total.movePointRight(2).longValueExact();
    long base = cents / n, rem = cents % n;
    List<BigDecimal> out = new ArrayList<>();
    for (int i = 0; i < n; i++) out.add(BigDecimal.valueOf(base + (i < rem ? 1 : 0), 2));
    return out;
}
// split(100.00, 3) = [33.34, 33.33, 33.33], tổng đúng 100.00
```

**Trong database:** `NUMERIC(19,4)` trong PostgreSQL, ánh xạ sang `BigDecimal` trong JPA (`@Column(precision = 19, scale = 4)`); không bao giờ dùng `FLOAT` hay `DOUBLE PRECISION` cho tiền. Lý do giữ 4 chữ số: các bước trung gian (lãi, phí theo phần trăm, tỷ giá) cần chính xác hơn, rồi mới làm tròn **một lần** khi ghi sổ.

**Câu nói ngắn:** "double không biểu diễn chính xác 0,1, nên tiền dùng BigDecimal tạo từ chuỗi, hoặc long theo đơn vị nhỏ nhất ở đường nóng. Bẫy của BigDecimal: equals so cả scale nên so sánh bằng compareTo, divide phải có scale và RoundingMode, và nó bất biến. Tôi làm tròn một lần ở cuối, dùng HALF_EVEN nếu nghiệp vụ không yêu cầu khác vì HALF_UP lệch có hệ thống, lấy số chữ số theo từng loại tiền tệ, và phân phần dư khi chia tiền."

### English

**What it is:** `double` is binary floating point: fast, but **cannot represent** most decimals such as 0.1 exactly. `BigDecimal` stores **an arbitrary integer plus a scale** (digits after the point), so decimal arithmetic is **exact** and you choose how to round.

**Everyday example:** `double` is measuring cloth by hand spans: each measurement is a little off, and over a million of them the error shows. `BigDecimal` is counting every coin.

**How it runs (run on JDK 21):**
```java
0.1 + 0.2                          // 0.30000000000000004
// adding 0.1 one million times as double   // 100000.00000133288
new BigDecimal(0.1)                // 0.1000000000000000055511151231257827021181583404541015625
BigDecimal.valueOf(0.1)            // 0.1
new BigDecimal("0.1")              // 0.1  <- the right way: from a string
```

**Five BigDecimal traps:**
1. **`new BigDecimal(double)`** carries the double's error. Use `new BigDecimal("...")` or `BigDecimal.valueOf(double)`.
2. **`equals` compares scale too:** `2.0` and `2.00` have `equals` false but `compareTo` 0. As a result a `HashSet` holding both has **2 elements**. Compare values with `compareTo`; normalise scale before using as a map key (`setScale(2)`), and beware `stripTrailingZeros`, which turns `100` into `1E+2`.
3. **`divide` without a scale** on a non-terminating result (1/3) throws `ArithmeticException: Non-terminating decimal expansion`. Always be explicit: `a.divide(b, 2, RoundingMode.HALF_EVEN)`.
4. **Immutable:** `a.add(b)` returns a new object; `a.add(b);` without assignment does nothing.
5. **Much slower and heavier** than `long`; on hot paths (order matching, millions of rows) use `long` in minor units.

**Rounding: HALF_UP vs HALF_EVEN:**

| Value | HALF_UP | HALF_EVEN (banker's) |
|---|---|---|
| 2.345 | 2.35 | 2.34 |
| 2.355 | 2.36 | 2.36 |
| 2.365 | 2.37 | 2.36 |

HALF_UP always rounds a 5 up, so it is **systematically biased**. Verified: summing 100 values 0.005, 0.015, …, 0.995 (true total 50.000), each rounded to 2 decimals first, gave **50.50 with HALF_UP and exactly 50.00 with HALF_EVEN**. Use whatever the business or regulation specifies; absent that, HALF_EVEN is the safe choice for repeated calculations.

**Currencies have different decimal places:** `Currency.getInstance("VND").getDefaultFractionDigits()` is **0**, JPY is 0, USD is 2. Never hard-code 2 decimals; store the currency code with the amount, or use the Money and Currency API (JSR 354, implemented by Moneta).

**Splitting without losing a cent:**
```java
static List<BigDecimal> split(BigDecimal total, int n) {
    long cents = total.movePointRight(2).longValueExact();
    long base = cents / n, rem = cents % n;
    List<BigDecimal> out = new ArrayList<>();
    for (int i = 0; i < n; i++) out.add(BigDecimal.valueOf(base + (i < rem ? 1 : 0), 2));
    return out;
}
// split(100.00, 3) = [33.34, 33.33, 33.33], totalling exactly 100.00
```

**In the database:** `NUMERIC(19,4)` in PostgreSQL, mapped to `BigDecimal` in JPA (`@Column(precision = 19, scale = 4)`); never `FLOAT` or `DOUBLE PRECISION` for money. Why 4 decimals: intermediate steps (interest, percentage fees, FX rates) need extra precision, and you round **once** when posting.

**One-line summary:** "double can't represent 0.1 exactly, so money uses BigDecimal created from strings, or long minor units on hot paths. BigDecimal traps: equals compares scale so I compare with compareTo, divide needs a scale and RoundingMode, and it's immutable. I round once at the end, with HALF_EVEN unless the business says otherwise because HALF_UP is biased, take decimal places from each currency, and allocate the remainder when splitting."

@@@ bj-composite-index | Composite index: thứ tự cột, quy tắc leftmost prefix, equality trước range, và ORDER BY không cần sort. / Composite indexes: column order, the leftmost-prefix rule, equality before range, and ORDER BY without a sort. | data | sql,index,composite-index,postgresql,performance | qa | Database
### Tiếng Việt

**Nó là gì?** Composite index (index nhiều cột) là một B-tree sắp xếp theo **cột thứ nhất, rồi cột thứ hai trong cùng giá trị cột thứ nhất**, và cứ thế tiếp. **Thứ tự cột quyết định** index dùng được cho câu query nào.

**Ví dụ đời thường:** danh bạ điện thoại sắp theo **họ, rồi tên**. Tìm "Nguyễn" rất nhanh; tìm "Nguyễn Sơn" còn nhanh hơn. Nhưng tìm mọi người tên "Sơn" bất kể họ thì danh bạ vô dụng, phải lật từng trang.

**Các quy tắc, đã kiểm chứng trên PostgreSQL 16** với bảng `orders` 300.000 dòng và index `(customer_id, created_at)`:

| Câu query | Kế hoạch thực tế |
|---|---|
| `WHERE customer_id = 42` | Dùng index |
| `WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 10` | `Index Scan Backward`, **không có bước Sort** |
| `WHERE created_at > now() - '1 day'` (chỉ cột thứ hai) | `Parallel Seq Scan`: **không dùng được index** |
| `WHERE customer_id = 42 AND status = 'PAID'` | Dùng index cho `customer_id`, lọc `status` sau |
| `WHERE customer_id + 0 = 42` (hàm hoặc phép tính trên cột) | `Seq Scan`: index bị bỏ qua |

1. **Leftmost prefix:** index `(a, b, c)` phục vụ được `a`, `a, b`, và `a, b, c`, nhưng **không** phục vụ hiệu quả `b` hay `c` đứng một mình. (PostgreSQL 18 thêm skip scan cho B-tree, giúp được trường hợp cột đầu có ít giá trị khác nhau; MySQL 8.0.13 cũng có skip scan. Đừng dựa vào nó khi thiết kế.)
2. **Equality trước, range sau:** với `WHERE status = 'PAID' AND created_at > ...`, index `(status, created_at)` đọc **35 trang index**, còn `(created_at, status)` đọc **101 trang** cho cùng 8.237 dòng kết quả. Lý do: cột range đứng trước thì mọi giá trị sau nó bị trải ra, index không còn "nhảy" thẳng vào đúng đoạn được.
3. **Index phục vụ cả ORDER BY:** `WHERE a = ? ORDER BY b` với index `(a, b)` lấy sẵn theo thứ tự, nên `LIMIT 10` chỉ đọc 10 dòng. Đây là mẫu chuẩn cho "lịch sử giao dịch mới nhất của một tài khoản".
4. **Không bọc cột trong hàm:** `WHERE date(created_at) = ...` hay `LOWER(email) = ...` làm mất index; viết thành range (`created_at >= '2026-12-01' AND created_at < '2026-12-02'`) hoặc tạo expression index.
5. **Covering index:** thêm cột cần trả về bằng `INCLUDE` để có index-only scan ([covering index](#database-12)).

**Ví dụ ngân hàng:** bảng `transactions` với query "giao dịch 30 ngày gần nhất của một tài khoản, mới nhất trước": index `(account_id, created_at DESC) INCLUDE (amount, type)`.

**Nhược điểm:** mỗi index làm **chậm thao tác ghi** (INSERT, UPDATE cột trong index) và tốn dung lượng; index `(a, b)` đã có thì index riêng `(a)` thường thừa.

**Cách kiểm tra:** luôn đọc `EXPLAIN (ANALYZE, BUFFERS)` trên dữ liệu thật về kích thước và phân bố, không đoán ([vì sao index không được dùng](#database-11), [tối ưu query chậm](#db-query-optimization)).

**Câu nói ngắn:** "Composite index sắp theo cột đầu rồi mới tới cột sau, nên dùng được cho mọi tiền tố tính từ trái mà không dùng được cho cột thứ hai đứng một mình. Tôi đặt cột so sánh bằng trước cột range, vì trên PostgreSQL đo thấy đọc ít index gần ba lần; tận dụng index cho ORDER BY cộng LIMIT để khỏi sort; không bọc cột trong hàm; và kiểm chứng bằng EXPLAIN ANALYZE thay vì đoán."

### English

**What it is:** a composite (multi-column) index is a B-tree sorted by **the first column, then the second within each first-column value**, and so on. **Column order decides** which queries it can serve.

**Everyday example:** a phone book sorted by **surname, then given name**. Finding "Nguyen" is fast; "Nguyen Son" even faster. But finding everyone named "Son" regardless of surname makes the book useless; you flip every page.

**The rules, verified on PostgreSQL 16** with a 300,000-row `orders` table and an index on `(customer_id, created_at)`:

| Query | Actual plan |
|---|---|
| `WHERE customer_id = 42` | Uses the index |
| `WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 10` | `Index Scan Backward`, **no Sort step** |
| `WHERE created_at > now() - '1 day'` (second column only) | `Parallel Seq Scan`: **index unusable** |
| `WHERE customer_id = 42 AND status = 'PAID'` | Index on `customer_id`, `status` filtered after |
| `WHERE customer_id + 0 = 42` (function or arithmetic on the column) | `Seq Scan`: index ignored |

1. **Leftmost prefix:** an index on `(a, b, c)` serves `a`, `a, b` and `a, b, c`, but **not** `b` or `c` alone efficiently. (PostgreSQL 18 adds B-tree skip scan, which helps when the leading column has few distinct values; MySQL 8.0.13 also has skip scan. Don't design around it.)
2. **Equality before range:** for `WHERE status = 'PAID' AND created_at > ...`, an index on `(status, created_at)` read **35 index pages**, while `(created_at, status)` read **101** for the same 8,237 result rows. Why: with the range column first, everything after it is scattered, so the index can no longer jump straight to one contiguous stretch.
3. **The index can serve ORDER BY:** `WHERE a = ? ORDER BY b` with an index on `(a, b)` comes back already ordered, so `LIMIT 10` reads just 10 rows. It is the standard pattern for "an account's latest transactions".
4. **Don't wrap the column in a function:** `WHERE date(created_at) = ...` or `LOWER(email) = ...` loses the index; write a range (`created_at >= '2026-12-01' AND created_at < '2026-12-02'`) or create an expression index.
5. **Covering index:** add returned columns with `INCLUDE` for an index-only scan ([covering indexes](#database-12)).

**Banking example:** a `transactions` table queried for "an account's last 30 days, newest first": an index on `(account_id, created_at DESC) INCLUDE (amount, type)`.

**Cons:** every index **slows writes** (INSERTs, UPDATEs of indexed columns) and takes space; with `(a, b)` in place, a separate `(a)` index is usually redundant.

**How to check:** always read `EXPLAIN (ANALYZE, BUFFERS)` on data of realistic size and distribution; don't guess ([why an index isn't used](#database-11), [optimising slow queries](#db-query-optimization)).

**One-line summary:** "A composite index sorts by the first column, then the next, so it serves every leftmost prefix but not the second column alone. I put equality columns before range columns, which on PostgreSQL read almost three times fewer index pages; use the index for ORDER BY plus LIMIT to skip the sort; never wrap columns in functions; and verify with EXPLAIN ANALYZE instead of guessing."

@@@ bj-select-for-update | SELECT ... FOR UPDATE: khóa dòng, NOWAIT, SKIP LOCKED, lock_timeout và chống deadlock khi chuyển tiền. / SELECT ... FOR UPDATE: row locks, NOWAIT, SKIP LOCKED, lock_timeout, and avoiding deadlocks in transfers. | data | sql,locking,postgresql,for-update,deadlock,banking | qa | Database
### Tiếng Việt

**Nó là gì?** `SELECT ... FOR UPDATE` đọc các dòng **và khóa chúng** tới hết transaction. Transaction khác muốn sửa, xóa hoặc cũng `FOR UPDATE` những dòng đó phải **chờ**. Người chỉ đọc thường (`SELECT` không khóa) vẫn đọc được nhờ MVCC. Đây là **khóa bi quan** (pessimistic locking) ([optimistic và pessimistic](#database-14)).

**Ví dụ đời thường:** cầm sổ tiết kiệm lên quầy: trong lúc nhân viên đang xử lý cuốn sổ của bạn, không ai khác rút tiền từ sổ đó được. Người khác vẫn xem được số dư in trên bảng.

**Vì sao cần: lost update, đã chạy thật trên PostgreSQL 16.** Số dư 100, hai transaction cùng rút 80 theo mẫu "đọc số dư, kiểm tra, ghi số dư mới":

| Cách đọc | Kết quả |
|---|---|
| `SELECT balance` (không khóa) | **Cả hai đều thành công**, số dư cuối 20: mất một lần cập nhật, ngân hàng mất 80 |
| `SELECT balance ... FOR UPDATE` | Một thành công, cái thứ hai chờ, đọc thấy 20 và bị từ chối vì không đủ tiền |

**Các biến thể:**
- `FOR UPDATE NOWAIT`: không chờ, **lỗi ngay** nếu dòng đang bị khóa (đã chạy: `LockNotAvailable`). Hợp khi muốn báo "đang xử lý, thử lại sau" thay vì treo request.
- `FOR UPDATE SKIP LOCKED`: **bỏ qua** dòng đang bị khóa, trả về các dòng còn lại (đã chạy: dòng 1 bị khóa, truy vấn trả về `[2, 3]`). Đây là cách làm **hàng đợi công việc trên database**: nhiều worker cùng lấy việc mà không giẫm chân nhau.
- `SET lock_timeout = '300ms'`: chờ tối đa một khoảng rồi lỗi (đã chạy: hủy sau 0,30 giây). Nên luôn đặt, để một transaction kẹt không kéo cạn cả connection pool.
- `FOR NO KEY UPDATE` / `FOR SHARE`: khóa nhẹ hơn. `FOR UPDATE` chặn cả việc chèn dòng con có khóa ngoại trỏ tới dòng này, còn `FOR NO KEY UPDATE` thì không, nên giảm tranh chấp khi chỉ sửa số dư.

**Deadlock khi chuyển tiền, đã chạy thật:** transaction A khóa tài khoản 1 rồi tới 3; transaction B khóa 3 rồi tới 1. PostgreSQL phát hiện vòng chờ (sau `deadlock_timeout`, mặc định 1 giây), **hủy một transaction** với `DeadlockDetected`, cái còn lại commit. Khi cả hai **khóa theo cùng thứ tự** (ID nhỏ trước) thì cả hai đều commit.
```sql
BEGIN;
SELECT id, balance FROM account
 WHERE id IN (:from, :to)
 ORDER BY id                 -- khóa theo thứ tự cố định: không deadlock
 FOR UPDATE;
-- kiểm tra số dư, ghi hai bút toán kép, cập nhật số dư
COMMIT;
```

**Quy tắc thực tế:**
- **Transaction ngắn:** không gọi API ngoài, không gửi Kafka khi đang giữ khóa (dùng outbox).
- Khóa theo **thứ tự cố định**, đặt `lock_timeout`, và **retry** khi gặp deadlock hay serialization failure (SQLSTATE `40P01`, `40001`), kèm idempotency key để retry không trừ tiền hai lần.
- **Khi nào dùng cách khác:** tranh chấp thấp thì dùng optimistic locking (cột `version`); chỉ trừ tiền đơn giản thì một câu nguyên tử `UPDATE account SET balance = balance - :amt WHERE id = :id AND balance >= :amt`, rồi kiểm tra số dòng bị ảnh hưởng, đã đủ mà không cần đọc trước.
- Trong Spring: `@Lock(LockModeType.PESSIMISTIC_WRITE)` trên method của repository sinh ra `FOR UPDATE`, và **phải nằm trong `@Transactional`** ([@Transactional bên trong](#spring-3)).
- Nhiều instance service thì `synchronized` trong Java **không đủ**; khóa phải nằm ở database ([Race condition](#go-race)).

**Câu nói ngắn:** "FOR UPDATE khóa dòng tới hết transaction, ngăn lost update trong mẫu đọc, kiểm tra, ghi; trên PostgreSQL tôi đo thấy không khóa thì hai lần rút 80 từ 100 đều thành công. NOWAIT để lỗi ngay, SKIP LOCKED để làm hàng đợi công việc, lock_timeout để không cạn pool. Khi chuyển tiền tôi khóa hai tài khoản theo ID tăng dần để không deadlock, giữ transaction ngắn, và retry deadlock kèm idempotency key; nếu chỉ trừ số dư thì một câu UPDATE có điều kiện là đủ."

### English

**What it is:** `SELECT ... FOR UPDATE` reads rows **and locks them** until the transaction ends. Other transactions wanting to update, delete or also `FOR UPDATE` those rows must **wait**. Plain readers (`SELECT` without locks) still read thanks to MVCC. This is **pessimistic locking** ([optimistic vs pessimistic](#database-14)).

**Everyday example:** taking your passbook to the counter: while the clerk handles your book, nobody else can withdraw from it. Others can still see the balance shown on the board.

**Why it's needed: the lost update, run on PostgreSQL 16.** Balance 100, two transactions each withdrawing 80 with "read balance, check, write new balance":

| Read | Result |
|---|---|
| `SELECT balance` (no lock) | **Both succeed**, final balance 20: one update lost, the bank loses 80 |
| `SELECT balance ... FOR UPDATE` | One succeeds; the second waits, reads 20 and is rejected for insufficient funds |

**Variants:**
- `FOR UPDATE NOWAIT`: don't wait, **fail immediately** if the row is locked (run: `LockNotAvailable`). Good for answering "being processed, try again" instead of hanging the request.
- `FOR UPDATE SKIP LOCKED`: **skip** locked rows and return the rest (run: with row 1 locked it returned `[2, 3]`). This is how you build a **job queue on the database**: many workers take jobs without stepping on each other.
- `SET lock_timeout = '300ms'`: wait at most that long, then fail (run: cancelled after 0.30 s). Always set it, so one stuck transaction cannot drain the connection pool.
- `FOR NO KEY UPDATE` / `FOR SHARE`: lighter locks. `FOR UPDATE` also blocks inserting child rows whose foreign key references this row; `FOR NO KEY UPDATE` does not, which cuts contention when you only change the balance.

**Deadlock in transfers, run for real:** transaction A locks account 1 then 3; transaction B locks 3 then 1. PostgreSQL detects the cycle (after `deadlock_timeout`, 1 second by default), **aborts one** with `DeadlockDetected`, and the other commits. When both **lock in the same order** (smaller ID first), both commit.
```sql
BEGIN;
SELECT id, balance FROM account
 WHERE id IN (:from, :to)
 ORDER BY id                 -- lock in a fixed order: no deadlock
 FOR UPDATE;
-- check the balance, write the double-entry postings, update balances
COMMIT;
```

**Practical rules:**
- **Short transactions:** no external API calls and no Kafka sends while holding locks (use an outbox).
- Lock in a **fixed order**, set `lock_timeout`, and **retry** on deadlock or serialisation failure (SQLSTATE `40P01`, `40001`), with an idempotency key so a retry never debits twice.
- **When to use something else:** under low contention, optimistic locking (a `version` column); for a simple debit, one atomic `UPDATE account SET balance = balance - :amt WHERE id = :id AND balance >= :amt`, then checking the affected row count, is enough without reading first.
- In Spring: `@Lock(LockModeType.PESSIMISTIC_WRITE)` on a repository method generates `FOR UPDATE`, and it **must run inside `@Transactional`** ([@Transactional internals](#spring-3)).
- With several service instances, Java `synchronized` is **not enough**; the lock must live in the database ([Race conditions](#go-race)).

**One-line summary:** "FOR UPDATE locks rows until the transaction ends, preventing lost updates in read-check-write; on PostgreSQL I measured that without it two 80 withdrawals from 100 both succeed. NOWAIT fails fast, SKIP LOCKED builds job queues, lock_timeout protects the pool. For transfers I lock both accounts in ascending ID order to avoid deadlock, keep transactions short, and retry deadlocks with an idempotency key; for a plain debit a conditional UPDATE is enough."

@@@ sd-order-book | Thiết kế Order Book (sổ lệnh) và matching engine: khớp lệnh theo giá rồi thời gian, cấu trúc dữ liệu, hủy lệnh, mở rộng. / Design an order book and matching engine: price-time priority, data structures, cancellation, scaling. | arch | system-design,lld,order-book,matching-engine,trading,banking,fintech | qa | Low-level design
### Tiếng Việt

**Nó là gì?** Order book là danh sách các **lệnh mua (bid)** và **lệnh bán (ask)** đang chờ cho một mã (cổ phiếu, cặp tiền). **Matching engine** nhận lệnh mới và khớp nó với lệnh đối ứng theo **ưu tiên giá, rồi thời gian** (price-time priority, hay FIFO).

**Ví dụ đời thường:** chợ cá. Người mua hô giá cao nhất được phục vụ trước; cùng giá thì ai đến trước được trước. Người bán chịu giá thấp nhất được chọn trước. Khi giá mua cao nhất lớn hơn hoặc bằng giá bán thấp nhất thì hai bên chốt.

**Yêu cầu nên hỏi lại:** chỉ lệnh giới hạn (limit), hay có cả lệnh thị trường (market), IOC, FOK? Một mã hay nhiều mã? Độ trễ mục tiêu? Có cần khôi phục sau sự cố không?

**Thành phần:**
- **Giá dùng số nguyên theo tick** (`long`), không dùng `double`, và không dùng `BigDecimal` trên đường nóng ([BigDecimal](#bj-bigdecimal)).
- **Hai phía:** `TreeMap<Long, ArrayDeque<Order>>`; bid sắp **giảm dần**, ask sắp **tăng dần**. Mỗi mức giá là một hàng đợi FIFO.
- `Map<orderId, Order>` để **hủy lệnh O(1)**: đánh dấu không còn hiệu lực, gỡ khỏi hàng đợi một cách lười (lazy) khi tới lượt.
- Tập các ID đã nhận, để gửi lại cùng một lệnh là **idempotent**.

**Nó chạy ra sao:**
1. Lệnh mua giá P, số lượng Q tới. Xem ask tốt nhất; nếu giá ask ≤ P thì khớp với lệnh **đầu hàng** ở mức giá đó.
2. Khớp tại **giá của lệnh đang nằm chờ** (người đến trước được giá của mình).
3. Khớp một phần (partial fill) thì giảm số lượng; lệnh đứng chờ hết số lượng thì bỏ khỏi hàng; mức giá rỗng thì bỏ khỏi TreeMap.
4. Lặp tới khi hết số lượng hoặc giá không còn khớp; phần còn lại nằm vào phía bid tại giá P.

```java
public List<Trade> placeLimit(long id, Side side, long price, long qty) {
    if (!seenIds.add(id)) return List.of();            // idempotent: lệnh trùng ID bị bỏ qua
    Order in = new Order(id, side, price, qty, seq++);
    List<Trade> trades = new ArrayList<>();
    TreeMap<Long, ArrayDeque<Order>> opposite = side == Side.BUY ? asks : bids;
    while (in.qty > 0 && !opposite.isEmpty()) {
        Map.Entry<Long, ArrayDeque<Order>> best = opposite.firstEntry();
        boolean crosses = side == Side.BUY ? best.getKey() <= price : best.getKey() >= price;
        if (!crosses) break;
        ArrayDeque<Order> level = best.getValue();
        Order resting = level.peekFirst();
        if (!resting.active) {                           // đã hủy: gỡ lười
            level.pollFirst();
            if (level.isEmpty()) opposite.pollFirstEntry();
            continue;
        }
        long fill = Math.min(in.qty, resting.qty);
        trades.add(side == Side.BUY ? new Trade(in.id, resting.id, resting.price, fill)
                                    : new Trade(resting.id, in.id, resting.price, fill));
        in.qty -= fill; resting.qty -= fill;
        if (resting.qty == 0) {
            resting.active = false; level.pollFirst(); byId.remove(resting.id);
            if (level.isEmpty()) opposite.pollFirstEntry();
        }
    }
    if (in.qty > 0) {
        (side == Side.BUY ? bids : asks).computeIfAbsent(price, p -> new ArrayDeque<>()).addLast(in);
        byId.put(id, in);
    }
    return trades;
}
```

**Đã kiểm chứng trên JDK 21:**
- Ví dụ: bán 5 @101, bán 5 @101, bán 5 @102, rồi mua 12 @102 khớp lần lượt 5 @101 (lệnh 1), 5 @101 (lệnh 2), 2 @102 (lệnh 3). Lệnh 3 còn 3 đứng chờ.
- So với một bản cài đặt ngây thơ (danh sách phẳng, quét tìm giá tốt nhất rồi lệnh sớm nhất) trên 300 lần chạy ngẫu nhiên, mỗi lần 300 thao tác đặt và hủy: **36.379 lệnh khớp giống hệt, 0 sai**. Sổ lệnh không bao giờ bị "chéo" (bid tốt nhất luôn nhỏ hơn ask tốt nhất), và tổng số lượng còn chờ luôn khớp.
- Lần kiểm tra ngẫu nhiên đầu tiên **bắt được một lỗi thật**: bản đầu chỉ kiểm tra ID trùng trong các lệnh còn chờ, nên gửi lại một lệnh **đã khớp hết** vẫn khớp lần nữa. Đã sửa bằng một tập ID riêng.
- 1 triệu lệnh ngẫu nhiên chạy hết khoảng **585 ms** trên một luồng, đo một lần trên máy dev. Đây không phải benchmark nghiêm túc.

**Độ phức tạp:** thêm lệnh vào mức giá mới O(log M) với M là số mức giá; mức giá đã có O(1) cộng thời gian tìm; mỗi lần khớp O(1); hủy O(1).

**Mở rộng lên hệ thống thật (HLD):**
- **Một luồng cho mỗi mã:** matching engine thường chạy **đơn luồng cho mỗi mã** (shard theo symbol) để thứ tự xác định và không cần khóa. Đa luồng trong một sổ lệnh vừa chậm vừa khó đúng.
- **Thứ tự và khôi phục:** mọi lệnh vào qua một **sequencer**, được ghi vào **log chỉ thêm vào cuối** (journal, hoặc Kafka với một partition cho mỗi mã) **trước khi** khớp. Sập thì nạp lại snapshot rồi phát lại log, và vì engine xác định nên ra đúng sổ lệnh cũ.
- **Đầu ra:** sự kiện khớp lệnh (trade) và thay đổi sổ lệnh phát ra cho market data, settlement và ledger. Khớp lệnh trong bộ nhớ; ghi sổ cái và thanh toán làm bất đồng bộ phía sau ([double-entry](#sd-double-entry)).
- **Kiểm soát rủi ro trước khi khớp:** đủ số dư hoặc hạn mức, giá nằm trong biên độ, giới hạn tần suất ([rate limiter](#lld-rate-limiter)).
- **Độ trễ cực thấp:** mẫu LMAX Disruptor (ring buffer), không cấp phát trên đường nóng, primitive collections.

**Câu nói ngắn:** "Mỗi phía là một TreeMap theo giá, bid giảm dần, ask tăng dần, mỗi mức giá là hàng đợi FIFO, nên khớp theo giá rồi tới thời gian và tại giá của lệnh đang chờ. Giá là long theo tick, hủy O(1) bằng map theo ID và gỡ lười, ID trùng bị bỏ qua. Ở quy mô thật, tôi chạy một luồng cho mỗi mã sau một sequencer, ghi log trước khi khớp để phát lại khi sập, và đẩy ledger cùng settlement sang bất đồng bộ."

### English

**What it is:** an order book is the list of resting **buy orders (bids)** and **sell orders (asks)** for one instrument (a stock, a currency pair). A **matching engine** takes new orders and matches them against the other side by **price, then time** priority (price-time, or FIFO).

**Everyday example:** a fish market. The buyer shouting the highest price is served first; at the same price, whoever came first goes first. The seller accepting the lowest price is picked first. When the highest bid reaches the lowest ask, the two sides trade.

**Questions to ask:** limit orders only, or also market, IOC, FOK? One instrument or many? Target latency? Must it recover after a crash?

**Components:**
- **Prices as integer ticks** (`long`), never `double`, and no `BigDecimal` on the hot path ([BigDecimal](#bj-bigdecimal)).
- **Two sides:** `TreeMap<Long, ArrayDeque<Order>>`; bids sorted **descending**, asks **ascending**. Each price level is a FIFO queue.
- A `Map<orderId, Order>` for **O(1) cancellation**: mark the order inactive and remove it lazily when it reaches the front.
- A set of accepted IDs, so resending the same order is **idempotent**.

**How it runs:**
1. A buy at price P for quantity Q arrives. Look at the best ask; if its price ≤ P, match against the order **at the front** of that level.
2. Trade at the **resting order's price** (whoever was there first gets their price).
3. On a partial fill, reduce quantities; a fully filled resting order leaves the queue; an empty level leaves the TreeMap.
4. Repeat until the quantity is used up or prices no longer cross; the remainder rests on the bid side at P.

```java
public List<Trade> placeLimit(long id, Side side, long price, long qty) {
    if (!seenIds.add(id)) return List.of();            // idempotent: a repeated ID is ignored
    Order in = new Order(id, side, price, qty, seq++);
    List<Trade> trades = new ArrayList<>();
    TreeMap<Long, ArrayDeque<Order>> opposite = side == Side.BUY ? asks : bids;
    while (in.qty > 0 && !opposite.isEmpty()) {
        Map.Entry<Long, ArrayDeque<Order>> best = opposite.firstEntry();
        boolean crosses = side == Side.BUY ? best.getKey() <= price : best.getKey() >= price;
        if (!crosses) break;
        ArrayDeque<Order> level = best.getValue();
        Order resting = level.peekFirst();
        if (!resting.active) {                           // cancelled: remove lazily
            level.pollFirst();
            if (level.isEmpty()) opposite.pollFirstEntry();
            continue;
        }
        long fill = Math.min(in.qty, resting.qty);
        trades.add(side == Side.BUY ? new Trade(in.id, resting.id, resting.price, fill)
                                    : new Trade(resting.id, in.id, resting.price, fill));
        in.qty -= fill; resting.qty -= fill;
        if (resting.qty == 0) {
            resting.active = false; level.pollFirst(); byId.remove(resting.id);
            if (level.isEmpty()) opposite.pollFirstEntry();
        }
    }
    if (in.qty > 0) {
        (side == Side.BUY ? bids : asks).computeIfAbsent(price, p -> new ArrayDeque<>()).addLast(in);
        byId.put(id, in);
    }
    return trades;
}
```

**Verified on JDK 21:**
- Example: sell 5 @101, sell 5 @101, sell 5 @102, then buy 12 @102 filled 5 @101 (order 1), 5 @101 (order 2), 2 @102 (order 3), leaving 3 of order 3 resting.
- Against a naive reference (a flat list, scanning for the best price then the earliest order) over 300 random runs of 300 place and cancel operations each: **36,379 trades identical, 0 failures**. The book was never crossed (the best bid always below the best ask), and the total resting quantity always matched.
- The first random run **caught a real bug**: the first version checked duplicate IDs only among resting orders, so resending an order that had **already filled completely** traded again. Fixed with a separate set of IDs.
- 1 million random orders took about **585 ms** on one thread, measured once on a dev machine. Not a rigorous benchmark.

**Complexity:** adding to a new price level is O(log M) for M price levels; an existing level O(1) plus the lookup; each fill O(1); cancel O(1).

**Scaling to a real system (HLD):**
- **One thread per instrument:** matching engines usually run **single-threaded per instrument** (sharded by symbol) for deterministic ordering with no locks. Multi-threading inside one book is slower and hard to get right.
- **Ordering and recovery:** every order passes through a **sequencer** and is written to an **append-only log** (a journal, or Kafka with one partition per symbol) **before** matching. After a crash, load a snapshot and replay the log; since the engine is deterministic, the same book comes back.
- **Outputs:** trade events and book updates go out to market data, settlement and the ledger. Matching happens in memory; ledger posting and settlement happen asynchronously behind it ([double-entry](#sd-double-entry)).
- **Pre-trade risk checks:** sufficient balance or limits, price within bands, rate limits ([rate limiter](#lld-rate-limiter)).
- **Ultra-low latency:** the LMAX Disruptor pattern (ring buffer), no allocation on the hot path, primitive collections.

**One-line summary:** "Each side is a TreeMap by price, bids descending and asks ascending, each level a FIFO queue, so matching is by price then time, at the resting order's price. Prices are long ticks, cancel is O(1) via a map by ID with lazy removal, and repeated IDs are ignored. At real scale I run one thread per instrument behind a sequencer, journal before matching so I can replay after a crash, and push the ledger and settlement downstream asynchronously."
