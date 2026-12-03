@@@ co-hsbc | HSBC (Senior Java Developer) | company | hsbc,banking,java,spring-security | guide
Bộ câu hỏi tổng hợp từ một bài chia sẻ của ứng viên cho vị trí **Senior Java Developer** tại HSBC (**Pune, Ấn Độ**, ứng tuyển online), gồm **3 vòng** và kết quả nhận offer. Bài gốc kèm 6 câu hỏi đào sâu ("follow-up") mà interviewer thường hỏi tiếp, trang này gom cả hai phần.

*Nguồn là chia sẻ từ cộng đồng, không phải tài liệu chính thức của HSBC. Quy trình ở Việt Nam hoặc ở team khác có thể khác. Bài gốc không nêu đề coding cụ thể của vòng 1.*

### Vòng 1: Coding assessment

Bài chia sẻ chỉ nói là có bài đánh giá coding, không nêu đề. Với vị trí Senior Java, hãy chuẩn bị mức Easy/Medium về mảng, chuỗi và Collections, đồng thời viết sạch và nói ra các trường hợp biên:

- [ ] [Bài ôn coding cơ bản](#coding-4) · [Valid Parentheses có ký tự *](#dsa-valid-paren-star) · [Phát hiện vòng trong linked list](#dsa-linked-list-cycle)
- [ ] Nền tảng Collections và Stream để viết gọn: [Các Collection hoạt động bên trong](#jc-collections-internals) · [Stream API dùng cho đúng](#jc-stream-api)

### Vòng 2: Technical, trực tiếp (face to face)

**OOP bằng code thật (inheritance, abstraction)**

- [ ] [4 trụ cột OOP kèm ví dụ dự án](#jc-oop-pillars) · [Abstraction và encapsulation](#jc-abstraction-encapsulation)
- [ ] [Interface và abstract class](#jc-interface-vs-abstract) · [Overload và override](#jc-overload-override) · [Diamond problem](#jc-diamond)
- [ ] **Mới:** [Thứ tự khởi tạo khi kế thừa, field và static không đa hình](#jc-inheritance-init-order)

**Comparable và Comparator**

- [ ] **Mới:** [Comparable vs Comparator, vì sao TreeSet chỉ giữ một phần tử khi lương bằng nhau](#jc-comparable-comparator)

**HashMap và ConcurrentHashMap**

- [ ] [HashMap, ConcurrentHashMap, synchronizedMap](#java-core-2) · [HashMap hoạt động bên trong](#java-core-1) · [Va chạm và load factor](#jc-hashmap-collision)
- [ ] **Mới:** [ConcurrentHashMap: vì sao cấm null, vì sao 8 thread get/put vẫn mất cập nhật](#jc-chm-null-lost-update)
- [ ] Nền tảng thread safety: [Các cách đảm bảo thread safety](#jc-thread-safety) · [Java Memory Model](#jc-jmm)

**Vẽ sơ đồ Collections**

- [ ] **Mới:** [Sơ đồ Collections framework và 3 interface mới của Java 21](#jc-collections-hierarchy) · [Map và các implementation](#jc-map-impls)

**Câu hỏi về String**

- [ ] **Mới:** [Vì sao `"hs" + "bc" == "hsbc"` là true còn khi "hs" nằm trong biến thì false](#jc-string-constant-folding) · [String pool](#jc-string-pool) · [`==` và equals](#jc-equals-operator)

**Spring Security**

- [ ] **Mới:** [Kiến trúc Spring Security: filter chain, authentication, authorization](#sp-security-architecture)
- [ ] **Mới:** [Ai quyết định trả 401 hay 403?](#sp-security-401-403)
- [ ] [JWT](#sec-jwt) · [OAuth và JWT, vòng đời token](#sec-token-lifecycle) · [RBAC và ABAC](#sec-rbac-abac) · [XSS và CSRF](#sec-xss-csrf)

**Luồng dự án và kiến trúc**

- [ ] **Mới:** [Cách trình bày một dự án: luồng nghiệp vụ và kiến trúc](#behavioral-project-walkthrough)

### Vòng 3: HR

Theo bài gốc, vòng này nói về **văn hóa làm việc ở công ty cũ**, **mức lương và offer**:

- [ ] [Văn hóa, áp lực, deadline, làm việc với team toàn cầu](#hr-culture-fit) · [Các câu HR hay gặp](#hr-screening-6) · [Câu hỏi nên hỏi interviewer](#hr-questions-to-ask)

### Gợi ý ôn

- 6 câu follow-up trong bài đều có một **kiểu bẫy chung**: câu trả lời trực giác (TreeSet là Set nên khác phần tử là khác, ConcurrentHashMap an toàn nên không mất dữ liệu, `==` so sánh String như nhau) **sai ở chi tiết cơ chế**. Hãy luôn trả lời theo dạng: **kết luận → cơ chế thật → ví dụ code chạy được → cách sửa**.
- Với Senior, interviewer coi trọng việc bạn **tự chạy thử và giải thích kết quả**. Các ví dụ trong các bài ở trang này đã được chạy thật trên JDK 21.
- Tiếng Anh: chuẩn bị đọc to phần "English" của từng bài, vì vòng face to face yêu cầu nói trôi chảy.

@@@ jc-comparable-comparator | Comparable và Comparator khác nhau thế nào? compareTo sắp theo lương mà hai người bằng lương, vì sao TreeSet chỉ giữ một? / Comparable vs Comparator: if compareTo sorts by salary and two employees earn the same, why does a TreeSet keep only one? | java | comparable,comparator,treeset,treemap,hsbc | qa | Java core
### Tiếng Việt

**Trả lời ngắn (dùng khi bị hỏi trực tiếp):** `TreeSet` (và `TreeMap`) **không dùng `equals` và `hashCode`** để quyết định hai phần tử có trùng hay không. Nó chỉ dùng kết quả `compareTo` (hoặc `compare` của Comparator). Nếu `compareTo` trả về **0**, `TreeSet` coi hai phần tử là **"cùng một phần tử"** và **không thêm** phần tử thứ hai. Vì vậy hai nhân viên cùng lương, nếu `compareTo` chỉ so lương, sẽ bị mất một người. Cách sửa: thêm **tie-breaker** (so tiếp theo `id` hoặc `name`) để `compareTo` chỉ trả 0 khi thật sự là cùng một đối tượng.

**1. Comparable và Comparator**

| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Nằm ở đâu | Trong chính class (`compareTo(T o)`) | Class riêng, lambda hoặc method reference (`compare(T a, T b)`) |
| Số thứ tự sắp xếp | Một thứ tự "tự nhiên" duy nhất | Nhiều thứ tự tùy ngữ cảnh |
| Sửa được class không | Cần sửa class | Không cần sửa class (dùng cho class của thư viện) |
| Dùng khi | Có thứ tự tự nhiên rõ ràng (ngày, số, mã) | Cần nhiều cách sắp xếp, hoặc không sở hữu class |

**2. Tái hiện lỗi (đã chạy trên JDK 21)**

```java
record Employee(int id, String name, int salary) {}

// Chỉ so lương
Comparator<Employee> bySalary = Comparator.comparingInt(Employee::salary);

Set<Employee> set = new TreeSet<>(bySalary);
set.add(new Employee(1, "An",   2000));
set.add(new Employee(2, "Binh", 2000)); // bị bỏ qua: compare == 0
System.out.println(set.size());          // 1
```

Lời gọi `add` của lần thứ hai trả về `false` và không lỗi gì cả, nên rất dễ mất dữ liệu mà không biết. Điều này **không phụ thuộc** vào việc `Employee` có override `equals` hay không (ở đây `record` còn tự sinh `equals` theo tất cả các field, hai object vẫn khác nhau).

**3. Cách sửa: thêm tie-breaker**

```java
Comparator<Employee> bySalaryThenId =
        Comparator.comparingInt(Employee::salary)
                  .thenComparingInt(Employee::id);

Set<Employee> fixed = new TreeSet<>(bySalaryThenId);
fixed.add(new Employee(1, "An",   2000));
fixed.add(new Employee(2, "Binh", 2000));
System.out.println(fixed.size());        // 2
```

Nếu muốn lương giảm dần: `Comparator.comparingInt(Employee::salary).reversed().thenComparingInt(Employee::id)`. Chú ý `reversed()` áp dụng cho cả chuỗi đứng trước nó, nên hãy đặt `thenComparing` **sau** `reversed()` nếu chỉ muốn đảo phần lương.

**4. "Nhất quán với equals" (consistent with equals)**

Tài liệu Java khuyến nghị: `a.compareTo(b) == 0` nên tương đương `a.equals(b)`. Khi hai điều này lệch nhau thì các Collection có thứ tự (`TreeSet`, `TreeMap`) và các Collection dựa trên `equals` (`HashSet`, `List.contains`, `List.remove`) cho kết quả **khác nhau** trên cùng một dữ liệu. Ví dụ kinh điển là `BigDecimal`: `new BigDecimal("1.0")` và `new BigDecimal("1.00")` có `equals` là false nhưng `compareTo` là 0, nên `HashSet` giữ cả hai còn `TreeSet` chỉ giữ một.

**5. Các lỗi thường gặp khi viết compareTo/compare**

- Dùng phép trừ `a.salary - b.salary`: có thể **tràn số** khi giá trị lớn hoặc âm, dẫn đến thứ tự sai. Hãy dùng `Integer.compare(a, b)` hoặc `Comparator.comparingInt`.
- So sánh sai khi `null`: dùng `Comparator.nullsFirst(...)` hoặc `nullsLast(...)`.
- Quan hệ thứ tự không **bắc cầu** hoặc không **đối xứng**: `Collections.sort` / `List.sort` (TimSort) có thể ném `IllegalArgumentException: Comparison method violates its general contract!`.
- Sửa field dùng để sắp xếp **sau khi đã thêm** vào `TreeSet`/`TreeMap`: cây không tự sắp xếp lại, nên `contains` và `remove` có thể không tìm thấy phần tử nữa.

**6. Khi nào dùng cái nào**

Dùng `Comparable` cho thứ tự tự nhiên và duy nhất. Với nghiệp vụ (sắp theo lương, theo ngày vào làm, theo tên) hãy viết `Comparator` riêng, đặt thành hằng số `static final` hoặc method của lớp tiện ích để tái sử dụng.

### English

**Short answer (for when you are asked directly):** `TreeSet` (and `TreeMap`) **do not use `equals` or `hashCode`** to decide whether two elements are duplicates. They only use the result of `compareTo` (or the Comparator's `compare`). If it returns **0**, the tree treats the two elements as **"the same element"** and **does not add** the second one. So two employees with the same salary are collapsed into one if `compareTo` only looks at salary. The fix is a **tie-breaker** (then compare by `id` or `name`) so that `compareTo` returns 0 only for genuinely the same object.

**1. Comparable vs Comparator**

| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Where it lives | Inside the class (`compareTo(T o)`) | A separate class, lambda or method reference (`compare(T a, T b)`) |
| How many orderings | One "natural" ordering | Many orderings depending on context |
| Need to modify the class | Yes | No (works for library classes) |
| Use when | There is a clear natural order (dates, numbers, codes) | You need several orderings, or you do not own the class |

**2. Reproducing the bug (run on JDK 21)**

```java
record Employee(int id, String name, int salary) {}

// Only compares salary
Comparator<Employee> bySalary = Comparator.comparingInt(Employee::salary);

Set<Employee> set = new TreeSet<>(bySalary);
set.add(new Employee(1, "An",   2000));
set.add(new Employee(2, "Binh", 2000)); // ignored: compare == 0
System.out.println(set.size());          // 1
```

The second `add` returns `false` and throws nothing, so data can be lost silently. This happens **regardless** of whether `Employee` overrides `equals` (here the `record` even generates `equals` over all fields, so the two objects are different).

**3. The fix: add a tie-breaker**

```java
Comparator<Employee> bySalaryThenId =
        Comparator.comparingInt(Employee::salary)
                  .thenComparingInt(Employee::id);

Set<Employee> fixed = new TreeSet<>(bySalaryThenId);
fixed.add(new Employee(1, "An",   2000));
fixed.add(new Employee(2, "Binh", 2000));
System.out.println(fixed.size());        // 2
```

For descending salary: `Comparator.comparingInt(Employee::salary).reversed().thenComparingInt(Employee::id)`. Note that `reversed()` applies to the whole chain before it, so put `thenComparing` **after** `reversed()` if you only want to flip the salary part.

**4. "Consistent with equals"**

The Javadoc recommends that `a.compareTo(b) == 0` should mean `a.equals(b)`. When they disagree, sorted collections (`TreeSet`, `TreeMap`) and `equals`-based collections (`HashSet`, `List.contains`, `List.remove`) give **different answers** for the same data. The classic example is `BigDecimal`: `new BigDecimal("1.0")` and `new BigDecimal("1.00")` are not `equals` but `compareTo` returns 0, so a `HashSet` keeps both while a `TreeSet` keeps one.

**5. Common mistakes when writing compareTo/compare**

- Using subtraction `a.salary - b.salary`: it can **overflow** with large or negative values and produce a wrong order. Use `Integer.compare(a, b)` or `Comparator.comparingInt`.
- Not handling `null`: use `Comparator.nullsFirst(...)` or `nullsLast(...)`.
- An ordering that is not **transitive** or not **antisymmetric**: `Collections.sort` / `List.sort` (TimSort) may throw `IllegalArgumentException: Comparison method violates its general contract!`.
- Mutating the sort key **after** inserting into a `TreeSet`/`TreeMap`: the tree does not re-sort itself, so `contains` and `remove` may no longer find the element.

**6. Which one to use**

Use `Comparable` for the one natural ordering. For business orderings (by salary, hire date, name) write a separate `Comparator` and keep it as a `static final` constant or a utility method so it is reusable.

@@@ jc-chm-null-lost-update | ConcurrentHashMap vì sao không cho null key/value? 8 thread cùng get, +1, put trên một key vì sao đếm thiếu? / Why does ConcurrentHashMap reject null keys and values, and why do 8 threads doing get, add 1, put on one key lose counts? | java | concurrenthashmap,null,race-condition,atomic,merge,hsbc | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** (1) `ConcurrentHashMap` ném `NullPointerException` với key hoặc value null vì trong môi trường nhiều thread, kết quả `get(key) == null` **mơ hồ** (không có key hay có key nhưng value null?) và **không thể phân biệt an toàn** bằng cách gọi thêm `containsKey` (giữa hai lời gọi map có thể đã bị thread khác sửa). (2) Mỗi lời gọi `get` và `put` riêng lẻ là an toàn, nhưng chuỗi **get → +1 → put** là một **check-then-act không nguyên tử**: nhiều thread cùng đọc một giá trị cũ rồi ghi đè lên nhau nên **mất cập nhật** (lost update). Cách sửa: dùng thao tác nguyên tử của map như `merge`, `compute`, hoặc dùng `LongAdder`/`AtomicLong` làm value.

**1. Vì sao cấm null**

`HashMap` cho phép một key null và nhiều value null, vì đơn luồng ta có thể gọi `containsKey` để phân biệt "không có key" và "có key nhưng value null". Với `ConcurrentHashMap`:

```java
if (map.containsKey(k)) {   // thread A: true
    // thread B xóa k ở đây
    return map.get(k);       // thread A: null, nhưng ý nghĩa là gì?
}
```

Giữa hai lời gọi, thread khác có thể xóa hoặc thêm key, nên `null` có thể là "key vừa bị xóa" hay "value là null" mà không thể biết. Tác giả (Doug Lea) loại bỏ null để `get` trả về `null` **luôn có nghĩa là "không có mapping"**, giúp các API như `putIfAbsent`, `computeIfAbsent` có ngữ nghĩa rõ ràng. Key null còn có một lý do phụ: cần gọi `key.hashCode()` để chọn bucket, mà không có chỗ để lưu null theo cách thread-safe đơn giản như `HashMap` (chỗ bucket 0 dành cho null).

Đã chạy thử: `chm.put(null, "x")` và `chm.put("k", null)` đều ném `NullPointerException`; `HashMap` thì chấp nhận cả hai. `Hashtable` cũng cấm null vì cùng lý do.

**2. Tái hiện mất cập nhật (JDK 21)**

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.put("count", 0);

ExecutorService pool = Executors.newFixedThreadPool(8);
for (int t = 0; t < 8; t++) {
    pool.submit(() -> {
        for (int i = 0; i < 100_000; i++) {
            Integer v = map.get("count");   // 1. đọc
            map.put("count", v + 1);         // 2. +1 rồi ghi
        }
    });
}
pool.shutdown();
pool.awaitTermination(1, TimeUnit.MINUTES);
System.out.println(map.get("count"));        // kỳ vọng 800000
```

Kết quả một lần chạy thật: **132020**, rất xa 800000, và **thay đổi mỗi lần chạy**. Lý do: hai thread cùng đọc `v = 5`, cùng ghi `6`, nên một lần cộng bị mất.

**3. Các cách sửa (đã kiểm chứng ra 800000)**

```java
// Cách 1: merge, nguyên tử theo từng key
map.merge("count", 1, Integer::sum);

// Cách 2: compute
map.compute("count", (k, v) -> v == null ? 1 : v + 1);

// Cách 3: value là LongAdder, tốt nhất khi ghi rất nhiều
ConcurrentHashMap<String, LongAdder> m = new ConcurrentHashMap<>();
m.computeIfAbsent("count", k -> new LongAdder()).increment();
```

`merge` chạy nguyên tử cho key đó (khóa bucket trong lúc thực hiện hàm). Lưu ý: **hàm truyền vào `merge`/`compute` phải ngắn, không có tác dụng phụ và không được sửa chính map đó**, nếu không có thể gây deadlock hoặc `IllegalStateException: Recursive update`.

**4. Hiểu nhầm cần tránh**

- "ConcurrentHashMap thread-safe nên code của tôi thread-safe": chỉ **từng thao tác đơn lẻ** an toàn. Chuỗi nhiều thao tác phải gộp thành một thao tác nguyên tử.
- Dùng `synchronized` bên ngoài một `ConcurrentHashMap` để bọc get/put cũng sửa được lỗi nhưng làm mất lợi ích concurrency; ưu tiên `merge`/`compute`.
- `size()` chỉ là ước lượng khi có thread khác đang ghi.

Xem thêm: [Các cách đảm bảo thread safety](#jc-thread-safety) · [Synchronized và Lock](#jc-sync-vs-lock) · [HashMap, ConcurrentHashMap, synchronizedMap](#java-core-2).

### English

**Short answer:** (1) `ConcurrentHashMap` throws `NullPointerException` for a null key or value because under concurrency `get(key) == null` would be **ambiguous** (no mapping, or a mapping to null?) and it **cannot be disambiguated safely** with an extra `containsKey` call (another thread may change the map between the two calls). (2) Each single `get` and `put` is safe, but the sequence **get → +1 → put** is a **non-atomic check-then-act**: several threads read the same old value and overwrite each other, so updates are **lost**. The fix is an atomic map operation such as `merge` or `compute`, or using `LongAdder`/`AtomicLong` as the value.

**1. Why null is banned**

`HashMap` allows one null key and many null values, because in a single thread you can call `containsKey` to tell "no mapping" from "mapped to null". With `ConcurrentHashMap`:

```java
if (map.containsKey(k)) {   // thread A: true
    // thread B removes k here
    return map.get(k);       // thread A: null, but what does it mean?
}
```

Between the two calls another thread can remove or add the key, so `null` could mean "just removed" or "value is null" and you cannot tell. Its designer (Doug Lea) removed null so that `get` returning `null` **always means "no mapping"**, which gives APIs like `putIfAbsent` and `computeIfAbsent` clear semantics. The null key has a secondary reason: the table needs `key.hashCode()` to choose a bucket, and there is no simple thread-safe way to special-case null as `HashMap` does (it uses bucket 0 for null).

Verified by running: `chm.put(null, "x")` and `chm.put("k", null)` both throw `NullPointerException`; `HashMap` accepts both. `Hashtable` also bans null for the same reason.

**2. Reproducing the lost update (JDK 21)**

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
map.put("count", 0);

ExecutorService pool = Executors.newFixedThreadPool(8);
for (int t = 0; t < 8; t++) {
    pool.submit(() -> {
        for (int i = 0; i < 100_000; i++) {
            Integer v = map.get("count");   // 1. read
            map.put("count", v + 1);         // 2. add 1, write
        }
    });
}
pool.shutdown();
pool.awaitTermination(1, TimeUnit.MINUTES);
System.out.println(map.get("count"));        // expected 800000
```

One real run printed **132020**, far from 800000, and it **changes on every run**. Reason: two threads read `v = 5` and both write `6`, so one increment disappears.

**3. Fixes (verified to give 800000)**

```java
// Option 1: merge, atomic per key
map.merge("count", 1, Integer::sum);

// Option 2: compute
map.compute("count", (k, v) -> v == null ? 1 : v + 1);

// Option 3: LongAdder values, best under heavy writes
ConcurrentHashMap<String, LongAdder> m = new ConcurrentHashMap<>();
m.computeIfAbsent("count", k -> new LongAdder()).increment();
```

`merge` is atomic for that key (it locks the bin while running the function). Note: **the function passed to `merge`/`compute` must be short, side-effect free and must not modify the same map**, otherwise you risk deadlock or `IllegalStateException: Recursive update`.

**4. Misconceptions to avoid**

- "ConcurrentHashMap is thread-safe so my code is thread-safe": only **individual operations** are safe. A sequence of operations must be made into one atomic operation.
- Wrapping get/put in an external `synchronized` also fixes it but throws away the concurrency benefit; prefer `merge`/`compute`.
- `size()` is only an estimate while other threads are writing.

See also: [Ways to guarantee thread safety](#jc-thread-safety) · [Synchronized vs Lock](#jc-sync-vs-lock) · [HashMap, ConcurrentHashMap, synchronizedMap](#java-core-2).

@@@ jc-collections-hierarchy | Vẽ sơ đồ Java Collections framework. Java 21 đã thêm 3 interface nào? / Draw the Java Collections framework hierarchy. Which three interfaces did Java 21 add? | java | collections,hierarchy,java21,sequenced,hsbc | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** Java 21 (JEP 431) thêm ba interface **`SequencedCollection`**, **`SequencedSet`** và **`SequencedMap`** cho các collection có **thứ tự gặp (encounter order) xác định**, với các thao tác "phần tử đầu / cuối" và **đảo ngược** thống nhất.

**1. Sơ đồ (dạng chữ, dễ vẽ lên bảng)**

```
Iterable
  └─ Collection
       ├─ SequencedCollection            <- MỚI (Java 21)
       │    ├─ List  (ArrayList, LinkedList, Vector)
       │    ├─ Deque (ArrayDeque, LinkedList)
       │    └─ SequencedSet              <- MỚI (Java 21)
       │         ├─ LinkedHashSet
       │         └─ SortedSet -> NavigableSet (TreeSet)
       ├─ Set   (HashSet, ...)           <- Set thường KHÔNG sequenced
       └─ Queue (PriorityQueue, ...)     <- Queue thường KHÔNG sequenced

Map   (không kế thừa Collection)
  ├─ HashMap, Hashtable, ConcurrentHashMap       <- không sequenced
  └─ SequencedMap                      <- MỚI (Java 21)
       ├─ LinkedHashMap
       └─ SortedMap -> NavigableMap (TreeMap)
```

Điểm hay bị nhầm: **`Map` không phải là `Collection`**. `List` và `Deque` là `SequencedCollection`; `LinkedHashSet` và `SortedSet` là `SequencedSet`; `LinkedHashMap` và `SortedMap` là `SequencedMap`. `Set` thường và `Queue` thường thì **không**. Đã kiểm chứng bằng `instanceof` trên JDK 21.

**2. Các phương thức mới**

`SequencedCollection` thêm: `reversed()`, `addFirst`, `addLast`, `getFirst`, `getLast`, `removeFirst`, `removeLast`. `SequencedMap` thêm: `reversed()`, `firstEntry`, `lastEntry`, `pollFirstEntry`, `pollLastEntry`, `putFirst`, `putLast`, `sequencedKeySet()`, `sequencedValues()`, `sequencedEntrySet()`.

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.getFirst();        // 1   (trước Java 21: list.get(0))
list.getLast();         // 3   (trước đây: list.get(list.size() - 1))
list.reversed();        // view đảo ngược [3, 2, 1], KHÔNG copy
list.addFirst(0);       // [0, 1, 2, 3]

LinkedHashMap<String, Integer> m = new LinkedHashMap<>();
m.put("a", 1); m.put("b", 2);
m.firstEntry();         // a=1
m.lastEntry();          // b=2
m.reversed();           // view {b=2, a=1}
```

**3. Vì sao Java cần thêm chúng**

Trước đây, "lấy phần tử cuối" có cách viết khác nhau ở mỗi loại (`list.get(size-1)`, `deque.getLast()`, `sortedSet.last()`, `linkedHashSet` phải duyệt hết). `SequencedCollection` thống nhất lại. `reversed()` trả về **view** (nhìn qua cùng dữ liệu gốc), không sao chép, nên rẻ.

**4. Lưu ý khi dùng**

- `addFirst`/`addLast` trên `SortedSet` hoặc `TreeMap` ném `UnsupportedOperationException` vì thứ tự do comparator quyết định, không do vị trí chèn.
- `List.of(...)` và các collection bất biến vẫn ném `UnsupportedOperationException` khi thay đổi.
- Gọi `getFirst()` trên collection rỗng ném `NoSuchElementException`.
- `HashSet`/`HashMap` **không** có thứ tự đảm bảo, đừng dùng chúng khi cần "phần tử đầu/cuối".

Xem thêm: [Các Collection hoạt động bên trong](#jc-collections-internals) · [Phiên bản Java và tính năng mới](#jn-versions) · [Các tính năng nhỏ](#jn-small-features).

### English

**Short answer:** Java 21 (JEP 431) added **`SequencedCollection`**, **`SequencedSet`** and **`SequencedMap`**, for collections that have a **defined encounter order**, with uniform "first / last element" operations and **reversal**.

**1. The hierarchy (text form, easy to draw on a whiteboard)**

```
Iterable
  └─ Collection
       ├─ SequencedCollection            <- NEW (Java 21)
       │    ├─ List  (ArrayList, LinkedList, Vector)
       │    ├─ Deque (ArrayDeque, LinkedList)
       │    └─ SequencedSet              <- NEW (Java 21)
       │         ├─ LinkedHashSet
       │         └─ SortedSet -> NavigableSet (TreeSet)
       ├─ Set   (HashSet, ...)           <- plain Set is NOT sequenced
       └─ Queue (PriorityQueue, ...)     <- plain Queue is NOT sequenced

Map   (does not extend Collection)
  ├─ HashMap, Hashtable, ConcurrentHashMap       <- not sequenced
  └─ SequencedMap                      <- NEW (Java 21)
       ├─ LinkedHashMap
       └─ SortedMap -> NavigableMap (TreeMap)
```

A common slip: **`Map` is not a `Collection`**. `List` and `Deque` are `SequencedCollection`; `LinkedHashSet` and `SortedSet` are `SequencedSet`; `LinkedHashMap` and `SortedMap` are `SequencedMap`. Plain `Set` and `Queue` are **not**. Verified with `instanceof` on JDK 21.

**2. The new methods**

`SequencedCollection` adds: `reversed()`, `addFirst`, `addLast`, `getFirst`, `getLast`, `removeFirst`, `removeLast`. `SequencedMap` adds: `reversed()`, `firstEntry`, `lastEntry`, `pollFirstEntry`, `pollLastEntry`, `putFirst`, `putLast`, `sequencedKeySet()`, `sequencedValues()`, `sequencedEntrySet()`.

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 3));
list.getFirst();        // 1   (before Java 21: list.get(0))
list.getLast();         // 3   (before: list.get(list.size() - 1))
list.reversed();        // reversed view [3, 2, 1], NOT a copy
list.addFirst(0);       // [0, 1, 2, 3]

LinkedHashMap<String, Integer> m = new LinkedHashMap<>();
m.put("a", 1); m.put("b", 2);
m.firstEntry();         // a=1
m.lastEntry();          // b=2
m.reversed();           // view {b=2, a=1}
```

**3. Why Java needed them**

"Get the last element" used to be spelled differently for each type (`list.get(size-1)`, `deque.getLast()`, `sortedSet.last()`, and for `LinkedHashSet` you had to iterate everything). `SequencedCollection` unifies it. `reversed()` returns a **view** (looking at the same underlying data), not a copy, so it is cheap.

**4. Things to watch**

- `addFirst`/`addLast` on a `SortedSet` or `TreeMap` throw `UnsupportedOperationException` because order comes from the comparator, not the insertion position.
- `List.of(...)` and other immutable collections still throw `UnsupportedOperationException` on modification.
- `getFirst()` on an empty collection throws `NoSuchElementException`.
- `HashSet`/`HashMap` have **no** guaranteed order, so do not use them when you need "first/last".

See also: [How collections work internally](#jc-collections-internals) · [Java versions and new features](#jn-versions) · [Small features](#jn-small-features).

@@@ jc-string-constant-folding | Vì sao `"hs" + "bc" == "hsbc"` là true nhưng khi "hs" nằm trong biến thì false? / Why is `"hs" + "bc" == "hsbc"` true, but false when "hs" is in a variable? | java | string,string-pool,intern,constant-folding,hsbc | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** `==` so sánh **tham chiếu** (hai biến có trỏ cùng một object không). `"hs" + "bc"` là một **biểu thức hằng số lúc biên dịch (compile-time constant expression)**: compiler **tự nối sẵn** thành `"hsbc"` và đưa vào **String pool**, nên trùng object với literal `"hsbc"`. Khi `hs` là biến thường, phép `hs + "bc"` chỉ tính được **lúc chạy**, tạo ra một **object `String` mới trên heap**, không phải object trong pool, nên `==` cho `false`. Muốn so nội dung hãy dùng `equals`.

**1. Kết quả đã chạy trên JDK 21**

```java
String hsbc = "hsbc";
String hs = "hs";
final String fhs = "hs";

System.out.println("hs" + "bc" == hsbc);        // true   (hằng số, gộp lúc compile)
System.out.println(hs + "bc" == hsbc);           // false  (nối lúc chạy, object mới)
System.out.println(fhs + "bc" == hsbc);          // true   (final + khởi tạo bằng hằng số)
System.out.println((hs + "bc").intern() == hsbc);// true   (intern trả về object trong pool)
System.out.println((hs + "bc").equals(hsbc));    // true   (so nội dung)
```

**2. Giải thích từng dòng**

- **Dòng 1:** cả hai vế của `+` đều là literal, nên theo đặc tả ngôn ngữ (JLS §15.29) đây là constant expression. Compiler tính sẵn và bytecode chỉ chứa `"hsbc"`. Mọi literal giống nhau dùng chung **một** object trong pool, nên `==` là true.
- **Dòng 2:** `hs` là biến không phải hằng số. Phép nối chạy lúc runtime (từ Java 9 bằng `invokedynamic` + `StringConcatFactory`, trước đó bằng `StringBuilder`), tạo **object mới**, không đưa vào pool.
- **Dòng 3:** biến `final String` được gán bằng một hằng số trong cùng câu lệnh khai báo là **constant variable**, nên compiler vẫn gộp được. Nếu bỏ `final` hoặc gán giá trị lúc chạy (`final String x = getName();`) thì không còn là hằng số.
- **Dòng 4:** `intern()` tìm trong pool một String bằng nội dung đó, nếu chưa có thì thêm vào, rồi trả về **tham chiếu trong pool**, nên trùng object với literal.

**3. Vì sao thiết kế như vậy**

String bất biến (immutable), nên chia sẻ cùng một object cho các literal giống nhau là an toàn và tiết kiệm bộ nhớ. Nhưng để biết hai biểu thức runtime có cùng nội dung hay không thì phải so từng ký tự, nên Java không tự động đưa mọi kết quả runtime vào pool (sẽ chậm và tốn).

**4. Lời khuyên thực tế**

- **Luôn dùng `equals`** (hoặc `Objects.equals` nếu có thể null) để so nội dung. Dùng `"hsbc".equals(input)` để tránh NullPointerException.
- Đừng dựa vào `==` hay `intern()` trong code nghiệp vụ. `intern()` hiếm khi cần (ví dụ tiết kiệm bộ nhớ cho vô số chuỗi lặp lại, và ngày nay thường dùng cấu trúc dữ liệu riêng hoặc deduplication của G1).
- Câu hỏi này thật ra kiểm tra bạn hiểu **compile time vs runtime** và **String pool**, không phải mẹo vặt: hãy nói ra cả hai khái niệm này.

Xem thêm: [String pool](#jc-string-pool) · [`==` và equals](#jc-equals-operator).

### English

**Short answer:** `==` compares **references** (whether two variables point to the same object). `"hs" + "bc"` is a **compile-time constant expression**: the compiler **pre-concatenates** it into `"hsbc"` and places it in the **String pool**, so it is the same object as the literal `"hsbc"`. When `hs` is an ordinary variable, `hs + "bc"` can only be computed **at runtime** and produces a **new `String` object on the heap**, not the pooled one, so `==` gives `false`. To compare content use `equals`.

**1. Results (run on JDK 21)**

```java
String hsbc = "hsbc";
String hs = "hs";
final String fhs = "hs";

System.out.println("hs" + "bc" == hsbc);        // true   (constant, folded at compile time)
System.out.println(hs + "bc" == hsbc);           // false  (runtime concat, new object)
System.out.println(fhs + "bc" == hsbc);          // true   (final + constant initializer)
System.out.println((hs + "bc").intern() == hsbc);// true   (intern returns the pooled object)
System.out.println((hs + "bc").equals(hsbc));    // true   (content comparison)
```

**2. Line by line**

- **Line 1:** both operands of `+` are literals, so per the language spec (JLS §15.29) this is a constant expression. The compiler evaluates it and the bytecode only contains `"hsbc"`. All identical literals share **one** pooled object, so `==` is true.
- **Line 2:** `hs` is a non-constant variable. The concatenation runs at runtime (via `invokedynamic` + `StringConcatFactory` since Java 9, `StringBuilder` before that) and creates a **new object** that is not put in the pool.
- **Line 3:** a `final String` variable initialised with a constant in its declaration is a **constant variable**, so the compiler can still fold it. Remove `final`, or assign at runtime (`final String x = getName();`), and it is no longer a constant.
- **Line 4:** `intern()` looks up the pool for a String with that content, adds it if absent, and returns the **pooled reference**, so it is identical to the literal.

**3. Why it is designed this way**

Strings are immutable, so sharing one object among identical literals is safe and saves memory. But deciding whether two runtime results have the same content requires comparing characters, so Java does not automatically pool every runtime result (it would be slow and wasteful).

**4. Practical advice**

- **Always use `equals`** (or `Objects.equals` when null is possible) for content. Write `"hsbc".equals(input)` to avoid a NullPointerException.
- Do not rely on `==` or `intern()` in business code. `intern()` is rarely needed (for instance to save memory on huge numbers of repeated strings, and these days usually replaced by your own structures or G1's string deduplication).
- This question really tests whether you understand **compile time vs runtime** and the **String pool**, not a trick: say both concepts out loud.

See also: [String pool](#jc-string-pool) · [`==` vs equals](#jc-equals-operator).

@@@ jc-inheritance-init-order | Khi kế thừa, thứ tự khởi tạo là gì? Field và static method có đa hình không? / With inheritance, what is the initialisation order, and are fields and static methods polymorphic? | java | inheritance,initialization,polymorphism,oop,hsbc | qa | Java core
### Tiếng Việt

**Trả lời ngắn:** Thứ tự: (1) static block/field của **cha**, (2) static của **con** (chỉ chạy **một lần** khi class được nạp), rồi mỗi lần `new`: (3) field initializer và instance block của **cha**, (4) **constructor cha**, (5) field initializer và instance block của **con**, (6) **constructor con**. Chỉ **instance method** là đa hình (chọn theo kiểu thật lúc chạy); **field** và **static method** chọn theo **kiểu khai báo** của biến lúc biên dịch, tức là bị "che" (hiding) chứ không bị ghi đè.

**1. Ví dụ đã chạy trên JDK 21**

```java
class Parent {
    static { System.out.println("1. Parent static"); }
    { System.out.println("3. Parent instance block"); }
    Parent() { System.out.println("4. Parent constructor"); init(); }
    void init() { System.out.println("Parent.init"); }
}
class Child extends Parent {
    static { System.out.println("2. Child static"); }
    private String name = "Child";
    { System.out.println("5. Child instance block"); }
    Child() { super(); System.out.println("6. Child constructor, name=" + name); }
    @Override void init() { System.out.println("Child.init, name=" + name); }
}
new Child();
```

Kết quả in ra, theo đúng thứ tự:

```
1. Parent static
2. Child static
3. Parent instance block
4. Parent constructor
Child.init, name=null
5. Child instance block
6. Child constructor, name=Child
```

**2. Điểm mấu chốt**

- Dòng `Child.init, name=null`: constructor của cha gọi `init()`, và vì `init` là instance method nên **đa hình** chọn `Child.init`. Nhưng lúc đó field `name` của con **chưa được khởi tạo** (nó chỉ được gán `"Child"` ở bước 5), nên thấy `null`. Đây là lý do **không nên gọi method có thể bị override từ constructor**.
- Static block chỉ chạy **một lần**, khi class được nạp và khởi tạo lần đầu (thường là lần `new` đầu tiên hoặc truy cập static đầu tiên), không phải mỗi lần tạo object.
- `super()` luôn được chạy **trước** mọi thứ khác của constructor con (kể cả khi bạn không viết ra, compiler tự chèn `super()`); instance initializer và field initializer của con chạy ngay sau `super()`.

**3. Field và static method không đa hình**

```java
class A { String name = "A"; static String who() { return "A"; } }
class B extends A { String name = "B"; static String who() { return "B"; } }

A a = new B();
System.out.println(a.name);            // A   (field theo kiểu khai báo A)
System.out.println(a.who());           // A   (static theo kiểu khai báo A)
System.out.println(((B) a).name);      // B
```

Đã chạy ra `A A B`. Lý do: truy cập field và gọi static method được **liên kết lúc biên dịch** theo kiểu của biến (`A`), không theo object thật (`B`). Chỉ instance method (không `private`, không `final`, không `static`) được liên kết **lúc chạy** qua bảng phương thức ảo (vtable). Thực hành tốt: không đặt field trùng tên với cha, gọi static qua tên class (`A.who()`), và đánh dấu field `private`.

**4. Các câu hỏi follow-up hay gặp**

- Constructor có kế thừa không? **Không**, nhưng constructor con phải gọi một constructor của cha.
- `private` method có override được không? **Không**, nó không được kế thừa; method cùng tên ở con là method khác.
- Override mà thu hẹp quyền truy cập hoặc ném checked exception rộng hơn: **lỗi biên dịch**.
- Dùng `@Override` luôn, để compiler bắt lỗi gõ sai chữ ký.

Xem thêm: [4 trụ cột OOP](#jc-oop-pillars) · [Overload và override](#jc-overload-override) · [Interface và abstract class](#jc-interface-vs-abstract).

### English

**Short answer:** The order is: (1) the **parent's** static blocks/fields, (2) the **child's** statics (both run **once**, when the class is loaded), then for every `new`: (3) the **parent's** field initialisers and instance blocks, (4) the **parent constructor**, (5) the **child's** field initialisers and instance blocks, (6) the **child constructor**. Only **instance methods** are polymorphic (chosen by the real runtime type); **fields** and **static methods** are chosen by the variable's **declared type** at compile time, so they are *hidden*, not overridden.

**1. Example (run on JDK 21)**

```java
class Parent {
    static { System.out.println("1. Parent static"); }
    { System.out.println("3. Parent instance block"); }
    Parent() { System.out.println("4. Parent constructor"); init(); }
    void init() { System.out.println("Parent.init"); }
}
class Child extends Parent {
    static { System.out.println("2. Child static"); }
    private String name = "Child";
    { System.out.println("5. Child instance block"); }
    Child() { super(); System.out.println("6. Child constructor, name=" + name); }
    @Override void init() { System.out.println("Child.init, name=" + name); }
}
new Child();
```

The actual output, in this exact order:

```
1. Parent static
2. Child static
3. Parent instance block
4. Parent constructor
Child.init, name=null
5. Child instance block
6. Child constructor, name=Child
```

**2. The key points**

- The line `Child.init, name=null`: the parent constructor calls `init()`, and because `init` is an instance method, **polymorphism** picks `Child.init`. But the child's `name` field is **not initialised yet** (it is only assigned `"Child"` at step 5), so it reads `null`. This is why you should **never call an overridable method from a constructor**.
- Static blocks run **once**, when the class is first loaded and initialised (usually on the first `new` or first static access), not on every object creation.
- `super()` always runs **before** anything else in the child constructor (the compiler inserts it if you omit it); the child's instance initialisers and field initialisers run right after `super()`.

**3. Fields and static methods are not polymorphic**

```java
class A { String name = "A"; static String who() { return "A"; } }
class B extends A { String name = "B"; static String who() { return "B"; } }

A a = new B();
System.out.println(a.name);            // A   (field by declared type A)
System.out.println(a.who());           // A   (static by declared type A)
System.out.println(((B) a).name);      // B
```

The real output was `A A B`. Reason: field access and static method calls are **bound at compile time** by the variable's type (`A`), not the actual object (`B`). Only instance methods (not `private`, `final` or `static`) are bound **at runtime** through the virtual method table (vtable). Good practice: do not reuse a parent's field name, call statics through the class name (`A.who()`), and make fields `private`.

**4. Common follow-ups**

- Are constructors inherited? **No**, but a child constructor must call a parent constructor.
- Can a `private` method be overridden? **No**, it is not inherited; a same-named method in the child is a different method.
- Overriding with weaker access or a broader checked exception is a **compile error**.
- Always use `@Override` so the compiler catches signature typos.

See also: [4 OOP pillars](#jc-oop-pillars) · [Overload vs override](#jc-overload-override) · [Interface vs abstract class](#jc-interface-vs-abstract).

@@@ sp-security-architecture | Spring Security hoạt động thế nào? Filter chain, authentication, authorization và cấu hình cơ bản. / How does Spring Security work? Filter chain, authentication, authorization and basic configuration. | spring | spring-security,authentication,authorization,filter-chain,jwt,hsbc | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** Spring Security là **một chuỗi Servlet Filter** đứng trước controller. Mỗi request đi qua `FilterChainProxy` → một `SecurityFilterChain` gồm nhiều filter theo thứ tự. Các filter làm hai việc: **authentication** (bạn là ai) và **authorization** (bạn được làm gì). Kết quả xác thực được lưu trong `SecurityContext` (qua `SecurityContextHolder`, mặc định gắn với thread), để phần còn lại của code đọc được.

**1. Đường đi của một request**

```
Client → Servlet container → DelegatingFilterProxy → FilterChainProxy
        → SecurityFilterChain: [... filter xác thực ... → ExceptionTranslationFilter
                                   → AuthorizationFilter] → DispatcherServlet → Controller
```

- `DelegatingFilterProxy` / `FilterChainProxy`: cầu nối giữa Servlet filter và các bean của Spring, chọn `SecurityFilterChain` khớp với request (theo path).
- Filter xác thực (tùy cách cấu hình): `UsernamePasswordAuthenticationFilter` (form login), `BasicAuthenticationFilter`, `BearerTokenAuthenticationFilter` (JWT/OAuth2 resource server), hoặc **filter JWT tự viết** đặt trước filter đăng nhập.
- `ExceptionTranslationFilter`: bắt `AuthenticationException` và `AccessDeniedException` để chuyển thành 401/403 (xem [Ai quyết định 401 hay 403](#sp-security-401-403)).
- `AuthorizationFilter`: kiểm tra quyền theo luật `authorizeHttpRequests`.

**2. Các thành phần xác thực chính**

- `Authentication`: đối tượng đại diện cho người dùng (principal, credentials, authorities, authenticated?).
- `AuthenticationManager` (thường là `ProviderManager`): nhận `Authentication` chưa xác thực, **duyệt qua các `AuthenticationProvider`**, trả về `Authentication` đã xác thực hoặc ném `AuthenticationException`.
- `DaoAuthenticationProvider`: tra người dùng qua `UserDetailsService.loadUserByUsername`, so mật khẩu bằng `PasswordEncoder` (ví dụ `BCryptPasswordEncoder`).
- `SecurityContextHolder` → `SecurityContext` → `Authentication`: nơi lưu người dùng hiện tại. Với API stateless dùng JWT, filter **đặt lại `SecurityContext` ở mỗi request** từ token.

**3. Authorization**

- Mức URL: `authorizeHttpRequests(...)` với `hasRole`, `hasAuthority`, `permitAll`, `authenticated`.
- Mức method: `@EnableMethodSecurity` rồi dùng `@PreAuthorize("hasRole('ADMIN')")`, `@PostAuthorize`.
- **Role** và **authority**: `hasRole("ADMIN")` thực chất kiểm tra authority `ROLE_ADMIN`.

**4. Cấu hình mẫu (Spring Security 6, Spring Boot 3)**

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())                       // API stateless dùng token, không dùng cookie session
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/actuator/health", "/auth/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults())); // xác thực JWT Bearer
        return http.build();
    }

    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

Từ Spring Security 5.7 không còn kế thừa `WebSecurityConfigurerAdapter`; hãy khai báo bean `SecurityFilterChain` như trên. **Thứ tự rule rất quan trọng**: rule khớp đầu tiên được dùng, nên rule cụ thể đặt trước, `anyRequest()` đặt cuối.

**5. Những điều nên nhấn mạnh khi phỏng vấn (banking)**

- Mật khẩu chỉ lưu bằng hash có salt thích nghi (BCrypt/Argon2), không bao giờ mã hóa hai chiều.
- **Chỉ tắt CSRF** khi API thật sự stateless và không dựa vào cookie; nếu dùng cookie session thì phải giữ CSRF. Xem [XSS và CSRF](#sec-xss-csrf).
- Kiểm tra quyền **ở tầng dịch vụ** (method security) chứ không chỉ ở URL, và kiểm tra **quyền sở hữu dữ liệu** (người dùng A không đọc được dữ liệu của B), không chỉ role.
- Dùng HTTPS, header bảo mật, giới hạn thử đăng nhập, ghi log kiểm toán các sự kiện xác thực và từ chối quyền.
- Token: thời hạn ngắn và refresh token; xem [JWT](#sec-jwt) và [Vòng đời token](#sec-token-lifecycle). Phân quyền: [RBAC và ABAC](#sec-rbac-abac).

### English

**Short answer:** Spring Security is **a chain of Servlet Filters** in front of your controllers. Each request goes through `FilterChainProxy` → one `SecurityFilterChain` made of ordered filters. The filters do two things: **authentication** (who are you) and **authorization** (what may you do). The authentication result is stored in the `SecurityContext` (via `SecurityContextHolder`, thread-bound by default) so the rest of your code can read it.

**1. The path of a request**

```
Client → Servlet container → DelegatingFilterProxy → FilterChainProxy
        → SecurityFilterChain: [... authentication filter ... → ExceptionTranslationFilter
                                   → AuthorizationFilter] → DispatcherServlet → Controller
```

- `DelegatingFilterProxy` / `FilterChainProxy`: the bridge between the Servlet filter world and Spring beans; it picks the `SecurityFilterChain` that matches the request (by path).
- Authentication filters (depending on configuration): `UsernamePasswordAuthenticationFilter` (form login), `BasicAuthenticationFilter`, `BearerTokenAuthenticationFilter` (JWT/OAuth2 resource server), or **your own JWT filter** placed before the login filter.
- `ExceptionTranslationFilter`: catches `AuthenticationException` and `AccessDeniedException` and turns them into 401/403 (see [Who decides 401 vs 403](#sp-security-401-403)).
- `AuthorizationFilter`: checks permissions against your `authorizeHttpRequests` rules.

**2. The main authentication parts**

- `Authentication`: the object representing the user (principal, credentials, authorities, authenticated?).
- `AuthenticationManager` (usually `ProviderManager`): takes an unauthenticated `Authentication`, **iterates over its `AuthenticationProvider`s**, and returns an authenticated one or throws `AuthenticationException`.
- `DaoAuthenticationProvider`: loads the user through `UserDetailsService.loadUserByUsername` and compares the password using a `PasswordEncoder` (for example `BCryptPasswordEncoder`).
- `SecurityContextHolder` → `SecurityContext` → `Authentication`: where the current user lives. For stateless JWT APIs a filter **rebuilds the `SecurityContext` on every request** from the token.

**3. Authorization**

- URL level: `authorizeHttpRequests(...)` with `hasRole`, `hasAuthority`, `permitAll`, `authenticated`.
- Method level: `@EnableMethodSecurity`, then `@PreAuthorize("hasRole('ADMIN')")`, `@PostAuthorize`.
- **Role** vs **authority**: `hasRole("ADMIN")` actually checks the authority `ROLE_ADMIN`.

**4. Sample configuration (Spring Security 6, Spring Boot 3)**

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())                       // stateless token API, no cookie session
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(a -> a
                .requestMatchers("/actuator/health", "/auth/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults())); // validate JWT Bearer tokens
        return http.build();
    }

    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

Since Spring Security 5.7 `WebSecurityConfigurerAdapter` is no longer extended; declare a `SecurityFilterChain` bean as above. **Rule order matters**: the first matching rule wins, so put specific rules first and `anyRequest()` last.

**5. Points to stress in a banking interview**

- Passwords are stored only as adaptive salted hashes (BCrypt/Argon2), never with reversible encryption.
- **Disable CSRF only** when the API is truly stateless and does not rely on cookies; if you use cookie sessions, keep CSRF on. See [XSS and CSRF](#sec-xss-csrf).
- Enforce permissions **in the service layer** (method security), not only at URLs, and check **data ownership** (user A cannot read B's data), not just the role.
- Use HTTPS, security headers, login attempt limits, and audit-log authentication and access-denied events.
- Tokens: short lifetimes plus refresh tokens; see [JWT](#sec-jwt) and [Token lifecycle](#sec-token-lifecycle). Authorization models: [RBAC and ABAC](#sec-rbac-abac).

@@@ sp-security-401-403 | Ai quyết định Spring Security trả 401 hay 403? / Who decides whether Spring Security sends a 401 or a 403? | spring | spring-security,401,403,exceptiontranslationfilter,authenticationentrypoint,hsbc | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** **`ExceptionTranslationFilter`** quyết định. Ý nghĩa HTTP: **401** là "chưa xác thực / xác thực không hợp lệ" (bạn là ai?), **403** là "đã biết bạn là ai nhưng không đủ quyền" (bạn không được làm việc này). Filter này bắt hai loại exception ném ra phía sau nó (thường từ `AuthorizationFilter` hoặc method security):

- `AuthenticationException` → gọi **`AuthenticationEntryPoint.commence(...)`** → thường trả **401**.
- `AccessDeniedException`:
  - nếu người dùng **ẩn danh** (anonymous) hoặc đang dùng **remember-me** → coi như **chưa xác thực**, gọi `AuthenticationEntryPoint` → **401** (hoặc redirect tới trang login);
  - nếu người dùng **đã xác thực** → gọi **`AccessDeniedHandler.handle(...)`** → **403**.

**1. Ví dụ hành vi**

| Tình huống | Exception | Ai xử lý | Kết quả |
|---|---|---|---|
| Không gửi token vào `/api/orders` | `AccessDeniedException` (anonymous) | `AuthenticationEntryPoint` | 401 |
| Token hết hạn hoặc chữ ký sai | `AuthenticationException` | `AuthenticationEntryPoint` | 401 |
| Token hợp lệ, role USER gọi `/admin` | `AccessDeniedException` (đã xác thực) | `AccessDeniedHandler` | 403 |
| Form login mặc định, chưa đăng nhập | entry point của form login | redirect | 302 tới `/login` |

**2. Vì sao đôi khi lại ra 403 dù chưa đăng nhập**

Nếu cấu hình **không có cơ chế xác thực nào** (không form login, không basic, không resource server) thì Spring Security dùng entry point mặc định là **`Http403ForbiddenEntryPoint`**, luôn trả **403** thay vì 401. Đó là lý do nhiều ứng dụng JWT tự viết "luôn ra 403". Cách sửa: khai báo entry point rõ ràng. Một nguyên nhân khác hay gặp: **CSRF bật** nên `POST` bị 403 dù đã đăng nhập.

**3. Tùy biến trả JSON thay vì mặc định**

```java
http.exceptionHandling(e -> e
    .authenticationEntryPoint((req, res, ex) -> {          // 401: chưa xác thực
        res.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        res.setContentType("application/json");
        res.getWriter().write("{\"error\":\"unauthorized\"}");
    })
    .accessDeniedHandler((req, res, ex) -> {                // 403: không đủ quyền
        res.setStatus(HttpServletResponse.SC_FORBIDDEN);
        res.setContentType("application/json");
        res.getWriter().write("{\"error\":\"forbidden\"}");
    }));
```

Với Bearer token (OAuth2 resource server) entry point mặc định là `BearerTokenAuthenticationEntryPoint`, trả **401** kèm header `WWW-Authenticate: Bearer ...`; còn từ chối quyền do `BearerTokenAccessDeniedHandler` trả **403**.

**4. Lưu ý quan trọng**

- `ExceptionTranslationFilter` chỉ bắt exception ném **sau** nó trong chuỗi. Lỗi xác thực ném **từ chính filter JWT tự viết** (đứng trước) không đi qua nó, nên bạn phải tự xử lý hoặc để filter đó chỉ **không set Authentication** rồi để các filter sau quyết định.
- Exception ném từ `@PreAuthorize` trong controller/service đi qua `DispatcherServlet`; nếu bạn có `@ControllerAdvice` bắt `Exception` chung, nó có thể **nuốt `AccessDeniedException`** và trả 500 thay vì 403. Hãy xử lý riêng `AccessDeniedException`, hoặc ném lại để Spring Security xử lý.
- Về bảo mật: đôi khi dùng **404** thay cho 403 để không lộ sự tồn tại của tài nguyên. Hãy chọn chủ động.

Xem thêm: [Kiến trúc Spring Security](#sp-security-architecture) · [JWT](#sec-jwt).

### English

**Short answer:** **`ExceptionTranslationFilter`** decides. HTTP meaning: **401** is "not authenticated / invalid credentials" (who are you?), **403** is "I know who you are but you lack permission" (you may not do this). The filter catches two kinds of exceptions thrown downstream of it (usually from `AuthorizationFilter` or method security):

- `AuthenticationException` → calls **`AuthenticationEntryPoint.commence(...)`** → typically **401**.
- `AccessDeniedException`:
  - if the user is **anonymous** or authenticated via **remember-me** → treated as **not authenticated**, calls the `AuthenticationEntryPoint` → **401** (or a redirect to the login page);
  - if the user is **fully authenticated** → calls **`AccessDeniedHandler.handle(...)`** → **403**.

**1. Behaviour examples**

| Situation | Exception | Handled by | Result |
|---|---|---|---|
| No token sent to `/api/orders` | `AccessDeniedException` (anonymous) | `AuthenticationEntryPoint` | 401 |
| Expired token or bad signature | `AuthenticationException` | `AuthenticationEntryPoint` | 401 |
| Valid token, USER role calls `/admin` | `AccessDeniedException` (authenticated) | `AccessDeniedHandler` | 403 |
| Default form login, not logged in | form login entry point | redirect | 302 to `/login` |

**2. Why you sometimes get 403 when not logged in**

If the configuration has **no authentication mechanism** at all (no form login, no basic, no resource server), Spring Security falls back to **`Http403ForbiddenEntryPoint`**, which always returns **403** instead of 401. That is why many hand-written JWT setups "always return 403". The fix is to declare an entry point explicitly. Another frequent cause: **CSRF is on**, so a `POST` gets 403 even when logged in.

**3. Customising to return JSON**

```java
http.exceptionHandling(e -> e
    .authenticationEntryPoint((req, res, ex) -> {          // 401: not authenticated
        res.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        res.setContentType("application/json");
        res.getWriter().write("{\"error\":\"unauthorized\"}");
    })
    .accessDeniedHandler((req, res, ex) -> {                // 403: not authorised
        res.setStatus(HttpServletResponse.SC_FORBIDDEN);
        res.setContentType("application/json");
        res.getWriter().write("{\"error\":\"forbidden\"}");
    }));
```

With Bearer tokens (OAuth2 resource server) the default entry point is `BearerTokenAuthenticationEntryPoint`, which returns **401** plus a `WWW-Authenticate: Bearer ...` header; permission denials go through `BearerTokenAccessDeniedHandler` and return **403**.

**4. Important caveats**

- `ExceptionTranslationFilter` only catches exceptions thrown **after** it in the chain. An authentication error thrown **from your own JWT filter** (which sits before it) does not pass through it, so you must handle it yourself, or let that filter simply **leave the Authentication unset** and let later filters decide.
- An exception from `@PreAuthorize` in a controller/service travels through the `DispatcherServlet`; if you have a `@ControllerAdvice` catching generic `Exception`, it can **swallow `AccessDeniedException`** and return 500 instead of 403. Handle `AccessDeniedException` separately, or rethrow it so Spring Security handles it.
- Security note: sometimes **404** is preferred over 403 to avoid revealing that a resource exists. Make it a deliberate choice.

See also: [Spring Security architecture](#sp-security-architecture) · [JWT](#sec-jwt).

@@@ behavioral-project-walkthrough | Hãy mô tả một dự án bạn làm: luồng nghiệp vụ và kiến trúc. / Walk me through a project you worked on: the business flow and the architecture. | behavioral | behavioral,project,architecture,communication,hsbc | qa | Behavioral
### Tiếng Việt

**Trả lời ngắn:** Trình bày theo cấu trúc cố định khoảng **3–4 phút**, đi từ **bối cảnh nghiệp vụ → luồng chính → kiến trúc → phần bạn trực tiếp làm → kết quả đo được → bài học**. Interviewer face to face thường chặn giữa chừng để hỏi sâu, nên mỗi bước phải có **một chi tiết cụ thể** (con số, tên công nghệ, lý do chọn).

**1. Khung 6 bước**

1. **Bối cảnh (1 câu):** hệ thống làm gì, cho ai, quy mô nào (số người dùng, số request, số bản ghi).
2. **Luồng nghiệp vụ chính:** kể **một luồng end-to-end** như câu chuyện, ví dụ "khách hàng nộp hồ sơ → hệ thống kiểm tra điều kiện → tạo hợp đồng → gửi thông báo". Vẽ nhanh các hộp và mũi tên trên giấy hoặc bảng.
3. **Kiến trúc:** các thành phần (API, service, DB, cache, queue, dịch vụ ngoài), giao tiếp đồng bộ hay bất đồng bộ, vì sao chọn như vậy, chỗ nào có transaction hoặc ràng buộc nhất quán.
4. **Vai trò của bạn:** phần bạn thiết kế/viết, quyết định bạn đưa ra (và phương án đã loại), bạn làm việc với ai.
5. **Kết quả:** đo được (độ trễ giảm từ X xuống Y, lỗi giảm Z%, thời gian triển khai) hoặc tác động nghiệp vụ.
6. **Bài học hoặc điều sẽ làm khác:** thể hiện sự trưởng thành của Senior.

**2. Mẫu rút gọn có thể điều chỉnh cho kinh nghiệm của bạn**

- **DXC (bảo hiểm nhân thọ):** nền tảng Java/Spring Boot cho các khách hàng bảo hiểm; nhấn mạnh **dữ liệu nhạy cảm, tính đúng đắn của nghiệp vụ (hợp đồng, phí, quyền lợi), transaction, kiểm toán và tích hợp hệ thống bên ngoài**.
- **Opswat (quản lý endpoint, an ninh mạng):** Go và Java; nhấn mạnh **forward auth** (auth service kiểm token và gắn header `X-` để các service sau không phải xác thực lại), khả năng mở rộng và vận hành.

Hãy điền các con số **thật** của bạn; không nêu con số bạn không nhớ chắc, hãy nói "khoảng" và nêu nguồn đo.

**3. Các câu follow-up cần sẵn sàng**

- "Nếu lượng request tăng gấp 10 lần, chỗ nào chết trước?" → xem [Điểm nghẽn khi tải tăng](#sd-bottleneck).
- "Làm sao đảm bảo nhất quán giữa DB và message?" → xem [Quản lý transaction](#sp-tx-boundaries).
- "Xử lý lỗi, retry, idempotency ra sao?" Chuẩn bị một ví dụ thật.
- "Bạn bảo mật dữ liệu thế nào?" (ngân hàng rất quan tâm) → xem [Kiến trúc Spring Security](#sp-security-architecture).
- "Điều gì làm bạn thất bại hoặc bực nhất trong dự án?" → xem [Bug khó nhất](#behavioral-hard-bug).

**4. Lỗi thường gặp**

- Nói quá chung ("hệ thống microservice dùng Spring Boot") mà không có luồng cụ thể.
- Đếm công nghệ thay vì giải thích **vì sao**.
- Dùng "chúng tôi" suốt, không nói rõ **bạn** làm gì.
- Không chuẩn bị bản tiếng Anh: hãy luyện nói to ít nhất hai lần.

### English

**Short answer:** Use a fixed structure of about **3–4 minutes**: **business context → main flow → architecture → what you personally did → measurable result → lesson**. A face-to-face interviewer often interrupts to dig in, so each step needs **one concrete detail** (a number, a technology, the reason for the choice).

**1. The 6-step frame**

1. **Context (one sentence):** what the system does, for whom, at what scale (users, requests, records).
2. **Main business flow:** tell **one end-to-end flow** as a story, for example "a customer submits an application → the system checks eligibility → creates the contract → sends a notification". Sketch boxes and arrows on paper or a whiteboard.
3. **Architecture:** the components (API, services, DB, cache, queue, external systems), synchronous vs asynchronous communication, why that choice, and where transactions or consistency constraints sit.
4. **Your role:** what you designed or wrote, the decisions you made (and options you rejected), who you worked with.
5. **Outcome:** measurable (latency down from X to Y, errors down Z%, delivery time) or business impact.
6. **Lesson, or what you would do differently:** shows Senior-level maturity.

**2. Short templates to adapt to your own experience**

- **DXC (life insurance):** a Java/Spring Boot platform for insurance clients; stress **sensitive data, business correctness (contracts, premiums, benefits), transactions, auditing and integration with external systems**.
- **Opswat (endpoint management, cybersecurity):** Go and Java; stress **forward auth** (the auth service validates the token and sets `X-` headers so downstream services do not re-authenticate), scalability and operations.

Fill in your **real** numbers; if you are not sure of a figure, say "about" and mention how it was measured.

**3. Follow-ups to be ready for**

- "If traffic grew 10x, what breaks first?" → see [Bottlenecks under load](#sd-bottleneck).
- "How do you keep the DB and messages consistent?" → see [Transaction management](#sp-tx-boundaries).
- "How do you handle errors, retries and idempotency?" Prepare a real example.
- "How did you secure the data?" (banks care a lot) → see [Spring Security architecture](#sp-security-architecture).
- "What went wrong or frustrated you most in the project?" → see [Hardest bug](#behavioral-hard-bug).

**4. Common mistakes**

- Being too generic ("a microservice system on Spring Boot") with no concrete flow.
- Listing technologies instead of explaining **why**.
- Saying "we" throughout without making clear what **you** did.
- Not preparing the English version: practise saying it aloud at least twice.
