@@@ co-atos | Atos (Java Backend Developer) | company | atos,consulting,it-services | guide
Bộ câu hỏi tổng hợp từ một bài chia sẻ của ứng viên về vòng technical đầu tiên cho vị trí **Java Backend Developer** (khoảng **60 phút**, tập trung vào core Java, backend và giải quyết vấn đề). Sau vòng này ứng viên được chọn vào vòng tiếp theo, dự kiến là **cuộc trao đổi cuối với khách hàng (client)**.

*Nguồn là chia sẻ từ cộng đồng, không phải tài liệu chính thức của Atos; quy trình thật khác nhau theo dự án và quốc gia.*

### Vòng 1: Technical (~60 phút)

**Core Java**

- [ ] [HashMap, ConcurrentHashMap và synchronizedMap](#java-core-2) · [HashMap hoạt động bên trong](#java-core-1) · [Va chạm và load factor](#jc-hashmap-collision)
- [ ] [Các Collection hoạt động bên trong thế nào, fail-fast iterator](#jc-collections-internals) · [ArrayList và LinkedList](#java-core-5) · [HashMap, LinkedHashMap, TreeMap](#jc-map-impls)
- [ ] [Quản lý transaction trong Spring: readOnly, timeout, ranh giới](#sp-tx-boundaries) · [@Transactional bên trong và các bẫy](#spring-3) · [Propagation và isolation](#spring-4)

**Spring Boot và backend**

- [ ] Khái niệm backend: [Một request đi qua hệ thống thế nào](#request-flow)
- [ ] Database transaction: [ACID và khi nào chọn NoSQL](#database-15) · [Isolation trong PostgreSQL](#pg-isolation) · [Locking lạc quan và bi quan](#database-14)
- [ ] Xử lý vấn đề hiệu năng: [Ứng dụng Spring Boot chạy chậm, điều tra từng bước](#sp-slow-app) · [Điểm nghẽn khi tải tăng](#sd-bottleneck) · [10 phút đầu khi production chậm](#troubleshoot-10min)

**Kafka và Redis**

- [ ] Kafka cơ bản: [Topic, partition, offset, consumer group](#kafka-10) · [Khi nào dùng Kafka, use case](#kafka-use-cases) · [Delivery guarantee](#kafka-12)
- [ ] Redis caching: [Chiến lược cache](#cache-patterns) · [Cache với Spring và Redis](#cache-spring-redis) · [Penetration, breakdown, avalanche](#cache-problems)
- [ ] Query chậm và tối ưu: [Query chậm ở production](#database-13) · [Tối ưu câu SQL](#db-query-optimization) · [N+1](#jpa-16)

**Coding**

- [ ] [Trung bình và tổng các số chẵn](#dsa-stream-avg-even-sum) · nền tảng: [Stream API dùng cho đúng](#jc-stream-api)

### Vòng 2: Trao đổi cuối với client

Bài chia sẻ chỉ nói vòng này "dự kiến là cuộc trao đổi cuối với client", không mô tả nội dung. Với công ty dịch vụ IT, khách hàng thường muốn kiểm tra **khả năng giao tiếp**, **kinh nghiệm dự án thật** và **mức độ phù hợp với team**, hơn là hỏi sâu kỹ thuật. Gợi ý chuẩn bị:

- Giới thiệu bản thân khoảng 2 phút bằng tiếng Anh, rõ ràng và có cấu trúc.
- 2–3 dự án: vai trò của bạn, stack, quy mô, một thách thức kỹ thuật và kết quả. Ví dụ hệ thống bảo hiểm ở DXC (Java/Spring Boot, dữ liệu nhạy cảm) hoặc nền tảng quản lý endpoint ở Opswat (Go/Java, forward auth).
- Cách làm việc trong team Agile, xử lý bất đồng và deadline: [Bug khó nhất đã gặp](#behavioral-hard-bug) · [Áp lực, deadline, làm việc với team toàn cầu](#hr-culture-fit).
- Thông tin thực tế: thời gian có thể bắt đầu, mức lương kỳ vọng, múi giờ và giờ làm việc.
- Chuẩn bị câu hỏi ngược lại: [Câu hỏi nên hỏi interviewer](#hr-questions-to-ask) (tính chất dự án, stack, quy mô team, cách làm việc với client).

### Gợi ý ôn

- Đây là vòng kiểm tra **nền tảng và cách áp dụng**: câu hỏi rộng, nhưng interviewer thường đào tiếp "vì sao" và "khi nào dùng". Luôn trả lời theo dạng **khái niệm → cách hoạt động → ví dụ thực tế → bẫy thường gặp**.
- Câu `HashMap` và `ConcurrentHashMap` hay dẫn tới câu tiếp theo về thread safety và check-then-act: xem [Các cách đảm bảo thread safety](#jc-thread-safety).
- Hai câu coding rất dễ, điểm nằm ở **cách viết gọn bằng Stream** và **các trường hợp biên** (tập rỗng, tràn số, số âm). Đừng viết xong rồi im lặng, hãy nói ra các trường hợp biên.
- Câu "xử lý vấn đề hiệu năng" nên có **một câu chuyện thật** của bạn (query chậm, pool cạn, N+1, GC) theo trình tự: dấu hiệu → đo → nguyên nhân → sửa → kết quả đo lại.

@@@ dsa-stream-avg-even-sum | Tính trung bình và tổng các số chẵn của một tập số (kèm các trường hợp biên). / Compute the average and the sum of the even numbers in a collection (with edge cases). | coding | dsa,streams,warm-up,atos | qa | DSA
### Tiếng Việt

**Đề bài:** cho một tập số nguyên (mảng hoặc `List<Integer>`): (1) tính **trung bình**; (2) tính **tổng các số chẵn**. Đây là câu warm-up: interviewer không chờ thuật toán khó, mà xem bạn **có biết Stream không** và **có để ý trường hợp biên không**. Bài này không có số LeetCode tương ứng.

**Bản vòng lặp (nền tảng, luôn viết được):**

```java
static double average(int[] nums) {
    if (nums.length == 0) throw new IllegalArgumentException("empty input");
    long sum = 0;                          // long để tránh tràn số
    for (int x : nums) sum += x;
    return (double) sum / nums.length;     // ép sang double TRƯỚC khi chia
}

static long sumOfEvens(int[] nums) {
    long sum = 0;
    for (int x : nums) {
        if (x % 2 == 0) sum += x;
    }
    return sum;
}
```

**Bản Stream (gọn, interviewer thường chờ cái này):**

```java
// Mảng int[]
OptionalDouble avg = Arrays.stream(nums).average();             // rỗng -> OptionalDouble.empty()
long evenSum = Arrays.stream(nums)
        .filter(x -> x % 2 == 0)
        .asLongStream()                                         // chuyển sang long TRƯỚC khi sum
        .sum();

// List<Integer>
double avg2 = list.stream().mapToInt(Integer::intValue).average().orElse(0);
long evenSum2 = list.stream()
        .filter(x -> x % 2 == 0)
        .mapToLong(Integer::longValue)
        .sum();

// Cùng kết quả bằng Collector
double avg3 = list.stream().collect(Collectors.averagingInt(x -> x));
long evenSum3 = list.stream().filter(x -> x % 2 == 0)
        .collect(Collectors.summingLong(Integer::longValue));
```

Cần cả trung bình, tổng, min, max, count trong **một lượt duyệt**: `IntSummaryStatistics s = Arrays.stream(nums).summaryStatistics();` (`s.getAverage()`, `s.getSum()` kiểu `long`, `s.getMax()`...).

**Độ phức tạp:** O(n) thời gian, O(1) bộ nhớ phụ, chỉ duyệt một lần.

**Các trường hợp biên (phần ăn điểm):**

| Trường hợp | Vấn đề | Cách xử lý |
|---|---|---|
| **Tập rỗng** | Trung bình không xác định. Với `int`, `sum / 0` ném `ArithmeticException`; với `double`, `0.0 / 0` ra `NaN` | Hỏi interviewer: ném exception, trả `OptionalDouble`, hay trả 0. Nêu rõ lựa chọn |
| **Chia số nguyên** | `sum / n` với hai `int` **cắt phần thập phân** (`7 / 2 = 3`) | Ép một vế sang `double` trước khi chia |
| **Tràn số** | `IntStream.sum()` trả về **`int`** và tràn **âm thầm** khi tổng vượt 2³¹−1 | Cộng bằng `long` (`asLongStream()` hoặc `mapToLong`). Lưu ý `average()` của `IntStream` đã dùng bộ cộng `long` bên trong nên không tràn với số `int` thông thường |
| **Số âm** | `x % 2 == 0` đúng cho cả số âm (`-4 % 2 == 0`), nhưng kiểm tra lẻ bằng `x % 2 == 1` **sai** với số âm (`-3 % 2 == -1`) | Dùng `x % 2 == 0` cho chẵn và `x % 2 != 0` cho lẻ, hoặc `(x & 1) == 0` |
| **Phần tử `null`** | `List<Integer>` có `null` thì unboxing ném `NullPointerException` | Lọc `filter(Objects::nonNull)` trước, hoặc quy định đầu vào không có `null` |
| **Tiền tệ** | `double` có sai số nhị phân (0.1 + 0.2 ≠ 0.3) | Dùng `BigDecimal` hoặc số nguyên đơn vị nhỏ nhất; trung bình thì chỉ rõ `scale` và `RoundingMode` |

**Câu hỏi nối tiếp thường gặp:**
- *Dữ liệu là luồng, không biết trước n?* Giữ `count` và `sum`, hoặc cập nhật trung bình chạy: `avg += (x - avg) / count`. Cách này bền về số học khi tổng rất lớn.
- *Hàng trăm triệu phần tử?* `parallel()` chỉ đáng khi dữ liệu **rất lớn**, nguồn **dễ chia** (mảng, `ArrayList`, `IntStream.range`) và phép toán **kết hợp** (cộng thì được). Với tập nhỏ, overhead lớn hơn lợi ích. Xem [Stream API dùng cho đúng](#jc-stream-api).
- *Vì sao không dùng `reduce`?* Dùng được (`reduce(0L, Long::sum)`), nhưng `sum()` và `average()` của stream nguyên thủy rõ ý hơn và tránh boxing.

### English

**The task:** given a collection of integers (an array or a `List<Integer>`): (1) compute the **average**; (2) compute the **sum of the even numbers**. This is a warm-up: the interviewer isn't waiting for a hard algorithm, they want to see whether you **know streams** and **notice edge cases**. There is no matching LeetCode number.

**Loop version (the baseline you can always write):**

```java
static double average(int[] nums) {
    if (nums.length == 0) throw new IllegalArgumentException("empty input");
    long sum = 0;                          // long to avoid overflow
    for (int x : nums) sum += x;
    return (double) sum / nums.length;     // cast to double BEFORE dividing
}

static long sumOfEvens(int[] nums) {
    long sum = 0;
    for (int x : nums) {
        if (x % 2 == 0) sum += x;
    }
    return sum;
}
```

**Stream version (concise, what interviewers usually expect):**

```java
// int[] array
OptionalDouble avg = Arrays.stream(nums).average();             // empty -> OptionalDouble.empty()
long evenSum = Arrays.stream(nums)
        .filter(x -> x % 2 == 0)
        .asLongStream()                                         // convert to long BEFORE summing
        .sum();

// List<Integer>
double avg2 = list.stream().mapToInt(Integer::intValue).average().orElse(0);
long evenSum2 = list.stream()
        .filter(x -> x % 2 == 0)
        .mapToLong(Integer::longValue)
        .sum();

// Same results with a Collector
double avg3 = list.stream().collect(Collectors.averagingInt(x -> x));
long evenSum3 = list.stream().filter(x -> x % 2 == 0)
        .collect(Collectors.summingLong(Integer::longValue));
```

Need average, sum, min, max and count in **a single pass**: `IntSummaryStatistics s = Arrays.stream(nums).summaryStatistics();` (`s.getAverage()`, `s.getSum()` as a `long`, `s.getMax()`...).

**Complexity:** O(n) time, O(1) extra space, a single pass.

**Edge cases (where the points are):**

| Case | The problem | How to handle it |
|---|---|---|
| **Empty input** | The average is undefined. With `int`, `sum / 0` throws `ArithmeticException`; with `double`, `0.0 / 0` gives `NaN` | Ask the interviewer: throw, return `OptionalDouble`, or return 0. State your choice |
| **Integer division** | `sum / n` with two `int`s **truncates the fraction** (`7 / 2 = 3`) | Cast one operand to `double` before dividing |
| **Overflow** | `IntStream.sum()` returns an **`int`** and overflows **silently** past 2³¹−1 | Sum with `long` (`asLongStream()` or `mapToLong`). Note that `IntStream.average()` already uses a `long` accumulator internally, so it doesn't overflow for ordinary `int` data |
| **Negative numbers** | `x % 2 == 0` is correct for negatives too (`-4 % 2 == 0`), but testing for odd with `x % 2 == 1` is **wrong** for negatives (`-3 % 2 == -1`) | Use `x % 2 == 0` for even and `x % 2 != 0` for odd, or `(x & 1) == 0` |
| **`null` elements** | A `List<Integer>` containing `null` throws `NullPointerException` on unboxing | Filter with `filter(Objects::nonNull)` first, or define that input has no `null`s |
| **Money** | `double` has binary rounding error (0.1 + 0.2 ≠ 0.3) | Use `BigDecimal` or integer minor units; for an average, state the `scale` and `RoundingMode` |

**Typical follow-ups:**
- *The data is a stream and n isn't known up front?* Keep `count` and `sum`, or update a running average: `avg += (x - avg) / count`. It stays numerically stable when the total is huge.
- *Hundreds of millions of elements?* `parallel()` only pays off when the data is **very large**, the source **splits easily** (array, `ArrayList`, `IntStream.range`) and the operation is **associative** (addition is). For small inputs the overhead outweighs the gain. See [Using the Stream API properly](#jc-stream-api).
- *Why not `reduce`?* You can (`reduce(0L, Long::sum)`), but `sum()` and `average()` on primitive streams state the intent better and avoid boxing.

@@@ jc-stream-api | Stream API dùng sao cho đúng? Lazy, IntStream, reduce và collect, parallel stream. / How do you use the Stream API properly? Laziness, IntStream, reduce vs collect, parallel streams. | java | streams,java8,collections,atos | qa | Java core
### Tiếng Việt

*Bản ngắn gọn nằm ở [Stream API và flatMap](#java-modern-7); đây là bản đầy đủ.*

**Stream là gì:** một **pipeline** xử lý dữ liệu theo kiểu khai báo: **nguồn** (collection, mảng, file, generator) → các phép **trung gian** (`filter`, `map`, `sorted`...) → một phép **kết thúc** (`collect`, `sum`, `forEach`...). Stream **không lưu dữ liệu**, **không sửa nguồn**, và **chỉ dùng được một lần** (dùng lại ném `IllegalStateException`).

**Lazy và xử lý "theo chiều dọc":** phép trung gian **chưa chạy** cho đến khi có phép kết thúc. Khi chạy, từng phần tử đi **xuyên suốt cả pipeline** rồi mới tới phần tử kế (không phải `filter` hết cả danh sách rồi mới `map`). Nhờ vậy các phép **short-circuit** (`findFirst`, `anyMatch`, `limit`) dừng sớm, kể cả với stream vô hạn như `Stream.iterate(1, x -> x * 2).limit(10)`. Phép **có trạng thái** (`sorted`, `distinct`) phải gom dữ liệu nên làm mất lợi thế này.

**Stream nguyên thủy (`IntStream`, `LongStream`, `DoubleStream`):** tránh boxing `int ↔ Integer`, và có sẵn `sum()`, `average()`, `max()`, `summaryStatistics()`. Chuyển bằng `mapToInt`, `mapToLong`, `mapToObj`, `boxed()`. Dùng `IntStream.range(0, n)` thay cho vòng `for` có chỉ số. Chú ý `IntStream.sum()` trả về `int` và có thể tràn (xem [Trung bình và tổng số chẵn](#dsa-stream-avg-even-sum)).

**`reduce` và `collect`:**

| | `reduce` | `collect` |
|---|---|---|
| Kiểu | Rút gọn **bất biến** (ra một giá trị) | Rút gọn **có thể thay đổi** (gom vào container) |
| Dùng cho | Tổng, tích, max, nối | `List`, `Set`, `Map`, `String`, thống kê |
| Lỗi hay gặp | Dùng `reduce` để dựng `List` (copy liên tục, không an toàn khi parallel) | Tự dùng `forEach(list::add)` thay vì `collect` |

**Collector hay dùng:** `toList()`, `toSet()`, `groupingBy`, `partitioningBy`, `counting`, `summingInt`, `averagingInt`, `joining`, `toMap`.

```java
Map<String, Double> avgSalaryByDept = employees.stream()
        .collect(Collectors.groupingBy(Employee::dept,
                 Collectors.averagingDouble(Employee::salary)));

Map<Boolean, List<Integer>> evenOdd = nums.stream()
        .collect(Collectors.partitioningBy(x -> x % 2 == 0));
```

- `Collectors.toMap` ném **`IllegalStateException`** khi trùng key (truyền hàm gộp: `toMap(k, v, (a, b) -> a)`), và ném `NullPointerException` khi value là `null`.
- `Stream.toList()` (Java 16+) trả về list **không sửa được**; `Collectors.toList()` trả về `ArrayList` nhưng không đảm bảo kiểu.
- `map` biến đổi một-một; `flatMap` ánh xạ mỗi phần tử thành một stream rồi **làm phẳng**.

**Parallel stream (`parallel()`, `parallelStream()`):**
- Chạy trên **`ForkJoinPool.commonPool()` dùng chung cho cả JVM**. Một tác vụ chặn I/O trong parallel stream có thể làm đứng các phần khác của ứng dụng cùng dùng pool này.
- **Đáng dùng khi:** dữ liệu lớn, tính toán nặng CPU, nguồn dễ chia (mảng, `ArrayList`, `IntStream.range`), phép toán không trạng thái và kết hợp.
- **Không nên khi:** dữ liệu nhỏ, I/O, nguồn khó chia (`LinkedList`, `Stream.iterate`), phép toán phụ thuộc thứ tự, hoặc có **trạng thái dùng chung**.
- Luôn **đo** trước và sau. Parallel không tự động nhanh hơn.

**Các bẫy thường gặp:**
- **Side effect trong lambda** (sửa biến bên ngoài, `forEach` cộng dồn vào list): sai khi parallel và khó đọc. Hãy dùng `collect`.
- `peek` chỉ để debug, không dùng để xử lý logic.
- Lambda **không ném được checked exception**; phải bọc lại.
- Pipeline quá dài khó đọc: tách biến trung gian hoặc phương thức có tên.
- Stream không phải lúc nào cũng nhanh hơn vòng lặp. Với đường chạy nóng, dùng kiểu nguyên thủy và cần thoát sớm theo điều kiện phức tạp, vòng `for` có thể rõ ràng và nhanh hơn.

### English

*A short version is in [Stream API and flatMap](#java-modern-7); this is the full one.*

**What a stream is:** a declarative data-processing **pipeline**: a **source** (collection, array, file, generator) → **intermediate** operations (`filter`, `map`, `sorted`...) → one **terminal** operation (`collect`, `sum`, `forEach`...). A stream **stores no data**, **doesn't modify its source**, and **can be consumed only once** (reusing it throws `IllegalStateException`).

**Lazy, and processed "vertically":** intermediate operations **don't run** until a terminal operation is called. When they do, each element travels **through the whole pipeline** before the next one starts (it isn't `filter` over the whole list and then `map`). That's why **short-circuit** operations (`findFirst`, `anyMatch`, `limit`) can stop early, even on infinite streams such as `Stream.iterate(1, x -> x * 2).limit(10)`. **Stateful** operations (`sorted`, `distinct`) must buffer data and lose that advantage.

**Primitive streams (`IntStream`, `LongStream`, `DoubleStream`):** avoid `int ↔ Integer` boxing and provide `sum()`, `average()`, `max()`, `summaryStatistics()`. Convert with `mapToInt`, `mapToLong`, `mapToObj`, `boxed()`. Use `IntStream.range(0, n)` instead of an indexed `for`. Note that `IntStream.sum()` returns an `int` and can overflow (see [Average and sum of evens](#dsa-stream-avg-even-sum)).

**`reduce` vs `collect`:**

| | `reduce` | `collect` |
|---|---|---|
| Kind | **Immutable** reduction (produces one value) | **Mutable** reduction (gathers into a container) |
| Use for | Sum, product, max, concatenation | `List`, `Set`, `Map`, `String`, statistics |
| Common mistake | Using `reduce` to build a `List` (constant copying, unsafe in parallel) | Using `forEach(list::add)` instead of `collect` |

**Collectors you'll use:** `toList()`, `toSet()`, `groupingBy`, `partitioningBy`, `counting`, `summingInt`, `averagingInt`, `joining`, `toMap`.

```java
Map<String, Double> avgSalaryByDept = employees.stream()
        .collect(Collectors.groupingBy(Employee::dept,
                 Collectors.averagingDouble(Employee::salary)));

Map<Boolean, List<Integer>> evenOdd = nums.stream()
        .collect(Collectors.partitioningBy(x -> x % 2 == 0));
```

- `Collectors.toMap` throws **`IllegalStateException`** on duplicate keys (pass a merge function: `toMap(k, v, (a, b) -> a)`), and throws `NullPointerException` when a value is `null`.
- `Stream.toList()` (Java 16+) returns an **unmodifiable** list; `Collectors.toList()` returns an `ArrayList` but makes no promise about the type.
- `map` transforms one-to-one; `flatMap` maps each element to a stream and **flattens** the results.

**Parallel streams (`parallel()`, `parallelStream()`):**
- They run on the **JVM-wide `ForkJoinPool.commonPool()`**. A blocking I/O task inside a parallel stream can stall other parts of the application that share that pool.
- **Worth it when:** the data is large, the work is CPU-bound, the source splits easily (array, `ArrayList`, `IntStream.range`), and the operation is stateless and associative.
- **Avoid when:** the data is small, the work is I/O, the source splits badly (`LinkedList`, `Stream.iterate`), the operation depends on order, or there is **shared mutable state**.
- Always **measure** before and after. Parallel is not automatically faster.

**Common pitfalls:**
- **Side effects in lambdas** (mutating outside variables, `forEach` accumulating into a list): wrong under parallel and hard to read. Use `collect`.
- `peek` is for debugging, not for business logic.
- Lambdas **can't throw checked exceptions**; you have to wrap them.
- Very long pipelines are hard to read: extract named intermediate variables or methods.
- Streams aren't always faster than loops. On hot paths with primitives, or when you need an early exit based on complex conditions, a `for` loop can be clearer and faster.

@@@ jc-collections-internals | Các Collection chính hoạt động bên trong thế nào? Fail-fast iterator là gì? / How do the main collections work internally, and what is a fail-fast iterator? | java | collections,internals,iterator,atos | qa | Java core
### Tiếng Việt

*Bổ sung cho [ArrayList và LinkedList](#java-core-5), [HashMap bên trong](#java-core-1) và [HashMap, LinkedHashMap, TreeMap](#jc-map-impls).*

**ArrayList:** bọc một mảng `Object[]`. Từ Java 8 mảng được **cấp phát lười**: khởi tạo rỗng, đến lần `add` đầu mới tạo mảng dung lượng **10**. Khi đầy, tạo mảng mới lớn khoảng **1,5 lần** (`old + (old >> 1)`) rồi copy bằng `Arrays.copyOf`. Vì vậy `add` cuối là **O(1) khấu hao**; `remove` hoặc chèn giữa phải **dời phần tử** (O(n)). Biết trước kích thước thì dùng `new ArrayList<>(n)` hoặc `ensureCapacity`. Lớp này implement `RandomAccess` để thuật toán biết truy cập theo chỉ số là rẻ.

**HashSet:** bên trong là một **`HashMap`**; phần tử là **key**, value là một object giả dùng chung (`PRESENT`). Nên `HashSet` dùng đúng hợp đồng `equals`/`hashCode` như key của HashMap, `add`/`contains` là **O(1) trung bình**. `LinkedHashSet` giữ thứ tự thêm vào.

**TreeSet và TreeMap:** là **cây đỏ đen** (cân bằng), mọi thao tác **O(log n)**, dữ liệu **luôn được sắp xếp** và có các phép điều hướng (`floor`, `ceiling`, `headSet`, `subMap`). Cần phần tử `Comparable` hoặc truyền `Comparator`. Với `TreeSet`/`TreeMap`, **hai phần tử bằng nhau khi `compare` trả về 0** (không dùng `equals`), nên comparator nên nhất quán với `equals`.

**PriorityQueue:** là **min-heap nhị phân** lưu trong một mảng. `offer` và `poll` là **O(log n)**, `peek` là **O(1)**. Lưu ý: **duyệt PriorityQueue không cho ra thứ tự đã sắp**, chỉ phần tử đầu là nhỏ nhất. `remove(Object)` là **O(n)**. Muốn max-heap: `new PriorityQueue<>(Comparator.reverseOrder())`. Không thread-safe (dùng `PriorityBlockingQueue`).

**ArrayDeque:** **mảng vòng**, thêm hoặc lấy ở hai đầu đều **O(1)**, không cho phần tử `null`. Là lựa chọn mặc định cho stack và queue.

| Cấu trúc | Truy cập | Thêm | Tìm (`contains`) | Ghi chú |
|---|---|---|---|---|
| ArrayList | O(1) theo chỉ số | O(1) khấu hao (cuối) | O(n) | Mảng động |
| LinkedList | O(n) | O(1) nếu đã có node | O(n) | Hiếm khi tốt hơn ArrayList |
| HashSet / HashMap | | O(1) trung bình | O(1) trung bình | Không có thứ tự |
| TreeSet / TreeMap | | O(log n) | O(log n) | Luôn sắp xếp |
| PriorityQueue | `peek` O(1) | `offer` O(log n) | O(n) | Heap, không duyệt theo thứ tự |
| ArrayDeque | | O(1) hai đầu | O(n) | Stack và queue |

**Fail-fast iterator:** mỗi collection không an toàn thread (ArrayList, HashMap...) có bộ đếm **`modCount`** tăng mỗi khi **thay đổi cấu trúc** (thêm, xóa). Iterator ghi lại **`expectedModCount`** lúc tạo; mỗi lần `next()` nó so sánh, nếu khác thì ném **`ConcurrentModificationException`**.

```java
for (String s : list) {
    if (s.isEmpty()) list.remove(s);   // CME: sửa list trong khi đang duyệt
}
```

- Đây là cơ chế **best-effort** để phát hiện bug, **không phải** đảm bảo an toàn thread. Lỗi này xảy ra cả khi **chỉ một thread**.
- Chi tiết hay bị hỏi: xóa phần tử **áp chót** trong vòng for-each lại **không** ném exception (vì `hasNext()` trả về `false` do `cursor == size`). Đừng dựa vào hành vi này.
- **Cách sửa đúng:** `Iterator.remove()`, hoặc `list.removeIf(String::isEmpty)`, hoặc gom phần tử cần xóa rồi xóa sau, hoặc duyệt trên bản sao.

**Weakly consistent và snapshot iterator** (collection concurrent): `ConcurrentHashMap` có iterator **weakly consistent** (không ném CME, có thể thấy hoặc không thấy thay đổi đang diễn ra). `CopyOnWriteArrayList` có iterator **snapshot** (duyệt trên bản sao lúc tạo iterator; **mỗi lần ghi copy cả mảng**, nên chỉ hợp khi **đọc nhiều, ghi hiếm** như danh sách listener).

**Collection bất biến và các khác biệt dễ nhầm:**
- `List.of(...)` (Java 9+): **thực sự bất biến**, không cho `null`. `List.copyOf(c)` tạo bản sao bất biến.
- `Collections.unmodifiableList(list)`: chỉ là **view không sửa được**; nếu list gốc đổi thì view đổi theo.
- `Arrays.asList(array)`: list **kích thước cố định** phía trên mảng; `set` được, `add`/`remove` ném `UnsupportedOperationException`, và sửa list thì mảng gốc đổi theo.

### English

*Complements [ArrayList vs LinkedList](#java-core-5), [How HashMap works](#java-core-1) and [HashMap, LinkedHashMap, TreeMap](#jc-map-impls).*

**ArrayList:** wraps an `Object[]`. Since Java 8 the array is **allocated lazily**: it starts empty, and the first `add` creates an array of capacity **10**. When full, it allocates a new array about **1.5 times** larger (`old + (old >> 1)`) and copies with `Arrays.copyOf`. So appending is **amortized O(1)**; `remove` or a middle insert must **shift elements** (O(n)). If you know the size, use `new ArrayList<>(n)` or `ensureCapacity`. It implements `RandomAccess` so algorithms know index access is cheap.

**HashSet:** internally a **`HashMap`**; elements are the **keys** and the value is a shared dummy object (`PRESENT`). So `HashSet` relies on the same `equals`/`hashCode` contract as HashMap keys, and `add`/`contains` are **O(1) on average**. `LinkedHashSet` preserves insertion order.

**TreeSet and TreeMap:** a balanced **red-black tree**, every operation is **O(log n)**, data is **always sorted**, and navigation methods exist (`floor`, `ceiling`, `headSet`, `subMap`). Elements must be `Comparable`, or you pass a `Comparator`. In `TreeSet`/`TreeMap`, **two elements are equal when `compare` returns 0** (`equals` isn't used), so the comparator should be consistent with `equals`.

**PriorityQueue:** a **binary min-heap** stored in an array. `offer` and `poll` are **O(log n)**, `peek` is **O(1)**. Note: **iterating a PriorityQueue does not give sorted order**, only the head is the minimum. `remove(Object)` is **O(n)**. For a max-heap: `new PriorityQueue<>(Comparator.reverseOrder())`. Not thread-safe (use `PriorityBlockingQueue`).

**ArrayDeque:** a **circular array**; adding or taking at either end is **O(1)**; it rejects `null` elements. It's the default choice for a stack or a queue.

| Structure | Access | Add | Search (`contains`) | Notes |
|---|---|---|---|---|
| ArrayList | O(1) by index | amortized O(1) (end) | O(n) | Dynamic array |
| LinkedList | O(n) | O(1) if you hold the node | O(n) | Rarely better than ArrayList |
| HashSet / HashMap | | O(1) average | O(1) average | Unordered |
| TreeSet / TreeMap | | O(log n) | O(log n) | Always sorted |
| PriorityQueue | `peek` O(1) | `offer` O(log n) | O(n) | Heap, not iterated in order |
| ArrayDeque | | O(1) at both ends | O(n) | Stack and queue |

**Fail-fast iterator:** every non-thread-safe collection (ArrayList, HashMap...) keeps a **`modCount`** counter that increases on every **structural modification** (add, remove). An iterator records **`expectedModCount`** when created; each `next()` compares them and throws **`ConcurrentModificationException`** if they differ.

```java
for (String s : list) {
    if (s.isEmpty()) list.remove(s);   // CME: modifying the list while iterating it
}
```

- This is a **best-effort** bug detector, **not** a thread-safety guarantee. It happens even with **a single thread**.
- A detail interviewers like: removing the **second-to-last** element inside a for-each loop does **not** throw (because `hasNext()` returns `false` as `cursor == size`). Don't rely on that.
- **The correct fixes:** `Iterator.remove()`, or `list.removeIf(String::isEmpty)`, or collect the elements to remove and remove them afterwards, or iterate over a copy.

**Weakly consistent and snapshot iterators** (concurrent collections): `ConcurrentHashMap` has **weakly consistent** iterators (no CME; they may or may not reflect in-flight changes). `CopyOnWriteArrayList` has **snapshot** iterators (iterating a copy taken when the iterator was created; **every write copies the whole array**, so it only suits **read-heavy, write-rare** cases such as listener lists).

**Immutable collections and easily confused differences:**
- `List.of(...)` (Java 9+): **truly immutable**, no `null`s. `List.copyOf(c)` makes an immutable copy.
- `Collections.unmodifiableList(list)`: only an **unmodifiable view**; if the original list changes, the view changes too.
- `Arrays.asList(array)`: a **fixed-size** list over the array; `set` works, `add`/`remove` throw `UnsupportedOperationException`, and writing to the list writes through to the array.

@@@ sp-tx-boundaries | Quản lý transaction trong Spring: readOnly, timeout, ranh giới transaction và TransactionTemplate. / Transaction management in Spring: readOnly, timeout, transaction boundaries and TransactionTemplate. | spring | spring,transaction,performance,atos | qa | Spring và Spring Boot
### Tiếng Việt

*Nối tiếp [@Transactional bên trong và các bẫy](#spring-3) và [Propagation và isolation](#spring-4). Hai bài đó nói về cơ chế; bài này nói về cách **dùng đúng** trong code thật.*

**1. `readOnly = true`:** là một **gợi ý tối ưu**, không phải bảo vệ tuyệt đối. Tùy tầng bên dưới, nó có thể:
- Với Hibernate/JPA, Spring thường đặt **flush mode MANUAL**: bỏ qua dirty checking và flush, **nhanh hơn** và tránh ghi nhầm.
- Báo cho driver/CSDL biết đây là transaction chỉ đọc (PostgreSQL sẽ từ chối `INSERT` với lỗi "cannot execute INSERT in a read-only transaction"; hành vi khác nhau theo CSDL).
- Cho phép **DataSource định tuyến sang read replica** nếu bạn cấu hình như vậy.

Dùng cho các service method chỉ đọc. Đừng giả định nó chặn mọi ghi trên mọi CSDL.

**2. `timeout`:** số giây tối đa cho transaction. Spring đặt **query timeout** cho các câu lệnh và kiểm tra hạn chót; nó **không** ngắt được đoạn code Java đang chạy tùy ý. Đặt timeout hợp lý để một transaction bị kẹt không giữ khóa và connection mãi.

**3. Thuộc tính chỉ có hiệu lực khi transaction được tạo mới.** `isolation`, `timeout`, `readOnly` chỉ áp dụng ở chỗ **bắt đầu** transaction. Khi một method `REQUIRED` **tham gia** transaction đang có của method ngoài, các thuộc tính này của nó **bị bỏ qua** (isolation chỉ bị kiểm tra nếu bật `validateExistingTransaction`). Nên đặt chúng ở **method vào đầu tiên** (thường là service method công khai).

**4. Ranh giới transaction (quan trọng nhất):**
- Đặt ở **tầng service**, không đặt ở controller hay repository đơn lẻ.
- Giữ transaction **ngắn**: transaction giữ **connection** (pool thường chỉ 10 connection với HikariCP mặc định) và **khóa** dòng. Transaction dài làm cạn pool và gây chờ khóa.
- **Không bỏ vào transaction** những việc chậm hoặc ngoài CSDL: gọi HTTP bên ngoài, gửi Kafka, upload file, tính toán nặng. Hãy làm chúng **sau khi commit** (`@TransactionalEventListener(phase = AFTER_COMMIT)`) hoặc dùng [outbox](#microservices-4). `@Transactional` **không bao** việc gửi Kafka; 2 CSDL khác nhau cũng **không cùng atomic** (xem [2PC](#dt-2pc) và saga).
- **Open Session In View** (`spring.jpa.open-in-view`, mặc định bật trong Spring Boot): cho phép lazy loading ngoài transaction và có thể **che giấu N+1** ([N+1](#jpa-16)). Nhiều team tắt nó và nạp đủ dữ liệu trong service.

**5. Lập trình transaction bằng `TransactionTemplate`:** khi chỉ một đoạn nhỏ cần transaction, hoặc cần kiểm soát chính xác, hoặc **tránh bẫy self-invocation** (gọi `this.method()` không qua proxy nên `@Transactional` không chạy).

```java
@Service
class PaymentService {
    private final TransactionTemplate tx;

    PaymentService(PlatformTransactionManager tm) {
        this.tx = new TransactionTemplate(tm);
        this.tx.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);
    }

    void settle(long id) {
        PaymentResult r = callGateway(id);              // ngoài transaction
        tx.executeWithoutResult(status -> {             // transaction ngắn, chỉ ghi DB
            paymentRepo.markSettled(id, r);
        });
    }
}
```

**6. Transaction gắn với thread.** Spring lưu context trong `ThreadLocal`, nên code chạy ở **thread khác** (`@Async`, `CompletableFuture`, executor) **không nằm trong** transaction của thread gọi. Virtual thread cũng vậy.

**7. Nhắc lại luật rollback:** mặc định chỉ rollback với **unchecked exception** (`RuntimeException`, `Error`); checked exception thì **commit**, trừ khi `rollbackFor`. Nếu `catch` exception rồi **nuốt** đi thì Spring không thấy lỗi và vẫn commit. Chi tiết ở [spring-3](#spring-3).

**8. Nhiều DataSource:** phải chỉ định `@Transactional("tenTransactionManager")` cho đúng nguồn; mỗi manager quản lý **một** nguồn.

**Checklist trả lời nhanh:** đặt ở service · ngắn · không gọi ngoài trong transaction · `readOnly` cho truy vấn · biết rollback luật · biết self-invocation · biết thread khác không tham gia.

### English

*Follows [@Transactional internals and traps](#spring-3) and [Propagation and isolation](#spring-4). Those cover the mechanism; this one covers **using it well** in real code.*

**1. `readOnly = true`:** an **optimization hint**, not an absolute guard. Depending on the layers below, it may:
- With Hibernate/JPA, Spring usually sets **flush mode MANUAL**: it skips dirty checking and flushing, which is **faster** and prevents accidental writes.
- Tell the driver/database this is a read-only transaction (PostgreSQL rejects an `INSERT` with "cannot execute INSERT in a read-only transaction"; behavior varies by database).
- Let a **routing DataSource send it to a read replica** if you've configured that.

Use it on read-only service methods. Don't assume it blocks every write on every database.

**2. `timeout`:** the maximum seconds for the transaction. Spring sets a **query timeout** on statements and checks the deadline; it **cannot** interrupt arbitrary Java code that is running. Set a sensible timeout so a stuck transaction doesn't hold locks and a connection forever.

**3. Attributes only take effect when a transaction is newly started.** `isolation`, `timeout` and `readOnly` apply only where the transaction **begins**. When a `REQUIRED` method **joins** an existing outer transaction, its own values are **ignored** (isolation is only checked if you enable `validateExistingTransaction`). So put them on the **entry method** (usually the public service method).

**4. Transaction boundaries (the most important part):**
- Put them at the **service layer**, not on controllers or individual repositories.
- Keep transactions **short**: a transaction holds a **connection** (the HikariCP pool defaults to just 10) and row **locks**. Long transactions exhaust the pool and cause lock waits.
- **Keep slow or non-database work out of the transaction**: external HTTP calls, Kafka sends, file uploads, heavy computation. Do it **after commit** (`@TransactionalEventListener(phase = AFTER_COMMIT)`) or use the [outbox](#microservices-4). `@Transactional` **doesn't cover** a Kafka send, and two different databases are **not atomic together** (see [2PC](#dt-2pc) and sagas).
- **Open Session In View** (`spring.jpa.open-in-view`, enabled by default in Spring Boot): allows lazy loading outside the transaction and can **hide N+1** ([N+1](#jpa-16)). Many teams disable it and load everything needed inside the service.

**5. Programmatic transactions with `TransactionTemplate`:** when only a small block needs a transaction, you need precise control, or you want to **avoid the self-invocation trap** (calling `this.method()` bypasses the proxy so `@Transactional` doesn't run).

```java
@Service
class PaymentService {
    private final TransactionTemplate tx;

    PaymentService(PlatformTransactionManager tm) {
        this.tx = new TransactionTemplate(tm);
        this.tx.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);
    }

    void settle(long id) {
        PaymentResult r = callGateway(id);              // outside the transaction
        tx.executeWithoutResult(status -> {             // short transaction, DB writes only
            paymentRepo.markSettled(id, r);
        });
    }
}
```

**6. Transactions are bound to a thread.** Spring keeps the context in a `ThreadLocal`, so code running on **another thread** (`@Async`, `CompletableFuture`, an executor) is **not part of** the caller's transaction. The same is true for virtual threads.

**7. Rollback rules, again:** by default only **unchecked exceptions** (`RuntimeException`, `Error`) roll back; checked exceptions **commit** unless you set `rollbackFor`. If you `catch` an exception and **swallow** it, Spring never sees the failure and still commits. Details in [spring-3](#spring-3).

**8. Multiple DataSources:** specify `@Transactional("transactionManagerName")` to pick the right one; each manager handles **one** resource.

**Quick-answer checklist:** service layer · short · no external calls inside · `readOnly` for queries · know the rollback rules · know self-invocation · know other threads don't join.

@@@ sp-slow-app | Ứng dụng Spring Boot chạy chậm: bạn điều tra từng bước thế nào? / A Spring Boot application is slow: how do you investigate it step by step? | spring | spring,performance,troubleshooting,observability,atos | qa | Spring và Spring Boot
### Tiếng Việt

*Đây là bản **riêng cho Java/Spring**. Bản mức hệ thống ở [Điểm nghẽn khi tải tăng](#sd-bottleneck) và [10 phút đầu khi production chậm](#troubleshoot-10min).*

**Nguyên tắc:** đừng đoán và đừng sửa nhiều thứ cùng lúc. Đi theo trình tự **mô tả triệu chứng → đo → khoanh vùng → tìm nguyên nhân → sửa một thứ → đo lại**.

**Bước 0. Mô tả triệu chứng chính xác:** chậm **endpoint nào**, ở **percentile nào** (p50, p95, p99), **từ khi nào** (sau deploy? khi tải tăng?), có kèm lỗi không? "Chậm" do CPU, do chờ, hay do hàng đợi là ba chuyện khác nhau.

**Bước 1. Nhìn metric (Actuator + Micrometer + Prometheus/Grafana):**
- `http.server.requests`: độ trễ và số request theo endpoint.
- `hikaricp.connections.active`, `.pending`, `.acquire`: **pending > 0 kéo dài = pool cạn**, request đang xếp hàng chờ connection.
- `jvm.gc.pause`, `jvm.memory.used`: GC dài hoặc heap đầy.
- `jvm.threads.*`, `tomcat.threads.busy` (cần bật `server.tomcat.mbeanregistry.enabled`), metric của executor: thread pool đã đầy chưa.
- CPU của process và của container.

**Bước 2. Tracing để biết thời gian đi đâu:** OpenTelemetry/Zipkin/Jaeger hoặc APM cho thấy từng **span**: DB, HTTP client, Redis, Kafka. Nhiều khi một span ngoài chiếm 90% thời gian.

**Bước 3. Thread dump (3 lần, cách nhau 5–10 giây):** `jcmd <pid> Thread.print` hoặc `jstack <pid>`. Đọc xem phần lớn thread đang làm gì:

| Dấu hiệu trong dump | Ý nghĩa |
|---|---|
| Nhiều thread chờ ở `HikariPool.getConnection` | Pool cạn, hoặc transaction giữ connection quá lâu |
| Nhiều thread `BLOCKED` trên cùng một lock | Tranh chấp khóa (synchronized, singleton dùng chung) |
| Nhiều thread ở `socketRead`/`SocketInputStream` | Đang chờ một dịch vụ ngoài hoặc DB, thiếu timeout |
| Vài thread `RUNNABLE` cùng một đoạn code | Vòng lặp nóng, regex tệ, serialization lớn |

**Bước 4. CPU cao:** tìm thread tốn CPU bằng `top -H -p <pid>`, đổi thread id sang hex và đối chiếu trường `nid` trong thread dump. Hoặc dùng profiler: **JFR** (`jcmd <pid> JFR.start duration=60s filename=/tmp/rec.jfr`, mở bằng JDK Mission Control) hoặc **async-profiler** (flame graph). Ít overhead, dùng được cả trên production.

**Bước 5. Bộ nhớ và GC:** bật GC log (`-Xlog:gc*`). Full GC liên tục hoặc pause dài nghĩa là heap nhỏ hoặc có **leak**. Dùng `jcmd <pid> GC.class_histogram` để xem lớp nào chiếm nhiều nhất, `jcmd <pid> GC.heap_dump /tmp/heap.hprof` rồi phân tích bằng Eclipse MAT. Luôn bật `-XX:+HeapDumpOnOutOfMemoryError` trên production.

**Bước 6. Database (thủ phạm số một):**
- Bật **slow query log**, chạy `EXPLAIN (ANALYZE)`: thiếu index, quét toàn bảng ([tối ưu SQL](#db-query-optimization), [query chậm ở production](#database-13)).
- **N+1:** đếm số câu SQL mỗi request (log SQL, `datasource-proxy`, Hibernate statistics) ([N+1](#jpa-16)).
- **Pool cạn** do transaction dài hoặc pool nhỏ: ước lượng theo Little's law, số connection cần ≈ **throughput × thời gian giữ connection**, và không vượt quá `max_connections` của CSDL ([PgBouncer](#pg-pooling), [ranh giới transaction](#sp-tx-boundaries)).
- **Chờ khóa** (lock wait) và deadlock.

**Bước 7. Gọi dịch vụ ngoài:** thiếu **timeout** (connect và read) là lỗi kinh điển; thiếu pool cho HTTP client; **retry** khuếch đại tải; cần circuit breaker và bulkhead ([Circuit breaker](#arch-cb-open)).

**Bước 8. Thread pool và mô hình xử lý:** Tomcat mặc định tối đa **200 thread** (`server.tomcat.threads.max`); `@Async` mặc định có hàng đợi; trong WebFlux **không được gọi code chặn** trên event loop.

**Bước 9. Các nguyên nhân hay bị bỏ sót:**
- Log quá nhiều hoặc appender đồng bộ, level DEBUG ở production.
- Serialize JSON các object rất lớn.
- JVM mới khởi động chưa được JIT tối ưu (warm-up).
- Container bị **CPU throttling** do giới hạn `cpu` quá thấp (JVM thấy ít core hơn).

**Bước 10. Sửa và kiểm chứng:** thay **một** thứ mỗi lần, **load test** (k6, Gatling, JMeter) trước và sau, so sánh p95/p99. Thêm cảnh báo cho metric đã tìm ra (pool pending, GC pause, p99).

**Cách kể một câu chuyện thật trong phỏng vấn:** *dấu hiệu* (p99 tăng gấp 5 sau deploy) → *đo* (`hikaricp.pending` > 0, thread dump thấy chờ connection) → *nguyên nhân* (một transaction giữ connection trong lúc gọi API ngoài) → *sửa* (đưa cuộc gọi ra ngoài transaction) → *kết quả* (p99 về mức cũ).

### English

*This is the **Java/Spring-specific** version. The system-level versions are [Bottleneck under load](#sd-bottleneck) and [The first 10 minutes when production is slow](#troubleshoot-10min).*

**Principle:** don't guess and don't change several things at once. Follow **describe the symptom → measure → narrow down → find the cause → fix one thing → measure again**.

**Step 0. Describe the symptom precisely:** **which endpoint** is slow, at **which percentile** (p50, p95, p99), **since when** (after a deploy? when load grew?), and are there errors too? "Slow" because of CPU, waiting, or queuing are three different problems.

**Step 1. Look at metrics (Actuator + Micrometer + Prometheus/Grafana):**
- `http.server.requests`: latency and request counts per endpoint.
- `hikaricp.connections.active`, `.pending`, `.acquire`: **pending > 0 for a sustained period = pool exhaustion**, requests are queuing for a connection.
- `jvm.gc.pause`, `jvm.memory.used`: long GC pauses or a full heap.
- `jvm.threads.*`, `tomcat.threads.busy` (requires `server.tomcat.mbeanregistry.enabled`), executor metrics: is a thread pool saturated?
- Process and container CPU.

**Step 2. Tracing to see where the time goes:** OpenTelemetry/Zipkin/Jaeger or an APM shows each **span**: DB, HTTP client, Redis, Kafka. Often one external span accounts for 90% of the time.

**Step 3. Thread dumps (3 of them, 5–10 seconds apart):** `jcmd <pid> Thread.print` or `jstack <pid>`. Read what most threads are doing:

| Sign in the dump | Meaning |
|---|---|
| Many threads waiting in `HikariPool.getConnection` | Pool exhausted, or transactions hold connections too long |
| Many threads `BLOCKED` on the same lock | Lock contention (synchronized, a shared singleton) |
| Many threads in `socketRead`/`SocketInputStream` | Waiting on an external service or DB, missing timeout |
| A few `RUNNABLE` threads in the same code | A hot loop, bad regex, large serialization |

**Step 4. High CPU:** find the hot thread with `top -H -p <pid>`, convert the thread id to hex and match the `nid` field in the thread dump. Or use a profiler: **JFR** (`jcmd <pid> JFR.start duration=60s filename=/tmp/rec.jfr`, open in JDK Mission Control) or **async-profiler** (flame graph). Both have low overhead and are usable in production.

**Step 5. Memory and GC:** enable GC logging (`-Xlog:gc*`). Constant full GCs or long pauses mean the heap is too small or there is a **leak**. Use `jcmd <pid> GC.class_histogram` to see which classes dominate, and `jcmd <pid> GC.heap_dump /tmp/heap.hprof` then analyze it with Eclipse MAT. Always run production with `-XX:+HeapDumpOnOutOfMemoryError`.

**Step 6. Database (the number-one culprit):**
- Turn on the **slow query log** and run `EXPLAIN (ANALYZE)`: missing indexes, full table scans ([SQL optimization](#db-query-optimization), [slow query in production](#database-13)).
- **N+1:** count SQL statements per request (SQL logging, `datasource-proxy`, Hibernate statistics) ([N+1](#jpa-16)).
- **Pool exhaustion** from long transactions or a small pool: estimate with Little's law, connections needed ≈ **throughput × connection hold time**, and stay under the database's `max_connections` ([PgBouncer](#pg-pooling), [transaction boundaries](#sp-tx-boundaries)).
- **Lock waits** and deadlocks.

**Step 7. External calls:** missing **timeouts** (connect and read) are the classic mistake; no connection pool in the HTTP client; **retries** amplifying load; you need circuit breakers and bulkheads ([Circuit breaker](#arch-cb-open)).

**Step 8. Thread pools and processing model:** Tomcat defaults to at most **200 threads** (`server.tomcat.threads.max`); `@Async` executors queue work; in WebFlux you **must not run blocking code** on the event loop.

**Step 9. Causes that get overlooked:**
- Excessive logging or a synchronous appender, DEBUG level in production.
- Serializing very large JSON objects.
- A freshly started JVM that the JIT hasn't optimized yet (warm-up).
- Container **CPU throttling** from a too-low `cpu` limit (the JVM sees fewer cores).

**Step 10. Fix and verify:** change **one** thing at a time, **load test** (k6, Gatling, JMeter) before and after, compare p95/p99. Add alerts for the metric you found (pool pending, GC pause, p99).

**How to tell a real story in an interview:** *symptom* (p99 five times higher after a deploy) → *measurement* (`hikaricp.pending` > 0, thread dump shows threads waiting for a connection) → *cause* (a transaction held a connection while calling an external API) → *fix* (moved the call outside the transaction) → *result* (p99 back to normal).

@@@ kafka-use-cases | Khi nào nên và không nên dùng Kafka? Các use case điển hình là gì? / When should and shouldn't you use Kafka, and what are the typical use cases? | messaging | kafka,use-cases,event-driven,atos | qa | Kafka và messaging
### Tiếng Việt

*Phần cơ bản nằm ở [Topic, partition, offset, consumer group](#kafka-10) và [Kafka nhanh nhờ đâu, ISR, exactly-once](#kafka-internals). Bài này trả lời "dùng Kafka cho việc gì".*

**Kafka về bản chất là gì:** một **log phân tán, chỉ ghi thêm, được lưu bền và nhân bản**. Producer ghi vào cuối log, consumer đọc theo **offset** và có thể **đọc lại**. Khác hàng đợi truyền thống: message **không bị xóa khi được đọc**, mà giữ theo thời gian hoặc dung lượng.

**Use case điển hình:**

| Use case | Ví dụ |
|---|---|
| **Tách rời và xử lý bất đồng bộ giữa các service** | Đơn hàng được tạo → phát sự kiện → service kho, thanh toán, thông báo, báo cáo xử lý riêng |
| **Kiến trúc hướng sự kiện, microservices** | Kết hợp [outbox](#microservices-4) để phát sự kiện đáng tin cậy |
| **Thu thập log và metric** | Hàng nghìn service đẩy log vào Kafka rồi vào Elasticsearch hoặc kho dữ liệu |
| **Change Data Capture (CDC)** | Debezium đọc binlog CSDL → Kafka → cập nhật search index, cache, data warehouse |
| **Audit trail, event sourcing** | Giữ toàn bộ lịch sử sự kiện, **phát lại** để dựng lại trạng thái |
| **Stream processing thời gian thực** | Phát hiện gian lận, thống kê trực tiếp (Kafka Streams, Flink) |
| **Giảm xóc tải đột biến (buffering)** | Hệ thống đầu cuối chậm hơn; Kafka hấp thụ đỉnh tải |
| **Tích hợp dữ liệu giữa nhiều hệ thống** | Một nguồn sự kiện, nhiều bên đọc độc lập mà không ảnh hưởng nhau |

**Ví dụ trong bảo hiểm/tài chính:** sự kiện `PolicyIssued` được ghi vào Kafka; service tính phí, service gửi email, service báo cáo và hệ thống kiểm toán mỗi bên có **consumer group riêng**, đọc cùng sự kiện theo tốc độ của mình, và một bên chậm hay chết không làm chậm bên khác.

**Khi nào KHÔNG nên dùng Kafka:**
- **Request/response đồng bộ** (cần kết quả ngay): dùng HTTP hoặc gRPC.
- **Hàng đợi tác vụ đơn giản** cần routing linh hoạt, **ưu tiên**, **delay/TTL từng message**, ack từng message: RabbitMQ hoặc SQS phù hợp hơn ([Kafka và RabbitMQ](#kafka-15)).
- **Quy mô nhỏ, yêu cầu đơn giản:** chi phí vận hành cluster, lập kế hoạch partition, giám sát là không đáng.
- **Cần thứ tự toàn cục:** Kafka chỉ đảm bảo thứ tự **trong một partition** ([thứ tự và retry](#kafka-ordering-retry)).
- **Message rất lớn:** mặc định khoảng 1 MB; nên lưu file ở object storage và gửi **tham chiếu** (claim check).
- **Cần truy vấn ngẫu nhiên** theo nội dung hoặc điều kiện: Kafka không phải CSDL.

**Cái giá phải chấp nhận:**
- **At-least-once** nên consumer phải **idempotent** ([delivery guarantee](#kafka-12)).
- Tính **nhất quán cuối cùng** (eventual consistency) và độ phức tạp khi debug luồng sự kiện.
- Lập kế hoạch **số partition** (khó giảm sau này) và chiến lược **key** ([message key](#kafka-11)).
- **Schema evolution** (Avro/Protobuf cùng Schema Registry) để producer và consumer đổi phiên bản độc lập.
- Vận hành cluster: Kafka 4.0 chạy **KRaft**, không còn ZooKeeper, nhưng vẫn cần giám sát [consumer lag](#kafka-14) và dung lượng.

**Trả lời 30 giây:** "Em dùng Kafka khi cần **tách rời service bằng sự kiện** và cần **giữ lại lịch sử để nhiều bên đọc độc lập hoặc đọc lại**, ví dụ phát sự kiện nghiệp vụ, CDC, thu log. Em không dùng nó cho request/response hay hàng đợi tác vụ nhỏ cần routing và ưu tiên. Đổi lại phải xử lý at-least-once bằng idempotent consumer và lên kế hoạch partition và key."

### English

*The basics are in [Topics, partitions, offsets, consumer groups](#kafka-10) and [Why Kafka is fast, ISR, exactly-once](#kafka-internals). This one answers "what do you use Kafka for".*

**What Kafka is, at its core:** a **distributed, append-only, durable and replicated log**. Producers append to the end, consumers read by **offset** and can **replay**. Unlike a traditional queue, messages **aren't deleted when read**; they're kept for a time or size limit.

**Typical use cases:**

| Use case | Example |
|---|---|
| **Decoupling and async processing between services** | An order is created → an event is published → inventory, payment, notification and reporting services each process it on their own |
| **Event-driven architecture, microservices** | Combine with the [outbox](#microservices-4) to publish events reliably |
| **Log and metric collection** | Thousands of services push logs into Kafka, then into Elasticsearch or a data store |
| **Change Data Capture (CDC)** | Debezium reads the database binlog → Kafka → updates a search index, cache, or data warehouse |
| **Audit trail, event sourcing** | Keep the full event history and **replay** it to rebuild state |
| **Real-time stream processing** | Fraud detection, live statistics (Kafka Streams, Flink) |
| **Load smoothing (buffering)** | A downstream system is slower; Kafka absorbs the peak |
| **Data integration across systems** | One event source, many independent readers that don't affect each other |

**Insurance/finance example:** a `PolicyIssued` event is written to Kafka; the premium service, the email service, the reporting service and the audit system each have **their own consumer group**, read the same event at their own pace, and one slow or dead consumer doesn't slow the others.

**When NOT to use Kafka:**
- **Synchronous request/response** (you need the answer now): use HTTP or gRPC.
- **A simple task queue** needing flexible routing, **priorities**, **per-message delay/TTL** and per-message ack: RabbitMQ or SQS fits better ([Kafka vs RabbitMQ](#kafka-15)).
- **Small scale, simple needs:** the cost of running a cluster, planning partitions and monitoring isn't worth it.
- **Global ordering:** Kafka only guarantees order **within a partition** ([ordering and retry](#kafka-ordering-retry)).
- **Very large messages:** the default limit is about 1 MB; store the file in object storage and send a **reference** (claim check).
- **Random queries** by content or condition: Kafka isn't a database.

**The price you accept:**
- **At-least-once** delivery, so consumers must be **idempotent** ([delivery guarantees](#kafka-12)).
- **Eventual consistency** and harder debugging of event flows.
- Planning the **partition count** (hard to reduce later) and the **key** strategy ([message key](#kafka-11)).
- **Schema evolution** (Avro/Protobuf with a Schema Registry) so producers and consumers can change versions independently.
- Operating a cluster: Kafka 4.0 runs on **KRaft** with no ZooKeeper, but you still monitor [consumer lag](#kafka-14) and disk usage.

**A 30-second answer:** "I use Kafka when I need to **decouple services through events** and **keep history that several parties read independently or replay**, for example publishing business events, CDC and log collection. I don't use it for request/response or small task queues that need routing and priorities. In return I have to handle at-least-once with idempotent consumers and plan partitions and keys."

@@@ cache-spring-redis | Dùng cache với Spring và Redis thế nào? @Cacheable, TTL, serialization, key và xử lý khi Redis lỗi. / How do you use caching with Spring and Redis? @Cacheable, TTL, serialization, keys and handling Redis failures. | data | cache,redis,spring,atos | qa | Cache
### Tiếng Việt

*Phần chiến lược và vấn đề của cache ở [Chiến lược cache](#cache-patterns), [Penetration, breakdown, avalanche](#cache-problems) và [Giữ cache nhất quán](#cache-consistency). Bài này là phần **cấu hình và dùng trong Spring**.*

**Thiết lập:** thêm `spring-boot-starter-cache` và `spring-boot-starter-data-redis`, bật `@EnableCaching`, đặt `spring.cache.type=redis`. Spring tạo **proxy** quanh bean, nên cũng dính **bẫy như `@Transactional`**: gọi nội bộ `this.method()` hoặc method `private` thì **cache không chạy** ([spring-3](#spring-3)).

**Các annotation:**

| Annotation | Tác dụng |
|---|---|
| `@Cacheable` | Có trong cache thì trả luôn, không có thì chạy method rồi **lưu kết quả** |
| `@CachePut` | **Luôn chạy** method và cập nhật cache |
| `@CacheEvict` | Xóa một key (hoặc `allEntries = true`) |
| `@Caching` | Gộp nhiều thao tác |

```java
@Service
class ProductService {
    @Cacheable(cacheNames = "product", key = "#id", unless = "#result == null")
    public ProductDto get(long id) { return repo.findDto(id); }

    @Transactional
    @CacheEvict(cacheNames = "product", key = "#id")
    public void update(long id, UpdateCmd cmd) { /* ghi DB */ }
}
```

`unless` loại trừ theo kết quả (không cache `null`); `condition` lọc theo tham số; `sync = true` làm các thread cùng chờ một lần nạp, nhưng **chỉ chặn trong một instance**, không phải toàn cluster.

**Cấu hình TTL và serializer (rất quan trọng):**

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        var json = new GenericJackson2JsonRedisSerializer();
        var base = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(
                    RedisSerializationContext.SerializationPair.fromSerializer(json));
        return RedisCacheManager.builder(cf)
                .cacheDefaults(base)
                .withCacheConfiguration("product", base.entryTtl(Duration.ofHours(1)))
                .transactionAware()          // chỉ put/evict SAU KHI transaction commit
                .build();
    }
}
```

- **TTL:** cấu hình mặc định **không có hết hạn**, dữ liệu nằm mãi tới khi bị xóa hoặc đầy bộ nhớ. Luôn đặt `entryTtl`, có thể khác nhau theo từng cache.
- **Serializer:** mặc định là **JDK serialization** (cần `Serializable`, nhị phân khó đọc, **dễ vỡ** khi đổi class). Dùng **JSON**. Với Spring Boot 4 (Jackson 3), kiểm tra tên class serializer tương ứng của Spring Data Redis 4.
- **Key:** có tiền tố `tênCache::key` mặc định. Đưa vào key mọi thứ làm thay đổi kết quả (tenant, ngôn ngữ, phiên bản). Khi **đổi cấu trúc dữ liệu cache**, đổi tiền tố hoặc version để không đọc nhầm dữ liệu cũ.
- **`transactionAware()`:** nếu không, cache có thể bị cập nhật **trước khi commit** và nếu transaction rollback thì cache chứa dữ liệu sai ([nhất quán](#cache-consistency)).

**Những điều cần cẩn thận:**
- **Không cache `null`** vô thời hạn; nếu muốn chống [cache penetration](#cache-problems) thì cache `null` với **TTL ngắn**.
- Cache object **đang được sửa** ở nơi khác (mutable) dễ gây lỗi; cache **DTO bất biến**.
- `@CacheEvict(allEntries = true)` trên dataset lớn có thể dùng lệnh `KEYS` **chặn Redis**; trong bản Spring Data Redis gần đây có thể chọn chiến lược `SCAN` (`BatchStrategies.scan`).
- Không bao giờ dùng `KEYS` ở production, hãy dùng `SCAN`.

**Khi Redis lỗi, ứng dụng không được chết theo:** mặc định lỗi Redis làm **request thất bại**. Hãy cấu hình `CacheErrorHandler` để **ghi log và đi tiếp xuống DB** (cache chỉ là tăng tốc), đặt **timeout** cho kết nối Lettuce, và cân nhắc circuit breaker. Chú ý rằng khi cache chết, toàn bộ tải dồn xuống DB nên DB cần chịu được hoặc có giới hạn.

**Đo hiệu quả:** Micrometer cung cấp `cache.gets` với tag `result=hit|miss`; **tỷ lệ hit** thấp nghĩa là cache không đáng. Theo dõi `used_memory`, số key bị evict và [chính sách eviction](#redis-ha) (`allkeys-lru` cho cache thuần).

**Khi nào dùng cache cục bộ thay vì Redis:** dữ liệu nhỏ, đọc cực nhiều, chấp nhận lệch giữa các instance trong thời gian ngắn: Caffeine. Có thể kết hợp hai tầng ([cục bộ và phân tán](#cache-local-vs-distributed)).

### English

*Strategies and problems are in [Cache strategies](#cache-patterns), [Penetration, breakdown, avalanche](#cache-problems) and [Keeping cache consistent](#cache-consistency). This article covers **configuration and use in Spring**.*

**Setup:** add `spring-boot-starter-cache` and `spring-boot-starter-data-redis`, enable `@EnableCaching`, set `spring.cache.type=redis`. Spring wraps beans in a **proxy**, so it has the **same traps as `@Transactional`**: an internal `this.method()` call or a `private` method **bypasses the cache** ([spring-3](#spring-3)).

**The annotations:**

| Annotation | Effect |
|---|---|
| `@Cacheable` | Return from the cache if present; otherwise run the method and **store the result** |
| `@CachePut` | **Always runs** the method and updates the cache |
| `@CacheEvict` | Remove a key (or `allEntries = true`) |
| `@Caching` | Combine several operations |

```java
@Service
class ProductService {
    @Cacheable(cacheNames = "product", key = "#id", unless = "#result == null")
    public ProductDto get(long id) { return repo.findDto(id); }

    @Transactional
    @CacheEvict(cacheNames = "product", key = "#id")
    public void update(long id, UpdateCmd cmd) { /* write to DB */ }
}
```

`unless` excludes based on the result (don't cache `null`); `condition` filters on the arguments; `sync = true` makes threads wait for a single load, but it **only blocks within one instance**, not across the cluster.

**Configuring TTL and the serializer (very important):**

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        var json = new GenericJackson2JsonRedisSerializer();
        var base = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(
                    RedisSerializationContext.SerializationPair.fromSerializer(json));
        return RedisCacheManager.builder(cf)
                .cacheDefaults(base)
                .withCacheConfiguration("product", base.entryTtl(Duration.ofHours(1)))
                .transactionAware()          // put/evict only AFTER the transaction commits
                .build();
    }
}
```

- **TTL:** the default configuration has **no expiry**: data stays until removed or memory fills. Always set `entryTtl`, possibly different per cache.
- **Serializer:** the default is **JDK serialization** (needs `Serializable`, unreadable binary, **brittle** when classes change). Use **JSON**. With Spring Boot 4 (Jackson 3), check the matching serializer class names in Spring Data Redis 4.
- **Keys:** prefixed `cacheName::key` by default. Put everything that changes the result into the key (tenant, locale, version). When you **change the cached data's structure**, change the prefix or a version so old entries aren't misread.
- **`transactionAware()`:** without it, the cache can be updated **before commit**, and if the transaction rolls back the cache holds wrong data ([consistency](#cache-consistency)).

**Things to be careful about:**
- **Don't cache `null`** indefinitely; to defend against [cache penetration](#cache-problems), cache `null` with a **short TTL**.
- Caching **mutable** objects that others modify causes bugs; cache **immutable DTOs**.
- `@CacheEvict(allEntries = true)` on a large dataset may use the `KEYS` command, which **blocks Redis**; recent Spring Data Redis versions let you choose a `SCAN` strategy (`BatchStrategies.scan`).
- Never use `KEYS` in production; use `SCAN`.

**When Redis fails, the application must not die with it:** by default a Redis error makes the **request fail**. Configure a `CacheErrorHandler` to **log and fall through to the database** (the cache is only an accelerator), set **timeouts** on the Lettuce connection, and consider a circuit breaker. Remember that when the cache is down, all the load lands on the DB, so it must withstand it or be rate limited.

**Measure effectiveness:** Micrometer exposes `cache.gets` with a `result=hit|miss` tag; a low **hit ratio** means the cache isn't worth it. Watch `used_memory`, evicted keys and the [eviction policy](#redis-ha) (`allkeys-lru` for a pure cache).

**When to use a local cache instead of Redis:** small data, extremely read-heavy, and short divergence between instances is acceptable: Caffeine. You can combine both tiers ([local vs distributed](#cache-local-vs-distributed)).
