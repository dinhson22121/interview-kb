@@@ dsa-moving-sum | Tổng trượt (moving sum) của phần tử hiện tại và k-1 phần tử trước đó, không dùng stream. / Moving sum of the current element and the previous k-1 elements, without streams. | coding | dsa,sliding-window,array,live-coding,r3guide | qa | DSA
### Tiếng Việt

**Đề:** Với mảng `a` và số nguyên `k`, trả về mảng `r` mà `r[i]` là **tổng của `a[i]` và `k-1` phần tử đứng ngay trước nó**. Không dùng Java 8 stream.

**Làm rõ trước khi code (điểm cộng khi phỏng vấn):** với `i < k-1` (chưa đủ `k` phần tử) thì trả **tổng các phần tử đang có** hay bỏ qua? Mình chọn cách đầu (mảng kết quả cùng độ dài `n`), và nêu rõ sẽ đổi dễ dàng sang cách "chỉ cửa sổ đầy đủ" (`n-k+1` giá trị). Hỏi thêm: `k <= 0` hoặc `k > n` thì sao? Tổng có thể tràn `int` không?

**1. Cách chậm: O(n·k)**

Với mỗi `i`, cộng lại `k` phần tử. Đúng nhưng lặp lại việc: hai cửa sổ liền kề chung `k-1` phần tử.

**2. Cách tối ưu: cửa sổ trượt, O(n) thời gian, O(1) bộ nhớ phụ**

Giữ **tổng hiện tại** `s`. Mỗi bước **cộng phần tử mới vào** và **trừ phần tử vừa trượt ra ngoài** (`a[i-k]`).

```java
static long[] movingSum(int[] a, int k) {
    if (a == null) throw new IllegalArgumentException("a is null");
    if (k <= 0) throw new IllegalArgumentException("k must be > 0");
    long[] r = new long[a.length];
    long s = 0;                          // long để tránh tràn int
    for (int i = 0; i < a.length; i++) {
        s += a[i];                       // phần tử mới đi vào cửa sổ
        if (i >= k) s -= a[i - k];       // phần tử cũ ra khỏi cửa sổ
        r[i] = s;
    }
    return r;
}
```

**Đã chạy (JDK 21):** `movingSum({1,2,3,4,5,6}, 3)` cho `[1, 3, 6, 9, 12, 15]`; ví dụ `i=3`: `2+3+4 = 9`. Mảng 1 phần tử `{5}` với `k=3` cho `[5]`; mảng rỗng cho `[]`.

**3. Biến thể "chỉ cửa sổ đầy đủ"**

Kết quả có `n-k+1` phần tử: tính tổng `k` phần tử đầu, rồi trượt.

```java
long s = 0;
for (int i = 0; i < k; i++) s += a[i];
r[0] = s;
for (int i = k; i < n; i++) { s += a[i] - a[i - k]; r[i - k + 1] = s; }
```

**4. Trường hợp biên cần nói ra**

- `k = 1`: kết quả bằng chính mảng; `k >= n`: toàn bộ là tổng tích lũy (prefix sum).
- Tràn số: dùng `long` cho tổng (hoặc `Math.addExact` nếu cần phát hiện tràn).
- `k <= 0`, `null`: ném `IllegalArgumentException`, đừng trả sai âm thầm.
- Số thực (`double`): trừ dần gây **sai số tích lũy**; nếu cần chính xác, tính lại định kỳ hoặc dùng `BigDecimal`.

**5. Follow-up hay gặp**

