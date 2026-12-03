@@@ jc-thread-vs-runnable | Thread và Runnable khác nhau thế nào? Khi nào dùng Callable? / How do Thread and Runnable differ, and when do you use Callable? | java | thread,runnable,callable,executor,concurrency,r3guide | qa | Concurrency
### Tiếng Việt

**Trả lời ngắn:** `Thread` là **một luồng thực thi** (class, đại diện tài nguyên của hệ điều hành). `Runnable` là **một công việc cần chạy** (interface chỉ có `run()`). Nên **dùng `Runnable` (hoặc `Callable`) để mô tả công việc** và giao cho **Executor/thread pool** chạy, thay vì kế thừa `Thread`, vì: tách "việc gì" khỏi "chạy thế nào", không tốn mất khả năng **kế thừa** (Java chỉ đơn kế thừa), dùng được với **lambda** và **tái sử dụng thread**.

**1. So sánh**

| | `Thread` | `Runnable` |
|---|---|---|
| Bản chất | Class, một luồng | Functional interface, một tác vụ |
| Kế thừa/triển khai | `extends Thread` chiếm chỗ kế thừa duy nhất | `implements Runnable` vẫn kế thừa class khác được |
| Lambda | Không | `() -> doWork()` |
| Dùng với thread pool | Không tự nhiên | Có (`executor.submit(runnable)`) |
| Chia sẻ một tác vụ cho nhiều thread | Khó | Dễ (cùng một `Runnable`) |

**2. `start()` và `run()`**

- `thread.start()` **tạo luồng mới** rồi gọi `run()` trong luồng đó.
- Gọi trực tiếp `thread.run()` chỉ là **một lời gọi method thường** chạy trên luồng hiện tại, không có đa luồng. Đây là lỗi hay gặp.
- Gọi `start()` **hai lần** trên cùng một `Thread` ném `IllegalThreadStateException`.

**3. `Runnable` và `Callable`**

| | `Runnable` | `Callable<V>` |
|---|---|---|
| Trả giá trị | Không (`void run()`) | Có (`V call()`) |
| Ném checked exception | Không | Có (`throws Exception`) |
| Nhận kết quả | Không trực tiếp | Qua `Future<V>` hoặc `CompletableFuture` |

```java
ExecutorService pool = Executors.newFixedThreadPool(4);   // thực tế nên tự cấu hình ThreadPoolExecutor
Future<Integer> f = pool.submit(() -> compute());          // Callable
Integer result = f.get(2, TimeUnit.SECONDS);               // chờ có timeout, bắt ExecutionException
pool.shutdown();
```

**4. Cách dùng hiện đại**

