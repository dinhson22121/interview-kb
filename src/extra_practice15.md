@@@ ai-semantic-vs-keyword | Semantic search khác keyword search thế nào? Khi nào dùng hybrid search? / How does semantic search differ from keyword search, and when do you use hybrid search? | ai | semantic-search,keyword-search,bm25,embedding,hybrid,rag,practice15 | qa | RAG & vector search
### Tiếng Việt

**Trả lời ngắn:** **Keyword search** (từ khóa, ví dụ BM25, `LIKE`, full-text) tìm theo **từ có xuất hiện đúng trong văn bản**. **Semantic search** biến câu hỏi và tài liệu thành **vector embedding** rồi tìm theo **độ gần về nghĩa**, nên "xe hơi" khớp được với "ô tô". Keyword mạnh ở **thuật ngữ chính xác** (mã lỗi, tên riêng, số hiệu); semantic mạnh ở **đồng nghĩa và diễn đạt khác**. Trong thực tế, hệ thống RAG tốt thường dùng **hybrid search** (kết hợp cả hai) rồi **rerank**.

**1. Cách hoạt động**

| | Keyword (BM25 / full-text) | Semantic (vector) |
|---|---|---|
| Biểu diễn | Chỉ mục ngược (inverted index): từ → danh sách tài liệu | Vector (hàng trăm tới hàng nghìn chiều) từ embedding model |
| Điểm số | Tần suất từ (TF), độ hiếm của từ (IDF), độ dài tài liệu | Khoảng cách/độ tương đồng cosine giữa vector truy vấn và vector tài liệu |
| Công cụ | Elasticsearch/OpenSearch, PostgreSQL full-text, Lucene | pgvector, Qdrant, Milvus, Pinecone, OpenSearch k-NN |
| Chỉ mục gần đúng | Không cần | **ANN** như HNSW, IVF (đánh đổi một chút độ chính xác lấy tốc độ) |

**2. Ví dụ so sánh**

- Truy vấn: **"làm sao hoàn tiền cho khách"**. Tài liệu viết: "quy trình **refund** đơn hàng". Keyword **không khớp** (khác từ), semantic **khớp** vì cùng nghĩa.
- Truy vấn: **"lỗi ERR_4027"**. Semantic có thể trả về các tài liệu "lỗi thanh toán" chung chung, còn keyword tìm đúng tài liệu chứa **mã `ERR_4027`**.
- Truy vấn tên người, mã sản phẩm, số điều khoản pháp lý: keyword thường tốt hơn.

**3. Điểm yếu của mỗi loại**

- **Keyword:** không hiểu đồng nghĩa, lỗi chính tả, khác ngôn ngữ; nhạy với cách viết. Có thể cải thiện bằng stemming, từ đồng nghĩa, nhưng tốn công.
- **Semantic:** có thể trả về kết quả "gần nghĩa nhưng sai chi tiết" (ví dụ nhầm "Điều 12" với "Điều 21"); kém với **thuật ngữ hiếm/mã**; phụ thuộc chất lượng embedding model và **cách chia đoạn (chunking)**; khó giải thích vì sao khớp; chi phí tính embedding và lưu vector.

**4. Hybrid search**

Chạy **cả hai** truy vấn rồi **hợp nhất** danh sách kết quả:

- **Reciprocal Rank Fusion (RRF):** điểm = tổng `1 / (k + hạng)` của tài liệu trong từng danh sách; không cần chuẩn hóa điểm giữa hai hệ thống khác thang đo (thường `k = 60`).
- Hoặc cộng điểm có trọng số sau khi chuẩn hóa.
- Sau đó dùng **reranker** (cross-encoder) chấm lại top 20-50 kết quả để chọn top 3-5 đưa vào prompt. Reranker chính xác hơn nhưng chậm, nên chỉ chạy trên tập nhỏ.

**5. Gắn với RAG và Spring Boot**

