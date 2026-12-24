@@@ go-channels | Buffered và unbuffered channel hoạt động thế nào? / Buffered vs unbuffered channels: how do they behave? | go | go,concurrency,channel | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** Channel là "ống" để các goroutine gửi giá trị cho nhau một cách an toàn. **Unbuffered** (`make(chan T)`) không có chỗ chứa: người gửi phải chờ tới khi có người nhận, hai bên "gặp nhau" tại đó. **Buffered** (`make(chan T, n)`) có n chỗ chứa: người gửi chỉ chờ khi đầy, người nhận chỉ chờ khi rỗng.

**Ví dụ đời thường:** unbuffered giống trao tay một gói hàng: người giao phải đứng đợi tới khi có người cầm lấy. Buffered giống cái tủ có 3 ngăn: người giao bỏ vào rồi đi, chỉ phải đợi khi cả 3 ngăn đều đầy.

**Thành phần:** một hàng đợi vòng (với buffered), danh sách goroutine đang chờ gửi, danh sách goroutine đang chờ nhận, một khóa bên trong, và cờ "đã đóng".

**Nó chạy ra sao, các quy tắc cần thuộc:**
- Gửi hoặc nhận trên channel **nil**: chặn mãi mãi (hữu ích để tắt một nhánh `select`).
- Gửi vào channel **đã đóng**: panic. Nhận từ channel đã đóng: lấy hết giá trị còn trong buffer, sau đó nhận ngay giá trị zero với `ok == false`.
- Chỉ **người gửi** đóng channel, và chỉ đóng **một lần** (đóng lần hai cũng panic).
- `for v := range ch` kết thúc khi channel đã đóng và đã rút hết.

```go
ch := make(chan int, 1)
ch <- 5
close(ch)
v, ok := <-ch   // 5, true: vẫn lấy được giá trị còn trong buffer
v, ok = <-ch    // 0, false: đã đóng và rỗng
```
Đã chạy với Go 1.24 và cho đúng kết quả trên.

**Ưu điểm:** unbuffered cho bảo đảm "đã giao tận tay" và tạo backpressure tự nhiên; buffered hấp thụ được các đợt tăng đột biến ngắn.

**Nhược điểm:** buffer lớn chỉ **che giấu** việc consumer chậm và làm chậm phản ứng backpressure; dùng channel để bảo vệ trạng thái dùng chung thường rối hơn mutex.

