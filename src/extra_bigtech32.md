@@@ co-bigtech-32 | 32 câu DSA và system design cho vòng phỏng vấn Big Tech (Google, Meta, Amazon, Microsoft, Uber) | company | big-tech,dsa,system-design,google,meta,amazon,ai-interview | guide
### Tiếng Việt

**Nguồn:** một bài đăng trên LinkedIn liệt kê 32 câu luyện cho vòng phỏng vấn software engineer ở Google, Meta, Amazon, Microsoft và Uber. Bài đăng cho rằng DSA và system design chiếm 60–80% số vòng. **Các con số phần trăm này không có nguồn và mình chưa kiểm chứng được.** Hãy coi đó là ý chính "DSA và design là phần lớn", không phải số liệu chính xác.

**Thay đổi năm 2026 (đã đối chiếu với các trang hướng dẫn phỏng vấn):**
- **Meta:** từ tháng 10/2025, một trong hai vòng coding onsite được thay bằng vòng 60 phút có trợ lý AI trong CoderPad, làm việc trên một codebase có sẵn. Vòng coding còn lại vẫn không dùng AI.
- **Google:** từ tháng 5/2026 thử nghiệm vòng "code comprehension": đọc, debug và tối ưu một codebase lạ với Gemini hỗ trợ, cho một số vị trí junior và mid-level ở Mỹ. Google vẫn gọi đây là thử nghiệm, nên hỏi recruiter từng vòng có được dùng AI không.
- Ý chung: kỹ năng **đọc và kiểm chứng code người khác (hoặc AI) viết** giờ được chấm điểm trực tiếp. Phần luyện review code trong KB dùng được cho các vòng này.

**Lời khuyên của bài đăng, và mình đồng ý:** tự giải 16 bài DSA không dùng AI trước, để biết cần kiểm tra gì khi AI viết code cho bạn.

**Cách dùng trang này:** bạn chỉ luyện LeetCode Easy và Medium, nên 5 bài Hard (LFU, Median from Data Stream, Word Ladder, Merge K Sorted Lists, Serialize Tree) được đánh dấu bỏ qua. Trapping Rain Water là Hard nhưng KB đã có bài từ trước.

**DSA (16 câu)**

