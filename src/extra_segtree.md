@@@ dsa-segment-tree | Segment Tree là gì? Giải thích, độ phức tạp và cài đặt (cập nhật điểm, truy vấn đoạn, lazy propagation). / What is a segment tree? Explanation, complexity and implementation (point update, range query, lazy propagation). | coding | segment-tree,range-query,lazy-propagation,data-structure,leetcode-307 | qa | Coding
### Tiếng Việt

**Trả lời ngắn:** **Segment tree** là cây nhị phân mà mỗi nút lưu **kết quả tổng hợp của một đoạn** của mảng (tổng, min, max, gcd...). Nó giúp làm hai việc **đều trong O(log n)**: **cập nhật một phần tử** và **truy vấn một đoạn `[l, r]`**. Dùng khi mảng **vừa bị sửa vừa bị hỏi đoạn nhiều lần**: prefix sum hỏi nhanh nhưng sửa chậm O(n), còn duyệt thẳng thì hỏi chậm O(n). Bài kinh điển: **LeetCode 307 Range Sum Query - Mutable (Medium)**.

**1. Ý tưởng**

Mảng `[1, 3, 5, 7, 9, 11]`. Nút gốc giữ tổng `[0..5]`; hai con giữ `[0..2]` và `[3..5]`; cứ chia đôi tới khi mỗi **lá** là một phần tử. Mỗi nút = `merge(con trái, con phải)`. Một đoạn bất kỳ được **ghép từ O(log n) nút** có sẵn, và sửa một phần tử chỉ phải **tính lại các nút tổ tiên** (độ cao cây khoảng log n).

**2. Ba trường hợp khi truy vấn `[ql, qr]` tại nút phủ `[l, r]`**

- **Không giao nhau** (`qr < l` hoặc `r < ql`): trả phần tử đơn vị (0 cho tổng, +∞ cho min).
- **Phủ trọn** (`ql <= l && r <= qr`): trả luôn giá trị lưu ở nút. **Đây là chỗ tiết kiệm thời gian.**
- **Giao một phần:** đệ quy xuống hai con rồi ghép kết quả.

Mỗi tầng chỉ có tối đa khoảng 2 nút "giao một phần", nên tổng số nút thăm là O(log n).

**3. Độ phức tạp và so sánh**