**Khi nào dùng:** unbuffered khi cần đồng bộ hoặc chuyển giao chắc chắn; buffer nhỏ (1 tới vài chục) để hấp thụ burst, hoặc kích thước 1 khi một kết quả có thể bị bỏ rơi (tránh [goroutine leak](#go-goroutine-leak)); semaphore bằng `make(chan struct{}, n)`.

**Câu nói ngắn:** "Unbuffered là điểm hẹn: gửi chặn tới khi có người nhận. Buffered tách hai bên tới mức sức chứa. Nil channel chặn mãi, gửi vào channel đã đóng thì panic, nhận từ channel đã đóng thì được giá trị zero với ok false. Chỉ người gửi đóng, và đóng một lần."

### English

**What it is:** a channel is a "pipe" goroutines use to pass values to each other safely. **Unbuffered** (`make(chan T)`) has no storage: the sender waits until a receiver takes the value, so both sides meet. **Buffered** (`make(chan T, n)`) has n slots: sends block only when full, receives only when empty.

**Everyday example:** unbuffered is handing over a parcel: the courier waits until someone takes it. Buffered is a locker with 3 compartments: the courier drops it in and leaves, waiting only when all 3 are full.

**Components:** a ring buffer (for buffered channels), a queue of goroutines waiting to send, a queue waiting to receive, an internal lock, and a "closed" flag.

**How it runs, the rules to know:**
- Sending or receiving on a **nil** channel blocks forever (useful to disable a `select` case).
- Sending on a **closed** channel panics. Receiving from a closed channel drains what is left in the buffer, then returns the zero value immediately with `ok == false`.
- Only the **sender** closes a channel, and only **once** (closing twice also panics).
- `for v := range ch` ends when the channel is closed and drained.

```go
ch := make(chan int, 1)
ch <- 5
close(ch)
v, ok := <-ch   // 5, true: buffered values are still delivered
v, ok = <-ch    // 0, false: closed and empty
```
Run with Go 1.24, with the results above.

**Pros:** unbuffered gives a "delivered by hand" guarantee and natural backpressure; buffered absorbs short bursts.

**Cons:** a large buffer only **hides** a slow consumer and delays backpressure; using channels to guard shared state is often messier than a mutex.

**When to use:** unbuffered for synchronisation or guaranteed handoff; a small buffer (1 to a few dozen) for bursts, or size 1 when a single result may be abandoned (avoiding a [goroutine leak](#go-goroutine-leak)); a semaphore as `make(chan struct{}, n)`.

**One-line summary:** "Unbuffered is a rendezvous: a send blocks until someone receives. Buffered decouples both sides up to its capacity. A nil channel blocks forever, sending on a closed channel panics, receiving from one gives the zero value with ok false. Only the sender closes, and only once."

Tham khảo thêm / Further reading: [Golang: Buffered vs Unbuffered Channel](https://minhnhat97kg.github.io/docsify/content/golang-buffered-unbuffered-channel/vi.md)

@@@ go-worker-pool | Viết worker pool dừng sạch khi bị hủy. / Implement a worker pool that stops cleanly on cancellation. | go | go,concurrency,context,coding | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** Một số cố định N goroutine (worker) cùng lấy việc từ một hàng đợi chung, để giới hạn số việc chạy đồng thời. Đây là bài code Go hay gặp nhất trong phỏng vấn.

**Ví dụ đời thường:** một tiệm giặt có 3 máy giặt. Đồ dồn vào một rổ; máy nào rảnh thì lấy đồ trong rổ. Khi chủ tiệm bảo "đóng cửa" (cancel), các máy dừng nhận đồ mới, không ai đứng chờ mãi.

**Thành phần:**
- Channel `in` chứa job; **producer** gửi job vào rồi `close(in)`.
- N worker đọc `in` bằng `range`, xử lý, gửi kết quả vào `out`.
- `sync.WaitGroup` đếm worker; một goroutine riêng `wg.Wait()` rồi `close(out)`.
- Mọi lệnh gửi nằm trong `select` có nhánh `<-ctx.Done()`.

```go
func Run(ctx context.Context, jobs []Job, workers int) []Result {
    in := make(chan Job)
    out := make(chan Result)
    var wg sync.WaitGroup

    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for j := range in {
                select {
                case out <- process(ctx, j):
                case <-ctx.Done():
                    return
                }
            }
        }()
    }

    go func() {
        defer close(in)                 // producer đóng in: range của worker kết thúc
        for _, j := range jobs {
            select {
            case in <- j:
            case <-ctx.Done():
                return
            }
        }
    }()

    go func() { wg.Wait(); close(out) }()   // mọi worker xong thì đóng out

    var results []Result
    for r := range out {
        results = append(results, r)
    }
    return results
}
```
Đã chạy với `go run -race`: 5 job, 3 worker, nhận đủ 5 kết quả, không có race.

**Nó chạy ra sao:** producer đóng `in` nên vòng `range` của worker kết thúc; goroutine thứ ba đóng `out` sau khi mọi worker xong nên vòng thu kết quả kết thúc; khi hủy, mọi chỗ có thể chặn đều thoát qua `ctx.Done()`, nên không goroutine nào bị kẹt.

**Ưu điểm:** giới hạn đồng thời rõ ràng (bảo vệ database hoặc API phía sau); không leak khi hủy.

**Nhược điểm:** kết quả không theo thứ tự đầu vào (cần thì ghi theo chỉ số, xem [gọi song song có giới hạn](#go-lc-fetch-all)); chưa xử lý lỗi của từng job.

**Khi nào dùng:** xử lý lô (batch), consumer xử lý message song song, gọi API ngoài có giới hạn. Production thường dùng `errgroup.WithContext` với `SetLimit`, ngắn hơn và có sẵn lỗi đầu tiên ([mẫu concurrency](#go-concurrency-patterns)).

**Câu nói ngắn:** "Một job channel, N worker đọc bằng range, WaitGroup để biết khi nào đóng channel kết quả, và mọi lệnh gửi đều select trên ctx.Done() để không leak khi hủy. Production tôi dùng errgroup với SetLimit."

### English

**What it is:** a fixed number N of goroutines (workers) taking jobs from a shared queue, to bound how much runs at once. It is the most common Go coding question in interviews.

**Everyday example:** a laundromat with 3 machines. Clothes go into one basket; any free machine takes from it. When the owner says "closing" (cancel), the machines stop taking new loads and nobody waits forever.

**Components:**
- An `in` channel of jobs; the **producer** sends jobs then calls `close(in)`.
- N workers reading `in` with `range`, processing, sending results to `out`.
- A `sync.WaitGroup` counting workers; a separate goroutine does `wg.Wait()` then `close(out)`.
- Every send sits in a `select` with a `<-ctx.Done()` case.

```go
func Run(ctx context.Context, jobs []Job, workers int) []Result {
    in := make(chan Job)
    out := make(chan Result)
    var wg sync.WaitGroup

    for i := 0; i < workers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for j := range in {
                select {
                case out <- process(ctx, j):
                case <-ctx.Done():
                    return
                }
            }
        }()
    }

    go func() {
        defer close(in)                 // the producer closes in: workers' range ends
        for _, j := range jobs {
            select {
            case in <- j:
            case <-ctx.Done():
                return
            }
        }
    }()

    go func() { wg.Wait(); close(out) }()   // close out once every worker is done

    var results []Result
    for r := range out {
        results = append(results, r)
    }
    return results
}
```
Run with `go run -race`: 5 jobs, 3 workers, all 5 results received, no race.

**How it runs:** the producer closes `in`, so the workers' `range` loops end; a third goroutine closes `out` after all workers finish, so the collector's loop ends; on cancellation every blocking point exits via `ctx.Done()`, so no goroutine is stuck.

**Pros:** explicit concurrency limit (protects the database or API behind it); no leaks on cancellation.

**Cons:** results are not in input order (write by index if you need that, see [bounded parallel calls](#go-lc-fetch-all)); no per-job error handling yet.

**When to use:** batch processing, consumers handling messages in parallel, calling external APIs with a limit. In production `errgroup.WithContext` with `SetLimit` is shorter and gives you the first error ([concurrency patterns](#go-concurrency-patterns)).

**One-line summary:** "One job channel, N workers reading with range, a WaitGroup to know when to close the results channel, and every send selects on ctx.Done() so nothing leaks on cancel. In production I use errgroup with SetLimit."

Tham khảo thêm / Further reading: [Golang: Worker Pool with Context Cancellation](https://minhnhat97kg.github.io/docsify/content/golang-buffered-unbuffered-channel/vi.md)

@@@ go-context | Package context hoạt động thế nào? / How does the context package work? | go | go,context,concurrency | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** `context.Context` mang ba thứ đi xuống theo chuỗi lời gọi của một request: **tín hiệu hủy**, **deadline**, và **giá trị gắn với request** (như trace ID). Hủy cha thì mọi con bị hủy, **không bao giờ ngược lại**.

**Ví dụ đời thường:** quản lý giao việc cho trưởng nhóm, trưởng nhóm chia cho nhân viên. Quản lý nói "dừng dự án", cả nhóm dừng. Một nhân viên tự dừng thì quản lý vẫn tiếp tục.

**Thành phần:**
- Gốc: `context.Background()` (cho `main`, test) và `context.TODO()` (đánh dấu chỗ chưa quyết định dùng context nào); hai cái hoạt động như nhau.
- Tạo con: `WithCancel` (hủy bằng tay), `WithTimeout` (sau một khoảng thời gian), `WithDeadline` (tại một thời điểm), `WithValue` (gắn giá trị).
- Phía nhận: `ctx.Done()` (channel đóng khi bị hủy), `ctx.Err()` (`Canceled` hoặc `DeadlineExceeded`), `ctx.Deadline()`.

**Nó chạy ra sao:**
- Mỗi context con đăng ký với cha. Cha bị hủy thì nó đóng `Done()` của mình và của mọi con.
- **Con không sống lâu hơn cha:** đặt timeout 1 giờ cho con của một context có timeout 50 ms thì deadline thật vẫn là 50 ms. Đã chạy và kiểm chứng: `child.Deadline()` bằng deadline của cha, và `child.Err()` là `context.DeadlineExceeded`.
- Luôn `defer cancel()` để giải phóng timer và liên kết với cha, kể cả khi đã hết hạn.
- Database driver và HTTP client nhận context, nên khi request hết hạn thì câu query thật sự dừng.

**Quy tắc:** truyền làm **tham số đầu tiên**, tên `ctx`; **không lưu trong struct**; `WithValue` chỉ dùng cho metadata của request (trace ID, user đã xác thực), **không** dùng thay cho tham số tùy chọn.

**Ưu điểm:** một cơ chế chuẩn để hủy và giới hạn thời gian xuyên qua mọi thư viện.

**Nhược điểm:** phải truyền tay qua mọi hàm; `WithValue` không kiểm tra kiểu lúc biên dịch và dễ bị lạm dụng.

**Khi nào dùng:** mọi hàm làm I/O hoặc có thể chạy lâu, mọi goroutine sinh ra để phục vụ một request.

**Câu nói ngắn:** "Context mang tín hiệu hủy, deadline và giá trị theo request xuống cây lời gọi; hủy cha thì con bị hủy, không có chiều ngược lại, và con không bao giờ sống lâu hơn deadline của cha. Tôi luôn defer cancel, truyền ctx làm tham số đầu, không lưu trong struct, và chỉ dùng WithValue cho metadata như trace ID."

### English

**What it is:** a `context.Context` carries three things down a request's call chain: a **cancellation signal**, a **deadline**, and **request-scoped values** (such as a trace ID). Cancelling a parent cancels all its children, **never the other way round**.

**Everyday example:** a manager hands work to a team lead, who splits it among staff. The manager says "stop the project" and the whole team stops. One staff member stopping does not stop the manager.

**Components:**
- Roots: `context.Background()` (for `main` and tests) and `context.TODO()` (marks code where the right context is not decided yet); both behave the same.
- Derived contexts: `WithCancel` (manual), `WithTimeout` (after a duration), `WithDeadline` (at a point in time), `WithValue` (attach a value).
- The receiving side: `ctx.Done()` (a channel closed on cancellation), `ctx.Err()` (`Canceled` or `DeadlineExceeded`), `ctx.Deadline()`.

**How it runs:**
- Each child registers with its parent. When the parent is cancelled it closes its own `Done()` and every child's.
- **A child never outlives its parent:** a 1-hour timeout on a child of a 50 ms context still ends at 50 ms. Run and verified: `child.Deadline()` equalled the parent's, and `child.Err()` was `context.DeadlineExceeded`.
- Always `defer cancel()` to release the timer and the link to the parent, even after expiry.
- Database drivers and HTTP clients take the context, so a request timeout really stops the query.

**Rules:** pass it as the **first parameter** named `ctx`; **never store it in a struct**; use `WithValue` only for request metadata (trace ID, authenticated user), **not** for optional parameters.

**Pros:** one standard mechanism for cancellation and time limits across every library.

**Cons:** it must be threaded through every function by hand; `WithValue` is not type-checked at compile time and is easy to abuse.

**When to use:** every function doing I/O or that may run long, every goroutine started on behalf of a request.

**One-line summary:** "Context carries cancellation, a deadline and request values down the call tree; cancelling a parent cancels its children, never the reverse, and a child never outlives its parent's deadline. I always defer cancel, pass ctx first, never store it in a struct, and use WithValue only for metadata such as trace IDs."

Tham khảo thêm / Further reading: [Golang: Context Package](https://minhnhat97kg.github.io/docsify/content/golang-context-package/vi.md)

@@@ go-defer | defer, panic và recover: có những bẫy nào? / defer, panic and recover: what are the traps? | go | go,error-handling | qa | Go language
### Tiếng Việt

**Nó là gì?**
- `defer` hẹn một lời gọi hàm sẽ chạy **khi hàm hiện tại kết thúc** (kể cả khi panic).
- `panic` dừng luồng bình thường, chạy các hàm defer, rồi làm sập goroutine nếu không ai bắt.
- `recover` bắt panic, nhưng **chỉ có tác dụng bên trong hàm defer** của cùng goroutine.

**Ví dụ đời thường:** `defer` như mảnh giấy "nhớ tắt đèn, khóa cửa" dán ở cửa: dù rời nhà bình thường hay chạy ra vì cháy, bạn vẫn làm. Giấy dán sau cùng được làm trước.

**Nó chạy ra sao:**
- Các lời gọi defer chạy theo thứ tự **LIFO** (vào sau ra trước), nên đóng tài nguyên theo thứ tự ngược lúc mở là tự nhiên.
- **Bẫy 1: đối số được tính ngay lúc gặp `defer`**, không phải lúc hàm defer chạy.
- **Bẫy 2: hàm defer có thể sửa named result**, đó là cách biến panic thành error trả về.

```go
x := 1
defer fmt.Println(x)   // in 1, vì x được tính lúc này
x = 2

func safeDiv(a, b int) (res int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)   // sửa named result
        }
    }()
    return a / b, nil
}
// safeDiv(1, 0) trả về 0, "recovered: runtime error: integer divide by zero"
```
Đã chạy với Go 1.24: in `1`, ba defer trong vòng lặp in 2, 1, 0, và `safeDiv(1, 0)` trả về lỗi thay vì sập.

**Bẫy khác:**
- `defer` trong vòng lặp chỉ chạy khi **hàm** kết thúc, không phải mỗi vòng: mở 10.000 file trong vòng lặp với `defer f.Close()` sẽ giữ cả 10.000 file. Tách thân vòng lặp thành hàm riêng.
- Panic trong **goroutine bạn tự tạo** không bị `recover` của hàm gọi bắt được; nó làm sập cả chương trình. Mỗi goroutine cần tự recover nếu cần.

**Ưu điểm:** dọn dẹp tài nguyên chắc chắn và gần chỗ mở; recover ở biên giữ cho một request lỗi không làm sập server.

**Nhược điểm:** dùng panic thay cho error làm luồng điều khiển bị ẩn; defer có chi phí nhỏ (đã rất rẻ từ Go 1.14).

**Khi nào dùng:** `defer` để đóng file, unlock mutex, `resp.Body.Close()`; `panic` cho lỗi lập trình hoặc trạng thái không thể phục hồi; `recover` ở biên, như middleware HTTP đổi panic thành mã 500. Lỗi nghiệp vụ thì trả về error ([xử lý lỗi](#go-errors)).

**Câu nói ngắn:** "defer chạy theo LIFO khi hàm trả về; đối số được tính ngay lúc defer, và hàm defer có thể sửa named result để đổi panic thành error. recover chỉ chạy trong hàm defer của cùng goroutine, nên panic trong goroutine tự tạo không được hàm gọi bắt. Tôi chỉ recover ở biên như middleware HTTP, còn lỗi thường thì trả về error."

### English

**What it is:**
- `defer` schedules a call to run **when the current function returns** (panics included).
- `panic` stops normal flow, runs deferred functions, then crashes the goroutine if nobody catches it.
- `recover` catches a panic, but **only works inside a deferred function** in the same goroutine.

**Everyday example:** `defer` is a note on the door saying "turn off the lights, lock up": whether you leave normally or run out because of a fire, you do it. The last note stuck on is done first.

**How it runs:**
- Deferred calls run in **LIFO** order, so closing resources in reverse order of opening comes naturally.
- **Trap 1: arguments are evaluated when `defer` executes**, not when the deferred call runs.
- **Trap 2: a deferred closure can modify named results**, which is how a panic becomes a returned error.

```go
x := 1
defer fmt.Println(x)   // prints 1, because x is evaluated now
x = 2

func safeDiv(a, b int) (res int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered: %v", r)   // modify the named result
        }
    }()
    return a / b, nil
}
// safeDiv(1, 0) returns 0, "recovered: runtime error: integer divide by zero"
```
Run with Go 1.24: it printed `1`, three deferred calls in a loop printed 2, 1, 0, and `safeDiv(1, 0)` returned an error instead of crashing.

**Other traps:**
- `defer` in a loop runs when the **function** ends, not each iteration: opening 10,000 files in a loop with `defer f.Close()` keeps all 10,000 open. Move the loop body into its own function.
- A panic in a **goroutine you started** is not caught by the caller's `recover`; it crashes the whole program. Each goroutine must recover itself if needed.

**Pros:** guaranteed cleanup, written next to the acquisition; recovering at the boundary keeps one bad request from crashing the server.

**Cons:** panics used instead of errors hide control flow; defer has a small cost (very cheap since Go 1.14).

**When to use:** `defer` for closing files, unlocking mutexes, `resp.Body.Close()`; `panic` for programmer errors or unrecoverable state; `recover` at boundaries, like HTTP middleware turning a panic into a 500. Business failures are returned as errors ([error handling](#go-errors)).

**One-line summary:** "defer runs LIFO when the function returns; its arguments are evaluated immediately, and a deferred closure can modify named results to turn a panic into an error. recover only works in a deferred function of the same goroutine, so a panic in a goroutine I started isn't caught by the caller. I recover only at boundaries such as HTTP middleware; ordinary failures are returned errors."

Tham khảo thêm / Further reading: [Golang: Defer, Panic, Recover](https://minhnhat97kg.github.io/docsify/content/golang-defer-panic-recover/vi.md)

@@@ go-goroutine-leak | Goroutine leak là gì và làm sao tìm ra? / What is a goroutine leak and how do you find it? | go | go,concurrency,memory-leak | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** Một goroutine bị chặn mãi mãi và không bao giờ kết thúc. GC **không thu hồi** goroutine đang bị chặn, nên số goroutine và bộ nhớ (stack cùng mọi thứ nó tham chiếu) tăng dần tới khi service chậm hoặc bị OOM.

**Ví dụ đời thường:** nhân viên được dặn "đứng chờ ở cửa tới khi khách tới lấy hàng", nhưng khách đã bỏ đi. Không ai báo cho anh ta, nên anh đứng đó mãi. Mỗi ngày thêm vài người như vậy, cửa hàng hết chỗ.

**Nguyên nhân thường gặp:**
- **Gửi vào channel không ai đọc**, ví dụ hàm gọi đã timeout và bỏ đi.
- **Đọc từ channel không ai đóng**.
- `select` thiếu nhánh `ctx.Done()`.
- Không đóng `resp.Body` của HTTP, hoặc `time.Ticker` không được `Stop()`.

```go
func fetch(ctx context.Context) (string, error) {
    ch := make(chan string)          // LỖI: unbuffered
    go func() { ch <- slowCall() }() // nếu ctx hết hạn trước, goroutine này kẹt mãi
    select {
    case v := <-ch:
        return v, nil
    case <-ctx.Done():
        return "", ctx.Err()
    }
}
// Sửa: ch := make(chan string, 1): goroutine gửi được vào buffer rồi thoát
```

**Cách sửa:**
- Mọi thao tác có thể chặn đều có lối thoát qua `select` với `ctx.Done()`.
- Buffer kích thước 1 khi một kết quả có thể bị bỏ rơi.
- Người tạo channel (phía gửi) chịu trách nhiệm đóng nó.

**Cách phát hiện:**
- Theo dõi `runtime.NumGoroutine()` hoặc metric `go_goroutines`: tăng đều và không giảm là dấu hiệu.
- Lấy goroutine profile bằng pprof (`/debug/pprof/goroutine?debug=2`) để xem hàng nghìn goroutine đang kẹt ở cùng một dòng ([profiling](#go-profiling-testing)).
- Trong test, dùng `go.uber.org/goleak` để test thất bại nếu còn goroutine sót lại.

**Câu nói ngắn:** "Goroutine leak là goroutine bị chặn mãi và GC không thu hồi được, thường do gửi vào channel không ai đọc sau khi caller timeout, đọc channel không ai đóng, hoặc thiếu nhánh ctx.Done(). Tôi sửa bằng cách cho mọi chỗ chặn một lối thoát qua context, hoặc buffer 1 cho kết quả có thể bị bỏ rơi; phát hiện bằng metric số goroutine, pprof goroutine profile và goleak trong test."

### English

**What it is:** a goroutine that blocks forever and never finishes. The GC **does not reclaim** blocked goroutines, so the goroutine count and memory (its stack and everything it references) grow until the service slows down or is OOM-killed.

**Everyday example:** a clerk is told "wait at the door until the customer collects the parcel", but the customer has left. Nobody tells him, so he waits forever. A few more like him every day and the shop runs out of room.

**Common causes:**
- **Sending on a channel nobody reads**, for example after the caller timed out and left.
- **Reading from a channel nobody closes**.
- A `select` missing a `ctx.Done()` case.
- HTTP `resp.Body` never closed, or a `time.Ticker` never stopped.

```go
func fetch(ctx context.Context) (string, error) {
    ch := make(chan string)          // BUG: unbuffered
    go func() { ch <- slowCall() }() // if ctx expires first, this goroutine is stuck forever
    select {
    case v := <-ch:
        return v, nil
    case <-ctx.Done():
        return "", ctx.Err()
    }
}
// Fix: ch := make(chan string, 1): the goroutine sends into the buffer and exits
```

**Fixes:**
- Give every blocking operation a way out through a `select` on `ctx.Done()`.
- A buffer of size 1 when a single result may be abandoned.
- Whoever creates a channel (the sending side) is responsible for closing it.

**Detection:**
- Watch `runtime.NumGoroutine()` or the `go_goroutines` metric: steady growth that never drops is the sign.
- Take a goroutine profile with pprof (`/debug/pprof/goroutine?debug=2`) to see thousands of goroutines stuck on the same line ([profiling](#go-profiling-testing)).
- In tests, `go.uber.org/goleak` fails a test that leaves goroutines behind.

**One-line summary:** "A goroutine leak is a goroutine blocked forever that the GC cannot reclaim, usually from sending on a channel nobody reads after the caller timed out, reading a channel nobody closes, or a missing ctx.Done() case. I fix it by giving every blocking point an exit via context, or a buffer of 1 for results that may be abandoned, and detect it with the goroutine metric, the pprof goroutine profile and goleak in tests."

Tham khảo thêm / Further reading: [Golang: Goroutine Leak](https://minhnhat97kg.github.io/docsify/content/golang-gorountine-leak/vi.md)

@@@ go-interface-nil | Interface được biểu diễn thế nào, và vì sao error nil lại khác nil? / How are interfaces represented, and why can a nil error be non-nil? | go | go,internals,interface | qa | Go language
### Tiếng Việt

**Nó là gì?** Một giá trị interface trong Go gồm **hai phần**: con trỏ tới **kiểu** (bảng `itab`, hoặc chỉ kiểu với interface rỗng) và con trỏ tới **dữ liệu**. Interface chỉ bằng `nil` khi **cả hai** đều nil.

**Ví dụ đời thường:** một cái hộp có dán nhãn. Hộp "không có gì" là hộp không nhãn và không đồ. Một hộp dán nhãn "Lỗi của tôi" nhưng bên trong trống thì **vẫn không phải hộp rỗng**, vì nó có nhãn.

**Nó chạy ra sao, lỗi kinh điển:**
```go
type MyError struct{}
func (*MyError) Error() string { return "my" }

func find() error {
    var e *MyError = nil
    return e            // interface giữ (kiểu *MyError, dữ liệu nil): KHÁC nil!
}

err := find()
fmt.Println(err != nil) // true: người gọi tưởng có lỗi
```
Đã chạy với Go 1.24: `err != nil` là `true`.

**Cách sửa:** khi thành công thì `return nil` bằng chữ; khai báo kiểu trả về là `error`, không bao giờ là con trỏ lỗi cụ thể như `*MyError`. Cùng ý: `var i interface{} = (*int)(nil)` cho `i == nil` là `false`.

**Thành phần sâu hơn:** `itab` chứa kiểu cụ thể và bảng con trỏ tới các method, nên gọi method qua interface là một lần tra bảng (dynamic dispatch). Gán một giá trị không phải con trỏ vào interface có thể làm nó escape lên heap ([stack và heap](#go-stack-heap)).

**Ưu điểm của interface trong Go:** **ngầm định**, không cần `implements`; kiểu nào có đủ method là thỏa, nên định nghĩa interface nhỏ ngay ở phía dùng rất dễ ([SOLID kiểu Go](#go-design)).

**Nhược điểm:** bẫy nil ở trên; gọi qua interface chậm hơn gọi trực tiếp một chút và cản trở inline.

**Câu nói ngắn:** "Interface là cặp (kiểu, dữ liệu) và chỉ nil khi cả hai nil. Trả một *MyError nil qua kiểu error tạo interface có kiểu nhưng dữ liệu nil, nên err != nil là true. Vì vậy tôi luôn return nil bằng chữ khi thành công và khai báo kiểu trả về là error."

### English

**What it is:** a Go interface value has **two parts**: a pointer to the **type** (the `itab`, or just the type for the empty interface) and a pointer to the **data**. It equals `nil` only when **both** are nil.

**Everyday example:** a labelled box. An "empty" box has no label and no contents. A box labelled "My error" with nothing inside is **still not an empty box**, because it has a label.

**How it runs, the classic bug:**
```go
type MyError struct{}
func (*MyError) Error() string { return "my" }

func find() error {
    var e *MyError = nil
    return e            // the interface holds (type *MyError, data nil): NOT nil!
}

err := find()
fmt.Println(err != nil) // true: the caller thinks it failed
```
Run with Go 1.24: `err != nil` was `true`.

**Fix:** return a literal `nil` on success; declare the return type as `error`, never as a concrete error pointer such as `*MyError`. Same idea: `var i interface{} = (*int)(nil)` gives `i == nil` false.

**One level deeper:** the `itab` holds the concrete type and a table of method pointers, so a call through an interface is a table lookup (dynamic dispatch). Assigning a non-pointer value to an interface can make it escape to the heap ([stack and heap](#go-stack-heap)).

**Pros of Go interfaces:** they are **implicit**, no `implements`; any type with the methods satisfies them, so defining a small interface on the consumer side is easy ([Go-style SOLID](#go-design)).

**Cons:** the nil trap above; calls through an interface are slightly slower than direct calls and block inlining.

**One-line summary:** "An interface is a (type, data) pair and is nil only when both are nil. Returning a nil *MyError through an error return type creates an interface with a type but nil data, so err != nil is true. That's why I always return a literal nil on success and declare the return type as error."

Tham khảo thêm / Further reading: [Golang - Interface Internals](https://minhnhat97kg.github.io/docsify/content/golang-interface/vi.md)

@@@ go-map | Map trong Go hoạt động thế nào, và làm sao cho an toàn khi nhiều goroutine dùng? / How does a Go map work, and how do you make it concurrency-safe? | go | go,internals,map,concurrency | qa | Go language
### Tiếng Việt

**Nó là gì?** `map[K]V` là bảng băm (hash table): tra, thêm, xóa trung bình O(1). Key phải `comparable` (dùng được `==`).

**Ví dụ đời thường:** tủ thư có nhiều ngăn. Tên người nhận được "băm" ra số ngăn; mỗi ngăn chứa vài lá thư. Ngăn quá đầy thì thay tủ lớn gấp đôi và chuyển thư dần dần.

**Thành phần và cách chạy:**
- Trước Go 1.24: mảng các **bucket**, mỗi bucket chứa tối đa **8 cặp** key-value, có overflow bucket khi va chạm. Khi load factor quá cao, map **tăng gấp đôi** và chuyển các entry **dần dần** trong các lần ghi sau, để không lần ghi nào phải trả toàn bộ chi phí.
- Từ Go 1.24: runtime dùng thiết kế **Swiss table** (nhóm 8 ô kèm byte điều khiển, dò nhanh hơn), nhưng hành vi bạn quan sát được vẫn như cũ.
- **Thứ tự duyệt được cố ý làm ngẫu nhiên**, để không ai phụ thuộc vào nó.
- Không lấy được địa chỉ phần tử (`&m[k]` lỗi biên dịch), vì phần tử có thể bị di chuyển khi map lớn lên.

**Không an toàn khi ghi đồng thời:** runtime phát hiện và **dừng chương trình** với "concurrent map writes", thay vì âm thầm làm hỏng dữ liệu. Đây là lựa chọn có chủ đích để trường hợp phổ biến (một goroutine) luôn nhanh.

**Ba lựa chọn khi cần dùng chung:**

| Cách | Khi nào dùng |
|---|---|
| map + `sync.RWMutex` (hoặc `Mutex`) | Mặc định, hầu hết trường hợp |
| `sync.Map` | Key ghi một lần đọc nhiều lần (cache), hoặc mỗi goroutine đụng tới nhóm key riêng |
| Chia shard: N map, mỗi map một mutex, chọn theo hash của key | Tranh chấp rất cao |

Tương đương bên Java: cách 1 giống `Collections.synchronizedMap`, cách 3 giống ý tưởng của `ConcurrentHashMap`.

**Bẫy:** đọc trong khi goroutine khác ghi cũng là data race; `go test -race` bắt được ([race](#go-race)). Map không tự co lại sau khi xóa nhiều phần tử: cần thì tạo map mới.

**Câu nói ngắn:** "Map là hash table; trước Go 1.24 là bucket 8 cặp có overflow, từ 1.24 là Swiss table, lớn lên bằng cách gấp đôi và chuyển dần, thứ tự duyệt ngẫu nhiên. Map không an toàn khi ghi đồng thời, runtime sẽ dừng chương trình. Tôi mặc định dùng map với RWMutex, dùng sync.Map cho key ghi một lần đọc nhiều, và chia shard khi tranh chấp cao."

### English

**What it is:** `map[K]V` is a hash table: lookup, insert and delete are O(1) on average. Keys must be `comparable` (support `==`).

**Everyday example:** a mail rack with many slots. The recipient's name is "hashed" into a slot number; each slot holds a few letters. When slots get too full, you get a rack twice the size and move letters across gradually.

**Components and how it runs:**
- Before Go 1.24: an array of **buckets**, each holding up to **8 key-value pairs**, with overflow buckets on collision. When the load factor gets too high, the map **doubles** and moves entries **incrementally** during later writes, so no single write pays the full cost.
- Since Go 1.24: the runtime uses a **Swiss table** design (groups of 8 slots with control bytes, faster probing), but the behaviour you observe is the same.
- **Iteration order is deliberately randomised**, so nobody depends on it.
- You cannot take an element's address (`&m[k]` does not compile), since elements may move when the map grows.

**Not safe for concurrent writes:** the runtime detects it and **aborts** with "concurrent map writes" instead of silently corrupting data. A deliberate choice to keep the common single-goroutine case fast.

**Three options for shared use:**

| Option | When to use |
|---|---|
| map + `sync.RWMutex` (or `Mutex`) | The default, most cases |
| `sync.Map` | Keys written once and read many times (caches), or goroutines touching disjoint keys |
| Sharding: N maps, one mutex each, chosen by key hash | Very high contention |

Java equivalents: option 1 is like `Collections.synchronizedMap`, option 3 is the idea behind `ConcurrentHashMap`.

**Traps:** reading while another goroutine writes is also a data race, which `go test -race` catches ([races](#go-race)). Maps do not shrink after many deletes: create a new map if needed.

**One-line summary:** "A map is a hash table; before Go 1.24 buckets of 8 pairs with overflow, since 1.24 a Swiss table, growing by doubling with incremental evacuation, and iteration order is random. Maps are not safe for concurrent writes; the runtime aborts. I default to a map with an RWMutex, use sync.Map for write-once read-many keys, and shard under heavy contention."

Tham khảo thêm / Further reading: [Golang - Map Internals & Thread Safety](https://minhnhat97kg.github.io/docsify/content/golang-map-internals-thread-safety/vi.md)

@@@ go-slices | Slice hoạt động bên trong thế nào, và bẫy của append. / Explain slice internals and the append gotcha. | go | go,internals,slice | qa | Go language
### Tiếng Việt

**Nó là gì?** Slice là một "khung nhìn" lên một mảng. Header của nó có **ba trường**: con trỏ tới mảng nền, **độ dài** (`len`) và **sức chứa** (`cap`). Cắt slice (`a[1:3]`) tạo header mới **trên cùng mảng nền**, nên hai slice có thể dùng chung bộ nhớ.

**Ví dụ đời thường:** một dãy 4 ghế (mảng nền). Slice `b` là tờ giấy ghi "từ ghế 1, dùng 2 ghế, còn được mở rộng tới ghế 4". Hai tờ giấy có thể cùng chỉ vào một số ghế; ai ngồi đè lên thì người kia cũng thấy.

**Nó chạy ra sao:** `append` ghi **tại chỗ** nếu còn sức chứa; hết sức chứa thì cấp phát mảng lớn hơn (khoảng gấp đôi khi nhỏ, tăng chậm hơn khi lớn) và chép sang.

**Bẫy append:** append vào một slice con còn dư sức chứa sẽ **ghi đè phần tử của slice gốc**.
```go
a := []int{1, 2, 3, 4}
b := a[:2]
b = append(b, 99)   // a bây giờ là [1 2 99 4]

c := a[:2:2]        // full slice expression: cap = 2
c = append(c, 7)    // phải cấp phát mảng mới, a không bị đổi
```
Đã chạy với Go 1.24: `a` thành `[1 2 99 4]` sau append thứ nhất, và vẫn là `[1 2 99 4]` sau append vào `c`.

**Cách sửa:** dùng full slice expression `a[lo:hi:max]` để giới hạn sức chứa, hoặc `copy` sang slice mới (`slices.Clone` từ Go 1.21).

**Bẫy khác:**
- Giữ một slice nhỏ của một mảng khổng lồ thì **cả mảng không được giải phóng**; chép phần cần dùng ra.
- Luôn dùng kết quả của `append` (`b = append(b, x)`), vì header có thể đổi.
- Slice `nil` và slice rỗng đều có `len` 0 và dùng `append` được, nhưng `json.Marshal` cho `null` với cái đầu và `[]` với cái sau.

**Ưu điểm:** cắt rẻ (không chép), append trung bình O(1).

**Khi nào tối ưu:** biết trước kích thước thì cấp sẵn `make([]T, 0, n)` để tránh nhiều lần tăng.

**Câu nói ngắn:** "Slice là header gồm con trỏ, len và cap trên một mảng nền; cắt slice dùng chung mảng. append ghi tại chỗ nếu còn cap, nên append vào slice con có thể ghi đè slice gốc. Tôi tránh bằng full slice expression a[:2:2] hoặc copy, cấp sẵn cap khi biết kích thước, và chép ra khi chỉ cần một phần nhỏ của mảng lớn."

### English

**What it is:** a slice is a "view" onto an array. Its header has **three fields**: a pointer to the underlying array, a **length** (`len`) and a **capacity** (`cap`). Slicing (`a[1:3]`) creates a new header **over the same array**, so two slices can share memory.

**Everyday example:** a row of 4 seats (the array). Slice `b` is a note saying "from seat 1, use 2 seats, may extend to seat 4". Two notes can point at some of the same seats; if someone sits on one, the other note sees it.

**How it runs:** `append` writes **in place** if there is capacity; otherwise it allocates a bigger array (roughly doubling when small, growing more slowly when large) and copies.

**The append gotcha:** appending to a sub-slice with spare capacity **overwrites the original slice's elements**.
```go
a := []int{1, 2, 3, 4}
b := a[:2]
b = append(b, 99)   // a is now [1 2 99 4]

c := a[:2:2]        // full slice expression: cap = 2
c = append(c, 7)    // must allocate a new array, a is unchanged
```
Run with Go 1.24: `a` became `[1 2 99 4]` after the first append and stayed `[1 2 99 4]` after appending to `c`.

**Fixes:** a full slice expression `a[lo:hi:max]` to cap the capacity, or `copy` into a new slice (`slices.Clone` since Go 1.21).

**Other traps:**
- Holding a small slice of a huge array **keeps the whole array alive**; copy out what you need.
- Always use `append`'s result (`b = append(b, x)`), since the header may change.
- A `nil` slice and an empty slice both have `len` 0 and work with `append`, but `json.Marshal` gives `null` for the first and `[]` for the second.

**Pros:** slicing is cheap (no copy), append is amortised O(1).

**When to optimise:** if you know the final size, preallocate with `make([]T, 0, n)` to avoid repeated growth.

**One-line summary:** "A slice is a header of pointer, len and cap over an underlying array, and slicing shares that array. append writes in place when there is capacity, so appending to a sub-slice can overwrite the original. I avoid it with a full slice expression a[:2:2] or a copy, preallocate capacity when I know the size, and copy out when I only need a small part of a big array."

Tham khảo thêm / Further reading: [Golang - Slices Internals](https://minhnhat97kg.github.io/docsify/content/golang-slices/vi.md)

@@@ go-stack-heap | Stack và heap trong Go: escape analysis là gì? / Stack vs heap in Go: what is escape analysis? | go | go,internals,memory,performance | qa | Go runtime
### Tiếng Việt

**Nó là gì?** Trong Go, **compiler** quyết định mỗi giá trị nằm ở đâu, không phải lập trình viên. Nếu chứng minh được giá trị **không sống lâu hơn hàm**, nó nằm trên **stack** của goroutine: cấp phát gần như miễn phí, tự giải phóng khi hàm trả về. Ngược lại, nó **"escape" lên heap** và GC phải quản lý. Quá trình compiler phân tích việc này gọi là **escape analysis**.

**Ví dụ đời thường:** stack là giấy nháp trên bàn làm bài: làm xong là vứt, không cần ai dọn. Heap là hồ sơ cất vào tủ chung: ai cũng có thể lấy ra dùng sau, nên phải có người (GC) định kỳ đi dọn hồ sơ không còn ai cần.

**Lý do thường làm giá trị escape:**
- Trả về **con trỏ tới biến cục bộ**.
- Gán vào **interface** (ví dụ truyền vào `fmt.Println`).
- Bị **closure** sống lâu hơn lời gọi bắt lấy (ví dụ goroutine).
- Kích thước **không biết lúc biên dịch** (`make([]byte, n)` với n là biến) hoặc quá lớn.

**Nó chạy ra sao:** xem quyết định của compiler bằng
```bash
go build -gcflags='-m' ./...
# ./user.go:12:9: &User{...} escapes to heap
# ./sum.go:5:13: xs does not escape
```

**Stack của goroutine:** bắt đầu nhỏ, khoảng **2 KB**, và **tự lớn** bằng cách cấp phát stack mới lớn hơn rồi chép sang (con trỏ trỏ vào stack được cập nhật). Đây là lý do goroutine rẻ ([scheduler GMP](#go-scheduler-gmp)).

**Ưu điểm của việc giảm escape:** ít cấp phát heap thì GC ít việc hơn, độ trễ ổn định hơn.

**Nhược điểm và bẫy:** tối ưu sớm làm code khó đọc (tránh con trỏ một cách cứng nhắc có thể còn chậm hơn vì phải chép struct lớn).

**Khi nào tối ưu:** chỉ khi benchmark với `-benchmem` hoặc profile `allocs` cho thấy cấp phát là vấn đề ([profiling](#go-profiling-testing)). Cách làm: cấp sẵn sức chứa, dùng lại buffer bằng `sync.Pool`, tránh con trỏ không cần thiết trên đường nóng (hot path).

**Câu nói ngắn:** "Compiler quyết định stack hay heap bằng escape analysis: giá trị không sống lâu hơn hàm thì ở stack, rẻ và tự giải phóng; trả con trỏ ra ngoài, gán vào interface hay bị closure giữ thì escape lên heap và GC phải dọn. Tôi xem bằng -gcflags=-m, và chỉ tối ưu khi benchmark hoặc profile cho thấy cấp phát là vấn đề."

### English

**What it is:** in Go, the **compiler** decides where each value lives, not the programmer. If it can prove a value **does not outlive the function**, it goes on the goroutine's **stack**: nearly free to allocate, freed automatically on return. Otherwise it **"escapes" to the heap** and the GC must manage it. The compiler's analysis is called **escape analysis**.

**Everyday example:** the stack is scrap paper on your desk: done, thrown away, nobody has to clean up. The heap is a file put in a shared cabinet: anyone may use it later, so someone (the GC) must periodically clear out files nobody needs.

**Typical reasons a value escapes:**
- Returning a **pointer to a local variable**.
- Storing it in an **interface** (for example passing it to `fmt.Println`).
- Being captured by a **closure** that outlives the call (for example a goroutine).
- A size **unknown at compile time** (`make([]byte, n)` with variable n) or too large.

**How it runs:** see the compiler's decisions with
```bash
go build -gcflags='-m' ./...
# ./user.go:12:9: &User{...} escapes to heap
# ./sum.go:5:13: xs does not escape
```

**Goroutine stacks:** start small, around **2 KB**, and **grow** by allocating a larger stack and copying (pointers into the stack are updated). That is why goroutines are cheap ([GMP scheduler](#go-scheduler-gmp)).

**Pros of fewer escapes:** fewer heap allocations mean less GC work and steadier latency.

**Cons and traps:** premature optimisation hurts readability (avoiding pointers dogmatically can even be slower, since large structs get copied).

**When to optimise:** only when a `-benchmem` benchmark or an `allocs` profile shows allocations matter ([profiling](#go-profiling-testing)). How: preallocate capacity, reuse buffers with `sync.Pool`, avoid needless pointers on hot paths.

**One-line summary:** "The compiler decides stack or heap via escape analysis: a value that doesn't outlive the function stays on the stack, cheap and freed automatically; returning a pointer, storing in an interface or capture by a long-lived closure makes it escape to the heap for the GC. I check with -gcflags=-m and only optimise when a benchmark or profile shows allocations matter."

Tham khảo thêm / Further reading: [Golang - Stack & Heap](https://minhnhat97kg.github.io/docsify/content/golang-stack-heap/vi.md)

@@@ go-gc | GC của Go hoạt động thế nào, so với JVM? / How does Go's garbage collector work, compared with the JVM? | go | go,gc,performance,jvm | qa | Go runtime
### Tiếng Việt

**Nó là gì?** Go dùng bộ thu gom rác **tri-color mark-and-sweep**, chạy **đồng thời** với chương trình, **không phân thế hệ** (non-generational) và **không nén** (non-compacting). Mục tiêu chính là **độ trễ thấp**: các lần dừng toàn bộ chương trình (stop-the-world) thường dưới một mili giây.

**Ví dụ đời thường:** dọn nhà trong khi cả nhà vẫn sinh hoạt. Người dọn dán nhãn: xanh là "đã kiểm, còn dùng", xám là "còn dùng nhưng chưa kiểm những thứ nó liên quan", trắng là "chưa ai đụng tới". Kiểm xong, thứ gì còn trắng thì đem bỏ. Ai di chuyển đồ trong lúc dọn thì phải báo (write barrier) để người dọn không bỏ nhầm.

**Thành phần:**
- **Mark:** từ các gốc (stack, biến toàn cục) đánh dấu mọi thứ còn tham chiếu được; chạy song song với chương trình, dùng khoảng 25% CPU.
- **Write barrier:** bật trong lúc mark, ghi nhận các con trỏ bị thay đổi để không bỏ sót.
- **Mark assist:** goroutine nào cấp phát quá nhanh trong lúc GC chạy thì bị bắt phụ đánh dấu, để GC theo kịp.
- **Sweep:** thu hồi vùng nhớ trắng, làm dần dần.

**Hai nút chỉnh:**
- `GOGC` (mặc định 100): bắt đầu chu kỳ mới khi heap tăng thêm 100% so với heap còn sống sau lần trước.
- `GOMEMLIMIT` (Go 1.19): giới hạn bộ nhớ mềm; gần tới giới hạn thì GC chạy nhiều hơn. Rất hữu ích trong container để tránh bị OOM-kill.

**So với JVM:**

| | Go | JVM (G1, ZGC) |
|---|---|---|
| Phân thế hệ | Không | Có (ZGC có từ Java 21) |
| Nén vùng nhớ | Không | Có |
| Ưu tiên | Độ trễ thấp, đơn giản | Thông lượng cao với nhiều cấp phát |
| Số nút chỉnh | Hai | Rất nhiều |
| Giảm áp lực GC | Escape analysis giữ nhiều giá trị trên stack | Cấp phát nhanh ở young gen, dọn rẻ |

**Ưu điểm:** dừng ngắn, gần như không cần chỉnh.

**Nhược điểm:** tốn thêm CPU khi cấp phát nhiều; không nén nên có thể phân mảnh.

**Khi nào cần quan tâm:** CPU tốn nhiều cho GC trong profile, hoặc RSS tăng trong container. Ở cả Go lẫn Java, cách chỉnh GC tốt nhất vẫn là **cấp phát ít hơn** ([stack và heap](#go-stack-heap)).

**Câu nói ngắn:** "GC của Go là tri-color mark-and-sweep chạy đồng thời, có write barrier, không phân thế hệ và không nén, nên dừng thường dưới một mili giây. Có hai nút: GOGC quyết định khi nào chạy, GOMEMLIMIT là giới hạn mềm hữu ích trong container. JVM phân thế hệ và nén nên hợp với nhiều cấp phát nhưng có nhiều nút chỉnh hơn; còn ở cả hai, cách chỉnh tốt nhất là cấp phát ít hơn."

### English

**What it is:** Go uses a **tri-colour mark-and-sweep** collector that runs **concurrently** with the program, is **non-generational** and **non-compacting**. Its main goal is **low latency**: stop-the-world pauses are typically well under a millisecond.

**Everyday example:** cleaning the house while the family keeps living in it. The cleaner tags items: black means "checked, in use", grey means "in use but its related items not checked yet", white means "not reached". When checking is done, anything still white is thrown out. Anyone moving things during the clean-up must say so (the write barrier) so nothing is thrown out by mistake.

**Components:**
- **Mark:** from the roots (stacks, globals), marks everything still reachable; runs alongside the program using about 25% of CPU.
- **Write barrier:** enabled during marking, records changed pointers so nothing is missed.
- **Mark assist:** goroutines allocating too fast during a cycle are made to help mark, so the GC keeps up.
- **Sweep:** reclaims white memory, incrementally.

**Two knobs:**
- `GOGC` (default 100): start a new cycle when the heap grows 100% over the live heap left by the last one.
- `GOMEMLIMIT` (Go 1.19): a soft memory limit; near it the GC runs more often. Very useful in containers to avoid OOM kills.

**Compared with the JVM:**

| | Go | JVM (G1, ZGC) |
|---|---|---|
| Generational | No | Yes (ZGC since Java 21) |
| Compacting | No | Yes |
| Priority | Low latency, simplicity | Throughput under heavy allocation |
| Tuning knobs | Two | Very many |
| Reducing GC pressure | Escape analysis keeps many values on the stack | Fast young-gen allocation, cheap collection |

**Pros:** short pauses, almost no tuning needed.

**Cons:** extra CPU under heavy allocation; no compaction, so fragmentation is possible.

**When to care:** a profile shows a lot of CPU in GC, or RSS grows in a container. In both Go and Java, the best GC tuning is still **allocating less** ([stack and heap](#go-stack-heap)).

**One-line summary:** "Go's GC is a concurrent tri-colour mark-and-sweep with a write barrier, non-generational and non-compacting, so pauses are usually under a millisecond. There are two knobs: GOGC decides when it runs, and GOMEMLIMIT is a soft limit that helps in containers. The JVM is generational and compacting, which suits heavy allocation but has far more knobs; in both, the best tuning is allocating less."

Tham khảo thêm / Further reading: [Golang - Garbage Collector](https://minhnhat97kg.github.io/docsify/content/golang-gc/vi.md)

@@@ go-sync | Mutex, RWMutex và atomic: khi nào dùng cái nào? / Mutex vs RWMutex vs atomic: when do you use each? | go | go,concurrency,mutex,atomic | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** Ba công cụ để nhiều goroutine dùng chung dữ liệu an toàn:
- `sync/atomic`: thao tác **không khóa** trên **một giá trị** (số đếm, cờ, con trỏ).
- `sync.Mutex`: khóa loại trừ, mỗi lúc **một** goroutine vào vùng găng (critical section).
- `sync.RWMutex`: **nhiều người đọc** cùng lúc **hoặc một người ghi**.

**Ví dụ đời thường:** atomic như bấm máy đếm người ở cửa: một nút bấm, không cần xếp hàng. Mutex như phòng thử đồ một chỗ: một người vào thì khóa cửa. RWMutex như phòng đọc thư viện: nhiều người cùng đọc được, nhưng khi thủ thư sắp xếp lại kệ thì mọi người phải ra ngoài.

**Nó chạy ra sao và khi nào dùng:**

| Công cụ | Dùng khi | Lưu ý |
|---|---|---|
| `atomic` (`atomic.Int64`, `atomic.Pointer[T]`) | Một giá trị đơn: số đếm, cờ, đổi con trỏ tới config bất biến | Nhanh nhất; không bảo vệ được ràng buộc giữa nhiều trường |
| `Mutex` | Vùng găng đụng nhiều trường, hoặc đọc rồi sửa rồi ghi | Giữ vùng găng ngắn; không làm I/O khi đang giữ khóa |
| `RWMutex` | Đọc nhiều hơn ghi rất nhiều và phần đọc không quá nhỏ | Với vùng găng rất ngắn có thể chậm hơn Mutex vì phải đếm người đọc |

**Ví dụ bẫy:** cập nhật số dư "kiểm tra rồi trừ" phải nằm **trong một vùng găng**, hoặc dùng một vòng lặp compare-and-swap. Hai thao tác atomic riêng (một lần đọc, một lần ghi) **vẫn race**.
```go
var mu sync.Mutex
func Withdraw(acc *Account, amt int64) error {
    mu.Lock()
    defer mu.Unlock()
    if acc.Balance < amt {      // kiểm tra và trừ trong cùng vùng găng
        return ErrInsufficient
    }
    acc.Balance -= amt
    return nil
}
```

**Bẫy khác:** `sync.Mutex` không được copy sau khi dùng (`go vet` báo); mutex của Go **không re-entrant**: một goroutine `Lock` hai lần sẽ tự deadlock.

**Lựa chọn thứ tư:** theo châm ngôn của Go, nhiều khi gọn hơn là giao trạng thái cho **một goroutine sở hữu** và giao tiếp với nó qua channel.

**Câu nói ngắn:** "atomic cho một giá trị đơn như số đếm hay đổi con trỏ config, nhanh nhưng không giữ được ràng buộc giữa nhiều trường. Mutex cho vùng găng nhiều trường hoặc đọc-sửa-ghi, giữ ngắn và không làm I/O. RWMutex khi đọc nhiều hơn ghi rất nhiều và phần đọc không quá nhỏ. Kiểm tra rồi trừ số dư phải nằm trong một vùng găng; hai thao tác atomic riêng vẫn race."

### English

**What it is:** three tools for goroutines to share data safely:
- `sync/atomic`: **lock-free** operations on **one value** (counter, flag, pointer).
- `sync.Mutex`: mutual exclusion, **one** goroutine in the critical section at a time.
- `sync.RWMutex`: **many readers** at once **or one writer**.

**Everyday example:** atomic is the clicker counting people at a door: one press, no queue. A mutex is a single fitting room: one person inside locks the door. An RWMutex is a library reading room: many can read together, but when the librarian rearranges the shelves everyone steps out.

**How it runs and when to use each:**

| Tool | Use when | Note |
|---|---|---|
| `atomic` (`atomic.Int64`, `atomic.Pointer[T]`) | A single value: counters, flags, swapping a pointer to immutable config | Fastest; cannot protect an invariant across several fields |
| `Mutex` | A critical section touching several fields, or read-modify-write | Keep it short; never do I/O while holding it |
| `RWMutex` | Reads vastly outnumber writes and the read section isn't tiny | For very short sections it can be slower than a Mutex because it tracks readers |

**Trap example:** a balance update that "checks then subtracts" must be **one critical section**, or a compare-and-swap loop. Two separate atomic operations (one read, one write) **still race**.
```go
var mu sync.Mutex
func Withdraw(acc *Account, amt int64) error {
    mu.Lock()
    defer mu.Unlock()
    if acc.Balance < amt {      // check and subtract in the same critical section
        return ErrInsufficient
    }
    acc.Balance -= amt
    return nil
}
```

**Other traps:** a `sync.Mutex` must not be copied after use (`go vet` reports it); Go mutexes are **not re-entrant**: a goroutine locking twice deadlocks itself.

**A fourth option:** per the Go proverb, it is often cleaner to give **one goroutine ownership** of the state and talk to it through channels.

**One-line summary:** "atomic for a single value such as a counter or swapping a config pointer, fast but unable to hold an invariant across fields. A Mutex for multi-field or read-modify-write critical sections, kept short with no I/O. An RWMutex when reads vastly outnumber writes and the read section isn't tiny. Check-then-subtract on a balance must be one critical section; two separate atomics still race."

Tham khảo thêm / Further reading: [Golang - Mutex vs Atomic vs RWMutex](https://minhnhat97kg.github.io/docsify/content/golang-mutex-vs-atomic-vs-rwmutex/vi.md)

@@@ go-race | Race condition và data race: phát hiện và sửa thế nào? / Race condition vs data race: how do you detect and fix them? | go | go,concurrency,race-condition | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** Hai khái niệm hay bị nhầm:
- **Data race:** hai goroutine truy cập **cùng một vùng nhớ cùng lúc**, ít nhất một bên **ghi**, và **không có đồng bộ**. Kết quả không xác định theo mô hình bộ nhớ của Go.
- **Race condition:** **lỗi logic** khi kết quả phụ thuộc vào thứ tự thời gian, **kể cả khi mọi truy cập đều đã đồng bộ**. Dạng kinh điển: kiểm tra rồi hành động (check-then-act).

**Ví dụ đời thường:** tài khoản có 100. Hai người rút 80 cùng lúc ở hai máy ATM. Cả hai máy đọc thấy 100, cả hai cho rút, cả hai ghi 20. Mất một lần cập nhật (lost update), ngân hàng mất 80.

**Có thể có cái này mà không có cái kia:** mỗi lần đọc và ghi số dư đều được khóa riêng thì hết data race, nhưng vẫn còn race condition, vì khoảng giữa "đọc" và "ghi" không được bảo vệ.

**Phát hiện:**
- `go test -race` (hoặc `go run -race`, build staging với `-race`): race detector theo dõi truy cập bộ nhớ và in stack trace của cả hai bên.
- Nó chỉ bắt race **thực sự xảy ra** trong lần chạy, nên test phải có đồng thời thật. Chi phí khoảng 5 tới 10 lần CPU và bộ nhớ, nên không bật trên production.
- Race condition (lỗi logic) thì race detector **không** bắt được: cần review và test tải đồng thời.

**Sửa:**
- Bảo vệ **cả cụm kiểm tra và hành động** bằng một mutex ([Mutex, RWMutex, atomic](#go-sync)).
- Dùng atomic compare-and-swap cho một giá trị.
- Với nhiều instance service, khóa trong process **không đủ**: đẩy việc kiểm tra xuống database bằng câu `UPDATE ... SET balance = balance - 80 WHERE id = ? AND balance >= 80` rồi xem số dòng bị ảnh hưởng, hoặc khóa dòng (`SELECT ... FOR UPDATE`), hoặc optimistic locking bằng cột version.

**Câu nói ngắn:** "Data race là hai goroutine cùng truy cập một vùng nhớ, có ghi, không đồng bộ, và race detector bắt được bằng go test -race nếu nó thật sự xảy ra. Race condition là lỗi logic phụ thuộc thời gian như check-then-act, có thể xảy ra dù mọi truy cập đã đồng bộ. Tôi sửa bằng cách khóa cả cụm kiểm tra và hành động, và khi có nhiều instance thì đẩy điều kiện xuống database bằng UPDATE có WHERE."

### English

**What it is:** two concepts often confused:
- **Data race:** two goroutines access **the same memory at the same time**, at least one **writes**, with **no synchronisation**. The result is undefined under Go's memory model.
- **Race condition:** a **logic bug** where the outcome depends on timing, **even if every access is synchronised**. The classic form is check-then-act.

**Everyday example:** an account holds 100. Two people withdraw 80 at the same moment from two ATMs. Both machines read 100, both allow it, both write 20. One update is lost and the bank loses 80.

**You can have one without the other:** if each read and each write of the balance is locked separately, the data race is gone but the race condition remains, because the gap between "read" and "write" is unprotected.

**Detection:**
- `go test -race` (or `go run -race`, staging builds with `-race`): the race detector instruments memory access and prints both stack traces.
- It only catches races that **actually happen** during the run, so tests need real concurrency. It costs roughly 5 to 10 times the CPU and memory, so it is not enabled in production.
- Race conditions (logic bugs) are **not** caught by the detector: they need review and concurrent load tests.

**Fixes:**
- Protect the **whole check-and-act** with one mutex ([Mutex, RWMutex, atomic](#go-sync)).
- Atomic compare-and-swap for a single value.
- With several service instances, an in-process lock is **not enough**: push the check into the database with `UPDATE ... SET balance = balance - 80 WHERE id = ? AND balance >= 80` and check the affected rows, or lock the row (`SELECT ... FOR UPDATE`), or use optimistic locking with a version column.

**One-line summary:** "A data race is two goroutines touching the same memory, one writing, unsynchronised, and go test -race catches it if it actually happens. A race condition is a timing-dependent logic bug such as check-then-act, possible even when every access is synchronised. I fix it by locking the whole check-and-act, and with several instances I push the condition into the database with a conditional UPDATE."

Tham khảo thêm / Further reading: [Concurrency: Race Condition](https://minhnhat97kg.github.io/docsify/content/golang-race-condition/vi.md)

@@@ go-money | Xử lý tiền trong code và trong database thế nào? / How do you handle money in code and in the database? | go | go,money,fintech,precision,database | qa | Go language
### Tiếng Việt

**Nó là gì?** Tiền cần **chính xác tuyệt đối**, nên **không bao giờ dùng số thực dấu phẩy động** (`float64`). Số thực nhị phân không biểu diễn chính xác được 0,1.

**Ví dụ đời thường:** cân vàng bằng cân nhà bếp: mỗi lần lệch một chút không đáng kể, nhưng cân một triệu lần thì lệch thành cả lượng.

```go
f1, f2 := 0.1, 0.2
fmt.Println(f1 + f2)   // 0.30000000000000004
```
Đã chạy với Go 1.24. Lưu ý: viết thẳng hằng số `0.1+0.2 == 0.3` lại cho `true`, vì Go tính hằng số không kiểu một cách chính xác lúc biên dịch. Lỗi chỉ lộ ra khi giá trị nằm trong biến `float64`, tức đúng như trong code thật.

**Hai cách an toàn:**

| Cách | Cách làm | Ưu | Nhược |
|---|---|---|---|
| Số nguyên theo đơn vị nhỏ nhất | `int64` xu (cent) hoặc đồng | Nhanh, chính xác, đơn giản | Phải biết số chữ số thập phân của từng loại tiền; tỷ giá và lãi suất cần thêm độ chính xác |
| Kiểu decimal | `shopspring/decimal` trong Go, `BigDecimal` trong Java, **tạo từ chuỗi**, không tạo từ float | Linh hoạt, có các chế độ làm tròn | Chậm hơn, cấp phát nhiều hơn |

**Trong database:** PostgreSQL dùng `NUMERIC(19,4)` hoặc `BIGINT` cho đơn vị nhỏ nhất; luôn lưu **mã tiền tệ** (`VND`, `USD`) cạnh số tiền.

**Quy tắc làm tròn:**
- Làm tròn **một lần, ở cuối**, không làm tròn ở từng bước.
- Dùng chế độ làm tròn nghiệp vụ quy định, thường là **banker's rounding** (half-even) để tránh lệch có hệ thống.
- **Nhân trước, chia sau**.

**Câu hỏi nối tiếp kinh điển: chia tiền.** Chia 100,00 cho ba người được 33,33 ba lần, mất 1 xu. Cách sửa: chia phần nguyên, rồi phân phần dư một cách xác định.
```go
func split(total int64, n int) []int64 {   // total tính bằng xu
    out := make([]int64, n)
    base, rem := total/int64(n), total%int64(n)
    for i := range out {
        out[i] = base
        if int64(i) < rem {
            out[i]++                       // phân phần dư cho những người đầu
        }
    }
    return out
}
// split(10000, 3) = [3334 3333 3333], tổng đúng 10000
```
Đã chạy và cho đúng kết quả trên.

**Câu nói ngắn:** "Không bao giờ dùng float cho tiền. Tôi lưu số nguyên theo đơn vị nhỏ nhất, hoặc dùng decimal tạo từ chuỗi; trong database là NUMERIC hoặc BIGINT, kèm mã tiền tệ. Làm tròn một lần ở cuối theo chế độ nghiệp vụ, thường là half-even, nhân trước chia sau. Khi chia tiền thì phân phần dư một cách xác định để tổng luôn đúng."

### English

**What it is:** money must be **exact**, so **never use floating point** (`float64`). Binary floating point cannot represent 0.1 exactly.

**Everyday example:** weighing gold on a kitchen scale: each weighing is off by a tiny amount, but over a million weighings the error adds up to real money.

```go
f1, f2 := 0.1, 0.2
fmt.Println(f1 + f2)   // 0.30000000000000004
```
Run with Go 1.24. Note: writing the constant expression `0.1+0.2 == 0.3` directly gives `true`, because Go evaluates untyped constants exactly at compile time. The error only shows once values are in `float64` variables, which is what real code does.

**Two safe options:**

| Option | How | Pros | Cons |
|---|---|---|---|
| Integers in the smallest unit | `int64` cents or đồng | Fast, exact, simple | You must know each currency's decimal places; FX rates and interest need extra precision |
| A decimal type | `shopspring/decimal` in Go, `BigDecimal` in Java, **created from strings**, never from floats | Flexible, has rounding modes | Slower, more allocation |

**In the database:** in PostgreSQL use `NUMERIC(19,4)` or `BIGINT` for minor units; always store the **currency code** (`VND`, `USD`) next to the amount.

**Rounding rules:**
- Round **once, at the end**, not at every step.
- Use the rounding mode the business specifies, often **banker's rounding** (half-even) to avoid systematic bias.
- **Multiply before dividing**.

**The classic follow-up: splitting.** Dividing 100.00 among three people gives 33.33 three times and loses a cent. The fix: divide the whole part, then allocate the remainder deterministically.
```go
func split(total int64, n int) []int64 {   // total in cents
    out := make([]int64, n)
    base, rem := total/int64(n), total%int64(n)
    for i := range out {
        out[i] = base
        if int64(i) < rem {
            out[i]++                       // give the remainder to the first ones
        }
    }
    return out
}
// split(10000, 3) = [3334 3333 3333], total exactly 10000
```
Run, with the result above.

**One-line summary:** "Never use floats for money. I store integers in the smallest unit, or a decimal created from strings; in the database NUMERIC or BIGINT, with the currency code. I round once at the end with the business's mode, usually half-even, and multiply before dividing. When splitting, I allocate the remainder deterministically so the total is always exact."

Tham khảo thêm / Further reading: [Golang - Money Handling & Precision](https://minhnhat97kg.github.io/docsify/content/golang-money-handling-precision/vi.md)

@@@ go-design | SOLID và interface trông thế nào trong Go? / How do SOLID and interfaces look in idiomatic Go? | go | go,solid,design,interface | qa | Go language
### Tiếng Việt

**Nó là gì?** Go không có class và kế thừa, nên SOLID thể hiện qua **package nhỏ** và **interface ngầm định** (kiểu nào có đủ method là tự thỏa interface, không cần khai báo `implements`).

**Ví dụ đời thường:** ổ cắm điện. Thiết bị nào có phích cắm đúng chuẩn là cắm được, không cần đăng ký với hãng làm ổ cắm. Và chủ nhà tự quyết định cần ổ cắm loại gì, chứ không phải nhà sản xuất thiết bị.

**Các nguyên tắc theo kiểu Go:**
- **Nhận interface, trả về struct** (accept interfaces, return structs): **bên dùng** định nghĩa interface nhỏ mình cần, ngay cạnh chỗ dùng; bên cung cấp trả về kiểu cụ thể. Interface nhỏ là interface segregation; truyền bản giả vào khi test là dependency inversion.
```go
// trong package service, bên dùng
type UserStore interface {
    Get(ctx context.Context, id int64) (User, error)
}

type Service struct{ store UserStore }

// package postgres trả về *postgres.Repo cụ thể; nó tự thỏa UserStore
```
- **Embedding không phải kế thừa:** nó là composition kèm method promotion. Không có đa hình qua kiểu được nhúng, và kiểu ngoài **không phải** kiểu con của nó.
- **Single responsibility:** tránh package `utils`, `common`; đặt tên package theo thứ nó cung cấp (`payment`, `invoice`).
- **Open/closed:** thêm phương thức thanh toán mới bằng cách viết một kiểu mới thỏa interface `PaymentMethod`, không phải sửa một câu `switch` lớn.
- **Liskov:** mọi kiểu thỏa interface phải giữ đúng hợp đồng (ví dụ cùng quy ước lỗi `ErrNotFound`), không chỉ đúng chữ ký hàm.

**Ghép nối:** làm tường minh trong `main` (tạo repo, truyền vào service, truyền vào handler). Đa số team Go tránh framework DI; nếu cần thì dùng công cụ sinh code lúc biên dịch như Wire.

**Ưu điểm:** interface nhỏ dễ thay và dễ giả lập khi test; phụ thuộc rõ ràng, không có phép màu.

**Nhược điểm:** `main` dài ra khi ứng dụng lớn; tạo interface quá sớm cho thứ chỉ có một cài đặt làm code rối.

**Câu nói ngắn:** "Trong Go, SOLID đến từ package nhỏ và interface ngầm định: nhận interface, trả về struct, và bên dùng định nghĩa interface nhỏ mình cần, nên test truyền bản giả dễ dàng. Embedding là composition chứ không phải kế thừa. Thêm hành vi mới bằng kiểu mới thỏa interface thay vì sửa switch, và ghép nối tường minh trong main thay vì dùng framework DI."

### English

**What it is:** Go has no classes or inheritance, so SOLID shows up through **small packages** and **implicit interfaces** (any type with the right methods satisfies an interface automatically, no `implements`).

**Everyday example:** a power socket. Any device with the right plug fits, without registering with the socket maker. And the homeowner decides what socket they need, not the device maker.

**The principles, Go style:**
- **Accept interfaces, return structs:** the **consumer** defines the small interface it needs, next to where it is used; the producer returns a concrete type. Small interfaces are interface segregation; passing fakes in tests is dependency inversion.
```go
// in package service, the consumer
type UserStore interface {
    Get(ctx context.Context, id int64) (User, error)
}

type Service struct{ store UserStore }

// package postgres returns a concrete *postgres.Repo; it satisfies UserStore by itself
```
- **Embedding is not inheritance:** it is composition with method promotion. There is no polymorphism through the embedded type, and the outer type is **not** a subtype of it.
- **Single responsibility:** avoid `utils` and `common` packages; name packages for what they provide (`payment`, `invoice`).
- **Open/closed:** add a payment method by writing a new type satisfying a `PaymentMethod` interface, not by extending a big `switch`.
- **Liskov:** every type satisfying an interface must honour its contract (for example the same `ErrNotFound` convention), not just its signatures.

**Wiring:** done explicitly in `main` (create the repo, pass it to the service, pass that to the handler). Most Go teams avoid DI frameworks; if needed, compile-time code generation such as Wire.

**Pros:** small interfaces are easy to swap and to fake in tests; dependencies are explicit, no magic.

**Cons:** `main` grows as the app grows; interfaces created too early for something with one implementation add noise.

**One-line summary:** "In Go, SOLID comes from small packages and implicit interfaces: accept interfaces, return structs, with the consumer defining the small interface it needs, so tests can pass fakes easily. Embedding is composition, not inheritance. New behaviour comes from a new type satisfying an interface instead of a bigger switch, and wiring is explicit in main rather than a DI framework."

Tham khảo thêm / Further reading: [Golang - SOLID Design Principles](https://minhnhat97kg.github.io/docsify/content/golang-solid-design-principles/vi.md)

@@@ docker-go | Build Docker image nhỏ và an toàn cho service Go thế nào? / How do you build a small, secure Docker image for a Go service? | devops | docker,go,devops | qa | Docker và Kubernetes
### Tiếng Việt

**Nó là gì?** **Multi-stage build**: biên dịch trong một image có đủ Go toolchain, rồi chỉ chép file binary sang một image chạy **tối giản**. Image cuối không có compiler, không có shell, không có mã nguồn.

**Ví dụ đời thường:** làm bánh trong bếp đầy đủ dụng cụ, nhưng chỉ mang chiếc bánh ra bàn tiệc, không mang cả cái bếp theo.

**Thành phần:**
```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download                  # layer phụ thuộc được cache
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /app /app
USER nonroot
ENTRYPOINT ["/app"]
```

**Nó chạy ra sao:**
- Chép `go.mod` và `go.sum` **trước** mã nguồn, nên khi chỉ sửa code thì không phải tải lại thư viện.
- `CGO_ENABLED=0` tạo **binary tĩnh**, chạy được không cần libc.
- `-trimpath` bỏ đường dẫn máy build khỏi binary; `-ldflags="-s -w"` bỏ bảng symbol và thông tin debug để binary nhỏ hơn.
- **Distroless** có sẵn chứng chỉ CA và dữ liệu múi giờ mà `scratch` không có, và chạy bằng user không phải root.

**Ưu điểm:** image thường chỉ 10 tới 20 MB, kéo về nhanh, gần như không có bề mặt tấn công (không shell, không trình quản lý gói).

**Nhược điểm:** không có shell để debug; dùng cgo thì phải đổi sang image có libc (`distroless/base`).

**Lỗi và cách xử lý thường gặp:**
- `exec format error`: binary được build cho hệ điều hành hoặc kiến trúc CPU khác (ví dụ build trên Mac ARM, chạy trên server amd64). Đặt `GOOS`/`GOARCH`, hoặc dùng `docker buildx` để build nhiều kiến trúc.
- Debug khi không có shell: `kubectl debug` với một ephemeral container.
- Gọi HTTPS báo lỗi chứng chỉ khi dùng `scratch`: thiếu CA, nên chuyển sang distroless.

**Câu nói ngắn:** "Multi-stage build: biên dịch trong image golang với CGO_ENABLED=0 để có binary tĩnh, chép go.mod trước để cache layer phụ thuộc, rồi chạy trên distroless nonroot. Image khoảng 10 tới 20 MB, không shell, không root. exec format error là sai GOOS hoặc GOARCH, và debug bằng kubectl debug."

### English

**What it is:** a **multi-stage build**: compile in an image with the full Go toolchain, then copy only the binary into a **minimal** runtime image. The final image has no compiler, no shell and no source code.

**Everyday example:** bake the cake in a fully equipped kitchen, but bring only the cake to the party, not the kitchen.

**Components:**
```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download                  # the dependency layer is cached
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /app /app
USER nonroot
ENTRYPOINT ["/app"]
```

**How it runs:**
- Copying `go.mod` and `go.sum` **before** the source means code-only changes don't re-download dependencies.
- `CGO_ENABLED=0` produces a **static binary** that runs without libc.
- `-trimpath` strips build-machine paths from the binary; `-ldflags="-s -w"` drops the symbol table and debug info to shrink it.
- **Distroless** includes CA certificates and timezone data that `scratch` lacks, and runs as a non-root user.

**Pros:** images are usually 10 to 20 MB, quick to pull, with almost no attack surface (no shell, no package manager).

**Cons:** no shell for debugging; with cgo you need an image with libc (`distroless/base`).

**Common errors and fixes:**
- `exec format error`: the binary was built for another OS or CPU architecture (for example built on an ARM Mac, run on an amd64 server). Set `GOOS`/`GOARCH`, or use `docker buildx` for multi-arch.
- Debugging without a shell: `kubectl debug` with an ephemeral container.
- HTTPS certificate errors with `scratch`: missing CAs, so switch to distroless.

**One-line summary:** "A multi-stage build: compile in the golang image with CGO_ENABLED=0 for a static binary, copy go.mod first to cache the dependency layer, then run on distroless nonroot. The image is about 10 to 20 MB, with no shell and no root. exec format error means the wrong GOOS or GOARCH, and I debug with kubectl debug."

Tham khảo thêm / Further reading: [Docker Multistage Builds (Golang)](https://minhnhat97kg.github.io/docsify/content/devops-docker-multistage-builds-golang-optimization/vi.md)
