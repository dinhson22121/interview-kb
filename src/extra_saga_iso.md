@@@ dt-saga-isolation | Saga không có Isolation: các anomaly và cách giảm thiểu (semantic lock, commutative update, pessimistic view...). / Sagas lack isolation: the anomalies and how to mitigate them (semantic lock, commutative updates, pessimistic view...). | messaging | saga,isolation,semantic-lock,distributed-transaction,microservices | qa | Distributed transactions
### Tiếng Việt

**Trả lời ngắn:** Saga chỉ đảm bảo **ACD**: Atomicity (nhờ bước bù trừ), Consistency và Durability. Nó **không có Isolation**, vì mỗi bước là một transaction cục bộ **commit ngay**, nên saga khác (hoặc request thường) có thể thấy dữ liệu trung gian của một saga chưa hoàn tất, và dữ liệu đó có thể bị **bù trừ** sau đó. Saga không "giải quyết" isolation theo kiểu ACID; ta **giảm thiểu bằng các biện pháp ở tầng ứng dụng** (countermeasures) hoặc chọn cơ chế mạnh hơn khi nghiệp vụ không chấp nhận. Nội dung theo mô hình saga trong tài liệu, chưa chạy thử code.

**1. Vì sao mất isolation**

Trong transaction cục bộ, DB giữ khóa tới khi commit. Saga là chuỗi nhiều transaction cục bộ ở nhiều service, mỗi cái commit riêng và **nhả khóa ngay**. Khoảng giữa các bước là lúc dữ liệu "nửa vời" nhìn thấy được. Muốn hoàn tác, saga không rollback mà chạy **transaction bù trừ** (ví dụ hủy đơn, hoàn tiền), nên người khác đã kịp đọc hoặc ghi lên dữ liệu đó. Xem [Saga](#microservices-3) · [So sánh 2PC, Saga, TCC, Outbox](#dt-compare).

**2. Ba anomaly chính**

- **Lost update:** saga A ghi đè thay đổi saga B vừa commit mà không đọc nó. Ví dụ A đặt đơn thành `APPROVED` trong lúc B đang hủy đơn.
- **Dirty read:** saga khác đọc dữ liệu của saga chưa xong. Ví dụ đọc số dư đã bị trừ, rồi saga kia bù trừ trả lại, nên quyết định dựa trên số liệu sai.
- **Non-repeatable (fuzzy) read:** hai lần đọc trong cùng một saga ra hai giá trị khác nhau vì saga khác chen vào giữa.

**3. Các biện pháp giảm thiểu (countermeasures)**

1. **Semantic lock (khóa ngữ nghĩa).** Bước đầu đặt **cờ trạng thái** trên bản ghi, ví dụ `Order.status = PENDING` hoặc `APPROVAL_PENDING`. Saga hoặc request khác gặp cờ này thì **chờ, từ chối, hoặc xử lý riêng**. Cờ được gỡ ở bước cuối hoặc ở bước bù trừ. Phổ biến nhất vì dễ làm. Lưu ý: cần xử lý **deadlock ngữ nghĩa** (hai saga chờ nhau) bằng timeout và chiến lược hủy; không có khóa DB thật nên **không tự hết hạn**, nên có job dọn các cờ bị treo.
2. **Commutative updates (cập nhật giao hoán).** Thiết kế thao tác để **thứ tự không ảnh hưởng kết quả**: `balance = balance + x` thay vì ghi đè `balance = <giá trị tính sẵn>`; bù trừ `credit` cho `debit` cũng giao hoán. Cách này tránh lost update ([Lost update ở mức DB](#jpa-lost-update)).
3. **Pessimistic view (góc nhìn bi quan).** **Sắp xếp lại thứ tự bước** để bước có thể bù trừ chạy **trước**, bước không rollback được (retriable/pivot) chạy **sau cùng**. Nhờ vậy dirty read chỉ xảy ra ở dữ liệu ít rủi ro. Ví dụ trừ tiền (bù trừ được) trước khi gửi email xác nhận (không thu hồi được).
4. **Reread value (đọc lại giá trị).** Trước khi ghi, **đọc lại** và kiểm tra nó chưa đổi từ lần đọc đầu; nếu đã đổi thì hủy hoặc thử lại. Về bản chất là **optimistic locking** ở tầng saga (kèm cột `version`, [Optimistic và pessimistic](#database-14)).
5. **Version file.** Ghi lại các thao tác trên một bản ghi theo **version** rồi xử lý **đúng thứ tự**, biến thao tác không giao hoán thành giao hoán (hữu ích khi bù trừ đến sau một thao tác khác).
6. **By value (theo giá trị rủi ro).** Chọn cơ chế **theo mức rủi ro của từng yêu cầu**: yêu cầu giá trị thấp dùng saga; yêu cầu giá trị cao (số tiền lớn) dùng cơ chế mạnh hơn như khóa chặt hơn hoặc giao dịch phân tán ([2PC](#dt-2pc)).

**4. Ví dụ: đặt hàng**

- `Order` tạo ra ở trạng thái **`PENDING`** (semantic lock): người dùng chưa thể giao hàng hay hủy theo cách khác khi saga còn chạy.
- Kho trừ hàng bằng cập nhật nguyên tử (`stock = stock - n`), tức **giao hoán**.
- Thanh toán là bước có rủi ro nhất: để nó **cuối** các bước có thể bù trừ. Nếu thất bại: hoàn kho, đổi `PENDING` thành `CANCELLED`.
- Cả saga xong mới đổi sang **`CONFIRMED`** và gỡ khóa ngữ nghĩa.
- Màn hình tra cứu hiển thị rõ "đang xử lý" cho đơn `PENDING`, thay vì coi như đơn hoàn chỉnh.

**5. Những thứ đi kèm bắt buộc**

Biện pháp isolation không đủ nếu thiếu: **idempotency** cho mọi bước và bù trừ (message có thể lặp, [Idempotency](#microservices-5)), **Outbox** để ghi DB và phát sự kiện nguyên tử ([Outbox](#microservices-4)), và **bù trừ phải luôn thành công** (retry tới khi xong, hoặc cảnh báo để xử lý tay). Với tiền, thêm [sổ cái bút toán kép](#sd-double-entry) và [đối soát](#fin-reconciliation).

**6. Khi nào KHÔNG dùng saga**

Nếu nghiệp vụ **không chấp nhận trạng thái trung gian** (ví dụ chuyển tiền giữa hai tài khoản phải thấy cùng lúc), hãy giữ dữ liệu trong **cùng một service và một transaction ACID**, tức là xem lại ranh giới service, hoặc dùng [TCC](#dt-tcc) (đặt chỗ ở bước Try nên cũng là một dạng khóa ngữ nghĩa) hoặc 2PC khi chấp nhận đánh đổi về khóa và khả dụng.

**7. Câu trả lời tốt**

"Saga mất Isolation vì mỗi bước commit riêng, nên có lost update, dirty read và non-repeatable read. Mình giảm thiểu bằng semantic lock với trạng thái PENDING, thao tác giao hoán, đặt bước không bù trừ được ở cuối, và reread value với version. Kèm idempotency và outbox. Nếu nghiệp vụ không chấp nhận trạng thái trung gian thì gom vào một service với một transaction, hoặc dùng TCC/2PC."

### English

**Short answer:** A saga guarantees only **ACD**: Atomicity (through compensating steps), Consistency and Durability. It has **no Isolation**, because each step is a local transaction that **commits immediately**, so other sagas (or ordinary requests) can see the intermediate data of an unfinished saga, and that data may later be **compensated**. A saga does not "solve" isolation the ACID way; you **mitigate it with application-level countermeasures**, or choose a stronger mechanism when the business cannot tolerate it. Content follows the saga model in the literature; no code was run.

**1. Why isolation is lost**

In a local transaction the DB holds locks until commit. A saga is a chain of local transactions across services, each committing on its own and **releasing locks immediately**. Between steps, "half-done" data is visible. To undo, a saga does not roll back; it runs **compensating transactions** (cancel the order, refund), so others may already have read or written that data. See [Saga](#microservices-3) · [2PC vs Saga vs TCC vs Outbox](#dt-compare).

**2. The three main anomalies**

- **Lost update:** saga A overwrites a change saga B just committed without reading it. For example A sets the order `APPROVED` while B is cancelling it.
- **Dirty read:** another saga reads data from an unfinished saga. For example it reads a balance already debited, then the other saga compensates and refunds, so the decision was based on wrong data.
- **Non-repeatable (fuzzy) read:** two reads within one saga return different values because another saga slipped in between.

**3. Countermeasures**

1. **Semantic lock.** The first step sets a **status flag** on the record, for example `Order.status = PENDING` or `APPROVAL_PENDING`. Another saga or request that meets the flag **waits, rejects, or handles it specially**. The flag is cleared at the last step or in the compensating step. The most common one because it is easy. Note: handle **semantic deadlocks** (two sagas waiting on each other) with timeouts and an abort strategy; since there is no real DB lock it **does not expire by itself**, so add a job that cleans up stuck flags.
2. **Commutative updates.** Design operations so **order does not change the result**: `balance = balance + x` instead of overwriting `balance = <precomputed>`; compensating a `debit` with a `credit` is commutative. This avoids lost updates ([Lost update at DB level](#jpa-lost-update)).
3. **Pessimistic view.** **Reorder the steps** so compensatable steps run **first** and the non-rollbackable (retriable/pivot) steps run **last**. Dirty reads then only touch low-risk data. For example debit money (compensatable) before sending the confirmation email (irrevocable).
4. **Reread value.** Before writing, **re-read** and verify it has not changed since the first read; if it has, abort or retry. In essence **optimistic locking** at saga level (with a `version` column, [Optimistic vs pessimistic](#database-14)).
5. **Version file.** Record operations on a record by **version** and process them **in the right order**, turning non-commutative operations into commutative ones (useful when a compensation arrives after another operation).
6. **By value.** Choose the mechanism **by the risk of each request**: low-value requests use a saga; high-value ones (large sums) use something stronger such as tighter locking or a distributed transaction ([2PC](#dt-2pc)).

**4. Example: placing an order**

- `Order` is created as **`PENDING`** (semantic lock): while the saga runs, nobody can ship it or cancel it another way.
- Inventory is reduced with an atomic update (`stock = stock - n`), i.e. **commutative**.
- Payment is the riskiest step: put it **last** among the compensatable steps. On failure: restock and change `PENDING` to `CANCELLED`.
- Only when the whole saga finishes does the order become **`CONFIRMED`**, clearing the semantic lock.
- Query screens show "processing" clearly for `PENDING` orders instead of treating them as complete.

**5. What must come with it**

Isolation countermeasures are not enough without: **idempotency** for every step and compensation (messages can repeat, [Idempotency](#microservices-5)), the **Outbox** to write the DB and publish the event atomically ([Outbox](#microservices-4)), and **compensations that always eventually succeed** (retry until done, or alert for manual handling). For money add a [double-entry ledger](#sd-double-entry) and [reconciliation](#fin-reconciliation).

**6. When NOT to use a saga**

If the business **cannot tolerate intermediate states** (for example a transfer between two accounts that must appear atomically), keep the data in **one service and one ACID transaction**, i.e. revisit service boundaries, or use [TCC](#dt-tcc) (the reservation in the Try step is itself a kind of semantic lock) or 2PC when you accept the locking and availability trade-offs.

**7. A good answer**

"A saga loses Isolation because every step commits on its own, giving lost updates, dirty reads and non-repeatable reads. I mitigate with a semantic lock using a PENDING status, commutative operations, putting non-compensatable steps last, and reread-value with versions, together with idempotency and an outbox. If the business cannot accept intermediate states I keep it in one service with one transaction, or use TCC/2PC."
