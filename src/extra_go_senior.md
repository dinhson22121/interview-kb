@@@ co-go-senior-plan | Kế hoạch 2 ngày cho phỏng vấn Senior Go (Golang backend) | company | go,golang,senior,plan,concurrency,live-coding | guide
### Tiếng Việt

**Bối cảnh:** phỏng vấn Senior Go vào thứ Sáu. Còn tối thứ Tư và cả ngày thứ Năm. Trang này chia thời gian theo **khả năng bị hỏi** và **khoảng trống hiện có**. Chưa rõ công ty, nên kế hoạch nhắm vào những gì gần như vòng Senior Go nào cũng hỏi. Nếu biết công ty hoặc mô tả công việc, hãy dồn thêm thời gian cho phần họ nhấn mạnh.

**Vòng Senior Go thường kiểm tra 5 thứ:**
1. **Hiểu runtime:** goroutine chạy thế nào (GMP), channel, GC, escape analysis.
2. **Concurrency đúng:** không race, không leak goroutine, hủy được bằng context, giới hạn đồng thời.
3. **Viết code production:** xử lý lỗi, graceful shutdown, timeout, test, profiling.
4. **Live coding bằng Go:** thường là một cấu trúc dùng chung giữa nhiều goroutine (cache, rate limiter, worker pool, gọi song song).
5. **Kinh nghiệm thật:** vì sao chuyển Java sang Go, đo kết quả thế nào, thiết kế các service Go bạn từng làm.

### Tối thứ Tư (khoảng 2 giờ): nền tảng runtime và concurrency

