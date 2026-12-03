@@@ dsa-missing-numbers | Tìm số bị thiếu: LC 268 Missing Number, LC 448 Find All Numbers Disappeared, LC 163 Missing Ranges. / Finding missing numbers: LC 268 Missing Number, LC 448 Find All Numbers Disappeared, LC 163 Missing Ranges. | coding | array,math,xor,in-place,missing-ranges,leetcode | qa | DSA
### Tiếng Việt

**Trả lời ngắn:** Ba bài cùng họ "tìm cái thiếu trong dãy" nhưng mỗi bài một kỹ thuật: **LC 268** (thiếu đúng một số trong `0..n`) giải bằng **tổng** hoặc **XOR** trong O(n) thời gian, O(1) bộ nhớ; **LC 448** (nhiều số thiếu trong `1..n`, có trùng) giải bằng **đánh dấu âm tại chỉ số** (in-place); **LC 163** (khoảng thiếu trong `[lo, hi]`) giải bằng **một lượt quét giữ số trước đó**. Tất cả kết quả dưới đây đã chạy thật trên JDK 21.

**Làm rõ trước khi code:** mảng đã sắp xếp chưa? Có trùng không? Có được sửa mảng đầu vào không? Phạm vi giá trị là gì? Có thể tràn số không?

**1. LC 268: Missing Number** (mảng `n` số khác nhau trong `0..n`, thiếu đúng một số)

```java
// Cách 1: tổng. Tổng lý thuyết 0..n trừ tổng thực tế.
static int missingSum(int[] a) {
    int n = a.length;
    int s = n * (n + 1) / 2;          // cẩn thận tràn số khi n lớn: dùng long
    for (int x : a) s -= x;
    return s;
}
// Cách 2: XOR. x ^ x = 0 nên các số xuất hiện đủ cặp triệt tiêu, còn lại số thiếu.
static int missingXor(int[] a) {
    int r = a.length;
    for (int i = 0; i < a.length; i++) r ^= i ^ a[i];
    return r;
}
```

Kết quả đã chạy: `[3,0,1]` → **2**, `[9,6,4,2,3,5,7,0,1]` → **8**, `[0,1]` → **2** (số thiếu là `n`). Hai cách đều O(n) thời gian, O(1) bộ nhớ.

- **Bẫy tràn số:** với `n = 100000`, `n*(n+1)/2` tính bằng `int` ra **705082704** (sai), còn dùng `long` ra **5000050000** (đúng). XOR không bị tràn nên an toàn hơn.
- Các cách chậm hơn nhưng nên nhắc: sắp xếp rồi tìm chỗ `a[i] != i` (O(n log n)); `HashSet` (O(n) thời gian, O(n) bộ nhớ). Nêu ra rồi giải thích vì sao chọn cách tối ưu.
- Dãy `1..n` thay vì `0..n`: điều chỉnh tổng thành `n(n+1)/2` với `n = a.length + 1`.

**2. LC 448: Find All Numbers Disappeared in an Array** (mảng `n` số trong `1..n`, **có trùng**, tìm mọi số thiếu)

Ý tưởng: giá trị `v` chỉ tới chỉ số `v-1`. Duyệt mảng, với mỗi giá trị đã thấy thì **đổi dấu phần tử tại chỉ số tương ứng thành âm**. Sau đó chỉ số nào còn **dương** nghĩa là số `i+1` chưa từng xuất hiện.

```java
static List<Integer> disappeared(int[] a) {
    for (int i = 0; i < a.length; i++) {
        int j = Math.abs(a[i]) - 1;        // abs vì phần tử có thể đã bị đổi dấu
        if (a[j] > 0) a[j] = -a[j];        // chỉ đổi dấu một lần
    }
    List<Integer> r = new ArrayList<>();
    for (int i = 0; i < a.length; i++) if (a[i] > 0) r.add(i + 1);
    return r;
}
```

Kết quả đã chạy: `[4,3,2,7,8,2,3,1]` → **[5, 6]**; `[1,1]` → **[2]**. O(n) thời gian, **O(1) bộ nhớ phụ** (không tính danh sách kết quả). Lưu ý: cách này **sửa mảng đầu vào** (có thể khôi phục bằng `Math.abs` sau khi xong); nếu không được sửa thì dùng `boolean[]` hoặc `HashSet` với O(n) bộ nhớ. Bài cùng họ: LC 442 (tìm số trùng), LC 287 (Find the Duplicate Number).

