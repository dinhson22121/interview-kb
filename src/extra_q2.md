@@@ dsa-json-nested-objects | Cho chuỗi JSON, đếm số object lồng nhau ({{}{}} trả về 2). Xử lý chuỗi chứa dấu ngoặc và mảng. / Given a JSON string, count the nested objects ({{}{}} returns 2). Handle braces inside strings and arrays. | coding | json,stack,parsing,brackets,string,depth | qa | Coding
### Tiếng Việt

**Đề:** cho một chuỗi JSON, đếm số **object lồng nhau**. Ví dụ `{{}{}}` trả về **2**. Một lượt duyệt O(n), O(1) bộ nhớ cho bản đơn giản.

**1. Làm rõ đề (nói to khi phỏng vấn)**

`{{}{}}` có **3** object: một object ngoài cùng và hai object bên trong. Kết quả 2 nghĩa là **không đếm object gốc**; "lồng nhau" = object nằm **bên trong một object khác**. Cần hỏi lại: (1) đầu vào chỉ là dấu ngoặc hay JSON thật có chuỗi, số, mảng? (2) object nằm trong mảng thì có tính không? (3) đầu vào có hợp lệ không, hay phải kiểm tra? (4) kích thước (có thể rất lớn nên không nên dựng cả cây)? Dưới đây chọn: **một object được tính là lồng nhau nếu có tổ tiên là object**, mảng trong suốt.

**2. Ý tưởng**

