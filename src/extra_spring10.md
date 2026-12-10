@@@ sp-beanfactory-vs-context | BeanFactory và ApplicationContext khác nhau thế nào? Khi nào dùng cái nào? / BeanFactory vs ApplicationContext: what is the difference and when do you use each? | spring | ioc,beanfactory,applicationcontext,container,spring10 | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** **`BeanFactory`** là giao diện container IoC **tối thiểu**: tạo bean, tiêm phụ thuộc, tra bean theo tên hoặc kiểu. **`ApplicationContext`** **kế thừa** `BeanFactory` và thêm các tính năng cấp ứng dụng. Trong thực tế bạn **gần như luôn dùng `ApplicationContext`** (Spring Boot tạo sẵn một cái khi `SpringApplication.run()`); `BeanFactory` thuần chỉ xuất hiện ở môi trường rất hạn chế bộ nhớ hoặc khi đọc mã hạ tầng của Spring.

| | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Khởi tạo singleton | **Lười** (khi có người gọi `getBean`) | **Sớm (eager)** khi khởi động, nên lỗi cấu hình lộ ngay |
| Tự phát hiện `BeanPostProcessor`/`BeanFactoryPostProcessor` | Phải đăng ký thủ công | **Tự động** |
| Sự kiện (`ApplicationEvent`, `@EventListener`) | Không | Có |
| `MessageSource` (i18n) | Không | Có |
| Nạp tài nguyên (`ResourceLoader`), `Environment`/profiles, `@Value` | Hạn chế | Có |
| Tích hợp AOP, `@Transactional`, `@Async` qua post-processor | Phải tự cấu hình | Có sẵn |

**1. Hệ quả cần nhớ**