Đọc, rồi **tự nói to câu trả lời bằng tiếng Anh** cho từng bài, mỗi bài 1–2 phút:
- [Scheduler GMP](#go-scheduler-gmp) (bài mới)
- [Buffered và unbuffered channel](#go-channels) · [Context](#go-context) · [Mutex, RWMutex, atomic](#go-sync)
- [Race condition và data race](#go-race) · [Goroutine leak](#go-goroutine-leak)
- [Stack, heap và escape analysis](#go-stack-heap) · [GC của Go so với JVM](#go-gc)
- [Slice](#go-slices) · [Map](#go-map) · [Interface nil](#go-interface-nil) · [defer, panic, recover](#go-defer)

### Thứ Năm, buổi sáng (khoảng 3 giờ): live coding

Với mỗi bài: **đọc đề, gấp bài lại, tự gõ trong 25 phút**, chạy `go test -race`, rồi mới so với lời giải.
1. [TTL cache an toàn khi nhiều goroutine, chống nạp trùng](#go-lc-ttl-cache)
2. [Rate limiter token bucket theo key](#go-lc-rate-limiter)
3. [Gọi song song có giới hạn, giữ thứ tự, hủy khi lỗi](#go-lc-fetch-all)
4. Nếu còn thời gian: [Worker pool dừng sạch khi hủy](#go-worker-pool)

Khi làm bài, **nói thành tiếng**: hỏi lại yêu cầu (TTL bao lâu, lỗi có cache không, giới hạn bao nhiêu), nêu cách làm, viết code, rồi tự nêu trường hợp biên và cách test.

### Thứ Năm, buổi chiều (khoảng 3 giờ): Go production

- [Mẫu concurrency: pipeline, fan-out/fan-in, giới hạn đồng thời, errgroup](#go-concurrency-patterns)
- [Xử lý lỗi: wrap, Is, As, Join](#go-errors)
- [Graceful shutdown và timeout cho HTTP server](#go-graceful-shutdown)
- [Profiling và testing: pprof, benchmark, race, fuzz](#go-profiling-testing)
- [Generics: khi nào nên dùng](#go-generics)
- [SOLID và interface kiểu Go](#go-design) · [Docker image nhỏ cho service Go](#docker-go)

### Thứ Năm, buổi tối (khoảng 2 giờ): kinh nghiệm, system design, mock

**Chuẩn bị 3 câu chuyện từ CV, mỗi câu 2 phút, theo khung bối cảnh, việc làm, kết quả:**
1. **Chuyển từ Java sang Go, giảm hơn 50% CPU và bộ nhớ.** Sẽ bị hỏi: vì sao chọn Go; chuyển dần thế nào; đo bằng gì. Trả lời phần đo: chạy hai phiên bản cùng môi trường với cùng tải, sau giai đoạn khởi động (để JIT của Java ổn định); so **RSS** của cả process chứ không so heap của Java; xem `docker stats` hoặc `pidstat`; kiểm tra thêm p95 latency để chắc không đổi tài nguyên lấy độ chậm; bên trong dùng JFR cho Java, pprof cho Go. **Chỉ kể những bước bạn thực sự đã làm.**
2. **Service Go nhận log từ RabbitMQ**, tách việc ghi log khỏi service Java chính. Sẽ bị hỏi: xử lý message lỗi, retry, ack, giới hạn đồng thời, shutdown khi đang xử lý dở.
3. **Bài toán cache cấu hình policy theo chuỗi fallback** (group, account, mặc định) với cache TTL đọc qua (read-through). Liên hệ trực tiếp với bài live coding TTL cache.

**System design:** luyện một bài 35 phút, ưu tiên [Notification](#sd-notification) hoặc [Job scheduler](#sd-job-scheduler), vì gần với kinh nghiệm của bạn. Danh sách đầy đủ ở [32 câu Big Tech](#co-bigtech-32).

**Mock 45 phút:** 5 phút giới thiệu, 25 phút một bài live coding chưa làm, 15 phút hỏi đáp nhanh từ các bài tối thứ Tư.

### Sáng thứ Sáu: chỉ ôn nhẹ

- Đọc lại **mục "Câu nói ngắn"** cuối mỗi bài mới, không học thêm gì.
- Chuẩn bị 2 câu hỏi ngược cho người phỏng vấn ([Câu hỏi nên hỏi](#cau-hoi-nen-hoi)).
- Kiểm tra máy, mạng, IDE, `go version`, và một thư mục trống có `go mod init` sẵn để gõ live coding.

### Các câu Senior Go hay gặp, kiểm tra nhanh trước khi vào phòng

| Câu hỏi | Ý chính |
|---|---|
| Goroutine khác thread thế nào? | Stack ban đầu khoảng 2 KB và tự lớn; runtime lập lịch M:N trên ít thread; tạo và chuyển đổi rẻ |
| Đọc từ channel đã đóng? Ghi vào channel đã đóng? | Đọc: nhận ngay giá trị zero, `ok = false`. Ghi: panic |
| Channel nil? | Đọc và ghi đều chặn mãi; hữu ích để tắt một nhánh `select` |
| Vì sao `err != nil` dù trả về con trỏ nil? | Interface chứa cặp (kiểu, giá trị); kiểu khác nil thì interface khác nil |
| Map có an toàn khi nhiều goroutine ghi không? | Không; runtime có thể dừng chương trình với "concurrent map writes". Dùng mutex hoặc `sync.Map` cho trường hợp hợp lý |
| `append` có làm đổi slice gốc không? | Có thể, nếu còn sức chứa thì dùng chung mảng nền |
| Khi nào dùng mutex thay vì channel? | Bảo vệ trạng thái dùng chung thì dùng mutex; chuyển quyền sở hữu dữ liệu hoặc phối hợp luồng công việc thì dùng channel |
| Làm sao tìm goroutine leak? | `runtime.NumGoroutine`, pprof goroutine profile, kiểm tra mọi goroutine có đường thoát qua `ctx.Done()` |
| `GOMAXPROCS` là gì? | Số P, tức số goroutine chạy code Go song song cùng lúc; mặc định bằng số CPU |

### English

**Context:** a Senior Go interview on Friday, with Wednesday evening and all of Thursday left. This page allocates time by **how likely a topic is to come up** and **where the gaps are**. The company is unknown, so the plan targets what almost every Senior Go loop asks. If you learn the company or job description, shift time to what they emphasise.

**A Senior Go loop usually checks five things:**
1. **Runtime understanding:** how goroutines run (GMP), channels, GC, escape analysis.
2. **Correct concurrency:** no races, no goroutine leaks, cancellation via context, bounded concurrency.
3. **Production code:** error handling, graceful shutdown, timeouts, tests, profiling.
4. **Live coding in Go:** usually a structure shared across goroutines (cache, rate limiter, worker pool, parallel calls).
5. **Real experience:** why Java to Go, how you measured the result, how you designed the Go services you built.

### Wednesday evening (about 2 hours): runtime and concurrency basics

Read, then **say each answer aloud in English**, 1–2 minutes per article:
- [GMP scheduler](#go-scheduler-gmp) (new)
- [Buffered vs unbuffered channels](#go-channels) · [Context](#go-context) · [Mutex, RWMutex, atomic](#go-sync)
- [Race condition vs data race](#go-race) · [Goroutine leaks](#go-goroutine-leak)
- [Stack, heap and escape analysis](#go-stack-heap) · [Go GC vs the JVM](#go-gc)
- [Slices](#go-slices) · [Maps](#go-map) · [Nil interfaces](#go-interface-nil) · [defer, panic, recover](#go-defer)

### Thursday morning (about 3 hours): live coding

For each: **read the problem, close the article, code it yourself in 25 minutes**, run `go test -race`, then compare with the solution.
1. [A goroutine-safe TTL cache with load deduplication](#go-lc-ttl-cache)
2. [A per-key token bucket rate limiter](#go-lc-rate-limiter)
3. [Bounded parallel calls, ordered results, cancel on error](#go-lc-fetch-all)
4. If time allows: [A worker pool that stops cleanly](#go-worker-pool)

While coding, **think aloud**: clarify requirements (TTL length, are errors cached, what limit), state the approach, write the code, then name edge cases and how you would test them.

### Thursday afternoon (about 3 hours): production Go

- [Concurrency patterns: pipeline, fan-out/fan-in, bounded concurrency, errgroup](#go-concurrency-patterns)
- [Error handling: wrap, Is, As, Join](#go-errors)
- [Graceful shutdown and HTTP server timeouts](#go-graceful-shutdown)
- [Profiling and testing: pprof, benchmarks, race, fuzz](#go-profiling-testing)
- [Generics: when to use them](#go-generics)
- [SOLID and Go-style interfaces](#go-design) · [A small Docker image for a Go service](#docker-go)

### Thursday evening (about 2 hours): experience, system design, mock

**Prepare 3 CV stories, 2 minutes each, as context, action, result:**
1. **Java to Go migration, over 50% less CPU and memory.** Expect: why Go; how you migrated incrementally; how you measured. On measuring: both versions in the same environment under the same load, after a warm-up so the JVM's JIT settles; compare process **RSS**, not Java heap; `docker stats` or `pidstat`; also check p95 latency so you did not trade resources for slowness; inside, JFR for Java and pprof for Go. **Only describe steps you actually took.**
2. **The Go service ingesting logs from RabbitMQ**, decoupling log writes from the main Java service. Expect: failed messages, retries, acks, concurrency limits, shutting down mid-processing.
3. **Caching policy configuration with a fallback chain** (group, account, default) behind a TTL read-through cache. It maps directly onto the TTL cache live-coding exercise.

**System design:** practise one 35-minute design, preferably [Notification](#sd-notification) or [Job scheduler](#sd-job-scheduler), since they match your experience. The full list is in [32 Big Tech questions](#co-bigtech-32).

**A 45-minute mock:** 5 minutes introduction, 25 minutes on a live-coding problem you have not done, 15 minutes of rapid questions from Wednesday's articles.

### Friday morning: light review only

- Reread the **"one-line summary"** at the end of each new article; learn nothing new.
- Prepare 2 questions for the interviewer ([Questions to ask](#cau-hoi-nen-hoi)).
- Check the laptop, network, IDE, `go version`, and an empty folder with `go mod init` ready for live coding.

### Common Senior Go questions, a final check before the interview

| Question | Key point |
|---|---|
| Goroutine vs thread? | Starts with about a 2 KB stack that grows; the runtime schedules M:N onto few threads; cheap to create and switch |
| Read from a closed channel? Write to one? | Read: zero value immediately, `ok = false`. Write: panic |
| A nil channel? | Reads and writes block forever; useful for disabling a `select` case |
| Why is `err != nil` when a nil pointer was returned? | An interface holds (type, value); a non-nil type makes the interface non-nil |
| Are maps safe for concurrent writes? | No; the runtime may abort with "concurrent map writes". Use a mutex, or `sync.Map` where it fits |
| Can `append` change the original slice? | Yes, if capacity remains it shares the backing array |
| Mutex or channel? | Mutex to guard shared state; channels to hand off ownership of data or coordinate work |
| How do you find a goroutine leak? | `runtime.NumGoroutine`, the pprof goroutine profile, and making sure every goroutine can exit via `ctx.Done()` |
| What is `GOMAXPROCS`? | The number of Ps, i.e. goroutines running Go code in parallel; defaults to the CPU count |

@@@ go-scheduler-gmp | Scheduler của Go hoạt động thế nào? Mô hình GMP, work stealing, preemption, GOMAXPROCS. / How does the Go scheduler work? The GMP model, work stealing, preemption, GOMAXPROCS. | go | go,runtime,scheduler,goroutine,senior | qa | Go runtime
### Tiếng Việt

**Nó là gì?** Runtime của Go tự lập lịch cho goroutine trên một số ít thread của hệ điều hành, theo mô hình **M:N**: rất nhiều goroutine chạy trên ít thread.

**Ví dụ đời thường:** một nhà hàng có vài bếp (P), mỗi bếp có một đầu bếp (M) và một hàng phiếu gọi món (goroutine). Bếp nào hết phiếu thì sang lấy bớt phiếu của bếp khác. Món nào phải chờ lò (I/O) thì để sang một bên, đầu bếp làm món khác.

**Thành phần (G, M, P):**
- **G (goroutine):** đơn vị công việc. Stack ban đầu khoảng **2 KB**, tự lớn bằng cách cấp phát stack mới lớn hơn và chép sang.
- **M (machine):** một thread của hệ điều hành, thực sự chạy code.
- **P (processor):** "giấy phép" để chạy code Go. Mỗi P có **hàng đợi cục bộ** các G sẵn sàng. Số P bằng `GOMAXPROCS`, mặc định là số CPU.
- **Hàng đợi toàn cục** và **netpoller** (theo dõi socket qua epoll trên Linux, kqueue trên macOS).

**Nó chạy ra sao:**
1. `go f()` tạo một G và đặt vào hàng đợi cục bộ của P hiện tại.
2. Mỗi M phải giữ một P mới được chạy code Go; nó lấy G từ hàng đợi của P đó.
3. **Work stealing:** P hết việc thì lấy bớt một nửa G từ P khác, hoặc lấy từ hàng đợi toàn cục.
4. **I/O mạng:** G chờ socket không giữ thread. Nó được đưa sang netpoller, M chạy G khác, và khi có dữ liệu thì G được đưa trở lại hàng đợi. Vì vậy code Go viết kiểu chặn (blocking) mà vẫn chịu được hàng chục nghìn kết nối.
5. **System call chặn** (đọc file, cgo): M bị chặn cùng G, nên runtime **tách P** khỏi M đó và giao cho một M khác, để các G còn lại vẫn chạy.
6. **Preemption:** từ Go 1.14, runtime có thể **ngắt bất đồng bộ** một G chạy quá lâu (khoảng 10 ms) bằng tín hiệu. Trước đó, một vòng lặp chặt không gọi hàm có thể chiếm P mãi.

**GOMAXPROCS trong container:** trước Go 1.25, runtime lấy số CPU **của máy**, không theo giới hạn CPU của container, nên một pod giới hạn 2 CPU trên máy 64 core sẽ có 64 P, gây tranh chấp và throttling. Cách sửa cũ là thư viện `uber-go/automaxprocs`. Từ Go 1.25, runtime tự đọc giới hạn CPU của cgroup.

**Ưu điểm:** goroutine rẻ (có thể có hàng trăm nghìn); code đồng bộ dễ đọc mà vẫn hiệu quả với I/O; tận dụng đủ CPU nhờ work stealing.

**Nhược điểm và bẫy:**
- `GOMAXPROCS` không giới hạn số thread: thread bị chặn trong system call không tính vào P, nên số thread có thể nhiều hơn số P.
- Goroutine rẻ nhưng không miễn phí: tạo không giới hạn (mỗi request một goroutine gọi ra ngoài mà không giới hạn) vẫn làm cạn bộ nhớ hoặc làm quá tải hệ thống phía sau.
- Công việc nặng CPU nhiều hơn số P thì chỉ chạy luân phiên, không nhanh hơn.

**Câu nói ngắn:** "Go dùng mô hình GMP: G là goroutine, M là thread của hệ điều hành, P là bộ xử lý logic có hàng đợi cục bộ, số P bằng GOMAXPROCS. P hết việc thì lấy việc từ P khác. I/O mạng đi qua netpoller nên không giữ thread; system call chặn thì P được chuyển sang M khác. Từ Go 1.14 có preemption bất đồng bộ, và từ Go 1.25 GOMAXPROCS tôn trọng giới hạn CPU của container."

### English

**What it is:** the Go runtime schedules goroutines onto a small number of OS threads itself, in an **M:N** model: many goroutines run on few threads.

**Everyday example:** a restaurant with a few kitchens (P), each with a cook (M) and a queue of order tickets (goroutines). A kitchen that runs out of tickets takes some from another kitchen. A dish waiting for the oven (I/O) is set aside while the cook works on another.

**Components (G, M, P):**
- **G (goroutine):** the unit of work. It starts with about a **2 KB** stack, which grows by allocating a larger stack and copying.
- **M (machine):** an OS thread that actually runs code.
- **P (processor):** a "licence" to run Go code. Each P has a **local run queue** of ready Gs. The number of Ps equals `GOMAXPROCS`, by default the CPU count.
- A **global run queue** and the **netpoller** (watching sockets via epoll on Linux, kqueue on macOS).

**How it runs:**
1. `go f()` creates a G and puts it on the current P's local queue.
2. An M must hold a P to run Go code; it takes Gs from that P's queue.
3. **Work stealing:** an idle P steals half the Gs from another P, or takes from the global queue.
4. **Network I/O:** a G waiting on a socket does not hold a thread. It is parked in the netpoller, the M runs another G, and when data arrives the G is queued again. That is why blocking-style Go code still handles tens of thousands of connections.
5. **Blocking system calls** (file reads, cgo): the M blocks with the G, so the runtime **hands the P off** to another M so the remaining Gs keep running.
6. **Preemption:** since Go 1.14 the runtime can **asynchronously preempt** a G running too long (about 10 ms) using a signal. Before that, a tight loop without function calls could hold a P forever.

**GOMAXPROCS in containers:** before Go 1.25 the runtime used the **machine's** CPU count, not the container's CPU limit, so a pod limited to 2 CPUs on a 64-core host got 64 Ps, causing contention and throttling. The old fix was `uber-go/automaxprocs`. Since Go 1.25 the runtime reads the cgroup CPU limit itself.

**Pros:** goroutines are cheap (hundreds of thousands are fine); synchronous code stays readable and efficient for I/O; work stealing keeps all CPUs busy.

**Cons and traps:**
- `GOMAXPROCS` does not cap threads: threads blocked in system calls do not count against Ps, so there can be more threads than Ps.
- Cheap is not free: unbounded goroutines (one per request calling out, with no limit) still exhaust memory or overwhelm downstream systems.
- CPU-bound work beyond the number of Ps just time-slices; it does not get faster.

**One-line summary:** "Go uses the GMP model: G is a goroutine, M an OS thread, P a logical processor with a local run queue, and the number of Ps is GOMAXPROCS. Idle Ps steal work from others. Network I/O goes through the netpoller so it holds no thread, and a blocking syscall hands its P to another M. Since Go 1.14 there is asynchronous preemption, and since Go 1.25 GOMAXPROCS respects container CPU limits."

@@@ go-errors | Xử lý lỗi trong Go: wrap bằng %w, errors.Is, errors.As, errors.Join, sentinel và kiểu lỗi riêng. / Error handling in Go: wrapping with %w, errors.Is, errors.As, errors.Join, sentinel and typed errors. | go | go,errors,senior | qa | Go language
### Tiếng Việt

**Nó là gì?** Trong Go, lỗi là **giá trị** được trả về, không phải exception. Từ Go 1.13, lỗi có thể **bọc** lỗi khác để thêm ngữ cảnh mà vẫn giữ được lỗi gốc để kiểm tra.

**Ví dụ đời thường:** một bức thư được gửi qua nhiều bưu cục. Mỗi bưu cục bỏ thư vào một phong bì mới và ghi thêm một dòng ("qua kho A", "qua kho B"). Người nhận vẫn mở được tới bức thư gốc bên trong.

**Thành phần:**
- **Sentinel error:** biến lỗi cố định để so sánh, ví dụ `var ErrNotFound = errors.New("not found")`, hay `io.EOF`, `sql.ErrNoRows`.
- **Kiểu lỗi riêng:** struct có method `Error()`, mang thêm dữ liệu (tên trường, mã lỗi).
- **Bọc lỗi:** `fmt.Errorf("find user %d: %w", id, err)`.
- **Kiểm tra:** `errors.Is(err, ErrNotFound)` đi dọc chuỗi lỗi để so với một giá trị; `errors.As(err, &target)` đi dọc chuỗi để lấy ra một kiểu cụ thể.
- **Gộp nhiều lỗi (Go 1.20):** `errors.Join(e1, e2)`; `Is` và `As` tìm trong mọi nhánh.

**Nó chạy ra sao:**
```go
var ErrNotFound = errors.New("not found")

type ValidationError struct{ Field string }

func (e *ValidationError) Error() string { return "invalid " + e.Field }

func FindUser(id int) error {
	if id <= 0 {
		return fmt.Errorf("find user %d: %w", id, &ValidationError{Field: "id"})
	}
	return fmt.Errorf("find user %d: %w", id, ErrNotFound)
}

err := FindUser(7)
errors.Is(err, ErrNotFound)   // true, dù đã bị bọc
err.Error()                   // "find user 7: not found"

var ve *ValidationError
if errors.As(FindUser(-1), &ve) {
	fmt.Println(ve.Field)     // "id"
}
```
Đã chạy với Go 1.24: `Is` và `As` tìm đúng lỗi gốc qua lớp bọc, kể cả bên trong `errors.Join`.

**Quy tắc thực tế:**
- **Thêm ngữ cảnh khi trả lỗi lên trên** (đang làm gì, với id nào), nhưng **không ghi log ở mọi tầng**. Ghi log **một lần** ở biên (handler HTTP, consumer), nếu không mỗi lỗi xuất hiện năm lần trong log.
- So sánh bằng `errors.Is`, **không** bằng `==` (vì `==` hỏng khi lỗi đã bị bọc) và **không** so chuỗi `err.Error()`.
- `%w` làm lỗi gốc thành một phần **API công khai** của hàm: người gọi có thể phụ thuộc vào nó. Dùng `%v` khi muốn che chi tiết bên trong, ví dụ không để lộ lỗi của driver database ra ngoài tầng repository.
- Ánh xạ lỗi sang mã HTTP ở một chỗ: `ErrNotFound` thành 404, `*ValidationError` thành 400, còn lại 500.
- `panic` chỉ dành cho lỗi lập trình không thể phục hồi, không dùng cho luồng nghiệp vụ ([defer, panic, recover](#go-defer)).

**Ưu điểm:** luồng lỗi hiện rõ trong code; không có exception ẩn; ngữ cảnh rõ ràng.

**Nhược điểm:** code dài vì `if err != nil`; dễ bọc lỗi mà không thêm thông tin có ích; dễ ghi log trùng.

**Bẫy:** trả về con trỏ lỗi kiểu riêng bằng `nil` qua kiểu interface `error` làm `err != nil` ([Interface nil](#go-interface-nil)).

**Câu nói ngắn:** "Lỗi là giá trị. Tôi bọc lỗi bằng `%w` để thêm ngữ cảnh, kiểm tra bằng `errors.Is` cho sentinel và `errors.As` cho kiểu lỗi có dữ liệu, gộp bằng `errors.Join`. Ghi log một lần ở biên, ánh xạ lỗi sang mã HTTP ở một chỗ, và dùng `%v` khi không muốn lộ lỗi bên trong ra API."

### English

**What it is:** in Go, errors are **values** that are returned, not exceptions. Since Go 1.13 an error can **wrap** another to add context while keeping the original available for inspection.

**Everyday example:** a letter passes through several post offices. Each puts it in a new envelope and adds a line ("via depot A", "via depot B"). The recipient can still open it down to the original letter inside.

**Components:**
- **Sentinel errors:** fixed error variables to compare against, such as `var ErrNotFound = errors.New("not found")`, or `io.EOF`, `sql.ErrNoRows`.
- **Typed errors:** a struct with an `Error()` method carrying extra data (field name, code).
- **Wrapping:** `fmt.Errorf("find user %d: %w", id, err)`.
- **Inspection:** `errors.Is(err, ErrNotFound)` walks the chain comparing to a value; `errors.As(err, &target)` walks it to extract a specific type.
- **Joining several errors (Go 1.20):** `errors.Join(e1, e2)`; `Is` and `As` search every branch.

**How it runs:**
```go
var ErrNotFound = errors.New("not found")

type ValidationError struct{ Field string }

func (e *ValidationError) Error() string { return "invalid " + e.Field }

func FindUser(id int) error {
	if id <= 0 {
		return fmt.Errorf("find user %d: %w", id, &ValidationError{Field: "id"})
	}
	return fmt.Errorf("find user %d: %w", id, ErrNotFound)
}

err := FindUser(7)
errors.Is(err, ErrNotFound)   // true, even though wrapped
err.Error()                   // "find user 7: not found"

var ve *ValidationError
if errors.As(FindUser(-1), &ve) {
	fmt.Println(ve.Field)     // "id"
}
```
Run with Go 1.24: `Is` and `As` found the original error through the wrapping, including inside `errors.Join`.

**Practical rules:**
- **Add context when returning upwards** (what you were doing, which id), but **do not log at every layer**. Log **once** at the boundary (HTTP handler, consumer), otherwise each error appears five times.
- Compare with `errors.Is`, **not** `==` (which breaks once the error is wrapped) and **never** by comparing `err.Error()` strings.
- `%w` makes the wrapped error part of the function's **public API**: callers may depend on it. Use `%v` to hide internals, for example to keep database driver errors from leaking out of the repository layer.
- Map errors to HTTP status codes in one place: `ErrNotFound` to 404, `*ValidationError` to 400, everything else 500.
- `panic` is for unrecoverable programming errors, not business flow ([defer, panic, recover](#go-defer)).

**Pros:** the error path is visible in the code; no hidden exceptions; clear context.

**Cons:** verbose `if err != nil`; easy to wrap without adding useful information; easy to log the same error twice.

**Trap:** returning a nil pointer of a custom error type through the `error` interface makes `err != nil` ([Nil interfaces](#go-interface-nil)).

**One-line summary:** "Errors are values. I wrap with `%w` to add context, check sentinels with `errors.Is` and typed errors with `errors.As`, and combine with `errors.Join`. I log once at the boundary, map errors to HTTP codes in one place, and use `%v` when internals should not leak into the API."

@@@ go-concurrency-patterns | Các mẫu concurrency trong Go: pipeline, fan-out/fan-in, giới hạn đồng thời, errgroup. / Go concurrency patterns: pipelines, fan-out/fan-in, bounded concurrency, errgroup. | go | go,concurrency,channels,pipeline,errgroup,senior | qa | Go concurrency
### Tiếng Việt

**Nó là gì?** Một bộ khuôn mẫu chuẩn để ghép goroutine và channel thành luồng xử lý đúng: không race, không leak, và hủy được.

**Ví dụ đời thường:** dây chuyền nhà máy. Một người đưa nguyên liệu vào (generate), nhiều người cùng gia công (fan-out), một người gom thành phẩm (fan-in). Khi quản đốc bấm dừng (cancel), mọi người dừng ngay, không ai đứng chờ mãi.

**Thành phần:**
1. **Pipeline:** mỗi tầng là một goroutine nhận từ một channel vào và gửi ra một channel ra. **Tầng nào tạo channel ra thì tầng đó đóng nó.**
2. **Fan-out:** nhiều worker cùng đọc một channel đầu vào.
3. **Fan-in:** gộp nhiều nguồn vào một channel; dùng `sync.WaitGroup` để biết khi nào mọi worker xong rồi mới `close`.
4. **Hủy:** mọi lệnh gửi đều nằm trong `select` có nhánh `<-ctx.Done()`, để goroutine không bị kẹt khi phía nhận đã bỏ đi.
5. **Giới hạn đồng thời:** semaphore bằng buffered channel, hoặc `errgroup.SetLimit`.

**Nó chạy ra sao:**
```go
func Generate(ctx context.Context, nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)                 // tầng tạo channel thì đóng channel
		for _, n := range nums {
			select {
			case out <- n:
			case <-ctx.Done():
				return                   // phía nhận đã bỏ đi: thoát, không leak
			}
		}
	}()
	return out
}

func Square(ctx context.Context, in <-chan int, workers int) <-chan int {
	out := make(chan int)
	var wg sync.WaitGroup
	wg.Add(workers)
	for w := 0; w < workers; w++ {          // fan-out
		go func() {
			defer wg.Done()
			for n := range in {
				select {
				case out <- n * n:
				case <-ctx.Done():
					return
				}
			}
		}()
	}
	go func() { wg.Wait(); close(out) }()   // fan-in: đóng khi mọi worker xong
	return out
}
```
Đã chạy với `go test -race`: kết quả đủ `[1 4 9 16 25]` (thứ tự có thể khác vì nhiều worker); khi hủy giữa chừng một pipeline 10.000 phần tử, channel ra được đóng trong vòng 1 giây, không goroutine nào bị kẹt.

**Giới hạn đồng thời bằng semaphore:**
```go
sem := make(chan struct{}, 10)        // tối đa 10 việc cùng lúc
for _, job := range jobs {
	sem <- struct{}{}
	go func(j Job) {
		defer func() { <-sem }()
		process(j)
	}(job)
}
```
Ví dụ đầy đủ có thu kết quả và hủy khi lỗi: [Gọi song song có giới hạn](#go-lc-fetch-all).

**errgroup (`golang.org/x/sync/errgroup`):** gom nhiều goroutine, trả về lỗi đầu tiên, tự hủy context chung khi có lỗi, và `SetLimit(n)` để giới hạn đồng thời.
```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(8)
for _, u := range urls {
	g.Go(func() error { return fetch(ctx, u) })   // Go 1.22+: biến vòng lặp mới cho mỗi lần lặp
}
if err := g.Wait(); err != nil { ... }
```
Đoạn errgroup này chưa được chạy ở đây vì môi trường không tải được module `x/sync`; phần tương đương bằng thư viện chuẩn đã được test.

**Ưu điểm:** tách bạch từng bước; dễ thêm worker; có backpressure tự nhiên (channel không buffer làm phía gửi chờ phía nhận).

**Nhược điểm và bẫy:**
- **Quên đóng channel** thì `for range` ở phía nhận chờ mãi.
- **Đóng channel ở phía nhận**, hoặc đóng hai lần, gây panic.
- **Gửi mà không có nhánh `ctx.Done()`** thì goroutine leak khi phía nhận dừng sớm ([Goroutine leak](#go-goroutine-leak)).
- Không phải mọi thứ đều cần channel: bảo vệ một map dùng chung thì mutex đơn giản hơn.

**Câu nói ngắn:** "Pipeline gồm các tầng nối bằng channel; tầng nào tạo channel thì đóng nó; mọi lệnh gửi nằm trong select có `ctx.Done()` để không leak. Fan-out bằng nhiều worker đọc cùng một channel, fan-in bằng WaitGroup rồi close. Giới hạn đồng thời bằng semaphore hoặc `errgroup.SetLimit`, và errgroup cho tôi lỗi đầu tiên kèm hủy context."

### English

**What it is:** a standard set of patterns for combining goroutines and channels into correct processing flows: no races, no leaks, and cancellable.

**Everyday example:** a factory line. One person feeds raw material (generate), several work on it in parallel (fan-out), one collects the finished goods (fan-in). When the foreman hits stop (cancel), everyone stops at once; nobody waits forever.

**Components:**
1. **Pipeline:** each stage is a goroutine reading from an input channel and sending to an output channel. **The stage that creates the output channel closes it.**
2. **Fan-out:** several workers read the same input channel.
3. **Fan-in:** merge several sources into one channel; use `sync.WaitGroup` to know when every worker is done before `close`.
4. **Cancellation:** every send sits in a `select` with a `<-ctx.Done()` case, so goroutines never get stuck when the receiver has gone.
5. **Bounded concurrency:** a buffered-channel semaphore, or `errgroup.SetLimit`.

**How it runs:**
```go
func Generate(ctx context.Context, nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)                 // the stage that creates the channel closes it
		for _, n := range nums {
			select {
			case out <- n:
			case <-ctx.Done():
				return                   // receiver gone: exit, no leak
			}
		}
	}()
	return out
}

func Square(ctx context.Context, in <-chan int, workers int) <-chan int {
	out := make(chan int)
	var wg sync.WaitGroup
	wg.Add(workers)
	for w := 0; w < workers; w++ {          // fan-out
		go func() {
			defer wg.Done()
			for n := range in {
				select {
				case out <- n * n:
				case <-ctx.Done():
					return
				}
			}
		}()
	}
	go func() { wg.Wait(); close(out) }()   // fan-in: close once every worker is done
	return out
}
```
Run with `go test -race`: the result contained all of `[1 4 9 16 25]` (order may vary with several workers); cancelling a 10,000-element pipeline midway closed the output channel within 1 second with no goroutine stuck.

**Bounded concurrency with a semaphore:**
```go
sem := make(chan struct{}, 10)        // at most 10 at once
for _, job := range jobs {
	sem <- struct{}{}
	go func(j Job) {
		defer func() { <-sem }()
		process(j)
	}(job)
}
```
A full example with result collection and cancel-on-error: [Bounded parallel calls](#go-lc-fetch-all).

**errgroup (`golang.org/x/sync/errgroup`):** groups goroutines, returns the first error, cancels a shared context on error, and `SetLimit(n)` bounds concurrency.
```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(8)
for _, u := range urls {
	g.Go(func() error { return fetch(ctx, u) })   // Go 1.22+: a fresh loop variable per iteration
}
if err := g.Wait(); err != nil { ... }
```
This errgroup snippet was not run here because the environment could not download the `x/sync` module; the standard-library equivalent was tested.

**Pros:** clear separation of steps; easy to add workers; natural backpressure (an unbuffered channel makes the sender wait for the receiver).

**Cons and traps:**
- **Forgetting to close a channel** makes the receiver's `for range` wait forever.
- **Closing from the receiver side**, or closing twice, panics.
- **Sending without a `ctx.Done()` case** leaks goroutines when the receiver stops early ([Goroutine leaks](#go-goroutine-leak)).
- Not everything needs a channel: guarding a shared map is simpler with a mutex.

**One-line summary:** "A pipeline is stages joined by channels; whoever creates a channel closes it; every send sits in a select with `ctx.Done()` so nothing leaks. Fan out with several workers reading one channel, fan in with a WaitGroup then close. Bound concurrency with a semaphore or `errgroup.SetLimit`, and errgroup gives me the first error plus context cancellation."

@@@ go-graceful-shutdown | Graceful shutdown cho service Go và các timeout bắt buộc của http.Server. / Graceful shutdown for a Go service, and the http.Server timeouts you must set. | go | go,http,shutdown,kubernetes,production,senior | qa | Go production
### Tiếng Việt

**Nó là gì?** Khi service nhận tín hiệu dừng (Kubernetes gửi `SIGTERM` khi deploy hoặc scale), nó phải: **ngừng nhận request mới**, **làm xong các request đang xử lý**, đóng tài nguyên (database, consumer), rồi mới thoát. Nếu thoát ngay, người dùng nhận lỗi giữa chừng và dữ liệu có thể dở dang.

**Ví dụ đời thường:** quán ăn sắp đóng cửa. Treo biển "không nhận khách", phục vụ nốt những bàn đang ăn, dọn dẹp, rồi khóa cửa. Không đuổi khách đang ăn dở ra ngoài.

**Thành phần:**
- `signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)` (Go 1.16): một context bị hủy khi có tín hiệu.
- `srv.Shutdown(ctx)`: đóng listener, chờ các request đang chạy xong, có thời hạn.
- **Các timeout của `http.Server`:** mặc định là **0, nghĩa là không có giới hạn**. Phải tự đặt.
- Thứ tự đóng: HTTP server trước, rồi worker và consumer, cuối cùng là database.

**Nó chạy ra sao:**
```go
func Serve(ctx context.Context, srv *http.Server, ln net.Listener, grace time.Duration) error {
	errCh := make(chan error, 1)
	go func() { errCh <- srv.Serve(ln) }()
	select {
	case err := <-errCh:
		return err                              // server lỗi khi khởi động
	case <-ctx.Done():                          // nhận SIGTERM
	}
	shCtx, cancel := context.WithTimeout(context.Background(), grace)
	defer cancel()
	if err := srv.Shutdown(shCtx); err != nil { // chờ request đang chạy, tối đa grace
		return err
	}
	if err := <-errCh; !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	return nil
}

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	srv := &http.Server{
		Handler:           router,
		ReadHeaderTimeout: 5 * time.Second,     // chống Slowloris
		ReadTimeout:       15 * time.Second,
		WriteTimeout:      30 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
	ln, _ := net.Listen("tcp", ":8080")
	if err := Serve(ctx, srv, ln, 20*time.Second); err != nil { log.Fatal(err) }
	// sau đó: dừng consumer, chờ worker, đóng DB
}
```
Đã chạy với `go test -race`: một request đang xử lý (200 ms) khi có tín hiệu dừng vẫn hoàn tất và trả về `"done"`; sau đó server không nhận kết nối mới.

**Các timeout cần biết:**

| Timeout | Giới hạn gì | Không đặt thì sao |
|---|---|---|
| `ReadHeaderTimeout` | Thời gian đọc header | Client cố tình gửi chậm giữ kết nối mãi (Slowloris) |
| `ReadTimeout` | Đọc cả request | Body tải lên chậm giữ goroutine mãi |
| `WriteTimeout` | Từ lúc đọc xong header tới lúc ghi xong response | Response treo mãi; nhưng phải lớn hơn thời gian xử lý dài nhất |
| `IdleTimeout` | Kết nối keep-alive rảnh | Kết nối rảnh tích tụ |

Phía client cũng vậy: `http.Client` mặc định **không có timeout**. Luôn đặt `Timeout`, hoặc dùng context có deadline cho từng request.

**Với Kubernetes:**
- `terminationGracePeriodSeconds` (mặc định 30 giây) phải lớn hơn thời gian `grace` của bạn.
- Có độ trễ giữa lúc pod nhận SIGTERM và lúc nó bị gỡ khỏi Service endpoint, nên một số request vẫn tới sau SIGTERM. Cách hay dùng: cho readiness probe báo "không sẵn sàng" ngay, ngủ vài giây, rồi mới gọi `Shutdown`; hoặc dùng `preStop` hook.
- Với consumer (Kafka, RabbitMQ): ngừng lấy message mới, xử lý xong message đang cầm, commit offset hoặc ack, rồi mới thoát.

**Câu nói ngắn:** "Tôi dùng `signal.NotifyContext` để bắt SIGTERM, gọi `srv.Shutdown` với thời hạn để ngừng nhận request mới và chờ request đang chạy, rồi dừng consumer và đóng database theo thứ tự. http.Server mặc định không có timeout, nên tôi luôn đặt ReadHeaderTimeout, ReadTimeout, WriteTimeout và IdleTimeout, và đặt timeout cho http.Client. Với Kubernetes, grace period phải dài hơn thời gian shutdown, và có thêm vài giây chờ endpoint được gỡ."

### English

**What it is:** when a service receives a stop signal (Kubernetes sends `SIGTERM` on deploys and scale-downs), it must **stop accepting new requests**, **finish in-flight requests**, close resources (database, consumers), and only then exit. Exiting immediately gives users errors mid-request and can leave data half-written.

**Everyday example:** a restaurant about to close. Hang the "closed" sign, serve the tables already eating, clean up, then lock the door. Never throw out diners mid-meal.

**Components:**
- `signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)` (Go 1.16): a context cancelled on the signal.
- `srv.Shutdown(ctx)`: closes listeners and waits for in-flight requests, with a deadline.
- **`http.Server` timeouts:** they default to **0, meaning no limit**. You must set them.
- Close order: HTTP server first, then workers and consumers, finally the database.

**How it runs:**
```go
func Serve(ctx context.Context, srv *http.Server, ln net.Listener, grace time.Duration) error {
	errCh := make(chan error, 1)
	go func() { errCh <- srv.Serve(ln) }()
	select {
	case err := <-errCh:
		return err                              // the server failed to start
	case <-ctx.Done():                          // SIGTERM received
	}
	shCtx, cancel := context.WithTimeout(context.Background(), grace)
	defer cancel()
	if err := srv.Shutdown(shCtx); err != nil { // wait for in-flight requests, up to grace
		return err
	}
	if err := <-errCh; !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	return nil
}

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	srv := &http.Server{
		Handler:           router,
		ReadHeaderTimeout: 5 * time.Second,     // defends against Slowloris
		ReadTimeout:       15 * time.Second,
		WriteTimeout:      30 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
	ln, _ := net.Listen("tcp", ":8080")
	if err := Serve(ctx, srv, ln, 20*time.Second); err != nil { log.Fatal(err) }
	// then: stop consumers, wait for workers, close the DB
}
```
Run with `go test -race`: a request in flight (200 ms) when the stop signal arrived still completed and returned `"done"`; afterwards the server accepted no new connections.

**Timeouts to know:**

| Timeout | Limits | Without it |
|---|---|---|
| `ReadHeaderTimeout` | Reading headers | A client sending slowly holds the connection forever (Slowloris) |
| `ReadTimeout` | Reading the whole request | A slow upload holds a goroutine forever |
| `WriteTimeout` | From end of headers to end of response | Responses can hang forever; it must exceed your longest handler |
| `IdleTimeout` | Idle keep-alive connections | Idle connections pile up |

The client side too: `http.Client` has **no timeout** by default. Always set `Timeout`, or use a context with a deadline per request.

**With Kubernetes:**
- `terminationGracePeriodSeconds` (30 seconds by default) must exceed your `grace`.
- There is a delay between the pod receiving SIGTERM and its removal from Service endpoints, so some requests still arrive after SIGTERM. A common fix: make the readiness probe fail immediately, sleep a few seconds, then call `Shutdown`; or use a `preStop` hook.
- For consumers (Kafka, RabbitMQ): stop fetching, finish the message in hand, commit the offset or ack, then exit.

**One-line summary:** "I catch SIGTERM with `signal.NotifyContext`, call `srv.Shutdown` with a deadline to stop accepting and wait for in-flight requests, then stop consumers and close the database in order. http.Server has no timeouts by default, so I always set ReadHeaderTimeout, ReadTimeout, WriteTimeout and IdleTimeout, plus a timeout on http.Client. With Kubernetes the grace period must exceed the shutdown time, plus a few seconds for endpoint removal."

@@@ go-profiling-testing | Profiling và testing trong Go: pprof, benchmark, escape analysis, race detector, table test, fuzz. / Profiling and testing in Go: pprof, benchmarks, escape analysis, the race detector, table tests, fuzzing. | go | go,pprof,testing,benchmark,performance,senior | qa | Go production
### Tiếng Việt

**Nó là gì?** Hai bộ công cụ có sẵn trong Go: **profiling** để biết chương trình tốn CPU, bộ nhớ, thời gian chờ ở đâu; **testing** để chứng minh code đúng, kể cả khi chạy đồng thời. Câu hỏi Senior hay gặp: "service Go chậm hoặc tốn bộ nhớ, bạn điều tra thế nào?"

**Ví dụ đời thường:** bác sĩ không đoán bệnh qua cảm giác mà cho đi chụp chiếu. pprof là máy chụp của chương trình Go.

**Phần 1: profiling**

Thêm endpoint pprof (chỉ mở ở cổng nội bộ, không công khai):
```go
import _ "net/http/pprof"
go http.ListenAndServe("localhost:6060", nil)
```
```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30   # CPU
go tool pprof http://localhost:6060/debug/pprof/heap                  # bộ nhớ đang dùng
go tool pprof http://localhost:6060/debug/pprof/allocs                # tổng lượng cấp phát
curl http://localhost:6060/debug/pprof/goroutine?debug=2              # stack mọi goroutine: tìm leak
go tool pprof -http=:8081 cpu.pprof                                   # flame graph trên trình duyệt
```
Các profile khác: `block` (chờ trên channel, mutex), `mutex` (tranh chấp khóa), và `runtime/trace` để xem lập lịch, GC theo thời gian.

**Quy trình điều tra:**
1. Xác định triệu chứng bằng metric (CPU cao, RSS tăng dần, p99 cao).
2. Lấy profile **lúc đang có vấn đề**.
3. Xem `top` và flame graph tìm hàm tốn nhiều nhất.
4. Bộ nhớ tăng dần mà heap ổn định thì nghi goroutine leak: xem goroutine profile.
5. Sửa, viết benchmark, so trước và sau.

**Escape analysis:** `go build -gcflags=-m ./...` cho biết biến nào "escapes to heap". Giảm cấp phát lên heap là cách giảm tải cho GC ([Stack, heap](#go-stack-heap)). Các nút chỉnh GC: `GOGC` (mặc định 100) và `GOMEMLIMIT` (Go 1.19) để đặt giới hạn bộ nhớ mềm, hữu ích trong container.

**Phần 2: testing**

```go
func TestSum(t *testing.T) {
	tests := []struct {
		name string
		in   []int
		want int
	}{
		{"empty", nil, 0},
		{"one", []int{5}, 5},
		{"many", []int{1, 2, 3}, 6},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {   // table-driven + subtest
			t.Parallel()
			if got := Sum(tc.in); got != tc.want {
				t.Errorf("Sum(%v) = %d, want %d", tc.in, got, tc.want)
			}
		})
	}
}

func BenchmarkSum(b *testing.B) {
	xs := make([]int, 1000)
	b.ReportAllocs()
	for i := 0; i < b.N; i++ {               // Go 1.24 có thêm b.Loop()
		_ = Sum(xs)
	}
}

func FuzzParse(f *testing.F) {              // Go 1.18: fuzzing có sẵn
	f.Add("2026-12-25")
	f.Fuzz(func(t *testing.T, s string) {
		_, _ = Parse(s)                       // không được panic với mọi chuỗi
	})
}
```
```bash
go test -race ./...                 # luôn bật race detector cho code concurrency (trong CI)
go test -bench . -benchmem          # ns/op, B/op, allocs/op
go test -fuzz FuzzParse -fuzztime 30s
go test -cover ./...
```
Đã chạy: benchmark `Sum` generic trên 1.000 số nguyên cho 0 lần cấp phát mỗi lần gọi; race detector bắt được một data race thật trong một test (đọc biến đếm bằng phép đọc thường trong khi handler tăng nó bằng `atomic`), rồi pass sau khi sửa thành `atomic.LoadInt64`.

**Test cho HTTP và phụ thuộc:** `httptest.NewServer` hoặc `httptest.NewRecorder` cho handler và client; định nghĩa interface nhỏ ở phía dùng để thay bằng bản giả khi test; testcontainers-go cho database thật.

**Bẫy:**
- Race detector chỉ bắt race **thực sự xảy ra** trong lần chạy đó, không chứng minh code không có race.
- Benchmark mà kết quả không được dùng có thể bị compiler tối ưu mất; gán vào biến toàn cục hoặc dùng `b.Loop()`.
- `t.Parallel()` với biến vòng lặp: trước Go 1.22 phải copy `tc := tc`.

**Câu nói ngắn:** "Tôi không đoán: lấy profile pprof lúc đang có vấn đề, xem flame graph CPU, heap và allocs, goroutine profile để tìm leak, `-gcflags=-m` để xem escape. Sửa xong thì chứng minh bằng benchmark với `-benchmem`. Test viết dạng table-driven với subtest, luôn chạy `-race` trong CI, dùng httptest cho HTTP và fuzz cho phần parse đầu vào."

### English

**What it is:** two built-in toolsets: **profiling** to find where a program spends CPU, memory and waiting time; **testing** to prove code correct, including under concurrency. A common senior question: "a Go service is slow or uses too much memory; how do you investigate?"

**Everyday example:** a doctor does not diagnose by feel but orders a scan. pprof is the scanner for a Go program.

**Part 1: profiling**

Expose pprof (on an internal port only, never public):
```go
import _ "net/http/pprof"
go http.ListenAndServe("localhost:6060", nil)
```
```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30   # CPU
go tool pprof http://localhost:6060/debug/pprof/heap                  # live memory
go tool pprof http://localhost:6060/debug/pprof/allocs                # total allocations
curl http://localhost:6060/debug/pprof/goroutine?debug=2              # every goroutine's stack: find leaks
go tool pprof -http=:8081 cpu.pprof                                   # flame graph in the browser
```
Other profiles: `block` (waiting on channels, mutexes), `mutex` (lock contention), and `runtime/trace` to see scheduling and GC over time.

**Investigation process:**
1. Identify the symptom from metrics (high CPU, RSS growing, high p99).
2. Take a profile **while the problem is happening**.
3. Read `top` and the flame graph to find the most expensive functions.
4. Memory growing while the heap is stable suggests a goroutine leak: check the goroutine profile.
5. Fix it, write a benchmark, compare before and after.

**Escape analysis:** `go build -gcflags=-m ./...` shows which variables "escape to heap". Fewer heap allocations means less GC work ([Stack, heap](#go-stack-heap)). GC knobs: `GOGC` (default 100) and `GOMEMLIMIT` (Go 1.19) for a soft memory limit, useful in containers.

**Part 2: testing**

```go
func TestSum(t *testing.T) {
	tests := []struct {
		name string
		in   []int
		want int
	}{
		{"empty", nil, 0},
		{"one", []int{5}, 5},
		{"many", []int{1, 2, 3}, 6},
	}
	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {   // table-driven + subtests
			t.Parallel()
			if got := Sum(tc.in); got != tc.want {
				t.Errorf("Sum(%v) = %d, want %d", tc.in, got, tc.want)
			}
		})
	}
}

func BenchmarkSum(b *testing.B) {
	xs := make([]int, 1000)
	b.ReportAllocs()
	for i := 0; i < b.N; i++ {               // Go 1.24 also adds b.Loop()
		_ = Sum(xs)
	}
}

func FuzzParse(f *testing.F) {              // Go 1.18: built-in fuzzing
	f.Add("2026-12-25")
	f.Fuzz(func(t *testing.T, s string) {
		_, _ = Parse(s)                       // must not panic on any input
	})
}
```
```bash
go test -race ./...                 # always run the race detector for concurrent code (in CI)
go test -bench . -benchmem          # ns/op, B/op, allocs/op
go test -fuzz FuzzParse -fuzztime 30s
go test -cover ./...
```
Run here: the generic `Sum` benchmark over 1,000 ints showed 0 allocations per call; the race detector caught a real data race in a test (a counter read with a plain load while the handler incremented it atomically), which passed once fixed with `atomic.LoadInt64`.

**Testing HTTP and dependencies:** `httptest.NewServer` or `httptest.NewRecorder` for handlers and clients; define small interfaces on the consumer side so tests can substitute fakes; testcontainers-go for a real database.

**Traps:**
- The race detector only catches races that **actually happen** in that run; it does not prove the absence of races.
- A benchmark whose result is unused may be optimised away; assign it to a package-level variable or use `b.Loop()`.
- `t.Parallel()` with loop variables: before Go 1.22 you had to copy `tc := tc`.

**One-line summary:** "I don't guess: I take pprof profiles while the problem is happening, read CPU, heap and allocs flame graphs, use the goroutine profile for leaks and `-gcflags=-m` for escapes. After a fix I prove it with a `-benchmem` benchmark. Tests are table-driven with subtests, always run with `-race` in CI, with httptest for HTTP and fuzzing for input parsing."

@@@ go-generics | Generics trong Go: type parameter, constraint, và khi nào nên hoặc không nên dùng. / Generics in Go: type parameters, constraints, and when to use them or not. | go | go,generics,senior | qa | Go language
### Tiếng Việt

**Nó là gì?** Từ Go 1.18, hàm và kiểu có thể nhận **tham số kiểu** (type parameter), để viết một lần cho nhiều kiểu mà vẫn được kiểm tra lúc biên dịch.

**Ví dụ đời thường:** một khuôn làm bánh dùng được cho nhiều loại bột. Trước đây phải làm mỗi loại bột một khuôn riêng, hoặc dùng một khuôn "chung chung" (`interface{}`) rồi mở ra kiểm tra từng chiếc.

**Thành phần:**
- **Type parameter:** `func Map[T, U any](in []T, f func(T) U) []U`.
- **Constraint:** interface mô tả kiểu được phép. `any`, `comparable` (dùng được `==`, làm key của map), hoặc tự định nghĩa.
- **`~` (tilde):** chấp nhận cả các kiểu có **kiểu nền** đó, ví dụ `type Cents int64` thỏa `~int64`.
- Package `cmp`, `slices`, `maps` trong thư viện chuẩn (Go 1.21) đã có sẵn nhiều hàm generic.

**Nó chạy ra sao:**
```go
func Map[T, U any](in []T, f func(T) U) []U {
	out := make([]U, 0, len(in))
	for _, v := range in {
		out = append(out, f(v))
	}
	return out
}

type Number interface{ ~int | ~int64 | ~float64 }

func Sum[T Number](xs []T) T {
	var s T
	for _, x := range xs {
		s += x
	}
	return s
}

type Cents int64
Sum([]Cents{100, 250})   // 350: Cents được chấp nhận nhờ ~int64
```
Đã chạy với Go 1.24: `Map` và `Sum` cho đúng kết quả với `int`, `float64` và kiểu riêng `Cents`. Cache trong bài [TTL cache](#go-lc-ttl-cache) cũng là một kiểu generic `TTLCache[K comparable, V any]`.

**Nên dùng khi:**
- Cấu trúc dữ liệu dùng lại cho nhiều kiểu: cache, tập hợp, hàng đợi ưu tiên, pool.
- Hàm thao tác trên collection: map, filter, gom nhóm, tìm min/max.
- Thay cho `interface{}` kèm ép kiểu lúc chạy, vì generics bắt lỗi lúc biên dịch.

**Không nên dùng khi:**
- Một **interface có method** đã đủ diễn đạt hành vi. Nếu hàm chỉ gọi `r.Read(...)` thì nhận `io.Reader`, không cần `[T io.Reader]`.
- Chỉ có một kiểu cụ thể dùng tới. Generic hóa sớm làm code khó đọc.
- Cần method có tham số kiểu riêng: Go **không cho phép** method có type parameter riêng, chỉ kiểu mới có.

**Hiệu năng:** Go triển khai generics bằng cách kết hợp sinh code theo "hình dạng" kiểu (GC shape) với một bảng thông tin kiểu (dictionary). Thường đủ nhanh, nhưng với kiểu con trỏ hoặc interface có thể chậm hơn code viết riêng. Phần quan trọng về hiệu năng thì đo bằng benchmark.

**Câu nói ngắn:** "Tôi dùng generics cho cấu trúc dữ liệu và hàm thao tác collection dùng lại cho nhiều kiểu, như cache `TTLCache[K comparable, V any]`, thay cho `interface{}` để có kiểm tra kiểu lúc biên dịch. Khi chỉ cần hành vi thì tôi dùng interface có method. Constraint `~int64` cho phép cả kiểu riêng như `Cents`. Go không có method với type parameter riêng."

### English

**What it is:** since Go 1.18, functions and types can take **type parameters**, so code is written once for many types while still being checked at compile time.

**Everyday example:** a baking mould that works with many kinds of dough. Before, you needed one mould per dough, or a "generic" mould (`interface{}`) and then had to inspect each piece.

**Components:**
- **Type parameters:** `func Map[T, U any](in []T, f func(T) U) []U`.
- **Constraints:** interfaces describing allowed types. `any`, `comparable` (supports `==`, usable as map keys), or your own.
- **`~` (tilde):** accepts types whose **underlying type** matches, for example `type Cents int64` satisfies `~int64`.
- The standard `cmp`, `slices` and `maps` packages (Go 1.21) already provide many generic functions.

**How it runs:**
```go
func Map[T, U any](in []T, f func(T) U) []U {
	out := make([]U, 0, len(in))
	for _, v := range in {
		out = append(out, f(v))
	}
	return out
}

type Number interface{ ~int | ~int64 | ~float64 }

func Sum[T Number](xs []T) T {
	var s T
	for _, x := range xs {
		s += x
	}
	return s
}

type Cents int64
Sum([]Cents{100, 250})   // 350: Cents is accepted thanks to ~int64
```
Run with Go 1.24: `Map` and `Sum` gave the right results with `int`, `float64` and the custom `Cents` type. The cache in [TTL cache](#go-lc-ttl-cache) is also a generic type, `TTLCache[K comparable, V any]`.

**Use them for:**
- Data structures reused across types: caches, sets, priority queues, pools.
- Functions over collections: map, filter, group, min/max.
- Replacing `interface{}` plus runtime type assertions, since generics catch errors at compile time.

**Avoid them when:**
- An **interface with methods** already expresses the behaviour. If a function only calls `r.Read(...)`, take an `io.Reader`, not `[T io.Reader]`.
- Only one concrete type is ever used. Premature generalisation hurts readability.
- You need a method with its own type parameter: Go **does not allow** methods with their own type parameters, only types have them.

**Performance:** Go implements generics by combining code generation per type "shape" (GC shape) with a dictionary of type information. Usually fast enough, but with pointer or interface types it can be slower than hand-specialised code. Measure performance-critical paths with benchmarks.

**One-line summary:** "I use generics for data structures and collection functions reused across types, like a `TTLCache[K comparable, V any]`, instead of `interface{}`, to get compile-time type checks. When I only need behaviour, I use an interface with methods. A `~int64` constraint also accepts custom types like `Cents`. Go has no methods with their own type parameters."

@@@ go-lc-ttl-cache | Live coding Go: cache có TTL, an toàn khi nhiều goroutine, chỉ nạp một lần cho mỗi key (chống stampede). / Go live coding: a goroutine-safe TTL cache that loads each key only once (stampede protection). | go | go,live-coding,cache,concurrency,generics,senior | qa | Go live coding
### Tiếng Việt

**Đề:** viết một cache key-value: mỗi entry hết hạn sau TTL; khi không có trong cache thì gọi hàm `load` (ví dụ đọc database); an toàn khi nhiều goroutine dùng; **nếu 100 goroutine cùng hỏi một key chưa có, chỉ gọi `load` một lần**; lỗi thì không cache.

**Câu hỏi nên hỏi lại trước khi code:** TTL cố định hay theo từng key? Lỗi có cache không (thường là không)? Có giới hạn kích thước không (nếu có thì cần LRU)? Có cần xóa chủ động không?

**Ý tưởng:**
- `map` cộng `sync.Mutex` để lưu entry kèm thời điểm hết hạn.
- Một map thứ hai `inflight` cho các key **đang được nạp**. Goroutine đến sau không gọi `load` mà **chờ trên channel `done`** của lần nạp đang chạy. Đây chính là ý tưởng của `singleflight`.
- **Gọi `load` bên ngoài khóa**, vì load chậm (gọi database), giữ khóa sẽ chặn mọi key khác.

```go
type TTLCache[K comparable, V any] struct {
	mu       sync.Mutex
	items    map[K]entry[V]
	inflight map[K]*call[V]
	ttl      time.Duration
	now      func() time.Time            // thay được trong test
}

type entry[V any] struct {
	val       V
	expiresAt time.Time
}

type call[V any] struct {
	done chan struct{}
	val  V
	err  error
}

func NewTTLCache[K comparable, V any](ttl time.Duration) *TTLCache[K, V] {
	return &TTLCache[K, V]{items: map[K]entry[V]{}, inflight: map[K]*call[V]{}, ttl: ttl, now: time.Now}
}

func (c *TTLCache[K, V]) Get(ctx context.Context, key K, load func(context.Context, K) (V, error)) (V, error) {
	c.mu.Lock()
	if e, ok := c.items[key]; ok && c.now().Before(e.expiresAt) {
		c.mu.Unlock()
		return e.val, nil                    // hit
	}
	if cl, ok := c.inflight[key]; ok {       // đã có goroutine đang nạp key này
		c.mu.Unlock()
		select {
		case <-cl.done:
			return cl.val, cl.err
		case <-ctx.Done():                   // người chờ có thể bỏ cuộc
			var zero V
			return zero, ctx.Err()
		}
	}
	cl := &call[V]{done: make(chan struct{})}
	c.inflight[key] = cl
	c.mu.Unlock()

	cl.val, cl.err = load(ctx, key)          // nạp bên ngoài khóa

	c.mu.Lock()
	delete(c.inflight, key)
	if cl.err == nil {                       // không cache lỗi
		c.items[key] = entry[V]{val: cl.val, expiresAt: c.now().Add(c.ttl)}
	}
	c.mu.Unlock()
	close(cl.done)                           // đánh thức mọi người đang chờ
	return cl.val, cl.err
}
```

**Đã kiểm chứng với `go test -race`:**
- 100 goroutine cùng gọi `Get` cho một key chưa có: `load` chỉ được gọi **đúng 1 lần**, cả 100 nhận đúng giá trị.
- Lần gọi tiếp theo trong TTL: không nạp lại. Sau khi đồng hồ giả qua TTL: nạp lại.
- `load` trả lỗi: lần gọi sau nạp lại, tức lỗi không bị cache.

**Câu hỏi nối tiếp và cách trả lời:**
- *Entry hết hạn nhưng không ai hỏi lại thì sao?* Map vẫn giữ nó, nên bộ nhớ tăng. Thêm một goroutine dọn định kỳ (có `Stop` để không leak), hoặc giới hạn kích thước với LRU ([LRU](#dsa-lru)).
- *Nhiều key hot cùng tranh một mutex?* Chia cache thành N shard theo hash của key, mỗi shard một mutex.
- *Goroutine nạp dùng `ctx` của người gọi đầu tiên; người đó hủy thì sao?* Mọi người chờ nhận lỗi hủy. Có thể nạp bằng một context tách riêng có timeout, giống cách `singleflight` hay được bọc.
- *Vì sao không dùng `sync.Map`?* `sync.Map` hợp với key ghi một lần đọc nhiều; ở đây cần thao tác nhiều bước (kiểm tra hạn, inflight) trong một vùng khóa.
- *Có thư viện không?* `golang.org/x/sync/singleflight` cho phần chống nạp trùng; production thì có thể dùng thư viện cache như ristretto.

**Câu nói ngắn:** "Mutex bảo vệ map entry có thời điểm hết hạn, và một map inflight cho các key đang nạp. Ai đến sau thì chờ trên channel done thay vì gọi load lần nữa, giống singleflight. Load chạy ngoài khóa, lỗi không được cache, người chờ có thể bỏ cuộc qua ctx. Mở rộng bằng dọn định kỳ, shard theo key, và LRU nếu cần giới hạn kích thước."

### English

**Problem:** write a key-value cache: each entry expires after a TTL; on a miss, call `load` (for example a database read); safe for concurrent goroutines; **if 100 goroutines ask for the same missing key, call `load` only once**; errors are not cached.

**Questions to ask before coding:** fixed TTL or per key? Are errors cached (usually not)? Is there a size limit (then you need LRU)? Is explicit deletion needed?

**Idea:**
- A `map` plus a `sync.Mutex` storing entries with their expiry time.
- A second map, `inflight`, for keys **currently being loaded**. Late arrivals do not call `load`; they **wait on the `done` channel** of the load in progress. That is the idea behind `singleflight`.
- **Call `load` outside the lock**, because loading is slow (a database call) and holding the lock would block every other key.

```go
type TTLCache[K comparable, V any] struct {
	mu       sync.Mutex
	items    map[K]entry[V]
	inflight map[K]*call[V]
	ttl      time.Duration
	now      func() time.Time            // replaceable in tests
}

type entry[V any] struct {
	val       V
	expiresAt time.Time
}

type call[V any] struct {
	done chan struct{}
	val  V
	err  error
}

func NewTTLCache[K comparable, V any](ttl time.Duration) *TTLCache[K, V] {
	return &TTLCache[K, V]{items: map[K]entry[V]{}, inflight: map[K]*call[V]{}, ttl: ttl, now: time.Now}
}

func (c *TTLCache[K, V]) Get(ctx context.Context, key K, load func(context.Context, K) (V, error)) (V, error) {
	c.mu.Lock()
	if e, ok := c.items[key]; ok && c.now().Before(e.expiresAt) {
		c.mu.Unlock()
		return e.val, nil                    // hit
	}
	if cl, ok := c.inflight[key]; ok {       // another goroutine is loading this key
		c.mu.Unlock()
		select {
		case <-cl.done:
			return cl.val, cl.err
		case <-ctx.Done():                   // waiters can give up
			var zero V
			return zero, ctx.Err()
		}
	}
	cl := &call[V]{done: make(chan struct{})}
	c.inflight[key] = cl
	c.mu.Unlock()

	cl.val, cl.err = load(ctx, key)          // load outside the lock

	c.mu.Lock()
	delete(c.inflight, key)
	if cl.err == nil {                       // errors are not cached
		c.items[key] = entry[V]{val: cl.val, expiresAt: c.now().Add(c.ttl)}
	}
	c.mu.Unlock()
	close(cl.done)                           // wake every waiter
	return cl.val, cl.err
}
```

**Verified with `go test -race`:**
- 100 goroutines calling `Get` on one missing key: `load` was called **exactly once**, and all 100 got the right value.
- A later call within the TTL did not reload. After a fake clock passed the TTL, it reloaded.
- When `load` returned an error, the next call loaded again, so errors were not cached.

**Follow-ups and answers:**
- *An entry expires and nobody asks again?* The map keeps it, so memory grows. Add a periodic cleanup goroutine (with a `Stop` so it doesn't leak), or bound the size with LRU ([LRU](#dsa-lru)).
- *Many hot keys contending on one mutex?* Split the cache into N shards by key hash, one mutex per shard.
- *The loader uses the first caller's `ctx`; what if that caller cancels?* Every waiter gets the cancellation error. You can load with a detached context with its own timeout, as `singleflight` is often wrapped.
- *Why not `sync.Map`?* `sync.Map` suits write-once, read-many keys; here several steps (expiry check, inflight) must happen under one lock.
- *Is there a library?* `golang.org/x/sync/singleflight` for deduplication; in production, a cache library such as ristretto.

**One-line summary:** "A mutex guards a map of entries with expiry times, plus an inflight map for keys being loaded. Late arrivals wait on a done channel instead of calling load again, like singleflight. Load runs outside the lock, errors are not cached, and waiters can give up via ctx. Extend with periodic cleanup, sharding by key, and LRU if size must be bounded."

@@@ go-lc-rate-limiter | Live coding Go: rate limiter token bucket theo từng key, an toàn khi nhiều goroutine. / Go live coding: a per-key token bucket rate limiter, safe for concurrent goroutines. | go | go,live-coding,rate-limiter,concurrency,senior | qa | Go live coding
### Tiếng Việt

**Đề:** viết `Allow(key string) bool`: mỗi key (user, API key, IP) được phép tối đa `capacity` request liền một lúc, và được nạp lại `rate` request mỗi giây. An toàn khi nhiều goroutine gọi cùng lúc.

**Câu hỏi nên hỏi lại:** chỉ một instance hay nhiều instance (nhiều instance thì cần Redis)? Bị chặn thì trả ngay `false` hay chờ? Có cần dọn các key không còn dùng không?

**Ý tưởng: token bucket nạp lười (lazy refill).** Không cần goroutine nạp token theo nhịp. Mỗi lần gọi, tính số token được cộng thêm dựa trên **thời gian đã trôi qua kể từ lần trước**, giới hạn ở `capacity`, rồi trừ 1 nếu còn. Mọi thao tác là O(1).

**Ví dụ đời thường:** một cái xô chứa tối đa 3 vé, cứ mỗi giây rơi thêm 1 vé. Mỗi request lấy 1 vé; hết vé thì bị từ chối.

```go
type Limiter struct {
	mu       sync.Mutex
	buckets  map[string]*bucket
	capacity float64
	rate     float64                 // token mỗi giây
	now      func() time.Time        // thay được trong test
}

type bucket struct {
	tokens float64
	last   time.Time
}

func NewLimiter(capacity int, ratePerSec float64) *Limiter {
	return &Limiter{buckets: map[string]*bucket{}, capacity: float64(capacity), rate: ratePerSec, now: time.Now}
}

func (l *Limiter) Allow(key string) bool {
	l.mu.Lock()
	defer l.mu.Unlock()
	now := l.now()
	b, ok := l.buckets[key]
	if !ok {
		b = &bucket{tokens: l.capacity, last: now}   // key mới: xô đầy
		l.buckets[key] = b
	}
	b.tokens += now.Sub(b.last).Seconds() * l.rate   // nạp lười theo thời gian đã trôi
	if b.tokens > l.capacity {
		b.tokens = l.capacity
	}
	b.last = now
	if b.tokens >= 1 {
		b.tokens--
		return true
	}
	return false
}
```

**Đã kiểm chứng với `go test -race`:**
- capacity 3, rate 1/giây: 5 lần gọi liền ra `true, true, true, false, false`; key khác độc lập.
- Sau 1,5 giây (đồng hồ giả): được đúng 1 request; sau 1 giờ: chỉ được đúng 3, không vượt capacity.
- 200 goroutine cùng gọi một key với capacity 50 và không nạp: đúng **50** lần được phép.

**Câu hỏi nối tiếp:**
- *Vì sao dùng đồng hồ tiêm vào (`now`)?* Để test xác định, không phải `time.Sleep`.
- *Một mutex cho mọi key có thành nút cổ chai không?* Có thể. Chia shard theo hash của key, hoặc mỗi bucket có mutex riêng.
- *Map tăng mãi theo số key?* Dọn các bucket đã đầy và lâu không dùng (đầy nghĩa là trạng thái giống hệt key mới, xóa không đổi hành vi).
- *Nhiều instance?* Lưu trạng thái trong Redis và cập nhật nguyên tử bằng script Lua ([Rate limiter (system design)](#system-design-18)).
- *Thư viện chuẩn?* `golang.org/x/time/rate` (token bucket, có `Allow`, `Wait`, `Reserve`). Phỏng vấn thường muốn bạn tự viết, nhưng nên nhắc tới.
- *Thuật toán khác?* Fixed window (đơn giản nhưng có thể cho gấp đôi ở ranh giới cửa sổ), sliding window log, sliding window counter ([Rate limiter Java tối ưu](#lld-rate-limiter-optimize)).

**Câu nói ngắn:** "Token bucket theo key, nạp lười: mỗi lần gọi cộng token theo thời gian đã trôi, giới hạn ở capacity, còn token thì trừ một và cho qua. O(1), không cần goroutine nạp. Mutex bảo vệ map, đồng hồ tiêm vào để test xác định. Mở rộng: shard để giảm tranh chấp, dọn bucket không dùng, Redis cộng Lua khi có nhiều instance, hoặc dùng x/time/rate."

### English

**Problem:** write `Allow(key string) bool`: each key (user, API key, IP) may make up to `capacity` requests in a burst and is refilled at `rate` requests per second. Safe for concurrent callers.

**Questions to ask:** one instance or many (many means Redis)? On rejection, return `false` at once or wait? Should unused keys be cleaned up?

**Idea: a token bucket with lazy refill.** No goroutine ticking tokens in. On each call, add tokens based on **the time elapsed since the last call**, cap at `capacity`, then take 1 if available. Every operation is O(1).

**Everyday example:** a bucket holding at most 3 tickets, with one more ticket dropping in each second. Each request takes a ticket; with none left, it is rejected.

```go
type Limiter struct {
	mu       sync.Mutex
	buckets  map[string]*bucket
	capacity float64
	rate     float64                 // tokens per second
	now      func() time.Time        // replaceable in tests
}

type bucket struct {
	tokens float64
	last   time.Time
}

func NewLimiter(capacity int, ratePerSec float64) *Limiter {
	return &Limiter{buckets: map[string]*bucket{}, capacity: float64(capacity), rate: ratePerSec, now: time.Now}
}

func (l *Limiter) Allow(key string) bool {
	l.mu.Lock()
	defer l.mu.Unlock()
	now := l.now()
	b, ok := l.buckets[key]
	if !ok {
		b = &bucket{tokens: l.capacity, last: now}   // new key: a full bucket
		l.buckets[key] = b
	}
	b.tokens += now.Sub(b.last).Seconds() * l.rate   // lazy refill by elapsed time
	if b.tokens > l.capacity {
		b.tokens = l.capacity
	}
	b.last = now
	if b.tokens >= 1 {
		b.tokens--
		return true
	}
	return false
}
```

**Verified with `go test -race`:**
- Capacity 3, rate 1/second: 5 calls in a row gave `true, true, true, false, false`; another key was independent.
- After 1.5 seconds (fake clock): exactly 1 request allowed; after 1 hour: exactly 3, never above capacity.
- 200 goroutines hitting one key with capacity 50 and no refill: exactly **50** allowed.

**Follow-ups:**
- *Why an injected clock (`now`)?* So tests are deterministic, without `time.Sleep`.
- *Is one mutex for all keys a bottleneck?* It can be. Shard by key hash, or give each bucket its own mutex.
- *The map grows with every key?* Remove buckets that are full and idle (a full bucket behaves exactly like a new key, so deleting it changes nothing).
- *Several instances?* Keep state in Redis and update it atomically with a Lua script ([Rate limiter (system design)](#system-design-18)).
- *A library?* `golang.org/x/time/rate` (token bucket with `Allow`, `Wait`, `Reserve`). Interviews usually want your own, but mention it.
- *Other algorithms?* Fixed window (simple, but can allow double at the window boundary), sliding window log, sliding window counter ([Optimised Java rate limiter](#lld-rate-limiter-optimize)).

**One-line summary:** "A per-key token bucket with lazy refill: each call adds tokens for the elapsed time, capped at capacity, and takes one if available. O(1), no refill goroutine. A mutex guards the map, and an injected clock makes tests deterministic. Extend with sharding to cut contention, cleanup of idle buckets, Redis plus Lua for several instances, or x/time/rate."

@@@ go-lc-fetch-all | Live coding Go: gọi nhiều URL song song có giới hạn, giữ thứ tự kết quả, hủy phần còn lại khi có lỗi. / Go live coding: fetch many URLs in parallel with a limit, keep result order, cancel the rest on error. | go | go,live-coding,concurrency,context,http,senior | qa | Go live coding
### Tiếng Việt

**Đề:** cho danh sách URL, gọi tất cả song song nhưng **tối đa `limit` request cùng lúc**; trả về kết quả **theo đúng thứ tự đầu vào**; nếu một request lỗi thì **hủy các request còn lại** và trả về lỗi đầu tiên; tôn trọng `ctx` của người gọi (timeout).

**Câu hỏi nên hỏi lại:** lỗi ở một URL có làm hỏng cả lô không, hay trả về kết quả từng phần? Có retry không? Mã 4xx có tính là lỗi không?

**Ý tưởng:**
- **Semaphore** bằng buffered channel kích thước `limit`.
- **Kết quả theo chỉ số:** cấp sẵn slice `results` có độ dài bằng số URL; goroutine thứ `i` chỉ ghi vào `results[i]`, nên **không cần khóa** và tự giữ thứ tự.
- **Hủy khi lỗi:** context con có `cancel`; lỗi đầu tiên được ghi lại bằng `sync.Once`, rồi gọi `cancel()`. Mọi request dùng `http.NewRequestWithContext`, nên bị hủy thật.

```go
func FetchAll(ctx context.Context, client *http.Client, urls []string, limit int) ([]Result, error) {
	ctx, cancel := context.WithCancel(ctx)
	defer cancel()

	results := make([]Result, len(urls))   // mỗi goroutine ghi vào ô của mình: không cần khóa
	sem := make(chan struct{}, limit)
	var wg sync.WaitGroup
	var once sync.Once
	var firstErr error

	for i, u := range urls {
		select {
		case sem <- struct{}{}:                // chờ có chỗ trống
		case <-ctx.Done():
		}
		if ctx.Err() != nil {
			break                              // đã có lỗi hoặc người gọi hủy: không khởi động thêm
		}
		wg.Add(1)
		go func(i int, u string) {
			defer wg.Done()
			defer func() { <-sem }()
			r, err := fetchOne(ctx, client, u)
			if err != nil {
				once.Do(func() { firstErr = err; cancel() })
				return
			}
			results[i] = r
		}(i, u)
	}
	wg.Wait()                                  // chờ mọi goroutine thoát: không leak
	if firstErr != nil {
		return nil, firstErr
	}
	if err := ctx.Err(); err != nil {
		return nil, err
	}
	return results, nil
}

func fetchOne(ctx context.Context, client *http.Client, u string) (Result, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, u, nil)
	if err != nil {
		return Result{}, err
	}
	resp, err := client.Do(req)
	if err != nil {
		return Result{}, err
	}
	defer resp.Body.Close()                    // luôn đóng body
	n, err := io.Copy(io.Discard, resp.Body)
	if err != nil {
		return Result{}, err
	}
	if resp.StatusCode >= 500 {
		return Result{}, fmt.Errorf("fetch %s: status %d", u, resp.StatusCode)
	}
	return Result{URL: u, Status: resp.StatusCode, Bytes: int(n)}, nil
}
```

**Đã kiểm chứng với `go test -race` và `httptest`:**
- 20 URL, `limit = 4`: số request đồng thời đo được ở server tối đa đúng **4**, kết quả đúng thứ tự đầu vào.
- 51 URL, URL đầu tiên trả 500: hàm trả lỗi sau khoảng 2 ms, và chỉ **4 trên 51** request tới được server, tức phần còn lại không được khởi động.

**Câu hỏi nối tiếp:**
- *Viết bằng errgroup?* `g, ctx := errgroup.WithContext(ctx); g.SetLimit(limit)` rồi `g.Go(...)` cho từng URL, ghi vào `results[i]`, cuối cùng `g.Wait()`. Ngắn hơn, cùng hành vi ([Mẫu concurrency](#go-concurrency-patterns)).
- *Muốn kết quả từng phần thay vì dừng khi lỗi?* Bỏ `cancel` khi lỗi, lưu lỗi vào `results[i].Err`.
- *Retry?* Chỉ retry lỗi tạm thời (5xx, timeout) với backoff có jitter, và chỉ khi request là idempotent (GET).
- *Vì sao không dùng một goroutine cho mỗi URL rồi để semaphore bên trong goroutine?* Cách đó tạo ngay N goroutine dù chỉ chạy `limit` cái. Cách ở trên chỉ tạo goroutine khi có chỗ, và dừng tạo ngay khi bị hủy.
- *Quên `resp.Body.Close()`?* Kết nối không được trả về pool, gây rò rỉ file descriptor.

**Câu nói ngắn:** "Semaphore bằng buffered channel để giới hạn đồng thời, kết quả ghi theo chỉ số vào slice cấp sẵn nên giữ thứ tự mà không cần khóa. Context con bị hủy ở lỗi đầu tiên qua sync.Once, request dùng NewRequestWithContext nên bị hủy thật, vòng lặp ngừng khởi động việc mới, và WaitGroup bảo đảm không goroutine nào bị bỏ lại. Bản errgroup với SetLimit làm cùng việc này ngắn hơn."

### English

**Problem:** given a list of URLs, fetch them all in parallel but with **at most `limit` requests in flight**; return results **in input order**; if one request fails, **cancel the rest** and return the first error; respect the caller's `ctx` (timeouts).

**Questions to ask:** does one failure fail the whole batch, or return partial results? Retries? Does a 4xx count as an error?

**Idea:**
- A **semaphore** as a buffered channel of size `limit`.
- **Results by index:** preallocate `results` with one slot per URL; goroutine `i` writes only `results[i]`, so **no lock is needed** and order is preserved.
- **Cancel on error:** a child context with `cancel`; the first error is recorded with `sync.Once`, which then calls `cancel()`. Every request uses `http.NewRequestWithContext`, so it is really cancelled.

```go
func FetchAll(ctx context.Context, client *http.Client, urls []string, limit int) ([]Result, error) {
	ctx, cancel := context.WithCancel(ctx)
	defer cancel()

	results := make([]Result, len(urls))   // each goroutine writes its own slot: no lock
	sem := make(chan struct{}, limit)
	var wg sync.WaitGroup
	var once sync.Once
	var firstErr error

	for i, u := range urls {
		select {
		case sem <- struct{}{}:                // wait for a free slot
		case <-ctx.Done():
		}
		if ctx.Err() != nil {
			break                              // error or caller cancelled: start nothing more
		}
		wg.Add(1)
		go func(i int, u string) {
			defer wg.Done()
			defer func() { <-sem }()
			r, err := fetchOne(ctx, client, u)
			if err != nil {
				once.Do(func() { firstErr = err; cancel() })
				return
			}
			results[i] = r
		}(i, u)
	}
	wg.Wait()                                  // wait for every goroutine: no leaks
	if firstErr != nil {
		return nil, firstErr
	}
	if err := ctx.Err(); err != nil {
		return nil, err
	}
	return results, nil
}

func fetchOne(ctx context.Context, client *http.Client, u string) (Result, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, u, nil)
	if err != nil {
		return Result{}, err
	}
	resp, err := client.Do(req)
	if err != nil {
		return Result{}, err
	}
	defer resp.Body.Close()                    // always close the body
	n, err := io.Copy(io.Discard, resp.Body)
	if err != nil {
		return Result{}, err
	}
	if resp.StatusCode >= 500 {
		return Result{}, fmt.Errorf("fetch %s: status %d", u, resp.StatusCode)
	}
	return Result{URL: u, Status: resp.StatusCode, Bytes: int(n)}, nil
}
```

**Verified with `go test -race` and `httptest`:**
- 20 URLs, `limit = 4`: the server measured at most exactly **4** concurrent requests, and results came back in input order.
- 51 URLs with the first returning 500: the function returned the error after about 2 ms, and only **4 of 51** requests reached the server, so the rest were never started.

**Follow-ups:**
- *With errgroup?* `g, ctx := errgroup.WithContext(ctx); g.SetLimit(limit)`, then `g.Go(...)` per URL writing `results[i]`, and finally `g.Wait()`. Shorter, same behaviour ([Concurrency patterns](#go-concurrency-patterns)).
- *Partial results instead of stopping on error?* Drop the cancel-on-error and store errors in `results[i].Err`.
- *Retries?* Only for transient failures (5xx, timeouts), with backoff and jitter, and only for idempotent requests (GET).
- *Why not start a goroutine per URL and acquire the semaphore inside it?* That creates N goroutines up front even though only `limit` run. The version above creates goroutines only when a slot is free, and stops creating them as soon as it is cancelled.
- *Forgetting `resp.Body.Close()`?* The connection is not returned to the pool, leaking file descriptors.

**One-line summary:** "A buffered-channel semaphore bounds concurrency, and results are written by index into a preallocated slice, keeping order without a lock. A child context is cancelled on the first error via sync.Once, requests use NewRequestWithContext so they are really cancelled, the loop stops starting new work, and a WaitGroup ensures no goroutine is left behind. The errgroup version with SetLimit does the same in fewer lines."