Chất lượng RAG phụ thuộc **retrieval** trước rồi mới tới LLM: nếu truy xuất sai đoạn thì LLM trả lời sai dù mạnh đến đâu. Với PostgreSQL có thể kết hợp **`tsvector` full-text** và **pgvector** trong cùng một DB để làm hybrid. Thêm **lọc theo metadata** (tenant, quyền truy cập, ngày) để bảo mật và tăng độ chính xác. Xem [RAG pipeline hoàn chỉnh](#ai-rag) · [Embedding và vector DB](#ai-embeddings) · [Vector search với PostgreSQL](#pgvector) · [Tích hợp LLM vào Spring Boot](#ai-spring-ai).

**6. Cách chọn nhanh**

- Dữ liệu có nhiều **mã, tên riêng, thuật ngữ cố định**, cần chính xác tuyệt đối → keyword (hoặc hybrid).
- Người dùng hỏi **bằng ngôn ngữ tự nhiên**, tài liệu diễn đạt đa dạng → semantic.
- Không chắc, hoặc là hệ thống hỏi đáp doanh nghiệp → **hybrid + rerank**, đo bằng bộ câu hỏi mẫu (recall@k, MRR).

### English

**Short answer:** **Keyword search** (BM25, `LIKE`, full-text) finds documents by **words that literally appear**. **Semantic search** turns the query and documents into **vector embeddings** and searches by **closeness of meaning**, so "car" can match "automobile". Keyword is strong on **exact terms** (error codes, proper names, identifiers); semantic is strong on **synonyms and different phrasing**. In practice a good RAG system often uses **hybrid search** (both combined) followed by **reranking**.

**1. How each works**

| | Keyword (BM25 / full-text) | Semantic (vector) |
|---|---|---|
| Representation | Inverted index: term → list of documents | Vectors (hundreds to thousands of dimensions) from an embedding model |
| Scoring | Term frequency (TF), term rarity (IDF), document length | Cosine similarity/distance between query vector and document vectors |
| Tools | Elasticsearch/OpenSearch, PostgreSQL full-text, Lucene | pgvector, Qdrant, Milvus, Pinecone, OpenSearch k-NN |
| Approximate index | Not needed | **ANN** such as HNSW, IVF (trade a little accuracy for speed) |

**2. Comparison examples**

- Query: **"how do I give a customer their money back"**. The document says "order **refund** procedure". Keyword **misses** (different words); semantic **matches** because the meaning is the same.
- Query: **"error ERR_4027"**. Semantic may return generic "payment error" documents, while keyword finds the one containing the exact **code `ERR_4027`**.
- Queries with names, product codes, legal clause numbers: keyword is often better.

**3. Weaknesses of each**

- **Keyword:** does not understand synonyms, typos or other languages; sensitive to wording. Stemming and synonym lists help but take effort.
- **Semantic:** can return "close in meaning but wrong in detail" (e.g. confusing "Article 12" with "Article 21"); weak on **rare terms/codes**; depends on embedding model quality and **chunking**; hard to explain why something matched; costs for computing embeddings and storing vectors.

**4. Hybrid search**

Run **both** queries and **merge** the result lists:

- **Reciprocal Rank Fusion (RRF):** score = sum of `1 / (k + rank)` for a document across the lists; no need to normalise scores between systems with different scales (commonly `k = 60`).
- Or a weighted sum after normalisation.
- Then a **reranker** (cross-encoder) rescoring the top 20-50 to pick the top 3-5 for the prompt. A reranker is more accurate but slower, so run it only on a small set.

**5. Link to RAG and Spring Boot**

RAG quality depends on **retrieval** first and the LLM second: if the wrong passage is retrieved, even a strong LLM answers wrongly. With PostgreSQL you can combine **`tsvector` full-text** and **pgvector** in one DB for hybrid search. Add **metadata filters** (tenant, access rights, date) for security and precision. See [Complete RAG pipeline](#ai-rag) · [Embeddings and vector DBs](#ai-embeddings) · [Vector search with PostgreSQL](#pgvector) · [Integrating an LLM into Spring Boot](#ai-spring-ai).

**6. Quick way to choose**

- Data full of **codes, proper names, fixed terminology**, needs exact matches → keyword (or hybrid).
- Users ask in **natural language** and documents are phrased in many ways → semantic.
- Unsure, or an enterprise Q&A system → **hybrid + rerank**, evaluated on a sample question set (recall@k, MRR).

@@@ sec-microservice-comms | Thiết kế giao tiếp an toàn giữa các microservice: mTLS, token, phân quyền và bí mật. / Designing secure communication between microservices: mTLS, tokens, authorization and secrets. | security | microservices,mtls,jwt,service-to-service,zero-trust,practice15 | qa | Infrastructure security
### Tiếng Việt

**Trả lời ngắn:** Áp dụng **phòng thủ nhiều lớp** và nguyên tắc **Zero Trust** (không tin ai chỉ vì "ở trong mạng nội bộ"). Bốn lớp chính: (1) **mã hóa và xác thực dịch vụ** bằng **mTLS**; (2) **xác thực người dùng/ngữ cảnh** bằng **JWT** truyền xuyên các service; (3) **phân quyền** ở từng service (không chỉ ở gateway); (4) **quản lý bí mật** và **cô lập mạng**. Kèm theo là **ghi log kiểm toán** và **giới hạn tốc độ**.

**1. Mô hình tổng thể**

```
Internet -> API Gateway (TLS, xác thực, rate limit)
              | JWT / header đã xác thực
              v
   Service A --(mTLS + JWT)--> Service B --(mTLS)--> Service C
        |                           |
   NetworkPolicy: chỉ A được gọi B, B được gọi C
   Secrets: Vault / KMS / K8s Secret mã hóa, xoay vòng
```

**2. mTLS: dịch vụ chứng minh danh tính cho nhau**

- TLS thường chỉ client xác minh server. **mTLS** thì **cả hai bên** trình chứng chỉ, nên service B biết chắc "người gọi là service A" và đường truyền **được mã hóa**.
- Cách triển khai dễ nhất: **service mesh** (Istio, Linkerd) cấp và **xoay vòng chứng chỉ tự động** qua sidecar, không cần sửa code. Cách khác: tự quản PKI (cert-manager, SPIFFE/SPIRE) và cấu hình trong Spring Boot (SSL bundles).
- Xem [mTLS](#sec-mtls) · [Zero Trust](#sec-zero-trust).

**3. Danh tính người dùng: JWT truyền xuyên service**

- Gateway xác thực người dùng rồi **chuyển tiếp JWT** (hoặc đổi sang token nội bộ có phạm vi hẹp). Mỗi service **kiểm tra chữ ký, `exp`, `iss`, `aud`** bằng khóa công khai (JWKS), không tin header do client tự điền.
- Kiểu **forward auth**: auth service kiểm token rồi gắn header `X-` cho các service sau; **chỉ an toàn nếu** mạng nội bộ ngăn client giả mạo header (gateway phải **xóa** header `X-` do bên ngoài gửi vào) và có mTLS để chỉ gateway/mesh gọi được service.
- Gọi **service-to-service không có người dùng** (job nền): dùng **OAuth2 Client Credentials** để lấy token cho chính service, với scope tối thiểu. Xem [OAuth 2.0](#sec-oauth) · [JWT và thu hồi](#sec-jwt) · [Vòng đời token](#sec-token-lifecycle).
- Token nên **ngắn hạn**; không đưa dữ liệu nhạy cảm vào payload JWT (nó chỉ được mã hóa Base64, không bí mật).

**4. Phân quyền ở từng service**

- **Không chỉ dựa vào gateway.** Mỗi service kiểm tra quyền cho dữ liệu của mình (`@PreAuthorize`, kiểm tra **quyền sở hữu dữ liệu**), vì một service bị chiếm hoặc gọi vòng qua gateway sẽ vượt qua lớp ngoài cùng.
- Phân quyền giữa các service (service A được gọi endpoint nào của B): scope trong token, hoặc chính sách mesh (`AuthorizationPolicy`). Xem [RBAC và ABAC](#sec-rbac-abac) · [Kiến trúc Spring Security](#sp-security-architecture).

**5. Bí mật, mạng và vận hành**

- **Bí mật** (mật khẩu DB, API key, khóa ký) lưu ở **Vault/KMS/Secrets Manager**, không ở Git hay image; **xoay vòng** định kỳ; cấp quyền tối thiểu cho từng service.
- **Cô lập mạng:** Kubernetes `NetworkPolicy`, subnet/VPC riêng; chỉ gateway lộ ra ngoài; database không mở ra Internet.
- **Giới hạn tốc độ và circuit breaker** giữa các service ([Circuit breaker](#prod-circuit-breaker) · [Rate limiting](#system-design-18)).
- **Log kiểm toán** và **trace** có `traceId` ([Distributed tracing](#prod-distributed-tracing)), không log token hoặc dữ liệu nhạy cảm.
- Quét **lỗ hổng phụ thuộc** (SCA), image sạch, cập nhật bản vá.

**6. Với giao tiếp bất đồng bộ (Kafka)**

Bật **TLS và xác thực (SASL/mTLS)** giữa client và broker, dùng **ACL** theo topic cho từng service (chỉ được đọc/ghi topic của mình), và mã hóa trường nhạy cảm trong payload khi cần.

**7. Cách kể trong phỏng vấn**

"Mình coi mạng nội bộ là không đáng tin. Bên ngoài vào qua gateway lo TLS, xác thực, rate limit. Giữa các service dùng mTLS qua service mesh để xác thực danh tính dịch vụ và mã hóa. Danh tính người dùng đi theo JWT được mỗi service tự kiểm tra, và quyền được kiểm ở từng service. Bí mật nằm trong Vault, mạng được cô lập bằng NetworkPolicy, mọi thứ có log kiểm toán." Nhớ nêu **đánh đổi**: mTLS và mesh thêm độ phức tạp vận hành và độ trễ nhỏ.

### English

**Short answer:** Use **defence in depth** and **Zero Trust** (trust nothing merely because it is "inside the internal network"). Four main layers: (1) **encryption and service authentication** with **mTLS**; (2) **user/context authentication** with a **JWT** propagated across services; (3) **authorization** in every service (not only at the gateway); (4) **secrets management** and **network isolation**. Add **audit logging** and **rate limiting**.

**1. Overall model**

```
Internet -> API Gateway (TLS, authentication, rate limit)
              | JWT / authenticated headers
              v
   Service A --(mTLS + JWT)--> Service B --(mTLS)--> Service C
        |                           |
   NetworkPolicy: only A may call B, only B may call C
   Secrets: Vault / KMS / encrypted K8s Secrets, rotated
```

**2. mTLS: services prove their identity to each other**

- Plain TLS has only the client verify the server. With **mTLS** **both sides** present certificates, so service B knows "the caller really is service A" and the channel is **encrypted**.
- Easiest rollout: a **service mesh** (Istio, Linkerd) issues and **rotates certificates automatically** through sidecars with no code changes. Alternative: run your own PKI (cert-manager, SPIFFE/SPIRE) and configure Spring Boot (SSL bundles).
- See [mTLS](#sec-mtls) · [Zero Trust](#sec-zero-trust).

**3. User identity: a JWT carried across services**

- The gateway authenticates the user, then **forwards the JWT** (or exchanges it for a narrow internal token). Each service **validates the signature, `exp`, `iss`, `aud`** with the public key (JWKS) and never trusts headers filled in by the client.
- **Forward auth** style: an auth service validates the token and sets `X-` headers for downstream services; **it is only safe if** the internal network prevents clients from forging them (the gateway must **strip** externally supplied `X-` headers) and mTLS ensures only the gateway/mesh can call services.
- **Service-to-service calls with no user** (background jobs): use the **OAuth2 Client Credentials** flow to get a token for the service itself, with minimal scopes. See [OAuth 2.0](#sec-oauth) · [JWT and revocation](#sec-jwt) · [Token lifecycle](#sec-token-lifecycle).
- Keep tokens **short-lived**; do not put sensitive data in the JWT payload (it is only Base64-encoded, not secret).

**4. Authorization inside each service**

- **Do not rely on the gateway alone.** Each service checks permissions for its own data (`@PreAuthorize`, **data ownership checks**), because a compromised service or a call that bypasses the gateway gets past the outer layer.
- Authorization between services (which endpoints of B service A may call): scopes in the token, or mesh policy (`AuthorizationPolicy`). See [RBAC and ABAC](#sec-rbac-abac) · [Spring Security architecture](#sp-security-architecture).

**5. Secrets, network and operations**

- **Secrets** (DB passwords, API keys, signing keys) live in **Vault/KMS/Secrets Manager**, not in Git or images; **rotate** them; grant each service minimum rights.
- **Network isolation:** Kubernetes `NetworkPolicy`, separate subnets/VPC; only the gateway is exposed; databases are not open to the Internet.
- **Rate limiting and circuit breakers** between services ([Circuit breaker](#prod-circuit-breaker) · [Rate limiting](#system-design-18)).
- **Audit logs** and **traces** carrying a `traceId` ([Distributed tracing](#prod-distributed-tracing)); never log tokens or sensitive data.
- Scan **dependencies for vulnerabilities** (SCA), use clean images, apply patches.

**6. For asynchronous communication (Kafka)**

Enable **TLS and authentication (SASL/mTLS)** between clients and brokers, use per-topic **ACLs** for each service (read/write only its own topics), and encrypt sensitive payload fields when needed.

**7. How to say it in an interview**

"I treat the internal network as untrusted. External traffic enters through a gateway handling TLS, authentication and rate limiting. Between services I use mTLS through a service mesh for service identity and encryption. User identity travels as a JWT that each service validates itself, and permissions are enforced in each service. Secrets live in Vault, the network is isolated with NetworkPolicy, and everything has audit logs." Mention the **trade-off**: mTLS and a mesh add operational complexity and a little latency.

@@@ co-practice15 | Bộ 15 câu luyện tập (Java, Spring, Kafka/DB, GenAI và RAG) | company | practice,mock-interview,genai,rag,senior | guide
Bộ **15 câu luyện tập** chia 4 vòng, mỗi câu trỏ tới bài trong KB (bài **Mới** là bài viết thêm để lấp chỗ trống). Cách dùng: tự trả lời thành tiếng trong **2-3 phút** (cả tiếng Việt và tiếng Anh), rồi mở bài đối chiếu và ghi lại chỗ còn thiếu. Với câu "How would you...", mở đầu bằng **làm rõ yêu cầu**, sau đó mới nêu thiết kế và đánh đổi.

### Vòng 1: Core Java và Multithreading

- [ ] 1. JVM quản lý bộ nhớ thế nào, nguyên nhân memory leak: [Các vùng nhớ JVM](#jvm-10) · [Tìm memory leak](#jvm-12) · [OutOfMemoryError trên production](#jvm-oom-production)
- [ ] 2. synchronized và ReentrantLock: [synchronized và ReentrantLock khác nhau thế nào](#jc-sync-vs-lock) · [Các cách đảm bảo thread safety](#jc-thread-safety)
- [ ] 3. Gỡ lỗi deadlock trên production: [Deadlock: phòng tránh và chẩn đoán](#concurrency-17) (lấy thread dump bằng `jstack`/`jcmd Thread.print`, tìm "Found one Java-level deadlock")
- [ ] 4. Virtual threads của Java 21 cải thiện khả năng mở rộng thế nào: [Virtual threads hoạt động thế nào, bẫy](#jn-virtual-threads) · [Khi nào dùng virtual threads](#concurrency-16)

### Vòng 2: Spring Boot và Microservices

- [ ] 5. Auto-configuration của Spring Boot bên trong: [Auto-configuration hoạt động thế nào](#spring-5)
- [ ] 6. Xử lý exception tập trung: [@RestControllerAdvice và ProblemDetail](#sp-global-exception-handling)
- [ ] 7. Saga pattern: [Saga pattern](#microservices-3) · [So sánh 2PC, Saga, TCC, Outbox](#dt-compare) · [Outbox](#microservices-4)
- [ ] 8. Thiết kế giao tiếp an toàn giữa các service: **Mới** [mTLS, JWT, phân quyền, bí mật](#sec-microservice-comms)

### Vòng 3: Kafka và Database

- [ ] 9. Partition và consumer group: [Topic, partition, offset, consumer group](#kafka-10) · [Rebalance và consumer lag](#kafka-14)
- [ ] 10. Thứ tự message và sự kiện trùng: [Kafka đảm bảo thứ tự](#kafka-ordering-retry) · [Consumer chết giữa batch, idempotent consumer](#kafka-consumer-crash-idempotent)
- [ ] 11. Tối ưu database cho giao dịch khối lượng lớn: [Bắt đầu từ con số: 1 triệu giao dịch mỗi giờ](#sd-1m-tx-per-hour) · [Tối ưu SQL](#db-query-optimization) · [Optimistic và pessimistic locking](#database-14) · [Điểm nghẽn khi tải tăng](#sd-bottleneck)

### Vòng 4: GenAI và RAG

- [ ] 12. Kiến trúc RAG hoàn chỉnh: [RAG là gì, pipeline hoàn chỉnh](#ai-rag)
- [ ] 13. Semantic search và keyword search: **Mới** [Khác biệt, hybrid search, rerank](#ai-semantic-vs-keyword)
- [ ] 14. Tích hợp embedding model vào Spring Boot: [Tích hợp LLM vào Spring Boot, Spring AI hay LangChain4j](#ai-spring-ai) · [Embedding và vector database](#ai-embeddings) · [Vector search với PostgreSQL](#pgvector)
- [ ] 15. Xây trợ lý AI trả lời từ tài liệu doanh nghiệp: [Thiết kế trợ lý AI hỏi đáp trên tài liệu nội bộ](#ai-sd-assistant) · [Đưa LLM lên production](#ai-production) · [Rủi ro bảo mật của LLM](#ai-security)

### Gợi ý ôn

- Phần lớn câu đã có bài trong KB; các bài đánh dấu **Mới** (ở đây và trong danh sách 44 chủ đề) lấp chỗ còn thiếu. Mục tiêu là **trả lời trôi chảy**, không phải đọc lại.
- Câu GenAI luôn bị hỏi tiếp về **chi phí, độ trễ, độ chính xác (hallucination), bảo mật dữ liệu và quyền truy cập theo người dùng**. Chuẩn bị sẵn một câu cho mỗi ý.
- Tự chấm bằng ba tiêu chí: có nêu **cơ chế**, có **ví dụ hoặc con số**, có **đánh đổi**.