**3. LC 163: Missing Ranges** (mảng đã sắp xếp, khoảng `[lo, hi]`, liệt kê các khoảng bị thiếu)

```java
static List<String> ranges(int[] a, int lo, int hi) {
    List<String> r = new ArrayList<>();
    long prev = (long) lo - 1;                       // dùng long để tránh tràn ở biên
    for (int i = 0; i <= a.length; i++) {
        long cur = i < a.length ? a[i] : (long) hi + 1;   // phần tử "lính canh" ở cuối
        if (cur - prev >= 2) {                        // có khoảng trống giữa prev và cur
            long s = prev + 1, e = cur - 1;
            r.add(s == e ? "" + s : s + "->" + e);
        }
        prev = cur;
    }
    return r;
}
```

Kết quả đã chạy: `[0,1,3,50,75]` với `[0,99]` → **["2", "4->49", "51->74", "76->99"]**. Trường hợp biên đã kiểm: mảng rỗng với `[1,1]` → `["1"]`; `[-1]` với `[-1,-1]` → rỗng; `[2147483647]` với `[0, 2147483647]` → `["0->2147483646"]` (nhờ dùng `long`, nếu dùng `int` thì `hi + 1` tràn). Mẹo "phần tử lính canh `hi+1`" giúp xử lý khoảng cuối trong cùng vòng lặp, không cần `if` riêng. O(n) thời gian, O(1) bộ nhớ.

**4. Cách nói khi phỏng vấn**

