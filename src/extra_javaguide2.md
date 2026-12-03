@@@ sd-payment-system | Thiết kế hệ thống thanh toán (payment system): idempotency, trạng thái, đối soát. / Design a payment system: idempotency, state machine, reconciliation. | arch | system-design,payments,idempotency,reconciliation,java-guide | qa | System design
### Tiếng Việt

**Trả lời ngắn:** Hệ thống thanh toán phải đảm bảo **không mất tiền, không trừ hai lần, luôn truy vết được**. Ba trụ cột: (1) mọi yêu cầu có **idempotency key** để retry an toàn; (2) mỗi giao dịch là một **máy trạng thái** có chuyển trạng thái hợp lệ, lưu bền vững; (3) **sổ cái ghi kép (double-entry ledger)** và **đối soát (reconciliation)** định kỳ với đối tác (PSP/ngân hàng) vì mạng luôn có thể lỗi giữa chừng.

**1. Làm rõ yêu cầu (hỏi lại interviewer)**

Loại thanh toán (thẻ, ví, chuyển khoản)? Tự xử lý hay qua **PSP** (Stripe, Adyen, cổng ngân hàng)? Quy mô giao dịch/giây? Có hoàn tiền, giữ tiền rồi thu sau (authorize/capture)? Đa tiền tệ? Yêu cầu tuân thủ (PCI-DSS)? Độ trễ chấp nhận được?

**2. Thành phần chính**

```
Client -> API Gateway -> Payment Service -> (PSP / Ngân hàng)
                              |  \-> Ledger Service (sổ cái)
                              |  \-> Outbox -> Kafka -> Notification, Order, Fraud, Reporting
                          Payment DB     Webhook handler <- PSP
                          Reconciliation job (đối soát hằng ngày)
```