- Vì `ApplicationContext` tạo singleton **sớm**, sai tên bean hoặc thiếu phụ thuộc làm ứng dụng **lỗi ngay lúc khởi động** (fail-fast), tốt hơn là lỗi ở request đầu tiên. Đổi lại khởi động chậm hơn; có thể dùng `@Lazy` hoặc `spring.main.lazy-initialization=true` ([Khởi động chậm](#sp-startup-slow-diagnose)).
- Các tính năng bạn dùng hàng ngày (`@Transactional`, `@Async`, `@Cacheable`, `@Value`, `@EventListener`) đều dựa vào **post-processor** mà `ApplicationContext` tự đăng ký.
- Các loại `ApplicationContext` hay gặp: `AnnotationConfigApplicationContext` (Java config), `ClassPathXmlApplicationContext` (XML cũ), và với web là `AnnotationConfigServletWebServerApplicationContext` do Boot tạo.

**2. Nên tiêm gì vào bean của bạn?**

Tiêm **chính bean cần dùng** (constructor injection). Chỉ tiêm `ApplicationContext` hay `ObjectProvider<T>` khi thật sự cần tra bean động, ví dụ chọn một triển khai lúc chạy hoặc lấy bean prototype; `ObjectProvider` tốt hơn vì không gắn mã của bạn vào toàn bộ container. Xem [IoC và DI](#spring-1) · [Vòng đời bean](#spring-2) · [Scope](#sp-scopes) · [Boot khởi động thế nào](#sp-boot-startup).

**3. Câu trả lời tốt**

"`ApplicationContext` là `BeanFactory` cộng thêm sự kiện, i18n, nạp tài nguyên, môi trường và tự đăng ký post-processor, đồng thời tạo singleton sớm để fail-fast. Mình dùng `ApplicationContext` (Boot tạo sẵn), còn `BeanFactory` chỉ là giao diện nền."

*Ghi chú: nội dung theo tài liệu Spring, chưa chạy trong môi trường này.*

### English

**Short answer:** **`BeanFactory`** is the **minimal** IoC container interface: it creates beans, injects dependencies and looks beans up by name or type. **`ApplicationContext`** **extends** `BeanFactory` and adds application-level features. In practice you **almost always use `ApplicationContext`** (Spring Boot creates one in `SpringApplication.run()`); a bare `BeanFactory` appears only in very memory-constrained settings or when reading Spring's infrastructure code.

| | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| Singleton creation | **Lazy** (on `getBean`) | **Eager** at startup, so configuration errors surface immediately |
| Auto-detects `BeanPostProcessor`/`BeanFactoryPostProcessor` | Must register manually | **Automatic** |
| Events (`ApplicationEvent`, `@EventListener`) | No | Yes |
| `MessageSource` (i18n) | No | Yes |
| Resource loading (`ResourceLoader`), `Environment`/profiles, `@Value` | Limited | Yes |
| AOP, `@Transactional`, `@Async` via post-processors | Manual setup | Built in |

**1. Consequences to remember**

- Because `ApplicationContext` creates singletons **eagerly**, a wrong bean name or missing dependency makes the app **fail at startup** (fail-fast), better than failing on the first request. The cost is slower startup; use `@Lazy` or `spring.main.lazy-initialization=true` if needed ([Slow startup](#sp-startup-slow-diagnose)).
- Everyday features (`@Transactional`, `@Async`, `@Cacheable`, `@Value`, `@EventListener`) all rely on **post-processors** that `ApplicationContext` registers automatically.
- Common types: `AnnotationConfigApplicationContext` (Java config), `ClassPathXmlApplicationContext` (legacy XML), and for web `AnnotationConfigServletWebServerApplicationContext`, created by Boot.

**2. What should you inject into your beans?**

Inject **the bean you need** (constructor injection). Inject `ApplicationContext` or `ObjectProvider<T>` only when you genuinely need dynamic lookup, such as picking an implementation at runtime or getting prototype beans; `ObjectProvider` is better because it does not couple your code to the whole container. See [IoC and DI](#spring-1) · [Bean lifecycle](#spring-2) · [Scopes](#sp-scopes) · [How Boot starts](#sp-boot-startup).

**3. A good answer**

"`ApplicationContext` is `BeanFactory` plus events, i18n, resource loading, environment and automatic post-processor registration, and it creates singletons eagerly to fail fast. I use `ApplicationContext` (Boot provides it); `BeanFactory` is the underlying interface."

*Note: content follows the Spring documentation and was not run in this environment.*

@@@ jpa-relationships-cascade-pagination | JPA: quan hệ giữa entity, cascade, orphanRemoval và phân trang đúng cách. / JPA: entity relationships, cascade, orphanRemoval and pagination done right. | spring | jpa,hibernate,cascade,orphanremoval,pagination,pageable,spring10 | qa | Database và JPA
### Tiếng Việt

**Trả lời ngắn:** Cần nắm bốn ý: (1) **phía sở hữu (owning side)** của quan hệ là phía có **khóa ngoại**; `mappedBy` đặt ở phía còn lại. (2) **`cascade`** lan truyền thao tác (persist, merge, remove...) từ cha sang con; **`orphanRemoval`** xóa con khi bị gỡ khỏi tập của cha. (3) Mặc định **`@ManyToOne/@OneToOne` là EAGER, `@OneToMany/@ManyToMany` là LAZY**. (4) Phân trang có bẫy khi kết hợp **fetch join với collection**. Nội dung theo tài liệu JPA/Hibernate, chưa chạy trong môi trường này.

**1. Quan hệ và phía sở hữu**

```java
@Entity class Order {
    @Id @GeneratedValue Long id;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    List<OrderLine> lines = new ArrayList<>();

    void addLine(OrderLine l) { lines.add(l); l.setOrder(this); }      // luôn đồng bộ hai phía
    void removeLine(OrderLine l) { lines.remove(l); l.setOrder(null); }
}
@Entity class OrderLine {
    @Id @GeneratedValue Long id;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "order_id")
    Order order;                                                         // phía sở hữu, giữ khóa ngoại
}
```

- Chỉ phía **sở hữu** (`@JoinColumn`) quyết định ghi khóa ngoại xuống DB. Nếu chỉ thêm vào `order.lines` mà quên `l.setOrder(order)` thì khóa ngoại có thể là NULL. Vì vậy viết **hàm tiện ích đồng bộ hai phía**.
- `@OneToMany` **một chiều** không có `mappedBy` sẽ sinh thêm bảng nối hoặc câu lệnh phụ; nên ưu tiên hai chiều có `mappedBy`, hoặc chỉ giữ phía `@ManyToOne`.
- Đặt **`fetch = LAZY` cho `@ManyToOne`** để tránh nạp dư và N+1 ([N+1](#jpa-16) · [Lazy/eager](#jpa-17)).
- Bidirectional gây **đệ quy vô hạn** khi `toString`, `equals/hashCode` hoặc serialize JSON: tránh đưa quan hệ vào chúng, và trả **DTO** thay vì entity.

**2. Cascade và orphanRemoval**

- `CascadeType`: `PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, `DETACH`, `ALL`. Dùng cho quan hệ **cha sở hữu vòng đời con** (đơn hàng và dòng hàng, **composition**).
- **`orphanRemoval = true`**: khi dòng hàng bị gỡ khỏi `order.lines` thì Hibernate **xóa nó khỏi DB** khi flush; khác với `REMOVE`, vốn chỉ chạy khi **xóa cha**.
- **Không cascade `REMOVE`/`ALL` trên `@ManyToMany` hoặc trên quan hệ tới thực thể dùng chung** (ví dụ `Order` tới `Customer`): xóa một bên sẽ xóa luôn thực thể mà bên khác còn dùng.
- Cascade chạy theo trạng thái entity ([Entity states](#jpa-18)); cascade `MERGE` trên cả đồ thị lớn có thể nạp và so sánh rất nhiều.

**3. Phân trang với Spring Data**

```java
Page<Order> p = repo.findByStatus(OPEN, PageRequest.of(0, 20, Sort.by("createdAt").descending().and(Sort.by("id"))));
```

- **`Page`** chạy thêm câu **`count(*)`** để biết tổng; **`Slice`** chỉ lấy `size + 1` dòng để biết còn trang sau (rẻ hơn khi không cần tổng).
- **Luôn sắp xếp theo khóa ổn định** (thêm `id` làm tiêu chí cuối); nếu không, các trang có thể **trùng hoặc sót dòng**.
- **Offset sâu chậm** (`OFFSET 1000000` phải bỏ qua từng dòng). Với dữ liệu lớn dùng **keyset/seek pagination** (`WHERE (created_at, id) < (?, ?) ORDER BY ... LIMIT n`) ([Tải hàng loạt](#db-load-thousands-rows) · [Tối ưu SQL](#db-query-optimization)).
- **Bẫy lớn: `JOIN FETCH` một collection kèm `Pageable`.** Hibernate không thể `LIMIT` trên kết quả đã nhân dòng nên cảnh báo `HHH000104` ("firstResult/maxResults specified with collection fetch; applying in memory") và **phân trang trong bộ nhớ** sau khi nạp toàn bộ. Cách sửa: **hai truy vấn** (trang các `id` của cha rồi nạp con theo `id IN (...)`), hoặc `@BatchSize`/`default_batch_fetch_size`, hoặc trả **DTO projection**.
- Truy vấn count cho truy vấn phức tạp: cung cấp `countQuery` riêng để khỏi đếm cả join không cần thiết.

**4. Câu trả lời tốt**

"Phía có khóa ngoại là phía sở hữu, mình luôn đồng bộ hai phía bằng hàm tiện ích và để `@ManyToOne` là LAZY. Cascade chỉ dùng khi cha sở hữu vòng đời con, kèm `orphanRemoval` nếu muốn xóa con khi gỡ khỏi tập; không cascade xóa trên thực thể dùng chung. Phân trang thì sắp xếp ổn định, dùng `Slice` hoặc keyset khi dữ liệu lớn, và không `JOIN FETCH` collection cùng `Pageable`."

### English

**Short answer:** Four points: (1) the **owning side** of a relationship is the side with the **foreign key**; `mappedBy` goes on the other side. (2) **`cascade`** propagates operations (persist, merge, remove...) from parent to child; **`orphanRemoval`** deletes a child when it is removed from the parent's collection. (3) By default **`@ManyToOne/@OneToOne` are EAGER and `@OneToMany/@ManyToMany` are LAZY**. (4) Pagination has a trap when combined with a **fetch join on a collection**. Content follows the JPA/Hibernate documentation and was not run in this environment.

**1. Relationships and the owning side**

```java
@Entity class Order {
    @Id @GeneratedValue Long id;
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    List<OrderLine> lines = new ArrayList<>();

    void addLine(OrderLine l) { lines.add(l); l.setOrder(this); }      // always sync both sides
    void removeLine(OrderLine l) { lines.remove(l); l.setOrder(null); }
}
@Entity class OrderLine {
    @Id @GeneratedValue Long id;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "order_id")
    Order order;                                                         // owning side, holds the foreign key
}
```

- Only the **owning** side (`@JoinColumn`) decides what foreign key is written. If you add to `order.lines` but forget `l.setOrder(order)`, the foreign key may be NULL. So write **helper methods that sync both sides**.
- A **unidirectional** `@OneToMany` without `mappedBy` creates an extra join table or extra statements; prefer bidirectional with `mappedBy`, or keep only the `@ManyToOne` side.
- Make **`@ManyToOne` `fetch = LAZY`** to avoid over-fetching and N+1 ([N+1](#jpa-16) · [Lazy/eager](#jpa-17)).
- Bidirectional links cause **infinite recursion** in `toString`, `equals/hashCode` or JSON serialisation: keep relations out of them and return **DTOs** instead of entities.

**2. Cascade and orphanRemoval**

- `CascadeType`: `PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, `DETACH`, `ALL`. Use it where the **parent owns the child's lifecycle** (an order and its lines, **composition**).
- **`orphanRemoval = true`**: when a line is removed from `order.lines`, Hibernate **deletes it from the DB** on flush; unlike `REMOVE`, which only fires when the **parent is deleted**.
- **Do not cascade `REMOVE`/`ALL` on `@ManyToMany` or on relations to shared entities** (for example `Order` to `Customer`): deleting one side would delete an entity others still use.
- Cascade follows entity state ([Entity states](#jpa-18)); cascading `MERGE` over a large graph can load and compare a lot of data.

**3. Pagination with Spring Data**

```java
Page<Order> p = repo.findByStatus(OPEN, PageRequest.of(0, 20, Sort.by("createdAt").descending().and(Sort.by("id"))));
```

- **`Page`** runs an extra **`count(*)`** to know the total; **`Slice`** fetches `size + 1` rows just to know whether a next page exists (cheaper when the total is not needed).
- **Always sort by a stable key** (add `id` as the final criterion); otherwise pages can **repeat or skip rows**.
- **Deep offsets are slow** (`OFFSET 1000000` must skip row by row). For big data use **keyset/seek pagination** (`WHERE (created_at, id) < (?, ?) ORDER BY ... LIMIT n`) ([Bulk loading](#db-load-thousands-rows) · [SQL optimisation](#db-query-optimization)).
- **The big trap: `JOIN FETCH` of a collection together with `Pageable`.** Hibernate cannot `LIMIT` a row-multiplied result, so it warns `HHH000104` ("firstResult/maxResults specified with collection fetch; applying in memory") and **paginates in memory** after loading everything. Fixes: **two queries** (page the parent `id`s, then load children with `id IN (...)`), or `@BatchSize`/`default_batch_fetch_size`, or return a **DTO projection**.
- For complex queries supply a separate `countQuery` so the count does not include unneeded joins.

**4. A good answer**

"The side with the foreign key owns the relationship; I sync both sides with helper methods and keep `@ManyToOne` LAZY. I use cascade only when the parent owns the child's lifecycle, with `orphanRemoval` if removing from the collection should delete the child, and never cascade deletes onto shared entities. For pagination I sort stably, use `Slice` or keyset for large data, and never `JOIN FETCH` a collection with `Pageable`."

@@@ sp-actuator-production | Spring Boot sẵn sàng cho production cần gì: Actuator, health probe, metrics, logging, connection pool? / What makes a Spring Boot app production-ready: Actuator, health probes, metrics, logging, connection pool? | spring | actuator,micrometer,logging,health,hikari,monitoring,spring10 | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** "Sẵn sàng production" nghĩa là bạn **nhìn thấy** và **điều khiển** được ứng dụng khi nó chạy thật: **Actuator** (health, metrics, thông tin), **health probe** cho Kubernetes, **metrics** qua Micrometer tới Prometheus/Grafana, **log có cấu trúc kèm correlation id**, và **cấu hình pool/timeout** có chủ đích. Đây là phương pháp theo tài liệu Spring Boot, chưa chạy trong môi trường này.

**1. Actuator**

- Thêm `spring-boot-starter-actuator`. Qua web mặc định chỉ lộ **`/actuator/health`**; muốn thêm phải bật rõ: `management.endpoints.web.exposure.include=health,info,metrics,prometheus`.
- **Bảo mật Actuator:** các endpoint như `heapdump`, `threaddump`, `env`, `loggers` chứa thông tin nhạy cảm hoặc cho đổi hành vi; **không lộ ra Internet**. Dùng `management.server.port` riêng (mạng nội bộ), kèm Spring Security chỉ cho vai trò vận hành, và chỉ bật những gì cần.
- Endpoint hữu ích: `health`, `metrics`, `prometheus`, `loggers` (đổi mức log lúc chạy, không cần restart), `threaddump`, `heapdump`, `startup` ([Khởi động chậm](#sp-startup-slow-diagnose)), `conditions` (xem auto-config, [Auto-configuration](#spring-5)).

**2. Health và probe cho Kubernetes**

- **Liveness** ("tiến trình có cần restart không?") và **readiness** ("có nhận traffic được chưa?"): `/actuator/health/liveness` và `/actuator/health/readiness`. Spring Boot bật chúng khi chạy trên Kubernetes, hoặc ép bằng `management.endpoint.health.probes.enabled=true`.
- **Đừng để liveness phụ thuộc vào DB hay dịch vụ ngoài**: DB chậm sẽ khiến Kubernetes **restart hàng loạt pod** và làm sự cố tệ hơn. Readiness mới là nơi phản ánh phụ thuộc cần thiết để phục vụ.
- Readiness chuyển sang "sẵn sàng" sau khi khởi động xong và về "không nhận traffic" khi tắt êm (`server.shutdown=graceful`) để không cắt request đang chạy.

**3. Metrics**

- **Micrometer** là lớp trừu tượng; thêm `micrometer-registry-prometheus` để lộ `/actuator/prometheus`. Có sẵn metric JVM (heap, GC, thread), HTTP server (`http.server.requests` có phân vị), **HikariCP** (`hikaricp.connections.active/pending/timeout`), cache, Kafka client.
- Tự đo nghiệp vụ bằng `Counter`, `Timer` (ví dụ số thanh toán thất bại). **Cảnh báo theo p99, độ bão hòa (pool, queue, heap) và tỷ lệ lỗi**, không chỉ "dịch vụ còn sống" ([Latency vọt lên](#prod-latency-spikes) · [Chậm dần sau deploy](#prod-slow-after-deploy)).

**4. Logging**

- Log **có cấu trúc (JSON)** để máy tìm kiếm được; Spring Boot hỗ trợ định dạng có cấu trúc sẵn ở các bản gần đây (kiểm tra bản bạn dùng). Gắn **correlation/trace id** vào MDC để lần theo một request qua nhiều service ([Tracing](#prod-distributed-tracing)); nhớ MDC là ThreadLocal nên **không tự sang thread khác** ([ThreadLocal](#jc-threadlocal-leak)).
- Mức log hợp lý (INFO ở production), **không log dữ liệu nhạy cảm** (mật khẩu, token, PII) ([PII](#sec-gdpr-pii)). Dùng `loggers` endpoint để bật DEBUG tạm thời cho một package.

**5. Connection pool và timeout**

- HikariCP là mặc định. Đặt `maximum-pool-size` theo **đo đạc** và giới hạn của DB (nhiều pod nhân lên số kết nối; cân nhắc PgBouncer, [PgBouncer](#pg-pooling)), `connection-timeout` ngắn hơn mặc định để lỗi nhanh, và **giữ transaction ngắn** (không gọi HTTP bên trong transaction).
- Đặt **timeout cho mọi lời gọi ra ngoài** (HTTP client, Redis, DB), kèm circuit breaker ([Circuit breaker](#prod-circuit-breaker)).

**6. Còn lại của "production-ready"**

Cache đúng chỗ ([Cache với Spring và Redis](#cache-spring-redis)), cấu hình tách khỏi mã (profile, biến môi trường, secret không nằm trong repo; [Profiles](#sp-profiles)), graceful shutdown, giới hạn tài nguyên container, và quy trình điều tra khi có sự cố ([Ứng dụng chậm](#sp-slow-app) · [10 phút đầu](#troubleshoot-10min)).

**7. Câu trả lời tốt**

"Mình bật Actuator nhưng chỉ lộ cổng quản trị nội bộ; liveness và readiness tách bạch, liveness không phụ thuộc DB. Metrics qua Micrometer tới Prometheus với cảnh báo p99 và độ bão hòa pool; log JSON có correlation id; pool và timeout đặt theo đo đạc."

### English

**Short answer:** "Production-ready" means you can **see** and **control** the application while it runs for real: **Actuator** (health, metrics, info), **health probes** for Kubernetes, **metrics** via Micrometer to Prometheus/Grafana, **structured logs with a correlation id**, and deliberately configured **pools and timeouts**. This follows the Spring Boot documentation and was not run in this environment.

**1. Actuator**

- Add `spring-boot-starter-actuator`. Over the web only **`/actuator/health`** is exposed by default; expose more explicitly: `management.endpoints.web.exposure.include=health,info,metrics,prometheus`.
- **Secure Actuator:** endpoints such as `heapdump`, `threaddump`, `env`, `loggers` hold sensitive data or can change behaviour; **never expose them to the Internet**. Use a separate `management.server.port` (internal network), Spring Security restricting them to operators, and enable only what you need.
- Useful endpoints: `health`, `metrics`, `prometheus`, `loggers` (change log level at runtime without restart), `threaddump`, `heapdump`, `startup` ([Slow startup](#sp-startup-slow-diagnose)), `conditions` (see auto-configuration, [Auto-configuration](#spring-5)).

**2. Health and Kubernetes probes**

- **Liveness** ("should the process be restarted?") and **readiness** ("can it take traffic yet?"): `/actuator/health/liveness` and `/actuator/health/readiness`. Spring Boot enables them when running on Kubernetes, or force with `management.endpoint.health.probes.enabled=true`.
- **Do not make liveness depend on the DB or external services**: a slow DB would make Kubernetes **restart pods en masse** and worsen the incident. Readiness is the place to reflect dependencies needed to serve.
- Readiness turns "ready" after startup completes and "refusing traffic" on graceful shutdown (`server.shutdown=graceful`) so in-flight requests are not cut off.

**3. Metrics**

- **Micrometer** is the abstraction; add `micrometer-registry-prometheus` to expose `/actuator/prometheus`. Built-in metrics cover the JVM (heap, GC, threads), HTTP server (`http.server.requests` with percentiles), **HikariCP** (`hikaricp.connections.active/pending/timeout`), caches and Kafka clients.
- Add business metrics with `Counter` and `Timer` (for example failed payments). **Alert on p99, saturation (pools, queues, heap) and error rate**, not just "the service is up" ([Latency spikes](#prod-latency-spikes) · [Slow after deploy](#prod-slow-after-deploy)).

**4. Logging**

- Use **structured (JSON) logs** so machines can search them; recent Spring Boot versions support structured formats out of the box (check your version). Put a **correlation/trace id** in MDC to follow a request across services ([Tracing](#prod-distributed-tracing)); remember MDC is a ThreadLocal so it **does not cross threads automatically** ([ThreadLocal](#jc-threadlocal-leak)).
- Sensible levels (INFO in production), and **never log sensitive data** (passwords, tokens, PII) ([PII](#sec-gdpr-pii)). Use the `loggers` endpoint to raise a package to DEBUG temporarily.

**5. Connection pool and timeouts**

- HikariCP is the default. Set `maximum-pool-size` from **measurement** and the DB's limits (many pods multiply connections; consider PgBouncer, [PgBouncer](#pg-pooling)), a `connection-timeout` shorter than the default so failures are quick, and **keep transactions short** (no HTTP calls inside a transaction).
- Set **timeouts on every outbound call** (HTTP client, Redis, DB), plus a circuit breaker ([Circuit breaker](#prod-circuit-breaker)).

**6. The rest of "production-ready"**

Caching in the right places ([Caching with Spring and Redis](#cache-spring-redis)), configuration kept out of code (profiles, environment variables, secrets not in the repo; [Profiles](#sp-profiles)), graceful shutdown, container resource limits, and a process for investigating incidents ([Slow application](#sp-slow-app) · [First 10 minutes](#troubleshoot-10min)).

**7. A good answer**

"I enable Actuator but expose management only on an internal port; liveness and readiness are separate and liveness does not depend on the DB. Metrics go through Micrometer to Prometheus with p99 and pool-saturation alerts; logs are JSON with a correlation id; pools and timeouts are set from measurements."

@@@ co-spring-roadmap-10 | Lộ trình 10 bước ôn Spring Boot cho phỏng vấn Backend | company | spring,roadmap,backend | guide
Bài đăng chia sẻ một **lộ trình 10 bước, 4 tuần** để ôn Spring Boot (nguồn là một bài đăng; bản PDF hỏi đáp đi kèm không có trong tay nên không được phân tích). Nhắc chính của bài: **đừng học thuộc annotation**, hãy hiểu **bên trong nó làm gì, khi nào dùng, và lỗi gì có thể xảy ra ở ứng dụng thật**. KB đã có phần lớn các chủ đề; các mục dưới đây trỏ tới bài tương ứng, và 3 bài mới (BeanFactory/ApplicationContext, quan hệ JPA và phân trang, Actuator/production) lấp ba chỗ còn thiếu. Nội dung Spring/JPA theo tài liệu, **chưa chạy** trong môi trường này.

### Tuần 1: nền tảng (bước 1–3)

- [ ] **1. Spring Core, IoC:** [IoC và DI](#spring-1) · [Vòng đời bean và scope](#spring-2) · [Các scope](#sp-scopes) · [BeanFactory và ApplicationContext](#sp-beanfactory-vs-context)
- [ ] **2. Bean và cấu hình:** [@Component, @Service, @Repository, @Controller](#sp-stereotypes) · [@Primary, @Qualifier, @Conditional, vòng tròn phụ thuộc](#sp-primary-qualifier-conditional-circular)
- [ ] **3. Spring Boot cơ bản:** [Auto-configuration](#spring-5) · [Khởi động thế nào](#sp-boot-startup) · [Profiles](#sp-profiles) · [Chạy không cần @SpringBootApplication](#sp-without-sba) · [Boot 2/3/4](#sn-versions)

### Tuần 2: API và dữ liệu (bước 4–6)

- [ ] **4. REST API:** [DispatcherServlet và luồng MVC](#sp-dispatcher) · [@RequestParam và @PathVariable](#sp-param-path) · [Thiết kế và version API](#spring-8) · [POST có validation, trả 201](#sp-post-user-validation-tests) · [REST maturity, OpenAPI](#api-rest-maturity-openapi)
- [ ] **5. Xử lý exception:** [@RestControllerAdvice và ProblemDetail](#sp-global-exception-handling) · [Checked vs unchecked](#java-core-6) · [401 hay 403](#sp-security-401-403)
- [ ] **6. Spring Data JPA và Hibernate:** [Quan hệ, cascade, phân trang](#jpa-relationships-cascade-pagination) · [Lazy và eager](#jpa-17) · [N+1](#jpa-16) · [Entity states và cache](#jpa-18) · [Batch insert/update](#jpa-19) · [LazyInitializationException ở prod](#jpa-lazy-prod-only)

### Tuần 3: giao dịch và bảo mật (bước 7–8)

- [ ] **7. Transaction:** [@Transactional hoạt động thế nào](#spring-3) · [Propagation](#spring-4) · [Ranh giới, readOnly, timeout](#sp-tx-boundaries) · [Self-invocation](#sp-tx-self-invocation) · [Isolation](#pg-isolation) · [Lost update](#jpa-lost-update) · [Optimistic và pessimistic](#database-14)
- [ ] **8. Spring Security:** [Filter chain và xác thực](#sp-security-architecture) · [Cách xử lý một request](#spring-7) · [Tạo và kiểm tra JWT](#sec-jwt-create) · [OAuth, token hết hạn, thu hồi](#sec-token-lifecycle) · [JWT](#sec-jwt)

### Tuần 4: kiểm thử và production (bước 9–10) cộng kịch bản thực tế

- [ ] **9. Testing:** [Test một service Spring Boot](#spring-10) · [JUnit 5](#test-junit5) · [Test pyramid, TDD/BDD](#eng-testing) · [Endpoint POST và test MockMvc](#sp-post-user-validation-tests)
- [ ] **10. Production:** [Actuator, probe, metrics, logging, pool](#sp-actuator-production) · [Cache với Spring và Redis](#cache-spring-redis) · [Ứng dụng chậm](#sp-slow-app) · [Khởi động chậm](#sp-startup-slow-diagnose) · [@Async và exception](#sp-async-exceptions)
- [ ] **Kịch bản thực tế:** [20 câu Java Backend kiểu production](#co-java-p20) · [Latency vọt lên](#prod-latency-spikes) · [Chậm dần sau deploy](#prod-slow-after-deploy)

### Ghi chú

- Với mỗi mục, tự trả lời ba câu: **bên trong nó làm gì? khi nào dùng, khi nào không? lỗi gì xảy ra ở ứng dụng thật?** Đó là cách các bài trong KB được viết.
- Bản PDF hỏi đáp trong bài đăng yêu cầu bình luận để nhận và **không được thu thập ở đây**; các câu trả lời trong KB do mình biên soạn.