- **Dữ liệu dạng luồng, không biết trước `n`:** giữ **hàng đợi vòng (circular buffer)** kích thước `k` và tổng hiện tại; mỗi phần tử mới thì loại phần tử cũ nhất khỏi buffer.
- **Trung bình trượt:** `r[i] / min(i+1, k)`.
- **Dùng prefix sum:** `P[i+1] = P[i] + a[i]`, rồi `sum = P[i+1] - P[max(0, i-k+1)]`; tốn O(n) bộ nhớ nhưng trả lời được **nhiều truy vấn đoạn** bất kỳ.
- **Cùng ý tưởng cửa sổ trượt:** xem [Longest substring](#coding-1) cho cùng kỹ thuật cửa sổ trượt; gặp lại ở "chuỗi con dài nhất", "tổng lớn nhất k phần tử liên tiếp".

**6. Cách nói khi live coding**

"Nhận xét: hai cửa sổ liền kề chung k-1 phần tử, nên không cần cộng lại. Mình giữ tổng hiện tại, cộng phần tử vào và trừ phần tử ra. O(n) thời gian, O(1) bộ nhớ phụ ngoài mảng kết quả." Viết xong, **chạy tay** một ví dụ nhỏ trước khi hỏi interviewer.

### English

**Problem:** Given an array `a` and an integer `k`, return an array `r` where `r[i]` is the **sum of `a[i]` and the `k-1` elements immediately before it**. No Java 8 streams.

**Clarify before coding (a plus in interviews):** for `i < k-1` (fewer than `k` elements so far), do we return the **sum of the elements available** or skip those positions? I pick the first (result has the same length `n`) and say I can switch to "full windows only" (`n-k+1` values) easily. Also ask: what if `k <= 0` or `k > n`? Can the sum overflow `int`?

**1. The slow way: O(n·k)**

For each `i`, add up `k` elements again. Correct but wasteful: two adjacent windows share `k-1` elements.

**2. The optimal way: sliding window, O(n) time, O(1) extra space**

Keep a **running sum** `s`. On each step **add the new element** and **subtract the element that just left** (`a[i-k]`).

```java
static long[] movingSum(int[] a, int k) {
    if (a == null) throw new IllegalArgumentException("a is null");
    if (k <= 0) throw new IllegalArgumentException("k must be > 0");
    long[] r = new long[a.length];
    long s = 0;                          // long to avoid int overflow
    for (int i = 0; i < a.length; i++) {
        s += a[i];                       // new element enters the window
        if (i >= k) s -= a[i - k];       // old element leaves the window
        r[i] = s;
    }
    return r;
}
```

**Run (JDK 21):** `movingSum({1,2,3,4,5,6}, 3)` gives `[1, 3, 6, 9, 12, 15]`; for example `i=3`: `2+3+4 = 9`. A one-element array `{5}` with `k=3` gives `[5]`; an empty array gives `[]`.

**3. The "full windows only" variant**

The result has `n-k+1` elements: sum the first `k`, then slide.

```java
long s = 0;
for (int i = 0; i < k; i++) s += a[i];
r[0] = s;
for (int i = k; i < n; i++) { s += a[i] - a[i - k]; r[i - k + 1] = s; }
```

**4. Edge cases to mention**

- `k = 1`: the result equals the input; `k >= n`: everything is a running prefix sum.
- Overflow: use `long` for the sum (or `Math.addExact` to detect it).
- `k <= 0`, `null`: throw `IllegalArgumentException` rather than silently returning something wrong.
- Floating point (`double`): repeated subtraction causes **accumulated error**; if exactness matters, recompute periodically or use `BigDecimal`.

**5. Common follow-ups**

- **Streaming data, `n` unknown:** keep a **circular buffer** of size `k` plus the running sum; each new element evicts the oldest from the buffer.
- **Moving average:** `r[i] / min(i+1, k)`.
- **Prefix sums:** `P[i+1] = P[i] + a[i]`, then `sum = P[i+1] - P[max(0, i-k+1)]`; O(n) memory but answers **arbitrary range queries**.
- **Same sliding-window idea:** see [Longest substring](#coding-1) for the same technique; it reappears in "longest substring" and "maximum sum of k consecutive elements".

**6. What to say while live coding**

"Observation: two adjacent windows share k-1 elements, so there is no need to re-add them. I keep a running sum, add the entering element and subtract the leaving one. O(n) time, O(1) extra space besides the output." After writing it, **hand-trace** a small example before asking the interviewer.

@@@ dsa-palindrome-words-stream | Lọc các từ là palindrome trong một danh sách bằng Java 8 stream. / Filter the palindrome words in a list using Java 8 streams. | coding | dsa,streams,string,palindrome,live-coding,r3guide | qa | DSA
### Tiếng Việt

**Đề:** Cho `List<String>`, trả về các từ là **palindrome** (đọc xuôi ngược như nhau), dùng Stream API.

**Làm rõ:** phân biệt hoa/thường không (`"Racecar"`)? Bỏ qua dấu câu và khoảng trắng không? Chuỗi rỗng và ký tự đơn có tính không? Giữ nguyên thứ tự và trùng lặp không? Mình chọn: **không phân biệt hoa/thường, bỏ ký tự không phải chữ/số, chuỗi rỗng không tính, ký tự đơn tính là palindrome**.

**1. Lời giải**

```java
static boolean isPalindrome(String w) {
    if (w == null) return false;
    String t = w.toLowerCase().replaceAll("[^a-z0-9]", "");
    if (t.isEmpty()) return false;
    int i = 0, j = t.length() - 1;
    while (i < j) {
        if (t.charAt(i++) != t.charAt(j--)) return false;   // so hai đầu vào giữa
    }
    return true;
}

List<String> result = words.stream()
        .filter(Main::isPalindrome)
        .collect(Collectors.toList());     // hoặc .toList() từ Java 16
```

**Đã chạy (JDK 21):** với `["level","Java","Racecar","noon","A man, a plan","madam","","x"]` kết quả là `[level, Racecar, noon, madam, x]`. Chú ý `"A man, a plan"` bị loại vì sau chuẩn hóa là `amanaplan` (không phải palindrome, cả câu đầy đủ "A man, a plan, a canal: Panama" mới là).

**2. Vì sao không dùng `new StringBuilder(w).reverse().toString().equals(w)`?**

Cũng đúng và ngắn hơn, nhưng **tạo thêm một chuỗi** và duyệt hết `n` ký tự. Cách hai con trỏ **dừng sớm** ở ký tự lệch đầu tiên và không cấp phát thêm (trừ bước chuẩn hóa). Nêu cả hai và giải thích đánh đổi là điểm cộng.

**3. Biến thể toàn stream (không viết vòng lặp)**

```java
static boolean isPalindrome(String t) {
    return !t.isEmpty() && IntStream.range(0, t.length() / 2)
            .allMatch(i -> t.charAt(i) == t.charAt(t.length() - 1 - i));
}
```

`allMatch` **ngắn mạch** (dừng khi gặp cặp lệch đầu tiên), nên vẫn hiệu quả.

**4. Mở rộng thường được hỏi**

- **Bỏ trùng:** thêm `.distinct()` (dựa trên `equals`, nên `"Level"` và `"level"` vẫn là hai phần tử khác nhau; chuẩn hóa trước nếu muốn gộp).
- **Giữ thứ tự gốc:** `stream()` tuần tự giữ thứ tự của danh sách; `parallelStream()` + `collect` vẫn giữ thứ tự gặp, nhưng không cần cho bài nhỏ.
- **Hiệu năng:** `replaceAll` biên dịch regex mỗi lần gọi; với danh sách lớn hãy tạo `Pattern` một lần (`static final Pattern NON_ALNUM`) hoặc tự lọc ký tự.
- **Unicode:** `[^a-z0-9]` loại luôn chữ có dấu. Nếu cần tiếng Việt, dùng `Normalizer` để bỏ dấu hoặc `Character.isLetterOrDigit` (và cẩn thận ký tự ngoài BMP: duyệt theo `codePoints()`).
- **Số palindrome:** so sánh theo chuỗi `String.valueOf(n)` hoặc đảo số bằng phép chia lấy dư (số âm không phải palindrome).

**5. Test cần nêu**

Rỗng, `null`, một ký tự, hai ký tự giống/khác nhau, độ dài chẵn và lẻ, hoa/thường, có dấu câu, toàn bộ là palindrome, không có từ nào là palindrome (kết quả rỗng, không phải `null`).

Xem thêm: [Stream API dùng cho đúng](#jc-stream-api) · [map và flatMap](#java-modern-7) · [Ký tự đầu tiên không lặp bằng stream](#coding-4).

### English

**Problem:** Given a `List<String>`, return the words that are **palindromes** (read the same forwards and backwards), using the Stream API.

**Clarify:** is it case-sensitive (`"Racecar"`)? Ignore punctuation and spaces? Do the empty string and single characters count? Keep order and duplicates? My choice: **case-insensitive, ignore non-alphanumeric characters, the empty string does not count, a single character is a palindrome**.

**1. Solution**

```java
static boolean isPalindrome(String w) {
    if (w == null) return false;
    String t = w.toLowerCase().replaceAll("[^a-z0-9]", "");
    if (t.isEmpty()) return false;
    int i = 0, j = t.length() - 1;
    while (i < j) {
        if (t.charAt(i++) != t.charAt(j--)) return false;   // compare ends moving inward
    }
    return true;
}

List<String> result = words.stream()
        .filter(Main::isPalindrome)
        .collect(Collectors.toList());     // or .toList() since Java 16
```

**Run (JDK 21):** for `["level","Java","Racecar","noon","A man, a plan","madam","","x"]` the result is `[level, Racecar, noon, madam, x]`. Note `"A man, a plan"` is excluded because after normalisation it is `amanaplan` (not a palindrome; the full phrase "A man, a plan, a canal: Panama" is).

**2. Why not `new StringBuilder(w).reverse().toString().equals(w)`?**

It is also correct and shorter, but it **creates another string** and always scans all `n` characters. The two-pointer approach **stops early** at the first mismatch and allocates nothing extra (apart from normalisation). Mentioning both and the trade-off earns points.

**3. A fully stream-based variant (no loop)**

```java
static boolean isPalindrome(String t) {
    return !t.isEmpty() && IntStream.range(0, t.length() / 2)
            .allMatch(i -> t.charAt(i) == t.charAt(t.length() - 1 - i));
}
```

`allMatch` **short-circuits** (stops at the first mismatching pair), so it stays efficient.

**4. Extensions often asked**

- **Remove duplicates:** add `.distinct()` (based on `equals`, so `"Level"` and `"level"` remain different; normalise first to merge them).
- **Keep original order:** a sequential `stream()` preserves list order; `parallelStream()` + `collect` also preserves encounter order, but is unnecessary for small inputs.
- **Performance:** `replaceAll` compiles the regex on every call; for large lists create the `Pattern` once (`static final Pattern NON_ALNUM`) or filter characters manually.
- **Unicode:** `[^a-z0-9]` also strips accented letters. For Vietnamese, use `Normalizer` to remove accents or `Character.isLetterOrDigit` (and beware of supplementary characters: iterate with `codePoints()`).
- **Numeric palindromes:** compare the string `String.valueOf(n)` or reverse digits with division/modulo (negative numbers are not palindromes).

**5. Tests to mention**

Empty, `null`, one character, two equal/different characters, even and odd length, mixed case, punctuation, all palindromes, no palindromes (result is empty, not `null`).

See also: [Using the Stream API correctly](#jc-stream-api) · [map vs flatMap](#java-modern-7) · [First non-repeated character with streams](#coding-4).

@@@ dsa-anagram-frequency | Tìm các nhóm anagram trong một câu và in tần suất. / Find anagram groups in a sentence and print their frequency. | coding | dsa,hashmap,anagram,string,live-coding,r3guide | qa | DSA
### Tiếng Việt

**Đề:** Cho một câu, tìm các từ là **anagram** của nhau (cùng chữ cái, khác thứ tự) và in **tần suất** (số từ trong mỗi nhóm).

**Ý tưởng:** hai từ là anagram khi chúng có **cùng "chữ ký" (signature)**. Dùng `HashMap<signature, List<từ>>`; từ nào chung chữ ký thì vào cùng nhóm. Chữ ký phổ biến nhất: **các ký tự sau khi sắp xếp** (`"listen"` và `"silent"` đều cho `"eilnst"`).

**1. Lời giải (sắp xếp ký tự làm khóa)**

```java
static Map<String, List<String>> groupAnagrams(String sentence) {
    Map<String, List<String>> groups = new LinkedHashMap<>();       // giữ thứ tự xuất hiện
    for (String w : sentence.toLowerCase().split("\\s+")) {
        if (w.isEmpty()) continue;
        char[] c = w.toCharArray();
        Arrays.sort(c);
        groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return groups;
}

groupAnagrams("listen silent enlist google gogole cat act tac dog")
    .values().stream()
    .filter(v -> v.size() > 1)                       // chỉ in nhóm có từ 2 từ trở lên
    .forEach(v -> System.out.println(v + " -> " + v.size()));
```

**Đã chạy (JDK 21):**

```
[listen, silent, enlist] -> 3
[google, gogole] -> 2
[cat, act, tac] -> 3
```

Từ `dog` không có anagram nên bị lọc ra (kích thước nhóm = 1). Nếu đề muốn in **cả từ đơn lẻ**, bỏ dòng `filter`.

**2. Phiên bản bằng stream (một biểu thức)**

```java
Map<String, List<String>> g = Arrays.stream(sentence.toLowerCase().split("\\s+"))
    .collect(Collectors.groupingBy(
        w -> { char[] c = w.toCharArray(); Arrays.sort(c); return new String(c); },
        LinkedHashMap::new, Collectors.toList()));
```

**3. Độ phức tạp và cách tối ưu**

- Với `n` từ, độ dài trung bình `L`: sắp xếp mỗi từ O(L log L), tổng **O(n · L log L)**; bộ nhớ O(n · L).
- Muốn **O(n · L)**: dùng **mảng đếm 26** (chữ thường a-z) làm chữ ký, ví dụ biến thành chuỗi `"a1e1i1l1n1s1t1"` hoặc `Arrays.toString(int[26])`. Tránh sắp xếp, đáng giá khi từ dài.
- Chữ ký bằng **tích số nguyên tố** hoặc tổng mã ký tự **dễ va chạm** (nên không dùng làm khóa chính xác).

**4. Trường hợp biên cần nói ra**

- Hoa/thường (`"Listen"` và `"silent"`): chuẩn hóa `toLowerCase()`.
- Dấu câu trong câu: tách bằng `split("[^\\p{L}]+")` thay vì chỉ khoảng trắng.
- Một từ **trùng lặp** (`"cat cat"`): hai từ giống hệt cũng là anagram; hỏi interviewer xem có đếm không.
- Ký tự Unicode (có dấu): sắp xếp theo `char` hoạt động với dạng dựng sẵn nhưng nên chuẩn hóa `Normalizer` trước.
- Câu rỗng hoặc `null`: trả về map rỗng.

**5. Tần suất nghĩa là gì?**

Mơ hồ, nên **hỏi lại**: (a) số từ trong mỗi nhóm (như trên), hay (b) **tần suất của từng từ** (`cat:2, act:1`), hay (c) tần suất ký tự. Với (b): nhóm theo chữ ký rồi `Collectors.groupingBy(w -> w, counting())` trong mỗi nhóm.

Xem thêm: [K từ xuất hiện nhiều nhất](#dsa-top-k-words) · [HashMap hoạt động bên trong](#java-core-1) · [Stream API](#jc-stream-api).

### English

**Problem:** Given a sentence, find the words that are **anagrams** of each other (same letters, different order) and print their **frequency** (how many words each group has).

**Idea:** two words are anagrams when they have the **same "signature"**. Use a `HashMap<signature, List<word>>`; words sharing a signature land in the same group. The most common signature: **the characters sorted** (`"listen"` and `"silent"` both give `"eilnst"`).

**1. Solution (sorted characters as the key)**

```java
static Map<String, List<String>> groupAnagrams(String sentence) {
    Map<String, List<String>> groups = new LinkedHashMap<>();       // keep first-seen order
    for (String w : sentence.toLowerCase().split("\\s+")) {
        if (w.isEmpty()) continue;
        char[] c = w.toCharArray();
        Arrays.sort(c);
        groups.computeIfAbsent(new String(c), k -> new ArrayList<>()).add(w);
    }
    return groups;
}

groupAnagrams("listen silent enlist google gogole cat act tac dog")
    .values().stream()
    .filter(v -> v.size() > 1)                       // print only groups of 2+ words
    .forEach(v -> System.out.println(v + " -> " + v.size()));
```

**Run (JDK 21):**

```
[listen, silent, enlist] -> 3
[google, gogole] -> 2
[cat, act, tac] -> 3
```

The word `dog` has no anagram so it is filtered out (group size 1). If the problem wants **single words too**, drop the `filter` line.

**2. A stream version (one expression)**

```java
Map<String, List<String>> g = Arrays.stream(sentence.toLowerCase().split("\\s+"))
    .collect(Collectors.groupingBy(
        w -> { char[] c = w.toCharArray(); Arrays.sort(c); return new String(c); },
        LinkedHashMap::new, Collectors.toList()));
```

**3. Complexity and optimisation**

- With `n` words of average length `L`: sorting each word is O(L log L), total **O(n · L log L)**; memory O(n · L).
- To reach **O(n · L)**: use a **26-slot count array** (lowercase a-z) as the signature, e.g. turned into a string like `"a1e1i1l1n1s1t1"` or `Arrays.toString(int[26])`. This avoids sorting and pays off for long words.
- A signature from **products of primes** or a sum of character codes **can collide**, so do not use it as an exact key.

**4. Edge cases to mention**

- Case (`"Listen"` and `"silent"`): normalise with `toLowerCase()`.
- Punctuation in the sentence: split with `split("[^\\p{L}]+")` instead of just whitespace.
- **Repeated** words (`"cat cat"`): identical words are also anagrams; ask the interviewer whether to count them.
- Unicode (accents): sorting by `char` works for precomposed forms but normalise with `Normalizer` first.
- Empty or `null` sentence: return an empty map.

**5. What does "frequency" mean?**

It is ambiguous, so **ask**: (a) the number of words in each group (as above), (b) the **frequency of each distinct word** (`cat:2, act:1`), or (c) character frequency. For (b): group by signature, then `Collectors.groupingBy(w -> w, counting())` inside each group.

See also: [Top K frequent words](#dsa-top-k-words) · [HashMap internals](#java-core-1) · [Stream API](#jc-stream-api).

@@@ dsa-move-zeros | Dồn các số khác 0 lên đầu, số 0 xuống cuối, rồi giảm số phép thao tác. / Move non-zeros to the front and zeros to the end, then reduce the number of operations. | coding | dsa,two-pointers,array,in-place,leetcode-283,live-coding,r3guide | qa | DSA
### Tiếng Việt

**Đề (LeetCode 283, Easy):** dồn mọi số **khác 0** lên đầu mảng, mọi số **0** xuống cuối, **giữ nguyên thứ tự tương đối** của các số khác 0, làm **tại chỗ** (in-place). Interviewer thường hỏi tiếp: "làm sao **giảm số phép thao tác**?"

**1. Cách 1: hai lượt (dễ viết, đúng)**

```java
int w = 0;
for (int x : a) if (x != 0) a[w++] = x;     // lượt 1: chép số khác 0 lên đầu
while (w < a.length) a[w++] = 0;            // lượt 2: điền số 0 vào phần còn lại
```

O(n) thời gian, O(1) bộ nhớ. Số lần **ghi** = (số phần tử khác 0) + (số phần tử 0) = **n** lần, **dù mảng đã đúng thứ tự** (ví dụ `{1,2,3,0,0}` vẫn ghi lại cả 5 ô).

**2. Cách 2: hai con trỏ, chỉ hoán đổi khi cần (giảm thao tác)**

```java
static int moveZeros(int[] a) {
    int w = 0, writes = 0;                  // w: vị trí đặt số khác 0 kế tiếp
    for (int r = 0; r < a.length; r++) {
        if (a[r] != 0) {
            if (r != w) {                   // chỉ ghi khi hai vị trí khác nhau
                a[w] = a[r];
                a[r] = 0;
                writes += 2;
            }
            w++;
        }
    }
    return writes;
}
```

**Đã chạy (JDK 21), `writes` đếm số lần gán:**

| Mảng vào | Kết quả | writes |
|---|---|---|
| `{0,1,0,3,12}` | `[1,3,12,0,0]` | 6 (3 lần dời) |
| `{1,2,3,0,0}` | `[1,2,3,0,0]` | **0** (đã đúng, không ghi gì) |
| `{0,0,1,2,3}` | `[1,2,3,0,0]` | 6 (3 lần dời) |

Điểm khác biệt: điều kiện `r != w` **bỏ qua việc tự hoán đổi một phần tử với chính nó** khi chưa gặp số 0 nào (đoạn đầu mảng toàn số khác 0). Với dữ liệu thực tế phần lớn là số khác 0 ở đầu, số thao tác giảm rõ rệt. Số lần dời tối thiểu = số phần tử khác 0 đứng **sau** số 0 đầu tiên.

**3. Vì sao đây là "giảm thao tác" đúng nghĩa?**

- Hoán đổi bằng biến tạm tốn **3 lần gán**; vì ở nhánh này `a[r]` luôn được đặt về 0 và `a[w]` luôn là 0 (hoặc bằng chính `r`), ta chỉ cần **2 lần gán**, không cần biến tạm.
- Vẫn **O(n)** thời gian (mỗi phần tử đọc một lần) và **O(1)** bộ nhớ, **ổn định** (giữ thứ tự các số khác 0).

**4. Nếu không cần giữ thứ tự (biến thể)**

Dùng hai con trỏ từ hai đầu: `l` tìm số 0 từ trái, `r` tìm số khác 0 từ phải, hoán đổi rồi đi vào giữa. Số lần dời **ít hơn** khi có ít số 0, nhưng **mất thứ tự tương đối**, nên chỉ dùng khi đề cho phép. Hãy hỏi lại về thứ tự trước khi chọn.

**5. Trường hợp biên và test**

Mảng rỗng, một phần tử, toàn số 0, không có số 0, số 0 ở đầu/cuối, số âm (khác 0 vẫn là "khác 0"). Cẩn thận **không dùng `a[r] > 0`** (bỏ sót số âm).

**6. Cách nói khi phỏng vấn**

"Lời giải cơ bản là hai lượt, n phép ghi. Để giảm thao tác mình dùng một lượt với con trỏ ghi `w`, và chỉ ghi khi `r != w`, nên mảng đã đúng thứ tự thì không ghi gì. Độ phức tạp vẫn O(n) thời gian, O(1) bộ nhớ, và giữ thứ tự." Xem thêm [Tổng trượt](#dsa-moving-sum) cho cùng tư duy con trỏ/cửa sổ.

### English

**Problem (LeetCode 283, Easy):** move every **non-zero** to the front and every **zero** to the end, **keeping the relative order** of the non-zeros, **in place**. Interviewers often follow up: "how do you **reduce the number of operations**?"

**1. Approach 1: two passes (easy and correct)**

```java
int w = 0;
for (int x : a) if (x != 0) a[w++] = x;     // pass 1: copy non-zeros to the front
while (w < a.length) a[w++] = 0;            // pass 2: fill the rest with zeros
```

O(n) time, O(1) space. The number of **writes** = (non-zero count) + (zero count) = **n**, **even if the array is already in order** (e.g. `{1,2,3,0,0}` still rewrites all 5 cells).

**2. Approach 2: two pointers, swap only when needed (fewer operations)**

```java
static int moveZeros(int[] a) {
    int w = 0, writes = 0;                  // w: where the next non-zero goes
    for (int r = 0; r < a.length; r++) {
        if (a[r] != 0) {
            if (r != w) {                   // write only when the positions differ
                a[w] = a[r];
                a[r] = 0;
                writes += 2;
            }
            w++;
        }
    }
    return writes;
}
```

**Run (JDK 21); `writes` counts assignments:**

| Input | Result | writes |
|---|---|---|
| `{0,1,0,3,12}` | `[1,3,12,0,0]` | 6 (3 moves) |
| `{1,2,3,0,0}` | `[1,2,3,0,0]` | **0** (already correct, nothing written) |
| `{0,0,1,2,3}` | `[1,2,3,0,0]` | 6 (3 moves) |

The difference: the `r != w` check **skips swapping an element with itself** while no zero has been seen yet (the prefix of non-zeros). On realistic data with many leading non-zeros the operation count drops noticeably. The minimum number of moves = the number of non-zeros located **after** the first zero.

**3. Why this really reduces operations**

- A swap with a temp variable costs **3 assignments**; here `a[r]` is always set to 0 and `a[w]` is known to be 0 (or the same cell as `r`), so only **2 assignments** are needed and no temp.
- Still **O(n)** time (each element is read once) and **O(1)** space, and **stable** (non-zero order is preserved).

**4. If order does not matter (variant)**

Use two pointers from both ends: `l` finds a zero from the left, `r` finds a non-zero from the right, swap, move inward. It makes **fewer moves** when zeros are rare, but **loses relative order**, so use it only if the problem allows. Ask about order before choosing.

**5. Edge cases and tests**

Empty, one element, all zeros, no zeros, zeros at the start/end, negative numbers (non-zero is still "non-zero"). Be careful **not to write `a[r] > 0`** (it misses negatives).

**6. What to say in the interview**

"The basic solution is two passes with n writes. To cut operations I use one pass with a write pointer `w` and write only when `r != w`, so an already-ordered array needs no writes at all. Complexity is still O(n) time, O(1) space, and order is preserved." See also [Moving sum](#dsa-moving-sum) for the same pointer/window thinking.