| # | Bài | Mức | Bài trong KB |
|---|---|---|---|
| 1 | LRU cache / LFU cache | Medium / Hard | [LRU](#dsa-lru); LFU bỏ qua |
| 2 | Median from a data stream | Hard | bỏ qua |
| 3 | Word Ladder | Hard | bỏ qua |
| 4 | Merge K sorted lists | Hard | bỏ qua |
| 5 | Phát hiện chu trình trong đồ thị có hướng | Medium | [Course Schedule](#dsa-course-schedule) |
| 6 | Maximum subarray (Kadane) | Medium | [Kadane và biến thể](#dsa-kadane) |
| 7 | Kth largest element in a stream | Easy | [Kth largest trong stream](#dsa-kth-largest-stream) |
| 8 | Task Scheduler | Medium | [Task Scheduler](#dsa-task-scheduler) |
| 9 | Two Sum và biến thể (k-sum) | Easy/Medium | [Two Sum](#coding-3) · [Biến thể và k-sum](#dsa-two-sum-variants) |
| 10 | Binary search on the answer | Medium | [Binary search trên đáp án](#dsa-binary-search-answer) |
| 11 | Longest increasing subsequence | Medium | [LIS](#dsa-lis) |
| 12 | Copy list with random pointer | Medium | [Copy random list](#dsa-copy-random-list) |
| 13 | Serialize / deserialize binary tree | Hard | bỏ qua |
| 14 | Trapping rain water | Hard | [Trapping Rain Water](#dsa-rain-water) |
| 15 | Top K frequent elements | Medium | [Top K](#dsa-top-k) · [Top K từ](#dsa-top-k-words) |
| 16 | Word Break | Medium | [Word Break](#dsa-word-break) |

**System design (16 câu)**

| # | Bài | Bài trong KB |
|---|---|---|
| 17 | API rate limiter | [Rate limiter (Q18)](#system-design-18) · [LLD rate limiter](#lld-rate-limiter) · [Bản tối ưu](#lld-rate-limiter-optimize) |
| 18 | Đặt vé, chọn ghế (BookMyShow) | [Seat booking](#sd-seat-booking) |
| 19 | Distributed cache | [Distributed cache](#sd-distributed-cache) |
| 20 | Leaderboard thời gian thực | [Leaderboard](#sd-leaderboard) |
| 21 | Payment system | [Payment system](#sd-payment-system) · [Wallet](#sd-wallet) |
| 22 | Flash sale | [Flash sale](#sd-flash-sale) |
| 23 | Distributed job scheduler | [Job scheduler](#sd-job-scheduler) |
| 24 | News feed | [News feed](#sd-news-feed) |
| 25 | Food delivery | [Food delivery](#sd-food-delivery) |
| 26 | Notification system | [Notification](#sd-notification) |
| 27 | URL shortener | [URL shortener (Q17)](#system-design-17) |
| 28 | Ride hailing | [Ride hailing](#sd-ride-matching) |
| 29 | Chat app | [Chat](#sd-chat) |
| 30 | Web crawler | [Web crawler](#sd-web-crawler) |
| 31 | Ad click aggregation | [Ad click aggregation](#sd-ad-click-aggregation) |
| 32 | Nearby search | [Nearby search](#sd-nearby-search) |

**Khung trả lời system design dùng chung cho mọi bài:** làm rõ yêu cầu chức năng và phi chức năng, ước lượng tải ([Ước lượng](#sd-estimation)), API, mô hình dữ liệu, kiến trúc tổng thể, rồi đi sâu vào 2–3 điểm khó, và kết bằng các đánh đổi ([Checklist](#sd-checklist)).

**Lộ trình gợi ý (2 tuần):** mỗi ngày 1 bài DSA (tự giải, bấm giờ 25 phút, rồi mới đọc bài) và 1 bài system design (tự vẽ trong 35 phút trước khi đọc). Bắt đầu với những bài gần kinh nghiệm của bạn: notification, job scheduler, distributed cache, rate limiter.

### English

**Source:** a LinkedIn post listing 32 practice questions for software engineer loops at Google, Meta, Amazon, Microsoft and Uber. It claims DSA and system design make up 60–80% of rounds. **Those percentages have no source and could not be verified.** Treat them as "DSA and design are most of it", not as exact figures.

**What changed in 2026 (checked against interview-prep sources):**
- **Meta:** since October 2025, one of the two onsite coding rounds is replaced by a 60-minute round with an AI assistant in CoderPad, working on an existing codebase. The other coding round remains AI-free.
- **Google:** since May 2026, piloting a "code comprehension" round: read, debug and optimise an unfamiliar codebase with Gemini, for some junior and mid-level US roles. Google still calls it a pilot, so ask the recruiter which rounds allow AI.
- The common thread: **reading and verifying code someone else, or an AI, wrote** is now graded directly. The KB's code-review practice applies to these rounds.

**The post's advice, which holds:** solve the 16 DSA questions without AI first, so you know what to check when an AI writes the code.

**How to use this page:** you practise LeetCode Easy and Medium only, so the 5 Hard problems (LFU, Median from Data Stream, Word Ladder, Merge K Sorted Lists, Serialize Tree) are marked as skipped. Trapping Rain Water is Hard but the KB already had an article.

**DSA (16 questions)**

| # | Problem | Level | KB article |
|---|---|---|---|
| 1 | LRU cache / LFU cache | Medium / Hard | [LRU](#dsa-lru); LFU skipped |
| 2 | Median from a data stream | Hard | skipped |
| 3 | Word Ladder | Hard | skipped |
| 4 | Merge K sorted lists | Hard | skipped |
| 5 | Detect a cycle in a directed graph | Medium | [Course Schedule](#dsa-course-schedule) |
| 6 | Maximum subarray (Kadane) | Medium | [Kadane and variants](#dsa-kadane) |
| 7 | Kth largest element in a stream | Easy | [Kth largest in a stream](#dsa-kth-largest-stream) |
| 8 | Task Scheduler | Medium | [Task Scheduler](#dsa-task-scheduler) |
| 9 | Two Sum variations (k-sum) | Easy/Medium | [Two Sum](#coding-3) · [Variants and k-sum](#dsa-two-sum-variants) |
| 10 | Binary search on the answer | Medium | [Binary search on the answer](#dsa-binary-search-answer) |
| 11 | Longest increasing subsequence | Medium | [LIS](#dsa-lis) |
| 12 | Copy list with random pointer | Medium | [Copy random list](#dsa-copy-random-list) |
| 13 | Serialize / deserialize binary tree | Hard | skipped |
| 14 | Trapping rain water | Hard | [Trapping Rain Water](#dsa-rain-water) |
| 15 | Top K frequent elements | Medium | [Top K](#dsa-top-k) · [Top K words](#dsa-top-k-words) |
| 16 | Word Break | Medium | [Word Break](#dsa-word-break) |

**System design (16 questions)**

| # | Problem | KB article |
|---|---|---|
| 17 | API rate limiter | [Rate limiter (Q18)](#system-design-18) · [LLD rate limiter](#lld-rate-limiter) · [Optimised](#lld-rate-limiter-optimize) |
| 18 | Seat booking (BookMyShow) | [Seat booking](#sd-seat-booking) |
| 19 | Distributed cache | [Distributed cache](#sd-distributed-cache) |
| 20 | Real-time leaderboard | [Leaderboard](#sd-leaderboard) |
| 21 | Payment system | [Payment system](#sd-payment-system) · [Wallet](#sd-wallet) |
| 22 | Flash sale | [Flash sale](#sd-flash-sale) |
| 23 | Distributed job scheduler | [Job scheduler](#sd-job-scheduler) |
| 24 | News feed | [News feed](#sd-news-feed) |
| 25 | Food delivery | [Food delivery](#sd-food-delivery) |
| 26 | Notification system | [Notification](#sd-notification) |
| 27 | URL shortener | [URL shortener (Q17)](#system-design-17) |
| 28 | Ride hailing | [Ride hailing](#sd-ride-matching) |
| 29 | Chat app | [Chat](#sd-chat) |
| 30 | Web crawler | [Web crawler](#sd-web-crawler) |
| 31 | Ad click aggregation | [Ad click aggregation](#sd-ad-click-aggregation) |
| 32 | Nearby search | [Nearby search](#sd-nearby-search) |

**A shared frame for every system design answer:** clarify functional and non-functional requirements, estimate load ([Estimation](#sd-estimation)), define the API and data model, draw the overall architecture, go deep on 2–3 hard parts, and close with trade-offs ([Checklist](#sd-checklist)).

**Suggested plan (2 weeks):** each day one DSA problem (solve it yourself in 25 minutes, then read the article) and one system design (sketch it yourself in 35 minutes before reading). Start with the ones closest to your experience: notification, job scheduler, distributed cache, rate limiter.

@@@ dsa-kadane | Maximum subarray (Kadane) và các biến thể: lấy vị trí, mảng vòng. / Maximum subarray (Kadane) and its variants: indices and the circular array. | coding | dsa,dp,array,kadane,big-tech | qa | DSA
### Tiếng Việt

**Đề (LeetCode 53, Medium):** cho mảng số nguyên có cả số âm, tìm tổng lớn nhất của một đoạn con liên tiếp, đoạn con không rỗng.

**Ý tưởng:** đi từ trái sang phải. Tại mỗi vị trí chỉ có hai lựa chọn: **nối tiếp** đoạn đang có, hoặc **bắt đầu lại** từ phần tử này. Bắt đầu lại khi tổng đang có đã âm, vì một tổng âm chỉ kéo đoạn phía sau xuống.

**Ví dụ đời thường:** bạn đi bộ nhặt tiền trên đường, có chỗ được tiền, có chỗ phải trả phí. Nếu tới một lúc túi đang âm, tốt hơn là "coi như bắt đầu lại" từ điểm tiếp theo.

```java
static int maxSubArray(int[] a) {
    int best = a[0], cur = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);   // nối tiếp hay bắt đầu lại
        best = Math.max(best, cur);
    }
    return best;
}
```

**Độ phức tạp:** O(n) thời gian, O(1) bộ nhớ. Brute force thử mọi đoạn là O(n²).

**Biến thể 1: trả về cả vị trí đoạn con**
```java
static int[] maxSubArrayRange(int[] a) {          // {sum, from, to}
    int best = a[0], cur = a[0], start = 0, bs = 0, be = 0;
    for (int i = 1; i < a.length; i++) {
        if (cur < 0) { cur = a[i]; start = i; } else cur += a[i];
        if (cur > best) { best = cur; bs = start; be = i; }
    }
    return new int[]{best, bs, be};
}
```

**Biến thể 2: mảng vòng (LeetCode 918, Medium).** Đoạn lớn nhất hoặc nằm gọn bên trong mảng (Kadane thường), hoặc "quấn" qua hai đầu. Trường hợp quấn bằng tổng cả mảng trừ đi đoạn con **nhỏ nhất**. Bẫy: nếu mọi phần tử đều âm, "tổng trừ đoạn nhỏ nhất" bằng 0, tức đoạn rỗng, và không hợp lệ. Khi đó trả về Kadane thường.
```java
static int maxCircular(int[] a) {
    int total = 0, curMax = 0, curMin = 0, best = Integer.MIN_VALUE, worst = Integer.MAX_VALUE;
    for (int x : a) {
        curMax = Math.max(curMax + x, x); best = Math.max(best, curMax);
        curMin = Math.min(curMin + x, x); worst = Math.min(worst, curMin);
        total += x;
    }
    return best < 0 ? best : Math.max(best, total - worst);
}
```

**Biến thể 3 (để nói thêm):** tích lớn nhất (LeetCode 152) phải giữ cả **max và min** tại mỗi bước, vì nhân với số âm làm min thành max.

**Bẫy hay gặp:** khởi tạo `best = 0` làm sai khi mọi phần tử đều âm (đáp án phải là số âm lớn nhất, không phải 0).

Đã chạy trên Java 8: so với brute force trên 3.000 mảng ngẫu nhiên (có số âm) cho cả ba hàm, không sai lần nào; ví dụ `[-2,1,-3,4,-1,2,1,-5,4]` ra 6.

### English

**Problem (LeetCode 53, Medium):** given an integer array with negative numbers, find the largest sum of a non-empty contiguous subarray.

**Idea:** scan left to right. At each position there are only two choices: **extend** the current run, or **restart** at this element. Restart when the running sum is negative, because a negative prefix only drags down whatever follows.

**Everyday example:** walking down a street picking up coins, with some spots charging a toll. If your pocket goes negative, you are better off "starting over" from the next spot.

```java
static int maxSubArray(int[] a) {
    int best = a[0], cur = a[0];
    for (int i = 1; i < a.length; i++) {
        cur = Math.max(a[i], cur + a[i]);   // extend or restart
        best = Math.max(best, cur);
    }
    return best;
}
```

**Complexity:** O(n) time, O(1) space. Brute force over all subarrays is O(n²).

**Variant 1: also return the subarray's bounds**
```java
static int[] maxSubArrayRange(int[] a) {          // {sum, from, to}
    int best = a[0], cur = a[0], start = 0, bs = 0, be = 0;
    for (int i = 1; i < a.length; i++) {
        if (cur < 0) { cur = a[i]; start = i; } else cur += a[i];
        if (cur > best) { best = cur; bs = start; be = i; }
    }
    return new int[]{best, bs, be};
}
```

**Variant 2: circular array (LeetCode 918, Medium).** The best subarray either lies inside the array (plain Kadane) or wraps around both ends. The wrapping case equals the total minus the **minimum** subarray. Trap: if every element is negative, "total minus minimum" is 0, an empty subarray, which is invalid. Then return plain Kadane.
```java
static int maxCircular(int[] a) {
    int total = 0, curMax = 0, curMin = 0, best = Integer.MIN_VALUE, worst = Integer.MAX_VALUE;
    for (int x : a) {
        curMax = Math.max(curMax + x, x); best = Math.max(best, curMax);
        curMin = Math.min(curMin + x, x); worst = Math.min(worst, curMin);
        total += x;
    }
    return best < 0 ? best : Math.max(best, total - worst);
}
```

**Variant 3 (worth mentioning):** maximum product (LeetCode 152) must track both **max and min** at each step, because multiplying by a negative turns the minimum into the maximum.

**Common trap:** initialising `best = 0` is wrong when all elements are negative (the answer is the largest negative number, not 0).

Run on Java 8: compared with brute force on 3,000 random arrays (including negatives) for all three functions, with no mismatch; `[-2,1,-3,4,-1,2,1,-5,4]` gives 6.

@@@ dsa-kth-largest-stream | Kth largest element in a stream: giữ min-heap kích thước k. / Kth largest element in a stream: keep a min-heap of size k. | coding | dsa,heap,priority-queue,stream,big-tech | qa | DSA
### Tiếng Việt

**Đề (LeetCode 703, Easy):** dữ liệu đến dần từng số. Sau mỗi lần thêm, trả về số lớn thứ k trong tất cả các số đã thấy.

**Ý tưởng:** chỉ cần giữ **k số lớn nhất**, trong một **min-heap kích thước k**. Đỉnh heap là số nhỏ nhất trong k số lớn nhất, tức chính là số lớn thứ k. Số mới nhỏ hơn đỉnh thì không bao giờ là đáp án nữa.

**Ví dụ đời thường:** đội tuyển chỉ có k suất. Ai mới tới mà giỏi hơn người yếu nhất trong đội thì thay vào; người yếu nhất trong đội luôn là "người đứng thứ k".

```java
static final class KthLargest {
    private final int k;
    private final PriorityQueue<Integer> heap = new PriorityQueue<>();   // min-heap

    KthLargest(int k, int[] nums) {
        this.k = k;
        for (int x : nums) add(x);
    }

    int add(int val) {
        heap.offer(val);
        if (heap.size() > k) heap.poll();     // bỏ số nhỏ nhất
        return heap.peek();
    }
}
```

**Độ phức tạp:** mỗi lần `add` là O(log k); bộ nhớ O(k), không phụ thuộc vào độ dài stream. Sắp xếp lại toàn bộ mỗi lần là O(n log n).

**Câu hỏi nối tiếp hay gặp:**
- *Nếu chỉ cần một lần cho một mảng cố định (LeetCode 215)?* Heap vẫn được với O(n log k); Quickselect cho O(n) trung bình nhưng O(n²) xấu nhất.
- *Top k lớn nhất của dữ liệu rất lớn trên nhiều máy?* Mỗi máy giữ top k của mình, rồi gộp các top k lại. Đây cũng là ý tưởng của [Leaderboard](#sd-leaderboard).
- *Dùng max-heap được không?* Được nhưng tốn O(n) bộ nhớ và phải lấy ra k lần. Min-heap kích thước k mới là lời giải đúng cho stream.

**Bẫy:** `PriorityQueue` trong Java mặc định là **min-heap**; muốn max-heap phải truyền `Collections.reverseOrder()`.

Đã chạy trên Java 8: so với sắp xếp lại toàn bộ sau mỗi lần thêm trên 3.000 dãy ngẫu nhiên, không sai lần nào; ví dụ của đề (k=3, `[4,5,8,2]`, thêm `3,5,10,9,4`) ra `4,5,5,8,8`.

### English

**Problem (LeetCode 703, Easy):** numbers arrive one at a time. After each insertion, return the k-th largest of all numbers seen so far.

**Idea:** you only need the **k largest numbers**, kept in a **min-heap of size k**. The top of the heap is the smallest of the k largest, which is exactly the k-th largest. A new number smaller than the top can never become the answer.

**Everyday example:** a team has k places. A newcomer better than the weakest member replaces them; the weakest member of the team is always "number k".

```java
static final class KthLargest {
    private final int k;
    private final PriorityQueue<Integer> heap = new PriorityQueue<>();   // min-heap

    KthLargest(int k, int[] nums) {
        this.k = k;
        for (int x : nums) add(x);
    }

    int add(int val) {
        heap.offer(val);
        if (heap.size() > k) heap.poll();     // drop the smallest
        return heap.peek();
    }
}
```

**Complexity:** each `add` is O(log k); memory O(k), independent of the stream's length. Re-sorting everything each time is O(n log n).

**Common follow-ups:**
- *Only once, for a fixed array (LeetCode 215)?* A heap still works in O(n log k); Quickselect gives O(n) on average but O(n²) in the worst case.
- *Top k of huge data across many machines?* Each machine keeps its own top k, then merge them. That is also the idea behind [Leaderboard](#sd-leaderboard).
- *Could you use a max-heap?* Yes, but it costs O(n) memory and k pops. The size-k min-heap is the right answer for a stream.

**Trap:** Java's `PriorityQueue` is a **min-heap** by default; a max-heap needs `Collections.reverseOrder()`.

Run on Java 8: compared with re-sorting after every insertion on 3,000 random sequences, with no mismatch; the problem's example (k=3, `[4,5,8,2]`, then `3,5,10,9,4`) gives `4,5,5,8,8`.

@@@ dsa-task-scheduler | Task Scheduler: xếp lịch tác vụ có thời gian nghỉ, bằng công thức và bằng heap. / Task Scheduler: scheduling tasks with a cooldown, by formula and with a heap. | coding | dsa,greedy,heap,big-tech | qa | DSA
### Tiếng Việt

**Đề (LeetCode 621, Medium):** có danh sách tác vụ, mỗi tác vụ là một chữ cái, mỗi tác vụ chạy 1 đơn vị thời gian. Hai tác vụ **cùng loại** phải cách nhau ít nhất `n` đơn vị (được phép để CPU rảnh). Tìm tổng thời gian nhỏ nhất.

**Ý tưởng tham lam:** loại tác vụ **xuất hiện nhiều nhất** quyết định độ dài lịch. Đặt nó vào các "khung" cách nhau `n`, rồi lấp chỗ trống bằng các loại khác.

**Ví dụ:** `AAABBB`, `n = 2`. Lịch: `A B _ A B _ A B` → 8.

**Cách 1: công thức, O(n).**
- `max` = số lần xuất hiện nhiều nhất; `countMax` = số loại có đúng `max` lần.
- Có `max - 1` khung đầy, mỗi khung dài `n + 1`, cộng khung cuối chỉ chứa các loại có `countMax`.
- Nếu tác vụ nhiều đến mức lấp kín mọi chỗ trống thì không cần nghỉ, đáp án là số tác vụ.

```java
static int leastInterval(char[] tasks, int n) {
    int[] f = new int[26];
    for (char c : tasks) f[c - 'A']++;
    int max = 0, countMax = 0;
    for (int x : f) {
        if (x > max) { max = x; countMax = 1; }
        else if (x == max) countMax++;
    }
    return Math.max(tasks.length, (max - 1) * (n + 1) + countMax);
}
```

**Cách 2: mô phỏng bằng max-heap và hàng đợi chờ.** Mỗi đơn vị thời gian, lấy loại còn nhiều nhất từ heap để chạy, đưa nó vào hàng chờ với thời điểm được chạy lại. Cách này dài hơn nhưng **mở rộng được** khi đề đổi: cần in ra lịch cụ thể, mỗi tác vụ có thời gian khác nhau, hoặc có độ ưu tiên.

```java
static int leastIntervalSim(char[] tasks, int n) {
    int[] f = new int[26];
    for (char c : tasks) f[c - 'A']++;
    PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());
    for (int x : f) if (x > 0) pq.offer(x);
    Deque<int[]> cooling = new ArrayDeque<>();      // {còn lại, thời điểm được chạy lại}
    int time = 0;
    while (!pq.isEmpty() || !cooling.isEmpty()) {
        time++;
        if (!pq.isEmpty()) {
            int r = pq.poll() - 1;
            if (r > 0) cooling.add(new int[]{r, time + n});
        }
        if (!cooling.isEmpty() && cooling.peek()[1] == time) pq.offer(cooling.poll()[0]);
    }
    return time;
}
```

**Độ phức tạp:** công thức O(số tác vụ); mô phỏng O(thời gian × log 26), tức gần tuyến tính theo kết quả.

**Khi phỏng vấn:** trình bày công thức, giải thích vì sao đúng (loại nhiều nhất là nút cổ chai), rồi nói cách heap như phương án mở rộng. Nhắc tới ứng dụng thật: giới hạn tần suất gọi API theo từng khách hàng.

Đã chạy trên Java 8: công thức và mô phỏng cho cùng kết quả trên 3.000 bộ ngẫu nhiên; `AAABBB, n=2` ra 8.

### English

**Problem (LeetCode 621, Medium):** a list of tasks, each a letter, each taking 1 time unit. Two tasks of the **same type** must be at least `n` units apart (the CPU may idle). Find the minimum total time.

**Greedy idea:** the **most frequent** task type determines the schedule's length. Place it in "frames" `n` apart, then fill the gaps with other types.

**Example:** `AAABBB`, `n = 2`. Schedule: `A B _ A B _ A B` → 8.

**Approach 1: formula, O(n).**
- `max` = the highest frequency; `countMax` = how many types have exactly `max`.
- There are `max - 1` full frames of length `n + 1`, plus a last frame holding only the `countMax` types.
- If there are enough tasks to fill every gap, no idling is needed and the answer is the number of tasks.

```java
static int leastInterval(char[] tasks, int n) {
    int[] f = new int[26];
    for (char c : tasks) f[c - 'A']++;
    int max = 0, countMax = 0;
    for (int x : f) {
        if (x > max) { max = x; countMax = 1; }
        else if (x == max) countMax++;
    }
    return Math.max(tasks.length, (max - 1) * (n + 1) + countMax);
}
```

**Approach 2: simulate with a max-heap and a cooldown queue.** At each time unit, run the type with the most remaining from the heap and put it in a waiting queue with the time it may run again. Longer, but it **extends** when the problem changes: printing the actual schedule, tasks of different durations, or priorities.

```java
static int leastIntervalSim(char[] tasks, int n) {
    int[] f = new int[26];
    for (char c : tasks) f[c - 'A']++;
    PriorityQueue<Integer> pq = new PriorityQueue<>(Collections.reverseOrder());
    for (int x : f) if (x > 0) pq.offer(x);
    Deque<int[]> cooling = new ArrayDeque<>();      // {remaining, time it can run again}
    int time = 0;
    while (!pq.isEmpty() || !cooling.isEmpty()) {
        time++;
        if (!pq.isEmpty()) {
            int r = pq.poll() - 1;
            if (r > 0) cooling.add(new int[]{r, time + n});
        }
        if (!cooling.isEmpty() && cooling.peek()[1] == time) pq.offer(cooling.poll()[0]);
    }
    return time;
}
```

**Complexity:** the formula is O(number of tasks); the simulation is O(time × log 26), close to linear in the answer.

**In an interview:** present the formula, explain why it works (the most frequent type is the bottleneck), then offer the heap as the extensible version. Mention a real use: per-customer rate limiting of API calls.

Run on Java 8: the formula and the simulation agreed on 3,000 random inputs; `AAABBB, n=2` gives 8.

@@@ dsa-two-sum-variants | Two Sum và biến thể: mảng đã sắp xếp (hai con trỏ), 3Sum, k-sum tổng quát. / Two Sum variations: sorted array (two pointers), 3Sum, and general k-sum. | coding | dsa,two-pointers,hash-map,sorting,big-tech | qa | DSA
### Tiếng Việt

Bài gốc (mảng chưa sắp xếp, dùng hash map) có ở [Two Sum](#coding-3). Người phỏng vấn thường hỏi tiếp các biến thể dưới đây để xem bạn chọn đúng kỹ thuật theo điều kiện của đề.

**Biến thể 1: mảng đã sắp xếp (LeetCode 167, Medium), yêu cầu bộ nhớ O(1).** Dùng **hai con trỏ** ở hai đầu: tổng nhỏ quá thì dời con trỏ trái, lớn quá thì dời con trỏ phải. Mỗi bước loại bỏ được một phần tử, nên O(n).
```java
static int[] twoSumSorted(int[] a, int target) {     // chỉ số tính từ 1, như đề 167
    int i = 0, j = a.length - 1;
    while (i < j) {
        int s = a[i] + a[j];
        if (s == target) return new int[]{i + 1, j + 1};
        if (s < target) i++; else j--;
    }
    return new int[0];
}
```

**Biến thể 2: 3Sum (LeetCode 15, Medium):** tìm mọi bộ ba **không trùng nhau** có tổng 0. Sắp xếp, cố định phần tử đầu, rồi giải Two Sum bằng hai con trỏ trên phần còn lại. O(n²). Khó nhất là **bỏ trùng**: bỏ qua phần tử giống phần tử trước ở mỗi tầng.

**Biến thể 3: k-sum tổng quát (4Sum là LeetCode 18, Medium):** đệ quy giảm k cho tới khi còn Two Sum. O(n^(k−1)).
```java
static List<List<Integer>> kSum(int[] nums, long target, int k) {
    int[] a = nums.clone();
    Arrays.sort(a);
    return kSum(a, target, k, 0);
}

private static List<List<Integer>> kSum(int[] a, long target, int k, int start) {
    List<List<Integer>> res = new ArrayList<>();
    if (start == a.length) return res;
    if (k == 2) {                                         // hai con trỏ, có bỏ trùng
        int i = start, j = a.length - 1;
        while (i < j) {
            long s = (long) a[i] + a[j];
            if (s < target || (i > start && a[i] == a[i - 1])) i++;
            else if (s > target || (j < a.length - 1 && a[j] == a[j + 1])) j--;
            else res.add(new ArrayList<>(Arrays.asList(a[i++], a[j--])));
        }
        return res;
    }
    for (int i = start; i < a.length; i++) {
        if (i > start && a[i] == a[i - 1]) continue;      // bỏ trùng ở tầng này
        for (List<Integer> sub : kSum(a, target - a[i], k - 1, i + 1)) {
            List<Integer> l = new ArrayList<>();
            l.add(a[i]);
            l.addAll(sub);
            res.add(l);
        }
    }
    return res;
}
```

**Bảng chọn kỹ thuật:**

| Điều kiện | Kỹ thuật | Thời gian | Bộ nhớ |
|---|---|---|---|
| Chưa sắp xếp, cần chỉ số | Hash map | O(n) | O(n) |
| Đã sắp xếp, cần O(1) bộ nhớ | Hai con trỏ | O(n) | O(1) |
| Mọi bộ k phần tử không trùng | Sắp xếp + đệ quy + hai con trỏ | O(n^(k−1)) | O(k) cho đệ quy |
| Dữ liệu dạng stream, hỏi liên tục | Hash map đếm (LeetCode 170) | O(1) thêm, O(n) hỏi | O(n) |

**Bẫy:** tràn số với 4Sum khi giá trị lớn (dùng `long`, như code trên); quên bỏ trùng làm kết quả lặp bộ.

Đã chạy trên Java 8: `kSum` với k = 2, 3, 4 so với brute force duyệt mọi tổ hợp trên 3.000 mảng ngẫu nhiên có phần tử trùng, cho đúng tập kết quả và không bộ nào lặp; ví dụ 3Sum `[-1,0,1,2,-1,-4]` ra `[[-1,-1,2],[-1,0,1]]`.

### English

The original problem (unsorted array, hash map) is in [Two Sum](#coding-3). Interviewers often follow up with the variants below to see whether you pick the right technique for the constraints.

**Variant 1: sorted array (LeetCode 167, Medium), O(1) memory required.** Use **two pointers** at both ends: too small, move the left pointer; too large, move the right. Each step discards one element, so O(n).
```java
static int[] twoSumSorted(int[] a, int target) {     // 1-based indices, as in problem 167
    int i = 0, j = a.length - 1;
    while (i < j) {
        int s = a[i] + a[j];
        if (s == target) return new int[]{i + 1, j + 1};
        if (s < target) i++; else j--;
    }
    return new int[0];
}
```

**Variant 2: 3Sum (LeetCode 15, Medium):** find every **distinct** triple summing to 0. Sort, fix the first element, then solve Two Sum with two pointers on the rest. O(n²). The hard part is **deduplication**: skip an element equal to the previous one at each level.

**Variant 3: general k-sum (4Sum is LeetCode 18, Medium):** recurse, decreasing k until it is Two Sum. O(n^(k−1)).
```java
static List<List<Integer>> kSum(int[] nums, long target, int k) {
    int[] a = nums.clone();
    Arrays.sort(a);
    return kSum(a, target, k, 0);
}

private static List<List<Integer>> kSum(int[] a, long target, int k, int start) {
    List<List<Integer>> res = new ArrayList<>();
    if (start == a.length) return res;
    if (k == 2) {                                         // two pointers, with dedup
        int i = start, j = a.length - 1;
        while (i < j) {
            long s = (long) a[i] + a[j];
            if (s < target || (i > start && a[i] == a[i - 1])) i++;
            else if (s > target || (j < a.length - 1 && a[j] == a[j + 1])) j--;
            else res.add(new ArrayList<>(Arrays.asList(a[i++], a[j--])));
        }
        return res;
    }
    for (int i = start; i < a.length; i++) {
        if (i > start && a[i] == a[i - 1]) continue;      // dedup at this level
        for (List<Integer> sub : kSum(a, target - a[i], k - 1, i + 1)) {
            List<Integer> l = new ArrayList<>();
            l.add(a[i]);
            l.addAll(sub);
            res.add(l);
        }
    }
    return res;
}
```

**Choosing the technique:**

| Constraint | Technique | Time | Memory |
|---|---|---|---|
| Unsorted, indices needed | Hash map | O(n) | O(n) |
| Sorted, O(1) memory | Two pointers | O(n) | O(1) |
| Every distinct k-tuple | Sort + recursion + two pointers | O(n^(k−1)) | O(k) for recursion |
| Streaming data, repeated queries | Counting hash map (LeetCode 170) | O(1) add, O(n) query | O(n) |

**Traps:** overflow in 4Sum with large values (use `long`, as above); forgetting deduplication produces repeated tuples.

Run on Java 8: `kSum` with k = 2, 3, 4 was compared with brute force over all combinations on 3,000 random arrays containing duplicates, giving exactly the same set with no repeated tuple; the 3Sum example `[-1,0,1,2,-1,-4]` gives `[[-1,-1,2],[-1,0,1]]`.

@@@ dsa-binary-search-answer | Binary search trên đáp án: Koko Eating Bananas, Ship Packages Within D Days. / Binary search on the answer: Koko Eating Bananas, Ship Packages Within D Days. | coding | dsa,binary-search,big-tech | qa | DSA
### Tiếng Việt

**Nó là gì?** Một dạng bài mà bạn **không tìm phần tử trong mảng**, mà tìm **giá trị nhỏ nhất (hoặc lớn nhất) thỏa một điều kiện**. Binary search dùng được khi điều kiện đó **đơn điệu**: nếu giá trị `x` thỏa thì mọi giá trị lớn hơn cũng thỏa.

**Ví dụ đời thường:** chọn xe tải nhỏ nhất chở hết hàng trong 5 ngày. Xe 15 tấn làm được thì xe 20 tấn chắc chắn cũng làm được. Nên chỉ cần tìm ranh giới giữa "không kịp" và "kịp".

**Khung chung (3 bước):**
1. Xác định **khoảng đáp án** `[lo, hi]`.
2. Viết hàm `ok(x)` kiểm tra một giá trị có thỏa không, thường O(n).
3. Binary search tìm `x` nhỏ nhất mà `ok(x)` đúng.

**Bài 1: Koko Eating Bananas (LeetCode 875, Medium).** Có các đống chuối, mỗi giờ ăn tối đa `k` quả từ một đống. Tìm `k` nhỏ nhất để ăn hết trong `h` giờ. Khoảng: `[1, đống lớn nhất]`.
```java
static int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = 0;
    for (int p : piles) hi = Math.max(hi, p);
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (hoursAt(piles, mid) <= h) hi = mid;   // ăn kịp: thử chậm hơn
        else lo = mid + 1;
    }
    return lo;
}

static long hoursAt(int[] piles, int speed) {
    long t = 0;
    for (int p : piles) t += (p + speed - 1) / speed;   // làm tròn lên
    return t;
}
```

**Bài 2: Ship Packages Within D Days (LeetCode 1011, Medium).** Các kiện hàng theo thứ tự, mỗi ngày chở không quá sức chứa. Tìm sức chứa nhỏ nhất để chở xong trong `days` ngày. Khoảng: `[kiện nặng nhất, tổng khối lượng]`.
```java
static int shipWithinDays(int[] w, int days) {
    int lo = 0, hi = 0;
    for (int x : w) { lo = Math.max(lo, x); hi += x; }
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (daysAt(w, mid) <= days) hi = mid; else lo = mid + 1;
    }
    return lo;
}

static int daysAt(int[] w, int cap) {
    int d = 1, load = 0;
    for (int x : w) {
        if (load + x > cap) { d++; load = 0; }
        load += x;
    }
    return d;
}
```

**Độ phức tạp:** O(n × log(khoảng đáp án)). Thử lần lượt từng giá trị là O(n × khoảng).

**Cách nhận ra dạng bài:** đề hỏi "nhỏ nhất/lớn nhất sao cho…" và việc **kiểm tra** một giá trị dễ hơn nhiều so với **tìm** nó. Các bài cùng dạng: Split Array Largest Sum, Minimize Max Distance, Capacity To Ship, Minimum Days to Make Bouquets.

**Bẫy:**
- Chọn sai cận dưới: ở bài 2, cận dưới phải là kiện nặng nhất, không phải 0 hay 1.
- `mid = (lo + hi) / 2` có thể tràn số khi khoảng lớn; dùng `lo + (hi - lo) / 2`.
- Lẫn lộn `lo < hi` với `lo <= hi` dẫn tới vòng lặp vô hạn.
- Tổng giờ có thể tràn `int`, nên `hoursAt` dùng `long`.

Đã chạy trên Java 8: so với cách thử lần lượt từng giá trị trên 3.000 bộ ngẫu nhiên cho cả hai bài, không sai lần nào; ví dụ của đề cho 4 (Koko) và 15 (ship).

### English

**What it is:** a pattern where you are **not searching for an element** in an array, but for the **smallest (or largest) value satisfying a condition**. Binary search applies when the condition is **monotonic**: if `x` works, every larger value also works.

**Everyday example:** choosing the smallest truck that delivers everything in 5 days. If a 15-tonne truck works, a 20-tonne one surely does too. So you only need the boundary between "too slow" and "fast enough".

**The general frame (3 steps):**
1. Define the **answer range** `[lo, hi]`.
2. Write `ok(x)` that checks whether a value works, usually O(n).
3. Binary search for the smallest `x` where `ok(x)` is true.

**Problem 1: Koko Eating Bananas (LeetCode 875, Medium).** Piles of bananas; each hour Koko eats up to `k` from one pile. Find the smallest `k` to finish within `h` hours. Range: `[1, largest pile]`.
```java
static int minEatingSpeed(int[] piles, int h) {
    int lo = 1, hi = 0;
    for (int p : piles) hi = Math.max(hi, p);
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (hoursAt(piles, mid) <= h) hi = mid;   // fast enough: try slower
        else lo = mid + 1;
    }
    return lo;
}

static long hoursAt(int[] piles, int speed) {
    long t = 0;
    for (int p : piles) t += (p + speed - 1) / speed;   // round up
    return t;
}
```

**Problem 2: Ship Packages Within D Days (LeetCode 1011, Medium).** Packages in order; each day's load cannot exceed the capacity. Find the smallest capacity to ship everything in `days` days. Range: `[heaviest package, total weight]`.
```java
static int shipWithinDays(int[] w, int days) {
    int lo = 0, hi = 0;
    for (int x : w) { lo = Math.max(lo, x); hi += x; }
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (daysAt(w, mid) <= days) hi = mid; else lo = mid + 1;
    }
    return lo;
}

static int daysAt(int[] w, int cap) {
    int d = 1, load = 0;
    for (int x : w) {
        if (load + x > cap) { d++; load = 0; }
        load += x;
    }
    return d;
}
```

**Complexity:** O(n × log(answer range)). Trying each value in turn is O(n × range).

**How to recognise it:** the question asks "minimum/maximum such that…" and **checking** a value is much easier than **finding** it. Same family: Split Array Largest Sum, Minimize Max Distance, Capacity To Ship, Minimum Days to Make Bouquets.

**Traps:**
- A wrong lower bound: in problem 2 it must be the heaviest package, not 0 or 1.
- `mid = (lo + hi) / 2` can overflow on large ranges; use `lo + (hi - lo) / 2`.
- Mixing up `lo < hi` and `lo <= hi` causes infinite loops.
- Total hours can overflow `int`, so `hoursAt` uses `long`.

Run on Java 8: compared with trying each value in turn on 3,000 random inputs for both problems, with no mismatch; the problems' examples give 4 (Koko) and 15 (shipping).

@@@ dsa-lis | Longest increasing subsequence: quy hoạch động O(n²), rồi patience sorting O(n log n). / Longest increasing subsequence: O(n²) DP, then patience sorting in O(n log n). | coding | dsa,dp,binary-search,big-tech | qa | DSA
### Tiếng Việt

**Đề (LeetCode 300, Medium):** tìm độ dài dãy con **tăng ngặt** dài nhất. Dãy con không cần liên tiếp nhưng phải giữ thứ tự. Ví dụ `[10,9,2,5,3,7,101,18]` → 4 (`2,3,7,101`).

**Cách 1: quy hoạch động O(n²).** `dp[i]` = độ dài dãy tăng dài nhất **kết thúc tại** `i`. Với mỗi `j < i` mà `a[j] < a[i]`, có thể nối `a[i]` vào sau dãy kết thúc ở `j`.
```java
static int lisDp(int[] a) {
    int[] dp = new int[a.length];
    int best = 0;
    for (int i = 0; i < a.length; i++) {
        dp[i] = 1;
        for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        best = Math.max(best, dp[i]);
    }
    return best;
}
```
Nói cách này trước: dễ giải thích, và là nền để tối ưu.

**Cách 2: patience sorting O(n log n).** Giữ mảng `tails`: `tails[L]` là **phần tử cuối nhỏ nhất** của mọi dãy tăng dài `L + 1` đã thấy. Mảng này luôn tăng, nên với mỗi số mới, binary search tìm vị trí đầu tiên có `tails[pos] >= x` rồi thay bằng `x`. Nếu `x` lớn hơn tất cả thì nối vào cuối, dãy dài thêm 1.

**Ví dụ đời thường:** xếp bài thành các chồng, mỗi lá đặt lên chồng ngoài cùng bên trái có lá trên cùng lớn hơn hoặc bằng nó; không có thì mở chồng mới. Số chồng cuối cùng là độ dài dãy tăng dài nhất.

```java
static int lisPatience(int[] a) {
    int[] tails = new int[a.length];
    int size = 0;
    for (int x : a) {
        int lo = 0, hi = size;
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (tails[mid] < x) lo = mid + 1; else hi = mid;   // vị trí đầu tiên >= x
        }
        tails[lo] = x;
        if (lo == size) size++;
    }
    return size;
}
```

**Bẫy quan trọng:** `tails` **không phải** là một dãy tăng thật trong mảng, chỉ có **độ dài** là đúng. Muốn in ra dãy cụ thể, phải lưu thêm chỉ số cha cho mỗi phần tử.

**Biến thể:**
- **Không giảm** thay vì tăng ngặt: tìm vị trí đầu tiên `> x` thay vì `>= x`.
- **Russian Doll Envelopes (LeetCode 354, Hard):** sắp xếp theo chiều rộng tăng, chiều cao **giảm** khi bằng chiều rộng, rồi chạy LIS trên chiều cao.
- **Đếm số dãy tăng dài nhất (LeetCode 673):** mở rộng cách DP với mảng đếm.

**Độ phức tạp:** DP O(n²) thời gian, O(n) bộ nhớ; patience O(n log n) thời gian, O(n) bộ nhớ.

Đã chạy trên Java 8: hai cách cho cùng kết quả trên 3.000 mảng ngẫu nhiên có phần tử trùng; ví dụ của đề ra 4.

### English

**Problem (LeetCode 300, Medium):** find the length of the longest **strictly increasing** subsequence. A subsequence need not be contiguous but keeps order. Example: `[10,9,2,5,3,7,101,18]` → 4 (`2,3,7,101`).

**Approach 1: O(n²) dynamic programming.** `dp[i]` = the longest increasing subsequence **ending at** `i`. For each `j < i` with `a[j] < a[i]`, `a[i]` can extend the subsequence ending at `j`.
```java
static int lisDp(int[] a) {
    int[] dp = new int[a.length];
    int best = 0;
    for (int i = 0; i < a.length; i++) {
        dp[i] = 1;
        for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
        best = Math.max(best, dp[i]);
    }
    return best;
}
```
Present this first: it is easy to explain and the basis for the optimisation.

**Approach 2: patience sorting, O(n log n).** Keep an array `tails` where `tails[L]` is the **smallest possible last element** of any increasing subsequence of length `L + 1` seen so far. It is always increasing, so for each new number, binary search the first position with `tails[pos] >= x` and replace it with `x`. If `x` is larger than all of them, append it and the length grows by 1.

**Everyday example:** dealing cards into piles; each card goes on the leftmost pile whose top card is greater than or equal to it, otherwise it starts a new pile. The number of piles at the end is the length of the longest increasing subsequence.

```java
static int lisPatience(int[] a) {
    int[] tails = new int[a.length];
    int size = 0;
    for (int x : a) {
        int lo = 0, hi = size;
        while (lo < hi) {
            int mid = (lo + hi) >>> 1;
            if (tails[mid] < x) lo = mid + 1; else hi = mid;   // first position >= x
        }
        tails[lo] = x;
        if (lo == size) size++;
    }
    return size;
}
```

**Key trap:** `tails` is **not** an actual increasing subsequence of the array; only its **length** is right. To print the subsequence, store a parent index for each element.

**Variants:**
- **Non-decreasing** instead of strictly increasing: search for the first position `> x` instead of `>= x`.
- **Russian Doll Envelopes (LeetCode 354, Hard):** sort by width ascending, height **descending** for equal widths, then run LIS on heights.
- **Number of longest increasing subsequences (LeetCode 673):** extend the DP with a count array.

**Complexity:** DP is O(n²) time and O(n) memory; patience is O(n log n) time and O(n) memory.

Run on Java 8: both approaches agreed on 3,000 random arrays with duplicates; the problem's example gives 4.

@@@ dsa-copy-random-list | Copy list with random pointer: dùng HashMap, rồi cách đan xen O(1) bộ nhớ. / Copy List with Random Pointer: with a HashMap, then interleaving in O(1) extra space. | coding | dsa,linked-list,hash-map,big-tech | qa | DSA
### Tiếng Việt

**Đề (LeetCode 138, Medium):** mỗi node của linked list có `next` và `random`; `random` trỏ tới một node bất kỳ trong list hoặc `null`. Hãy tạo **bản sao sâu**: các node mới hoàn toàn, với `next` và `random` trỏ tới **các node mới tương ứng**, không trỏ về list gốc.

**Khó ở đâu:** khi tạo node thứ i, node mà `random` của nó trỏ tới có thể **chưa được tạo**. Nên cần một cách tra "node gốc này ứng với node mới nào".

**Cách 1: HashMap, hai lượt, O(n) bộ nhớ.**
```java
static Node copyRandomListMap(Node head) {
    Map<Node, Node> m = new HashMap<>();
    for (Node c = head; c != null; c = c.next) m.put(c, new Node(c.val));   // lượt 1: tạo node
    for (Node c = head; c != null; c = c.next) {                           // lượt 2: nối dây
        m.get(c).next = m.get(c.next);
        m.get(c).random = m.get(c.random);      // m.get(null) trả null, đúng ý
    }
    return m.get(head);
}
```
Đây là câu trả lời nên đưa ra trước: rõ ràng, khó sai.

**Cách 2: đan xen, O(1) bộ nhớ thêm (ngoài các node mới).** Chèn mỗi bản sao **ngay sau** node gốc của nó: `A → A' → B → B'`. Khi đó bản sao của `x` luôn là `x.next`, nên không cần map.
1. Chèn bản sao sau mỗi node.
2. `copy.random = orig.random.next` (nếu khác null).
3. Tách hai list ra, **trả lại list gốc như cũ**.
```java
static Node copyRandomList(Node head) {
    if (head == null) return null;
    for (Node c = head; c != null; c = c.next.next) {
        Node copy = new Node(c.val);
        copy.next = c.next;
        c.next = copy;
    }
    for (Node c = head; c != null; c = c.next.next)
        c.next.random = c.random == null ? null : c.random.next;
    Node dummy = new Node(0), tail = dummy;
    for (Node c = head; c != null; c = c.next) {
        tail.next = c.next;
        tail = tail.next;
        c.next = c.next.next;                  // khôi phục list gốc
    }
    return dummy.next;
}
```

**Bẫy:**
- Ở bước 2, quên kiểm tra `random == null` gây NPE.
- Quên khôi phục list gốc ở bước 3: kết quả đúng nhưng **đầu vào bị sửa**. Người phỏng vấn thường hỏi đúng điểm này.
- Trả về list mà node mới vẫn trỏ `random` về node gốc, tức bản sao nông.

**Liên hệ thực tế:** sao chép một đồ thị có tham chiếu chéo (deep copy object graph, clone graph LeetCode 133) dùng đúng ý tưởng "map từ node cũ sang node mới". Đó cũng là cách các thư viện serialize xử lý tham chiếu vòng.

Đã chạy trên Java 8: trên 3.000 list ngẫu nhiên (có `random` null, trỏ về chính nó, trỏ ngược), cả hai cách đều tạo node mới, đúng giá trị, đúng `random` theo vị trí, và list gốc được trả lại nguyên vẹn.

### English

**Problem (LeetCode 138, Medium):** each node of a linked list has `next` and `random`; `random` points to any node in the list or to `null`. Build a **deep copy**: all-new nodes whose `next` and `random` point to the **corresponding new nodes**, never back into the original list.

**What makes it hard:** when you create node i, the node its `random` points to may **not exist yet**. You need a way to look up "which new node corresponds to this original node".

**Approach 1: HashMap, two passes, O(n) memory.**
```java
static Node copyRandomListMap(Node head) {
    Map<Node, Node> m = new HashMap<>();
    for (Node c = head; c != null; c = c.next) m.put(c, new Node(c.val));   // pass 1: create nodes
    for (Node c = head; c != null; c = c.next) {                           // pass 2: wire them
        m.get(c).next = m.get(c.next);
        m.get(c).random = m.get(c.random);      // m.get(null) returns null, as intended
    }
    return m.get(head);
}
```
Give this answer first: clear and hard to get wrong.

**Approach 2: interleaving, O(1) extra space (beyond the new nodes).** Insert each copy **right after** its original: `A → A' → B → B'`. Then the copy of `x` is always `x.next`, so no map is needed.
1. Insert a copy after every node.
2. `copy.random = orig.random.next` (when not null).
3. Split the lists apart and **restore the original list**.
```java
static Node copyRandomList(Node head) {
    if (head == null) return null;
    for (Node c = head; c != null; c = c.next.next) {
        Node copy = new Node(c.val);
        copy.next = c.next;
        c.next = copy;
    }
    for (Node c = head; c != null; c = c.next.next)
        c.next.random = c.random == null ? null : c.random.next;
    Node dummy = new Node(0), tail = dummy;
    for (Node c = head; c != null; c = c.next) {
        tail.next = c.next;
        tail = tail.next;
        c.next = c.next.next;                  // restore the original list
    }
    return dummy.next;
}
```

**Traps:**
- Forgetting the `random == null` check in step 2 causes an NPE.
- Forgetting to restore the original in step 3: the result is right but **the input is modified**. Interviewers often ask exactly this.
- Returning a list whose new nodes still point `random` into the original list, a shallow copy.

**Real-world link:** copying a graph with cross references (deep-copying an object graph, Clone Graph LeetCode 133) uses the same "map old node to new node" idea. It is also how serialisation libraries handle cyclic references.

Run on Java 8: on 3,000 random lists (with `random` null, pointing to itself, or pointing backwards), both approaches created new nodes with the right values and the right `random` targets by position, and the original list was left intact.

@@@ dsa-word-break | Word Break: quy hoạch động, giới hạn theo độ dài từ dài nhất, và dùng trie cho từ điển lớn. / Word Break: dynamic programming, bounding by the longest word, and a trie for large dictionaries. | coding | dsa,dp,trie,string,big-tech | qa | DSA
### Tiếng Việt

**Đề (LeetCode 139, Medium):** cho chuỗi `s` và danh sách từ điển. Hỏi có tách được `s` thành các từ trong từ điển không, mỗi từ được dùng nhiều lần. Ví dụ `"applepenapple"` với `["apple","pen"]` → đúng; `"catsandog"` với `["cats","dog","sand","and","cat"]` → sai.

**Vì sao không đệ quy thử thẳng:** thử mọi cách cắt có thể bùng nổ theo cấp số mũ, ví dụ chuỗi `"aaaa…ab"` với từ điển `["a","aa","aaa"]`. Các bài toán con **trùng nhau**, nên dùng quy hoạch động.

**Cách 1: DP.** `dp[i]` = đoạn đầu `s[0..i)` tách được. `dp[i]` đúng nếu có `j < i` với `dp[j]` đúng và `s[j..i)` là một từ. Tối ưu: chỉ thử `j` trong phạm vi **độ dài từ dài nhất**.
```java
static boolean wordBreak(String s, List<String> dict) {
    Set<String> words = new HashSet<>(dict);
    int maxLen = 0;
    for (String w : dict) maxLen = Math.max(maxLen, w.length());
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;                                   // chuỗi rỗng luôn tách được
    for (int i = 1; i <= s.length(); i++)
        for (int j = i - 1; j >= Math.max(0, i - maxLen) && !dp[i]; j--)
            if (dp[j] && words.contains(s.substring(j, i))) dp[i] = true;
    return dp[s.length()];
}
```
Độ phức tạp: O(n × L) phép tra, với L là độ dài từ dài nhất; mỗi `substring` tốn thêm O(L).

**Cách 2: trie cho từ điển lớn.** Từ mỗi vị trí `i` đã tách được, đi dọc trie theo từng ký tự. Gặp node kết thúc từ thì đánh dấu `dp[j+1]`. Dừng ngay khi trie không còn nhánh, nên **không tạo chuỗi con** và không thử những đoạn chắc chắn không là tiền tố của từ nào.
```java
static final class Trie { Trie[] next = new Trie[26]; boolean end; }

static boolean wordBreakTrie(String s, List<String> dict) {
    Trie root = new Trie();
    for (String w : dict) {
        Trie t = root;
        for (char c : w.toCharArray()) {
            if (t.next[c - 'a'] == null) t.next[c - 'a'] = new Trie();
            t = t.next[c - 'a'];
        }
        t.end = true;
    }
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;
    for (int i = 0; i < s.length(); i++) {
        if (!dp[i]) continue;
        Trie t = root;
        for (int j = i; j < s.length(); j++) {
            t = t.next[s.charAt(j) - 'a'];
            if (t == null) break;                   // không còn từ nào bắt đầu như vậy
            if (t.end) dp[j + 1] = true;
        }
    }
    return dp[s.length()];
}
```

**Biến thể:** Word Break II (LeetCode 140, Hard) yêu cầu liệt kê mọi cách tách. Dùng DFS có memo; số kết quả có thể theo cấp số mũ.

**Liên hệ thực tế:** tách từ cho ngôn ngữ không có dấu cách (tiếng Trung, tiếng Thái), tách hashtag thành từ, gợi ý tìm kiếm.

Đã chạy trên Java 8: cả hai cách so với đệ quy thử hết trên 3.000 bộ ngẫu nhiên (bảng chữ `a`, `b`, từ điển ngẫu nhiên), không sai lần nào; hai ví dụ của đề cho đúng và sai.

### English

**Problem (LeetCode 139, Medium):** given a string `s` and a dictionary, can `s` be split into dictionary words, each reusable any number of times? Example: `"applepenapple"` with `["apple","pen"]` → true; `"catsandog"` with `["cats","dog","sand","and","cat"]` → false.

**Why not plain recursion:** trying every split can explode exponentially, for example `"aaaa…ab"` with `["a","aa","aaa"]`. The subproblems **overlap**, so use dynamic programming.

**Approach 1: DP.** `dp[i]` = the prefix `s[0..i)` can be split. `dp[i]` is true if some `j < i` has `dp[j]` true and `s[j..i)` is a word. Optimisation: only try `j` within the **longest word's length**.
```java
static boolean wordBreak(String s, List<String> dict) {
    Set<String> words = new HashSet<>(dict);
    int maxLen = 0;
    for (String w : dict) maxLen = Math.max(maxLen, w.length());
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;                                   // the empty string always splits
    for (int i = 1; i <= s.length(); i++)
        for (int j = i - 1; j >= Math.max(0, i - maxLen) && !dp[i]; j--)
            if (dp[j] && words.contains(s.substring(j, i))) dp[i] = true;
    return dp[s.length()];
}
```
Complexity: O(n × L) lookups, where L is the longest word's length; each `substring` costs another O(L).

**Approach 2: a trie for large dictionaries.** From each splittable position `i`, walk the trie character by character. Each word-ending node marks `dp[j+1]`. Stop as soon as the trie has no branch, so **no substrings are created** and no segment that cannot prefix any word is tried.
```java
static final class Trie { Trie[] next = new Trie[26]; boolean end; }

static boolean wordBreakTrie(String s, List<String> dict) {
    Trie root = new Trie();
    for (String w : dict) {
        Trie t = root;
        for (char c : w.toCharArray()) {
            if (t.next[c - 'a'] == null) t.next[c - 'a'] = new Trie();
            t = t.next[c - 'a'];
        }
        t.end = true;
    }
    boolean[] dp = new boolean[s.length() + 1];
    dp[0] = true;
    for (int i = 0; i < s.length(); i++) {
        if (!dp[i]) continue;
        Trie t = root;
        for (int j = i; j < s.length(); j++) {
            t = t.next[s.charAt(j) - 'a'];
            if (t == null) break;                   // no word starts like this
            if (t.end) dp[j + 1] = true;
        }
    }
    return dp[s.length()];
}
```

**Variant:** Word Break II (LeetCode 140, Hard) lists every split. Use memoised DFS; the number of results can be exponential.

**Real-world link:** segmenting languages without spaces (Chinese, Thai), splitting hashtags into words, search suggestions.

Run on Java 8: both approaches were compared with exhaustive recursion on 3,000 random inputs (alphabet `a`, `b`, random dictionaries), with no mismatch; the two problem examples give true and false.

@@@ sd-seat-booking | Thiết kế hệ thống đặt vé và chọn ghế (kiểu BookMyShow): giữ ghế tạm, không bán trùng. / Design seat booking like BookMyShow: temporary holds and no double booking. | arch | system-design,booking,concurrency,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu chức năng:** xem phim, suất chiếu, sơ đồ ghế; chọn ghế và **giữ tạm** trong vài phút; thanh toán; nhận vé. **Phi chức năng:** **tuyệt đối không bán một ghế cho hai người**; chịu được đợt tải lớn khi mở bán phim hot; xem sơ đồ ghế nhanh.

**Điểm khó cốt lõi:** hàng nghìn người cùng bấm vào **cùng vài ghế đẹp** trong cùng một giây. Đây là bài toán tranh chấp trên **từng ghế**, khác flash sale (tranh chấp trên **một số lượng tồn kho**).

**Mô hình dữ liệu:**
- `show(id, movie_id, screen_id, start_time)`
- `show_seat(show_id, seat_id, status, hold_id, hold_expires_at, version)` với `status` ∈ AVAILABLE, HELD, BOOKED.
- `booking(id, user_id, show_id, status, amount, payment_id, idempotency_key)`

**Luồng giữ ghế (phần quan trọng nhất):** dùng một lệnh cập nhật có điều kiện, nguyên tử trên tất cả các ghế được chọn:
```sql
UPDATE show_seat
SET status = 'HELD', hold_id = :hold, hold_expires_at = now() + interval '10 minutes'
WHERE show_id = :show AND seat_id IN (:seats)
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now()));
-- số dòng bị cập nhật phải bằng số ghế chọn, nếu không thì rollback: có ghế đã bị người khác giữ
```
Các lựa chọn khác: `SELECT ... FOR UPDATE` theo thứ tự `seat_id` để tránh deadlock, hoặc optimistic locking bằng cột `version`. Điểm mấu chốt là **cơ sở dữ liệu là nơi quyết định cuối cùng**, có ràng buộc để không thể bán trùng.

**Hết hạn giữ ghế:** ghế HELD quá hạn được coi như AVAILABLE ngay trong điều kiện `WHERE` ở trên, nên không phụ thuộc vào job dọn dẹp. Một job nền vẫn chạy định kỳ để trả trạng thái về cho đẹp dữ liệu và cập nhật cache.

**Thanh toán:** đặt chỗ ở trạng thái PENDING, gọi cổng thanh toán với **idempotency key** ([Idempotency](#microservices-5)). Thành công thì chuyển ghế sang BOOKED **chỉ khi hold vẫn còn hiệu lực**. Nếu thanh toán thành công nhưng hold đã hết hạn và ghế đã bị người khác lấy, phải **hoàn tiền tự động**. Đây là trường hợp hay bị hỏi.

**Chịu tải khi mở bán phim hot:**
- Sơ đồ ghế đọc từ cache (Redis), chấp nhận cũ vài giây; trạng thái chính xác chỉ kiểm khi giữ ghế.
- Hàng đợi ảo (virtual waiting room) ở cổng vào để giới hạn số người được chọn ghế cùng lúc.
- Đẩy cập nhật sơ đồ ghế qua WebSocket hoặc SSE để người dùng thấy ghế vừa bị lấy.
- Phân vùng dữ liệu theo `show_id`, vì tranh chấp chỉ xảy ra trong một suất chiếu.

**Đánh đổi:**
- Giữ ghế bằng Redis (`SET seat NX PX 600000`) nhanh hơn database, nhưng phải đồng bộ với database và xử lý khi Redis mất dữ liệu. Nhiều thiết kế dùng Redis để **lọc nhanh** và database để **chốt**.
- Thời gian giữ dài thì tiện cho người dùng, nhưng ghế bị "chiếm ảo" lâu hơn.

**Câu nói ngắn:** "Mỗi ghế của mỗi suất chiếu là một dòng có trạng thái. Giữ ghế là một câu UPDATE có điều kiện, kiểm số dòng bị ảnh hưởng, hold có thời hạn được kiểm ngay trong điều kiện. Thanh toán có idempotency key, và nếu hold đã hết hạn khi tiền về thì hoàn tiền." Xem thêm [Flash sale](#sd-flash-sale) và [Khóa phân tán](#sd-distributed-lock).

### English

**Functional requirements:** browse movies, shows and seat maps; select seats and **hold** them for a few minutes; pay; receive a ticket. **Non-functional:** **never sell one seat to two people**; survive the surge when a hit movie opens; show the seat map quickly.

**The core difficulty:** thousands of people click the **same few good seats** in the same second. Contention is **per seat**, unlike a flash sale where contention is on **one stock count**.

**Data model:**
- `show(id, movie_id, screen_id, start_time)`
- `show_seat(show_id, seat_id, status, hold_id, hold_expires_at, version)` with `status` ∈ AVAILABLE, HELD, BOOKED.
- `booking(id, user_id, show_id, status, amount, payment_id, idempotency_key)`

**Holding seats (the most important part):** one conditional update, atomic across all selected seats:
```sql
UPDATE show_seat
SET status = 'HELD', hold_id = :hold, hold_expires_at = now() + interval '10 minutes'
WHERE show_id = :show AND seat_id IN (:seats)
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now()));
-- the updated row count must equal the number of seats, otherwise roll back: someone else holds one
```
Alternatives: `SELECT ... FOR UPDATE` in `seat_id` order to avoid deadlocks, or optimistic locking with a `version` column. The key point is that **the database is the final arbiter**, with constraints that make double booking impossible.

**Hold expiry:** an expired HELD seat counts as AVAILABLE inside the `WHERE` clause above, so correctness does not depend on a cleanup job. A background job still resets expired holds periodically to tidy the data and refresh the cache.

**Payment:** the booking stays PENDING and the payment gateway is called with an **idempotency key** ([Idempotency](#microservices-5)). On success, seats move to BOOKED **only if the hold is still valid**. If payment succeeds after the hold expired and someone else took the seat, **refund automatically**. This case is a favourite follow-up.

**Surviving a hit opening:**
- Serve the seat map from a cache (Redis), accepting a few seconds of staleness; the exact state is checked only when holding.
- A virtual waiting room at the edge limits how many users pick seats at once.
- Push seat-map updates over WebSocket or SSE so users see seats being taken.
- Partition data by `show_id`, since contention only happens within one show.

**Trade-offs:**
- Holding seats in Redis (`SET seat NX PX 600000`) is faster than the database, but must be reconciled with the database and survive Redis losing data. Many designs use Redis as a **fast filter** and the database to **commit**.
- Longer holds are friendlier to users but lock seats "virtually" for longer.

**One-line summary:** "Each seat of each show is a row with a status. Holding is one conditional UPDATE whose affected-row count is checked, with the expiry checked inside the condition. Payment carries an idempotency key, and if the hold expired by the time money arrives, we refund." See also [Flash sale](#sd-flash-sale) and [Distributed lock](#sd-distributed-lock).

@@@ sd-distributed-cache | Thiết kế một distributed cache (kiểu Redis Cluster, Memcached): phân mảnh, nhân bản, loại bỏ. / Design a distributed cache like Redis Cluster or Memcached: sharding, replication, eviction. | arch | system-design,cache,consistent-hashing,redis,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** `get`, `set` với TTL, `delete`; độ trễ dưới 1 ms trong mạng nội bộ; dữ liệu nhiều hơn RAM của một máy; mất một máy không làm sập cả hệ thống. Đây là **cache**, nên chấp nhận mất dữ liệu: nguồn sự thật nằm ở database.

**Thành phần:**
1. **Node lưu trữ:** mỗi node là một bảng băm trong RAM cộng một danh sách LRU (hoặc LFU) để loại bỏ khi đầy.
2. **Phân mảnh (sharding):** quyết định key nằm ở node nào.
3. **Nhân bản (replication):** bản sao để chịu lỗi và chia tải đọc.
4. **Định tuyến:** client hoặc proxy biết key nằm ở đâu.
5. **Quản lý cụm:** phát hiện node chết, chuyển vai trò.

**Phân mảnh: vì sao không dùng `hash(key) % N`?** Thêm hoặc bớt một node làm **gần như mọi key** đổi chỗ, cache bị trống hết và database bị dồn tải. Hai cách phổ biến:
- **Consistent hashing với virtual node:** thêm hoặc bớt một node chỉ làm khoảng `1/N` số key đổi chỗ ([Consistent hashing](#sd-consistent-hashing)). Memcached phía client hay dùng cách này.
- **Hash slot cố định:** Redis Cluster chia không gian key thành **16.384 slot** (`CRC16(key) mod 16384`), mỗi node giữ một số slot. Thêm node là chuyển một số slot sang, có thể làm dần.

**Bên trong một node:** bảng băm cho truy cập O(1), danh sách liên kết đôi cho LRU ([LRU cache](#dsa-lru)). Thường dùng **LRU xấp xỉ** (lấy mẫu vài key rồi loại key cũ nhất), như Redis, để tiết kiệm bộ nhớ. TTL được xử lý theo hai cách: xóa khi có người truy cập thấy đã hết hạn, và một tiến trình nền lấy mẫu định kỳ.

**Nhân bản:** mỗi shard có một primary và một hoặc nhiều replica, **nhân bản bất đồng bộ** để giữ độ trễ ghi thấp. Đánh đổi: primary chết trước khi kịp đẩy dữ liệu sang replica thì mất một ít dữ liệu ghi gần nhất. Với cache, điều này chấp nhận được.

**Các vấn đề vận hành hay bị hỏi:**
- **Hot key:** một key được đọc cực nhiều làm quá tải một node. Cách xử lý: cache cục bộ phía client cho key đó, hoặc nhân bản key ra nhiều bản (`key#1..key#n`) và đọc ngẫu nhiên.
- **Big key:** một giá trị rất lớn làm chậm mạng và gây giật. Tách nhỏ hoặc nén.
- **Cache stampede, penetration, avalanche** và các chiến lược cache-aside, write-through ([Caching](#system-design-19) · [Cache cục bộ và phân tán](#cache-local-vs-distributed)).

**Đánh đổi chính:** nhất quán và tốc độ. Cache phân tán thường chọn **AP**: khi mạng bị chia cắt, vẫn phục vụ và chấp nhận dữ liệu cũ.

**Câu nói ngắn:** "Mỗi node là một hash map trong RAM với LRU và TTL. Key được chia bằng consistent hashing hoặc hash slot để thêm bớt node mà ít key bị dời. Mỗi shard có replica bất đồng bộ để chịu lỗi. Cần xử lý hot key, big key và stampede."

### English

**Requirements:** `get`, `set` with TTL, `delete`; sub-millisecond latency within the data centre; more data than one machine's RAM; losing a machine must not take everything down. It is a **cache**, so data loss is acceptable: the source of truth is the database.

**Components:**
1. **Storage nodes:** each is an in-memory hash table plus an LRU (or LFU) list for eviction when full.
2. **Sharding:** decides which node holds a key.
3. **Replication:** copies for fault tolerance and read scaling.
4. **Routing:** the client or a proxy knows where a key lives.
5. **Cluster management:** detects dead nodes and promotes replicas.

**Sharding: why not `hash(key) % N`?** Adding or removing one node moves **almost every key**, so the cache empties and the database is flooded. Two common approaches:
- **Consistent hashing with virtual nodes:** adding or removing a node moves only about `1/N` of the keys ([Consistent hashing](#sd-consistent-hashing)). Client-side Memcached often uses this.
- **Fixed hash slots:** Redis Cluster splits the key space into **16,384 slots** (`CRC16(key) mod 16384`), and each node owns some slots. Adding a node means moving some slots to it, gradually if needed.

**Inside a node:** a hash table for O(1) access and a doubly linked list for LRU ([LRU cache](#dsa-lru)). Usually **approximate LRU** (sample a few keys, evict the oldest), as Redis does, to save memory. TTL is handled two ways: delete on access when expired, plus a background process that samples periodically.

**Replication:** each shard has a primary and one or more replicas with **asynchronous replication** to keep write latency low. Trade-off: if the primary dies before shipping recent writes, a few are lost. For a cache, that is acceptable.

**Operational issues that come up:**
- **Hot key:** one key read extremely often overloads one node. Fixes: a client-side local cache for that key, or replicating it as several keys (`key#1..key#n`) and reading one at random.
- **Big key:** a very large value slows the network and causes latency spikes. Split or compress it.
- **Cache stampede, penetration, avalanche**, and the cache-aside and write-through strategies ([Caching](#system-design-19) · [Local vs distributed cache](#cache-local-vs-distributed)).

**Main trade-off:** consistency versus speed. A distributed cache usually chooses **AP**: during a network partition it keeps serving and accepts stale data.

**One-line summary:** "Each node is an in-memory hash map with LRU and TTL. Keys are spread with consistent hashing or hash slots so adding or removing nodes moves few keys. Each shard has asynchronous replicas for fault tolerance. You must handle hot keys, big keys and stampedes."

@@@ sd-leaderboard | Thiết kế bảng xếp hạng thời gian thực (leaderboard) cho hàng triệu người chơi. / Design a real-time leaderboard for millions of players. | arch | system-design,redis,sorted-set,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** cập nhật điểm liên tục; xem **top 100**; xem **hạng của chính mình** và những người quanh mình; có thể có bảng theo ngày, tuần, mùa. Hàng triệu người chơi, hàng nghìn cập nhật mỗi giây.

**Vì sao không dùng thẳng SQL:** `SELECT COUNT(*) FROM scores WHERE score > :mine` để tính hạng phải quét gần cả bảng cho **mỗi** người xem. Với hàng triệu dòng và tải cao thì quá chậm.

**Cấu trúc chính: Redis Sorted Set** (bên trong là skip list cộng hash table):
```
ZADD   lb:season:12  4820  user:42        # đặt điểm, O(log n)
ZINCRBY lb:season:12 15    user:42        # cộng điểm nguyên tử
ZREVRANGE lb:season:12 0 99 WITHSCORES    # top 100, O(log n + 100)
ZREVRANK  lb:season:12 user:42            # hạng của tôi, O(log n)
ZREVRANGE lb:season:12 (r-5) (r+5)        # những người quanh tôi
```
Mọi thao tác chính đều O(log n), nên một Redis xử lý được hàng chục triệu thành viên.

**Kiến trúc:**
1. Game server gửi sự kiện điểm vào Kafka (giữ thứ tự theo `user_id` bằng message key, [Message key](#kafka-11)).
2. Consumer ghi điểm vào **database** (nguồn sự thật, lưu lịch sử) và cập nhật **Redis Sorted Set** (để đọc nhanh).
3. API đọc top N và hạng từ Redis; top 100 có thể cache thêm vài giây vì ai cũng xem.

**Bảng theo thời gian:** mỗi khoảng một key riêng (`lb:daily:2026-12-23`), đặt TTL để tự xóa. Bảng tuần có thể tạo bằng `ZUNIONSTORE` từ các bảng ngày.

**Khi quá lớn cho một Redis (hàng trăm triệu người chơi):**
- **Chia theo khoảng điểm:** mỗi shard giữ một khoảng điểm. Hạng = số người ở các shard điểm cao hơn + hạng trong shard của mình.
- **Hạng xấp xỉ cho người ở xa top:** nhóm điểm thành các khoảng (histogram), báo "top 12%" thay vì hạng chính xác. Đa số người chơi chấp nhận điều này.
- Top 100 toàn cầu: mỗi shard giữ top 100 của mình, rồi gộp ([Kth largest trong stream](#dsa-kth-largest-stream)).

**Các câu hỏi nối tiếp:**
- **Bằng điểm thì xếp thế nào?** Sorted Set xếp theo thứ tự từ điển của thành viên khi bằng điểm. Muốn "ai đạt trước xếp trên", ghép thời gian vào điểm: `score × 10^10 + (MAX_TS − ts)`, nhưng phải cẩn thận vì Sorted Set dùng số thực double, chỉ chính xác tới 2^53.
- **Gian lận:** chỉ server được ghi điểm, kiểm tra giới hạn hợp lý trước khi ghi.
- **Redis mất dữ liệu:** dựng lại từ database.

**Câu nói ngắn:** "Dùng Redis Sorted Set: ZINCRBY để cập nhật, ZREVRANGE cho top N, ZREVRANK cho hạng của tôi, tất cả O(log n). Database là nguồn sự thật, Kafka nối hai bên. Quy mô cực lớn thì chia theo khoảng điểm và dùng hạng xấp xỉ cho phần đuôi."

### English

**Requirements:** scores update continuously; show the **top 100**; show **my own rank** and the players around me; possibly daily, weekly and seasonal boards. Millions of players, thousands of updates per second.

**Why not plain SQL:** computing a rank with `SELECT COUNT(*) FROM scores WHERE score > :mine` scans most of the table for **every** viewer. With millions of rows and high traffic it is far too slow.

**The core structure: a Redis Sorted Set** (internally a skip list plus a hash table):
```
ZADD   lb:season:12  4820  user:42        # set a score, O(log n)
ZINCRBY lb:season:12 15    user:42        # atomic increment
ZREVRANGE lb:season:12 0 99 WITHSCORES    # top 100, O(log n + 100)
ZREVRANK  lb:season:12 user:42            # my rank, O(log n)
ZREVRANGE lb:season:12 (r-5) (r+5)        # the players around me
```
Every key operation is O(log n), so one Redis handles tens of millions of members.

**Architecture:**
1. Game servers publish score events to Kafka (ordered per `user_id` via the message key, [Message key](#kafka-11)).
2. A consumer writes scores to the **database** (source of truth, history) and updates the **Redis Sorted Set** (fast reads).
3. The API reads top N and ranks from Redis; the top 100 can be cached for a few more seconds because everyone views it.

**Time-windowed boards:** one key per window (`lb:daily:2026-12-23`) with a TTL so it expires. A weekly board can be built with `ZUNIONSTORE` from the daily ones.

**When it outgrows one Redis (hundreds of millions of players):**
- **Shard by score range:** each shard holds a score range. Rank = players in higher-score shards + rank within your own shard.
- **Approximate ranks far from the top:** bucket scores into a histogram and report "top 12%" instead of an exact rank. Most players accept that.
- Global top 100: each shard keeps its own top 100, then merge them ([Kth largest in a stream](#dsa-kth-largest-stream)).

**Follow-up questions:**
- **How are ties ordered?** A Sorted Set orders equal scores by member name. For "earlier achiever ranks higher", fold time into the score: `score × 10^10 + (MAX_TS − ts)`, carefully, because Sorted Set scores are doubles, exact only up to 2^53.
- **Cheating:** only servers write scores, with sanity limits checked before writing.
- **Redis loses data:** rebuild it from the database.

**One-line summary:** "Use a Redis Sorted Set: ZINCRBY to update, ZREVRANGE for top N, ZREVRANK for my rank, all O(log n). The database is the source of truth and Kafka connects them. At extreme scale, shard by score range and give approximate ranks to the long tail."

@@@ sd-job-scheduler | Thiết kế distributed job scheduler: chạy job đúng giờ, không chạy trùng, chịu được node chết. / Design a distributed job scheduler: run jobs on time, never twice, and survive node failures. | arch | system-design,scheduler,distributed-lock,kafka,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** đăng ký job chạy một lần hoặc theo lịch (cron); job chạy **đúng giờ** (sai lệch vài giây chấp nhận được); **không mất job** khi một node chết; **không chạy trùng**, hoặc nếu có thể chạy lại thì job phải idempotent; xem trạng thái và lịch sử; có retry.

**Thành phần:**
1. **Job store (database):** định nghĩa job, lịch, lần chạy tiếp theo (`next_run_at`), trạng thái.
2. **Scheduler:** tìm các job đến hạn và đưa vào hàng đợi.
3. **Hàng đợi (Kafka, RabbitMQ, SQS):** tách việc "đến giờ" khỏi việc "thực thi".
4. **Worker:** lấy việc, chạy, báo kết quả, retry hoặc đưa vào DLQ.

**Mô hình dữ liệu:**
- `job(id, cron_expr, payload, next_run_at, status, max_retries)`
- `job_run(id, job_id, scheduled_at, started_at, finished_at, status, attempt, worker_id)`, với **khóa duy nhất trên `(job_id, scheduled_at)`** để một lần chạy theo lịch không bao giờ bị tạo hai lần.

**Điểm khó 1: nhiều instance scheduler mà không đưa cùng một job vào hai lần.** Dùng `SELECT ... FOR UPDATE SKIP LOCKED` để mỗi instance lấy một nhóm job khác nhau, không chờ nhau:
```sql
SELECT id FROM job
WHERE next_run_at <= now() AND status = 'ACTIVE'
ORDER BY next_run_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
-- trong cùng transaction: insert job_run (unique job_id + scheduled_at), cập nhật next_run_at, rồi publish
```
Cách khác: chia job theo `hash(job_id) % số_partition`, mỗi instance phụ trách một số partition; hoặc bầu một leader (khóa phân tán, [Khóa phân tán](#sd-distributed-lock)).

**Điểm khó 2: ghi database và publish vào hàng đợi cùng nhau.** Dùng **outbox** để không mất job khi chết giữa hai bước ([Outbox](#microservices-4)).

**Điểm khó 3: worker chết giữa chừng.** Worker giữ "lease" có thời hạn và gửi heartbeat. Lease hết hạn thì job được trả lại để worker khác chạy. Vì vậy **job phải idempotent** ([Idempotency](#microservices-5)): có thể chạy lại một phần.

**Điểm khó 4: job dài và quá tải.** Giới hạn số job chạy đồng thời theo loại, có timeout, có retry với backoff và DLQ ([DLQ](#kafka-13)).

**Độ chính xác thời gian:** quét mỗi vài giây cho độ chính xác giây. Muốn chính xác hơn với số lượng lớn thì dùng **timing wheel** trong bộ nhớ cho các job sắp đến hạn, kết hợp database cho job xa.

**Liên hệ kinh nghiệm thực tế:** ở phần backup/restore trong CV, một scheduler theo cron tạo ra lệnh, agent hỏi định kỳ để lấy lệnh, và tiến độ đi qua RabbitMQ. Đó là cùng một mẫu: lập lịch tách khỏi thực thi, trạng thái nằm trong database, và giao tiếp bất đồng bộ.

**Câu nói ngắn:** "Job và lịch nằm trong database, scheduler dùng `FOR UPDATE SKIP LOCKED` để nhiều instance lấy job đến hạn mà không trùng, có khóa duy nhất trên `(job_id, scheduled_at)`. Ghi và publish qua outbox. Worker giữ lease có heartbeat, job phải idempotent, có retry, backoff và DLQ."

### English

**Requirements:** register one-off or recurring (cron) jobs; run them **on time** (a few seconds of drift is fine); **never lose a job** when a node dies; **never run one twice**, or if a rerun is possible the job must be idempotent; show status and history; support retries.

**Components:**
1. **Job store (database):** job definitions, schedules, the next run time (`next_run_at`), status.
2. **Scheduler:** finds due jobs and enqueues them.
3. **Queue (Kafka, RabbitMQ, SQS):** decouples "it's time" from "execute it".
4. **Workers:** take work, run it, report results, retry or send to a DLQ.

**Data model:**
- `job(id, cron_expr, payload, next_run_at, status, max_retries)`
- `job_run(id, job_id, scheduled_at, started_at, finished_at, status, attempt, worker_id)`, with a **unique key on `(job_id, scheduled_at)`** so one scheduled run can never be created twice.

**Hard part 1: several scheduler instances without enqueuing a job twice.** Use `SELECT ... FOR UPDATE SKIP LOCKED` so each instance claims a different batch without waiting:
```sql
SELECT id FROM job
WHERE next_run_at <= now() AND status = 'ACTIVE'
ORDER BY next_run_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
-- same transaction: insert job_run (unique job_id + scheduled_at), update next_run_at, then publish
```
Alternatives: partition jobs by `hash(job_id) % partitions` with each instance owning some partitions, or elect a leader (distributed lock, [Distributed lock](#sd-distributed-lock)).

**Hard part 2: writing to the database and publishing to the queue together.** Use the **outbox** pattern so a crash between the two never loses a job ([Outbox](#microservices-4)).

**Hard part 3: a worker dies mid-job.** Workers hold a time-limited "lease" renewed by heartbeats. When a lease expires, the job is released to another worker. Therefore **jobs must be idempotent** ([Idempotency](#microservices-5)): they may partly run again.

**Hard part 4: long jobs and overload.** Cap concurrency per job type, set timeouts, retry with backoff, and use a DLQ ([DLQ](#kafka-13)).

**Timing precision:** scanning every few seconds gives second-level precision. For finer precision at large volume, keep near-due jobs in an in-memory **timing wheel**, with the database holding jobs further out.

**Link to real experience:** the backup/restore work in the CV had a cron-driven scheduler create commands, agents poll for them, and progress flow through RabbitMQ. It is the same pattern: scheduling separated from execution, state in the database, asynchronous communication.

**One-line summary:** "Jobs and schedules live in the database; the scheduler uses `FOR UPDATE SKIP LOCKED` so several instances claim due jobs without duplicates, with a unique key on `(job_id, scheduled_at)`. Writing and publishing go through an outbox. Workers hold leases with heartbeats, jobs are idempotent, with retries, backoff and a DLQ."

@@@ sd-news-feed | Thiết kế news feed (kiểu Facebook, Twitter): fan-out khi ghi hay khi đọc, xử lý người nổi tiếng. / Design a news feed like Facebook or Twitter: fan-out on write vs read, and handling celebrities. | arch | system-design,feed,fan-out,cache,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** đăng bài; xem feed gồm bài của những người mình theo dõi, mới nhất trước; cuộn trang; tải feed nhanh (dưới khoảng 200 ms). Lượng đọc lớn hơn lượng ghi rất nhiều, ví dụ 100 lần.

**Câu hỏi cốt lõi:** dựng feed **lúc ghi** hay **lúc đọc**?

| | Fan-out khi ghi (push) | Fan-out khi đọc (pull) |
|---|---|---|
| Cách chạy | Khi A đăng bài, đẩy ID bài vào feed (danh sách đã dựng sẵn) của **mọi người theo dõi A** | Khi B mở feed, lấy bài mới của mọi người B theo dõi rồi gộp lại |
| Đọc | Rất nhanh, chỉ đọc danh sách có sẵn | Chậm, phải gộp từ nhiều nguồn |
| Ghi | Tốn: một bài của người có 10 triệu follower là 10 triệu lần ghi | Rẻ |
| Lãng phí | Dựng feed cho cả người không bao giờ mở app | Không |

**Thiết kế lai, câu trả lời mong đợi:**
- Người dùng thường: **push**. Feed của mỗi người là một danh sách ID bài trong Redis (ví dụ giữ 500 bài mới nhất).
- **Người nổi tiếng** (follower quá một ngưỡng): **không push**. Khi B mở feed, lấy feed đã dựng sẵn của B rồi **gộp thêm** bài mới của những người nổi tiếng B theo dõi.
- Người dùng không hoạt động lâu: không dựng sẵn, dựng lại khi họ quay lại.

**Thành phần:**
1. **Post service:** lưu bài (database phân mảnh theo `post_id` hoặc `author_id`), phát sự kiện "có bài mới" vào Kafka.
2. **Fan-out worker:** đọc sự kiện, lấy danh sách follower từ **graph service**, ghi ID bài vào feed cache của từng người.
3. **Feed service:** đọc danh sách ID từ cache, gộp với bài người nổi tiếng, lấy nội dung bài theo lô (multi-get), rồi trả về.
4. **Media:** ảnh và video trên object storage kèm CDN.

**Phân trang:** dùng con trỏ (`before_post_id` hoặc mốc thời gian), không dùng `OFFSET`, vì feed thay đổi liên tục và `OFFSET` gây lặp hoặc sót bài.

**Xếp hạng:** feed thời gian thực thì sắp theo thời gian. Feed có xếp hạng thì thêm một bước chấm điểm (tương tác, độ gần gũi, độ mới) trên vài trăm bài ứng viên.

**Các vấn đề khác:** xóa bài thì phải gỡ khỏi các feed (hoặc lọc lúc đọc); quyền riêng tư (chỉ bạn bè xem) kiểm tra lúc đọc; số like và comment là bộ đếm riêng, chấp nhận trễ.

**Câu nói ngắn:** "Vì đọc nhiều hơn ghi rất nhiều, tôi push ID bài vào feed dựng sẵn trong Redis cho người dùng thường, còn bài của người nổi tiếng thì pull và gộp lúc đọc để tránh fan-out hàng triệu lần ghi. Fan-out chạy bất đồng bộ qua Kafka, phân trang bằng con trỏ."

### English

**Requirements:** post; view a feed of posts from people you follow, newest first; scroll; load fast (under about 200 ms). Reads vastly outnumber writes, say 100 to 1.

**The core question:** build the feed **at write time** or **at read time**?

| | Fan-out on write (push) | Fan-out on read (pull) |
|---|---|---|
| How | When A posts, push the post ID into the prebuilt feed of **everyone following A** | When B opens the feed, fetch recent posts of everyone B follows and merge |
| Reads | Very fast, read a prebuilt list | Slow, merge many sources |
| Writes | Expensive: a post by someone with 10 million followers is 10 million writes | Cheap |
| Waste | Builds feeds for people who never open the app | None |

**The hybrid design, the expected answer:**
- Regular users: **push**. Each user's feed is a list of post IDs in Redis (for example the latest 500).
- **Celebrities** (followers above a threshold): **no push**. When B opens the feed, take B's prebuilt feed and **merge in** recent posts from the celebrities B follows.
- Long-inactive users: no prebuilt feed; rebuild it when they return.

**Components:**
1. **Post service:** stores posts (a database sharded by `post_id` or `author_id`) and publishes a "new post" event to Kafka.
2. **Fan-out workers:** consume the event, fetch followers from the **graph service**, and write the post ID into each follower's feed cache.
3. **Feed service:** reads the ID list from the cache, merges celebrity posts, fetches post content in batches (multi-get), and returns it.
4. **Media:** images and video in object storage behind a CDN.

**Pagination:** use a cursor (`before_post_id` or a timestamp), not `OFFSET`, because the feed changes constantly and `OFFSET` causes duplicates or gaps.

**Ranking:** a chronological feed sorts by time. A ranked feed adds a scoring step (engagement, closeness, recency) over a few hundred candidate posts.

**Other concerns:** deleting a post means removing it from feeds (or filtering at read time); privacy (friends only) is checked at read time; like and comment counts are separate counters that may lag.

**One-line summary:** "Because reads vastly outnumber writes, I push post IDs into prebuilt Redis feeds for regular users, but pull and merge celebrities' posts at read time to avoid millions of writes per post. Fan-out runs asynchronously through Kafka, and pagination uses a cursor."

@@@ sd-food-delivery | Thiết kế ứng dụng giao đồ ăn (kiểu GrabFood, ShopeeFood): đơn hàng, ghép tài xế, theo dõi vị trí. / Design food delivery like GrabFood: orders, driver assignment, live tracking. | arch | system-design,state-machine,geo,saga,grab,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** tìm nhà hàng và món; đặt và thanh toán; nhà hàng xác nhận và chuẩn bị; **ghép tài xế**; theo dõi vị trí tài xế thời gian thực; ước tính thời gian giao (ETA). Ba bên tham gia: khách, nhà hàng, tài xế.

**Khác với gọi xe:** có thêm **nhà hàng** và **thời gian chuẩn bị món**. Gọi tài xế quá sớm thì tài xế chờ; quá muộn thì món nguội. Phần ghép tài xế giống gọi xe ([Ride hailing](#sd-ride-matching)).

**Trái tim của thiết kế: máy trạng thái đơn hàng.**
```
CREATED → PAID → ACCEPTED_BY_RESTAURANT → PREPARING → DRIVER_ASSIGNED
       → PICKED_UP → DELIVERED
(nhánh lỗi) → CANCELLED / REJECTED / REFUNDED
```
Mỗi lần chuyển trạng thái được ghi lại kèm thời điểm, và chỉ những bước chuyển hợp lệ mới được phép. Cập nhật trạng thái dùng điều kiện (`UPDATE ... WHERE status = :expected`) để hai sự kiện đến cùng lúc không làm hỏng trạng thái.

**Thành phần:**
1. **Catalog service:** nhà hàng, thực đơn, giờ mở cửa. Đọc rất nhiều nên cache mạnh; tìm kiếm qua Elasticsearch, có lọc theo vị trí ([Nearby search](#sd-nearby-search)).
2. **Order service:** máy trạng thái ở trên, phát sự kiện mỗi lần đổi trạng thái qua outbox.
3. **Payment:** idempotency key, hoàn tiền khi hủy ([Payment system](#sd-payment-system)).
4. **Dispatch service:** ghép tài xế theo vị trí, hướng đi, số đơn đang mang, và **thời điểm món dự kiến xong**.
5. **Location service:** tài xế gửi vị trí mỗi 3–5 giây vào một kho ghi nhanh (Redis GEO), không ghi từng điểm vào database chính.
6. **Tracking:** đẩy vị trí và trạng thái cho khách qua WebSocket hoặc push notification ([Notification](#sd-notification)).

**Luồng chính là một saga:** đặt đơn → trừ tiền → nhà hàng nhận → ghép tài xế. Nếu nhà hàng từ chối hoặc không ai nhận đơn sau N phút: hủy đơn và hoàn tiền, đó là các bước bù ([Saga](#microservices-3)).

**Ghép tài xế:**
- Tìm tài xế trong bán kính quanh nhà hàng, xếp theo ETA đến nhà hàng.
- Gửi đề nghị cho một tài xế với thời hạn (ví dụ 15 giây). Không nhận thì chuyển người tiếp theo.
- Đánh dấu tài xế "đang được đề nghị" bằng khóa có thời hạn để không gửi một tài xế hai đơn cùng lúc.
- Tối ưu nâng cao: gom nhiều đơn cùng đường (batching).

**Câu nói ngắn:** "Trung tâm là máy trạng thái đơn hàng với bước chuyển có điều kiện, chạy như một saga qua thanh toán, nhà hàng và ghép tài xế, có bước bù hoàn tiền. Vị trí tài xế đi vào Redis GEO, ghép tài xế theo ETA và thời điểm món xong, cập nhật cho khách qua WebSocket."

### English

**Requirements:** search restaurants and dishes; order and pay; the restaurant confirms and prepares; **assign a driver**; track the driver live; estimate delivery time (ETA). Three parties: customer, restaurant, driver.

**How it differs from ride hailing:** there is a **restaurant** and **preparation time**. Dispatch a driver too early and they wait; too late and the food goes cold. Driver matching itself resembles ride hailing ([Ride hailing](#sd-ride-matching)).

**The heart of the design: the order state machine.**
```
CREATED → PAID → ACCEPTED_BY_RESTAURANT → PREPARING → DRIVER_ASSIGNED
       → PICKED_UP → DELIVERED
(failure branches) → CANCELLED / REJECTED / REFUNDED
```
Every transition is recorded with a timestamp, and only valid transitions are allowed. Status updates are conditional (`UPDATE ... WHERE status = :expected`) so two events arriving together cannot corrupt the state.

**Components:**
1. **Catalog service:** restaurants, menus, opening hours. Read-heavy, so cached aggressively; search through Elasticsearch with location filters ([Nearby search](#sd-nearby-search)).
2. **Order service:** the state machine above, publishing an event on every transition through an outbox.
3. **Payment:** idempotency keys, refunds on cancellation ([Payment system](#sd-payment-system)).
4. **Dispatch service:** matches drivers by location, heading, current load and **expected food-ready time**.
5. **Location service:** drivers send their position every 3–5 seconds to a fast write store (Redis GEO), not row by row into the main database.
6. **Tracking:** pushes location and status to customers over WebSocket or push notifications ([Notification](#sd-notification)).

**The main flow is a saga:** place order → charge → restaurant accepts → assign driver. If the restaurant rejects, or nobody accepts within N minutes: cancel and refund, which are the compensating steps ([Saga](#microservices-3)).

**Driver assignment:**
- Find drivers within a radius of the restaurant, ranked by ETA to the restaurant.
- Offer the order to one driver with a deadline (say 15 seconds); on no answer, move to the next.
- Mark the driver as "being offered" with a time-limited lock so one driver never gets two offers at once.
- Advanced: batch several orders along the same route.

**One-line summary:** "The centre is an order state machine with conditional transitions, run as a saga across payment, restaurant and dispatch, with refunds as compensation. Driver locations go into Redis GEO, dispatch ranks drivers by ETA and food-ready time, and customers get updates over WebSocket."

@@@ sd-notification | Thiết kế hệ thống thông báo (push, email, SMS): hàng đợi, retry, chống trùng, tôn trọng tùy chọn người dùng. / Design a notification system (push, email, SMS): queues, retries, deduplication, user preferences. | arch | system-design,notification,kafka,retry,idempotency,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** các service khác gửi thông báo qua nhiều kênh (push trên mobile qua FCM hoặc APNs, email, SMS, trong app); tôn trọng **tùy chọn của người dùng** (tắt kênh, giờ im lặng); **không gửi trùng**; không mất thông báo quan trọng (OTP, giao dịch); chịu được đợt gửi hàng loạt (marketing cho hàng triệu người).

**Thành phần:**
1. **Notification API:** nhận yêu cầu `{user_id, template_id, params, priority, idempotency_key}`, kiểm tra hợp lệ, ghi vào database, rồi đẩy vào hàng đợi. Trả về ngay, không chờ gửi.
2. **Hàng đợi tách theo kênh và độ ưu tiên:** ví dụ `notif.push.high`, `notif.email.low`. OTP không bao giờ phải xếp sau một đợt marketing.
3. **Worker theo kênh:** lấy tùy chọn người dùng và device token, dựng nội dung từ template, gọi nhà cung cấp (FCM, APNs, SES, Twilio).
4. **Lưu trữ:** trạng thái từng thông báo (`QUEUED, SENT, DELIVERED, FAILED`), tùy chọn người dùng, device token, template.
5. **Rate limiter:** theo người dùng (không spam) và theo nhà cung cấp (giới hạn của FCM, SES).

**Chống gửi trùng (câu hỏi rất hay gặp):** hàng đợi giao **ít nhất một lần**, nên worker có thể nhận cùng một message hai lần. Dùng `idempotency_key` với ràng buộc duy nhất, hoặc ghi lại ID đã xử lý trong Redis kèm TTL, rồi kiểm tra trước khi gửi ([Idempotency](#microservices-5) · [Delivery guarantee](#kafka-12)).

**Retry:** lỗi tạm thời (timeout, 5xx, rate limit của nhà cung cấp) thì retry với **exponential backoff có jitter**. Lỗi vĩnh viễn (token không hợp lệ, email không tồn tại) thì không retry, đánh dấu và **xóa token hỏng**. Hết số lần retry thì đưa vào DLQ ([DLQ](#kafka-13)).

**Đợt gửi hàng loạt:** chia danh sách người nhận thành nhiều lô, đưa vào hàng đợi ưu tiên thấp, giới hạn tốc độ theo nhà cung cấp, rải đều theo thời gian và theo múi giờ.

**Theo dõi:** tỷ lệ gửi thành công và tỷ lệ mở theo kênh, độ trễ từ lúc tạo tới lúc gửi, độ sâu hàng đợi, số message trong DLQ.

**Liên hệ kinh nghiệm thực tế:** một pipeline thông báo bất đồng bộ qua Kafka với gửi push qua FCM và có logic retry, như trong dự án Edu App, chính là nền của thiết kế này. Còn thông báo email theo tiến độ backup/restore ở Opswat đi qua RabbitMQ.

**Câu nói ngắn:** "API ghi yêu cầu rồi đẩy vào các hàng đợi tách theo kênh và độ ưu tiên, để OTP không bị kẹt sau marketing. Worker đọc tùy chọn người dùng, dựng template, gọi FCM, APNs hoặc SES. Chống trùng bằng idempotency key, retry có backoff cho lỗi tạm, xóa token hỏng, DLQ cho phần còn lại, và rate limit theo người dùng lẫn nhà cung cấp."

### English

**Requirements:** other services send notifications across channels (mobile push via FCM or APNs, email, SMS, in-app); respect **user preferences** (disabled channels, quiet hours); **never send duplicates**; never lose important notifications (OTPs, transactions); survive bulk sends (marketing to millions).

**Components:**
1. **Notification API:** accepts `{user_id, template_id, params, priority, idempotency_key}`, validates, writes to the database, then enqueues. It returns immediately without waiting for delivery.
2. **Queues split by channel and priority:** for example `notif.push.high`, `notif.email.low`. An OTP must never queue behind a marketing blast.
3. **Channel workers:** load user preferences and device tokens, render the template, call the provider (FCM, APNs, SES, Twilio).
4. **Storage:** per-notification status (`QUEUED, SENT, DELIVERED, FAILED`), user preferences, device tokens, templates.
5. **Rate limiters:** per user (no spam) and per provider (FCM and SES limits).

**Preventing duplicates (a very common question):** queues deliver **at least once**, so a worker may receive a message twice. Use the `idempotency_key` with a unique constraint, or record processed IDs in Redis with a TTL, and check before sending ([Idempotency](#microservices-5) · [Delivery guarantee](#kafka-12)).

**Retries:** transient errors (timeouts, 5xx, provider rate limits) are retried with **exponential backoff and jitter**. Permanent errors (invalid token, non-existent email) are not retried: mark them and **delete the bad token**. After the retry limit, send to a DLQ ([DLQ](#kafka-13)).

**Bulk sends:** split recipients into batches on a low-priority queue, rate-limit per provider, and spread sends over time and across time zones.

**Monitoring:** delivery and open rates per channel, latency from creation to send, queue depth, DLQ size.

**Link to real experience:** an asynchronous notification pipeline through Kafka with FCM push delivery and retry logic, as in the Edu App project, is the base of this design. The backup/restore progress emails at Opswat went through RabbitMQ.

**One-line summary:** "The API records the request and enqueues it on queues split by channel and priority, so OTPs never wait behind marketing. Workers read preferences, render templates and call FCM, APNs or SES. Duplicates are prevented with an idempotency key, transient failures retried with backoff, bad tokens removed, the rest sent to a DLQ, and rate limits applied per user and per provider."

@@@ sd-chat | Thiết kế ứng dụng chat (kiểu Messenger, WhatsApp): WebSocket, thứ tự tin nhắn, trạng thái đã nhận, online. / Design a chat app like Messenger or WhatsApp: WebSocket, message ordering, delivery receipts, presence. | arch | system-design,chat,websocket,kafka,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** chat 1-1 và nhóm; tin nhắn đến **thời gian thực**; **không mất** tin; **đúng thứ tự** trong một cuộc hội thoại; trạng thái gửi, đã nhận, đã đọc; trạng thái online; xem lịch sử; nhận được tin khi offline (qua push).

**Kết nối:** client giữ **kết nối WebSocket lâu dài** tới một **chat gateway**. Một gateway giữ hàng chục nghìn kết nối. Cần một **bảng định tuyến** `user_id → gateway` trong Redis để biết người nhận đang nối vào gateway nào.

**Luồng gửi tin:**
1. A gửi tin qua WebSocket, kèm `client_msg_id` do client tự sinh (để chống trùng khi gửi lại).
2. Chat service gán **số thứ tự tăng dần trong cuộc hội thoại**, lưu tin, rồi trả ACK "đã gửi" cho A.
3. Tra bảng định tuyến: B đang online thì đẩy tới gateway của B, rồi xuống B. B gửi ACK "đã nhận".
4. B offline: gửi push notification ([Notification](#sd-notification)); khi B mở app thì kéo các tin có số thứ tự lớn hơn tin cuối B đã nhận.

**Thứ tự tin nhắn:** không dựa vào đồng hồ của client (lệch giờ). Dùng số thứ tự theo `conversation_id`. Muốn có thứ tự ổn định khi đi qua Kafka thì dùng `conversation_id` làm message key, để mọi tin của một cuộc hội thoại vào cùng một partition ([Message key](#kafka-11)).

**Lưu trữ:** ghi nhiều, đọc theo cuộc hội thoại và theo thời gian. Phù hợp với database dạng wide-column (Cassandra, ScyllaDB) với partition key `conversation_id` và clustering key là số thứ tự. Truy vấn "lấy 50 tin gần nhất" đọc đúng một partition.

**Chat nhóm:** nhóm nhỏ (dưới vài trăm người) thì fan-out tới từng thành viên khi gửi. Nhóm rất lớn hoặc kênh thì người dùng tự kéo tin, giống mô hình feed ([News feed](#sd-news-feed)).

**Trạng thái online:** client gửi heartbeat định kỳ; quá hạn thì coi là offline. Chỉ đẩy thay đổi trạng thái cho bạn bè đang mở cuộc trò chuyện, và gom nhiều thay đổi lại, để tránh bão sự kiện.

**Chịu lỗi:** gateway chết thì client tự kết nối lại tới gateway khác và kéo các tin bị lỡ theo số thứ tự. Nhờ ACK cộng số thứ tự, không mất tin.

**Câu nói ngắn:** "Client giữ WebSocket tới gateway, Redis lưu người dùng đang nối vào gateway nào. Mỗi tin được gán số thứ tự theo cuộc hội thoại, lưu vào Cassandra theo `conversation_id`, đẩy cho người nhận nếu online, nếu không thì gửi push và để client kéo theo số thứ tự khi quay lại. Chống trùng bằng `client_msg_id`, ACK cho từng trạng thái."

### English

**Requirements:** 1-to-1 and group chat; **real-time** delivery; **no lost** messages; **correct order** within a conversation; sent, delivered and read receipts; online presence; history; messages reach offline users (via push).

**Connections:** clients keep a **long-lived WebSocket** to a **chat gateway**. One gateway holds tens of thousands of connections. A **routing table** `user_id → gateway` in Redis tells which gateway a recipient is connected to.

**Sending a message:**
1. A sends over the WebSocket with a client-generated `client_msg_id` (to deduplicate resends).
2. The chat service assigns a **sequence number increasing within the conversation**, stores the message, and acknowledges "sent" to A.
3. Look up the routing table: if B is online, push to B's gateway and down to B. B acknowledges "delivered".
4. If B is offline: send a push notification ([Notification](#sd-notification)); when B opens the app, it pulls messages with sequence numbers above the last one it received.

**Message ordering:** do not rely on client clocks (they drift). Use sequence numbers per `conversation_id`. To keep order through Kafka, use `conversation_id` as the message key so all of a conversation's messages land in one partition ([Message key](#kafka-11)).

**Storage:** write-heavy, read by conversation and time. A wide-column database (Cassandra, ScyllaDB) fits, with `conversation_id` as the partition key and the sequence number as the clustering key. "Fetch the latest 50 messages" reads exactly one partition.

**Group chat:** small groups (up to a few hundred) fan out to each member on send. Very large groups or channels are pulled by users, like the feed model ([News feed](#sd-news-feed)).

**Presence:** clients send periodic heartbeats; missing them means offline. Push presence changes only to friends with the conversation open, and batch changes, to avoid an event storm.

**Fault tolerance:** if a gateway dies, clients reconnect to another and pull missed messages by sequence number. ACKs plus sequence numbers mean nothing is lost.

**One-line summary:** "Clients hold WebSockets to gateways, and Redis maps each user to a gateway. Each message gets a per-conversation sequence number, is stored in Cassandra by `conversation_id`, and is pushed to the recipient if online, otherwise a push notification is sent and the client pulls by sequence number when it returns. Deduplication uses `client_msg_id`, and ACKs drive each receipt."

@@@ sd-web-crawler | Thiết kế web crawler: frontier, lịch sự với từng domain, chống trùng URL và nội dung. / Design a web crawler: the frontier, politeness per domain, deduplicating URLs and content. | arch | system-design,crawler,queue,bloom-filter,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** từ một tập URL gốc, tải hàng tỷ trang; lưu nội dung để đánh chỉ mục; **lịch sự** (không làm sập website người khác, tôn trọng `robots.txt`); không tải trùng; ưu tiên trang quan trọng; cập nhật lại trang theo định kỳ.

**Vòng lặp chính:**
```
URL frontier → fetcher (tải trang) → parser (trích link, nội dung)
     ↑                                         ↓
     └── lọc trùng URL ← chuẩn hóa link ←──────┘
                     nội dung → kiểm tra trùng → lưu trữ (object storage) → indexer
```

**Thành phần và điểm khó:**

**1. URL frontier: không chỉ là một hàng đợi.** Cần hai thứ cùng lúc:
- **Ưu tiên:** trang quan trọng (nhiều link trỏ tới, hay thay đổi) được tải trước. Dùng nhiều hàng đợi theo mức ưu tiên.
- **Lịch sự:** không gửi quá nhiều request tới một domain. Mỗi domain có hàng đợi riêng, và mỗi hàng đợi chỉ được một worker xử lý tại một thời điểm, với khoảng nghỉ giữa các request.

**2. DNS:** tra DNS chậm và có thể thành nút cổ chai. Cần cache DNS riêng.

**3. Lọc trùng URL:** chuẩn hóa trước (chữ thường cho domain, bỏ `#fragment`, sắp xếp tham số, bỏ tham số theo dõi). Với hàng tỷ URL, dùng **Bloom filter** để kiểm tra "đã thấy chưa" với rất ít bộ nhớ, chấp nhận một tỷ lệ nhỏ báo nhầm (bỏ sót vài URL mới), nhưng không bao giờ báo thiếu.

**4. Lọc trùng nội dung:** nhiều URL có cùng nội dung (bản sao, trang mirror). Dùng checksum cho trùng tuyệt đối, và **SimHash** hoặc MinHash cho gần trùng.

**5. Bẫy crawler:** lịch vô tận, URL sinh ra vô hạn, link đệ quy. Giới hạn độ sâu, độ dài URL, và số trang mỗi domain.

**6. Lưu trữ:** nội dung lên object storage (S3); metadata (URL, lần tải cuối, mã HTTP, checksum) vào database phân mảnh theo hash của URL.

**Mở rộng:** nhiều fetcher chạy song song; phân công theo **hash của domain** để mọi URL của một domain do cùng một nhóm worker xử lý. Như vậy việc giữ khoảng nghỉ cho domain đó dễ thực hiện mà không cần khóa phân tán. Đây là một ví dụ của mô hình single-writer theo khóa ([Cô lập dữ liệu giữa luồng](#c8-thread-confinement)).

**Câu nói ngắn:** "Frontier có hai lớp: hàng đợi theo độ ưu tiên và hàng đợi theo domain để giữ lịch sự, tôn trọng robots.txt. Phân công worker theo hash của domain. URL được chuẩn hóa rồi lọc trùng bằng Bloom filter, nội dung lọc trùng bằng checksum và SimHash. Có cache DNS và chống bẫy crawler."

### English

**Requirements:** starting from seed URLs, fetch billions of pages; store content for indexing; be **polite** (do not overload other sites, respect `robots.txt`); avoid duplicate fetches; prioritise important pages; recrawl pages periodically.

**The main loop:**
```
URL frontier → fetcher (download) → parser (extract links, content)
     ↑                                         ↓
     └── URL dedup ← link normalisation ←──────┘
                     content → duplicate check → storage (object store) → indexer
```

**Components and hard parts:**

**1. The URL frontier is more than a queue.** It needs two things at once:
- **Priority:** important pages (many inbound links, change often) are fetched first. Use several queues by priority.
- **Politeness:** never send too many requests to one domain. Each domain has its own queue, handled by one worker at a time, with a delay between requests.

**2. DNS:** lookups are slow and can become a bottleneck. Keep a dedicated DNS cache.

**3. URL deduplication:** normalise first (lowercase the host, drop `#fragment`, sort parameters, drop tracking parameters). At billions of URLs, use a **Bloom filter** to check "seen before?" with very little memory, accepting a small false-positive rate (a few new URLs skipped) but never a false negative.

**4. Content deduplication:** many URLs share content (copies, mirrors). Use a checksum for exact duplicates and **SimHash** or MinHash for near-duplicates.

**5. Crawler traps:** infinite calendars, endlessly generated URLs, recursive links. Cap depth, URL length and pages per domain.

**6. Storage:** content in object storage (S3); metadata (URL, last fetch, HTTP status, checksum) in a database sharded by URL hash.

**Scaling:** many fetchers in parallel, assigned by **domain hash** so one group of workers handles all of a domain's URLs. That makes per-domain delays easy to enforce without a distributed lock. It is an instance of the single-writer-per-key model ([Isolating data between threads](#c8-thread-confinement)).

**One-line summary:** "The frontier has two layers: priority queues, and per-domain queues for politeness, respecting robots.txt. Workers are assigned by domain hash. URLs are normalised and deduplicated with a Bloom filter, content with checksums and SimHash. There is a DNS cache and protection against crawler traps."

@@@ sd-ad-click-aggregation | Thiết kế hệ thống tổng hợp lượt click quảng cáo: đếm theo phút, đúng một lần, dữ liệu đến trễ. / Design ad click aggregation: per-minute counts, exactly-once, late-arriving data. | arch | system-design,stream-processing,kafka,flink,big-tech | qa | System design
### Tiếng Việt

**Yêu cầu:** ghi nhận hàng tỷ lượt click mỗi ngày (có thể hàng trăm nghìn mỗi giây lúc cao điểm); trả lời "quảng cáo X có bao nhiêu click trong phút/giờ này"; top quảng cáo được click nhiều nhất; **số liệu phải chính xác** vì dùng để **tính tiền** nhà quảng cáo; độ trễ vài phút chấp nhận được; lọc click gian lận.

**Vì sao không ghi từng click vào database rồi `COUNT`:** tải ghi quá lớn, và mỗi truy vấn tổng hợp quét hàng tỷ dòng.

**Kiến trúc:**
```
Click → Click API (ghi nhận nhanh) → Kafka (raw clicks, key = ad_id)
      → Stream processing (Flink): gom theo ad_id + cửa sổ 1 phút
      → Kho kết quả tổng hợp (OLAP: ClickHouse, Druid) → Dashboard, billing
      ↘ Lưu click thô (object storage) để đối soát và chạy lại
```

**Các điểm khó:**

**1. Cửa sổ thời gian và dữ liệu đến trễ.** Tổng hợp theo **thời điểm click xảy ra** (event time), không theo thời điểm nhận được. Mobile mất mạng có thể gửi click trễ vài phút. Dùng **watermark** để quyết định khi nào đóng một cửa sổ, và cho phép một khoảng trễ (allowed lateness). Click đến quá trễ thì đi vào luồng sửa lại số liệu sau.

**2. Đúng một lần (tính tiền).** Click không được đếm thiếu hay đếm hai lần:
- Mỗi click có `click_id` duy nhất để lọc trùng (client gửi lại, retry).
- Flink dùng checkpoint kết hợp sink có transaction, hoặc ghi kết quả idempotent theo khóa `(ad_id, minute)` (ghi đè thay vì cộng dồn) ([Delivery guarantee](#kafka-12)).

**3. Hot key.** Một quảng cáo cực hot dồn tải vào một partition. Thêm hậu tố ngẫu nhiên vào key (`ad_id#0..9`), tổng hợp hai tầng, rồi gộp lại.

**4. Đối soát.** Chạy song song một **job batch** trên click thô mỗi giờ hoặc mỗi ngày, so với kết quả của luồng stream. Lệch thì dùng số của batch. Đây là mô hình lambda; hoặc chạy lại toàn bộ từ Kafka theo mô hình kappa.

**5. Lọc gian lận.** Bỏ click lặp từ cùng IP hoặc thiết bị trong thời gian ngắn, click từ bot đã biết, click không có lượt hiển thị tương ứng.

**Lưu trữ kết quả:** cơ sở dữ liệu cột (ClickHouse, Druid) cho truy vấn tổng hợp nhanh theo nhiều chiều (quảng cáo, chiến dịch, quốc gia, thời gian). Top N mỗi phút dùng heap kích thước N ([Kth largest trong stream](#dsa-kth-largest-stream)).

**Câu nói ngắn:** "Click đi vào Kafka với key là ad_id, Flink gom theo cửa sổ một phút dựa trên event time, có watermark cho dữ liệu trễ, rồi ghi idempotent theo (ad_id, phút) vào ClickHouse. Lọc trùng bằng click_id, xử lý hot key bằng hậu tố ngẫu nhiên, và vì đây là tiền nên có job batch đối soát trên click thô."

### English

**Requirements:** record billions of clicks per day (hundreds of thousands per second at peak); answer "how many clicks did ad X get this minute/hour"; top clicked ads; **numbers must be exact** because they **bill** advertisers; a few minutes of delay is acceptable; filter fraudulent clicks.

**Why not write each click to a database and `COUNT`:** the write load is too high, and every aggregate query scans billions of rows.

**Architecture:**
```
Click → Click API (fast ingestion) → Kafka (raw clicks, key = ad_id)
      → Stream processing (Flink): group by ad_id + 1-minute window
      → Aggregate store (OLAP: ClickHouse, Druid) → dashboards, billing
      ↘ Raw clicks stored (object storage) for reconciliation and replay
```

**Hard parts:**

**1. Time windows and late data.** Aggregate by **when the click happened** (event time), not when it arrived. A phone that lost connectivity may send clicks minutes late. Use **watermarks** to decide when to close a window, with some allowed lateness. Clicks arriving too late go to a correction path.

**2. Exactly once (billing).** Clicks must never be under- or double-counted:
- Each click carries a unique `click_id` for deduplication (client resends, retries).
- Flink uses checkpoints with a transactional sink, or writes results idempotently keyed by `(ad_id, minute)` (overwrite rather than add) ([Delivery guarantee](#kafka-12)).

**3. Hot keys.** One very hot ad overloads one partition. Add a random suffix to the key (`ad_id#0..9`), aggregate in two stages, then combine.

**4. Reconciliation.** Run a **batch job** over the raw clicks hourly or daily and compare it with the streaming results; on mismatch, the batch number wins. That is the lambda model; alternatively, replay everything from Kafka in the kappa model.

**5. Fraud filtering.** Drop repeated clicks from the same IP or device within a short time, clicks from known bots, and clicks without a matching impression.

**Result storage:** a columnar database (ClickHouse, Druid) for fast aggregate queries across dimensions (ad, campaign, country, time). Top N per minute uses a size-N heap ([Kth largest in a stream](#dsa-kth-largest-stream)).

**One-line summary:** "Clicks go into Kafka keyed by ad_id; Flink aggregates them into one-minute event-time windows with watermarks for late data and writes idempotently by (ad_id, minute) into ClickHouse. Duplicates are removed by click_id, hot keys handled with random suffixes, and because this is billing, a batch job reconciles against the raw clicks."

@@@ sd-nearby-search | Thiết kế tìm kiếm địa điểm hoặc tài xế gần đây: geohash, quadtree, Redis GEO. / Design nearby search for places or drivers: geohash, quadtree, Redis GEO. | arch | system-design,geo,geohash,quadtree,redis,grab,big-tech | qa | System design
### Tiếng Việt

**Hai bài toán khác nhau, cần nói rõ ngay từ đầu:**
- **Địa điểm** (nhà hàng, cửa hàng): ít thay đổi, đọc rất nhiều, cần lọc thêm (loại, giờ mở cửa, đánh giá).
- **Tài xế:** vị trí đổi mỗi vài giây, ghi rất nhiều, chỉ cần dữ liệu mới nhất.

**Vì sao không truy vấn thẳng theo tọa độ:** `WHERE lat BETWEEN ... AND lng BETWEEN ...` dùng được index cho một chiều, chiều còn lại phải lọc tay trên rất nhiều dòng. Cần một cách biến hai chiều thành một khóa tìm được.

**Cách 1: Geohash.** Chia bản đồ thành lưới, mã hóa mỗi ô thành một chuỗi; chuỗi càng dài thì ô càng nhỏ (6 ký tự khoảng 1,2 km × 0,6 km). Các điểm gần nhau thường có **tiền tố chung**, nên tìm bằng index chuỗi thông thường.
- **Bẫy biên:** hai điểm sát nhau nhưng nằm hai bên đường ranh giới ô có tiền tố khác hẳn. Cách sửa: luôn tìm trong **ô hiện tại cộng 8 ô xung quanh**.
- Ưu điểm: đơn giản, lưu được trong database hoặc Redis thường.

**Cách 2: Quadtree.** Chia bản đồ thành 4 ô, ô nào có quá nhiều điểm thì chia tiếp. Mật độ thích ứng: trung tâm thành phố có ô nhỏ, nông thôn có ô lớn. Thường giữ trong bộ nhớ, phù hợp với dữ liệu ít thay đổi như địa điểm.

**Cách 3: Google S2 hoặc Uber H3.** Lưới cầu hoặc lưới lục giác, tránh méo hình ở gần hai cực và có lân cận đều nhau hơn. Nên nhắc tên để cho thấy bạn biết.

**Cách thực tế nhanh nhất: Redis GEO** (bên trong dùng geohash lưu trong Sorted Set):
```
GEOADD drivers:hcm 106.70 10.77 driver:42                 # cập nhật vị trí
GEOSEARCH drivers:hcm FROMLONLAT 106.70 10.78 BYRADIUS 2 km ASC COUNT 20
```

**Thiết kế cho địa điểm:** PostgreSQL + PostGIS (index không gian GiST) hoặc Elasticsearch `geo_distance`, kết hợp lọc theo loại, giờ mở, và xếp hạng theo khoảng cách cộng đánh giá. Cache kết quả theo ô geohash, vì nhiều người ở cùng khu vực tìm giống nhau.

**Thiết kế cho tài xế:**
- Tài xế gửi vị trí mỗi 3–5 giây vào Redis GEO, phân mảnh theo thành phố hoặc vùng.
- Đặt TTL hoặc dấu thời gian để loại tài xế không còn gửi vị trí (đã tắt app).
- Lịch sử vị trí (nếu cần) đi qua Kafka vào kho lưu trữ riêng, không ghi đồng bộ vào database chính.
- Liên hệ: [Ride hailing](#sd-ride-matching), [Food delivery](#sd-food-delivery).

**Mở rộng phạm vi tìm:** bắt đầu với bán kính nhỏ; không đủ kết quả thì mở rộng dần (geohash ngắn hơn một ký tự, tức ô lớn hơn).

**Câu nói ngắn:** "Biến tọa độ hai chiều thành khóa một chiều bằng geohash, tìm trong ô hiện tại và 8 ô xung quanh để tránh lỗi biên. Địa điểm tĩnh thì dùng PostGIS hoặc Elasticsearch, có cache theo ô. Tài xế đổi vị trí liên tục thì dùng Redis GEO với TTL, phân mảnh theo thành phố. Có thể nhắc quadtree cho mật độ không đều, và S2 hoặc H3."

### English

**Two different problems, worth stating up front:**
- **Places** (restaurants, shops): rarely change, read-heavy, need extra filters (category, opening hours, rating).
- **Drivers:** position changes every few seconds, write-heavy, only the latest value matters.

**Why not query coordinates directly:** `WHERE lat BETWEEN ... AND lng BETWEEN ...` can use an index on one dimension, and the other must be filtered by hand over many rows. You need a way to turn two dimensions into one searchable key.

**Approach 1: Geohash.** Divide the map into a grid and encode each cell as a string; longer strings mean smaller cells (6 characters is about 1.2 km × 0.6 km). Nearby points usually share a **common prefix**, so an ordinary string index finds them.
- **Edge trap:** two points side by side across a cell boundary can have completely different prefixes. Fix: always search the **current cell plus its 8 neighbours**.
- Pros: simple, works in a normal database or Redis.

**Approach 2: Quadtree.** Split the map into 4 cells, and split any cell holding too many points again. Density adapts: small cells downtown, large ones in the countryside. Usually kept in memory, suiting rarely changing data such as places.

**Approach 3: Google S2 or Uber H3.** Spherical or hexagonal grids that avoid distortion near the poles and give more uniform neighbours. Worth naming to show awareness.

**The quickest practical option: Redis GEO** (internally geohash in a Sorted Set):
```
GEOADD drivers:hcm 106.70 10.77 driver:42                 # update position
GEOSEARCH drivers:hcm FROMLONLAT 106.70 10.78 BYRADIUS 2 km ASC COUNT 20
```

**Design for places:** PostgreSQL + PostGIS (GiST spatial index) or Elasticsearch `geo_distance`, combined with filters on category and opening hours, and ranking by distance plus rating. Cache results per geohash cell, since nearby users search similarly.

**Design for drivers:**
- Drivers send positions every 3–5 seconds into Redis GEO, sharded by city or region.
- Use a TTL or timestamp to drop drivers who stopped reporting (app closed).
- Location history, if needed, flows through Kafka to separate storage, never written synchronously to the main database.
- Related: [Ride hailing](#sd-ride-matching), [Food delivery](#sd-food-delivery).

**Widening the search:** start with a small radius; if there are too few results, widen gradually (a geohash one character shorter, i.e. a bigger cell).

**One-line summary:** "Turn 2D coordinates into a 1D key with geohash, and search the current cell plus its 8 neighbours to avoid boundary errors. Static places use PostGIS or Elasticsearch with per-cell caching. Constantly moving drivers use Redis GEO with a TTL, sharded by city. Mention quadtrees for uneven density, and S2 or H3."