Giữ biến **độ sâu** `depth` (số object đang mở). Gặp `{`: nếu `depth > 0` thì object này **nằm trong một object khác**, tăng đếm; rồi `depth++`. Gặp `}`: `depth--`. Giống bài [kiểm tra ngoặc hợp lệ](#coding-5) nhưng chỉ cần một bộ đếm vì chỉ có một loại ngoặc.

**3. Bản đơn giản (chuỗi chỉ gồm `{` và `}`)**

```java
static int nestedBraces(String s) {
    int depth = 0, nested = 0;
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c == '{') { if (depth > 0) nested++; depth++; }
        else if (c == '}') depth--;
    }
    return nested;
}
```

Kết quả đã chạy: `{{}{}}` ra **2**, `{}` ra 0, `{{{}}}` ra 2.

**4. Bản đúng cho JSON thật**

JSON thật có bẫy: dấu ngoặc **nằm trong chuỗi** (`"a}{b"`) không phải cấu trúc, và chuỗi có thể chứa dấu nháy thoát `\"`. Mảng `[ ]` chứa object cũng phải xử lý: dùng ngăn xếp cho `[` và `{` để đóng đúng loại.

```java
static int nestedJson(String s) {
    Deque<Character> stack = new ArrayDeque<>();     // '{' hoặc '['
    int objectsOpen = 0, nested = 0; boolean inStr = false;
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (inStr) { if (c == '\\') i++; else if (c == '"') inStr = false; continue; }   // bỏ qua mọi thứ trong chuỗi
        switch (c) {
            case '"' -> inStr = true;
            case '{' -> { if (objectsOpen > 0) nested++; objectsOpen++; stack.push('{'); }
            case '[' -> stack.push('[');
            case '}' -> { stack.pop(); objectsOpen--; }
            case ']' -> stack.pop();
            default -> {}
        }
    }
    return nested;
}
```

Kết quả đã chạy: `{"a":"}{"}` ra **0** (ngoặc trong chuỗi bị bỏ qua), `{"a":[{},{"b":{}}]}` ra **3** (hai object trong mảng và một object trong `b`, tất cả đều có tổ tiên là object gốc). **20.000 chuỗi JSON ngẫu nhiên** (có chuỗi chứa `{`, `}`, `\"`, `\\`, mảng lồng, độ sâu tới 5), so với đáp án đếm ngay khi sinh: **khớp 100%**.

**5. Độ phức tạp, biên và mở rộng**

- **Thời gian O(n), bộ nhớ** O(1) cho bản chỉ có `{}`, O(độ sâu) cho bản dùng ngăn xếp.
- **Biên:** chuỗi rỗng ra 0; không có object ra 0; **chuỗi không hợp lệ** (thiếu `}`) thì `pop` trên ngăn xếp rỗng ném `NoSuchElementException`, nên nếu đề cho phép đầu vào sai hãy kiểm tra `stack.isEmpty()` và trả lỗi.
- **Trong thực tế** hãy dùng thư viện (Jackson `JsonParser` đọc theo luồng, đếm `START_OBJECT`) thay vì tự parse; cách tự viết chỉ để hiển thị tư duy. File lớn thì dùng parser **streaming**, đừng nạp cả cây.
- Biến thể: **độ sâu lồng tối đa** (cập nhật `max = Math.max(max, depth)`); tương tự bài "Maximum Nesting Depth of the Parentheses" (LeetCode, mức Easy).

### English

**Task:** given a JSON string, count the **nested objects**. For example `{{}{}}` returns **2**. One pass, O(n) time, O(1) space for the simple version.

**1. Clarify the task (say it out loud in the interview)**

`{{}{}}` contains **3** objects: an outer one and two inside it. Returning 2 means the **root object is not counted**; "nested" = an object **inside another object**. Ask: (1) is the input only brackets or real JSON with strings, numbers and arrays? (2) do objects inside arrays count? (3) is the input guaranteed valid or should it be validated? (4) what is the size (possibly huge, so do not build the whole tree)? The choice below: **an object counts as nested if any ancestor is an object**, and arrays are transparent.

**2. The idea**

Keep a **depth** counter `depth` (open objects). On `{`: if `depth > 0` this object sits **inside another object**, so increment the count; then `depth++`. On `}`: `depth--`. It is like [valid parentheses](#coding-5) but one counter suffices because there is only one bracket type.

**3. Simple version (string contains only `{` and `}`)**

```java
static int nestedBraces(String s) {
    int depth = 0, nested = 0;
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (c == '{') { if (depth > 0) nested++; depth++; }
        else if (c == '}') depth--;
    }
    return nested;
}
```

Run results: `{{}{}}` gives **2**, `{}` gives 0, `{{{}}}` gives 2.

**4. The version that is correct for real JSON**

Real JSON has traps: braces **inside strings** (`"a}{b"`) are not structure, and strings can contain escaped quotes `\"`. Arrays `[ ]` that contain objects also need handling: use a stack for `[` and `{` so each closes the right kind.

```java
static int nestedJson(String s) {
    Deque<Character> stack = new ArrayDeque<>();     // '{' or '['
    int objectsOpen = 0, nested = 0; boolean inStr = false;
    for (int i = 0; i < s.length(); i++) {
        char c = s.charAt(i);
        if (inStr) { if (c == '\\') i++; else if (c == '"') inStr = false; continue; }   // skip everything inside strings
        switch (c) {
            case '"' -> inStr = true;
            case '{' -> { if (objectsOpen > 0) nested++; objectsOpen++; stack.push('{'); }
            case '[' -> stack.push('[');
            case '}' -> { stack.pop(); objectsOpen--; }
            case ']' -> stack.pop();
            default -> {}
        }
    }
    return nested;
}
```

Run results: `{"a":"}{"}` gives **0** (braces inside the string are skipped), `{"a":[{},{"b":{}}]}` gives **3** (two objects in the array and one in `b`, all with the root object as an ancestor). **20,000 random JSON strings** (strings containing `{`, `}`, `\"`, `\\`, nested arrays, depth up to 5) compared with a ground truth counted at generation time: **100% match**.

**5. Complexity, edge cases and extensions**

- **Time O(n), space** O(1) for the `{}`-only version, O(depth) for the stack version.
- **Edges:** an empty string gives 0; no objects gives 0; **invalid input** (a missing `}`) makes `pop` on an empty stack throw `NoSuchElementException`, so if bad input is allowed check `stack.isEmpty()` and report an error.
- **In production** use a library (Jackson's streaming `JsonParser`, counting `START_OBJECT`) rather than parsing by hand; the hand-written version just shows the thinking. For large files use a **streaming** parser, never load the whole tree.
- Variant: **maximum nesting depth** (update `max = Math.max(max, depth)`); similar to "Maximum Nesting Depth of the Parentheses" (LeetCode, Easy).

@@@ dsa-power-two-digit-root | Tính 2^n (n tới 10^9), cộng các chữ số liên tục tới khi còn một chữ số: vì sao brute force sụp ở n < 100 và cách làm O(1). / Compute 2^n (n up to 10^9) and keep summing the digits until one digit is left: why brute force fails before n = 100 and the O(1) solution. | coding | math,digital-root,modular-arithmetic,overflow,pattern | qa | Coding
### Tiếng Việt

**Đề:** với `n` tới 10^9, tính `2^n`, rồi **cộng các chữ số liên tục tới khi còn một chữ số**. Brute force sập trước `n = 100`.

**Trả lời ngắn:** kết quả (gọi là **căn số học, digital root**) chỉ phụ thuộc `n mod 6`: bảng `[1, 2, 4, 8, 7, 5]`. Chạy **O(1)**, không cần tính `2^n`. Với `n = 10^9` kết quả là **7**.

**1. Vì sao brute force sập**

- **Tràn số:** `long` chỉ chứa tới `2^62`; `1L << 63` đã âm và `1L << 64` ra **1** (đã chạy). Vậy "sập trước 100" là đúng: ngay `n ≥ 63` kết quả sai âm thầm.
- **Dùng `BigInteger`** thì đúng nhưng không khả thi: `2^n` có khoảng `n × log10(2)` chữ số, tức **khoảng 301 triệu chữ số** khi `n = 10^9`, hàng trăm MB bộ nhớ và chuyển sang chuỗi để cộng chữ số cực chậm. Thử thực tế với `n = 2.000.000` (602.060 chữ số): đổi sang chuỗi mất khoảng **1,2 giây** (một lần chạy, máy 2 CPU), tức là với `n` lớn hơn 500 lần thì không chạy nổi.

**2. Ý tưởng toán học**

- **Tổng chữ số giữ nguyên số dư khi chia cho 9**, vì `10 ≡ 1 (mod 9)`. Lặp "cộng chữ số" tới khi còn một chữ số cho ra **căn số học**: bằng `m mod 9`, và bằng 9 nếu `m` là bội của 9 (và `m > 0`).
- `2^n` **không bao giờ chia hết cho 3**, nên cũng **không chia hết cho 9**, vậy không có ca "bội của 9": căn số học của `2^n` **bằng đúng `2^n mod 9`**.
- `2^6 = 64 ≡ 1 (mod 9)`, nên dãy `2^n mod 9` **lặp chu kỳ 6**: `n mod 6 = 0, 1, 2, 3, 4, 5` cho `1, 2, 4, 8, 7, 5` (thử: `2^4 = 16 → 1+6 = 7`, `2^5 = 32 → 5`, `2^6 = 64 → 10 → 1`).

**3. Code (Java, đã chạy)**

```java
static int digitalRoot2n(long n) {
    return new int[]{1, 2, 4, 8, 7, 5}[(int) (n % 6)];
}
```

Cách khác không cần nhớ bảng, **lũy thừa mô-đun** O(log n):

```java
static int viaModPow(long n) {
    return BigInteger.TWO.modPow(BigInteger.valueOf(n), BigInteger.valueOf(9)).intValue();
}
```

**4. Kiểm chứng**

Mình so sánh công thức với brute force `BigInteger` (cộng chữ số lặp) cho **mọi `n` từ 0 đến 3000**: cả bản bảng và bản `modPow` đều **khớp**. Ví dụ `n = 100` ra **7**, `n = 10^9` ra **7** (vì `10^9 mod 6 = 4`).

**5. Biên và lưu ý**

- `n = 0`: `2^0 = 1` nên kết quả **1** (bảng cho đúng).
- `n` lên tới `10^9` vẫn vừa `int`/`long`; nếu đề cho `n` lớn hơn nữa (chuỗi số), chỉ cần tính **`n mod 6`** từ chuỗi chữ số.
- **Liên hệ:** LeetCode **258 Add Digits (Easy)** là bài tổng quát (căn số học của `num`, công thức `1 + (num - 1) % 9` cho `num > 0`).
- Ý rút ra để nói khi phỏng vấn: "Khi brute force không khả thi, mình tìm **bất biến hoặc chu kỳ**. Ở đây là đồng dư theo 9 và chu kỳ 6 của `2^n`, nên O(1)."

### English

**Task:** for `n` up to 10^9, compute `2^n`, then **keep summing the digits until one digit is left**. Brute force breaks before `n = 100`.

**Short answer:** the result (the **digital root**) depends only on `n mod 6`: the table `[1, 2, 4, 8, 7, 5]`. It runs in **O(1)**, with no need to compute `2^n`. For `n = 10^9` the answer is **7**.

**1. Why brute force breaks**

- **Overflow:** a `long` only holds up to `2^62`; `1L << 63` is already negative and `1L << 64` gives **1** (run). So "breaks before 100" is true: from `n ≥ 63` the result is silently wrong.
- **Using `BigInteger`** is correct but infeasible: `2^n` has about `n × log10(2)` digits, i.e. **about 301 million digits** at `n = 10^9`, hundreds of MB, and converting to a string to sum digits is extremely slow. A real test with `n = 2,000,000` (602,060 digits): converting to a string took about **1.2 seconds** (one run, 2-CPU machine), so at 500 times larger `n` it cannot run.

**2. The mathematics**

- **The digit sum preserves the remainder mod 9**, because `10 ≡ 1 (mod 9)`. Repeating "sum the digits" until one digit remains gives the **digital root**: `m mod 9`, or 9 when `m` is a positive multiple of 9.
- `2^n` is **never divisible by 3**, so never by 9 either, so there is no "multiple of 9" case: the digital root of `2^n` **is exactly `2^n mod 9`**.
- `2^6 = 64 ≡ 1 (mod 9)`, so the sequence `2^n mod 9` **repeats with period 6**: `n mod 6 = 0, 1, 2, 3, 4, 5` gives `1, 2, 4, 8, 7, 5` (check: `2^4 = 16 → 1+6 = 7`, `2^5 = 32 → 5`, `2^6 = 64 → 10 → 1`).

**3. Code (Java, run)**

```java
static int digitalRoot2n(long n) {
    return new int[]{1, 2, 4, 8, 7, 5}[(int) (n % 6)];
}
```

An alternative with no table to memorise, **modular exponentiation** in O(log n):

```java
static int viaModPow(long n) {
    return BigInteger.TWO.modPow(BigInteger.valueOf(n), BigInteger.valueOf(9)).intValue();
}
```

**4. Verification**

I compared the formula with a `BigInteger` brute force (repeated digit sums) for **every `n` from 0 to 3000**: both the table version and the `modPow` version **matched**. For example `n = 100` gives **7**, `n = 10^9` gives **7** (since `10^9 mod 6 = 4`).

**5. Edge cases and notes**

- `n = 0`: `2^0 = 1`, so the result is **1** (the table is correct).
- `n` up to `10^9` still fits in `int`/`long`; if `n` is even larger (given as a digit string), just compute **`n mod 6`** from the digits.
- **Related:** LeetCode **258 Add Digits (Easy)** is the general problem (digital root of `num`, formula `1 + (num - 1) % 9` for `num > 0`).
- The takeaway to say in an interview: "When brute force is infeasible, I look for an **invariant or a cycle**. Here it is congruence mod 9 and the period-6 cycle of `2^n`, which gives O(1)."