- **Thread pool/Executor** thay vì `new Thread` mỗi lần (tạo luồng tốn kém, không giới hạn số lượng). Xem [Thread pool khi hàng đợi đầy](#jc-threadpool-queue-full).
- **`CompletableFuture`** để ghép các bước bất đồng bộ: [Chạy nhiều lời gọi song song](#concurrency-18).
- **Java 21 virtual threads:** `Thread.ofVirtual().start(runnable)` hoặc `Executors.newVirtualThreadPerTaskExecutor()` cho tác vụ I/O: [Virtual threads](#jn-virtual-threads).

**5. Khi nào vẫn kế thừa `Thread`?**

Hầu như không. Chỉ khi cần **thay đổi hành vi của chính luồng** (rất hiếm). Còn đặt tên, độ ưu tiên, daemon thì dùng `ThreadFactory` hoặc `Thread.Builder`.

**6. Các bẫy hay hỏi thêm**

- Dữ liệu dùng chung giữa các luồng cần **đồng bộ**: [Thread safety](#jc-thread-safety) · [Java Memory Model](#jc-jmm).
- Exception ném trong luồng **không về luồng gọi**; với `Executor.submit` nó nằm trong `Future` (nếu không `get()` thì bạn **không thấy** lỗi). Đặt `UncaughtExceptionHandler` hoặc bắt trong tác vụ.
- Luồng non-daemon giữ JVM sống; luôn `shutdown()` executor.

### English

**Short answer:** `Thread` is **a thread of execution** (a class, backed by an OS resource). `Runnable` is **a piece of work to run** (an interface with only `run()`). Prefer **`Runnable` (or `Callable`) to describe the work** and hand it to an **Executor/thread pool**, instead of extending `Thread`, because: it separates "what to do" from "how to run it", it does not use up your single **inheritance** slot, it works with **lambdas**, and it allows **thread reuse**.

**1. Comparison**

| | `Thread` | `Runnable` |
|---|---|---|
| Nature | A class, one thread | A functional interface, one task |
| Inheritance | `extends Thread` uses the only superclass slot | `implements Runnable` still lets you extend another class |
| Lambda | No | `() -> doWork()` |
| With thread pools | Not natural | Yes (`executor.submit(runnable)`) |
| Sharing one task across threads | Awkward | Easy (the same `Runnable`) |

**2. `start()` vs `run()`**

- `thread.start()` **creates a new thread** and calls `run()` on it.
- Calling `thread.run()` directly is **just an ordinary method call** on the current thread, with no concurrency. A common mistake.
- Calling `start()` **twice** on one `Thread` throws `IllegalThreadStateException`.

**3. `Runnable` vs `Callable`**

| | `Runnable` | `Callable<V>` |
|---|---|---|
| Returns a value | No (`void run()`) | Yes (`V call()`) |
| Throws checked exceptions | No | Yes (`throws Exception`) |
| Getting the result | Not directly | Through `Future<V>` or `CompletableFuture` |

```java
ExecutorService pool = Executors.newFixedThreadPool(4);   // in practice configure a ThreadPoolExecutor yourself
Future<Integer> f = pool.submit(() -> compute());          // Callable
Integer result = f.get(2, TimeUnit.SECONDS);               // wait with a timeout, handle ExecutionException
pool.shutdown();
```

**4. Modern usage**

- **Thread pools/Executors** instead of `new Thread` each time (threads are expensive and unbounded). See [Thread pool with a full queue](#jc-threadpool-queue-full).
- **`CompletableFuture`** to chain asynchronous steps: [Running several remote calls in parallel](#concurrency-18).
- **Java 21 virtual threads:** `Thread.ofVirtual().start(runnable)` or `Executors.newVirtualThreadPerTaskExecutor()` for I/O tasks: [Virtual threads](#jn-virtual-threads).

**5. When do you still extend `Thread`?**

Almost never; only to **change the behaviour of the thread itself** (very rare). For names, priorities and daemon status use a `ThreadFactory` or `Thread.Builder`.

**6. Traps often asked next**

- Data shared between threads needs **synchronisation**: [Thread safety](#jc-thread-safety) · [Java Memory Model](#jc-jmm).
- An exception thrown in a thread **does not return to the caller**; with `Executor.submit` it sits inside the `Future` (if you never call `get()` you **never see** the error). Set an `UncaughtExceptionHandler` or catch inside the task.
- Non-daemon threads keep the JVM alive; always `shutdown()` the executor.

@@@ jc-arraylist-vs-vector | ArrayList khác Vector thế nào? Vì sao Vector bị coi là legacy? / How does ArrayList differ from Vector, and why is Vector considered legacy? | java | arraylist,vector,collections,synchronized,r3guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** Cả hai đều là **danh sách dựa trên mảng động** (truy cập theo chỉ số O(1)). Khác biệt chính: **mọi method của `Vector` đều `synchronized`** (thread-safe từng thao tác, có từ JDK 1.0), còn `ArrayList` **không đồng bộ** (nhanh hơn, có từ Java 1.2). Hiện nay `Vector` là **legacy**: khóa từng method vừa **chậm** vừa **không đủ** để đảm bảo an toàn cho chuỗi thao tác.

**1. Bảng so sánh**

| | `ArrayList` | `Vector` |
|---|---|---|
| Đồng bộ | Không | Có, từng method (`synchronized`) |
| Hiệu năng đơn luồng | Nhanh hơn (không khóa) | Chậm hơn do khóa |
| Mở rộng khi đầy | Tăng ~**50%** (`old + old/2`) | Mặc định **gấp đôi**, hoặc theo `capacityIncrement` |
| Dung lượng mặc định | 10 (cấp phát lười khi thêm phần tử đầu tiên) | 10 |
| Iterator | Fail-fast | `iterator()` fail-fast; `Enumeration` **không** fail-fast |
| Từ phiên bản | Java 1.2 (Collections Framework) | Java 1.0 (được sửa để cài `List`) |

**2. Vì sao `Vector` không đủ an toàn**

Đồng bộ từng method **không làm cho chuỗi thao tác nguyên tử**:

```java
if (!vector.contains(x)) {     // check
    vector.add(x);              // then act: luồng khác có thể chen vào giữa
}
```

Hai luồng cùng qua bước kiểm tra rồi cùng thêm, dẫn đến trùng. Duyệt bằng iterator trong khi luồng khác sửa vẫn ném `ConcurrentModificationException`. Muốn đúng, bạn vẫn phải **tự khóa bên ngoài** cả khối, nên khóa trong từng method trở thành **chi phí thừa**.

**3. Dùng gì thay thế**

- Đơn luồng hoặc cục bộ trong method: **`ArrayList`**.
- Cần thread-safe: **`Collections.synchronizedList(new ArrayList<>())`** (vẫn phải khóa khi duyệt), hoặc **`CopyOnWriteArrayList`** (đọc nhiều, ghi rất ít; duyệt trên bản chụp), hoặc cấu trúc phù hợp hơn như `ConcurrentLinkedQueue`/`BlockingQueue`.
- `Stack` kế thừa `Vector`, cũng là legacy: dùng **`ArrayDeque`** làm stack/queue.

**4. Câu trả lời tốt cho phỏng vấn**

"Về chức năng thì giống nhau; khác là Vector đồng bộ từng method nên chậm hơn và vẫn không đảm bảo an toàn cho các thao tác ghép như check-then-act. Mình dùng `ArrayList`, và nếu cần chia sẻ giữa nhiều luồng thì chọn `CopyOnWriteArrayList` hoặc khóa rõ ràng." Xem thêm [ArrayList và LinkedList](#java-core-5) · [Các Collection bên trong, fail-fast](#jc-collections-internals) · [Thread safety](#jc-thread-safety).

### English

**Short answer:** Both are **dynamic-array-backed lists** (O(1) index access). The key difference: **every `Vector` method is `synchronized`** (each operation is thread-safe; it dates from JDK 1.0), while `ArrayList` is **unsynchronised** (faster; Java 1.2). Today `Vector` is **legacy**: locking every method is both **slow** and **not enough** to make sequences of operations safe.

**1. Comparison table**

| | `ArrayList` | `Vector` |
|---|---|---|
| Synchronised | No | Yes, each method (`synchronized`) |
| Single-thread performance | Faster (no locking) | Slower due to locking |
| Growth when full | ~**50%** (`old + old/2`) | Default **doubles**, or by `capacityIncrement` |
| Default capacity | 10 (allocated lazily on first add) | 10 |
| Iterator | Fail-fast | `iterator()` fail-fast; `Enumeration` is **not** |
| Since | Java 1.2 (Collections Framework) | Java 1.0 (retrofitted to implement `List`) |

**2. Why `Vector` is not safe enough**

Synchronising each method **does not make a sequence of calls atomic**:

```java
if (!vector.contains(x)) {     // check
    vector.add(x);              // then act: another thread can slip in between
}
```

Two threads both pass the check and both add, producing duplicates. Iterating while another thread modifies it still throws `ConcurrentModificationException`. To be correct you must **lock externally** around the whole block anyway, so the per-method lock becomes **wasted cost**.

**3. What to use instead**

- Single thread or method-local: **`ArrayList`**.
- Need thread safety: **`Collections.synchronizedList(new ArrayList<>())`** (you still must lock while iterating), or **`CopyOnWriteArrayList`** (many reads, very few writes; iterates over a snapshot), or a more suitable structure such as `ConcurrentLinkedQueue`/`BlockingQueue`.
- `Stack` extends `Vector` and is legacy too: use **`ArrayDeque`** as a stack/queue.

**4. A good interview answer**

"Functionally they are the same; the difference is that Vector synchronises each method, so it is slower and still does not make compound actions like check-then-act safe. I use `ArrayList`, and if it must be shared across threads I pick `CopyOnWriteArrayList` or lock explicitly." See also [ArrayList vs LinkedList](#java-core-5) · [Collections internals, fail-fast](#jc-collections-internals) · [Thread safety](#jc-thread-safety).

@@@ jc-serialization-transient | Serialization trong Java là gì? Từ khóa transient, serialVersionUID và rủi ro bảo mật. / What is Java serialization? The transient keyword, serialVersionUID and security risks. | java | serialization,transient,serialversionuid,security,r3guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** **Serialization** là biến một object thành **chuỗi byte** để lưu hoặc truyền đi (và **deserialization** là khôi phục lại). Class phải `implements Serializable`. Từ khóa **`transient`** đánh dấu một field **không được serialize**, nên khi khôi phục nó nhận **giá trị mặc định** (`null`, `0`, `false`), phù hợp cho mật khẩu, cache, kết nối hoặc dữ liệu tính lại được. `static` field cũng không được serialize.

**1. Ví dụ đã chạy (JDK 21)**

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    String name; transient String password; int age;
}
// ghi ra ObjectOutputStream rồi đọc lại bằng ObjectInputStream:
// kết quả: name=An password=null age=30
```

`password` được đặt là `"secret"` trước khi ghi nhưng đọc lại là **`null`**, vì `transient`.

**2. `serialVersionUID`**

Số phiên bản của class dùng để kiểm tra **tương thích** khi deserialize. Nếu bạn không khai báo, Java **tự tính** từ cấu trúc class, nên chỉ một thay đổi nhỏ (thêm method) cũng làm UID đổi và dữ liệu cũ **không đọc được** (`InvalidClassException`). Hãy **khai báo tường minh** `private static final long serialVersionUID`, và chỉ đổi nó khi chủ ý phá tương thích.

**3. Các quy tắc cần nhớ**

- Mọi field phải **tự serializable** (hoặc là `transient`), nếu không ném `NotSerializableException`.
- Class cha **không Serializable** thì cần **constructor không tham số** của cha; field của cha **không được lưu**.
- Constructor của class con **không được gọi** khi deserialize (object được dựng thẳng từ byte), nên các bất biến khởi tạo có thể bị bỏ qua.
- Tùy biến bằng `writeObject`/`readObject`, `readResolve` (giữ singleton), hoặc `Externalizable` (kiểm soát hoàn toàn nhưng phải viết tay).
- `record` serialize qua **constructor chuẩn tắc** nên giữ được bất biến; `enum` serialize theo tên và luôn trả về **cùng một instance**.

**4. Rủi ro bảo mật (rất hay được hỏi)**

Deserialize dữ liệu **không tin cậy** có thể **thực thi mã tùy ý** (gadget chain trong thư viện trên classpath). Đây là nguồn của nhiều lỗ hổng nghiêm trọng. Cách phòng:

- **Không deserialize dữ liệu từ nguồn không tin cậy** bằng `ObjectInputStream`.
- Nếu bắt buộc, dùng **`ObjectInputFilter`** (allow-list class), giới hạn độ sâu và kích thước.
- Chọn **định dạng dữ liệu** thay vì serialize object: **JSON** (Jackson), **Protobuf**, **Avro** có schema rõ ràng, an toàn và tương thích tốt hơn giữa các phiên bản và ngôn ngữ.

**5. Thực tế khi làm việc**

Java serialization nguyên bản **hiếm khi nên chọn** cho API, cache hoặc message (chậm, cồng kềnh, mong manh, rủi ro). Redis/Kafka thường dùng JSON hoặc Avro/Protobuf; xem [Cache với Spring và Redis](#cache-spring-redis). `transient` còn xuất hiện ở **JPA** (`@Transient` là chú thích khác, `transient` của Java cũng khiến field không được persist).

**6. Câu trả lời tốt cho phỏng vấn**

"`transient` loại field khỏi serialization và field nhận giá trị mặc định khi khôi phục, nên dùng cho dữ liệu nhạy cảm hoặc tính lại được. Mình luôn khai báo `serialVersionUID`, và tránh Java serialization cho dữ liệu từ bên ngoài vì rủi ro deserialization; dùng JSON hoặc Protobuf." Xem thêm [Immutable class](#jc-immutable-class-design) · [Singleton và serialization](#jc-singleton-patterns).

### English

**Short answer:** **Serialization** turns an object into a **byte stream** for storing or sending (**deserialization** rebuilds it). The class must `implement Serializable`. The **`transient`** keyword marks a field as **not serialized**, so on restore it gets its **default value** (`null`, `0`, `false`); it suits passwords, caches, connections or derivable data. `static` fields are not serialized either.

**1. Example run on JDK 21**

```java
class User implements Serializable {
    private static final long serialVersionUID = 1L;
    String name; transient String password; int age;
}
// write to ObjectOutputStream then read back with ObjectInputStream:
// result: name=An password=null age=30
```

`password` was `"secret"` before writing but reads back as **`null`** because of `transient`.

**2. `serialVersionUID`**

A class version number used to check **compatibility** during deserialisation. If you do not declare it, Java **computes it** from the class structure, so even a small change (adding a method) changes the UID and old data **cannot be read** (`InvalidClassException`). **Declare it explicitly** as `private static final long serialVersionUID` and change it only when you intend to break compatibility.

**3. Rules to remember**

- Every field must be **serializable itself** (or `transient`), otherwise `NotSerializableException`.
- If a superclass is **not Serializable** it needs a **no-arg constructor**, and its fields are **not saved**.
- Constructors of the class are **not called** during deserialisation (the object is built straight from bytes), so initialisation invariants can be bypassed.
- Customise with `writeObject`/`readObject`, `readResolve` (to keep a singleton) or `Externalizable` (full control, hand-written).
- A `record` is deserialised through its **canonical constructor** so invariants hold; an `enum` is serialised by name and always yields the **same instance**.

**4. Security risk (frequently asked)**

Deserialising **untrusted** data can **execute arbitrary code** (gadget chains in classpath libraries). It has caused many severe vulnerabilities. Mitigations:

- **Never deserialise data from untrusted sources** with `ObjectInputStream`.
- If unavoidable, use an **`ObjectInputFilter`** (allow-list classes), limiting depth and size.
- Prefer a **data format** over object serialisation: **JSON** (Jackson), **Protobuf**, **Avro** have clear schemas and are safer and more compatible across versions and languages.

**5. In real work**

Native Java serialization is **rarely the right choice** for APIs, caches or messages (slow, bulky, brittle, risky). Redis/Kafka typically use JSON or Avro/Protobuf; see [Caching with Spring and Redis](#cache-spring-redis). `transient` also matters in **JPA** (`@Transient` is a different annotation, but Java's `transient` also stops a field being persisted).

**6. A good interview answer**

"`transient` excludes a field from serialisation and it gets a default value on restore, so I use it for sensitive or derivable data. I always declare `serialVersionUID`, and I avoid Java serialisation for external data because of deserialisation attacks; I use JSON or Protobuf instead." See also [Immutable class design](#jc-immutable-class-design) · [Singleton and serialisation](#jc-singleton-patterns).

@@@ jc-immutable-class-design | Thiết kế một class bất biến (immutable) trong Java. / How do you design an immutable class in Java? | java | immutable,defensive-copy,record,thread-safety,r3guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** Object **bất biến** là object **không đổi trạng thái sau khi tạo**. Lợi ích: **thread-safe mà không cần khóa**, an toàn làm key của `HashMap`, dễ suy luận, chia sẻ tự do. Công thức: **(1)** class `final` (hoặc constructor private), **(2)** mọi field `private final`, **(3)** không có setter, **(4)** **sao chép phòng thủ** các field là object có thể đổi (lúc nhận vào và lúc trả ra), **(5)** không để `this` thoát ra trong constructor.

**1. Lỗi kinh điển: field `final` chưa chắc bất biến**

`final` chỉ khóa **tham chiếu**, không khóa **nội dung** của object mà nó trỏ tới. Đã chạy (JDK 21):

```java
List<String> src = new ArrayList<>(List.of("a"));
Leaky lk  = new Leaky(src);              // this.tags = t;            (giữ tham chiếu gốc)
Money safe = new Money(100, src);        // this.tags = List.copyOf(t); (sao chép)
src.add("b");
// leaky=[a, b]   <- bị thay đổi từ bên ngoài!   safe=[a]
safe.tags().add("c");                    // UnsupportedOperationException
```

**2. Mẫu class đúng**

```java
public final class Money {
    private final long cents;
    private final List<String> tags;

    public Money(long cents, List<String> tags) {
        this.cents = cents;
        this.tags = List.copyOf(tags);            // sao chép + bất biến; ném NPE nếu null/phần tử null
    }
    public long cents() { return cents; }
    public List<String> tags() { return tags; }    // đã bất biến, trả thẳng được
    public Money withCents(long c) { return new Money(c, tags); }   // "wither": trả bản mới
}
```

- Với `Date`, mảng, `StringBuilder` (kiểu **mutable**): sao chép khi **nhận vào** và khi **trả ra** (`date.clone()`, `arr.clone()`), hoặc đổi sang kiểu bất biến (`Instant`, `List.copyOf`).
- "Sửa" bằng cách **trả object mới** (`withX`), như `String`, `LocalDate`, `BigDecimal`.

**3. Dùng `record` (Java 16+)**

```java
public record Money(long cents, List<String> tags) {
    public Money { tags = List.copyOf(tags); }    // compact constructor: sao chép phòng thủ
}
```

`record` tự tạo field `final`, constructor, getter, `equals`/`hashCode`/`toString`. **Bất biến nông (shallow)**: nếu thành phần là `List` mutable, bạn vẫn phải tự sao chép như trên. Xem [Record](#jn-records).

**4. Vì sao `String` là ví dụ chuẩn**

`String` bất biến nên làm **key** an toàn, **cache hash**, **chia sẻ qua String pool**, và là thread-safe, xem [Vì sao String immutable](#java-core-4).

**5. Chi phí và lưu ý**

- Mỗi thay đổi tạo **object mới** (nhiều thay đổi liên tiếp: dùng builder như `StringBuilder`, rồi tạo kết quả cuối).
- **Không để `this` thoát** trong constructor (đăng ký listener, bắt đầu thread), vì luồng khác có thể thấy object **chưa khởi tạo xong**. Field `final` được đảm bảo hiển thị an toàn sau khi constructor kết thúc (xem [Java Memory Model](#jc-jmm)).
- Class không `final` có thể bị **lớp con thêm trạng thái đổi được**, phá bất biến: hãy `final` hoặc constructor private.
- Với JPA/Hibernate, entity thường cần constructor không tham số và setter, nên **entity khó bất biến**; hãy dùng bất biến cho **DTO, value object, key**. Xem [Mutable key của HashMap](#jc-mutable-hashmap-key).

**6. Câu trả lời tốt cho phỏng vấn**

"Class final, field private final, không setter, sao chép phòng thủ ở constructor và getter; hoặc dùng record kèm `List.copyOf`. Mình lưu ý `final` chỉ khóa tham chiếu nên field mutable phải được sao chép. Lợi ích là thread-safe không cần khóa và dùng làm key an toàn."

### English

**Short answer:** An **immutable** object is one whose **state cannot change after construction**. Benefits: **thread-safe with no locking**, safe as a `HashMap` key, easy to reason about, freely shareable. Recipe: **(1)** a `final` class (or private constructor), **(2)** all fields `private final`, **(3)** no setters, **(4)** **defensive copies** of mutable object fields (on the way in and on the way out), **(5)** do not let `this` escape in the constructor.

**1. The classic trap: a `final` field is not necessarily immutable**

`final` only locks the **reference**, not the **contents** of the object it points to. Run on JDK 21:

```java
List<String> src = new ArrayList<>(List.of("a"));
Leaky lk  = new Leaky(src);              // this.tags = t;            (keeps the original reference)
Money safe = new Money(100, src);        // this.tags = List.copyOf(t); (copies)
src.add("b");
// leaky=[a, b]   <- changed from the outside!   safe=[a]
safe.tags().add("c");                    // UnsupportedOperationException
```

**2. A correct class**

```java
public final class Money {
    private final long cents;
    private final List<String> tags;

    public Money(long cents, List<String> tags) {
        this.cents = cents;
        this.tags = List.copyOf(tags);            // copy + immutable; throws NPE on null list/elements
    }
    public long cents() { return cents; }
    public List<String> tags() { return tags; }    // already immutable, safe to return directly
    public Money withCents(long c) { return new Money(c, tags); }   // "wither": returns a new instance
}
```

- For `Date`, arrays, `StringBuilder` (**mutable** types): copy on the way **in** and **out** (`date.clone()`, `arr.clone()`), or switch to immutable types (`Instant`, `List.copyOf`).
- "Modify" by **returning a new object** (`withX`), like `String`, `LocalDate`, `BigDecimal`.

**3. Using a `record` (Java 16+)**

```java
public record Money(long cents, List<String> tags) {
    public Money { tags = List.copyOf(tags); }    // compact constructor: defensive copy
}
```

A `record` generates `final` fields, the constructor, accessors, `equals`/`hashCode`/`toString`. It is **shallowly immutable**: if a component is a mutable `List` you must still copy as above. See [Records](#jn-records).

**4. Why `String` is the standard example**

`String` is immutable so it is a safe **key**, **caches its hash**, can be **shared via the String pool**, and is thread-safe; see [Why String is immutable](#java-core-4).

**5. Costs and caveats**

- Every change creates a **new object** (many successive changes: use a builder like `StringBuilder`, then create the final value).
- **Do not let `this` escape** in the constructor (registering listeners, starting threads), because another thread may see a **half-constructed** object. `final` fields get safe-publication guarantees after the constructor finishes (see [Java Memory Model](#jc-jmm)).
- A non-`final` class may get a **subclass that adds mutable state**, breaking immutability: make it `final` or use a private constructor.
- With JPA/Hibernate, entities usually need a no-arg constructor and setters, so **entities are hard to make immutable**; use immutability for **DTOs, value objects, keys**. See [Mutable HashMap keys](#jc-mutable-hashmap-key).

**6. A good interview answer**

"Final class, private final fields, no setters, defensive copies in the constructor and getters; or a record with `List.copyOf`. I remember that `final` only locks the reference, so mutable fields must be copied. The benefit is lock-free thread safety and safe use as a key."

@@@ jc-singleton-patterns | Các cách cài Singleton trong Java: ưu nhược điểm, thread safety, reflection và serialization. / Ways to implement a Singleton in Java: pros and cons, thread safety, reflection and serialization. | java | singleton,design-pattern,enum,double-checked-locking,r3guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** Singleton đảm bảo **chỉ một instance** trong JVM (đúng hơn: một instance mỗi **classloader**). Cách an toàn và gọn nhất là **`enum`**; cách lười (lazy) phổ biến là **Initialization-on-demand holder**. Tránh `synchronized` toàn bộ `getInstance()` nếu không cần. Trong Spring, thay vì tự viết singleton hãy dùng **bean mặc định (scope singleton)**, dễ test hơn.

**1. Các cách cài đặt**

**Eager (khởi tạo ngay khi nạp class):** đơn giản, thread-safe nhờ cơ chế nạp class.

```java
class A { private static final A I = new A(); private A() {} static A get() { return I; } }
```

**Lazy + `synchronized`:** đúng nhưng **chậm** vì khóa mỗi lần gọi.

**Double-checked locking:** chỉ khóa lần tạo đầu; **bắt buộc `volatile`**.

```java
class B {
    private static volatile B instance;
    private B() {}
    static B get() {
        if (instance == null) {                     // kiểm tra lần 1, không khóa
            synchronized (B.class) {
                if (instance == null) instance = new B();   // kiểm tra lần 2
            }
        }
        return instance;
    }
}
```

Thiếu `volatile`, luồng khác có thể thấy một object **được tạo dở** do sắp xếp lại lệnh, xem [Java Memory Model](#jc-jmm).

**Initialization-on-demand holder (lazy, không khóa):**

```java
class C {
    private C() {}
    private static class Holder { static final C I = new C(); }   // chỉ nạp khi get() được gọi lần đầu
    static C get() { return Holder.I; }
}
```

**Enum (khuyên dùng):**

```java
enum D { INSTANCE; public void doWork() { } }
```

**2. Hai cách phá Singleton, đã chạy (JDK 21)**

- **Reflection:** `getDeclaredConstructor()` rồi `setAccessible(true)` tạo thêm instance cho class thường: kết quả "holder reflection breaks: **true**" (instance mới khác instance gốc). Với **enum**, `newInstance` ném `IllegalArgumentException: Cannot reflectively create enum objects`.
- **Serialization:** deserialize một singleton `Serializable` tạo **instance mới**, trừ khi có `readResolve()` trả về instance gốc. Với **enum**, kết quả deserialize **đúng là cùng instance** ("enum survives serialization: **true**").

Đó là lý do `enum` được coi là cách an toàn nhất (Effective Java).

**3. Nhược điểm của Singleton**

- **Trạng thái toàn cục ẩn**, khó **test** (không thay thế được bằng mock), tạo **phụ thuộc ngầm**.
- Nếu có trạng thái đổi được, phải tự bảo đảm **thread safety**.
- Một instance **mỗi classloader**, nên trong app server hoặc môi trường nhiều classloader có thể có nhiều hơn một.

**4. Trong Spring**

Bean mặc định có scope **singleton nhưng theo từng container (ApplicationContext)**, không phải theo JVM, và **không cần tự cài pattern**: dùng `@Component/@Service` rồi **inject** qua constructor. Bean singleton thường **stateless** để an toàn đa luồng. Xem [Scope của bean](#sp-scopes) · [Bean lifecycle và scope](#spring-2) · [IoC và DI](#spring-1).

**5. Câu trả lời tốt cho phỏng vấn**

"Mình ưu tiên enum hoặc holder idiom; double-checked locking cần volatile. Reflection và serialization có thể phá singleton thường, enum thì không. Trong ứng dụng Spring mình dùng bean singleton do container quản lý để dễ test, nên không tự viết getInstance."

### English

**Short answer:** A Singleton ensures **a single instance** in the JVM (more precisely, one per **classloader**). The safest and shortest way is an **`enum`**; the common lazy way is the **initialization-on-demand holder**. Avoid making the whole `getInstance()` `synchronized` if you can. In Spring, instead of writing a singleton use the **default singleton-scoped bean**, which is easier to test.

**1. Implementations**

**Eager (created when the class loads):** simple, thread-safe thanks to class loading.

```java
class A { private static final A I = new A(); private A() {} static A get() { return I; } }
```

**Lazy + `synchronized`:** correct but **slow** because it locks on every call.

**Double-checked locking:** locks only for the first creation; **`volatile` is mandatory**.

```java
class B {
    private static volatile B instance;
    private B() {}
    static B get() {
        if (instance == null) {                     // first check, no lock
            synchronized (B.class) {
                if (instance == null) instance = new B();   // second check
            }
        }
        return instance;
    }
}
```

Without `volatile`, another thread may see a **partially constructed** object because of instruction reordering; see [Java Memory Model](#jc-jmm).

**Initialization-on-demand holder (lazy, lock-free):**

```java
class C {
    private C() {}
    private static class Holder { static final C I = new C(); }   // loaded only on the first get()
    static C get() { return Holder.I; }
}
```

**Enum (recommended):**

```java
enum D { INSTANCE; public void doWork() { } }
```

**2. Two ways to break a Singleton, tested (JDK 21)**

- **Reflection:** `getDeclaredConstructor()` plus `setAccessible(true)` creates another instance of an ordinary class: the run printed "holder reflection breaks: **true**" (a new instance different from the original). For an **enum**, `newInstance` throws `IllegalArgumentException: Cannot reflectively create enum objects`.
- **Serialization:** deserialising a `Serializable` singleton creates a **new instance** unless `readResolve()` returns the original. For an **enum**, the deserialised value **is the same instance** ("enum survives serialization: **true**").

That is why `enum` is considered the safest (Effective Java).

**3. Downsides of Singletons**

- **Hidden global state**, hard to **test** (cannot be replaced with a mock), creates **implicit dependencies**.
- With mutable state you must ensure **thread safety** yourself.
- One instance **per classloader**, so application servers or multi-classloader setups may have more than one.

**4. In Spring**

The default bean scope is **singleton per container (ApplicationContext)**, not per JVM, and you **do not implement the pattern yourself**: use `@Component/@Service` and **inject** via the constructor. Singleton beans are usually **stateless** to be thread-safe. See [Bean scopes](#sp-scopes) · [Bean lifecycle and scopes](#spring-2) · [IoC and DI](#spring-1).

**5. A good interview answer**

"I prefer an enum or the holder idiom; double-checked locking needs volatile. Reflection and serialisation can break an ordinary singleton, an enum cannot be broken. In a Spring app I use container-managed singleton beans for testability, so I do not hand-write getInstance."

@@@ jc-forkjoin | Fork/Join framework là gì? Work-stealing và quan hệ với parallel stream. / What is the Fork/Join framework? Work stealing and its relation to parallel streams. | java | forkjoin,work-stealing,recursivetask,parallel,concurrency,r3guide | qa | Concurrency
### Tiếng Việt

**Trả lời ngắn:** Fork/Join là framework (Java 7) cho **chia để trị song song**: chia bài toán lớn thành các **tác vụ con nhỏ hơn (fork)**, chạy song song, rồi **gộp kết quả (join)**. Điểm đặc biệt là **work stealing**: mỗi worker có hàng đợi hai đầu (deque) riêng; worker **rảnh sẽ "ăn cắp" tác vụ** từ cuối hàng đợi của worker bận, nên tải được cân bằng mà ít tranh chấp. Parallel stream và `CompletableFuture` mặc định đều chạy trên **`ForkJoinPool.commonPool()`**.

**1. Mẫu `RecursiveTask` (có kết quả) và `RecursiveAction` (không có)**

```java
class SumTask extends RecursiveTask<Long> {
    final int[] a; final int lo, hi;
    SumTask(int[] a, int lo, int hi) { this.a = a; this.lo = lo; this.hi = hi; }

    protected Long compute() {
        if (hi - lo <= 1000) {                         // ngưỡng: đủ nhỏ thì làm tuần tự
            long s = 0; for (int i = lo; i < hi; i++) s += a[i]; return s;
        }
        int mid = (lo + hi) >>> 1;
        SumTask left = new SumTask(a, lo, mid), right = new SumTask(a, mid, hi);
        left.fork();                                   // đẩy nửa trái vào hàng đợi (chạy nền)
        return right.compute() + left.join();          // tự làm nửa phải, rồi chờ nửa trái
    }
}
long total = new ForkJoinPool().invoke(new SumTask(arr, 0, arr.length));
```

**Đã chạy (JDK 21):** tổng 1.000.000 phần tử bằng 1 cho kết quả **1000000**. Mẹo: **fork một nửa và tự `compute()` nửa còn lại** thay vì fork cả hai, để luồng hiện tại không ngồi chờ.

**2. Vì sao hiệu quả: work stealing**

- Mỗi worker **đẩy và lấy tác vụ của chính nó từ một đầu** (LIFO, tốt cho cache và tác vụ con mới sinh).
- Worker hết việc **lấy từ đầu kia** (FIFO) của worker khác: thường lấy được tác vụ **lớn**, nên ít phải ăn cắp lại.
- Khi `join()` đang chờ, worker **không ngủ** mà làm tác vụ khác, nên ít thread hơn vẫn đủ.

**3. Chọn ngưỡng**

Quá nhỏ: chi phí tạo/điều phối tác vụ lớn hơn lợi ích. Quá lớn: không tận dụng đủ lõi. Thường chọn sao cho mỗi tác vụ lá làm vài nghìn phép tính, rồi **đo**.

**4. Common pool và parallel stream**

- `ForkJoinPool.commonPool()` dùng chung toàn JVM; số worker mặc định xấp xỉ **số lõi − 1** (đo ở máy 2 lõi: `parallelism = 1`).
- `list.parallelStream()` chia nguồn dữ liệu thành các phần rồi chạy trên pool này. Xem [Sequential và parallel stream](#jn-stream-vs-collection).
- **Không chặn I/O** (gọi HTTP, DB, `sleep`) trong common pool: một tác vụ chặn làm **đói** các parallel stream khác trong cả ứng dụng. Với I/O dùng pool riêng hoặc [virtual threads](#jn-virtual-threads).

**5. Khi nào dùng, khi nào không**

- Hợp: tính toán **CPU-bound** có thể chia nhỏ đệ quy, độc lập, ví dụ tổng/tối đa trên mảng lớn, sắp xếp trộn song song (`Arrays.parallelSort`), duyệt cây.
- Không hợp: tác vụ **I/O-bound**, tác vụ **phụ thuộc lẫn nhau**/có trạng thái chia sẻ, dữ liệu nhỏ (chi phí lớn hơn lợi ích).
- Fork/Join so với `ExecutorService` thường: executor lo **nhiều tác vụ độc lập**; Fork/Join tối ưu cho **tác vụ sinh ra tác vụ con** và nhiều `join`.

**6. Câu trả lời tốt cho phỏng vấn**

"Fork/Join chia để trị song song với work stealing: worker rảnh lấy việc từ deque của worker bận. Mình dùng RecursiveTask với ngưỡng, fork một nửa và tự tính nửa kia. Parallel stream dùng common pool nên tuyệt đối không chặn I/O ở đó." Xem thêm [Thread pool](#jc-threadpool-queue-full) · [Thread và Runnable](#jc-thread-vs-runnable).

### English

**Short answer:** Fork/Join (Java 7) is a framework for **parallel divide and conquer**: split a large problem into **smaller subtasks (fork)**, run them in parallel, then **combine the results (join)**. Its signature feature is **work stealing**: each worker has its own double-ended queue (deque); an **idle worker "steals" tasks** from the far end of a busy worker's queue, so load balances with little contention. Parallel streams and `CompletableFuture` async methods run on the **`ForkJoinPool.commonPool()`** by default.

**1. The `RecursiveTask` (returns a result) and `RecursiveAction` (no result) pattern**

```java
class SumTask extends RecursiveTask<Long> {
    final int[] a; final int lo, hi;
    SumTask(int[] a, int lo, int hi) { this.a = a; this.lo = lo; this.hi = hi; }

    protected Long compute() {
        if (hi - lo <= 1000) {                         // threshold: small enough, do it sequentially
            long s = 0; for (int i = lo; i < hi; i++) s += a[i]; return s;
        }
        int mid = (lo + hi) >>> 1;
        SumTask left = new SumTask(a, lo, mid), right = new SumTask(a, mid, hi);
        left.fork();                                   // push the left half to the queue (runs in background)
        return right.compute() + left.join();          // compute the right half ourselves, then wait for the left
    }
}
long total = new ForkJoinPool().invoke(new SumTask(arr, 0, arr.length));
```

**Run (JDK 21):** summing 1,000,000 ones gave **1000000**. Tip: **fork one half and `compute()` the other yourself** instead of forking both, so the current thread does not sit idle.

**2. Why it is efficient: work stealing**

- Each worker **pushes and pops its own tasks at one end** (LIFO, good for cache locality and freshly created subtasks).
- A worker that runs out **takes from the other end** (FIFO) of another worker: usually a **large** task, so it rarely needs to steal again.
- While `join()` waits, the worker **does not sleep**; it runs other tasks, so fewer threads suffice.

**3. Choosing the threshold**

Too small: the overhead of creating/scheduling tasks outweighs the gain. Too large: not enough parallelism. Pick so each leaf does a few thousand operations, then **measure**.

**4. Common pool and parallel streams**

- `ForkJoinPool.commonPool()` is shared JVM-wide; its default worker count is about **cores − 1** (measured on a 2-core machine: `parallelism = 1`).
- `list.parallelStream()` splits the source and runs on this pool. See [Sequential vs parallel streams](#jn-stream-vs-collection).
- **Do not block on I/O** (HTTP, DB, `sleep`) in the common pool: one blocking task **starves** other parallel streams in the whole application. For I/O use a dedicated pool or [virtual threads](#jn-virtual-threads).

**5. When to use it and when not**

- Fits: **CPU-bound** work that splits recursively and independently, e.g. sum/max on a large array, parallel merge sort (`Arrays.parallelSort`), tree traversal.
- Does not fit: **I/O-bound** tasks, tasks that **depend on each other** or share state, small data (overhead exceeds benefit).
- Versus a regular `ExecutorService`: an executor handles **many independent tasks**; Fork/Join is optimised for **tasks that spawn subtasks** and many `join`s.

**6. A good interview answer**

"Fork/Join is parallel divide and conquer with work stealing: idle workers take work from busy workers' deques. I use a RecursiveTask with a threshold, fork one half and compute the other myself. Parallel streams use the common pool, so I never block on I/O there." See also [Thread pools](#jc-threadpool-queue-full) · [Thread vs Runnable](#jc-thread-vs-runnable).

@@@ jn-flatmap-infinite-checked | map và flatMap, stream vô hạn, và checked exception trong lambda. / map vs flatMap, infinite streams, and checked exceptions in lambdas. | java | streams,flatmap,infinite-stream,checked-exception,lambda,r3guide | qa | Java 8 đến 21
### Tiếng Việt

**Trả lời ngắn:** `map` biến **mỗi phần tử thành đúng một phần tử** (1→1). `flatMap` biến **mỗi phần tử thành một stream** rồi **"làm phẳng"** tất cả thành một stream duy nhất (1→nhiều). Stream **vô hạn** (`Stream.iterate`, `generate`) hợp lệ vì stream **lười (lazy)**, nhưng phải có **thao tác ngắn mạch** (`limit`, `takeWhile`, `findFirst`) nếu không chương trình **chạy mãi**. Lambda của stream **không được ném checked exception**, nên phải **bọc lại** hoặc bắt bên trong.

**1. `map` và `flatMap` (đã chạy)**

```java
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3), List.of());
nested.stream().map(List::size).toList();        // [2, 1, 0]       1 phần tử -> 1 giá trị
nested.stream().flatMap(List::stream).toList();  // [1, 2, 3]       1 phần tử -> nhiều, rồi làm phẳng
```

Dùng `flatMap` khi **mỗi phần tử sinh ra 0, 1 hoặc nhiều** kết quả: tách từ trong câu (`flatMap(s -> Arrays.stream(s.split(" ")))`), gộp danh sách con, mở `Optional` (`flatMap` của Optional để tránh `Optional<Optional<T>>`). Nếu thấy `Stream<Stream<T>>` hoặc `List<List<T>>` ngoài ý muốn, bạn cần `flatMap`.

**2. Stream vô hạn**

```java
Stream.iterate(1, i -> i * 2).limit(8).toList();           // [1,2,4,8,16,32,64,128]
Stream.iterate(1, i -> i < 100, i -> i * 3).toList();      // [1,3,9,27,81]   (Java 9: có điều kiện dừng)
Stream.iterate(1, i -> i + 1).takeWhile(i -> i < 6).toList(); // [1,2,3,4,5]   (Java 9)
Stream.generate(Math::random).limit(5);                    // sinh từ Supplier
```

- Stream **lười**: không làm gì cho tới khi gặp **thao tác kết thúc**; các thao tác trung gian được xử lý **từng phần tử một** qua cả pipeline, nên `limit(8)` dừng sau 8 phần tử.
- **Bẫy:** `sorted()`, `distinct()` (cần thấy hết), `collect`/`count` trên stream vô hạn **không bao giờ kết thúc** (hoặc tràn bộ nhớ). `limit` đặt **sau** `sorted` không cứu được.
- `parallel()` trên `iterate` vô hạn thường **kém hiệu quả** vì khó chia nhỏ.

**3. Checked exception trong lambda**

Các functional interface như `Function` **không khai báo `throws`**, nên dòng sau không biên dịch:

```java
paths.stream().map(p -> Files.readString(p));   // lỗi: IOException chưa được xử lý
```

Cách xử lý (đã chạy cách 1):

```java
// 1. Hàm bọc: chuyển checked thành unchecked
@FunctionalInterface interface ThrowingFn<T,R> { R apply(T t) throws Exception; }
static <T,R> Function<T,R> unchecked(ThrowingFn<T,R> f) {
    return t -> { try { return f.apply(t); } catch (Exception e) { throw new RuntimeException(e); } };
}
paths.stream().map(unchecked(Files::readString)).toList();
// khi gặp lỗi: RuntimeException với cause = IOException ("wrapped: java.io.IOException: boom")

// 2. Bắt tại chỗ và trả giá trị thay thế / Optional
paths.stream().map(p -> { try { return Files.readString(p); } catch (IOException e) { return ""; } });
```

Cách thứ ba: trả về một **kết quả có thể lỗi** (`Try`/`Either` của thư viện như Vavr, hoặc `record Result(T value, Exception error)`) để **không dừng cả pipeline** vì một phần tử lỗi và xử lý lỗi theo từng phần tử.

**4. Lưu ý**

- Vì stream **lười**, exception xảy ra ở **thao tác kết thúc**, không phải lúc bạn khai báo `map`.
- Lambda trong stream nên **không có tác dụng phụ** và **không sửa biến bên ngoài**; xem [Stream API dùng cho đúng](#jc-stream-api) · [Stream API và map vs flatMap](#java-modern-7).
- Đừng "nuốt" exception im lặng; ít nhất hãy **ghi log** hoặc thu thập lỗi.

### English

**Short answer:** `map` turns **each element into exactly one element** (1→1). `flatMap` turns **each element into a stream** and then **"flattens"** all of them into one stream (1→many). **Infinite** streams (`Stream.iterate`, `generate`) are valid because streams are **lazy**, but you need a **short-circuiting operation** (`limit`, `takeWhile`, `findFirst`) or the program **runs forever**. Stream lambdas **cannot throw checked exceptions**, so you must **wrap** them or catch inside.

**1. `map` vs `flatMap` (run)**

```java
List<List<Integer>> nested = List.of(List.of(1,2), List.of(3), List.of());
nested.stream().map(List::size).toList();        // [2, 1, 0]       1 element -> 1 value
nested.stream().flatMap(List::stream).toList();  // [1, 2, 3]       1 element -> many, then flattened
```

Use `flatMap` when **each element yields 0, 1 or many** results: splitting words from sentences (`flatMap(s -> Arrays.stream(s.split(" ")))`), merging sub-lists, unwrapping `Optional` (`Optional.flatMap` to avoid `Optional<Optional<T>>`). If you see an unwanted `Stream<Stream<T>>` or `List<List<T>>`, you need `flatMap`.

**2. Infinite streams**

```java
Stream.iterate(1, i -> i * 2).limit(8).toList();           // [1,2,4,8,16,32,64,128]
Stream.iterate(1, i -> i < 100, i -> i * 3).toList();      // [1,3,9,27,81]   (Java 9: with a stop condition)
Stream.iterate(1, i -> i + 1).takeWhile(i -> i < 6).toList(); // [1,2,3,4,5]   (Java 9)
Stream.generate(Math::random).limit(5);                    // generated from a Supplier
```

- Streams are **lazy**: nothing happens until a **terminal operation**; intermediate operations are processed **one element at a time** through the whole pipeline, so `limit(8)` stops after 8 elements.
- **Traps:** `sorted()`, `distinct()` (need to see everything), `collect`/`count` on an infinite stream **never finish** (or run out of memory). A `limit` placed **after** `sorted` does not save you.
- `parallel()` on an infinite `iterate` is usually **inefficient** because it is hard to split.

**3. Checked exceptions in lambdas**

Functional interfaces such as `Function` **do not declare `throws`**, so this does not compile:

```java
paths.stream().map(p -> Files.readString(p));   // error: unreported IOException
```

Ways to handle it (approach 1 was run):

```java
// 1. A wrapper: convert checked to unchecked
@FunctionalInterface interface ThrowingFn<T,R> { R apply(T t) throws Exception; }
static <T,R> Function<T,R> unchecked(ThrowingFn<T,R> f) {
    return t -> { try { return f.apply(t); } catch (Exception e) { throw new RuntimeException(e); } };
}
paths.stream().map(unchecked(Files::readString)).toList();
// on failure: RuntimeException with cause = IOException ("wrapped: java.io.IOException: boom")

// 2. Catch in place and return a fallback value
paths.stream().map(p -> { try { return Files.readString(p); } catch (IOException e) { return ""; } });
```

A third way: return a **result that may have failed** (`Try`/`Either` from a library like Vavr, or `record Result(T value, Exception error)`) so **one bad element does not abort the pipeline** and you handle errors per element.

**4. Notes**

- Because streams are **lazy**, the exception surfaces at the **terminal operation**, not where you declared `map`.
- Stream lambdas should be **free of side effects** and **not modify outer variables**; see [Using the Stream API correctly](#jc-stream-api) · [Stream API and map vs flatMap](#java-modern-7).
- Never swallow exceptions silently; at least **log** or collect them.

@@@ jn-stream-vs-collection | Stream khác Collection thế nào? Dùng lại stream, findFirst và findAny, sequential và parallel, tác động bộ nhớ của Optional. / Stream vs Collection, reusing a stream, findFirst vs findAny, sequential vs parallel, and Optional's memory impact. | java | streams,parallel-stream,findfirst,findany,optional,r3guide | qa | Java 8 đến 21
### Tiếng Việt

**Trả lời ngắn:** **Collection** là **kho dữ liệu** trong bộ nhớ (lưu, truy cập lại, sửa được). **Stream** là **một pipeline xử lý** dữ liệu từ một nguồn: **không lưu dữ liệu**, **lười**, **dùng một lần**, không sửa nguồn. Vì dùng một lần, gọi thao tác kết thúc lần hai trên cùng stream ném `IllegalStateException`.

**1. So sánh**

| | Collection | Stream |
|---|---|---|
| Vai trò | Lưu trữ dữ liệu | Mô tả phép xử lý |
| Dữ liệu | Có thật trong bộ nhớ | Không lưu, kéo từ nguồn khi cần |
| Số lần dùng | Duyệt nhiều lần | **Một lần** |
| Thực thi | Eager (thêm/xóa có tác dụng ngay) | **Lazy** (chỉ chạy khi có thao tác kết thúc) |
| Kích thước | Hữu hạn | Có thể **vô hạn** |

**2. Dùng lại stream: lỗi**

```java
Stream<Integer> st = Stream.of(1,2,3);
st.count();
st.count();   // IllegalStateException: stream has already been operated upon or closed
```

Đã chạy (JDK 21). Cách xử lý: **tạo stream mới** từ nguồn mỗi lần (`list.stream()`), hoặc dùng `Supplier<Stream<T>>`, hoặc **thu vào Collection** rồi duyệt lại.

**3. `findFirst` và `findAny`**

- **`findFirst`**: luôn trả phần tử **đầu tiên theo thứ tự gặp (encounter order)**, **kể cả ở parallel stream** (tốn thêm phối hợp).
- **`findAny`**: trả **một phần tử bất kỳ** thỏa điều kiện; ở stream **tuần tự** thường vẫn là phần tử đầu, nhưng ở **parallel** thì **không đảm bảo** và thường nhanh hơn.

Đã chạy: lọc số chia hết cho 7 trong `1..1000` bằng `parallelStream()`, lặp 20 lần: `findFirst` luôn cho **7**; `findAny` cho kết quả **thay đổi** (ví dụ 252, 504) giữa các lần chạy. Chọn `findAny` khi **không quan tâm phần tử nào** và muốn tốc độ; chọn `findFirst` khi thứ tự quan trọng.

**4. Sequential và parallel**

`parallelStream()`/`.parallel()` chia nguồn thành các phần xử lý trên **`ForkJoinPool.commonPool()`** rồi gộp kết quả ([Fork/Join](#jc-forkjoin)).

```java
IntStream.range(0, 8).parallel().forEach(i -> System.out.print(i + " "));        // vd: 2 3 0 1 6 7 4 5  (không theo thứ tự)
IntStream.range(0, 8).parallel().forEachOrdered(i -> System.out.print(i + " ")); // 0 1 2 3 4 5 6 7
```

**Khi nào parallel có lợi:** dữ liệu **lớn**, mỗi phần tử tốn **CPU**, nguồn **chia dễ** (`ArrayList`, mảng, `IntStream.range`), thao tác **độc lập, không trạng thái, không có tác dụng phụ**.

**Khi nào không:** dữ liệu nhỏ; nguồn khó chia (`LinkedList`, `Stream.iterate`); tác vụ **I/O** hoặc chặn (làm đói common pool dùng chung); thao tác **có thứ tự/chia sẻ trạng thái** (cộng vào biến chung, `ArrayList.add` từ nhiều luồng gây sai dữ liệu); **cần thứ tự** (`forEachOrdered`, `findFirst` làm mất lợi thế). **Luôn đo** trước khi dùng, vì nhiều trường hợp parallel **chậm hơn** tuần tự.

**5. Tác động bộ nhớ của `Optional`**

`Optional` là **một object thật** trên heap (trên JVM 64-bit điển hình khoảng **16 byte** mỗi instance, chưa kể giá trị bên trong). Tạo nhiều `Optional` trong vòng lặp nóng làm tăng **cấp phát và áp lực GC**, dù JIT có thể loại bỏ qua **escape analysis** khi nó không thoát khỏi method. Vì vậy:

- Dùng `Optional` làm **kiểu trả về** để thể hiện "có thể không có"; **đừng** dùng làm **field, tham số, phần tử collection** hoặc trong **DTO/entity** (tốn bộ nhớ, `Optional` **không Serializable**).
- Với số nguyên tố/double nguyên thủy dùng **`OptionalInt`/`OptionalLong`/`OptionalDouble`** để tránh boxing.
- Trong đoạn code cực nóng, kiểm tra `null` trực tiếp có thể đáng giá, nhưng **đo trước**; mặc định ưu tiên **dễ đọc**. Xem [Optional dùng để làm gì](#java-modern-9) · [orElse và orElseGet](#jc-optional-orelse).

**6. Câu trả lời tốt cho phỏng vấn**

"Collection lưu dữ liệu, stream mô tả phép xử lý, lười và dùng một lần. findFirst giữ thứ tự, findAny nhanh hơn ở parallel nhưng không xác định. Parallel chỉ đáng khi dữ liệu lớn, CPU-bound, nguồn chia dễ, không chia sẻ trạng thái; mình đo trước. Optional là một object nên chỉ dùng làm kiểu trả về."

### English

**Short answer:** A **Collection** is a **data store** in memory (store, revisit, modify). A **Stream** is **a processing pipeline** over a source: it **stores no data**, is **lazy**, **single-use**, and does not modify its source. Because it is single-use, calling a terminal operation on the same stream a second time throws `IllegalStateException`.

**1. Comparison**

| | Collection | Stream |
|---|---|---|
| Role | Stores data | Describes processing |
| Data | Really held in memory | Not stored, pulled from the source on demand |
| Times usable | Iterate many times | **Once** |
| Execution | Eager (add/remove take effect immediately) | **Lazy** (runs only on a terminal operation) |
| Size | Finite | Can be **infinite** |

**2. Reusing a stream: the error**

```java
Stream<Integer> st = Stream.of(1,2,3);
st.count();
st.count();   // IllegalStateException: stream has already been operated upon or closed
```

Run on JDK 21. The fix: **create a new stream** from the source each time (`list.stream()`), or use a `Supplier<Stream<T>>`, or **collect into a Collection** and iterate again.

**3. `findFirst` vs `findAny`**

- **`findFirst`**: always returns the **first element in encounter order**, **even on a parallel stream** (extra coordination cost).
- **`findAny`**: returns **any** matching element; on a **sequential** stream it is usually the first, but on a **parallel** stream it is **not guaranteed** and often faster.

Run: filter multiples of 7 in `1..1000` with `parallelStream()`, 20 times: `findFirst` always gave **7**; `findAny` gave **varying** results (e.g. 252, 504) between runs. Use `findAny` when **any match will do** and you want speed; use `findFirst` when order matters.

**4. Sequential vs parallel**

`parallelStream()`/`.parallel()` splits the source into parts processed on **`ForkJoinPool.commonPool()`** and then merges the results ([Fork/Join](#jc-forkjoin)).

```java
IntStream.range(0, 8).parallel().forEach(i -> System.out.print(i + " "));        // e.g. 2 3 0 1 6 7 4 5  (unordered)
IntStream.range(0, 8).parallel().forEachOrdered(i -> System.out.print(i + " ")); // 0 1 2 3 4 5 6 7
```

**When parallel helps:** **large** data, **CPU-heavy** per element, a source that **splits easily** (`ArrayList`, arrays, `IntStream.range`), operations that are **independent, stateless and side-effect free**.

**When it does not:** small data; hard-to-split sources (`LinkedList`, `Stream.iterate`); **I/O** or blocking work (starves the shared common pool); **order-dependent/stateful** operations (adding to a shared variable, `ArrayList.add` from many threads corrupts data); **order required** (`forEachOrdered`, `findFirst` cancel the advantage). **Always measure**, since in many cases parallel is **slower** than sequential.

**5. `Optional`'s memory impact**

`Optional` is **a real heap object** (on a typical 64-bit JVM about **16 bytes** per instance, not counting the wrapped value). Creating many in a hot loop adds **allocation and GC pressure**, although the JIT may remove it through **escape analysis** when it does not escape the method. So:

- Use `Optional` as a **return type** to express "may be absent"; **do not** use it as a **field, parameter, collection element** or in **DTOs/entities** (memory cost, and `Optional` is **not Serializable**).
- For primitives use **`OptionalInt`/`OptionalLong`/`OptionalDouble`** to avoid boxing.
- In extremely hot code a direct `null` check may be worthwhile, but **measure first**; by default prefer **readability**. See [What Optional is for](#java-modern-9) · [orElse vs orElseGet](#jc-optional-orelse).

**6. A good interview answer**

"A Collection stores data; a stream describes processing, is lazy and single-use. findFirst preserves order, findAny is faster on parallel but non-deterministic. Parallel is worthwhile only for large, CPU-bound data with an easily split source and no shared state; I measure first. Optional is an object, so I use it only as a return type."

@@@ jc-treemap-internals | TreeMap hoạt động bên trong thế nào? Cây đỏ-đen, độ phức tạp và các method điều hướng. / How does TreeMap work internally? Red-black tree, complexity and navigation methods. | java | treemap,red-black-tree,navigablemap,sortedmap,r3guide | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** `TreeMap` là map **có thứ tự theo khóa**, cài bằng **cây đỏ-đen (red-black tree)**, một cây **tìm kiếm nhị phân tự cân bằng**. `get`, `put`, `remove`, `containsKey` đều **O(log n)** (khác `HashMap` trung bình O(1)). Thứ tự theo **`Comparable` của khóa** hoặc **`Comparator`** truyền vào constructor, và việc coi hai khóa là "trùng" **dựa trên `compare() == 0`**, không phải `equals`.

**1. Cấu trúc**

- Mỗi node (`TreeMap.Entry`) giữ `key`, `value`, con **trái**, con **phải**, **cha** và **màu** (đỏ/đen).
- **Cây tìm kiếm nhị phân:** khóa nhỏ hơn sang trái, lớn hơn sang phải, nên duyệt **in-order** cho ra khóa theo thứ tự.
- **Quy tắc đỏ-đen** (gốc đen, không có hai nút đỏ liền nhau, mọi đường từ gốc tới lá có cùng số nút đen) đảm bảo **chiều cao ≤ ~2·log₂(n+1)**, nên cây **không bị lệch** thành danh sách.
- Sau `put`/`remove`, cây được **cân bằng lại bằng đổi màu và phép xoay (rotation)** trái/phải, tốn O(log n).

**2. Các method điều hướng (`NavigableMap`)**

Đã chạy với các khóa `{10, 20, 30, 50, 70}`:

```java
tm.floorKey(25)       // 20   khóa lớn nhất <= 25
tm.ceilingKey(25)     // 30   khóa nhỏ nhất >= 25
tm.headMap(30)        // {10=v10, 20=v20}              khóa < 30
tm.tailMap(30, true)  // {30=v30, 50=v50, 70=v70}      khóa >= 30
tm.firstKey()         // 10
tm.lastKey()          // 70
```

Cùng nhóm: `lowerKey`, `higherKey`, `firstEntry`, `pollFirstEntry`, `subMap`, `descendingMap`. Đây là lý do chọn `TreeMap`: **truy vấn theo khoảng và gần nhất** mà `HashMap` không có.

**3. So sánh với `HashMap` và `LinkedHashMap`**

| | `HashMap` | `LinkedHashMap` | `TreeMap` |
|---|---|---|---|
| Thứ tự | Không đảm bảo | Thứ tự chèn (hoặc truy cập) | **Theo khóa** |
| get/put | O(1) trung bình | O(1) | **O(log n)** |
| Khóa `null` | 1 khóa | 1 khóa | **Không** (NPE với thứ tự tự nhiên) |
| So sánh khóa | `equals`+`hashCode` | `equals`+`hashCode` | **`compareTo`/`compare`** |
| Thread-safe | Không | Không | Không |

Xem [HashMap, LinkedHashMap, TreeMap](#jc-map-impls).

**4. Điểm cần cẩn thận**

- `compare` **phải nhất quán với `equals`** nếu muốn hành vi dự đoán được; hai khóa `compare == 0` bị coi là **một**, khóa sau chỉ **ghi đè giá trị**. Xem [Comparable và Comparator](#jc-comparable-comparator).
- **Không dùng khóa mutable** làm khóa sắp xếp: sửa trường dùng để so sánh làm hỏng thứ tự ([Mutable key](#jc-mutable-hashmap-key)).
- **Không thread-safe**; cần map có thứ tự an toàn đa luồng thì dùng **`ConcurrentSkipListMap`** (skip list, O(log n), lock-free đọc), hoặc bọc `Collections.synchronizedSortedMap`.
- Giá trị `null` được phép, khóa `null` thì không (với `Comparable`).
- Bên trong `HashMap` (Java 8+), bucket dài cũng chuyển thành **cây đỏ-đen** (TreeNode) để chống va chạm ([HashMap bên trong](#java-core-1)).

**5. Khi nào chọn `TreeMap`**

Cần dữ liệu **luôn được sắp xếp**, truy vấn **khoảng/khóa gần nhất** (bảng giá theo mốc, lịch theo thời gian, phân hạng theo ngưỡng), hoặc cần duyệt theo thứ tự mà không muốn sort lại. Nếu chỉ tra cứu theo khóa chính xác, dùng `HashMap`.

### English

**Short answer:** `TreeMap` is a **key-ordered map** implemented with a **red-black tree**, a **self-balancing binary search tree**. `get`, `put`, `remove`, `containsKey` are all **O(log n)** (unlike `HashMap`'s average O(1)). Ordering follows the **keys' `Comparable`** or a **`Comparator`** given to the constructor, and two keys are "the same" based on **`compare() == 0`**, not `equals`.

**1. Structure**

- Each node (`TreeMap.Entry`) holds `key`, `value`, **left** child, **right** child, **parent** and a **colour** (red/black).
- **Binary search tree:** smaller keys go left, larger keys go right, so an **in-order** traversal yields keys in order.
- The **red-black rules** (root is black, no two adjacent red nodes, every root-to-leaf path has the same number of black nodes) guarantee a **height ≤ ~2·log₂(n+1)**, so the tree **never degenerates** into a list.
- After `put`/`remove`, the tree is **rebalanced by recolouring and left/right rotations**, costing O(log n).

**2. Navigation methods (`NavigableMap`)**

Run with keys `{10, 20, 30, 50, 70}`:

```java
tm.floorKey(25)       // 20   greatest key <= 25
tm.ceilingKey(25)     // 30   smallest key >= 25
tm.headMap(30)        // {10=v10, 20=v20}              keys < 30
tm.tailMap(30, true)  // {30=v30, 50=v50, 70=v70}      keys >= 30
tm.firstKey()         // 10
tm.lastKey()          // 70
```

Related: `lowerKey`, `higherKey`, `firstEntry`, `pollFirstEntry`, `subMap`, `descendingMap`. This is the reason to pick `TreeMap`: **range and nearest-key queries** that `HashMap` cannot do.

**3. Compared with `HashMap` and `LinkedHashMap`**

| | `HashMap` | `LinkedHashMap` | `TreeMap` |
|---|---|---|---|
| Order | Not guaranteed | Insertion (or access) order | **By key** |
| get/put | O(1) average | O(1) | **O(log n)** |
| `null` key | One allowed | One allowed | **No** (NPE with natural ordering) |
| Key comparison | `equals`+`hashCode` | `equals`+`hashCode` | **`compareTo`/`compare`** |
| Thread-safe | No | No | No |

See [HashMap, LinkedHashMap, TreeMap](#jc-map-impls).

**4. Things to watch**

- `compare` **should be consistent with `equals`** for predictable behaviour; two keys with `compare == 0` are treated as **one**, and the later one only **overwrites the value**. See [Comparable and Comparator](#jc-comparable-comparator).
- **Do not use mutable keys** for ordering: changing a compared field breaks the order ([Mutable key](#jc-mutable-hashmap-key)).
- **Not thread-safe**; for a concurrent sorted map use **`ConcurrentSkipListMap`** (skip list, O(log n), lock-free reads), or wrap with `Collections.synchronizedSortedMap`.
- `null` values are allowed, `null` keys are not (with `Comparable`).
- Internally `HashMap` (Java 8+) also turns long buckets into **red-black trees** (TreeNode) to resist collisions ([HashMap internals](#java-core-1)).

**5. When to choose `TreeMap`**

You need data **always sorted**, **range/nearest-key** queries (price tiers, calendars by time, rank by threshold), or ordered iteration without re-sorting. If you only look up exact keys, use `HashMap`.

@@@ jc-blocking-queues | LinkedBlockingQueue và ArrayBlockingQueue khác nhau thế nào? Khi nào chọn cái nào? / How do LinkedBlockingQueue and ArrayBlockingQueue differ, and when do you pick each? | java | blockingqueue,arrayblockingqueue,linkedblockingqueue,producer-consumer,r3guide | qa | Concurrency
### Tiếng Việt

**Trả lời ngắn:** Cả hai là **hàng đợi chặn (BlockingQueue)** an toàn đa luồng cho mô hình **producer-consumer**: `put` chặn khi **đầy**, `take` chặn khi **rỗng**. Khác biệt chính: **`ArrayBlockingQueue`** dựa trên **mảng cố định**, **bắt buộc có dung lượng**, dùng **một khóa chung** cho cả đưa vào và lấy ra. **`LinkedBlockingQueue`** dựa trên **các node liên kết**, dung lượng **tùy chọn** (mặc định `Integer.MAX_VALUE`, tức **gần như không giới hạn**), dùng **hai khóa riêng** (một cho `put`, một cho `take`) nên producer và consumer **chạy song song** tốt hơn.

**1. So sánh**

| | `ArrayBlockingQueue` | `LinkedBlockingQueue` |
|---|---|---|
| Cấu trúc | Mảng vòng, cấp phát **một lần** | Node liên kết, **cấp phát mỗi phần tử** |
| Dung lượng | **Bắt buộc**, cố định | Tùy chọn; **mặc định ~2³¹−1 (không giới hạn)** |
| Khóa | **Một** `ReentrantLock` cho put và take | **Hai** khóa (`putLock`, `takeLock`) + bộ đếm nguyên tử |
| Thông lượng khi nhiều producer và consumer | Thấp hơn (tranh chấp chung một khóa) | **Cao hơn** (put và take không chặn nhau) |
| Bộ nhớ và GC | Ổn định, ít rác | Mỗi phần tử một node → **nhiều rác hơn** |
| Công bằng (fairness) | Tùy chọn (`new ArrayBlockingQueue<>(n, true)`) | Không có tùy chọn |

**2. Hậu quả của "mặc định không giới hạn"**

`new LinkedBlockingQueue<>()` **không bao giờ đầy**: nếu producer nhanh hơn consumer, hàng đợi **phình mãi** và dẫn tới `OutOfMemoryError`, và không có **backpressure**. Đây cũng là lý do `Executors.newFixedThreadPool` nguy hiểm ([Thread pool khi hàng đợi đầy](#jc-threadpool-queue-full)). **Luôn đặt dung lượng**: `new LinkedBlockingQueue<>(10_000)`.

**3. Các thao tác theo ba nhóm**

| | Ném exception | Trả giá trị đặc biệt | Chặn | Chặn có timeout |
|---|---|---|---|---|
| Thêm | `add` | `offer` (false nếu đầy) | `put` | `offer(e, t, unit)` |
| Lấy | `remove` | `poll` (null nếu rỗng) | `take` | `poll(t, unit)` |

Producer-consumer thông thường: producer `put`, consumer `take`; dùng `offer/poll` với timeout để **không chặn vô hạn** và cho phép tắt hệ thống êm (gửi **poison pill** hoặc `interrupt`).

**4. Chọn thế nào**

- Cần **giới hạn chặt**, **ít rác**, hành vi dễ dự đoán, ít luồng: **`ArrayBlockingQueue`**.
- Nhiều producer và consumer cần **thông lượng cao** (và bạn đã **đặt dung lượng**): **`LinkedBlockingQueue`**.
- Bàn giao trực tiếp, không đệm: **`SynchronousQueue`** (dùng trong `newCachedThreadPool`).
- Ưu tiên theo mức độ: **`PriorityBlockingQueue`** (không giới hạn). Trì hoãn: **`DelayQueue`**.
- Cần tối đa thông lượng không khóa: **`LinkedTransferQueue`**/Disruptor.

**5. Bẫy**

- `size()` chỉ là ảnh chụp tại thời điểm, không dùng để ra quyết định.
- `put` bị chặn mà không có timeout có thể **treo luồng vĩnh viễn** nếu consumer chết.
- Với dữ liệu quan trọng, hàng đợi trong bộ nhớ **mất khi tiến trình chết**; cần bền vững thì dùng message broker ([Hàng đợi và backpressure](#sd-queue-backpressure) · [Kafka và RabbitMQ](#kafka-15)).

### English

**Short answer:** Both are thread-safe **blocking queues** for the **producer-consumer** pattern: `put` blocks when **full**, `take` blocks when **empty**. The key differences: **`ArrayBlockingQueue`** is backed by a **fixed array**, **requires a capacity**, and uses **one shared lock** for both inserting and removing. **`LinkedBlockingQueue`** is backed by **linked nodes**, has an **optional capacity** (default `Integer.MAX_VALUE`, i.e. **effectively unbounded**), and uses **two separate locks** (one for `put`, one for `take`), so producers and consumers **run in parallel** better.

**1. Comparison**

| | `ArrayBlockingQueue` | `LinkedBlockingQueue` |
|---|---|---|
| Structure | Circular array, allocated **once** | Linked nodes, **allocated per element** |
| Capacity | **Required**, fixed | Optional; **default ~2³¹−1 (unbounded)** |
| Locking | **One** `ReentrantLock` for put and take | **Two** locks (`putLock`, `takeLock`) + an atomic counter |
| Throughput with many producers/consumers | Lower (contention on one lock) | **Higher** (put and take do not block each other) |
| Memory and GC | Stable, little garbage | One node per element → **more garbage** |
| Fairness | Optional (`new ArrayBlockingQueue<>(n, true)`) | Not available |

**2. The consequence of "unbounded by default"**

`new LinkedBlockingQueue<>()` **never fills up**: if producers outpace consumers the queue **grows forever** and ends in `OutOfMemoryError`, with no **backpressure**. This is also why `Executors.newFixedThreadPool` is dangerous ([Thread pool with a full queue](#jc-threadpool-queue-full)). **Always set a capacity**: `new LinkedBlockingQueue<>(10_000)`.

**3. The operations in three families**

| | Throws exception | Returns special value | Blocks | Blocks with timeout |
|---|---|---|---|---|
| Insert | `add` | `offer` (false if full) | `put` | `offer(e, t, unit)` |
| Remove | `remove` | `poll` (null if empty) | `take` | `poll(t, unit)` |

The usual producer-consumer: producers `put`, consumers `take`; use `offer/poll` with a timeout to **avoid blocking forever** and allow a clean shutdown (send a **poison pill** or `interrupt`).

**4. How to choose**

- Need a **strict bound**, **little garbage**, predictable behaviour, few threads: **`ArrayBlockingQueue`**.
- Many producers and consumers needing **high throughput** (and you **set a capacity**): **`LinkedBlockingQueue`**.
- Direct hand-off with no buffering: **`SynchronousQueue`** (used by `newCachedThreadPool`).
- Priority order: **`PriorityBlockingQueue`** (unbounded). Delayed items: **`DelayQueue`**.
- Maximum lock-free throughput: **`LinkedTransferQueue`**/Disruptor.

**5. Traps**

- `size()` is only a snapshot; do not base decisions on it.
- A `put` that blocks with no timeout can **hang a thread forever** if consumers die.
- For important data an in-memory queue is **lost when the process dies**; for durability use a message broker ([Queues and backpressure](#sd-queue-backpressure) · [Kafka vs RabbitMQ](#kafka-15)).