- Bắt đầu bằng cách đơn giản (HashSet hoặc sắp xếp), nêu độ phức tạp, rồi cải tiến: "có thể O(1) bộ nhớ nhờ tính chất của dãy".
- Nói rõ **trường hợp biên**: mảng rỗng, số thiếu là `0` hoặc `n`, tràn số, phần tử trùng, mảng đã sắp xếp hay chưa.
- Giải thích **vì sao** XOR hoạt động (`a ^ a = 0`, `a ^ 0 = a`, có tính giao hoán) thay vì chỉ thuộc lòng. Xem thêm [Longest substring](#coding-1) · [Group by range bằng stream](#coding-2) · [Dồn số 0 về cuối](#dsa-move-zeros).

### English

**Short answer:** Three problems in the same "find what is missing" family, each with a different technique: **LC 268** (exactly one number missing from `0..n`) uses the **sum** or **XOR** trick in O(n) time and O(1) space; **LC 448** (several numbers missing from `1..n`, with duplicates) uses **negative marking by index** (in place); **LC 163** (missing ranges within `[lo, hi]`) uses **one pass remembering the previous value**. All results below were actually run on JDK 21.

**Clarify before coding:** is the array sorted? Duplicates? May I modify the input? What is the value range? Can anything overflow?

**1. LC 268: Missing Number** (`n` distinct numbers in `0..n`, exactly one missing)

```java
// Approach 1: sum. Expected sum 0..n minus the actual sum.
static int missingSum(int[] a) {
    int n = a.length;
    int s = n * (n + 1) / 2;          // beware of overflow for large n: use long
    for (int x : a) s -= x;
    return s;
}
// Approach 2: XOR. x ^ x = 0, so paired values cancel and only the missing one remains.
static int missingXor(int[] a) {
    int r = a.length;
    for (int i = 0; i < a.length; i++) r ^= i ^ a[i];
    return r;
}
```

Run results: `[3,0,1]` → **2**, `[9,6,4,2,3,5,7,0,1]` → **8**, `[0,1]` → **2** (the missing number is `n`). Both are O(n) time, O(1) space.

- **Overflow trap:** with `n = 100000`, `n*(n+1)/2` in `int` gives **705082704** (wrong), while `long` gives **5000050000** (correct). XOR cannot overflow, so it is safer.
- Slower alternatives worth mentioning: sort then find where `a[i] != i` (O(n log n)); a `HashSet` (O(n) time, O(n) space). State them, then explain why you pick the optimal one.
- For `1..n` instead of `0..n`: use `n(n+1)/2` with `n = a.length + 1`.

**2. LC 448: Find All Numbers Disappeared in an Array** (`n` numbers in `1..n`, **duplicates allowed**, find every missing number)

Idea: a value `v` points to index `v-1`. Walk the array and for every value seen, **flip the sign of the element at the matching index to negative**. Afterwards any index still **positive** means the number `i+1` never appeared.

```java
static List<Integer> disappeared(int[] a) {
    for (int i = 0; i < a.length; i++) {
        int j = Math.abs(a[i]) - 1;        // abs because the element may already be negated
        if (a[j] > 0) a[j] = -a[j];        // flip only once
    }
    List<Integer> r = new ArrayList<>();
    for (int i = 0; i < a.length; i++) if (a[i] > 0) r.add(i + 1);
    return r;
}
```

Run results: `[4,3,2,7,8,2,3,1]` → **[5, 6]**; `[1,1]` → **[2]**. O(n) time, **O(1) extra space** (not counting the result list). Note: this **mutates the input** (restore it with `Math.abs` afterwards); if mutation is forbidden use a `boolean[]` or `HashSet` with O(n) space. Related: LC 442 (find duplicates), LC 287 (Find the Duplicate Number).

**3. LC 163: Missing Ranges** (sorted array, range `[lo, hi]`, list the missing ranges)

```java
static List<String> ranges(int[] a, int lo, int hi) {
    List<String> r = new ArrayList<>();
    long prev = (long) lo - 1;                       // long avoids overflow at the boundaries
    for (int i = 0; i <= a.length; i++) {
        long cur = i < a.length ? a[i] : (long) hi + 1;   // sentinel element at the end
        if (cur - prev >= 2) {                        // there is a gap between prev and cur
            long s = prev + 1, e = cur - 1;
            r.add(s == e ? "" + s : s + "->" + e);
        }
        prev = cur;
    }
    return r;
}
```

Run result: `[0,1,3,50,75]` with `[0,99]` → **["2", "4->49", "51->74", "76->99"]**. Edge cases checked: an empty array with `[1,1]` → `["1"]`; `[-1]` with `[-1,-1]` → empty; `[2147483647]` with `[0, 2147483647]` → `["0->2147483646"]` (thanks to `long`; with `int`, `hi + 1` overflows). The "sentinel `hi+1`" trick handles the trailing range in the same loop with no extra `if`. O(n) time, O(1) space.

**4. How to talk about it in an interview**

- Start with the simple way (HashSet or sorting), state the complexity, then improve: "O(1) space is possible thanks to the structure of the sequence".
- Name the **edge cases**: empty array, missing number is `0` or `n`, overflow, duplicates, sorted or not.
- Explain **why** XOR works (`a ^ a = 0`, `a ^ 0 = a`, commutative) rather than just memorising it. See also [Longest substring](#coding-1) · [Group by range with streams](#coding-2) · [Move zeros](#dsa-move-zeros).

@@@ fin-reconciliation | Đối soát (reconciliation) giao dịch với ngân hàng/đối tác và thiết kế thanh toán idempotent. / Transaction reconciliation with banks/partners and designing idempotent payments. | arch | reconciliation,payments,idempotency,ledger,fintech,banking | qa | System design
### Tiếng Việt

**Trả lời ngắn:** **Đối soát** là so sánh **sổ của mình** với **sổ của bên kia** (ngân hàng, cổng thanh toán, đối tác) để tìm chênh lệch: **thiếu bên này, thiếu bên kia, hoặc sai số tiền**. Trong hệ thống tiền, đây là **lưới an toàn cuối cùng**: dù đã có idempotency, retry và transaction, vẫn có thể có timeout "không biết đã trừ tiền chưa", nên cần đối soát định kỳ và quy trình xử lý chênh lệch. Phần phân tích dưới đây là kiến thức thiết kế chung, không phải mô tả hệ thống của một ngân hàng cụ thể.

**1. Vì sao cần đối soát dù đã có idempotency**

- **Timeout không rõ kết quả:** gọi ngân hàng bị timeout, ta không biết giao dịch đã thành công chưa. Đánh dấu `PENDING/UNKNOWN`, **không đoán**, rồi **hỏi lại trạng thái** hoặc chờ file đối soát.
- Callback/webhook **mất hoặc đến muộn/lặp**; lỗi phần mềm hoặc cấu hình ở một bên; chênh lệch múi giờ/làm tròn/phí; thao tác thủ công.
- Có yêu cầu tuân thủ và kiểm toán: số liệu phải khớp và giải thích được.

**2. Quy trình**

1. **Nhận dữ liệu bên kia** (file sao kê theo ngày qua SFTP, API báo cáo) và **chuẩn hóa** về cùng định dạng, cùng **múi giờ**, cùng đơn vị tiền (dùng số nguyên đơn vị nhỏ nhất hoặc `BigDecimal`, không `double`).
2. **Khớp theo khóa** (mã tham chiếu giao dịch/`reference`/`idempotency key`), không khớp theo số tiền hay thời gian đơn thuần.
3. **Phân loại kết quả:**
   - Có ở cả hai bên, **cùng số tiền**: khớp.
   - Có ở cả hai bên nhưng **khác số tiền/trạng thái**: sai lệch.
   - Chỉ có bên ta (**thiếu ở ngân hàng**), chỉ có bên họ (**thiếu ở hệ thống ta**).
4. **Xử lý chênh lệch:** tự sửa nếu an toàn (ví dụ giao dịch `PENDING` mà ngân hàng báo thành công thì cập nhật), còn lại đẩy vào **hàng đợi xử lý thủ công** kèm lý do, **không tự ý sửa số dư**; mọi sửa đổi phải là **bút toán điều chỉnh** (không sửa/xóa bút toán cũ), xem [Double-entry ledger](#sd-double-entry).
5. **Báo cáo và cảnh báo:** tỷ lệ khớp, tổng chênh lệch, số giao dịch treo quá hạn.

```sql
-- Khớp hai bảng theo mã tham chiếu và phân loại chênh lệch (đã chạy trên SQLite)
SELECT COALESCE(o.ref, b.ref) AS ref, o.amount AS ours, b.amount AS bank,
       CASE WHEN b.ref IS NULL THEN 'MISSING_AT_BANK'
            WHEN o.amount <> b.amount THEN 'AMOUNT_MISMATCH' END AS status
FROM ours o LEFT JOIN bank b ON o.ref = b.ref
WHERE b.ref IS NULL OR o.amount <> b.amount
UNION ALL
SELECT b.ref, NULL, b.amount, 'MISSING_IN_OURS'
FROM bank b LEFT JOIN ours o ON o.ref = b.ref WHERE o.ref IS NULL;
```

Với dữ liệu mẫu `ours = {A:100, B:200, C:300, D:400}` và `bank = {A:100, B:250, C:300, E:500}`, kết quả là **B: lệch số tiền (200 so với 250)**, **D: thiếu ở ngân hàng**, **E: thiếu ở hệ thống ta**; A và C khớp. Với dữ liệu lớn, chạy theo **lô theo ngày** và **phân vùng** theo ngày giao dịch, tạo index trên `ref`.

**3. Thiết kế thanh toán idempotent (tóm tắt)**

- Client gửi **`Idempotency-Key`**; server lưu `(key, hash request, kết quả)` với **ràng buộc unique**. Gửi lại cùng key trả **kết quả cũ**, không trừ tiền lần hai; cùng key khác nội dung thì từ chối (409/422). Xem [Idempotency](#microservices-5) · [Thiết kế hệ thống thanh toán](#sd-payment-system).
- Ghi giao dịch và sự kiện trong **cùng một transaction** (**Outbox**, xem [Outbox](#microservices-4)); consumer **idempotent** ([Kafka crash và xử lý trùng](#kafka-consumer-crash-idempotent)); quy trình nhiều bước dùng **Saga** ([Saga](#microservices-3)).
- Máy trạng thái rõ ràng (`CREATED → PENDING → SUCCEEDED/FAILED`), chỉ cho chuyển hợp lệ; **không bao giờ retry mù** một lệnh trừ tiền khi chưa biết trạng thái.

**4. Câu trả lời tốt trong phỏng vấn**

"Idempotency và transaction giảm lỗi nhưng không loại bỏ được tình huống timeout mơ hồ, nên mình luôn có đối soát định kỳ theo mã tham chiếu, phân loại thiếu/thừa/lệch số tiền, tự xử lý các trường hợp an toàn, còn lại đưa vào hàng đợi xử lý thủ công với bút toán điều chỉnh, không sửa bút toán cũ." Xem thêm [Design wallet/ledger](#sd-wallet) · [Xử lý tiền trong Go](#go-money).

### English

**Short answer:** **Reconciliation** compares **our books** with **the other party's books** (bank, payment gateway, partner) to find discrepancies: **missing on one side, missing on the other, or wrong amount**. In money systems it is the **last safety net**: even with idempotency, retries and transactions, you can still get a timeout where you "do not know whether the money moved", so you need periodic reconciliation and a process for handling differences. The analysis below is general design knowledge, not a description of any specific bank's system.

**1. Why reconcile even with idempotency**

- **Ambiguous timeouts:** a call to the bank times out and you do not know whether it succeeded. Mark it `PENDING/UNKNOWN`, **do not guess**, then **query the status** or wait for the settlement file.
- Callbacks/webhooks can be **lost, late or duplicated**; software or configuration bugs on either side; time-zone/rounding/fee differences; manual operations.
- Compliance and audit require figures that match and can be explained.

**2. The process**

1. **Ingest the other side's data** (a daily statement file via SFTP, a reporting API) and **normalise** it to the same format, the same **time zone** and the same currency unit (smallest-unit integers or `BigDecimal`, never `double`).
2. **Match by key** (transaction reference/`reference`/`idempotency key`), not merely by amount or time.
3. **Classify the result:**
   - Present on both sides with the **same amount**: matched.
   - Present on both sides but a **different amount/status**: mismatch.
   - Only on our side (**missing at the bank**), only on theirs (**missing in our system**).
4. **Resolve differences:** auto-fix when safe (for example a `PENDING` transaction the bank reports as successful gets updated), otherwise push to a **manual-review queue** with a reason and **never silently edit balances**; every fix must be an **adjusting entry** (never edit/delete old entries), see [Double-entry ledger](#sd-double-entry).
5. **Report and alert:** match rate, total difference, number of transactions stuck beyond a deadline.

```sql
-- Match two tables by reference and classify differences (run on SQLite)
SELECT COALESCE(o.ref, b.ref) AS ref, o.amount AS ours, b.amount AS bank,
       CASE WHEN b.ref IS NULL THEN 'MISSING_AT_BANK'
            WHEN o.amount <> b.amount THEN 'AMOUNT_MISMATCH' END AS status
FROM ours o LEFT JOIN bank b ON o.ref = b.ref
WHERE b.ref IS NULL OR o.amount <> b.amount
UNION ALL
SELECT b.ref, NULL, b.amount, 'MISSING_IN_OURS'
FROM bank b LEFT JOIN ours o ON o.ref = b.ref WHERE o.ref IS NULL;
```

With sample data `ours = {A:100, B:200, C:300, D:400}` and `bank = {A:100, B:250, C:300, E:500}`, the result is **B: amount mismatch (200 vs 250)**, **D: missing at the bank**, **E: missing in our system**; A and C match. For large volumes run **daily batches**, **partition** by transaction date and index `ref`.

**3. Designing idempotent payments (summary)**

- The client sends an **`Idempotency-Key`**; the server stores `(key, request hash, result)` under a **unique constraint**. A repeat with the same key returns the **stored result** with no second charge; the same key with a different body is rejected (409/422). See [Idempotency](#microservices-5) · [Designing a payment system](#sd-payment-system).
- Write the transaction and the event in the **same transaction** (**Outbox**, see [Outbox](#microservices-4)); make consumers **idempotent** ([Kafka crash and duplicates](#kafka-consumer-crash-idempotent)); use **Saga** for multi-step flows ([Saga](#microservices-3)).
- An explicit state machine (`CREATED → PENDING → SUCCEEDED/FAILED`) that only allows valid transitions; **never blindly retry** a debit when its state is unknown.

**4. A good interview answer**

"Idempotency and transactions reduce errors but cannot remove the ambiguous-timeout case, so I always add periodic reconciliation by reference, classify missing/extra/mismatched amounts, auto-resolve the safe cases and send the rest to a manual queue using adjusting entries, never editing old entries." See also [Designing a wallet/ledger](#sd-wallet) · [Handling money in Go](#go-money).

@@@ co-moneyforward | Money Forward Vietnam (Senior Backend) | company | money-forward,fintech,banking,japan,product | guide
Công ty fintech/SaaS của Nhật (Money Forward Inc., niêm yết ở Tokyo), chi nhánh TP.HCM nằm ở Quận 4 và có văn phòng Hà Nội. Tài liệu này tổng hợp từ **kết quả tra cứu ngày 2026-12-01**; thông tin về phỏng vấn chủ yếu là **trải nghiệm rời rạc của ứng viên**, độ tin cậy thấp với vị trí backend ở Việt Nam, nên hãy kiểm tra lại với HR.

### Công ty và sản phẩm

- Chi nhánh nước ngoài đầu tiên của Money Forward, sở hữu 100% bởi công ty mẹ Nhật. Sản phẩm: **Money Forward Cloud** (SaaS back-office cho doanh nghiệp) và **Money Forward ME** (quản lý tài chính cá nhân, thị trường Nhật). Một bài báo của Business Insider Japan mô tả đội Việt Nam đã chuyển từ gia công sang **"development base"** tự chọn công nghệ, phát triển và quản lý sản phẩm.
- Năm 2025 thành lập **AI Department** (khoảng 30 người, 9 AI engineer), định vị "AI-first".
- Quy mô được ghi 151-300 (ITviec, cũ) đến 301-500 (tin tuyển dụng mới). Làm việc hybrid (2 ngày ở văn phòng), chính sách "không OT", đánh giá hiệu suất và lương hai lần một năm (tháng 6 và 12), lương tháng 13.

### Vị trí backend liên quan

- **Java/Kotlin Engineer (Senior/Principal), dự án Banking (TP.HCM):** core banking trên **Mambu** cùng SMBC. Yêu cầu khoảng 5 năm Java/Kotlin + Spring Boot, SQL, Kafka, microservices/thiết kế API, CI/CD, cloud-native, TOEIC 700+. Stack nêu trong tin: Kotlin, Spring Boot, **jOOQ**, **Liquibase**, MySQL, Redis, Kafka (**AWS MSK**), Docker, ECS, GitHub Actions, ArgoCD, SonarCloud. Điểm cộng: tài chính/ngân hàng, **bút toán kép**, dùng công cụ AI.
- **Senior/Principal Backend (Golang/Java):** Senior 5+ năm (3+ năm Go) hoặc 5+ năm Java; tiếng Anh trung cấp; tối ưu hiệu năng, Agile; điểm cộng Docker, ứng dụng B2B.
- **Lương:** không công bố trong tin tuyển dụng (thương lượng).

### Quy trình phỏng vấn (rất rời rạc)

1. **Một bài trên Viblo (vị trí Principal, trung tâm AI, Việt Nam):** 2 vòng, gặp đội/quản lý Việt Nam rồi quản lý bên Nhật. Ít thuật toán và system design, nặng **leadership, câu chuyện hành vi** (văn hóa kiểu "Amazon", tập trung khách hàng), và **giải thích kỹ thuật đơn giản**. HR có dặn chuẩn bị trước các nguyên tắc lãnh đạo.
2. **Glassdoor 12/2025 (Principal Python GenAI, TP.HCM, ~3 tuần), trải nghiệm tiêu cực:** nhiều vòng gồm HR, rồi **thương lượng lương hai lần**, offer cuối thấp hơn offer đầu và thấp hơn nhiều so với kỳ vọng, chức danh/level được đề cập là có thể điều chỉnh; hơn 3 giờ phỏng vấn. Một câu hỏi: xử lý xung đột giữa các thành viên.
3. **Các văn phòng khác (Ấn Độ/Nhật), độ tin cậy thấp cho Việt Nam:** từng có take-home (1 giờ DSA + 4 giờ dựng API server và deploy lên cloud), phỏng vấn kinh nghiệm, live system design (ví dụ thiết kế hệ thống nhắn tin), HR; vòng đầu tiếng Anh khoảng 60 phút về công việc đã làm, một số vòng sau bằng tiếng Nhật; từng thấy bài đánh giá online 4 bài trước khi xét CV. Một tin tuyển Ruby/Go cũ ghi "không cần coding challenge".
4. Ứng viên Việt Nam theo Business Insider Japan hay hỏi về **thử thách kỹ thuật** và **vai trò/trách nhiệm** của vị trí.
5. Không tìm thấy thảo luận về Money Forward trên Reddit hoặc VOZ.

### Đánh giá và lương (tham khảo)

- ITviec: 4.3/5 (29 đánh giá), điểm mạnh văn hóa, đào tạo, hệ thống đánh giá công bằng. Glassdoor (cả tập đoàn, chủ yếu Nhật): 3.9/5. Blind (chỉ 2 đánh giá): văn hóa và WLB cao, **lương thấp (2.5/5)**; một đánh giá Senior SE ghi "tốt về WLB và văn hóa, lương kém".
- Không có dải lương chính thức; số liệu Levels.fyi ít dữ liệu, không đáng tin cho Senior. Vì cả đánh giá Glassdoor 12/2025 và Blind đều chỉ ra lương là điểm yếu, **hãy hỏi HR về level/chức danh và dải lương ngay cuộc gọi đầu**, trước khi đầu tư vào các vòng sau.

### Ưu tiên ôn

**Kỹ thuật (theo stack trong tin tuyển dụng):**

- [ ] Spring Boot và giao dịch: [@Transactional](#spring-3) · [Propagation và isolation](#spring-4) · [Self-invocation](#sp-tx-self-invocation) · [Xử lý exception toàn cục](#sp-global-exception-handling) · [POST có validation và test](#sp-post-user-validation-tests)
- [ ] Kafka (MSK): [Message key](#kafka-11) · [Delivery](#kafka-12) · [DLQ](#kafka-13) · [Consumer crash và idempotent](#kafka-consumer-crash-idempotent) · [Kafka managed](#kafka-managed) · [Outbox](#microservices-4)
- [ ] SQL và MySQL: [Query chậm ở production](#database-13) · [Tối ưu query nghìn dòng](#db-load-thousands-rows) · [SQL top lương, join, NOT IN](#sql-top-salaries-subquery-join) · [Isolation](#pg-isolation)
- [ ] Domain ngân hàng: [Double-entry ledger](#sd-double-entry) · [Design wallet/ledger](#sd-wallet) · [Hệ thống thanh toán](#sd-payment-system) · [Đối soát và thanh toán idempotent](#fin-reconciliation) · [Idempotency](#microservices-5) · [Saga](#microservices-3)
- [ ] Thiết kế API và microservices: [REST maturity và OpenAPI](#api-rest-maturity-openapi) · [Giao tiếp an toàn giữa microservice](#sec-microservice-comms) · [Circuit breaker](#prod-circuit-breaker) · [Distributed tracing](#prod-distributed-tracing)
- [ ] CI/CD và cloud: [Pipeline dự án cũ](#cicd-2) · [Rollout strategies](#cicd-5) · [Helm](#k8s-helm) · [Kiến trúc AWS](#aws-big-picture)
- [ ] Nếu có take-home hoặc coding: [Missing numbers](#dsa-missing-numbers) · [Moving sum](#dsa-moving-sum) · [Anagram](#dsa-anagram-frequency) · [Longest substring](#coding-1)
- [ ] Nếu hỏi về AI (công ty định vị "AI-first"): [Dùng AI tools](#ai-tools-13) · [Quy trình làm việc với AI coding agent](#ai-dev-workflow) · [Migrate code legacy bằng GenAI](#ai-legacy-migration) · [Workflow và agentic](#ai-workflow-vs-agentic)

**Hành vi và giao tiếp (trọng tâm theo các báo cáo):**

- [ ] Chuẩn bị 4-5 câu chuyện theo STAR: xung đột, ownership, tập trung khách hàng, mentoring, thất bại: [Production incident](#behavioral-2) · [Bất đồng với đồng nghiệp](#behavioral-3) · [Mentoring](#behavioral-7) · [Kể về dự án](#behavioral-project-walkthrough)
- [ ] Luyện **giải thích kỹ thuật đơn giản** cho người không chuyên và luyện nói tiếng Anh (tin tuyển dụng yêu cầu TOEIC 700+).
- [ ] Chuẩn bị câu hỏi ngược: vai trò, đội, thử thách kỹ thuật, quy trình thăng tiến, **level và dải lương** (hỏi sớm).

*Lưu ý: toàn bộ thông tin phỏng vấn ở trên là báo cáo của ứng viên, có thể đã cũ hoặc khác với team/văn phòng của bạn.*