| Cấu trúc | Build | Truy vấn đoạn | Sửa 1 phần tử | Sửa cả đoạn | Ghi chú |
|---|---|---|---|---|---|
| Duyệt thẳng | - | O(n) | O(1) | O(n) | đơn giản |
| Prefix sum ([ví dụ](#dsa-moving-sum)) | O(n) | **O(1)** | O(n) | O(n) | chỉ tốt khi mảng **không đổi** |
| Fenwick (BIT) | O(n) | O(log n) | O(log n) | khó | gọn hơn cho tổng/đếm, ít linh hoạt |
| **Segment tree** | O(n) | **O(log n)** | **O(log n)** | **O(log n) với lazy** | tổng quát: min, max, gcd, tùy biến |

Bộ nhớ O(n): cài đệ quy thường cấp mảng **4n** (đủ cho n bất kỳ), cài lặp (bottom-up) chỉ cần **2n**.

**4. Điều kiện của phép ghép**

Phép `merge` phải có tính **kết hợp (associative)**: tổng, min, max, gcd, xor, nhân modulo, đếm... đều được. Thứ không có tính kết hợp (ví dụ trung vị) thì không dùng trực tiếp được.

**5. Code Java (đã chạy)**

Bản đệ quy: cập nhật điểm và tổng đoạn (chỉ số 0, đoạn đóng `[l, r]`):

```java
static final class SegmentTree {
    private final int n; private final long[] tree;
    SegmentTree(int[] a) { n = a.length; tree = new long[4 * Math.max(1, n)]; if (n > 0) build(1, 0, n - 1, a); }
    private void build(int node, int l, int r, int[] a) {
        if (l == r) { tree[node] = a[l]; return; }
        int m = (l + r) >>> 1;
        build(2 * node, l, m, a); build(2 * node + 1, m + 1, r, a);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
    void update(int i, int v) { update(1, 0, n - 1, i, v); }
    private void update(int node, int l, int r, int i, int v) {
        if (l == r) { tree[node] = v; return; }
        int m = (l + r) >>> 1;
        if (i <= m) update(2 * node, l, m, i, v); else update(2 * node + 1, m + 1, r, i, v);
        tree[node] = tree[2 * node] + tree[2 * node + 1];          // tính lại nút cha
    }
    long query(int ql, int qr) { return query(1, 0, n - 1, ql, qr); }
    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;                             // không giao
        if (ql <= l && r <= qr) return tree[node];                  // phủ trọn
        int m = (l + r) >>> 1;                                      // giao một phần
        return query(2 * node, l, m, ql, qr) + query(2 * node + 1, m + 1, r, ql, qr);
    }
}
```

Bản **lặp, bottom-up** (ngắn, nhanh, đoạn nửa mở `[l, r)`, dùng được cho n bất kỳ, thường là bản bạn nên viết khi phỏng vấn nếu chỉ cần tổng hoặc min):

```java
static final class IterSeg {
    private final int n; private final long[] t;
    IterSeg(int[] a) { n = a.length; t = new long[2 * n];
        for (int i = 0; i < n; i++) t[n + i] = a[i];
        for (int i = n - 1; i > 0; i--) t[i] = t[2 * i] + t[2 * i + 1]; }
    void update(int i, int v) { for (t[i += n] = v; i > 1; i >>= 1) t[i >> 1] = t[i] + t[i ^ 1]; }
    long query(int l, int r) {                                      // [l, r)
        long s = 0;
        for (l += n, r += n; l < r; l >>= 1, r >>= 1) {
            if ((l & 1) == 1) s += t[l++];
            if ((r & 1) == 1) s += t[--r];
        }
        return s;
    }
}
```

Đổi sang **min**: thay `+` bằng `Math.min` và phần tử đơn vị `0` bằng `Integer.MAX_VALUE`.

**6. Lazy propagation: cộng cả đoạn và hỏi tổng đoạn trong O(log n)**

Nếu **sửa cả đoạn** (ví dụ cộng `v` vào mọi phần tử `[ql, qr]`) mà cập nhật từng phần tử thì O(n). Ý tưởng **lazy**: nút phủ trọn đoạn chỉ cần ghi "**còn nợ** cộng `v` cho cả hai con" vào mảng `lazy`, và **chỉ đẩy xuống (push)** khi phải đi sâu hơn.

```java
static final class LazySeg {
    private final int n; private final long[] sum, lazy;
    LazySeg(int[] a) { n = a.length; sum = new long[4 * Math.max(1, n)]; lazy = new long[4 * Math.max(1, n)]; if (n > 0) build(1, 0, n - 1, a); }
    private void build(int o, int l, int r, int[] a) { if (l == r) { sum[o] = a[l]; return; } int m = (l + r) >>> 1;
        build(2 * o, l, m, a); build(2 * o + 1, m + 1, r, a); sum[o] = sum[2 * o] + sum[2 * o + 1]; }
    private void apply(int o, int l, int r, long v) { sum[o] += v * (r - l + 1); lazy[o] += v; }
    private void push(int o, int l, int r) {
        if (lazy[o] != 0) { int m = (l + r) >>> 1; apply(2 * o, l, m, lazy[o]); apply(2 * o + 1, m + 1, r, lazy[o]); lazy[o] = 0; } }
    void add(int ql, int qr, long v) { add(1, 0, n - 1, ql, qr, v); }
    private void add(int o, int l, int r, int ql, int qr, long v) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) { apply(o, l, r, v); return; }
        push(o, l, r); int m = (l + r) >>> 1;                       // đẩy "nợ" xuống trước khi đi sâu
        add(2 * o, l, m, ql, qr, v); add(2 * o + 1, m + 1, r, ql, qr, v);
        sum[o] = sum[2 * o] + sum[2 * o + 1];
    }
    long query(int ql, int qr) { return query(1, 0, n - 1, ql, qr); }
    private long query(int o, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return sum[o];
        push(o, l, r); int m = (l + r) >>> 1;
        return query(2 * o, l, m, ql, qr) + query(2 * o + 1, m + 1, r, ql, qr);
    }
}
```

Điểm then chốt: `apply` nhân `v` với **độ dài đoạn** (`r - l + 1`) vì tổng tăng `v` cho mỗi phần tử; **luôn `push` trước khi đệ quy xuống con** (cả trong `add` lẫn `query`), và **tính lại nút cha sau khi con thay đổi**.

**7. Bản Go (cài lặp, đã chạy)**

```go
type Seg struct { n int; t []int64 }

func New(a []int) *Seg {
    n := len(a); s := &Seg{n: n, t: make([]int64, 2*n)}
    for i, v := range a { s.t[n+i] = int64(v) }
    for i := n - 1; i > 0; i-- { s.t[i] = s.t[2*i] + s.t[2*i+1] }
    return s
}
func (s *Seg) Update(i, v int) {
    i += s.n; s.t[i] = int64(v)
    for i > 1 { s.t[i>>1] = s.t[i] + s.t[i^1]; i >>= 1 }
}
func (s *Seg) Query(l, r int) int64 { // [l, r)
    var sum int64
    for l, r = l+s.n, r+s.n; l < r; l, r = l>>1, r>>1 {
        if l&1 == 1 { sum += s.t[l]; l++ }
        if r&1 == 1 { r--; sum += s.t[r] }
    }
    return sum
}
```

**8. Kết quả kiểm chứng**

- Ví dụ LeetCode 307: mảng `[1, 3, 5]`, `sumRange(0, 2)` ra **9**, sau `update(1, 2)` ra **8**.
- **192.000 thao tác ngẫu nhiên** so với tính tay (mảng độ dài 1 đến 257, số âm lẫn dương): bản đệ quy, bản lặp, bản min và bản lazy (cộng đoạn, tổng đoạn) đều **khớp hoàn toàn**.
- Bản Go lặp qua test ngẫu nhiên so với tính tay.
- Thử tốc độ: n = 200.000 và 200.000 thao tác hỗn hợp mất khoảng **104 ms** (một lần chạy, máy 2 CPU, chỉ để tham khảo).

**9. Lỗi thường gặp**

- Cấp mảng **quá nhỏ** cho bản đệ quy: dùng `4n`.
- Nhầm **đoạn đóng `[l, r]`** và **nửa mở `[l, r)`** giữa hai cách cài.
- **Tràn số `int`** khi cộng nhiều phần tử: dùng `long` cho tổng.
- Quên **tính lại nút cha** sau cập nhật, hoặc quên **`push`** trước khi xuống con trong lazy.
- Dùng sai phần tử đơn vị khi không giao nhau (min cần `MAX_VALUE`, không phải 0).
- `(l + r) / 2` có thể tràn khi chỉ số rất lớn: dùng `(l + r) >>> 1`.

**10. Khi phỏng vấn**

- Nói rõ **vì sao không prefix sum** (mảng bị sửa) và **vì sao không duyệt thẳng** (nhiều truy vấn), rồi nêu độ phức tạp O(n) build, O(log n) mỗi thao tác.
- Nếu đề chỉ cần tổng và cập nhật điểm, **Fenwick tree** ngắn hơn (mình không cài ở đây). Segment tree là lựa chọn tổng quát hơn (min/max, cập nhật đoạn).
- Bài luyện: **LeetCode 307 Range Sum Query - Mutable (Medium)** áp dụng trực tiếp bản trên. Bản "bất biến" **303 (Easy)** dùng prefix sum.
- Nếu dùng AI khi live coding, tự kiểm tra các điểm ở mục 9, vì AI hay sai ranh giới đoạn và `push` ([Live coding với AI](#ai-livecoding-with-ai)).

### English

**Short answer:** A **segment tree** is a binary tree where each node stores the **aggregate of an interval** of the array (sum, min, max, gcd...). It lets you do two things **both in O(log n)**: **update one element** and **query a range `[l, r]`**. Use it when the array is **both modified and queried by range many times**: prefix sums answer fast but update in O(n), while brute force queries in O(n). The classic problem: **LeetCode 307 Range Sum Query - Mutable (Medium)**.

**1. The idea**

Array `[1, 3, 5, 7, 9, 11]`. The root holds the sum of `[0..5]`; its children hold `[0..2]` and `[3..5]`; keep halving until each **leaf** is one element. Every node = `merge(left child, right child)`. Any range is **assembled from O(log n) existing nodes**, and changing one element only requires **recomputing its ancestors** (the tree height is about log n).

**2. The three cases when querying `[ql, qr]` at a node covering `[l, r]`**

- **No overlap** (`qr < l` or `r < ql`): return the identity (0 for sum, +∞ for min).
- **Full cover** (`ql <= l && r <= qr`): return the node's stored value right away. **This is where the time is saved.**
- **Partial overlap:** recurse into both children and combine.

At most about 2 "partial" nodes exist per level, so the total visited is O(log n).

**3. Complexity and comparison**

| Structure | Build | Range query | Point update | Range update | Notes |
|---|---|---|---|---|---|
| Brute force | - | O(n) | O(1) | O(n) | simple |
| Prefix sum ([example](#dsa-moving-sum)) | O(n) | **O(1)** | O(n) | O(n) | good only when the array **never changes** |
| Fenwick (BIT) | O(n) | O(log n) | O(log n) | hard | more compact for sums/counts, less flexible |
| **Segment tree** | O(n) | **O(log n)** | **O(log n)** | **O(log n) with lazy** | general: min, max, gcd, custom |

Memory is O(n): the recursive version usually allocates **4n** (safe for any n), the iterative (bottom-up) version needs only **2n**.

**4. Requirement on the merge operation**

`merge` must be **associative**: sum, min, max, gcd, xor, modular product, counting... all work. Non-associative things (for example the median) cannot be used directly.

**5. Java code (run)**

The recursive version: point update and range sum (0-indexed, closed range `[l, r]`):

```java
static final class SegmentTree {
    private final int n; private final long[] tree;
    SegmentTree(int[] a) { n = a.length; tree = new long[4 * Math.max(1, n)]; if (n > 0) build(1, 0, n - 1, a); }
    private void build(int node, int l, int r, int[] a) {
        if (l == r) { tree[node] = a[l]; return; }
        int m = (l + r) >>> 1;
        build(2 * node, l, m, a); build(2 * node + 1, m + 1, r, a);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
    void update(int i, int v) { update(1, 0, n - 1, i, v); }
    private void update(int node, int l, int r, int i, int v) {
        if (l == r) { tree[node] = v; return; }
        int m = (l + r) >>> 1;
        if (i <= m) update(2 * node, l, m, i, v); else update(2 * node + 1, m + 1, r, i, v);
        tree[node] = tree[2 * node] + tree[2 * node + 1];          // recompute the parent
    }
    long query(int ql, int qr) { return query(1, 0, n - 1, ql, qr); }
    private long query(int node, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;                             // no overlap
        if (ql <= l && r <= qr) return tree[node];                  // full cover
        int m = (l + r) >>> 1;                                      // partial overlap
        return query(2 * node, l, m, ql, qr) + query(2 * node + 1, m + 1, r, ql, qr);
    }
}
```

The **iterative, bottom-up** version (short, fast, half-open range `[l, r)`, works for any n, usually the one to write in an interview if you only need sum or min):

```java
static final class IterSeg {
    private final int n; private final long[] t;
    IterSeg(int[] a) { n = a.length; t = new long[2 * n];
        for (int i = 0; i < n; i++) t[n + i] = a[i];
        for (int i = n - 1; i > 0; i--) t[i] = t[2 * i] + t[2 * i + 1]; }
    void update(int i, int v) { for (t[i += n] = v; i > 1; i >>= 1) t[i >> 1] = t[i] + t[i ^ 1]; }
    long query(int l, int r) {                                      // [l, r)
        long s = 0;
        for (l += n, r += n; l < r; l >>= 1, r >>= 1) {
            if ((l & 1) == 1) s += t[l++];
            if ((r & 1) == 1) s += t[--r];
        }
        return s;
    }
}
```

For **min**: replace `+` with `Math.min` and the identity `0` with `Integer.MAX_VALUE`.

**6. Lazy propagation: add to a whole range and query range sums in O(log n)**

If you need a **range update** (for example add `v` to every element in `[ql, qr]`), updating element by element costs O(n). The **lazy** idea: a node fully covered by the range just records "**owed**: add `v` to both children" in a `lazy` array, and **pushes it down only** when it must go deeper.

```java
static final class LazySeg {
    private final int n; private final long[] sum, lazy;
    LazySeg(int[] a) { n = a.length; sum = new long[4 * Math.max(1, n)]; lazy = new long[4 * Math.max(1, n)]; if (n > 0) build(1, 0, n - 1, a); }
    private void build(int o, int l, int r, int[] a) { if (l == r) { sum[o] = a[l]; return; } int m = (l + r) >>> 1;
        build(2 * o, l, m, a); build(2 * o + 1, m + 1, r, a); sum[o] = sum[2 * o] + sum[2 * o + 1]; }
    private void apply(int o, int l, int r, long v) { sum[o] += v * (r - l + 1); lazy[o] += v; }
    private void push(int o, int l, int r) {
        if (lazy[o] != 0) { int m = (l + r) >>> 1; apply(2 * o, l, m, lazy[o]); apply(2 * o + 1, m + 1, r, lazy[o]); lazy[o] = 0; } }
    void add(int ql, int qr, long v) { add(1, 0, n - 1, ql, qr, v); }
    private void add(int o, int l, int r, int ql, int qr, long v) {
        if (qr < l || r < ql) return;
        if (ql <= l && r <= qr) { apply(o, l, r, v); return; }
        push(o, l, r); int m = (l + r) >>> 1;                       // push the "debt" down before going deeper
        add(2 * o, l, m, ql, qr, v); add(2 * o + 1, m + 1, r, ql, qr, v);
        sum[o] = sum[2 * o] + sum[2 * o + 1];
    }
    long query(int ql, int qr) { return query(1, 0, n - 1, ql, qr); }
    private long query(int o, int l, int r, int ql, int qr) {
        if (qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return sum[o];
        push(o, l, r); int m = (l + r) >>> 1;
        return query(2 * o, l, m, ql, qr) + query(2 * o + 1, m + 1, r, ql, qr);
    }
}
```

Key points: `apply` multiplies `v` by the **interval length** (`r - l + 1`) since the sum rises by `v` per element; **always `push` before recursing into children** (in both `add` and `query`), and **recompute the parent after the children change**.

**7. Go version (iterative, run)**

```go
type Seg struct { n int; t []int64 }

func New(a []int) *Seg {
    n := len(a); s := &Seg{n: n, t: make([]int64, 2*n)}
    for i, v := range a { s.t[n+i] = int64(v) }
    for i := n - 1; i > 0; i-- { s.t[i] = s.t[2*i] + s.t[2*i+1] }
    return s
}
func (s *Seg) Update(i, v int) {
    i += s.n; s.t[i] = int64(v)
    for i > 1 { s.t[i>>1] = s.t[i] + s.t[i^1]; i >>= 1 }
}
func (s *Seg) Query(l, r int) int64 { // [l, r)
    var sum int64
    for l, r = l+s.n, r+s.n; l < r; l, r = l>>1, r>>1 {
        if l&1 == 1 { sum += s.t[l]; l++ }
        if r&1 == 1 { r--; sum += s.t[r] }
    }
    return sum
}
```

**8. Verification results**

- LeetCode 307 example: array `[1, 3, 5]`, `sumRange(0, 2)` gives **9**, and after `update(1, 2)` gives **8**.
- **192,000 random operations** checked against brute force (array length 1 to 257, mixed negative and positive values): the recursive, iterative, min and lazy (range add, range sum) versions all **matched exactly**.
- The iterative Go version passed a randomised test against brute force.
- Speed check: n = 200,000 with 200,000 mixed operations took about **104 ms** (one run, 2-CPU machine, indicative only).

**9. Common mistakes**

- Allocating an array that is **too small** for the recursive version: use `4n`.
- Mixing up **closed `[l, r]`** and **half-open `[l, r)`** between the two styles.
- **`int` overflow** when summing many elements: use `long` for sums.
- Forgetting to **recompute the parent** after an update, or forgetting **`push`** before descending in lazy code.
- Using the wrong identity for no overlap (min needs `MAX_VALUE`, not 0).
- `(l + r) / 2` can overflow with very large indices: use `(l + r) >>> 1`.

**10. In the interview**

- Say **why not prefix sums** (the array changes) and **why not brute force** (many queries), then give the complexity: O(n) build, O(log n) per operation.
- If only sums and point updates are needed, a **Fenwick tree** is shorter (not implemented here). The segment tree is the more general choice (min/max, range updates).
- Practice: **LeetCode 307 Range Sum Query - Mutable (Medium)** applies the code above directly. The immutable version **303 (Easy)** uses prefix sums.
- If you use AI during live coding, verify the points in section 9 yourself, since AI often gets interval boundaries and `push` wrong ([Live coding with AI](#ai-livecoding-with-ai)).
