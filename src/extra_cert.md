@@@ co-anthropic-cert | Lộ trình chứng chỉ Anthropic (CCDV-F, CCAR-F) | company | anthropic,certification,claude,ai,roadmap | guide
Lộ trình ôn chứng chỉ Claude của Anthropic cho dev backend. Thông tin lấy từ tra cứu ngày **2026-12-04**, phần lớn từ trang bên thứ ba; **hãy đối chiếu với exam guide chính thức** trước khi đặt lịch. Kỳ thi **đổi bản vào 7/12/2026**.

### Điều kiện và kỳ thi

- **Chỉ nhân viên của tổ chức trong Claude Partner Network** mới đăng ký thi, cần email công ty của đối tác (email cá nhân không dùng được). Người đang nghỉ việc **chưa thi được**; khóa học và dự án thì làm được ngay. Tham gia mạng lưới là miễn phí với công ty. EPAM, Deloitte, DXC đều đã cam kết số lượng lớn người được cấp chứng chỉ, nên hỏi chương trình này khi phỏng vấn ([EPAM](#co-epam) · [Deloitte](#co-deloitte)).
- **CCDV-F (Developer Foundations), $125:** dành cho dev xây ứng dụng, agent trên Claude API, tool use, MCP. **CCAR-F (Architect Foundations), $125:** thiết kế hệ thống agent production. Hai kỳ thi khác: Associate (CCAO-F, $99) và các bản Professional ($175).
- **Định dạng:** 120 phút, đóng sách, cấm AI, Pearson VUE (online hoặc trung tâm). Điểm đạt **720/1000**. Thi lại: chờ 14 ngày, rồi 30, rồi 90 ngày; tối đa 4 lần trong 12 tháng. Chứng chỉ **hiệu lực 12 tháng**, gia hạn đúng hạn không phải thi lại.
- **Từ 7/12/2026:** CCDV-F lên 70 câu theo tình huống (60 tính điểm). Trọng số cũ (v1.0): Applications and Integration 33,1%, Model Selection and Optimization 16,8%, Agents and Workflows 14,7%, Prompt and Context Engineering 11,0%, Tools and MCPs 10,6%, Security and Safety 8,1%, Claude Code 3,1%, Eval/Testing/Debugging 2,6%. Bản mới: Applications and Integration xuống 20%, Claude Code lên 8%, Eval/Testing/Debugging lên 10% (các trọng số còn lại chưa tìm được). **CCAR-F:** Agentic Architecture 27%, Claude Code 20%, Prompts and Output 20%, Tools and MCP 18%, Context and Reliability 15%.

### Lộ trình 8 tuần (song song với phỏng vấn)

- [ ] **Tuần 1, nền tảng API:** khóa Anthropic Academy "Building with the Claude API" (miễn phí, có chứng nhận hoàn thành, không phải chứng chỉ thi). [LLM hoạt động thế nào](#ai-llm-basics) · [Tích hợp LLM vào Spring Boot](#ai-spring-ai) · [Token và chi phí](#ai-tools-15)
- [ ] **Tuần 2, tool use và agent:** dựng agent nhỏ có 2-3 tool và giới hạn bước. [Tool calling và agent](#ai-tool-calling) · [Workflow và agentic, dừng vòng lặp](#ai-workflow-vs-agentic)
- [ ] **Tuần 3, MCP:** khóa "Introduction to MCP", tự viết một MCP server nhỏ. [MCP là gì](#ai-mcp)
- [ ] **Tuần 4, prompt, ngữ cảnh, RAG:** [RAG](#ai-rag) · [Embedding và vector DB](#ai-embeddings) · [Semantic và keyword search](#ai-semantic-vs-keyword) · [Viết prompt hiệu quả](#ai-tools-14)
- [ ] **Tuần 5, Claude Code và Agent Skills:** khóa "Claude Code in Action" và "Introduction to Agent Skills". [AI coding agent hoạt động thế nào](#ai-dev-agentic-tools) · [Context engineering, CLAUDE.md](#ai-dev-context) · [Subagent và chạy song song](#ai-dev-multi-agent) · [Quy trình làm việc](#ai-dev-workflow)
- [ ] **Tuần 6, đánh giá và bảo mật:** [Đánh giá, test và debug ứng dụng LLM](#ai-eval-testing-debug) · [Bảo mật LLM, prompt injection](#ai-security) · [Đưa lên production](#ai-production)
- [ ] **Tuần 7, mô hình, chi phí, độ tin cậy:** [Chọn mô hình, caching, batch](#ai-model-selection-optimization) · [Ngữ cảnh và độ tin cậy của agent](#ai-agent-context-reliability) · [Thiết kế trợ lý AI nhiều khách hàng](#ai-sd-assistant)
- [ ] **Tuần 8, ôn tổng:** đọc exam guide chính thức bản khớp ngày thi, làm lại các câu mẫu, ôn theo trọng số và những chỗ yếu.

### Dự án nên làm (dùng cả cho phỏng vấn)

- Agent có tool và giới hạn bước, kèm bộ eval nhỏ (nối tuần 2 và 6).
- MCP server tra cứu KB của chính bạn (tuần 3).
- RAG nhỏ trên tài liệu bạn có (tuần 4). Kể lại trong phỏng vấn cùng [Migrate code legacy bằng GenAI](#ai-legacy-migration).

*Ghi chú: tên khóa học và con số lấy từ nguồn công khai bên thứ ba, có thể đã đổi.*

@@@ ai-eval-testing-debug | Đánh giá (eval), test và debug ứng dụng LLM: làm thế nào khi đầu ra không xác định? / Evaluating, testing and debugging LLM applications: what to do when outputs are non-deterministic? | ai | llm,evaluation,testing,debugging,observability,anthropic-cert | qa | Agents & MCP
### Tiếng Việt

**Trả lời ngắn:** Ứng dụng LLM không thể test bằng `assertEquals` trên chuỗi, vì đầu ra **không xác định** và nhiều đáp án đúng. Thay vào đó bạn xây một **bộ đánh giá (eval set)**: tập ví dụ đại diện kèm tiêu chí chấm, chạy lại **mỗi khi đổi prompt, mô hình hoặc công cụ**, và theo dõi điểm theo thời gian, như unit test cho hành vi. Debug dựa vào **log đầy đủ từng bước** (prompt, tool call, kết quả), không đoán. Phần này là kiến thức thiết kế chung, hãy đối chiếu với tài liệu chính thức khi ôn thi.

**1. Bộ eval gồm gì**

- **Ví dụ thực tế**: lấy từ log production (đã ẩn danh) và các ca lỗi đã gặp, không chỉ ca dễ. Có cả **ca biên và ca đối nghịch** (prompt injection, câu hỏi ngoài phạm vi, đầu vào rỗng).
- **Đáp án kỳ vọng hoặc tiêu chí:** đáp án vàng khi có, nếu không thì **rubric** ("có nêu nguồn", "không bịa", "đúng định dạng JSON").
- **Số liệu theo loại việc:** phân loại thì độ chính xác/recall; trích xuất thì khớp trường; RAG thì chất lượng **truy xuất** (đúng tài liệu có nằm trong top-k không) và chất lượng **câu trả lời** (bám nguồn không).

**2. Ba cách chấm**

| Cách | Dùng khi | Lưu ý |
|---|---|---|
| **Code (xác định)** | Đúng/sai rõ ràng: JSON hợp lệ, khớp regex, gọi đúng tool, số khớp | Rẻ, lặp lại được; nên dùng tối đa |
| **LLM-as-judge** | Chất lượng ngôn ngữ, bám nguồn, văn phong | Dùng rubric rõ, cho phép "không biết", **kiểm chứng judge với nhãn của người**, tránh thiên vị |
| **Người** | Mẫu nhỏ để hiệu chỉnh, ca mơ hồ | Đắt, nhưng là chuẩn để so |

**3. Test agent nhiều bước**

- Đánh giá **kết quả cuối** và cả **quỹ đạo**: có gọi đúng công cụ, đúng thứ tự, đúng tham số không; số bước, token, chi phí.
- **Giả lập công cụ (mock)** để test lặp lại được; test riêng từng công cụ như code thường (unit test bình thường vẫn cần).
- Chạy mỗi ca **nhiều lần** để đo độ ổn định; đặt `temperature` thấp khi cần, nhưng đừng giả định xác định hoàn toàn.
- Thêm vào CI: chạy bộ eval nhỏ trên mỗi thay đổi prompt, **cổng chất lượng** (không giảm dưới ngưỡng).

**4. Debug khi sai**

1. **Ghi log đầy đủ**: prompt cuối cùng (sau khi ghép ngữ cảnh), phiên bản prompt/mô hình, mỗi tool call và kết quả, tài liệu RAG đã truy xuất, token, độ trễ. Che PII.
2. **Tái hiện**: lấy đúng ca lỗi, chạy lại cùng đầu vào, thu hẹp nguyên nhân.
3. **Xác định tầng lỗi**: truy xuất sai? prompt mơ hồ? công cụ trả lỗi hoặc dữ liệu xấu? mô hình hiểu sai? Mỗi tầng sửa khác nhau (index, prompt, schema công cụ, mô hình).
4. **Sửa rồi thêm ca đó vào eval** để không tái phát (như thêm regression test).
5. Trên production: **theo dõi chất lượng liên tục** (mẫu ngẫu nhiên chấm lại, phản hồi người dùng), vì dữ liệu và hành vi thay đổi.

**5. Sai lầm hay gặp**

Đổi prompt "thấy tốt hơn" mà không đo; eval quá ít hoặc chỉ ca dễ; judge không hiệu chỉnh; chỉ chấm kết quả cuối mà bỏ quỹ đạo; không lưu phiên bản prompt. Xem [Đưa LLM lên production](#ai-production) · [Hallucination và RAG](#ai-workflow-vs-agentic) · [Review code do AI sinh](#ai-dev-review).

### English

**Short answer:** An LLM application cannot be tested with `assertEquals` on strings, because outputs are **non-deterministic** and several answers can be correct. Instead you build an **evaluation set**: representative examples with scoring criteria, re-run **whenever the prompt, model or tools change**, with scores tracked over time, like unit tests for behaviour. Debugging relies on **full step-by-step logs** (prompt, tool calls, results), not guesswork. This is general design knowledge; check the official documentation when studying for the exam.

**1. What an eval set contains**

- **Real examples**: drawn from (anonymised) production logs and past failures, not only easy cases. Include **edge and adversarial cases** (prompt injection, out-of-scope questions, empty input).
- **Expected answers or criteria:** gold answers where they exist, otherwise a **rubric** ("cites sources", "does not invent", "valid JSON").
- **Metrics per task type:** classification uses accuracy/recall; extraction uses field match; RAG needs both **retrieval** quality (is the right document in the top-k?) and **answer** quality (is it grounded in the sources?).

**2. Three ways to grade**

| Method | Use when | Notes |
|---|---|---|
| **Code (deterministic)** | Clear right/wrong: valid JSON, regex match, right tool called, numbers match | Cheap and repeatable; use as much as possible |
| **LLM-as-judge** | Language quality, groundedness, style | Use a clear rubric, allow "unsure", **validate the judge against human labels**, watch for bias |
| **Humans** | A small sample for calibration, ambiguous cases | Expensive but the standard to compare against |

**3. Testing multi-step agents**

- Evaluate the **final outcome** and the **trajectory**: right tools, right order, right arguments; number of steps, tokens, cost.
- **Mock the tools** for repeatable tests; test each tool as ordinary code (normal unit tests are still needed).
- Run each case **several times** to measure stability; use a low `temperature` where useful, but do not assume full determinism.
- Add to CI: run a small eval on every prompt change with a **quality gate** (no drop below a threshold).

**4. Debugging failures**

1. **Log everything**: the final prompt (after context assembly), prompt/model versions, each tool call and result, retrieved RAG documents, tokens, latency. Mask PII.
2. **Reproduce**: take the exact failing case, rerun with the same input, narrow down the cause.
3. **Locate the layer**: wrong retrieval? ambiguous prompt? tool error or bad data? model misunderstanding? Each layer has a different fix (index, prompt, tool schema, model).
4. **Fix, then add the case to the eval set** so it cannot recur (like a regression test).
5. In production: **monitor quality continuously** (re-grade random samples, user feedback), because data and behaviour drift.

**5. Common mistakes**

Changing a prompt because it "feels better" without measuring; too few or only easy eval cases; an uncalibrated judge; grading only the final result and ignoring the trajectory; not versioning prompts. See [Taking an LLM feature to production](#ai-production) · [Hallucinations and RAG](#ai-workflow-vs-agentic) · [Reviewing AI-generated code](#ai-dev-review).

@@@ ai-model-selection-optimization | Chọn mô hình, prompt caching, batch và cách giảm chi phí và độ trễ khi dùng Claude API. / Choosing a model, prompt caching, batching and reducing cost and latency with the Claude API. | ai | llm,cost,latency,prompt-caching,batch,model-selection,anthropic-cert | qa | Agents & MCP
### Tiếng Việt

**Trả lời ngắn:** Chi phí và độ trễ phụ thuộc chủ yếu vào **mô hình bạn chọn** và **số token** vào/ra. Nguyên tắc: **dùng mô hình nhỏ/nhanh cho việc dễ, mô hình mạnh cho việc khó**, **đo trước khi tối ưu**, và tận dụng **caching phần tiền tố lặp lại**, **xử lý hàng loạt cho việc không gấp**, **streaming cho trải nghiệm**, và **rút gọn ngữ cảnh**. Giá, tên mô hình và tham số cụ thể thay đổi theo thời gian, nên **xem tài liệu và bảng giá hiện hành**; phần dưới là nguyên lý.

**1. Chọn mô hình**

- Họ mô hình thường có các bậc: **nhỏ/nhanh/rẻ** (phân loại, trích xuất, định tuyến), **cân bằng** (đa số tác vụ production), **mạnh nhất** (suy luận phức tạp, agent dài, mã khó). Bắt đầu từ bậc cân bằng, **thử xuống bậc rẻ hơn bằng eval** ([Đánh giá](#ai-eval-testing-debug)), chỉ lên bậc mạnh khi eval cho thấy cần.
- Tiêu chí: chất lượng trên **eval của bạn**, độ trễ (thời gian tới token đầu và tốc độ sinh), giá theo token vào/ra, cửa sổ ngữ cảnh, khả năng cần (công cụ, hình ảnh, đầu ra có cấu trúc), giới hạn tốc độ.
- **Định tuyến (routing):** mô hình rẻ phân loại độ khó rồi chuyển việc khó lên mô hình mạnh; hoặc **cascade** (thử rẻ trước, không đủ tự tin thì leo lên).

**2. Giảm chi phí**

- **Prompt caching:** khi nhiều request có cùng **phần đầu dài** (system prompt, tài liệu, định nghĩa công cụ), phần lặp lại có thể được cache để rẻ và nhanh hơn. Cần đặt **phần cố định ở đầu**, phần thay đổi ở cuối, vì cache khớp theo **tiền tố**. Chi tiết (cách đánh dấu, thời gian sống, giá) xem tài liệu hiện hành.
- **Xử lý hàng loạt (batch):** việc **không cần phản hồi ngay** (gán nhãn, tóm tắt hàng loạt, chạy eval) gửi theo lô bất đồng bộ, thường **rẻ hơn** đổi lại độ trễ cao.
- **Rút gọn token:** prompt ngắn gọn, chỉ đưa ngữ cảnh cần (RAG lấy top-k tốt thay vì nhồi cả tài liệu), cắt lịch sử hội thoại hoặc **tóm tắt**, giới hạn độ dài đầu ra. Xem [Token và chi phí](#ai-tools-15).
- **Cache ở tầng ứng dụng:** câu hỏi lặp lại trả từ cache (khóa theo chuẩn hóa câu hỏi hoặc ngữ nghĩa), có TTL và vô hiệu khi dữ liệu đổi ([Chiến lược cache](#cache-patterns)).

**3. Giảm độ trễ**

- **Streaming** để người dùng thấy chữ ngay (độ trễ cảm nhận), không đợi cả câu trả lời.
- **Mô hình nhỏ hơn**, **đầu ra ngắn hơn**, **song song hóa** các lời gọi độc lập (như gọi nhiều công cụ cùng lúc), giảm số vòng agent.
- Đặt **timeout, retry có backoff** cho lỗi tạm thời và giới hạn tốc độ (rate limit), **fallback** sang mô hình/vùng khác. Xem [Circuit breaker](#prod-circuit-breaker).

**4. Đo và kiểm soát**

Ghi lại theo từng tính năng: token vào/ra, chi phí, độ trễ p50/p95, tỷ lệ cache hit, tỷ lệ lỗi. Đặt **ngân sách và cảnh báo**, giới hạn theo người dùng/tenant. Xem [Đưa LLM lên production](#ai-production) · [Thiết kế trợ lý AI nhiều khách hàng](#ai-sd-assistant).

**5. Câu trả lời tốt**

"Mình chọn mô hình bằng eval chứ không theo cảm giác: bắt đầu bậc cân bằng, thử hạ bậc cho việc dễ, và định tuyến việc khó lên mô hình mạnh. Mình đặt phần cố định của prompt ở đầu để dùng cache, gửi batch cho việc không gấp, stream cho UX, và theo dõi chi phí, độ trễ theo từng tính năng."

*Ghi chú: giá, tên mô hình, thời gian sống của cache và tham số cụ thể thay đổi; hãy kiểm tra tài liệu chính thức.*

### English

**Short answer:** Cost and latency depend mainly on the **model you pick** and the **number of tokens** in and out. Principle: **use a small/fast model for easy work and a strong model for hard work**, **measure before optimising**, and use **caching of repeated prefixes**, **batching for non-urgent work**, **streaming for experience** and **context trimming**. Prices, model names and exact parameters change over time, so **check the current documentation and price list**; what follows are principles.

**1. Choosing a model**

- Model families usually have tiers: **small/fast/cheap** (classification, extraction, routing), **balanced** (most production tasks), **most capable** (complex reasoning, long agents, hard code). Start at the balanced tier, **try the cheaper tier using evals** ([Evaluation](#ai-eval-testing-debug)), and move up only when evals show you must.
- Criteria: quality on **your eval**, latency (time to first token and generation speed), per-token input/output price, context window, needed capabilities (tools, images, structured output), rate limits.
- **Routing:** a cheap model classifies difficulty and sends hard cases to a strong model; or a **cascade** (try cheap first, escalate if confidence is low).

**2. Reducing cost**

- **Prompt caching:** when many requests share a long **prefix** (system prompt, documents, tool definitions), the repeated part can be cached to be cheaper and faster. Put the **fixed part first** and the changing part last, because the cache matches on the **prefix**. Details (how to mark it, lifetime, pricing) are in the current docs.
- **Batch processing:** work that **does not need an immediate reply** (labelling, bulk summarising, running evals) can be submitted asynchronously in batches, usually **cheaper** in exchange for higher latency.
- **Trim tokens:** concise prompts, only the necessary context (RAG with a good top-k instead of stuffing whole documents), truncate or **summarise** conversation history, cap output length. See [Tokens and cost](#ai-tools-15).
- **Application-level cache:** repeated questions served from a cache (keyed on normalised or semantic similarity) with a TTL and invalidation when data changes ([Cache strategies](#cache-patterns)).

**3. Reducing latency**

- **Streaming** so users see text immediately (perceived latency) instead of waiting for the full answer.
- **Smaller models**, **shorter outputs**, **parallelising** independent calls (such as several tool calls at once), fewer agent loops.
- **Timeouts, retries with backoff** for transient errors and rate limits, **fallback** to another model/region. See [Circuit breaker](#prod-circuit-breaker).

**4. Measure and control**

Record per feature: input/output tokens, cost, p50/p95 latency, cache hit rate, error rate. Set **budgets and alerts**, and per-user/tenant limits. See [Taking an LLM feature to production](#ai-production) · [Designing a multi-tenant AI assistant](#ai-sd-assistant).

**5. A good answer**

"I choose models with evals, not by feel: start at the balanced tier, try a cheaper tier for easy work, and route hard cases to a strong model. I put the fixed part of the prompt first so it can be cached, batch non-urgent work, stream for UX, and track cost and latency per feature."

*Note: prices, model names, cache lifetimes and exact parameters change; check the official documentation.*

@@@ ai-agent-context-reliability | Quản lý ngữ cảnh và độ tin cậy của agent chạy dài: nén, bộ nhớ, retry, công cụ idempotent. / Context management and reliability for long-running agents: compaction, memory, retries, idempotent tools. | ai | agents,context,reliability,memory,idempotency,anthropic-cert | qa | Agents & MCP
### Tiếng Việt

**Trả lời ngắn:** Agent chạy dài gặp hai vấn đề: **ngữ cảnh đầy dần** (chất lượng giảm, chi phí tăng, có lúc vượt cửa sổ) và **lỗi tích lũy** qua nhiều bước. Cách xử lý: **chỉ giữ thông tin cần thiết trong ngữ cảnh** (nén/tóm tắt, ghi ra bộ nhớ ngoài, kết quả công cụ gọn), và thiết kế **từng bước có thể thử lại an toàn** (công cụ idempotent, checkpoint, giới hạn bước, chuyển cho người). Đây là nguyên lý chung; chi tiết từng tính năng xem tài liệu chính thức.

**1. Quản lý ngữ cảnh**

- **Cửa sổ ngữ cảnh hữu hạn:** càng dài, mô hình càng dễ bỏ sót thông tin giữa chừng và chi phí/độ trễ tăng. Giữ ngữ cảnh **gọn và có chủ đích**.
- **Nén/tóm tắt (compaction):** khi dài, tóm tắt các bước cũ giữ lại **quyết định, sự kiện, việc còn dở**, bỏ chi tiết thừa. Cẩn thận: tóm tắt có thể làm **mất chi tiết quan trọng**, nên ghim các ràng buộc cốt lõi.
- **Bộ nhớ ngoài:** ghi kế hoạch, ghi chú, kết quả trung gian ra **file hoặc kho lưu trữ**, đọc lại khi cần thay vì mang mãi trong ngữ cảnh (cách các coding agent dùng file ghi chú, [CLAUDE.md](#ai-dev-context)).
- **Kết quả công cụ gọn:** trả về **đúng phần cần** (phân trang, lọc, tóm tắt) thay vì đổ nguyên dữ liệu lớn vào ngữ cảnh.
- **Chia việc cho subagent** có ngữ cảnh riêng, chỉ nhận về **kết quả tóm tắt** ([Subagent](#ai-dev-multi-agent)).
- Đặt thông tin **quan trọng và ổn định ở vị trí dễ chú ý**, và nhớ rằng phần ổn định ở đầu cũng giúp caching ([Chọn mô hình và caching](#ai-model-selection-optimization)).

**2. Độ tin cậy**

- **Giới hạn cứng:** số bước, token, thời gian; phát hiện lặp ([Dừng vòng lặp vô hạn](#ai-workflow-vs-agentic)).
- **Công cụ idempotent và có quyền tối thiểu:** gọi lại không gây hại (dùng khóa idempotency cho thao tác ghi), thao tác nguy hiểm cần **xác nhận của người** ([Human-in-the-loop](#ai-workflow-vs-agentic)).
- **Xử lý lỗi công cụ:** trả **thông báo lỗi rõ ràng** cho mô hình để tự điều chỉnh; retry có backoff cho lỗi tạm thời; không retry mù một thao tác ghi khi chưa biết trạng thái.
- **Checkpoint:** lưu trạng thái sau mỗi bước quan trọng để **tiếp tục** thay vì làm lại từ đầu khi sập; kết hợp với hàng đợi và xử lý bất đồng bộ.
- **Kiểm chứng đầu ra:** schema/structured output, kiểm tra bằng code, bước đánh giá riêng ([Đánh giá và debug](#ai-eval-testing-debug)).
- **Giảm bề mặt tấn công:** nội dung từ công cụ và web là **dữ liệu, không phải lệnh** (prompt injection, xem [Bảo mật LLM](#ai-security)).

**3. Câu trả lời tốt**

"Mình giữ ngữ cảnh gọn: nén các bước cũ nhưng ghim ràng buộc cốt lõi, đưa ghi chú ra bộ nhớ ngoài, và chỉ trả về phần dữ liệu cần. Về độ tin cậy, mình đặt giới hạn cứng, làm công cụ idempotent, có checkpoint để tiếp tục, và chuyển cho người ở các bước rủi ro."

### English

**Short answer:** Long-running agents face two problems: **a context that fills up** (quality drops, cost rises, it may exceed the window) and **errors accumulating** over many steps. The fixes: **keep only what is needed in context** (compaction/summaries, external memory, compact tool results) and design **each step to be safely retryable** (idempotent tools, checkpoints, step limits, handing over to a human). These are general principles; check the official documentation for specific features.

**1. Context management**

- **The context window is finite:** the longer it gets, the more likely the model misses mid-context information, and cost/latency rise. Keep context **compact and deliberate**.
- **Compaction/summarising:** when it gets long, summarise older steps keeping **decisions, facts and open work** and dropping detail. Caution: a summary can **lose important details**, so pin the core constraints.
- **External memory:** write plans, notes and intermediate results to **files or a store** and read them back when needed instead of carrying them in context forever (how coding agents use note files, [CLAUDE.md](#ai-dev-context)).
- **Compact tool results:** return **only the needed part** (pagination, filtering, summaries) rather than dumping large data into context.
- **Delegate to subagents** with their own context that return only a **summarised result** ([Subagents](#ai-dev-multi-agent)).
- Put **important, stable information where it is easy to attend to**, and remember a stable prefix also helps caching ([Model choice and caching](#ai-model-selection-optimization)).

**2. Reliability**

- **Hard limits:** steps, tokens, time; loop detection ([Stopping infinite loops](#ai-workflow-vs-agentic)).
- **Idempotent, least-privilege tools:** repeating a call does no harm (use idempotency keys for writes), dangerous actions need **human approval** ([Human-in-the-loop](#ai-workflow-vs-agentic)).
- **Tool error handling:** return **clear error messages** so the model can adapt; retry with backoff for transient errors; never blindly retry a write when its state is unknown.
- **Checkpoints:** persist state after important steps so a crash **resumes** instead of restarting; combine with queues and asynchronous processing.
- **Output validation:** schemas/structured output, code checks, a separate evaluation step ([Evaluation and debugging](#ai-eval-testing-debug)).
- **Reduce the attack surface:** content from tools and the web is **data, not instructions** (prompt injection, see [LLM security](#ai-security)).

**3. A good answer**

"I keep context compact: compress old steps but pin core constraints, move notes to external memory, and return only the data needed. For reliability I set hard limits, make tools idempotent, checkpoint so work can resume, and hand over to a human at risky steps."
