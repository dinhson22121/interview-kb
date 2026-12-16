@@@ ai-livecoding-with-ai | Phỏng vấn live coding được dùng AI: làm thế nào để thể hiện tốt? / A live-coding interview where AI is allowed: how to perform well. | ai | live-coding,ai-assisted,interview,prompting,testing,agapi | qa | AI-assisted development
### Tiếng Việt

**Trả lời ngắn:** Khi cho phép dùng AI, người phỏng vấn **không chấm tốc độ gõ code**. Họ chấm: bạn **phân rã vấn đề** thế nào, **điều khiển AI** ra sao (prompt, ngữ cảnh, chia nhỏ), bạn có **đọc, kiểm chứng và phản biện** kết quả không, có **test** không, và **giải thích** được từng dòng không. Người giỏi dùng AI là người **làm chủ** nó, không phải người dán nguyên đáp án. Đây là chiến lược, không phải số liệu đã kiểm chứng; một phần ví dụ code kèm bài [Làm mẫu: chuyển tiền](#lc-wallet-transfer) đã chạy thật.

**1. Trước buổi phỏng vấn (chuẩn bị, 30 phút)**

- Mở sẵn **dự án rỗng chạy được**: Java (Maven/Gradle + JUnit 5) hoặc Go (`go mod init` + `go test`). Kiểm tra build và chạy test đều xanh **trước** khi vào phòng.
- Đăng nhập sẵn công cụ AI mà bạn định dùng; **hỏi trước** trong email hoặc đầu buổi: được dùng công cụ nào, có chia sẻ màn hình không, ngôn ngữ nào.
- Laptop cắm sạc, mạng ổn định, **phương án dự phòng** (điện thoại phát 4G, thiết bị thứ hai để vào lại Meet). Cỡ chữ IDE đủ to để người xem đọc được; đóng thông báo và tab riêng tư.
- **Không dán mã hoặc dữ liệu thật của công ty cũ** (Opswat, DXC) vào AI; dùng ví dụ giả.

**2. Quy trình 6 bước trong buổi live coding**

1. **Làm rõ đề (2–3 phút), nói to:** đầu vào/ra, ràng buộc, trường hợp biên, quy mô, đa luồng hay không, lưu ở đâu. Ví dụ "Số tiền kiểu gì? Có retry không? Có nhiều thread không?"
2. **Nêu kế hoạch ngắn** trước khi gõ: cấu trúc dữ liệu, các bước, độ phức tạp, rủi ro chính.
3. **Viết test hoặc ví dụ chấp nhận trước** (hợp với người có nền tảng testing): vài ca chính + ca biên. Test vừa là đặc tả vừa là **mục tiêu để AI nhắm tới** và cách bạn kiểm chứng.
4. **Prompt AI có ngữ cảnh, theo từng phần nhỏ:** đưa chữ ký hàm, ràng buộc, bất biến (invariants), yêu cầu "đề xuất kế hoạch trước, rồi viết từng phần". Xem [Prompt hiệu quả](#ai-tools-14).
5. **Đọc từng dòng, phản biện, chạy test:** hỏi lại AI hoặc tự sửa. Nói to bạn đang kiểm tra gì ("mình kiểm tra việc dùng `double` cho tiền... nên đổi sang `long` đơn vị nhỏ nhất"). **Bắt được lỗi của AI là điểm cộng lớn.**
6. **Chốt:** chạy hết test, nói độ phức tạp, đánh đổi, cái chưa làm, và bước tiếp theo nếu có thêm thời gian (lưu DB, đa luồng, quan sát).

**3. Mẫu prompt (tiếng Anh, vì buổi phỏng vấn dùng tiếng Anh)**

```
Context: Java 21, no frameworks. I'm implementing an in-memory wallet service.
Task: write method `Result transfer(String idempotencyKey, String from, String to, long amountMinor)`.
Constraints: amounts are long minor units; reject amount <= 0 and from == to;
the same idempotencyKey must not move money twice; must be thread-safe and deadlock-free.
First propose a short design and list edge cases. Don't write code yet.
```

Sau khi đồng ý thiết kế: "Now implement only the lock ordering part", rồi "Now write JUnit 5 tests for these edge cases". **Nhỏ, kiểm chứng được, từng bước.**

**4. Những sai lầm làm mất điểm**

- Dán nguyên đáp án dài mà **không giải thích được**; gõ im lặng trong khi AI "nghĩ" (hãy **nói ra suy nghĩ**).
- Tin vô điều kiện: API không tồn tại (hallucination), `double` cho tiền, quên idempotency, không xử lý đa luồng, không kiểm tra null/overflow, test chỉ có "happy path" ([Review code do AI sinh](#ai-dev-review)).
- Cãi nhau với AI quá lâu; hãy **đặt giới hạn thời gian**, tự tay sửa khi nhanh hơn.
- Phụ thuộc AI cho cả những thứ cơ bản (cú pháp, cấu trúc dữ liệu): người phỏng vấn có thể hỏi "không có AI thì bạn làm thế nào?". Hãy sẵn sàng **tự viết lõi** thuật toán.
- Không đề cập cách bạn dùng AI trong công việc thật: chuẩn bị câu trả lời ([Dùng AI coding trong công việc](#ai-tools-13)).

**5. Cụm từ hữu ích khi nói tiếng Anh** (xem thêm [Gói tiếng Anh cho AGAPI](#en-agapi-pack))

- "Before I code, let me clarify a few assumptions."
- "I'll start with the tests so we agree on behavior."
- "I'm going to ask the AI for a design first, then review it."
- "The AI suggested X, but I don't trust it here because... so I'll change it to Y."
- "Let me run the tests and see which case fails."
- "Given more time, I'd add persistence, observability, and load tests."

**6. Câu trả lời tốt nếu bị hỏi "bạn dùng AI thế nào?"**

"Mình dùng AI như một đồng nghiệp junior rất nhanh: mình định nghĩa vấn đề và tiêu chí chấp nhận bằng test, giao từng phần nhỏ, và **luôn review, chạy test** trước khi nhận. Mình không đưa dữ liệu nhạy cảm vào, và chịu trách nhiệm cho mọi dòng được merge." Xem [Quy trình làm việc với AI agent](#ai-dev-workflow) · [Ngữ cảnh cho AI coding](#ai-dev-context) · [Vibe coding và kỹ thuật có AI hỗ trợ](#ai-dev-vibe-coding).

### English

**Short answer:** When AI is allowed, the interviewer is **not grading typing speed**. They assess how you **decompose the problem**, how you **steer the AI** (prompts, context, small steps), whether you **read, verify and challenge** its output, whether you **test**, and whether you can **explain every line**. The strong candidate **owns** the AI rather than pasting its answer. This is a strategy, not a measured result; the code in the companion article [Worked example: money transfer](#lc-wallet-transfer) was actually run.

**1. Before the interview (prepare, 30 minutes)**

- Have an **empty, runnable project** ready: Java (Maven/Gradle + JUnit 5) or Go (`go mod init` + `go test`). Confirm build and tests are green **before** the call.
- Be signed in to the AI tool you plan to use; **ask beforehand** (in your reply or at the start) which tools are allowed, whether you share your screen, and which language to use.
- Laptop on charger, stable connection, a **fallback** (phone hotspot, a second device to rejoin Meet). IDE font large enough for viewers; close notifications and private tabs.
- **Never paste real code or data from former employers** (Opswat, DXC) into an AI; use invented examples.

**2. A six-step process for the live session**

1. **Clarify the task (2–3 minutes), out loud:** inputs/outputs, constraints, edge cases, scale, threading, storage. For example "What type are amounts? Can requests be retried? Multiple threads?"
2. **State a short plan** before typing: data structures, steps, complexity, main risks.
3. **Write tests or acceptance examples first** (a good fit if you have a testing background): a few main cases plus edge cases. Tests are both the specification and the **target for the AI**, and your way to verify.
4. **Prompt the AI with context, in small pieces:** give the signature, constraints and invariants, and ask it to "propose a plan first, then write one piece at a time". See [Effective prompts](#ai-tools-14).
5. **Read every line, challenge it, run the tests:** ask the AI again or fix it yourself. Say what you are checking ("I'm checking the use of `double` for money... I'll change it to `long` minor units"). **Catching an AI mistake scores highly.**
6. **Wrap up:** run all tests, state complexity, trade-offs, what you left out, and next steps given more time (persistence, concurrency, observability).

**3. Prompt template**

```
Context: Java 21, no frameworks. I'm implementing an in-memory wallet service.
Task: write method `Result transfer(String idempotencyKey, String from, String to, long amountMinor)`.
Constraints: amounts are long minor units; reject amount <= 0 and from == to;
the same idempotencyKey must not move money twice; must be thread-safe and deadlock-free.
First propose a short design and list edge cases. Don't write code yet.
```

After agreeing on the design: "Now implement only the lock ordering part", then "Now write JUnit 5 tests for these edge cases". **Small, verifiable, step by step.**

**4. Mistakes that cost points**

- Pasting a long answer you **cannot explain**; typing in silence while the AI "thinks" (**think out loud**).
- Blind trust: non-existent APIs (hallucinations), `double` for money, missing idempotency, ignoring concurrency, no null/overflow checks, tests that cover only the happy path ([Reviewing AI-generated code](#ai-dev-review)).
- Arguing with the AI for too long; **time-box it** and fix it yourself when that is faster.
- Depending on AI for basics (syntax, data structures): the interviewer may ask "how would you do it without AI?" Be ready to **write the core** of the algorithm yourself.
- Not mentioning how you use AI in real work: prepare an answer ([Using AI coding tools at work](#ai-tools-13)).

**5. Useful phrases** (see also [English pack for AGAPI](#en-agapi-pack))

- "Before I code, let me clarify a few assumptions."
- "I'll start with the tests so we agree on behavior."
- "I'm going to ask the AI for a design first, then review it."
- "The AI suggested X, but I don't trust it here because... so I'll change it to Y."
- "Let me run the tests and see which case fails."
- "Given more time, I'd add persistence, observability, and load tests."

**6. A good answer to "How do you use AI?"**

"I treat AI like a very fast junior colleague: I define the problem and acceptance criteria as tests, delegate small pieces, and **always review and run the tests** before accepting. I do not feed it sensitive data, and I take responsibility for every line I merge." See [Working with an AI agent](#ai-dev-workflow) · [Context for AI coding](#ai-dev-context) · [Vibe coding vs AI-assisted engineering](#ai-dev-vibe-coding).

@@@ lc-wallet-transfer | Làm mẫu live coding: chuyển tiền giữa hai ví (idempotent, thread-safe, không deadlock) kèm test. / Worked live-coding example: transfer money between two wallets (idempotent, thread-safe, deadlock-free) with tests. | coding | wallet,transfer,idempotency,concurrency,deadlock,testing,payments,agapi | qa | Coding
### Tiếng Việt

**Đề:** viết dịch vụ ví trong bộ nhớ có `transfer(key, from, to, amount)`: không âm tiền, không chuyển trùng khi client retry (idempotency), an toàn đa luồng, không deadlock. Đây là kiểu đề rất hợp một vị trí backend liên quan **thanh toán** (mô tả tuyển dụng của AGAPI trên các trang việc làm bên thứ ba nhắc ví/giao dịch thời gian thực; đây chỉ là suy đoán chưa xác nhận, không phải đề thật).

**1. Câu hỏi làm rõ nên hỏi**

Số tiền kiểu gì (dùng **số nguyên đơn vị nhỏ nhất**, không dùng `double`)? Nhiều tiền tệ không? Bao nhiêu thread? Retry thì trả lại kết quả cũ hay lỗi? Đổi cùng `key` nhưng khác tham số thì sao? Có cần lưu vào DB không (ở đây không, chỉ bộ nhớ)?

**2. Quyết định thiết kế**

- **Tiền là `long` đơn vị nhỏ nhất** (xu), tránh sai số dấu phẩy động.
- **Kiểm tra đầu vào:** `amount > 0`, `from != to`, tài khoản phải tồn tại.
- **Idempotency:** lưu kết quả theo `key`; gọi lại cùng `key` trả kết quả cũ, **không chuyển lần hai**. Dùng `FutureTask` trong `ConcurrentHashMap` để 200 request đồng thời cùng `key` chỉ **một** cái thực sự chạy, các cái khác chờ kết quả. Lỗi (ví dụ tài khoản không tồn tại) thì **gỡ key** để cho phép thử lại.
- **Khóa hai tài khoản theo thứ tự cố định** (so sánh `id`) để **tránh deadlock**: nếu A→B và B→A cùng lúc mà mỗi bên khóa "tài khoản nguồn trước" thì mỗi bên giữ một khóa và chờ khóa kia ([Deadlock](#concurrency-17)).
- Giữ khóa **ngắn**, không I/O bên trong ([synchronized chậm](#jc-synchronized-contention)).

**3. Code (Java 21, đã chạy)**

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.locks.ReentrantLock;

public class Wallet {
    enum Status { OK, INSUFFICIENT_FUNDS }
    record Result(Status status, long fromBalance, long toBalance) {}

    static final class Account {
        final String id; long balance; final ReentrantLock lock = new ReentrantLock();
        Account(String id, long balance) { this.id = id; this.balance = balance; }
    }

    private final Map<String, Account> accounts = new ConcurrentHashMap<>();
    private final ConcurrentMap<String, FutureTask<Result>> done = new ConcurrentHashMap<>();

    void open(String id, long balance) {
        if (balance < 0) throw new IllegalArgumentException("negative opening balance");
        if (accounts.putIfAbsent(id, new Account(id, balance)) != null) throw new IllegalStateException("exists: " + id);
    }
    private Account acct(String id) {
        Account a = accounts.get(id);
        if (a == null) throw new NoSuchElementException("no account " + id);
        return a;
    }

    Result transfer(String key, String from, String to, long amount) throws Exception {
        if (amount <= 0) throw new IllegalArgumentException("amount must be > 0");
        if (from.equals(to)) throw new IllegalArgumentException("same account");
        FutureTask<Result> task = new FutureTask<>(() -> doTransfer(from, to, amount));
        FutureTask<Result> existing = done.putIfAbsent(key, task);
        if (existing == null) { task.run(); existing = task; }
        try { return existing.get(); }
        catch (ExecutionException e) { done.remove(key, existing); throw (Exception) e.getCause(); }
    }

    private Result doTransfer(String from, String to, long amount) {
        Account a = acct(from), b = acct(to);
        Account first = a.id.compareTo(b.id) < 0 ? a : b, second = first == a ? b : a;  // fixed lock order
        first.lock.lock();
        try {
            second.lock.lock();
            try {
                if (a.balance < amount) return new Result(Status.INSUFFICIENT_FUNDS, a.balance, b.balance);
                a.balance -= amount; b.balance += amount;
                return new Result(Status.OK, a.balance, b.balance);
            } finally { second.lock.unlock(); }
        } finally { first.lock.unlock(); }
    }
}
```

**4. Các ca test (đã chạy, 10 ca đều qua)**

| # | Ca | Kỳ vọng |
|---|---|---|
| 1 | A=100, B=50, chuyển 30 | A=70, B=80, `OK` |
| 2 | Gọi lại cùng `key` | số dư **không đổi** |
| 3 | Chuyển 1000 khi chỉ có 70 | `INSUFFICIENT_FUNDS`, số dư giữ nguyên |
| 4 | Số tiền 0 và âm | `IllegalArgumentException` |
| 5 | Chuyển cho chính mình | `IllegalArgumentException` |
| 6 | Tài khoản không tồn tại | `NoSuchElementException` |
| 7 | Tổng tiền sau chuỗi ca tuần tự | không đổi (150) |
| 8 | 8 thread × 20.000 lần chuyển ngẫu nhiên giữa 6 tài khoản (kể cả chiều ngược nhau) | tổng **bảo toàn**, không số dư âm, **không treo** (khoảng 300 ms trên máy 2 CPU, một lần chạy) |
| 9 | 200 request đồng thời cùng một `key`, 16 thread | tiền chỉ chuyển **một lần** (A=900, B=100) |

Mình cũng thử **bỏ thứ tự khóa** (luôn khóa tài khoản nguồn trước): ca 8 **treo** (sau 20 giây vẫn chưa kết thúc và phải ngắt), đúng như lý thuyết deadlock. Chạy bằng `assert` thuần để chạy ở bất kỳ đâu; khi phỏng vấn viết thành JUnit 5 (`@Test`, `assertEquals`, `assertThrows`) theo cùng danh sách ca ([JUnit 5](#test-junit5)).

**5. Bản Go (đã chạy với `go test -race`)**

```go
func (b *Bank) Transfer(key, from, to string, amt int64) error {
    if amt <= 0 || from == to { return errors.New("invalid") }
    b.mu.Lock()
    if err, ok := b.done[key]; ok { b.mu.Unlock(); return err }   // idempotent replay
    b.mu.Unlock()
    a, c := b.accounts[from], b.accounts[to]
    first, second := a, c
    if first.ID > second.ID { first, second = second, first }      // fixed lock order
    first.mu.Lock();  defer first.mu.Unlock()
    second.mu.Lock(); defer second.mu.Unlock()
    b.mu.Lock(); defer b.mu.Unlock()
    if err, ok := b.done[key]; ok { return err }                   // re-check under locks
    var err error
    if a.Balance < amt { err = ErrInsufficient } else { a.Balance -= amt; c.Balance += amt }
    b.done[key] = err
    return err
}
```

Bản Go đơn giản hơn: **lưu cả kết quả lỗi** (ví dụ thiếu tiền) theo `key`, nên gọi lại trả đúng lỗi cũ (một lựa chọn thiết kế khác với bản Java, nơi chỉ lỗi ngoại lệ mới cho phép thử lại). Hai test (`TestTransfer`, `TestConcurrentConserved`) qua cùng cờ `-race`. Phần map tài khoản không đồng bộ vì ở đây chỉ mở tài khoản trước khi chạy.

**6. Hạn chế đã biết và câu hỏi mở rộng người phỏng vấn có thể hỏi**

- **Chỉ trong bộ nhớ:** mất khi restart. Cách làm thật: **một transaction DB**, khóa hai dòng theo thứ tự `id` (`SELECT ... FOR UPDATE ORDER BY id`) hoặc cập nhật có điều kiện `UPDATE ... SET balance = balance - ? WHERE id = ? AND balance >= ?`; **khóa duy nhất trên idempotency key** để chặn trùng; ghi **bút toán** thay vì chỉ sửa số dư ([Lost update](#jpa-lost-update) · [Sổ cái bút toán kép](#sd-double-entry) · [Hệ thống thanh toán](#sd-payment-system)).
- **Cùng `key` nhưng khác tham số** hiện được coi là lần gọi lại; hệ thống thật nên **từ chối** (409) bằng cách lưu băm của yêu cầu ([Idempotency](#microservices-5)).
- **Bộ nhớ `done` tăng vô hạn:** cần TTL hoặc xóa theo hạn.
- **Tràn số:** dùng `Math.addExact` khi cộng; **nhiều tiền tệ:** tách theo tiền tệ hoặc dùng `BigDecimal` với quy tắc làm tròn.
- **Đọc số dư không khóa** chỉ an toàn sau khi các thread đã kết thúc (như trong test); ở production cần khóa hoặc `volatile`/snapshot.
- **Nhiều dịch vụ (ví và đối tác):** không còn một transaction, dùng [Saga](#microservices-3) với [isolation bằng semantic lock](#dt-saga-isolation), [Outbox](#microservices-4) và [đối soát](#fin-reconciliation).

**7. Cách trình bày khi live coding**

Làm rõ đề, viết bảng ca test, rồi mới code; nêu **vì sao khóa theo thứ tự** và **vì sao `long`**. Nếu dùng AI, bắt nó giải thích rồi tự kiểm tra hai điểm này vì đây là chỗ AI hay sai ([Live coding với AI](#ai-livecoding-with-ai)).

### English

**Task:** write an in-memory wallet service with `transfer(key, from, to, amount)`: no negative balances, no duplicate transfer when the client retries (idempotency), thread-safe, deadlock-free. This is a good fit for a backend role involving **payments** (AGAPI's job ads on third-party job boards mention wallets and real-time transactions; that is an unconfirmed guess, not the actual task).

**1. Clarifying questions to ask**

What type are amounts (use **integer minor units**, never `double`)? Multiple currencies? How many threads? On a retry, return the earlier result or an error? Same `key` but different parameters? Must it persist to a DB (here no, memory only)?

**2. Design decisions**

- **Money as `long` minor units** (cents), avoiding floating-point error.
- **Validate input:** `amount > 0`, `from != to`, accounts must exist.
- **Idempotency:** store the result by `key`; a repeat call with the same `key` returns the earlier result and **does not move money again**. A `FutureTask` in a `ConcurrentHashMap` makes 200 concurrent requests with one `key` run **once**, the others wait for the result. On an exception (for example unknown account) **remove the key** so a retry is allowed.
- **Lock both accounts in a fixed order** (compare `id`) to **avoid deadlock**: if A→B and B→A run together and each locks "source first", each holds one lock and waits for the other ([Deadlock](#concurrency-17)).
- Keep locks **short**, no I/O inside ([slow synchronized](#jc-synchronized-contention)).

**3. Code (Java 21, run)**

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.locks.ReentrantLock;

public class Wallet {
    enum Status { OK, INSUFFICIENT_FUNDS }
    record Result(Status status, long fromBalance, long toBalance) {}

    static final class Account {
        final String id; long balance; final ReentrantLock lock = new ReentrantLock();
        Account(String id, long balance) { this.id = id; this.balance = balance; }
    }

    private final Map<String, Account> accounts = new ConcurrentHashMap<>();
    private final ConcurrentMap<String, FutureTask<Result>> done = new ConcurrentHashMap<>();

    void open(String id, long balance) {
        if (balance < 0) throw new IllegalArgumentException("negative opening balance");
        if (accounts.putIfAbsent(id, new Account(id, balance)) != null) throw new IllegalStateException("exists: " + id);
    }
    private Account acct(String id) {
        Account a = accounts.get(id);
        if (a == null) throw new NoSuchElementException("no account " + id);
        return a;
    }

    Result transfer(String key, String from, String to, long amount) throws Exception {
        if (amount <= 0) throw new IllegalArgumentException("amount must be > 0");
        if (from.equals(to)) throw new IllegalArgumentException("same account");
        FutureTask<Result> task = new FutureTask<>(() -> doTransfer(from, to, amount));
        FutureTask<Result> existing = done.putIfAbsent(key, task);
        if (existing == null) { task.run(); existing = task; }
        try { return existing.get(); }
        catch (ExecutionException e) { done.remove(key, existing); throw (Exception) e.getCause(); }
    }

    private Result doTransfer(String from, String to, long amount) {
        Account a = acct(from), b = acct(to);
        Account first = a.id.compareTo(b.id) < 0 ? a : b, second = first == a ? b : a;  // fixed lock order
        first.lock.lock();
        try {
            second.lock.lock();
            try {
                if (a.balance < amount) return new Result(Status.INSUFFICIENT_FUNDS, a.balance, b.balance);
                a.balance -= amount; b.balance += amount;
                return new Result(Status.OK, a.balance, b.balance);
            } finally { second.lock.unlock(); }
        } finally { first.lock.unlock(); }
    }
}
```

**4. Test cases (run, all 10 checks passed)**

| # | Case | Expected |
|---|---|---|
| 1 | A=100, B=50, transfer 30 | A=70, B=80, `OK` |
| 2 | Repeat the same `key` | balances **unchanged** |
| 3 | Transfer 1000 when only 70 | `INSUFFICIENT_FUNDS`, balances unchanged |
| 4 | Amount 0 and negative | `IllegalArgumentException` |
| 5 | Transfer to self | `IllegalArgumentException` |
| 6 | Unknown account | `NoSuchElementException` |
| 7 | Total after the sequential cases | unchanged (150) |
| 8 | 8 threads × 20,000 random transfers across 6 accounts (including opposite directions) | total **conserved**, no negative balance, **no hang** (about 300 ms on a 2-CPU machine, one run) |
| 9 | 200 concurrent requests with one `key`, 16 threads | money moves **once** (A=900, B=100) |

I also tried **removing the lock ordering** (always lock the source first): case 8 **hangs** (still not finished after 20 seconds and had to be killed), exactly as deadlock theory predicts. It uses plain asserts so it runs anywhere; in the interview write it as JUnit 5 (`@Test`, `assertEquals`, `assertThrows`) with the same list of cases ([JUnit 5](#test-junit5)).

**5. Go version (run with `go test -race`)**

```go
func (b *Bank) Transfer(key, from, to string, amt int64) error {
    if amt <= 0 || from == to { return errors.New("invalid") }
    b.mu.Lock()
    if err, ok := b.done[key]; ok { b.mu.Unlock(); return err }   // idempotent replay
    b.mu.Unlock()
    a, c := b.accounts[from], b.accounts[to]
    first, second := a, c
    if first.ID > second.ID { first, second = second, first }      // fixed lock order
    first.mu.Lock();  defer first.mu.Unlock()
    second.mu.Lock(); defer second.mu.Unlock()
    b.mu.Lock(); defer b.mu.Unlock()
    if err, ok := b.done[key]; ok { return err }                   // re-check under locks
    var err error
    if a.Balance < amt { err = ErrInsufficient } else { a.Balance -= amt; c.Balance += amt }
    b.done[key] = err
    return err
}
```

The Go version is simpler: it **stores the error outcome too** (for example insufficient funds) per `key`, so a repeat returns the same error (a different design choice from the Java version, where only exceptions allow a retry). Both tests (`TestTransfer`, `TestConcurrentConserved`) pass with the `-race` flag. The account map is unsynchronised because accounts are opened before the concurrent phase.

**6. Known limitations and follow-ups an interviewer may ask**

- **In-memory only:** lost on restart. The real approach: **one DB transaction**, lock both rows in `id` order (`SELECT ... FOR UPDATE ORDER BY id`) or a conditional update `UPDATE ... SET balance = balance - ? WHERE id = ? AND balance >= ?`; a **unique constraint on the idempotency key** to block duplicates; write **ledger entries** rather than just editing balances ([Lost update](#jpa-lost-update) · [Double-entry ledger](#sd-double-entry) · [Payment system](#sd-payment-system)).
- **Same `key` with different parameters** is currently treated as a replay; a real system should **reject** it (409) by storing a hash of the request ([Idempotency](#microservices-5)).
- **`done` grows without bound:** needs a TTL or expiry.
- **Overflow:** use `Math.addExact` when adding; **multiple currencies:** separate by currency or use `BigDecimal` with rounding rules.
- **Reading a balance without a lock** is only safe after threads finish (as in the test); in production use a lock or `volatile`/snapshot.
- **Several services (wallet and partner):** there is no single transaction anymore, use a [Saga](#microservices-3) with [isolation through a semantic lock](#dt-saga-isolation), the [Outbox](#microservices-4) and [reconciliation](#fin-reconciliation).

**7. How to present it in a live session**

Clarify, write the table of test cases, then code; explain **why lock ordering** and **why `long`**. If you use AI, make it explain those two points and verify them yourself, because that is where AI often goes wrong ([Live coding with AI](#ai-livecoding-with-ai)).

@@@ test-backend-strategy | Chiến lược test cho backend (Java/Spring): unit, slice, integration, Testcontainers, mock và các bẫy. / Testing strategy for a Java/Spring backend: unit, slice, integration, Testcontainers, mocks and pitfalls. | spring | testing,mockito,testcontainers,webmvctest,datajpatest,flaky,agapi | qa | Testing
### Tiếng Việt

**Trả lời ngắn:** Test tốt là test **nhanh, ổn định, chỉ rõ lỗi ở đâu và không dính chặt vào cách cài đặt**. Chiến lược: nhiều **unit test** cho logic nghiệp vụ, **slice test** cho từng lớp Spring, ít **integration test** nhưng dùng **hạ tầng thật** (Testcontainers) cho phần dễ sai (SQL, transaction, Kafka), và rất ít end-to-end. Phần này theo tài liệu Spring/JUnit/Mockito/Testcontainers, chưa chạy trong môi trường này.

**1. Tháp test và phạm vi từng tầng**

| Tầng | Công cụ | Kiểm tra gì | Tốc độ |
|---|---|---|---|
| Unit | JUnit 5, Mockito/fake | Logic thuần, quy tắc nghiệp vụ, ca biên | mili giây |
| Slice | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest` | Một lớp: controller (HTTP, validation, mã trạng thái), repository (truy vấn thật) | giây |
| Integration | `@SpringBootTest` + Testcontainers | Nhiều lớp cùng DB/Kafka thật, transaction, cấu hình | giây đến chục giây |
| Contract/E2E | Pact, Spring Cloud Contract | Hợp đồng giữa các service | tùy |

Xem [Test pyramid, TDD và BDD](#eng-testing) · [Test một service Spring Boot](#spring-10) · [JUnit 5](#test-junit5).

**2. Slice test: kiểm tra đúng lớp, không nạp cả ứng dụng**

- **`@WebMvcTest(UserController.class)` + `MockMvc`:** kiểm tra routing, validation, JSON, mã 400/404/201, xử lý exception; **service được thay bằng mock** (`@MockitoBean` từ Spring Framework 6.2/Boot 3.4 trở đi, trước đó là `@MockBean`; kiểm tra phiên bản bạn dùng). Xem [POST user có validation](#sp-post-user-validation-tests) · [Xử lý exception toàn cục](#sp-global-exception-handling).
- **`@DataJpaTest`:** chỉ nạp JPA và repository, mỗi test bọc transaction rồi rollback. Mặc định thay DB bằng H2 nhúng; **H2 khác DB thật** (dialect, kiểu dữ liệu, khóa, `FOR UPDATE`, JSON), nên các truy vấn quan trọng hãy test với **cùng loại DB** bằng Testcontainers (`@AutoConfigureTestDatabase(replace = NONE)`).
- Cẩn thận: **test bọc `@Transactional` che lỗi** như `LazyInitializationException` hay lỗi flush/constraint chỉ lộ lúc commit ([Lazy ở prod](#jpa-lazy-prod-only)). Gọi `flush()`/`clear()` hoặc test không bọc transaction khi cần kiểm tra điều đó.

**3. Testcontainers: hạ tầng thật, nhưng chạy tự động**

Dùng Docker để khởi động **PostgreSQL/MySQL, Redis, Kafka** thật trong test (`@Testcontainers`, `@Container`, hoặc `@ServiceConnection` ở Spring Boot 3.1+ để tự nối cấu hình). Đổi lại cần Docker trên máy dev/CI và khởi động chậm hơn; **dùng lại container giữa các test** (static container) để nhanh. Thích hợp cho: truy vấn phức tạp, migration (Flyway), khóa dòng và [lost update](#jpa-lost-update), idempotency bằng unique constraint, consumer Kafka.

**4. Mockito: dùng đúng**

- `when(...).thenReturn(...)` để dựng đầu vào; **`verify(...)`** chỉ cho **tương tác có ý nghĩa** (gọi cổng gửi email đúng một lần), không verify mọi lời gọi nội bộ.
- **`ArgumentCaptor`** để kiểm tra đối số được truyền (ví dụ sự kiện gửi đi có đúng id và số tiền).
- Bật **strict stubs** (`MockitoExtension`) để báo stub thừa/không dùng.
- **Đừng mock thứ bạn không sở hữu một cách tùy tiện** (JDBC, HTTP client): dùng fake hoặc test tích hợp; **đừng mock value object và đối tượng đơn giản**, cứ tạo thật.
- **Dấu hiệu test quá phụ thuộc cài đặt:** refactor mà logic không đổi vẫn làm test hỏng. Hãy test **hành vi nhìn thấy được** (kết quả, trạng thái, sự kiện phát ra), không phải thứ tự gọi hàm nội bộ.

**5. Test ổn định, tái lập được**

- **Flaky test** thường do: `Thread.sleep`, **thời gian thực**, thứ tự chạy, dữ liệu dùng chung, cổng cố định, đa luồng. Sửa: **tiêm `Clock`**, dùng Awaitility thay `sleep`, mỗi test tự dựng dữ liệu riêng và dọn, cổng ngẫu nhiên, không phụ thuộc thứ tự.
- **Test đa luồng:** kiểm tra **bất biến** (tổng tiền không đổi, không số dư âm) với nhiều thread và nhiều lần lặp, không kiểm tra thứ tự cụ thể; đặt **timeout** để deadlock không treo CI ([Ví dụ chuyển tiền](#lc-wallet-transfer)).
- Tên test nói **hành vi**: `transfer_rejectsNegativeAmount`; cấu trúc **Arrange-Act-Assert** (hoặc Given-When-Then).

**6. Đo chất lượng test**

**Coverage** cho biết dòng nào **chưa** được chạy, không cho biết test có **bắt lỗi** hay không. Bổ sung **mutation testing** (PIT) để kiểm tra test có "giết" được các thay đổi cố ý trong code. Ưu tiên test cho **luồng quan trọng và hay hỏng** (tiền, quyền, trạng thái) hơn là đuổi theo con số phần trăm.

**7. Backend thanh toán cần test gì thêm**

Idempotency (gọi lại cùng key), **số tiền biên** (0, âm, tràn số, làm tròn), **đồng thời** (hai request cùng lúc), **khôi phục sau lỗi giữa chừng** (bù trừ, retry), **đối soát** ([Đối soát](#fin-reconciliation) · [Hệ thống thanh toán](#sd-payment-system)).

**8. Câu trả lời tốt**

"Mình viết nhiều unit test cho nghiệp vụ, dùng `@WebMvcTest` cho controller và Testcontainers cho truy vấn và transaction vì H2 không giống DB thật. Mock chỉ ở biên, kiểm tra hành vi chứ không kiểm tra cách cài đặt, và mình chống flaky bằng `Clock` tiêm vào và Awaitility. Coverage chỉ là chỉ báo, mình bổ sung mutation testing cho phần quan trọng."

### English

**Short answer:** Good tests are **fast, stable, point to the failure and are not glued to the implementation**. Strategy: many **unit tests** for business logic, **slice tests** for each Spring layer, fewer **integration tests** that use **real infrastructure** (Testcontainers) for error-prone parts (SQL, transactions, Kafka), and very few end-to-end tests. This follows the Spring/JUnit/Mockito/Testcontainers documentation and was not run in this environment.

**1. The pyramid and what each level covers**

| Level | Tools | What it checks | Speed |
|---|---|---|---|
| Unit | JUnit 5, Mockito/fakes | Pure logic, business rules, edge cases | milliseconds |
| Slice | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest` | One layer: controller (HTTP, validation, status codes), repository (real queries) | seconds |
| Integration | `@SpringBootTest` + Testcontainers | Several layers with real DB/Kafka, transactions, configuration | seconds to tens of seconds |
| Contract/E2E | Pact, Spring Cloud Contract | Contracts between services | varies |

See [Test pyramid, TDD and BDD](#eng-testing) · [Testing a Spring Boot service](#spring-10) · [JUnit 5](#test-junit5).

**2. Slice tests: test the right layer without loading the whole app**

- **`@WebMvcTest(UserController.class)` + `MockMvc`:** checks routing, validation, JSON, 400/404/201 codes, exception handling; the **service is replaced by a mock** (`@MockitoBean` from Spring Framework 6.2/Boot 3.4 onwards, `@MockBean` before; check your version). See [POST user with validation](#sp-post-user-validation-tests) · [Global exception handling](#sp-global-exception-handling).
- **`@DataJpaTest`:** loads only JPA and repositories, wraps each test in a transaction and rolls back. By default it swaps in embedded H2; **H2 differs from the real DB** (dialect, types, locking, `FOR UPDATE`, JSON), so test important queries against the **same DB type** with Testcontainers (`@AutoConfigureTestDatabase(replace = NONE)`).
- Beware: **tests wrapped in `@Transactional` hide bugs** such as `LazyInitializationException` or flush/constraint errors that only appear on commit ([Lazy in prod](#jpa-lazy-prod-only)). Call `flush()`/`clear()` or run the test without a transaction when you need to check that.

**3. Testcontainers: real infrastructure, run automatically**

Uses Docker to start a real **PostgreSQL/MySQL, Redis, Kafka** inside the test (`@Testcontainers`, `@Container`, or `@ServiceConnection` on Spring Boot 3.1+ to wire configuration automatically). The cost is needing Docker on dev machines/CI and slower startup; **reuse containers across tests** (static container) to stay fast. Good for: complex queries, migrations (Flyway), row locking and [lost update](#jpa-lost-update), idempotency via unique constraints, Kafka consumers.

**4. Mockito: using it properly**

- `when(...).thenReturn(...)` to set up inputs; **`verify(...)`** only for **meaningful interactions** (the email port called exactly once), not every internal call.
- **`ArgumentCaptor`** to inspect the arguments passed (for example the published event has the right id and amount).
- Enable **strict stubs** (`MockitoExtension`) to flag unused stubs.
- **Do not casually mock what you do not own** (JDBC, HTTP clients): use fakes or integration tests; **do not mock value objects and simple objects**, just create them.
- **Sign of over-coupling to the implementation:** a refactor with unchanged logic breaks tests. Test **observable behaviour** (results, state, emitted events), not the order of internal calls.

**5. Stable, reproducible tests**

- **Flaky tests** usually come from: `Thread.sleep`, **real time**, execution order, shared data, fixed ports, concurrency. Fix: **inject a `Clock`**, use Awaitility instead of `sleep`, give each test its own data and clean up, random ports, no order dependence.
- **Concurrency tests:** check **invariants** (total money unchanged, no negative balance) with many threads and iterations, not a specific order; set a **timeout** so a deadlock cannot hang CI ([Money transfer example](#lc-wallet-transfer)).
- Test names state **behaviour**: `transfer_rejectsNegativeAmount`; structure **Arrange-Act-Assert** (or Given-When-Then).

**6. Measuring test quality**

**Coverage** tells you which lines were **not** executed, not whether tests would **catch bugs**. Add **mutation testing** (PIT) to check whether tests "kill" deliberate changes to the code. Prioritise tests for **critical and fragile flows** (money, permissions, state) over chasing a percentage.

**7. What a payments backend needs additionally**

Idempotency (repeat with the same key), **edge amounts** (0, negative, overflow, rounding), **concurrency** (two simultaneous requests), **recovery after a mid-way failure** (compensation, retry), **reconciliation** ([Reconciliation](#fin-reconciliation) · [Payment system](#sd-payment-system)).

**8. A good answer**

"I write many unit tests for business logic, `@WebMvcTest` for controllers and Testcontainers for queries and transactions because H2 is not the real DB. I mock only at the boundaries, test behaviour rather than implementation, and fight flakiness with an injected `Clock` and Awaitility. Coverage is only an indicator; I add mutation testing for critical code."

@@@ en-agapi-pack | Gói tiếng Anh cho buổi phỏng vấn: giới thiệu bản thân, dự án, lý do chuyển việc, câu hỏi ngược. / English pack for the interview: self-introduction, project story, why you are looking, questions to ask. | hr | english,self-introduction,star,agapi,communication | qa | HR screening
### Tiếng Việt

**Cách dùng:** buổi phỏng vấn bằng **tiếng Anh**, nên các kịch bản mẫu nằm ở phần English bên dưới. Phần này giải thích cách dùng. **Mọi chỗ trong ngoặc vuông `[...]` là chỗ bạn phải điền sự thật của chính bạn** (số liệu, tên module, kết quả); mình **không** bịa số liệu thay bạn. Hãy sửa cho đúng sự thật rồi **luyện nói thành tiếng**, bấm giờ.

**Nguyên tắc**

- **Giới thiệu bản thân 60–90 giây**: hiện tại, quá khứ, vì sao vị trí này ("present, past, future").
- **Mỗi dự án kể theo STAR** (Situation, Task, Action, Result), nhấn **quyết định kỹ thuật của chính bạn** và **kết quả đo được**; có sẵn một chuyện về **bug khó** và một về **sự cố production** ([Bug khó nhất](#behavioral-hard-bug) · [Sự cố production](#behavioral-2) · [Mô tả một dự án](#behavioral-project-walkthrough)).
- Thư mời nhắc đến **nền tảng testing** của bạn: chuẩn bị 1–2 ví dụ về test bạn đã viết hoặc cải thiện ([Chiến lược test](#test-backend-strategy)).
- **Lý do rời công việc cũ:** nói trung thực, tích cực, hướng về phía trước; không chê công ty cũ. Chỉ chọn lý do **đúng với bạn** (ví dụ muốn làm bài toán khác, muốn môi trường sản phẩm, muốn trách nhiệm lớn hơn).
- **Nói chậm, câu ngắn**; nếu không nghe rõ hãy hỏi lại: "Could you repeat that, please?" Cần thời gian nghĩ: "Let me think for a moment."
- Chuẩn bị **câu hỏi cho người phỏng vấn** ([Câu hỏi nên hỏi ngược](#cau-hoi-nen-hoi)).
- Về **AGAPI**: mình chỉ tìm được các tin tuyển dụng của họ trên trang việc làm bên thứ ba (Java/Golang, hệ thống thanh toán, một số tin kèm chuyển sang Dubai). Chưa xác nhận tin nào ứng với vị trí của bạn; **hãy hỏi** thay vì giả định.

### English

**How to use:** the interview is in **English**, so the sample scripts are below. Every `[bracketed]` part is where **you must fill in your own facts** (numbers, module names, results); I do **not** invent figures for you. Edit them to be truthful, then **practice out loud** with a timer.

**Principles**

- **A 60–90 second self-introduction**: present, past, why this role ("present, past, future").
- **Tell each project with STAR** (Situation, Task, Action, Result), stressing **your own technical decisions** and **measurable results**; have one story about a **hard bug** and one about a **production incident** ([Hardest bug](#behavioral-hard-bug) · [Production incident](#behavioral-2) · [Project walkthrough](#behavioral-project-walkthrough)).
- The invitation mentions your **testing background**: prepare one or two examples of tests you wrote or improved ([Testing strategy](#test-backend-strategy)).
- **Reason for leaving your last job:** be honest, positive and forward-looking; do not criticise a former employer. Pick only the reason that is **true for you** (for example wanting a different problem space, a product environment, more ownership).
- **Speak slowly, short sentences**; if you did not catch something, ask: "Could you repeat that, please?" When you need time: "Let me think for a moment."
- Prepare **questions for the interviewers** ([Questions to ask](#cau-hoi-nen-hoi)).
- About **AGAPI**: I could only find its job ads on third-party job boards (Java/Golang, payment systems, some ads involving relocation to Dubai). I have not confirmed any of them matches your role; **ask** rather than assume.

**1. Self-introduction (template, about 75 seconds)**

"Hi, I'm Son. I'm a backend engineer with about five years of experience, mainly in **Java and Spring Boot**, and more recently **Go**. Most recently, at **Opswat**, I worked on an **endpoint management and cybersecurity platform**, where I [what you owned, for example: built and maintained services in Go and Java, worked on X]. Before that, at **DXC Technology**, I built **Java/Spring Boot** services for **life insurance platforms** [one concrete responsibility]. I care a lot about **testing and reliability**: for example, [one real example, such as a test suite you built or a bug you prevented]. I'm interested in this role because [a true reason, for example: I want to work on a product with high-reliability backend systems and a strong engineering culture]. I'd be glad to talk about any of these in detail."

**2. A project story with STAR (fill in the brackets)**

- **Situation:** "At [company], our [system] had [problem, for example slow responses / duplicated events / flaky releases]."
- **Task:** "I was responsible for [your part]."
- **Action:** "I [investigated using X], found [root cause], and [fixed it by doing Y]. I added [tests/monitoring] so it would not come back. I considered [alternative] but chose [this] because [trade-off]."
- **Result:** "As a result, [measurable improvement: latency, error rate, deploy time]. If I did it again, I would [improvement]."

**3. "Why are you looking for a new role?" (choose what is true)**

"I completed [a phase of work] at Opswat and I'm looking for [a specific thing: new challenges / a product-focused team / more ownership of backend design]. From the job description, this role matches that because [specific reason]."

**4. During live coding (speak while you work)**

- "Let me restate the problem to be sure I understood."
- "A few questions: what are the input sizes, and can the same request be sent twice?"
- "My plan is to write a couple of tests first, then the simplest solution that passes."
- "I'm using the AI to draft this part; I'll review it carefully, especially [concurrency / money handling]."
- "This is O(n log n) in time and O(n) in space. The trade-off is [...]."
- "If I had more time, I would [add persistence, metrics, edge-case tests]."

**5. Questions to ask them**

- "What does the backend stack look like, and how is the team organised?"
- "How do you approach testing and releases (CI/CD, environments)?"
- "How is AI used in your engineering workflow, and what are the expectations?"
- "What would success look like in the first three months?"
- "What are the biggest technical challenges the team is facing right now?"
- "Is the role based in Ho Chi Minh City, remote or hybrid, and is there any relocation involved?" (ask this only if it is not yet clear to you)

**6. Confirmation reply to the invitation (edit and send it yourself)**

"Dear Nolen, thank you for the invitation. The time, Wednesday 16 December at 2PM (GMT+7), works for me, and I'll join via the Google Meet link. Please let me know if there is an assignment or anything I should prepare in advance. Best regards, Son (Ngo Dinh Son)."

@@@ co-agapi | AGAPI: Backend Developer (phỏng vấn 16/12, live coding có AI) | company | agapi,backend,live-coding,ai,payments,english | guide
**Thông tin từ email mời (ảnh chụp ngày 12/12/2026):** vị trí **Backend Developer** tại **AGAPI**; **thứ Tư 16/12, 2PM GMT+7**, **Google Meet**; người phỏng vấn gồm **HR và các thành viên Backend senior**; **ngôn ngữ tiếng Anh**; chuẩn bị laptop/PC, kết nối ổn định và **bài assignment nếu có**; nội dung: kinh nghiệm kỹ thuật, dự án đã làm, cách đóng góp cho team. Theo bạn cho biết buổi này sẽ có **live coding và được dùng AI**. Thư mời nhấn mạnh **nền tảng testing** trong hồ sơ của bạn.

**Về công ty (chưa xác nhận):** các tin tuyển dụng mang tên AGAPI trên trang việc làm bên thứ ba (jaabz, Monster Việt Nam) nhắc tới backend **Java hoặc Golang**, hệ thống **thanh toán, ví, giao dịch thời gian thực**, MySQL, CI/CD, review code và hướng dẫn team; một số tin kèm **chuyển sang Dubai**. Mình không thấy trang chính thức của công ty và **không biết tin nào ứng với vị trí của bạn**, nên đây chỉ là giả thuyết để chuẩn bị: hãy **hỏi lại** về stack, miền nghiệp vụ và địa điểm làm việc.

### Kế hoạch 4 ngày (từ thứ Bảy 12/12 đến sáng thứ Tư 16/12)

- [ ] **Thứ Bảy 12/12 (hôm nay): thiết lập.** Trả lời xác nhận lịch ([mẫu thư](#en-agapi-pack)); dựng sẵn dự án rỗng Java (JUnit 5) và Go (`go test`); đăng nhập công cụ AI; kiểm tra Meet, mic, mạng, phương án dự phòng. Đọc [Live coding với AI](#ai-livecoding-with-ai).
- [ ] **Chủ nhật 13/12: luyện live coding có AI.** Làm [bài chuyển tiền](#lc-wallet-transfer) hai lần: lần 1 tự làm, lần 2 điều khiển AI theo 6 bước; bấm giờ 45 phút. Thêm bài coding cơ bản: [LRU cache](#dsa-lru) · [Two Sum](#coding-3) · [Ngoặc hợp lệ](#coding-5) · [Nhóm nhân viên theo phòng ban](#coding-6) · [Worker pool trong Go](#go-worker-pool).
- [ ] **Thứ Hai 14/12: testing và nền tảng backend.** [Chiến lược test](#test-backend-strategy) · [Test pyramid](#eng-testing) · [JUnit 5](#test-junit5) · [Test service Spring Boot](#spring-10) · [POST user có validation](#sp-post-user-validation-tests); [Idempotency](#microservices-5) · [Hệ thống thanh toán](#sd-payment-system) · [Lost update](#jpa-lost-update) · [Deadlock](#concurrency-17) · [Saga và isolation](#dt-saga-isolation) · [Đối soát](#fin-reconciliation).
- [ ] **Thứ Ba 15/12: tiếng Anh và phỏng vấn thử.** Luyện thành tiếng các kịch bản trong [Gói tiếng Anh](#en-agapi-pack) (giới thiệu, STAR, lý do chuyển việc, câu hỏi ngược); [Tell me about yourself](#hr-screening-1) · [Bug khó nhất](#behavioral-hard-bug) · [Sự cố production](#behavioral-2) · [Mô tả dự án](#behavioral-project-walkthrough). Mock 1 buổi 60 phút, ghi âm để tự nghe. Ngủ sớm.
- [ ] **Sáng thứ Tư 16/12: ôn nhẹ.** Đọc lại các điểm bạn hay quên; kiểm tra Meet, tai nghe, nước, ánh sáng; mở sẵn dự án rỗng và công cụ AI trước giờ hẹn 15 phút.

### Chủ đề kỹ thuật có thể gặp (theo kinh nghiệm của bạn)

- [ ] **Java/Spring:** [Production-level Spring Boot](#sp-actuator-production) · [Giao dịch](#spring-3) · [Lazy ở prod](#jpa-lazy-prod-only) · [Quan hệ, cascade, phân trang](#jpa-relationships-cascade-pagination) · [20 câu Java kiểu production](#co-java-p20)
- [ ] **Đồng thời:** [synchronized và tranh chấp](#jc-synchronized-contention) · [wait và sleep](#jc-wait-vs-sleep) · [ThreadLocal](#jc-threadlocal-leak)
- [ ] **Sự cố và hiệu năng:** [Latency vọt lên](#prod-latency-spikes) · [Chậm dần sau deploy](#prod-slow-after-deploy) · [Redis nhưng DB vẫn 100%](#cache-db-still-100)
- [ ] **AI trong công việc:** [Dùng AI coding trong công việc](#ai-tools-13) · [Viết prompt hiệu quả](#ai-tools-14) · [Quy trình với AI agent](#ai-dev-workflow) · [Review code do AI sinh](#ai-dev-review) · [Context cho AI coding](#ai-dev-context)

### Lưu ý

- Mình **không biết nội dung đề thật**; các bài trên là bộ luyện theo thông tin trong thư và các tin tuyển dụng bên thứ ba. Nếu có **bài assignment**, đọc kỹ yêu cầu, nộp đúng hạn, kèm README và test.
- Khi live coding: **làm rõ đề, nói to suy nghĩ, test trước, review mọi thứ AI viết**.
- Đừng đưa mã hoặc dữ liệu thật của Opswat/DXC vào AI.

**Concurrency và immutability (Java 8):** AGAPI dùng Java 8 và chú trọng cô lập dữ liệu, concurrency, immutability. Ôn theo thứ tự: [Cô lập dữ liệu giữa luồng](#c8-thread-confinement) · [Race condition](#c8-race-conditions) · [CAS và ABA](#c8-cas-aba) · [Safe publication](#c8-safe-publication) · [Unmodifiable vs immutable](#i8-unmodifiable-vs-immutable) · [Class bất biến Java 8](#i8-immutable-class-java8) · [State bất biến trong AtomicReference](#i8-atomic-immutable-state) · [Bẫy bất biến](#i8-immutability-pitfalls) · [CountDownLatch/Barrier/Semaphore](#c8-synchronizers) · [ReadWriteLock/StampedLock](#c8-rw-stamped-lock) · [CompletableFuture Java 8](#c8-completablefuture) · [Collection đồng thời](#c8-concurrent-collections) · [Interrupt và shutdown](#c8-interrupt-shutdown) · [Parallel stream](#c8-parallel-stream-pitfalls) · [Deadlock/livelock/starvation](#c8-liveness) · [Test code đồng thời](#c8-testing-concurrency).