- **Payment Service:** nhận yêu cầu, tạo bản ghi `payment`, gọi PSP, cập nhật trạng thái.
- **Ledger:** ghi **bút toán kép** (mỗi giao dịch có cặp ghi nợ/ghi có, tổng bằng 0), chỉ **thêm, không sửa**. Xem [Ví và sổ cái](#sd-wallet).
- **Webhook handler:** PSP thông báo kết quả bất đồng bộ; **xác thực chữ ký** webhook và xử lý **idempotent** vì PSP có thể gửi lại.
- **Outbox + Kafka:** phát sự kiện `PaymentCaptured`... mà không mất (xem [Outbox](#microservices-4)).

**3. Idempotency key**

Client gửi header `Idempotency-Key: <uuid>` cho mỗi **ý định** thanh toán. Server lưu `(key, hash request, response)` với **unique constraint**; gặp lại key thì **trả lại kết quả cũ**, không xử lý lần hai. Cùng key mà nội dung khác thì trả lỗi 409/422. Khi gọi PSP, cũng **truyền idempotency key của PSP** để retry không trừ hai lần. Xem [Idempotent operation](#microservices-5).

**4. Máy trạng thái**

```
CREATED -> PENDING -> AUTHORIZED -> CAPTURED -> SETTLED
              \-> FAILED          \-> VOIDED     \-> REFUNDED / PARTIALLY_REFUNDED
```

- Chuyển trạng thái bằng **cập nhật có điều kiện** (`UPDATE ... WHERE id=? AND status='PENDING'`) hoặc optimistic lock, nên không thể nhảy sai.
- Mọi lần chuyển được ghi vào bảng **lịch sử/audit** (ai, khi nào, vì sao).

**5. Vấn đề khó nhất: trạng thái "không rõ" (unknown)**

Gọi PSP bị **timeout**: tiền có thể đã bị trừ hoặc chưa. **Không** được vội kết luận thất bại rồi cho khách thử lại bằng key mới. Cách xử lý: để giao dịch ở `PENDING/UNKNOWN`, **truy vấn trạng thái** từ PSP bằng tham chiếu (retry với **cùng** idempotency key), và chờ **webhook**. Một job nền quét các giao dịch `PENDING` quá hạn để hỏi lại PSP.

**6. Đối soát (reconciliation)**

Mỗi ngày, lấy **file sao kê/settlement** của PSP và so với bản ghi của mình theo từng giao dịch: khớp, thiếu bên nào, lệch số tiền. Các **chênh lệch** tạo ticket cho vận hành hoặc tự sửa theo quy tắc. Đây là lưới an toàn cuối cùng cho mọi lỗi mạng/bug.

**7. Dữ liệu và bảo mật**

- Tiền: lưu **đơn vị nhỏ nhất dạng số nguyên** (`long` cent/đồng) kèm mã tiền tệ, hoặc `BigDecimal`; **không dùng `float/double`**.
- **Không lưu số thẻ**; dùng **tokenization** của PSP (PCI-DSS). Mã hóa dữ liệu nhạy cảm, TLS, kiểm soát truy cập, nhật ký kiểm toán.
- Chống gian lận: giới hạn tần suất, kiểm tra rủi ro (có thể bất đồng bộ qua Kafka).
- Giao dịch giữa nhiều service: dùng **Saga** (đặt hàng, trừ kho, thanh toán) với bù trừ thay vì 2PC. Xem [Saga vs 2PC](#dt-compare).

**8. Khả năng mở rộng và độ tin cậy**

Stateless service nhân bản ngang; DB chính có **replica** để đọc, phân vùng theo `merchant_id`/thời gian khi lớn; thanh toán đồng bộ chỉ làm phần tối thiểu, phần còn lại (thông báo, báo cáo) **bất đồng bộ**. Với **circuit breaker + timeout** khi gọi PSP (xem [Circuit breaker](#prod-circuit-breaker)). Mục tiêu về tải: xem [1 triệu giao dịch mỗi giờ](#sd-1m-tx-per-hour).

### English

**Short answer:** A payment system must guarantee **no lost money, no double charge, and full traceability**. Three pillars: (1) every request has an **idempotency key** so retries are safe; (2) each payment is a **persisted state machine** with valid transitions; (3) a **double-entry ledger** and regular **reconciliation** with the partner (PSP/bank), because the network can always fail midway.

**1. Clarify requirements (ask the interviewer)**

Payment types (card, wallet, bank transfer)? Self-processed or through a **PSP** (Stripe, Adyen, a bank gateway)? Transactions per second? Refunds, authorize-then-capture? Multi-currency? Compliance (PCI-DSS)? Acceptable latency?

**2. Main components**

```
Client -> API Gateway -> Payment Service -> (PSP / Bank)
                              |  \-> Ledger Service
                              |  \-> Outbox -> Kafka -> Notification, Order, Fraud, Reporting
                          Payment DB     Webhook handler <- PSP
                          Reconciliation job (daily)
```

- **Payment Service:** receives the request, creates a `payment` record, calls the PSP, updates the status.
- **Ledger:** writes **double-entry** records (each transaction has a debit/credit pair summing to zero), **append-only**. See [Wallet and ledger](#sd-wallet).
- **Webhook handler:** the PSP reports results asynchronously; **verify the webhook signature** and process **idempotently** because the PSP may resend.
- **Outbox + Kafka:** publish events such as `PaymentCaptured` without losing them (see [Outbox](#microservices-4)).

**3. Idempotency key**

The client sends `Idempotency-Key: <uuid>` per payment **intent**. The server stores `(key, request hash, response)` under a **unique constraint**; seeing the same key again **returns the stored result** without processing twice. The same key with a different body returns 409/422. When calling the PSP, also **pass the PSP's idempotency key** so a retry cannot charge twice. See [Idempotent operations](#microservices-5).

**4. State machine**

```
CREATED -> PENDING -> AUTHORIZED -> CAPTURED -> SETTLED
              \-> FAILED          \-> VOIDED     \-> REFUNDED / PARTIALLY_REFUNDED
```

- Transition with a **conditional update** (`UPDATE ... WHERE id=? AND status='PENDING'`) or optimistic locking, so wrong jumps are impossible.
- Every transition is written to a **history/audit** table (who, when, why).

**5. The hardest part: the "unknown" state**

A call to the PSP **times out**: money may or may not have been taken. Do **not** assume failure and let the customer retry with a new key. Instead, keep the payment in `PENDING/UNKNOWN`, **query the PSP** for its status using the reference (retrying with the **same** idempotency key), and wait for the **webhook**. A background job sweeps overdue `PENDING` payments and asks the PSP again.

**6. Reconciliation**

Every day, take the PSP's **settlement file/statement** and compare it with your records per transaction: matched, missing on either side, amount mismatch. **Differences** open a ticket for operations or are fixed by rules. This is the final safety net for any network fault or bug.

**7. Data and security**

- Money: store the **smallest unit as an integer** (`long` cents) with a currency code, or `BigDecimal`; **never `float/double`**.
- **Never store card numbers**; use the PSP's **tokenization** (PCI-DSS). Encrypt sensitive data, TLS, access control, audit logs.
- Fraud control: rate limits, risk checks (possibly asynchronous via Kafka).
- Transactions across services: use a **Saga** (order, inventory, payment) with compensation instead of 2PC. See [Saga vs 2PC](#dt-compare).

**8. Scalability and reliability**

Stateless services scale horizontally; the primary DB has **replicas** for reads and is partitioned by `merchant_id`/time when large; the synchronous path does only the minimum and the rest (notifications, reporting) runs **asynchronously**. Use a **circuit breaker + timeouts** when calling the PSP (see [Circuit breaker](#prod-circuit-breaker)). For load targets see [1 million transactions per hour](#sd-1m-tx-per-hour).

@@@ sd-1m-tx-per-hour | Mở rộng hệ thống để xử lý 1 triệu giao dịch mỗi giờ: bắt đầu từ con số. / Scaling to 1 million transactions per hour: start from the numbers. | arch | scalability,capacity-planning,throughput,system-design,java-guide | qa | Nền tảng scale
### Tiếng Việt

**Trả lời ngắn:** Đừng nhảy ngay vào "thêm Kafka, thêm microservice". Hãy **đổi ra con số trước**: 1.000.000 giao dịch / 3.600 giây ≈ **278 TPS trung bình**. Đỉnh thường gấp 5-10 lần, tức khoảng **1.400-2.800 TPS**. Con số này **không quá lớn**: một ứng dụng Java stateless đứng sau load balancer cộng một PostgreSQL được thiết kế tốt đã đáp ứng được. Việc của kỹ sư là **đo, tìm điểm nghẽn, rồi mới thêm độ phức tạp**.

**1. Ước lượng (capacity planning)**

- Trung bình: `1.000.000 / 3600 ≈ 278 TPS`. Đỉnh (giả định x5 đến x10, hãy hỏi interviewer): `≈ 1.400-2.800 TPS`.
- Mỗi giao dịch ghi khoảng 5 dòng (đơn, thanh toán, ledger x2, audit) → `~1.400 dòng/giây` trung bình, `~7.000-14.000` ở đỉnh.
- **Little's law:** số request đồng thời ≈ `TPS × độ trễ`. Với 2.800 TPS và 100 ms mỗi request → khoảng **280 request đồng thời**. Cần đủ thread/connection nhưng **không nhiều** (pool DB thường chỉ 20-50 kết nối mỗi instance; quá nhiều làm DB chậm hơn).
- Dữ liệu: 24 triệu giao dịch/ngày nếu duy trì cả ngày; ~1 KB mỗi giao dịch cho vài chục GB/ngày với index. Cần kế hoạch **lưu trữ/phân vùng/archive**.

**2. Kiến trúc cơ bản đã đủ**

```
Client -> Load balancer -> N instance Spring Boot (stateless)
                              -> Redis (cache đọc, rate limit, idempotency)
                              -> PostgreSQL primary (+ replica đọc)
                              -> Kafka (tác vụ không cần đồng bộ)
```

- **Stateless + scale ngang:** thêm instance sau LB; session ở token/Redis, không ở bộ nhớ.
- **Đường ghi tối giản và đồng bộ:** chỉ làm phần bắt buộc nhất quán (trừ tiền, ghi sổ); **thông báo, báo cáo, email, cập nhật tìm kiếm đẩy sang Kafka** (xem [Hàng đợi và backpressure](#sd-queue-backpressure)).
- **Cache** cho dữ liệu đọc nhiều, ít đổi (cấu hình, danh mục); xem [Chiến lược cache](#cache-patterns).
- **Replica đọc** cho báo cáo/tra cứu, chấp nhận độ trễ replica nhỏ.

**3. Đưa số liệu vào tối ưu DB (thường là nút cổ chai đầu tiên)**

- **Index đúng** cho các truy vấn nóng; tránh N+1; đo bằng `EXPLAIN`. Xem [Tối ưu SQL](#db-query-optimization) · [N+1](#jpa-16).
- **Batch ghi** (`saveAll` + `hibernate.jdbc.batch_size`), giao dịch ngắn, không giữ transaction khi gọi HTTP bên ngoài.
- Tránh **hot row** (một dòng bị cập nhật liên tục, ví dụ số dư tổng, bộ đếm): chia nhỏ (nhiều dòng/bộ đếm cục bộ) hoặc ghi dạng **thêm dòng** rồi tổng hợp.
- Lock hợp lý: [Optimistic vs pessimistic](#database-14).
- Khi một DB không đủ: **phân vùng (partition)** theo thời gian/khóa, rồi **sharding** theo `customer_id`/`merchant_id`; đó là bước sau cùng vì phức tạp (join chéo shard, giao dịch chéo shard).

**4. Độ tin cậy dưới tải**

- **Idempotency** để retry an toàn; **timeout, retry có giới hạn, circuit breaker** cho phụ thuộc ngoài ([Circuit breaker](#prod-circuit-breaker)).
- **Rate limit** và **backpressure** để quá tải không làm sập cả hệ thống ([Rate limiting](#system-design-18)).
- Hàng đợi **có giới hạn** và từ chối sớm khi quá tải ([Thread pool đầy](#jc-threadpool-queue-full)).

**5. Chứng minh bằng đo lường**

- **Load test** (k6, Gatling, JMeter) với kịch bản gần thật, tăng dần đến 2x đỉnh dự kiến; theo dõi **p95/p99**, tỷ lệ lỗi, CPU, kết nối DB, GC.
- Quan sát: metrics, log, trace ([Distributed tracing](#prod-distributed-tracing)); cảnh báo theo SLO.
- Quy trình khi chậm: [Điểm nghẽn khi tải tăng](#sd-bottleneck).

**6. Cách kể trong phỏng vấn**

"1M/giờ chỉ khoảng 278 TPS trung bình, đỉnh vài nghìn. Mình bắt đầu bằng ứng dụng stateless scale ngang và một DB chính có replica; đường ghi giữ gọn và đồng bộ, còn lại đẩy sang Kafka. Mình xác định nút cổ chai bằng load test trước, rồi mới cân nhắc partition/sharding, và chỉ khi số đo cho thấy cần." Đây là cách thể hiện tư duy **đo trước, phức tạp hóa sau**.

### English

**Short answer:** Do not jump straight to "add Kafka, add microservices". **Convert to numbers first**: 1,000,000 transactions / 3,600 seconds ≈ **278 TPS on average**. Peaks are usually 5-10x, so roughly **1,400-2,800 TPS**. That is **not huge**: a stateless Java app behind a load balancer plus a well-designed PostgreSQL can serve it. The engineer's job is to **measure, find the bottleneck, and only then add complexity**.

**1. Estimation (capacity planning)**

- Average: `1,000,000 / 3600 ≈ 278 TPS`. Peak (assume x5 to x10, ask the interviewer): `≈ 1,400-2,800 TPS`.
- Each transaction writes about 5 rows (order, payment, two ledger entries, audit) → `~1,400 rows/s` average, `~7,000-14,000` at peak.
- **Little's law:** concurrent requests ≈ `TPS × latency`. At 2,800 TPS and 100 ms per request → about **280 concurrent requests**. You need enough threads/connections but **not too many** (a DB pool is typically only 20-50 connections per instance; too many slows the DB).
- Data: 24 million transactions/day if sustained all day; ~1 KB each gives tens of GB/day with indexes. Plan **retention/partitioning/archiving**.

**2. The basic architecture is enough**

```
Client -> Load balancer -> N Spring Boot instances (stateless)
                              -> Redis (read cache, rate limit, idempotency)
                              -> PostgreSQL primary (+ read replicas)
                              -> Kafka (work that need not be synchronous)
```

- **Stateless + horizontal scaling:** add instances behind the LB; session in tokens/Redis, not in memory.
- **A minimal synchronous write path:** do only what must be consistent (debit, ledger); **push notifications, reporting, email and search updates to Kafka** (see [Queues and backpressure](#sd-queue-backpressure)).
- **Cache** read-heavy, rarely changing data (config, catalogues); see [Cache strategies](#cache-patterns).
- **Read replicas** for reports/lookups, accepting small replica lag.

**3. Put numbers into DB tuning (usually the first bottleneck)**

- **Right indexes** for hot queries; avoid N+1; measure with `EXPLAIN`. See [SQL optimisation](#db-query-optimization) · [N+1](#jpa-16).
- **Batch writes** (`saveAll` + `hibernate.jdbc.batch_size`), short transactions, never hold a transaction while calling external HTTP.
- Avoid **hot rows** (one row updated constantly, such as a global balance or counter): split into many rows/local counters, or write **append-only rows** and aggregate.
- Sensible locking: [Optimistic vs pessimistic](#database-14).
- When one DB is not enough: **partition** by time/key, then **shard** by `customer_id`/`merchant_id`; this is the last step because it is complex (cross-shard joins and transactions).

**4. Reliability under load**

- **Idempotency** for safe retries; **timeouts, bounded retries, circuit breakers** for external dependencies ([Circuit breaker](#prod-circuit-breaker)).
- **Rate limiting** and **backpressure** so overload does not take the whole system down ([Rate limiting](#system-design-18)).
- **Bounded queues** and early rejection under overload ([Thread pool queue full](#jc-threadpool-queue-full)).

**5. Prove it with measurements**

- **Load test** (k6, Gatling, JMeter) with a realistic scenario, ramping up to 2x the expected peak; watch **p95/p99**, error rate, CPU, DB connections, GC.
- Observability: metrics, logs, traces ([Distributed tracing](#prod-distributed-tracing)); alerts based on SLOs.
- Process when it is slow: [Bottlenecks under load](#sd-bottleneck).

**6. How to say it in an interview**

"1M per hour is only about 278 TPS on average, a few thousand at peak. I would start with a stateless, horizontally scaled app and one primary DB with replicas; keep the write path small and synchronous and push the rest to Kafka. I would find the bottleneck with load tests first, and only then consider partitioning/sharding, and only if the measurements demand it." This shows a **measure first, add complexity later** mindset.

@@@ sd-cross-service-query | Database-per-service: làm sao truy vấn dữ liệu nằm ở hai service? / Database-per-service: how do you run a query that spans two services? | arch | microservices,data,api-composition,cqrs,database-per-service,java-guide | qa | Microservices
### Tiếng Việt

**Trả lời ngắn:** Khi mỗi service sở hữu database riêng, **không thể `JOIN` xuyên service** và **không được đọc thẳng DB của service khác** (làm vỡ ranh giới và tạo coupling). Có ba hướng chính: **(1) API Composition** (gọi từng service rồi ghép trong bộ nhớ), **(2) CQRS với read model** (một bảng đọc được dựng sẵn từ sự kiện của nhiều service), và **(3) sao chép dữ liệu cần thiết qua sự kiện** (event-carried state transfer). Chọn theo mức độ đọc, độ tươi của dữ liệu và độ phức tạp chấp nhận được.

**Ví dụ:** màn hình "Danh sách đơn hàng kèm tên khách hàng". Đơn hàng ở `Order Service`, khách hàng ở `Customer Service`.

**1. API Composition (gateway/BFF ghép dữ liệu)**

```
Client -> Aggregator/BFF -> Order Service   (lấy 20 đơn, có customerId)
                         -> Customer Service (lấy theo danh sách customerId, một request batch)
                         <- ghép và trả về
```

- Ưu: **đơn giản**, dữ liệu **luôn mới**, không cần hạ tầng thêm.
- Nhược: **độ trễ cộng dồn** (gọi **song song** để giảm), nếu một service chậm/hỏng thì cả truy vấn bị ảnh hưởng (cần **timeout, circuit breaker, trả kết quả một phần**), khó **lọc/sắp xếp/phân trang** theo field của service khác (ví dụ "đơn của khách ở Hà Nội, sắp theo tên khách"), và dễ sinh **N+1 call** nếu gọi từng khách một. Hãy cung cấp **API batch** (`GET /customers?ids=...`).

**2. CQRS: read model riêng**

Mỗi service phát **sự kiện** khi dữ liệu đổi (qua [Outbox](#microservices-4) + Kafka). Một dịch vụ **đọc** (hoặc Elasticsearch, hoặc bảng denormalized) **nghe sự kiện từ nhiều service** và duy trì bảng như `order_view(order_id, customer_name, total, status...)`. Truy vấn chỉ cần đọc một nơi, hỗ trợ lọc/sắp xếp/phân trang thoải mái.

- Ưu: **đọc rất nhanh**, không phụ thuộc runtime vào nhiều service, truy vấn phức tạp dễ.
- Nhược: **nhất quán cuối cùng (eventual consistency)** nên có độ trễ nhỏ; thêm hạ tầng và logic dựng/**rebuild** view; phải xử lý sự kiện **trùng và sai thứ tự** (consumer idempotent, xem [Consumer idempotent](#kafka-consumer-crash-idempotent)).

**3. Sao chép dữ liệu cần thiết (event-carried state transfer)**

`Order Service` lưu **bản sao tối thiểu** của dữ liệu khách hàng nó cần (ví dụ `customer_name`) và cập nhật khi nhận sự kiện `CustomerRenamed`. Hoặc **lưu snapshot tại thời điểm đặt hàng** (tên khách lúc mua), điều thường vẫn đúng về nghiệp vụ. Ưu: không gọi liên service lúc đọc. Nhược: dữ liệu bị nhân bản, cần quy tắc **ai là nguồn sự thật (source of truth)**.

**4. Các hướng khác**

- **Báo cáo/phân tích:** đẩy dữ liệu từ các service vào **data warehouse/lake** (CDC, ví dụ Debezium) và truy vấn ở đó, không truy vấn chéo trên DB vận hành.
- **GraphQL federation** là một dạng composition ở tầng API.
- **Không nên:** dùng chung một DB cho nhiều service, hoặc tạo view/`JOIN` chéo schema; nó đi ngược lại mục tiêu tách biệt.
- **Giao dịch chéo service** (ghi) thì dùng **Saga**, không phải truy vấn: xem [Saga](#microservices-3) · [So sánh 2PC, Saga, TCC, Outbox](#dt-compare).

**5. Cách chọn**

| Nhu cầu | Chọn |
|---|---|
| Ít dữ liệu, cần luôn mới, lưu lượng vừa | API Composition |
| Đọc nhiều, lọc/sắp xếp/phân trang phức tạp | CQRS read model |
| Chỉ cần vài field ổn định của service khác | Sao chép qua sự kiện / snapshot |
| Báo cáo toàn công ty | Data warehouse |

Xem thêm: [Service giao tiếp thế nào (sync/async)](#microservices-2) · [API Gateway](#microservices-7).

### English

**Short answer:** When each service owns its own database you **cannot `JOIN` across services** and **must not read another service's DB directly** (it breaks boundaries and creates coupling). There are three main approaches: **(1) API Composition** (call each service and merge in memory), **(2) CQRS with a read model** (a query table pre-built from events of several services), and **(3) replicating needed data through events** (event-carried state transfer). Choose by read volume, required freshness and acceptable complexity.

**Example:** a screen "list of orders with customer names". Orders live in `Order Service`, customers in `Customer Service`.

**1. API Composition (a gateway/BFF merges the data)**

```
Client -> Aggregator/BFF -> Order Service   (fetch 20 orders, with customerId)
                         -> Customer Service (fetch by a list of customerIds, one batch request)
                         <- merge and return
```

- Pros: **simple**, data is **always fresh**, no extra infrastructure.
- Cons: **latency adds up** (call **in parallel** to reduce it), one slow/failed service affects the whole query (needs **timeouts, circuit breakers, partial results**), hard to **filter/sort/paginate** by another service's fields (e.g. "orders of customers in Hanoi, sorted by customer name"), and easy to cause **N+1 calls** if you fetch customers one by one. Provide **batch APIs** (`GET /customers?ids=...`).

**2. CQRS: a dedicated read model**

Each service publishes **events** when data changes (via [Outbox](#microservices-4) + Kafka). A **query** service (or Elasticsearch, or a denormalised table) **consumes events from several services** and maintains a table such as `order_view(order_id, customer_name, total, status...)`. Queries read one place and support filtering/sorting/pagination freely.

- Pros: **very fast reads**, no runtime dependency on many services, complex queries are easy.
- Cons: **eventual consistency** so small lag; extra infrastructure and view-building/**rebuild** logic; you must handle **duplicate and out-of-order events** (idempotent consumers, see [Idempotent consumers](#kafka-consumer-crash-idempotent)).

**3. Replicating the data you need (event-carried state transfer)**

`Order Service` keeps a **minimal copy** of the customer data it needs (such as `customer_name`) and updates it on a `CustomerRenamed` event. Or **store a snapshot at order time** (the customer's name when they bought), which is often the correct business answer anyway. Pro: no cross-service call at read time. Con: duplicated data, and you need a clear **source of truth** rule.

**4. Other options**

- **Reporting/analytics:** push data from services into a **data warehouse/lake** (CDC, e.g. Debezium) and query there, never run cross-queries on the operational DBs.
- **GraphQL federation** is a form of composition at the API layer.
- **Avoid:** a shared DB across services, or cross-schema views/`JOIN`s; they defeat the point of separation.
- **Cross-service transactions** (writes) use a **Saga**, not queries: see [Saga](#microservices-3) · [2PC, Saga, TCC, Outbox compared](#dt-compare).

**5. How to choose**

| Need | Choose |
|---|---|
| Little data, must be fresh, moderate traffic | API Composition |
| Read-heavy, complex filter/sort/pagination | CQRS read model |
| Only a few stable fields of another service | Event replication / snapshot |
| Company-wide reporting | Data warehouse |

See also: [How services communicate (sync/async)](#microservices-2) · [API Gateway](#microservices-7).

@@@ prod-distributed-tracing | Distributed tracing: lần theo một request qua 6 service như thế nào? / Distributed tracing: how do you follow one request across six services? | devops | tracing,observability,opentelemetry,micrometer,microservices,java-guide | qa | Microservices
### Tiếng Việt

**Trả lời ngắn:** Mỗi request nhận **một `traceId` duy nhất** ngay khi vào hệ thống; mỗi bước xử lý (gọi HTTP, truy vấn DB, publish Kafka) là một **span** có `spanId` và `parentSpanId`. `traceId` được **truyền theo mọi lời gọi** (header HTTP chuẩn **W3C `traceparent`**, header của message Kafka) và **được ghi vào log**. Mọi span gửi về một backend (Tempo, Jaeger, Zipkin) để xem dưới dạng **biểu đồ thác (waterfall)** và thấy ngay **service/span nào chậm hoặc lỗi**.

**1. Khái niệm**

- **Trace:** toàn bộ hành trình của một request qua nhiều service.
- **Span:** một đơn vị công việc (có tên, thời điểm bắt đầu/kết thúc, thuộc tính, trạng thái lỗi).
- **Context propagation:** cơ chế mang `traceId/spanId` sang service kế tiếp. Chuẩn: header `traceparent: 00-<traceId>-<spanId>-01`.
- **Sampling:** chỉ lưu một phần trace (ví dụ 1-10%) để tiết kiệm chi phí; thường giữ **100% trace lỗi/chậm** (tail-based sampling).

**2. Cấu hình trong Spring Boot 3 (Micrometer Tracing + OpenTelemetry)**

```xml
<dependency><groupId>io.micrometer</groupId><artifactId>micrometer-tracing-bridge-otel</artifactId></dependency>
<dependency><groupId>io.opentelemetry</groupId><artifactId>opentelemetry-exporter-otlp</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0          # dev: 100%; production: thấp hơn
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
logging:
  pattern:
    level: "%5p [${spring.application.name},%X{traceId},%X{spanId}]"
```

Spring Boot tự tạo span cho request vào, `RestClient`/`RestTemplate`/`WebClient` ra ngoài (khi tạo từ builder do Boot cung cấp), và truyền header `traceparent`. (Spring Boot 2 dùng Spring Cloud Sleuth; từ Boot 3 là Micrometer Tracing.) Ngoài ra có thể dùng **OpenTelemetry Java agent** để instrument tự động mà không đổi code.

**3. Điều tra một request qua 6 service**

1. Lấy `traceId`: từ **header phản hồi** hoặc **log** của request lỗi (trả `traceId` trong body lỗi để người dùng/hỗ trợ báo lại).
2. Dán `traceId` vào Tempo/Jaeger/Zipkin: thấy **toàn bộ cây span** của 6 service theo thời gian.
3. Tìm **span dài nhất** hoặc span có lỗi: chiều dài chỉ rõ thời gian ở đâu (một truy vấn DB 2s, một lời gọi tuần tự lẽ ra song song, một retry).
4. Chuyển sang **log** của service đó bằng cùng `traceId` (lọc `traceId=...` trong ELK/Loki) để xem chi tiết lỗi.
5. Đối chiếu **metrics** (p99, tỷ lệ lỗi) để biết đây là một ca hay hệ thống.

**4. Bẫy hay gặp**

- **Mất context ở ranh giới bất đồng bộ:** chuyển sang thread khác (`@Async`, `CompletableFuture`, executor tự tạo) làm mất trace; dùng executor đã được bọc (context-propagating) hoặc `ContextSnapshot`. Với **Kafka**, producer/consumer cần truyền trace qua **header của message** (bật observation cho `KafkaTemplate` và listener container).
- Một service dùng HTTP client **tự `new`** không đi qua builder của Boot thì **không truyền header**.
- **Cardinality và dung lượng:** đừng đưa dữ liệu cá nhân/nhạy cảm (số thẻ, mật khẩu) vào span/attribute hay log.
- Cổng và proxy phải **không xóa** header `traceparent`.

**5. Ba trụ cột quan sát (observability)**

**Metrics** (có vấn đề không?), **Logs** (chuyện gì xảy ra?), **Traces** (xảy ra ở đâu trong chuỗi service?). Dùng chung `traceId` để nhảy qua lại giữa ba loại. Xem thêm [Quan sát và debug hệ thống phân tán](#microservices-8) · [Điều tra Spring Boot chạy chậm](#sp-slow-app).

### English

**Short answer:** Each request gets **a unique `traceId`** as soon as it enters the system; each unit of work (an HTTP call, a DB query, a Kafka publish) is a **span** with a `spanId` and `parentSpanId`. The `traceId` is **propagated on every call** (the standard **W3C `traceparent`** HTTP header, Kafka message headers) and **written to the logs**. All spans go to a backend (Tempo, Jaeger, Zipkin) where you see a **waterfall view** and immediately spot **which service/span is slow or failing**.

**1. Concepts**

- **Trace:** the whole journey of one request across services.
- **Span:** one unit of work (name, start/end time, attributes, error status).
- **Context propagation:** carrying `traceId/spanId` to the next service. Standard header: `traceparent: 00-<traceId>-<spanId>-01`.
- **Sampling:** keep only a fraction of traces (say 1-10%) to save cost; often **100% of error/slow traces** are kept (tail-based sampling).

**2. Setup in Spring Boot 3 (Micrometer Tracing + OpenTelemetry)**

```xml
<dependency><groupId>io.micrometer</groupId><artifactId>micrometer-tracing-bridge-otel</artifactId></dependency>
<dependency><groupId>io.opentelemetry</groupId><artifactId>opentelemetry-exporter-otlp</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 1.0          # dev: 100%; production: lower
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
logging:
  pattern:
    level: "%5p [${spring.application.name},%X{traceId},%X{spanId}]"
```

Spring Boot automatically creates spans for incoming requests and for outgoing `RestClient`/`RestTemplate`/`WebClient` calls (when built from Boot's provided builders) and propagates the `traceparent` header. (Spring Boot 2 used Spring Cloud Sleuth; from Boot 3 it is Micrometer Tracing.) You can also use the **OpenTelemetry Java agent** to instrument automatically without code changes.

**3. Investigating one request across 6 services**

1. Get the `traceId`: from the **response header** or the **log** of the failing request (return the `traceId` in the error body so users/support can report it).
2. Paste the `traceId` into Tempo/Jaeger/Zipkin: you see the **whole span tree** of the 6 services on a timeline.
3. Find the **longest span** or the one with an error: the bar length shows where time went (a 2 s DB query, a sequential call that should be parallel, a retry).
4. Switch to that service's **logs** using the same `traceId` (filter `traceId=...` in ELK/Loki) for error details.
5. Check **metrics** (p99, error rate) to know whether it is a single case or systemic.

**4. Common traps**

- **Context lost at async boundaries:** switching threads (`@Async`, `CompletableFuture`, hand-made executors) drops the trace; use context-propagating executors or `ContextSnapshot`. For **Kafka**, producer and consumer must pass the trace in **message headers** (enable observation on `KafkaTemplate` and the listener container).
- A service using a **hand-built (`new`)** HTTP client instead of Boot's builder **does not forward the header**.
- **Privacy and volume:** never put personal/sensitive data (card numbers, passwords) in span attributes or logs.
- Gateways and proxies must **not strip** the `traceparent` header.

**5. The three pillars of observability**

**Metrics** (is something wrong?), **Logs** (what happened?), **Traces** (where in the service chain?). Share the `traceId` to jump between them. See also [Observing and debugging a distributed system](#microservices-8) · [Investigating a slow Spring Boot app](#sp-slow-app).

@@@ prod-circuit-breaker | Circuit breaker là gì? Ba trạng thái, cấu hình Resilience4j và khi nào không nên dùng. / What is a circuit breaker? Three states, Resilience4j configuration and when not to use it. | devops | circuit-breaker,resilience4j,resilience,fault-tolerance,java-guide | qa | Microservices
### Tiếng Việt

**Trả lời ngắn:** Circuit breaker (cầu dao) bọc một lời gọi tới phụ thuộc bên ngoài. Nếu phụ thuộc đó **hỏng hoặc chậm liên tục**, cầu dao **mở** và các lời gọi tiếp theo **thất bại ngay lập tức** (hoặc dùng giá trị dự phòng) thay vì chờ timeout. Mục đích: **ngăn lỗi lan truyền dây chuyền (cascading failure)**, giữ thread và tài nguyên của chính bạn, và cho phụ thuộc bị hỏng **thời gian hồi phục**.

**1. Ba trạng thái**

```
CLOSED  --(tỷ lệ lỗi >= ngưỡng)--> OPEN  --(hết thời gian chờ)--> HALF_OPEN
   ^                                  ^                               |
   |                                  +---(thăm dò vẫn lỗi)-----------+
   +-----------------(thăm dò thành công)------------------------------+
```

- **CLOSED:** bình thường, mọi lời gọi đi qua; hệ thống **đếm lỗi** trong cửa sổ trượt.
- **OPEN:** từ chối ngay (ném `CallNotPermittedException`) hoặc chạy **fallback**; không gọi phụ thuộc.
- **HALF_OPEN:** sau `waitDurationInOpenState`, cho **một số ít lời gọi thăm dò** đi qua. Thành công thì về CLOSED; thất bại thì quay lại OPEN.

**2. Vì sao cần**

Giả sử dịch vụ B bị chậm 30 giây. Dịch vụ A gọi B với mỗi request giữ một thread chờ; vài trăm request sau **cạn thread pool của A**, A cũng "chết", rồi dịch vụ gọi A cũng chết. Circuit breaker (cùng **timeout**) cắt chuỗi này ở đầu tiên.

**3. Cấu hình với Resilience4j và Spring Boot**

```yaml
resilience4j:
  circuitbreaker:
    instances:
      pspClient:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20                 # xét 20 lời gọi gần nhất
        minimumNumberOfCalls: 10              # chưa đủ 10 thì chưa quyết định
        failureRateThreshold: 50              # >= 50% lỗi -> OPEN
        slowCallDurationThreshold: 2s         # coi >2s là "chậm"
        slowCallRateThreshold: 80             # >= 80% chậm cũng -> OPEN
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        ignoreExceptions:
          - com.example.BusinessRuleException # lỗi nghiệp vụ không tính là lỗi hệ thống
```

```java
@CircuitBreaker(name = "pspClient", fallbackMethod = "fallback")
public PaymentResult charge(ChargeRequest r) { return psp.charge(r); }

PaymentResult fallback(ChargeRequest r, Throwable t) {
    return PaymentResult.pending(r.id());   // phản hồi dự phòng hợp lý, không bịa kết quả
}
```

**4. Kết hợp với các mẫu khác (thứ tự quan trọng)**

- **Timeout** (`TimeLimiter`): luôn phải có, nếu không "chậm" không bao giờ được tính là lỗi.
- **Retry** có giới hạn và **backoff + jitter**, chỉ retry thao tác **idempotent**; đặt retry **ngoài** hoặc trong breaker một cách có chủ đích để không "khuếch đại" tải lên phụ thuộc đang yếu.
- **Bulkhead:** giới hạn số lời gọi đồng thời tới từng phụ thuộc để một phụ thuộc xấu không chiếm hết thread.
- **Fallback:** giá trị mặc định, cache cũ, hàng đợi để xử lý sau, hoặc trả lỗi rõ ràng.

**5. Lưu ý và khi nào không nên dùng**

- Đừng tính **lỗi 4xx nghiệp vụ** (ví dụ "không đủ số dư") vào tỷ lệ lỗi, nếu không breaker mở nhầm.
- Chọn ngưỡng dựa trên **số đo thật**, theo dõi trạng thái breaker bằng metrics và cảnh báo khi OPEN. Xem [Circuit breaker mở quá lâu thì sao](#arch-cb-open).
- Với lời gọi nội bộ trong cùng process, hoặc thao tác **bắt buộc phải thực hiện** và không có fallback chấp nhận được (ví dụ ghi sổ cái), breaker chỉ giúp "thất bại nhanh"; hãy dùng **hàng đợi/outbox** để không mất việc.
- Service mesh (Istio, Envoy) có thể làm **outlier detection** ở tầng hạ tầng thay vì trong code.

### English

**Short answer:** A circuit breaker wraps a call to an external dependency. If that dependency **keeps failing or being slow**, the breaker **opens** and subsequent calls **fail immediately** (or use a fallback) instead of waiting for a timeout. Purpose: **stop cascading failures**, protect your own threads and resources, and give the failing dependency **time to recover**.

**1. The three states**

```
CLOSED  --(failure rate >= threshold)--> OPEN  --(wait time elapsed)--> HALF_OPEN
   ^                                      ^                                |
   |                                      +---(probe calls still fail)-----+
   +-----------------(probe calls succeed)----------------------------------+
```

- **CLOSED:** normal, all calls pass through; the breaker **counts failures** in a sliding window.
- **OPEN:** rejects immediately (throws `CallNotPermittedException`) or runs the **fallback**; the dependency is not called.
- **HALF_OPEN:** after `waitDurationInOpenState`, lets a **few probe calls** through. If they succeed it returns to CLOSED; if they fail it goes back to OPEN.

**2. Why it is needed**

Say service B becomes 30 seconds slow. Service A calls B and each request holds a waiting thread; a few hundred requests later **A's thread pool is exhausted**, A "dies" too, and then the services calling A die. A circuit breaker (with a **timeout**) cuts this chain at the first link.

**3. Configuration with Resilience4j and Spring Boot**

```yaml
resilience4j:
  circuitbreaker:
    instances:
      pspClient:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20                 # look at the last 20 calls
        minimumNumberOfCalls: 10              # no decision before 10 calls
        failureRateThreshold: 50              # >= 50% failures -> OPEN
        slowCallDurationThreshold: 2s         # calls over 2s count as "slow"
        slowCallRateThreshold: 80             # >= 80% slow also -> OPEN
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        ignoreExceptions:
          - com.example.BusinessRuleException # business errors are not system failures
```

```java
@CircuitBreaker(name = "pspClient", fallbackMethod = "fallback")
public PaymentResult charge(ChargeRequest r) { return psp.charge(r); }

PaymentResult fallback(ChargeRequest r, Throwable t) {
    return PaymentResult.pending(r.id());   // a sensible fallback, never invent a result
}
```

**4. Combining with other patterns (order matters)**

- **Timeout** (`TimeLimiter`): always required, otherwise "slow" is never counted as a failure.
- **Retry** with a limit and **backoff + jitter**, only for **idempotent** operations; place retry **outside** or inside the breaker deliberately so it does not "amplify" load on a weak dependency.
- **Bulkhead:** cap concurrent calls per dependency so one bad dependency cannot consume all threads.
- **Fallback:** a default value, stale cache, a queue for later processing, or a clear error.

**5. Caveats and when not to rely on it**

- Do not count **business 4xx errors** (e.g. "insufficient balance") in the failure rate, or the breaker opens wrongly.
- Choose thresholds from **real measurements**, expose breaker state as metrics and alert when OPEN. See [What if a circuit breaker stays open too long](#arch-cb-open).
- For in-process calls, or operations that **must** be performed with no acceptable fallback (e.g. writing the ledger), a breaker only "fails fast"; use a **queue/outbox** so work is not lost.
- A service mesh (Istio, Envoy) can do **outlier detection** at the infrastructure layer instead of in code.

@@@ co-java-guide | Java Backend Developer Guide (44 chủ đề) | company | java-backend,guide,senior,interview-checklist | guide
Bản đồ ôn tập cho vị trí **Java Backend Developer** gom từ một danh sách 44 chủ đề phỏng vấn do cộng đồng chia sẻ (Core Java, Spring Boot và Microservices, Kafka, Database và JPA, System Design, Production). Mỗi mục dưới đây trỏ tới **bài đã có** hoặc **bài mới** viết để lấp chỗ trống. Danh sách gốc chỉ là các đầu mục câu hỏi, không phải đáp án chính thức của công ty nào.

### Core Java (8)

- [ ] 1. Fail-fast và fail-safe iterator: [Các Collection hoạt động bên trong, fail-fast iterator](#jc-collections-internals) · phần weakly consistent: [ConcurrentHashMap bên trong](#jc-chm-internals)
- [ ] 2. ConcurrentHashMap hoạt động bên trong: **Mới** [CAS, khóa theo bucket, resize, size](#jc-chm-internals) · [So sánh HashMap, ConcurrentHashMap, synchronizedMap](#java-core-2)
- [ ] 3. Thread pool khi hàng đợi đầy: **Mới** [Các chính sách từ chối](#jc-threadpool-queue-full) · [ThreadPoolExecutor tạo thread thế nào](#concurrency-15)
- [ ] 4. Object mutable làm key của HashMap: **Mới** [Hậu quả và cách tránh](#jc-mutable-hashmap-key) · [equals và hashCode](#java-core-3)
- [ ] 5. SOLID kèm ví dụ thực tế: **Mới** [SOLID qua ví dụ đơn hàng và thanh toán](#jc-solid-examples) · [Design pattern đã dùng](#spring-9)
- [ ] 6. Optional: orElse() và orElseGet(): **Mới** [Khác biệt đã chạy thử](#jc-optional-orelse) · [Optional dùng để làm gì](#java-modern-9)
- [ ] 7. OutOfMemoryError trên production: **Mới** [Điều tra gì trước tiên](#jvm-oom-production) · [Các vùng nhớ JVM](#jvm-10) · [Tìm memory leak](#jvm-12)
- [ ] 8. Virtual threads, khi nào có ích và khi nào không: [Virtual threads hoạt động thế nào, bẫy](#jn-virtual-threads) · [Virtual threads, khi nào dùng](#concurrency-16)

### Spring Boot và Microservices (8)

- [ ] 1. JWT hoạt động thế nào: [JWT và thu hồi token](#sec-jwt) · [Kiến trúc Spring Security](#sp-security-architecture)
- [ ] 2. OAuth2 và JWT khác nhau: [OAuth 2.0 và OIDC](#sec-oauth) · [OAuth vs JWT, vòng đời token](#sec-token-lifecycle)
- [ ] 3. RestTemplate, WebClient, RestClient: [So sánh các HTTP client](#sn-http-clients)
- [ ] 4. Các mẫu giao tiếp giữa service: [Sync và async giữa các service](#microservices-2) · [Truy vấn xuyên service](#sd-cross-service-query)
- [ ] 5. Vai trò của API Gateway: [API gateway làm gì, xác thực ra sao](#microservices-7)
- [ ] 6. Xử lý exception toàn cục: **Mới** [@RestControllerAdvice và ProblemDetail](#sp-global-exception-handling)
- [ ] 7. @Transactional hoạt động bên trong: [@Transactional bên trong và các bẫy](#spring-3) · [Propagation và isolation](#spring-4)
- [ ] 8. Vì sao @Transactional lỗi khi self-invocation: **Mới** [Proxy, mô phỏng và cách sửa](#sp-tx-self-invocation)

### Kafka và Messaging (6)

- [ ] 1. Kafka và RabbitMQ, vì sao chọn Kafka: [So sánh Kafka và RabbitMQ](#kafka-15) · [Khi nào dùng Kafka](#kafka-use-cases)
- [ ] 2. Partition hoạt động thế nào: [Topic, partition, offset, consumer group](#kafka-10)
- [ ] 3. Consumer chết giữa batch: **Mới** [Điều gì xảy ra và cách xử lý](#kafka-consumer-crash-idempotent) · [Rebalance và consumer lag](#kafka-14)
- [ ] 4. Đảm bảo thứ tự message: [Kafka đảm bảo thứ tự, retry không phá thứ tự](#kafka-ordering-retry)
- [ ] 5. Idempotent consumer: **Mới** [Thiết kế idempotent consumer](#kafka-consumer-crash-idempotent) · [Idempotent operation](#microservices-5)
- [ ] 6. Dead letter queue: [DLQ là gì, dùng khi nào](#kafka-13)

### Database và JPA (4)

- [ ] 1. Cache cấp 1 và cấp 2 của Hibernate: [Entity state, first/second-level cache](#jpa-18)
- [ ] 2. Vấn đề N+1: [N+1 và cách sửa](#jpa-16)
- [ ] 3. Tìm và tối ưu query chậm: [Tối ưu SQL chậm](#db-query-optimization) · [Query chậm ở production](#database-13)
- [ ] 4. Cập nhật đồng thời cùng một dòng: [Optimistic và pessimistic locking](#database-14)

### System Design (6)

- [ ] 1. Thiết kế hệ thống thanh toán: **Mới** [Payment system](#sd-payment-system) · [Ví và sổ cái](#sd-wallet)
- [ ] 2. Mở rộng tới 1 triệu giao dịch mỗi giờ: **Mới** [Bắt đầu từ con số](#sd-1m-tx-per-hour) · [Điểm nghẽn khi tải tăng](#sd-bottleneck)
- [ ] 3. Saga và 2PC: [So sánh 2PC, Saga, TCC, Outbox](#dt-compare) · [Saga pattern](#microservices-3)
- [ ] 4. Transactional outbox, vì sao cần: [Outbox hoạt động cụ thể thế nào](#microservices-4)
- [ ] 5. Database-per-service, truy vấn xuyên hai service: **Mới** [API composition, CQRS, sao chép dữ liệu](#sd-cross-service-query)
- [ ] 6. Distributed lock hoạt động thế nào: [Distributed lock và các rủi ro](#sd-distributed-lock)

### Production (4)

- [ ] 1. Blue-green và canary: [So sánh rolling, blue-green, canary](#cicd-5)
- [ ] 2. Circuit breaker là gì: **Mới** [Ba trạng thái, Resilience4j](#prod-circuit-breaker) · [Mở quá lâu thì sao](#arch-cb-open)
- [ ] 3. Chiến lược rate limiting: [Thiết kế rate limiter](#system-design-18) · [Rate limiter (LLD)](#lld-rate-limiter)
- [ ] 4. Distributed tracing qua 6 service: **Mới** [traceId, span, Micrometer Tracing](#prod-distributed-tracing) · [Quan sát hệ thống phân tán](#microservices-8)

### Gợi ý ôn

- Danh sách này **rộng và thiên về cơ chế bên trong**: gần như câu nào cũng có dạng "X hoạt động thế nào và khi nào hỏng". Trả lời theo khung **kết luận → cơ chế → ví dụ/số liệu → cách sửa hoặc đánh đổi**.
- Nhóm Java (1-5) và Spring (7-8) nên **tự chạy lại ví dụ** trong bài; các bài mới đã được chạy thử trên JDK 21 (mutable key, `orElse`, thread pool, proxy tự gọi). Nhớ nhất là các điều "hay bị đoán sai": pool chỉ tạo thread vượt core khi **hàng đợi đầy**, `orElse` **luôn** tính tham số, `@Transactional` **không** áp dụng cho `this.method()`.
- Nhóm System Design: luôn mở đầu bằng **làm rõ yêu cầu và con số** (TPS, độ trễ, tính nhất quán), rồi mới vẽ kiến trúc. Hãy chuẩn bị một **câu chuyện thật** từ dự án của bạn (DXC, Opswat) cho mỗi chủ đề.
- Với mỗi câu, chuẩn bị luôn bản tiếng Anh: đọc to phần "English" của từng bài.
