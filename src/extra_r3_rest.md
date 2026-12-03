@@@ sql-top-salaries-subquery-join | SQL: top 5 mức lương, subquery và join khác nhau thế nào, INNER và LEFT JOIN, bẫy NOT IN với NULL. / SQL: top 5 salaries, subquery vs join, INNER vs LEFT JOIN, and the NOT IN with NULL trap. | data | sql,top-n,subquery,join,dense-rank,r3guide | qa | SQL
### Tiếng Việt

**Trả lời ngắn:** "Top 5 mức lương" cần **làm rõ** là 5 **mức lương khác nhau** hay 5 **nhân viên**. Với mức lương khác nhau, dùng **`DENSE_RANK() <= 5`** (hoặc `SELECT DISTINCT ... LIMIT 5`). `JOIN` và subquery thường cho **cùng kết quả**, khác nhau ở **cách diễn đạt và công cụ tối ưu**; còn **`NOT IN` với cột có `NULL` có thể trả về rỗng**, một bẫy rất hay hỏi. Mọi kết quả dưới đây đã chạy thật (SQLite 3.53, cú pháp chuẩn tương tự PostgreSQL).

**Dữ liệu mẫu:** `emp(A 900, B 900, C 800, D 700, E 700, F 600, G 500, H 400, I 300)`; `dept(Eng, Ops, HR)`; nhân viên I **không có phòng** (`dept_id = NULL`), phòng HR **không có nhân viên**.

**1. Top 5 mức lương**

```sql
-- 5 MỨC LƯƠNG khác nhau (giá trị)
SELECT DISTINCT salary FROM emp ORDER BY salary DESC LIMIT 5;
-- 900, 800, 700, 600, 500

-- Mọi nhân viên có lương thuộc 5 mức cao nhất (tính cả đồng hạng)
SELECT name, salary FROM (
  SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM emp
) t WHERE r <= 5 ORDER BY r, name;
-- A,B(900) C(800) D,E(700) F(600) G(500): 7 người

-- Không dùng window function (subquery tương quan)
SELECT name, salary FROM emp e
WHERE (SELECT COUNT(DISTINCT salary) FROM emp WHERE salary > e.salary) < 5;
-- cho cùng 7 người
```

- `LIMIT 5` trên danh sách nhân viên chỉ lấy **5 dòng**, bỏ sót người đồng hạng. `RANK()` để hở số hạng khi đồng hạng (1,1,3); `DENSE_RANK()` không hở (1,1,2); `ROW_NUMBER()` không xử lý đồng hạng.
- **Lương cao thứ nhì:** `SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp)` cho **800**. Xem [Lương cao thứ nhì](#sql-7).
- **Top N theo từng phòng:** `DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC)` rồi lọc `r <= N`: xem [Top 3 lương mỗi phòng](#sql-8) · [Window function](#sql-window).
- Cú pháp giới hạn dòng khác nhau: `LIMIT` (PostgreSQL, MySQL), `TOP` (SQL Server), `FETCH FIRST n ROWS ONLY` (chuẩn, Oracle 12c+).

**2. Subquery và JOIN**

- Cả hai đều kết hợp dữ liệu nhiều bảng; trình tối ưu hiện đại thường **viết lại subquery thành join** nên hiệu năng hay tương đương. **Hãy đọc `EXPLAIN`**, đừng đoán.
- **JOIN**: lấy được **cột của cả hai bảng** trong kết quả. **Subquery** (`IN`, `EXISTS`, scalar): phù hợp khi chỉ **lọc** hoặc cần một **giá trị** (trung bình, lớn nhất).
- Subquery **tương quan** (tham chiếu bảng ngoài) có thể chạy **lặp từng dòng** nếu bị tối ưu kém: cẩn thận với bảng lớn.
- `EXISTS` thường **dừng sớm** ở dòng khớp đầu tiên; `IN` với danh sách lớn có thể kém hơn tùy engine.

**3. INNER JOIN và LEFT JOIN**

```sql
-- LEFT JOIN: giữ mọi phòng, kể cả phòng chưa có nhân viên
SELECT d.name, COUNT(e.id) FROM dept d LEFT JOIN emp e ON e.dept_id = d.id GROUP BY d.name;
-- Eng 3, HR 0, Ops 5

-- INNER JOIN: chỉ giữ dòng khớp ở cả hai bên -> mất phòng HR
SELECT d.name, COUNT(e.id) FROM dept d INNER JOIN emp e ON e.dept_id = d.id GROUP BY d.name;
-- Eng 3, Ops 5
```

Dùng `COUNT(e.id)` (đếm cột của bảng phải) chứ không `COUNT(*)`, nếu không phòng HR sẽ tính là 1. Xem [WHERE và HAVING, INNER và LEFT JOIN, UNION](#sql-10).

**4. Tìm phòng không có nhân viên (anti-join) và bẫy `NOT IN`**

```sql
SELECT d.name FROM dept d LEFT JOIN emp e ON e.dept_id = d.id WHERE e.id IS NULL;   -- HR
SELECT name FROM dept d WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id); -- HR

SELECT name FROM dept WHERE id NOT IN (SELECT dept_id FROM emp);                    -- RỖNG!
SELECT name FROM dept WHERE id NOT IN (SELECT dept_id FROM emp WHERE dept_id IS NOT NULL); -- HR
```

Dòng thứ ba trả về **rỗng** vì danh sách con chứa **`NULL`** (nhân viên I): `id NOT IN (1, 2, NULL)` luôn **không xác định (UNKNOWN)** chứ không phải TRUE. Khuyến nghị: dùng **`NOT EXISTS`** hoặc lọc `IS NOT NULL`.

**5. SQL injection**

Mọi truy vấn lấy **tham số từ người dùng** phải dùng **câu lệnh tham số hóa (`PreparedStatement`, `?`/`:name`)**, không nối chuỗi. Xem [Phòng chống SQL injection](#sec-sqli).

### English

**Short answer:** "Top 5 salaries" needs **clarifying**: 5 **distinct salary values** or 5 **employees**? For distinct values use **`DENSE_RANK() <= 5`** (or `SELECT DISTINCT ... LIMIT 5`). A `JOIN` and a subquery often give the **same result**, differing in **expression and optimiser behaviour**; and **`NOT IN` against a column containing `NULL` can return nothing**, a very common trap. All results below were actually run (SQLite 3.53; standard syntax similar to PostgreSQL).

**Sample data:** `emp(A 900, B 900, C 800, D 700, E 700, F 600, G 500, H 400, I 300)`; `dept(Eng, Ops, HR)`; employee I has **no department** (`dept_id = NULL`), department HR has **no employees**.

**1. Top 5 salaries**

```sql
-- 5 distinct SALARY VALUES
SELECT DISTINCT salary FROM emp ORDER BY salary DESC LIMIT 5;
-- 900, 800, 700, 600, 500

-- Every employee whose salary is among the top 5 values (ties included)
SELECT name, salary FROM (
  SELECT name, salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM emp
) t WHERE r <= 5 ORDER BY r, name;
-- A,B(900) C(800) D,E(700) F(600) G(500): 7 people

-- Without window functions (correlated subquery)
SELECT name, salary FROM emp e
WHERE (SELECT COUNT(DISTINCT salary) FROM emp WHERE salary > e.salary) < 5;
-- gives the same 7 people
```

- `LIMIT 5` on the employee list takes only **5 rows** and drops people tied at the boundary. `RANK()` leaves gaps on ties (1,1,3); `DENSE_RANK()` does not (1,1,2); `ROW_NUMBER()` ignores ties.
- **Second-highest salary:** `SELECT MAX(salary) FROM emp WHERE salary < (SELECT MAX(salary) FROM emp)` gives **800**. See [Second highest salary](#sql-7).
- **Top N per department:** `DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC)` then filter `r <= N`: see [Top 3 salaries per department](#sql-8) · [Window functions](#sql-window).
- Row-limiting syntax varies: `LIMIT` (PostgreSQL, MySQL), `TOP` (SQL Server), `FETCH FIRST n ROWS ONLY` (standard, Oracle 12c+).

**2. Subquery vs JOIN**

- Both combine data across tables; modern optimisers often **rewrite a subquery into a join**, so performance is frequently equivalent. **Read `EXPLAIN`**, do not guess.
- **JOIN**: lets you return **columns from both tables**. **Subquery** (`IN`, `EXISTS`, scalar): suits **filtering** or needing a single **value** (average, maximum).
- A **correlated** subquery (referencing the outer table) can run **once per row** if poorly optimised: be careful on large tables.
- `EXISTS` often **stops early** at the first match; `IN` with a big list can be worse depending on the engine.

**3. INNER JOIN vs LEFT JOIN**

```sql
-- LEFT JOIN: keeps every department, even ones with no employees
SELECT d.name, COUNT(e.id) FROM dept d LEFT JOIN emp e ON e.dept_id = d.id GROUP BY d.name;
-- Eng 3, HR 0, Ops 5

-- INNER JOIN: keeps only rows matching on both sides -> department HR disappears
SELECT d.name, COUNT(e.id) FROM dept d INNER JOIN emp e ON e.dept_id = d.id GROUP BY d.name;
-- Eng 3, Ops 5
```

Use `COUNT(e.id)` (counting a right-table column) rather than `COUNT(*)`, otherwise HR counts as 1. See [WHERE vs HAVING, INNER vs LEFT JOIN, UNION](#sql-10).

**4. Departments with no employees (anti-join) and the `NOT IN` trap**

```sql
SELECT d.name FROM dept d LEFT JOIN emp e ON e.dept_id = d.id WHERE e.id IS NULL;   -- HR
SELECT name FROM dept d WHERE NOT EXISTS (SELECT 1 FROM emp e WHERE e.dept_id = d.id); -- HR

SELECT name FROM dept WHERE id NOT IN (SELECT dept_id FROM emp);                    -- EMPTY!
SELECT name FROM dept WHERE id NOT IN (SELECT dept_id FROM emp WHERE dept_id IS NOT NULL); -- HR
```

The third query returns **nothing** because the subquery contains **`NULL`** (employee I): `id NOT IN (1, 2, NULL)` is always **UNKNOWN**, never TRUE. Recommendation: use **`NOT EXISTS`** or filter `IS NOT NULL`.

**5. SQL injection**

Any query using **user-supplied parameters** must use **parameterised statements (`PreparedStatement`, `?`/`:name`)**, never string concatenation. See [Preventing SQL injection](#sec-sqli).

@@@ test-junit5 | JUnit 5: @BeforeAll và @BeforeEach khác nhau thế nào, parameterized test và @Tag. / JUnit 5: @BeforeAll vs @BeforeEach, parameterized tests and @Tag. | devops | junit5,testing,parameterized,tags,r3guide | qa | Engineering practice (EPAM rapid-fire)
### Tiếng Việt

**Trả lời ngắn:** `@BeforeEach` chạy **trước mỗi test method** (khởi tạo trạng thái sạch cho từng test). `@BeforeAll` chạy **một lần trước tất cả test trong class** (thiết lập tốn kém: khởi động container, tạo kết nối), và method phải là **`static`** (trừ khi dùng `@TestInstance(Lifecycle.PER_CLASS)`). Mặc định JUnit tạo **một instance mới của class test cho mỗi test method**, nên biến thể hiện không lây giữa các test.

**1. Vòng đời**

```java
class OrderServiceTest {
    @BeforeAll  static void startContainer() { }   // 1 lần, trước mọi test (static)
    @BeforeEach void setUp()                 { }   // trước MỖI test
    @Test void a() { }
    @Test void b() { }
    @AfterEach  void tearDown()              { }   // sau MỖI test
    @AfterAll   static void stopContainer()  { }   // 1 lần, sau mọi test (static)
}
```

Thứ tự với 2 test: `BeforeAll → (BeforeEach → a → AfterEach) → (BeforeEach → b → AfterEach) → AfterAll`. (Thứ tự giữa `a` và `b` mặc định xác định nhưng cố tình không rõ ràng; **đừng phụ thuộc vào thứ tự test**.)

So với JUnit 4: `@Before`→`@BeforeEach`, `@BeforeClass`→`@BeforeAll`, `@After`→`@AfterEach`, `@AfterClass`→`@AfterAll`, `@Ignore`→`@Disabled`.

**2. Parameterized test**

Chạy cùng một test với **nhiều bộ dữ liệu**, cần dependency `junit-jupiter-params`:

```java
@ParameterizedTest
@ValueSource(strings = {"level", "noon", "madam"})
void palindromes(String s) { assertTrue(Palindromes.is(s)); }

@ParameterizedTest(name = "{0} + {1} = {2}")
@CsvSource({"1,2,3", "0,0,0", "-1,1,0"})
void add(int a, int b, int expected) { assertEquals(expected, a + b); }

@ParameterizedTest
@MethodSource("invalidEmails")
void rejectsInvalid(String email) { assertFalse(Validator.isEmail(email)); }
static Stream<String> invalidEmails() { return Stream.of("", "a@", "@b.com", null); }
```

Nguồn dữ liệu: `@ValueSource`, `@CsvSource`/`@CsvFileSource`, `@MethodSource` (linh hoạt nhất, trả `Stream`/`Arguments`), `@EnumSource`, `@NullSource`/`@EmptySource`/`@NullAndEmptySource`. Mỗi bộ dữ liệu hiển thị như **một test riêng** trong báo cáo, rất tiện để phủ **trường hợp biên**.

**3. `@Tag`: gắn nhãn để chọn nhóm test**

```java
@Tag("fast")  class PricingTest { }
@Tag("integration") class OrderRepositoryIT { }
```

Chọn chạy theo nhãn khi build:

```xml
<!-- Maven Surefire -->
<configuration><groups>fast</groups><excludedGroups>integration</excludedGroups></configuration>
```

```groovy
// Gradle
test { useJUnitPlatform { includeTags 'fast'; excludeTags 'integration' } }
```

Hoặc dòng lệnh Maven: `mvn test -Dgroups=fast`. Ứng dụng: chạy **test nhanh** trên mỗi commit, **test tích hợp/chậm** ở pipeline riêng ([Kim tự tháp test](#eng-testing)).

**4. Các tính năng hay dùng khác**

- `@DisplayName`, `@Nested` (nhóm test theo ngữ cảnh), `@Disabled`, `@RepeatedTest`, `@Timeout`.
- Assertion: `assertThrows`, `assertAll`; thư viện **AssertJ** cho đọc dễ hơn; **Mockito** (`@Mock`, `@ExtendWith(MockitoExtension.class)`) để giả lập phụ thuộc.
- Extension model (`@ExtendWith`) thay cho `@RunWith` của JUnit 4.

**5. Câu trả lời tốt cho phỏng vấn**

"BeforeEach chạy trước từng test để mỗi test có trạng thái sạch; BeforeAll chạy một lần cho cả class nên là static, dùng cho thiết lập tốn kém. Mình dùng parameterized test cho các trường hợp biên và @Tag để tách test nhanh với test tích hợp trong pipeline." Xem thêm [Cách test một service Spring Boot](#spring-10) · [Test endpoint POST kèm validation](#sp-post-user-validation-tests).

*Ghi chú: các đoạn trên viết theo tài liệu JUnit 5, chưa chạy trong môi trường này.*

### English

**Short answer:** `@BeforeEach` runs **before every test method** (a clean state per test). `@BeforeAll` runs **once before all tests in the class** (expensive setup: starting a container, opening a connection) and the method must be **`static`** (unless you use `@TestInstance(Lifecycle.PER_CLASS)`). By default JUnit creates **a new instance of the test class for each test method**, so instance fields do not leak between tests.

**1. Lifecycle**

```java
class OrderServiceTest {
    @BeforeAll  static void startContainer() { }   // once, before all tests (static)
    @BeforeEach void setUp()                 { }   // before EACH test
    @Test void a() { }
    @Test void b() { }
    @AfterEach  void tearDown()              { }   // after EACH test
    @AfterAll   static void stopContainer()  { }   // once, after all tests (static)
}
```

Order with two tests: `BeforeAll → (BeforeEach → a → AfterEach) → (BeforeEach → b → AfterEach) → AfterAll`. (The order of `a` and `b` is deterministic by default but deliberately unspecified; **never depend on test order**.)

Versus JUnit 4: `@Before`→`@BeforeEach`, `@BeforeClass`→`@BeforeAll`, `@After`→`@AfterEach`, `@AfterClass`→`@AfterAll`, `@Ignore`→`@Disabled`.

**2. Parameterized tests**

Run the same test with **many data sets**; needs the `junit-jupiter-params` dependency:

```java
@ParameterizedTest
@ValueSource(strings = {"level", "noon", "madam"})
void palindromes(String s) { assertTrue(Palindromes.is(s)); }

@ParameterizedTest(name = "{0} + {1} = {2}")
@CsvSource({"1,2,3", "0,0,0", "-1,1,0"})
void add(int a, int b, int expected) { assertEquals(expected, a + b); }

@ParameterizedTest
@MethodSource("invalidEmails")
void rejectsInvalid(String email) { assertFalse(Validator.isEmail(email)); }
static Stream<String> invalidEmails() { return Stream.of("", "a@", "@b.com", null); }
```

Sources: `@ValueSource`, `@CsvSource`/`@CsvFileSource`, `@MethodSource` (most flexible, returns a `Stream`/`Arguments`), `@EnumSource`, `@NullSource`/`@EmptySource`/`@NullAndEmptySource`. Each data set shows as **its own test** in the report, which is handy for covering **edge cases**.

**3. `@Tag`: label tests to select groups**

```java
@Tag("fast")  class PricingTest { }
@Tag("integration") class OrderRepositoryIT { }
```

Select by tag in the build:

```xml
<!-- Maven Surefire -->
<configuration><groups>fast</groups><excludedGroups>integration</excludedGroups></configuration>
```

```groovy
// Gradle
test { useJUnitPlatform { includeTags 'fast'; excludeTags 'integration' } }
```

Or from the Maven command line: `mvn test -Dgroups=fast`. Use: run **fast tests** on every commit and **integration/slow tests** in a separate pipeline ([Test pyramid](#eng-testing)).

**4. Other commonly used features**

- `@DisplayName`, `@Nested` (group tests by context), `@Disabled`, `@RepeatedTest`, `@Timeout`.
- Assertions: `assertThrows`, `assertAll`; **AssertJ** for readability; **Mockito** (`@Mock`, `@ExtendWith(MockitoExtension.class)`) to fake dependencies.
- The extension model (`@ExtendWith`) replaces JUnit 4's `@RunWith`.

**5. A good interview answer**

"BeforeEach runs before every test so each has clean state; BeforeAll runs once for the class so it is static and used for expensive setup. I use parameterized tests for edge cases and @Tag to separate fast tests from integration tests in the pipeline." See also [How to test a Spring Boot service](#spring-10) · [Testing a POST endpoint with validation](#sp-post-user-validation-tests).

*Note: the snippets follow the JUnit 5 documentation and were not run in this environment.*

@@@ sp-post-user-validation-tests | Spring Boot: endpoint POST tạo User có validation (201 khi thành công, 400 khi lỗi) kèm unit test. / Spring Boot: a POST endpoint to create a User with validation (201 on success, 400 on errors) plus unit tests. | spring | spring-boot,validation,rest,mockmvc,testing,live-coding,r3guide | qa | Spring và Spring Boot
### Tiếng Việt

**Đề (live coding):** `POST /users` nhận JSON, **validate**, tạo user. Thành công trả **201 Created** (kèm header `Location`), dữ liệu sai trả **400 Bad Request** kèm thông tin lỗi, và viết **unit test**.

**Làm rõ trước:** trường nào bắt buộc/định dạng gì (tên, email, tuổi)? Email trùng thì sao (409 Conflict)? Có cần lưu DB hay dùng service giả? Mật khẩu có trong request không (không bao giờ trả lại trong response)?

**1. Dependency**

`spring-boot-starter-web`, **`spring-boot-starter-validation`** (Hibernate Validator, package `jakarta.validation` ở Boot 3), và `spring-boot-starter-test` để test.

**2. DTO có ràng buộc (record)**

```java
public record CreateUserRequest(
        @NotBlank(message = "name is required") @Size(max = 100) String name,
        @NotBlank @Email(message = "invalid email") String email,
        @NotNull @Min(value = 18, message = "must be at least 18") Integer age) {}

public record UserResponse(Long id, String name, String email) {}
```

**3. Controller**

```java
@RestController
@RequestMapping("/users")
class UserController {
    private final UserService service;
    UserController(UserService service) { this.service = service; }

    @PostMapping
    ResponseEntity<UserResponse> create(@Valid @RequestBody CreateUserRequest req) {
        UserResponse created = service.create(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created);     // 201 + Location
    }
}
```

`@Valid` kích hoạt validation; nếu sai, Spring ném `MethodArgumentNotValidException` **trước khi** vào method và mặc định trả **400**. Để trả nội dung lỗi thống nhất, dùng handler toàn cục:

```java
@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail invalid(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(f -> errors.put(f.getField(), f.getDefaultMessage()));
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        p.setProperty("errors", errors);
        return p;                                                   // 400
    }
    @ExceptionHandler(DuplicateEmailException.class)
    ProblemDetail duplicate(DuplicateEmailException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());   // 409
    }
}
```

Xem thêm [Xử lý exception toàn cục](#sp-global-exception-handling).

**4. Service (đơn giản)**

```java
@Service
class UserService {
    private final UserRepository repo;
    UserService(UserRepository repo) { this.repo = repo; }
    UserResponse create(CreateUserRequest r) {
        if (repo.existsByEmail(r.email())) throw new DuplicateEmailException(r.email());
        User saved = repo.save(new User(null, r.name(), r.email(), r.age()));
        return new UserResponse(saved.getId(), saved.getName(), saved.getEmail());
    }
}
```

**5. Test tầng web bằng `@WebMvcTest` + `MockMvc`** (chỉ nạp controller, mock service)

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mvc;
    @MockBean UserService service;     // Spring Boot 3.4+: @MockitoBean

    @Test
    void createsUser() throws Exception {
        given(service.create(any())).willReturn(new UserResponse(1L, "An", "an@x.com"));
        mvc.perform(post("/users").contentType(APPLICATION_JSON)
                .content("""
                    {"name":"An","email":"an@x.com","age":30}"""))
           .andExpect(status().isCreated())
           .andExpect(header().string("Location", endsWith("/users/1")))
           .andExpect(jsonPath("$.id").value(1));
    }

    @Test
    void rejectsInvalidBody() throws Exception {
        mvc.perform(post("/users").contentType(APPLICATION_JSON)
                .content("""
                    {"name":"","email":"not-an-email","age":10}"""))
           .andExpect(status().isBadRequest())
           .andExpect(jsonPath("$.errors.email").exists())
           .andExpect(jsonPath("$.errors.age").value("must be at least 18"));
        verifyNoInteractions(service);   // validation chặn trước khi vào service
    }
}
```

**6. Unit test service bằng Mockito (không cần Spring)**

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository repo;
    @InjectMocks UserService service;

    @Test
    void throwsOnDuplicateEmail() {
        when(repo.existsByEmail("an@x.com")).thenReturn(true);
        assertThrows(DuplicateEmailException.class,
                () -> service.create(new CreateUserRequest("An", "an@x.com", 30)));
        verify(repo, never()).save(any());
    }
}
```

**7. Điểm cộng khi live coding**

- **Tách DTO và entity**; không trả field nhạy cảm (mật khẩu). Mật khẩu phải được **hash** (BCrypt) trước khi lưu.
- Đúng mã trạng thái: **201** + `Location`, **400** dữ liệu sai, **409** trùng, không dùng 200 cho mọi thứ. Xem [Thiết kế REST API](#spring-8).
- Đặt ràng buộc **cả ở DB** (unique index trên email): kiểm tra `existsByEmail` có **race condition**, nên bắt thêm `DataIntegrityViolationException` và trả 409.
- Test **cả trường hợp lỗi**, không chỉ happy path. Xem [JUnit 5](#test-junit5) · [Cách test một service Spring Boot](#spring-10).

*Ghi chú: đoạn code này chưa chạy trong môi trường hiện tại; hãy chạy thử trong dự án của bạn trước buổi phỏng vấn.*

### English

**Problem (live coding):** `POST /users` takes JSON, **validates** it and creates a user. Success returns **201 Created** (with a `Location` header), invalid input returns **400 Bad Request** with error details, and you write **unit tests**.

**Clarify first:** which fields are required and in what format (name, email, age)? What if the email already exists (409 Conflict)? Persist to a DB or use a stub service? Is a password in the request (never return it in the response)?

**1. Dependencies**

`spring-boot-starter-web`, **`spring-boot-starter-validation`** (Hibernate Validator, package `jakarta.validation` in Boot 3), and `spring-boot-starter-test` for testing.

**2. DTO with constraints (record)**

```java
public record CreateUserRequest(
        @NotBlank(message = "name is required") @Size(max = 100) String name,
        @NotBlank @Email(message = "invalid email") String email,
        @NotNull @Min(value = 18, message = "must be at least 18") Integer age) {}

public record UserResponse(Long id, String name, String email) {}
```

**3. Controller**

```java
@RestController
@RequestMapping("/users")
class UserController {
    private final UserService service;
    UserController(UserService service) { this.service = service; }

    @PostMapping
    ResponseEntity<UserResponse> create(@Valid @RequestBody CreateUserRequest req) {
        UserResponse created = service.create(req);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created);     // 201 + Location
    }
}
```

`@Valid` triggers validation; on failure Spring throws `MethodArgumentNotValidException` **before** the method body and returns **400** by default. For a consistent error body use a global handler:

```java
@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    ProblemDetail invalid(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(f -> errors.put(f.getField(), f.getDefaultMessage()));
        ProblemDetail p = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
        p.setProperty("errors", errors);
        return p;                                                   // 400
    }
    @ExceptionHandler(DuplicateEmailException.class)
    ProblemDetail duplicate(DuplicateEmailException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());   // 409
    }
}
```

See also [Global exception handling](#sp-global-exception-handling).

**4. Service (simple)**

```java
@Service
class UserService {
    private final UserRepository repo;
    UserService(UserRepository repo) { this.repo = repo; }
    UserResponse create(CreateUserRequest r) {
        if (repo.existsByEmail(r.email())) throw new DuplicateEmailException(r.email());
        User saved = repo.save(new User(null, r.name(), r.email(), r.age()));
        return new UserResponse(saved.getId(), saved.getName(), saved.getEmail());
    }
}
```

**5. Web-layer test with `@WebMvcTest` + `MockMvc`** (loads only the controller, mocks the service)

```java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired MockMvc mvc;
    @MockBean UserService service;     // Spring Boot 3.4+: @MockitoBean

    @Test
    void createsUser() throws Exception {
        given(service.create(any())).willReturn(new UserResponse(1L, "An", "an@x.com"));
        mvc.perform(post("/users").contentType(APPLICATION_JSON)
                .content("""
                    {"name":"An","email":"an@x.com","age":30}"""))
           .andExpect(status().isCreated())
           .andExpect(header().string("Location", endsWith("/users/1")))
           .andExpect(jsonPath("$.id").value(1));
    }

    @Test
    void rejectsInvalidBody() throws Exception {
        mvc.perform(post("/users").contentType(APPLICATION_JSON)
                .content("""
                    {"name":"","email":"not-an-email","age":10}"""))
           .andExpect(status().isBadRequest())
           .andExpect(jsonPath("$.errors.email").exists())
           .andExpect(jsonPath("$.errors.age").value("must be at least 18"));
        verifyNoInteractions(service);   // validation blocks the call before the service
    }
}
```

**6. Service unit test with Mockito (no Spring needed)**

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository repo;
    @InjectMocks UserService service;

    @Test
    void throwsOnDuplicateEmail() {
        when(repo.existsByEmail("an@x.com")).thenReturn(true);
        assertThrows(DuplicateEmailException.class,
                () -> service.create(new CreateUserRequest("An", "an@x.com", 30)));
        verify(repo, never()).save(any());
    }
}
```

**7. Extra points in a live-coding round**

- **Separate DTOs from entities**; never return sensitive fields (password). Passwords must be **hashed** (BCrypt) before storing.
- Correct status codes: **201** + `Location`, **400** bad data, **409** duplicate, not 200 for everything. See [Designing REST APIs](#spring-8).
- Enforce constraints **in the DB too** (a unique index on email): the `existsByEmail` check has a **race condition**, so also catch `DataIntegrityViolationException` and return 409.
- Test **failure cases**, not just the happy path. See [JUnit 5](#test-junit5) · [How to test a Spring Boot service](#spring-10).

*Note: this code was not run in this environment; run it in your own project before the interview.*

@@@ sp-primary-qualifier-conditional-circular | Spring: @Primary và @Qualifier, bean có điều kiện (@Conditional) và circular dependency. / Spring: @Primary vs @Qualifier, conditional beans (@Conditional) and circular dependencies. | spring | spring,di,primary,qualifier,conditional,circular-dependency,r3guide | qa | Spring và Spring Boot
### Tiếng Việt

**Trả lời ngắn:** Khi có **nhiều bean cùng kiểu**, Spring không biết chọn cái nào nên ném `NoUniqueBeanDefinitionException`. **`@Primary`** đánh dấu bean **mặc định** ưu tiên; **`@Qualifier`** chọn **tường minh** tại chỗ inject và **thắng `@Primary`**. **`@Conditional`** (và các biến thể) chỉ **tạo bean khi điều kiện đúng**, là nền của auto-configuration. **Circular dependency** (A cần B, B cần A) là dấu hiệu thiết kế xấu: constructor injection sẽ báo lỗi, nên **thiết kế lại** thay vì né.

**1. `@Primary` và `@Qualifier`**

```java
interface PaymentGateway { void pay(Money m); }

@Component @Primary class StripeGateway implements PaymentGateway { ... }   // mặc định
@Component("momo") class MomoGateway implements PaymentGateway { ... }

@Service class OrderService {
    OrderService(PaymentGateway gateway) { ... }                      // nhận StripeGateway (@Primary)
}
@Service class WalletService {
    WalletService(@Qualifier("momo") PaymentGateway gateway) { ... }  // chọn tường minh MomoGateway
}
```

- **`@Primary`:** "nếu không nói gì thì dùng bean này", khai báo **ở bean**.
- **`@Qualifier("tên")`:** chọn theo tên/nhãn, khai báo **ở điểm inject**; cụ thể hơn nên thắng `@Primary`. Có thể tạo qualifier tùy biến bằng annotation.
- Inject `List<PaymentGateway>` hoặc `Map<String, PaymentGateway>` để lấy **tất cả**, rất hợp với [Strategy pattern](#jc-solid-examples) (không `if/else`).
- Tên tham số trùng tên bean cũng có thể phân giải, nhưng **mong manh**; đừng dựa vào.

**2. Bean có điều kiện**

```java
@Bean
@ConditionalOnProperty(name = "feature.cache.enabled", havingValue = "true")
CacheManager cacheManager() { ... }

@Bean
@ConditionalOnMissingBean(DataSource.class)       // chỉ tạo nếu người dùng chưa tự định nghĩa
DataSource embeddedDataSource() { ... }
```

Các điều kiện thường dùng: `@ConditionalOnProperty`, `@ConditionalOnClass`/`@ConditionalOnMissingClass` (có/không có thư viện trên classpath), `@ConditionalOnBean`/`@ConditionalOnMissingBean`, `@ConditionalOnWebApplication`, `@Profile("dev")`. Có thể tự viết `Condition`/`@Conditional(MyCondition.class)`.

Đây là cơ chế của **auto-configuration** ("có `DataSource` trên classpath và chưa có bean thì tự cấu hình"): xem [Auto-configuration hoạt động thế nào](#spring-5). `@ConditionalOnMissingBean` cho phép người dùng **ghi đè** cấu hình mặc định.

**3. Circular dependency**

```java
@Service class A { A(B b) { } }
@Service class B { B(A a) { } }     // BeanCurrentlyInCreationException khi khởi động
```

- **Constructor injection:** không thể tạo cả hai (mỗi bên cần bên kia **để được tạo**) nên Spring **báo lỗi** ngay lúc khởi động.
- **Field/setter injection:** từng được Spring giải quyết bằng cách lộ bean "đang tạo dở" (cache cấp ba), nhưng từ **Spring Boot 2.6 mặc định bị cấm** (`spring.main.allow-circular-references=false`); đừng bật lại chỉ để "chạy được".
- **Cách xử lý đúng:**
  1. **Thiết kế lại:** vòng phụ thuộc cho thấy hai class **biết quá nhiều về nhau**. Tách phần dùng chung ra **class thứ ba** (C) mà cả A và B cùng phụ thuộc.
  2. Dùng **sự kiện** (`ApplicationEventPublisher`) để đảo chiều phụ thuộc.
  3. Giải pháp tạm: **`@Lazy`** ở một điểm inject (Spring inject một proxy, chỉ tạo bean thật khi dùng lần đầu), hoặc inject `ObjectProvider<B>`.
- Ví dụ thường gặp: `OrderService` ↔ `CustomerService` gọi qua lại; tách logic chung hoặc để một bên phát event.

**4. Bean lifecycle (nhắc lại ngắn)**

Tạo instance (constructor) → inject phụ thuộc → các `*Aware` → `BeanPostProcessor.postProcessBeforeInitialization` → `@PostConstruct` → `afterPropertiesSet`/`init-method` → `postProcessAfterInitialization` (nơi tạo **proxy AOP/@Transactional**) → **sẵn sàng** → khi đóng context: `@PreDestroy` → `destroy`. Xem [Bean lifecycle và scope](#spring-2) · [IoC và DI](#spring-1) · [@Transactional và proxy](#sp-tx-self-invocation).

**5. Câu trả lời tốt cho phỏng vấn**

"@Primary đặt mặc định ở phía bean, @Qualifier chọn tường minh ở phía inject và thắng @Primary. @Conditional tạo bean theo điều kiện, là cách auto-configuration hoạt động. Circular dependency là mùi thiết kế: mình tách class thứ ba hoặc dùng event, và chỉ dùng @Lazy như giải pháp tạm."

### English

**Short answer:** When there are **several beans of the same type**, Spring cannot choose and throws `NoUniqueBeanDefinitionException`. **`@Primary`** marks the **default** preferred bean; **`@Qualifier`** picks **explicitly** at the injection point and **wins over `@Primary`**. **`@Conditional`** (and its variants) **creates a bean only when a condition holds**, the foundation of auto-configuration. A **circular dependency** (A needs B, B needs A) is a design smell: constructor injection fails, so **redesign** instead of working around it.

**1. `@Primary` vs `@Qualifier`**

```java
interface PaymentGateway { void pay(Money m); }

@Component @Primary class StripeGateway implements PaymentGateway { ... }   // the default
@Component("momo") class MomoGateway implements PaymentGateway { ... }

@Service class OrderService {
    OrderService(PaymentGateway gateway) { ... }                      // receives StripeGateway (@Primary)
}
@Service class WalletService {
    WalletService(@Qualifier("momo") PaymentGateway gateway) { ... }  // explicitly selects MomoGateway
}
```

- **`@Primary`:** "if nothing else is said, use this bean", declared **on the bean**.
- **`@Qualifier("name")`:** choose by name/label, declared **at the injection point**; more specific, so it beats `@Primary`. You can build custom qualifier annotations.
- Inject `List<PaymentGateway>` or `Map<String, PaymentGateway>` to get **all** of them, which suits the [Strategy pattern](#jc-solid-examples) (no `if/else`).
- A parameter name matching a bean name can also resolve it, but this is **fragile**; do not rely on it.

**2. Conditional beans**

```java
@Bean
@ConditionalOnProperty(name = "feature.cache.enabled", havingValue = "true")
CacheManager cacheManager() { ... }

@Bean
@ConditionalOnMissingBean(DataSource.class)       // only if the user has not defined one
DataSource embeddedDataSource() { ... }
```

Common conditions: `@ConditionalOnProperty`, `@ConditionalOnClass`/`@ConditionalOnMissingClass` (library present/absent on the classpath), `@ConditionalOnBean`/`@ConditionalOnMissingBean`, `@ConditionalOnWebApplication`, `@Profile("dev")`. You can write your own `Condition`/`@Conditional(MyCondition.class)`.

This is the mechanism of **auto-configuration** ("a `DataSource` class is on the classpath and no bean exists, so configure one"): see [How auto-configuration works](#spring-5). `@ConditionalOnMissingBean` lets users **override** the defaults.

**3. Circular dependencies**

```java
@Service class A { A(B b) { } }
@Service class B { B(A a) { } }     // BeanCurrentlyInCreationException at startup
```

- **Constructor injection:** neither can be created (each needs the other **to exist first**), so Spring **fails** at startup.
- **Field/setter injection:** Spring used to resolve it by exposing a half-created bean (third-level cache), but since **Spring Boot 2.6 it is forbidden by default** (`spring.main.allow-circular-references=false`); do not re-enable it merely to "make it work".
- **The right fixes:**
  1. **Redesign:** a cycle shows the two classes **know too much about each other**. Extract the shared part into a **third class** (C) that both A and B depend on.
  2. Use **events** (`ApplicationEventPublisher`) to invert a dependency.
  3. Stopgap: **`@Lazy`** on one injection point (Spring injects a proxy and creates the real bean on first use), or inject `ObjectProvider<B>`.
- A common example: `OrderService` ↔ `CustomerService` calling each other; extract shared logic or let one side publish an event.

**4. Bean lifecycle (short reminder)**

Instantiate (constructor) → inject dependencies → `*Aware` callbacks → `BeanPostProcessor.postProcessBeforeInitialization` → `@PostConstruct` → `afterPropertiesSet`/`init-method` → `postProcessAfterInitialization` (where **AOP/@Transactional proxies** are created) → **ready** → on context close: `@PreDestroy` → `destroy`. See [Bean lifecycle and scopes](#spring-2) · [IoC and DI](#spring-1) · [@Transactional and proxies](#sp-tx-self-invocation).

**5. A good interview answer**

"@Primary sets the default on the bean side, @Qualifier selects explicitly on the injection side and wins over @Primary. @Conditional creates beans conditionally, which is how auto-configuration works. A circular dependency is a design smell: I extract a third class or use events, and use @Lazy only as a stopgap."

@@@ ai-legacy-migration | Dùng GenAI để migrate code Java legacy: quy trình an toàn và các rủi ro. / Migrating legacy Java code with GenAI: a safe process and its risks. | ai | genai,legacy,migration,refactoring,testing,r3guide | qa | AI-assisted development
### Tiếng Việt

**Trả lời ngắn:** Không "ném cả repo cho AI dịch". Cách an toàn là **đóng băng hành vi hiện tại bằng test trước**, rồi migrate **từng phần nhỏ**, dùng AI cho phần nó mạnh (hiểu code, sinh test, dịch đơn vị nhỏ) cùng **công cụ xác định (deterministic)** như OpenRewrite cho các thay đổi cơ học, và **con người review** mọi thay đổi. AI giúp **nhanh hơn**, không thay thế việc **chứng minh hành vi không đổi**.

**1. Quy trình đề xuất**

1. **Khảo sát và lập bản đồ:** nhờ AI tóm tắt module, vẽ phụ thuộc, tìm mã chết, liệt kê chức năng. Người xác nhận. Đây là việc AI làm rất tốt, **rủi ro thấp**.
2. **Characterization test (golden master):** viết test ghi lại **hành vi thực tế hiện tại** (kể cả hành vi "lạ"), dùng AI sinh test từ code cũ nhưng **người duyệt**. Đây là lưới an toàn quan trọng nhất.
3. **Migrate tăng dần theo module** (kiểu [strangler](#sd-strangler)): mỗi lần một phạm vi nhỏ, có thể deploy, có thể rollback.
4. **Chia việc:**
   - **Thay đổi cơ học, lặp lại** (javax→jakarta, Java 8→21, Spring Boot nâng cấp, API bị bỏ): dùng **OpenRewrite**/công cụ chính thức, **xác định và lặp lại được**, rẻ hơn và đáng tin hơn LLM.
   - **Thay đổi cần hiểu ngữ cảnh** (tách class lớn, đổi sang record/stream, chuyển framework): dùng AI theo từng **đơn vị nhỏ** kèm interface và test liên quan.
5. **Kiểm chứng tự động:** biên dịch, chạy test, **phân tích tĩnh** (SpotBugs, Sonar), kiểm tra **phụ thuộc**, và nếu có thể **chạy song song bản cũ và mới rồi so kết quả (differential testing)** trên dữ liệu thật đã ẩn danh.
6. **Review bởi người:** đọc diff như đọc code của đồng nghiệp; chú ý logic nghiệp vụ.
7. **Triển khai dần:** feature flag, canary, theo dõi lỗi và số liệu, rollback sẵn sàng.

**2. Rủi ro đặc trưng khi dùng LLM**

- **Hallucination:** bịa API/thư viện không tồn tại hoặc dùng sai chữ ký. Trình biên dịch và test bắt được phần lớn.
- **Thay đổi ngữ nghĩa âm thầm** (nguy hiểm nhất, vì vẫn biên dịch được): tràn số nguyên, xử lý `null`, làm tròn `BigDecimal`, múi giờ/`Date`, thứ tự duyệt `HashMap`, thread safety, xử lý exception, `equals/hashCode`. Characterization test và differential testing là để bắt loại này.
- **Mất ngữ cảnh:** code lớn vượt cửa sổ ngữ cảnh; AI không thấy quy ước và phụ thuộc ẩn. Cung cấp **interface, quy ước, ví dụ** và chia nhỏ.
- **Bảo mật và pháp lý:** **không đưa bí mật, dữ liệu khách hàng, mã nguồn nhạy cảm** vào dịch vụ bên ngoài khi chưa được phép; dùng công cụ được công ty duyệt. Kiểm tra **giấy phép** của mã được sinh ra. Xem [Rủi ro bảo mật của ứng dụng LLM](#ai-security).
- **Quá tin tưởng:** code sinh ra trông hợp lý nhưng sai ở biên; luôn có **bằng chứng** (test, so sánh), không dựa vào "AI nói đúng".

**3. Ví dụ cụ thể (Java 8 + Spring Boot 2 → Java 21 + Spring Boot 3)**

- Cơ học bằng OpenRewrite: nâng phiên bản Spring Boot, đổi `javax.*` thành `jakarta.*`, thay API bị gỡ.
- AI hỗ trợ: giải thích class 3.000 dòng, đề xuất cách tách, sinh test cho method khó hiểu, viết lại vòng lặp thành stream/record **từng chỗ**, soạn tài liệu.
- Người: quyết định kiến trúc, duyệt thay đổi nghiệp vụ, xử lý trường hợp biên và hiệu năng.

**4. Cách kể trong phỏng vấn**

"Mình coi AI như một đồng nghiệp rất nhanh nhưng đôi khi tự tin sai. Mình dựng characterization test trước, dùng công cụ xác định cho thay đổi cơ học, dùng AI cho từng đơn vị nhỏ, rồi kiểm bằng test, phân tích tĩnh và so sánh hành vi, và luôn có review của người cùng triển khai dần." Xem thêm [Quy trình làm việc với AI coding agent](#ai-dev-workflow) · [AI coding agent hoạt động thế nào](#ai-dev-agentic-tools) · [Migrate monolith an toàn](#sd-strangler).

### English

**Short answer:** Do not "throw the whole repo at AI to translate". The safe way is to **freeze current behaviour with tests first**, then migrate **in small pieces**, using AI for what it is good at (understanding code, generating tests, translating small units) together with **deterministic tools** like OpenRewrite for mechanical changes, and **human review** of every change. AI makes you **faster**; it does not replace **proving that behaviour is unchanged**.

**1. Proposed process**

1. **Survey and map:** ask AI to summarise modules, draw dependencies, find dead code, list features. A human confirms. AI is very good here and the **risk is low**.
2. **Characterization tests (golden master):** write tests that capture the **actual current behaviour** (including "odd" behaviour); use AI to generate tests from the old code but have a **human review** them. This is the most important safety net.
3. **Migrate incrementally by module** ([strangler](#sd-strangler) style): small scope each time, deployable, reversible.
4. **Split the work:**
   - **Mechanical, repetitive changes** (javax→jakarta, Java 8→21, Spring Boot upgrades, removed APIs): use **OpenRewrite**/official tooling, which is **deterministic and repeatable**, cheaper and more trustworthy than an LLM.
   - **Changes needing context** (splitting a large class, moving to records/streams, switching frameworks): use AI on **small units** with the relevant interfaces and tests.
5. **Automated verification:** compile, run tests, **static analysis** (SpotBugs, Sonar), **dependency** checks and, where possible, **run old and new side by side and compare outputs (differential testing)** on anonymised real data.
6. **Human review:** read the diff as you would a colleague's code; focus on business logic.
7. **Gradual rollout:** feature flags, canary, monitoring of errors and metrics, rollback ready.

**2. Risks specific to LLMs**

- **Hallucination:** invented APIs/libraries or wrong signatures. The compiler and tests catch most of these.
- **Silent semantic changes** (the most dangerous, because it still compiles): integer overflow, `null` handling, `BigDecimal` rounding, time zones/`Date`, `HashMap` iteration order, thread safety, exception handling, `equals/hashCode`. Characterization and differential tests exist to catch these.
- **Lost context:** large code exceeds the context window; AI cannot see conventions and hidden dependencies. Provide **interfaces, conventions, examples** and chunk the work.
- **Security and legal:** **do not send secrets, customer data or sensitive source** to external services without approval; use company-approved tools. Check the **licence** of generated code. See [Security risks of LLM applications](#ai-security).
- **Over-trust:** generated code looks plausible but fails at the edges; always have **evidence** (tests, comparisons), never "the AI said so".

**3. A concrete example (Java 8 + Spring Boot 2 → Java 21 + Spring Boot 3)**

- Mechanical via OpenRewrite: bump Spring Boot, change `javax.*` to `jakarta.*`, replace removed APIs.
- AI-assisted: explain a 3,000-line class, propose how to split it, generate tests for hard-to-read methods, rewrite loops as streams/records **one place at a time**, draft documentation.
- Humans: decide architecture, approve business-logic changes, handle edge cases and performance.

**4. How to say it in an interview**

"I treat AI as a very fast colleague who is sometimes confidently wrong. I build characterization tests first, use deterministic tools for mechanical changes, use AI on small units, then verify with tests, static analysis and behaviour comparison, always with human review and gradual rollout." See also [Working effectively with an AI coding agent](#ai-dev-workflow) · [How AI coding agents work](#ai-dev-agentic-tools) · [Migrating a monolith safely](#sd-strangler).

@@@ ai-workflow-vs-agentic | Workflow và agentic workflow khác nhau thế nào? Dừng vòng lặp vô hạn, hallucination với RAG và các agent design pattern. / Workflow vs agentic workflow: stopping infinite loops, hallucinations with RAG, and agent design patterns. | ai | genai,agents,workflow,react,rag,hallucination,r3guide | qa | Agents & MCP
### Tiếng Việt

**Trả lời ngắn:** **Workflow** là chuỗi bước **do code định sẵn**, gọi LLM ở những điểm cố định (đường đi **xác định**). **Agent / agentic workflow** là **LLM tự quyết định bước tiếp theo và công cụ nào dùng** trong một vòng lặp cho tới khi xong (đường đi **động**). Workflow **dự đoán được, rẻ, dễ test**; agent **linh hoạt cho bài toán mở** nhưng **tốn hơn, chậm hơn, khó kiểm soát**. Nguyên tắc: **dùng giải pháp đơn giản nhất đủ dùng**; chỉ lên agent khi các bước **không biết trước**.

**1. So sánh**

| | Workflow | Agent (agentic) |
|---|---|---|
| Ai quyết định luồng | **Code** của bạn | **LLM** |
| Số bước | Cố định/biết trước | Biến thiên |
| Ví dụ | Tóm tắt → phân loại → gửi | "Tìm nguyên nhân lỗi và sửa" |
| Độ tin cậy, chi phí | Cao, thấp | Thấp hơn, cao hơn và khó dự đoán |
| Debug/test | Dễ | Khó (phi tuyến, không xác định) |

**2. Các mẫu workflow phổ biến**

- **Prompt chaining:** chuỗi bước, đầu ra bước trước là đầu vào bước sau (có thể thêm cổng kiểm tra giữa các bước).
- **Routing:** phân loại đầu vào rồi chuyển tới prompt/mô hình chuyên biệt.
- **Parallelization:** chạy song song các phần độc lập, hoặc cùng một việc nhiều lần để **bỏ phiếu**.
- **Orchestrator-workers:** một LLM điều phối chia việc động cho các worker.
- **Evaluator-optimizer:** một LLM tạo, một LLM đánh giá và phản hồi, lặp lại.

**3. Các mẫu thiết kế agent**

- **ReAct (Reason + Act):** lặp **suy luận → gọi công cụ → quan sát kết quả → suy luận tiếp**.
- **Plan-and-execute:** lập kế hoạch trước, rồi thực thi từng bước (có thể lập lại kế hoạch).
- **Reflection/self-critique:** agent **tự đánh giá và sửa** đầu ra.
- **Tool use:** gọi hàm/API bên ngoài ([Tool calling](#ai-tool-calling)).
- **Multi-agent:** nhiều agent chuyên biệt phối hợp, có người điều phối ([Subagent và chạy song song](#ai-dev-multi-agent)).
- **Human-in-the-loop:** dừng để **con người duyệt** ở bước rủi ro.

**4. Dừng vòng lặp vô hạn**

Agent có thể **lặp mãi** (gọi cùng công cụ, không tiến triển) và đốt tiền. Bảo vệ **nhiều lớp**, mọi lớp là **code xác định**, không giao cho LLM:

```java
for (int step = 0; step < MAX_STEPS; step++) {                 // 1. giới hạn số bước
    if (budget.tokensUsed() > MAX_TOKENS || clock.elapsed() > MAX_TIME) break;   // 2. ngân sách và thời gian
    Action a = llm.nextAction(state);
    if (a.isFinish()) return a.answer();                       // điều kiện kết thúc rõ ràng
    String key = a.tool() + a.argsHash();
    if (!seen.add(key) && ++repeats > 2) { state.add("Bạn đang lặp lại, thử cách khác hoặc kết thúc"); }  // 3. phát hiện lặp
    state = state.with(tools.execute(a));                      // công cụ có timeout riêng
}
return bestEffortOrEscalate(state);                            // 4. hết giới hạn: trả kết quả tốt nhất hoặc chuyển cho người
```

- **Giới hạn bước, token, thời gian** (cứng). **Phát hiện lặp** (cùng công cụ và tham số), **phát hiện không tiến triển**.
- **Timeout cho từng công cụ**, công cụ **idempotent** và có giới hạn quyền (tránh hậu quả khi lặp).
- Khi chạm giới hạn: **dừng êm**, trả kết quả tốt nhất hoặc **chuyển cho người**; ghi log và cảnh báo.

**5. Hallucination và RAG**

**Hallucination** là LLM tạo ra thông tin **nghe hợp lý nhưng sai**. **RAG** giảm bằng cách **truy xuất tài liệu thật rồi yêu cầu trả lời dựa trên đó** ([RAG hoàn chỉnh](#ai-rag)), nhưng **không loại bỏ hoàn toàn**:

- Truy xuất sai/thiếu đoạn thì LLM vẫn bịa hoặc trả lời sai. Cải thiện bằng **hybrid search + rerank** ([Semantic và keyword search](#ai-semantic-vs-keyword)).
- Prompt: "**chỉ trả lời từ ngữ cảnh; nếu không có thì nói không biết**", yêu cầu **trích dẫn nguồn** để kiểm chứng.
- **Kiểm tra sau**: so khớp câu trả lời với đoạn nguồn, dùng công cụ cho dữ kiện/tính toán (không để LLM tự tính), **structured output** có schema, bước **đánh giá** riêng, và **đánh giá offline** bằng bộ câu hỏi mẫu.
- Với việc rủi ro cao: **người duyệt**.

**6. Cách chọn**

Bắt đầu bằng **một lời gọi LLM tốt (kèm RAG)**; lên **workflow** khi cần nhiều bước ổn định; chỉ dùng **agent** khi bài toán mở và chấp nhận chi phí, độ trễ, rủi ro. Xem [Đưa LLM lên production](#ai-production) · [Bảo mật LLM](#ai-security).

*Ghi chú: đoạn mã là minh họa ý tưởng, không phải thư viện cụ thể.*

### English

**Short answer:** A **workflow** is a **code-defined sequence of steps** that calls the LLM at fixed points (a **deterministic** path). An **agent / agentic workflow** lets **the LLM decide the next step and which tool to use** in a loop until done (a **dynamic** path). Workflows are **predictable, cheap and testable**; agents are **flexible for open-ended problems** but **costlier, slower and harder to control**. Principle: **use the simplest solution that works**; move to an agent only when the steps are **not known in advance**.

**1. Comparison**

| | Workflow | Agent (agentic) |
|---|---|---|
| Who decides the flow | **Your code** | **The LLM** |
| Number of steps | Fixed/known | Variable |
| Example | Summarise → classify → send | "Find the cause of the bug and fix it" |
| Reliability, cost | High, low | Lower, higher and unpredictable |
| Debugging/testing | Easy | Hard (non-linear, non-deterministic) |

**2. Common workflow patterns**

- **Prompt chaining:** a sequence where one step's output feeds the next (optionally with gates between steps).
- **Routing:** classify the input and send it to a specialised prompt/model.
- **Parallelization:** run independent parts in parallel, or the same task several times to **vote**.
- **Orchestrator-workers:** an orchestrating LLM splits the work dynamically among workers.
- **Evaluator-optimizer:** one LLM generates, another evaluates and gives feedback, repeat.

**3. Agent design patterns**

- **ReAct (Reason + Act):** loop **reason → call a tool → observe → reason again**.
- **Plan-and-execute:** make a plan first, then execute step by step (re-plan if needed).
- **Reflection/self-critique:** the agent **evaluates and corrects** its own output.
- **Tool use:** call external functions/APIs ([Tool calling](#ai-tool-calling)).
- **Multi-agent:** several specialised agents cooperate under a coordinator ([Subagents and parallel agents](#ai-dev-multi-agent)).
- **Human-in-the-loop:** pause for **human approval** at risky steps.

**4. Stopping infinite loops**

An agent can **loop forever** (calling the same tool with no progress) and burn money. Protect it with **layered, deterministic code** that never relies on the LLM:

```java
for (int step = 0; step < MAX_STEPS; step++) {                 // 1. step limit
    if (budget.tokensUsed() > MAX_TOKENS || clock.elapsed() > MAX_TIME) break;   // 2. budget and time
    Action a = llm.nextAction(state);
    if (a.isFinish()) return a.answer();                       // explicit termination condition
    String key = a.tool() + a.argsHash();
    if (!seen.add(key) && ++repeats > 2) { state.add("You are repeating yourself; try another approach or finish"); }  // 3. loop detection
    state = state.with(tools.execute(a));                      // each tool has its own timeout
}
return bestEffortOrEscalate(state);                            // 4. limit reached: best result or hand over to a human
```

- **Hard limits** on steps, tokens and time. **Loop detection** (same tool and arguments) and **no-progress detection**.
- **Per-tool timeouts**, **idempotent** tools with limited permissions (so repeats do little harm).
- On hitting a limit: **stop gracefully**, return the best result or **escalate to a human**; log and alert.

**5. Hallucinations and RAG**

A **hallucination** is when the LLM produces **plausible-sounding but wrong** information. **RAG** reduces it by **retrieving real documents and requiring answers based on them** ([Complete RAG](#ai-rag)), but it **does not eliminate it**:

- If retrieval returns the wrong or missing passages the LLM may still invent or answer wrongly. Improve with **hybrid search + rerank** ([Semantic vs keyword search](#ai-semantic-vs-keyword)).
- Prompt: "**answer only from the context; if it is not there, say you do not know**", and require **citations** so answers can be verified.
- **Post-checks**: match the answer against source passages, use tools for facts/calculations (do not let the LLM compute), **structured output** with a schema, a separate **evaluation** step, and **offline evaluation** on a sample question set.
- For high-risk work: **human review**.

**6. How to choose**

Start with **one good LLM call (with RAG)**; move to a **workflow** when you need several stable steps; use an **agent** only for open-ended problems where the cost, latency and risk are acceptable. See [Taking an LLM feature to production](#ai-production) · [LLM security](#ai-security).

*Note: the code is an illustration of the idea, not a specific library.*

@@@ api-rest-maturity-openapi | REST maturity model (Richardson), OpenAPI và thiết kế API-first. / The REST maturity model (Richardson), OpenAPI and API-first design. | arch | rest,openapi,api-first,hateoas,swagger,contract,r3guide | qa | System design
### Tiếng Việt

**Trả lời ngắn:** **Richardson Maturity Model** chia mức độ "REST" của một API thành **4 mức (0-3)**: 0 một endpoint duy nhất, 1 có **tài nguyên**, 2 dùng đúng **HTTP method và mã trạng thái**, 3 có **HATEOAS** (response chứa liên kết hành động tiếp theo). Phần lớn API thực tế dừng ở **mức 2**, và đó là điểm cân bằng hợp lý. **OpenAPI** là **đặc tả chuẩn mô tả API** (YAML/JSON); **API-first** là **thiết kế và thống nhất hợp đồng OpenAPI trước, rồi mới viết code**.

**1. Bốn mức của Richardson**

| Mức | Đặc điểm | Ví dụ |
|---|---|---|
| **0** | Một URL, thường chỉ `POST`, hành động nằm trong body (kiểu RPC/SOAP) | `POST /api` với `{"action":"getUser","id":7}` |
| **1** | **Tài nguyên** có URL riêng | `/users/7`, `/orders/12/items` (nhưng vẫn chỉ POST) |
| **2** | Dùng đúng **HTTP verb** (GET đọc, POST tạo, PUT/PATCH sửa, DELETE xóa) và **mã trạng thái** (200, 201, 204, 400, 404, 409) | `GET /users/7` → 200; `POST /users` → 201 |
| **3** | **HATEOAS**: response kèm **liên kết** tới thao tác/tài nguyên liên quan | `{"id":7,"_links":{"self":"/users/7","orders":"/users/7/orders"}}` |

**HATEOAS** giúp client **khám phá** API và server đổi URL mà ít phá client, nhưng làm response phức tạp hơn và **ít được dùng** trong thực tế (Spring HATEOAS hỗ trợ). Khi được hỏi, nói rõ: "phần lớn API của mình ở mức 2".

**2. Nguyên tắc ở mức 2 (đáng nhớ)**

Danh từ số nhiều cho tài nguyên (`/orders`), **động từ là HTTP method**, **idempotent**: GET/PUT/DELETE an toàn khi gọi lại, POST thì không (dùng `Idempotency-Key`); mã trạng thái đúng; **phiên bản hóa** (`/v1` hoặc header); **phân trang, lọc, sắp xếp**; định dạng lỗi thống nhất (`ProblemDetail`). Xem [Thiết kế và phiên bản hóa REST API](#spring-8) · [REST có luôn stateless?](#arch-rest) · [Xử lý exception toàn cục](#sp-global-exception-handling).

**3. OpenAPI**

Đặc tả mô tả endpoint, tham số, schema request/response, mã lỗi, bảo mật, bằng YAML:

```yaml
openapi: 3.0.3
info: { title: User API, version: 1.0.0 }
paths:
  /users:
    post:
      summary: Create a user
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/CreateUser' }
      responses:
        '201': { description: Created }
        '400': { description: Validation error }
components:
  schemas:
    CreateUser:
      type: object
      required: [name, email]
      properties:
        name:  { type: string }
        email: { type: string, format: email }
```

Từ một file OpenAPI có thể **sinh tài liệu** (Swagger UI, Redoc), **sinh client/server stub** (openapi-generator), **mock server**, và **kiểm tra hợp đồng**. Trong Spring Boot, thư viện **springdoc-openapi** sinh đặc tả từ code tại `/v3/api-docs` và giao diện ở `/swagger-ui.html` (Swagger là tên cũ của bộ công cụ, OpenAPI là tên đặc tả).

**4. API-first (contract-first) và code-first**

| | **API-first** | **Code-first** |
|---|---|---|
| Bắt đầu từ | **Hợp đồng OpenAPI** | Code (controller), sinh spec từ code |
| Ưu | Các team **làm song song** (front-end dùng mock từ spec), **review hợp đồng sớm**, nhất quán, sinh stub tránh lệch | Nhanh với dự án nhỏ, ít bước |
| Nhược | Cần kỷ luật, công cụ sinh code | Spec có thể **lệch** khỏi hành vi thật, hợp đồng ít được review |

Quy trình API-first điển hình: **(1)** thiết kế spec cùng các bên liên quan; **(2)** review và lint spec (Spectral); **(3)** sinh **interface server** và **client**, dựng **mock**; **(4)** cài đặt interface; **(5)** **contract testing** (Pact, hoặc kiểm tra response khớp spec) trong CI; **(6)** quản lý phiên bản và thay đổi **tương thích ngược** (chỉ thêm, không đổi/xóa field).

**5. Câu trả lời tốt cho phỏng vấn**

"API của mình ở mức 2 Richardson: tài nguyên, đúng verb và status code, lỗi nhất quán; HATEOAS chỉ dùng khi thật sự cần. Mình theo API-first: thống nhất hợp đồng OpenAPI trước để front-end và back-end làm song song, sinh stub và kiểm tra hợp đồng trong CI để spec không lệch khỏi code."

### English

**Short answer:** The **Richardson Maturity Model** grades how "RESTful" an API is in **4 levels (0-3)**: 0 a single endpoint, 1 has **resources**, 2 uses proper **HTTP methods and status codes**, 3 has **HATEOAS** (responses contain links to the next actions). Most real APIs stop at **level 2**, a sensible balance. **OpenAPI** is the **standard specification for describing an API** (YAML/JSON); **API-first** means **designing and agreeing the OpenAPI contract first, then writing code**.

**1. The four Richardson levels**

| Level | Characteristic | Example |
|---|---|---|
| **0** | One URL, usually only `POST`, the action is in the body (RPC/SOAP style) | `POST /api` with `{"action":"getUser","id":7}` |
| **1** | **Resources** have their own URLs | `/users/7`, `/orders/12/items` (but still just POST) |
| **2** | Proper **HTTP verbs** (GET read, POST create, PUT/PATCH update, DELETE remove) and **status codes** (200, 201, 204, 400, 404, 409) | `GET /users/7` → 200; `POST /users` → 201 |
| **3** | **HATEOAS**: responses include **links** to related actions/resources | `{"id":7,"_links":{"self":"/users/7","orders":"/users/7/orders"}}` |

**HATEOAS** lets clients **discover** the API and lets the server change URLs with less client breakage, but it makes responses more complex and is **rarely used** in practice (Spring HATEOAS supports it). When asked, say plainly: "most of my APIs are at level 2".

**2. Level-2 principles worth remembering**

Plural nouns for resources (`/orders`), **verbs are HTTP methods**, **idempotency**: GET/PUT/DELETE are safe to retry, POST is not (use an `Idempotency-Key`); correct status codes; **versioning** (`/v1` or a header); **pagination, filtering, sorting**; a consistent error format (`ProblemDetail`). See [Designing and versioning REST APIs](#spring-8) · [Is REST always stateless?](#arch-rest) · [Global exception handling](#sp-global-exception-handling).

**3. OpenAPI**

The spec describes endpoints, parameters, request/response schemas, error codes and security, in YAML:

```yaml
openapi: 3.0.3
info: { title: User API, version: 1.0.0 }
paths:
  /users:
    post:
      summary: Create a user
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: '#/components/schemas/CreateUser' }
      responses:
        '201': { description: Created }
        '400': { description: Validation error }
components:
  schemas:
    CreateUser:
      type: object
      required: [name, email]
      properties:
        name:  { type: string }
        email: { type: string, format: email }
```

From one OpenAPI file you can **generate documentation** (Swagger UI, Redoc), **client/server stubs** (openapi-generator), a **mock server**, and **contract checks**. In Spring Boot, **springdoc-openapi** generates the spec from code at `/v3/api-docs` with a UI at `/swagger-ui.html` (Swagger is the older name of the toolset, OpenAPI is the name of the specification).

**4. API-first (contract-first) vs code-first**

| | **API-first** | **Code-first** |
|---|---|---|
| Starts from | **The OpenAPI contract** | Code (controllers), spec generated from code |
| Pros | Teams **work in parallel** (front-end uses a mock from the spec), **early contract review**, consistency, generated stubs prevent drift | Fast for small projects, fewer steps |
| Cons | Needs discipline and codegen tooling | The spec can **drift** from real behaviour, the contract gets less review |

A typical API-first flow: **(1)** design the spec with stakeholders; **(2)** review and lint it (Spectral); **(3)** generate **server interfaces** and **clients**, spin up a **mock**; **(4)** implement the interface; **(5)** **contract testing** (Pact, or checking responses against the spec) in CI; **(6)** manage versions and **backward-compatible** changes (add only, never change/remove fields).

**5. A good interview answer**

"My APIs are at Richardson level 2: resources, correct verbs and status codes, consistent errors; HATEOAS only when it is truly needed. I work API-first: agree the OpenAPI contract up front so front-end and back-end work in parallel, generate stubs and check the contract in CI so the spec cannot drift from the code."

@@@ sec-jwt-create | Tạo và kiểm tra JWT: cấu trúc, chữ ký HS256 và RS256, các claim và lỗi thường gặp. / Creating and validating a JWT: structure, HS256 vs RS256 signatures, claims and common mistakes. | security | jwt,hmac,signature,claims,rs256,r3guide | qa | Auth & token
### Tiếng Việt

**Trả lời ngắn:** JWT gồm **3 phần mã hóa Base64URL ngăn bởi dấu chấm**: `header.payload.signature`. Để **tạo**: dựng header (`alg`, `typ`) và payload (các **claim** như `sub`, `iss`, `aud`, `exp`), mã hóa Base64URL, rồi **ký** chuỗi `header.payload` bằng khóa bí mật (HS256) hoặc khóa riêng (RS256). Để **kiểm tra**: tính lại chữ ký và so sánh, rồi kiểm `exp`, `iss`, `aud`. **Payload chỉ được mã hóa Base64, không bí mật**, ai cũng đọc được; chữ ký chỉ đảm bảo **không bị sửa**.

**1. Tự tạo JWT HS256 bằng Java thuần (đã chạy, JDK 21)**

```java
byte[] key = "my-secret-key-at-least-32-bytes-long!!".getBytes(UTF_8);
String header  = b64("{\"alg\":\"HS256\",\"typ\":\"JWT\"}");
String payload = b64("{\"sub\":\"42\",\"role\":\"USER\",\"exp\":1900000000}");

Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(key, "HmacSHA256"));
String signature = b64(mac.doFinal((header + "." + payload).getBytes(UTF_8)));
String jwt = header + "." + payload + "." + signature;
// b64 = Base64.getUrlEncoder().withoutPadding().encodeToString(...)
```

Kết quả: JWT có **3 phần**; header mã hóa ra `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`. Tính lại chữ ký với cùng khóa cho **kết quả khớp** (verify ok = true). **Thử sửa payload** thành `"role":"ADMIN"` mà giữ chữ ký cũ: chữ ký tính lại **không khớp** (tampered verifies = **false**), nên server từ chối. Đó chính là giá trị của chữ ký. Lưu ý khi so sánh chữ ký hãy dùng **so sánh thời gian hằng số** (`MessageDigest.isEqual`) để tránh tấn công timing.

**2. Dùng thư viện trong ứng dụng thật (không tự viết)**

Spring Security (Nimbus) hoặc JJWT. Ví dụ JJWT (chưa chạy trong môi trường này):

```java
String token = Jwts.builder()
    .subject("42").issuer("auth.example.com").audience().add("orders-api").and()
    .claim("roles", List.of("USER"))
    .issuedAt(new Date()).expiration(Date.from(Instant.now().plus(15, ChronoUnit.MINUTES)))
    .signWith(secretKey)                         // HS256 với khóa đủ dài
    .compact();

Claims claims = Jwts.parser().verifyWith(secretKey).requireIssuer("auth.example.com")
    .build().parseSignedClaims(token).getPayload();   // ném exception nếu sai chữ ký/hết hạn
```

Với Spring Security resource server, chỉ cần cấu hình `oauth2ResourceServer().jwt()` và `issuer-uri`/`jwk-set-uri`; framework tự kiểm chữ ký, `exp`, `iss`. Xem [Kiến trúc Spring Security](#sp-security-architecture).

**3. HS256 và RS256**

| | **HS256** (HMAC) | **RS256** (RSA) |
|---|---|---|
| Khóa | **Một khóa bí mật chung** để ký và kiểm | **Khóa riêng ký**, **khóa công khai kiểm** |
| Ai kiểm tra được | Mọi bên giữ khóa (cũng ký được) | Ai có khóa công khai, **không ký được** |
| Phù hợp | Một hệ thống nhỏ, cùng bên phát và kiểm | **Nhiều service** cùng kiểm token do một auth server phát (phát hành khóa công khai qua **JWKS**) |

**4. Claim chuẩn**

`sub` (chủ thể), `iss` (bên phát hành), `aud` (đối tượng nhận), `exp` (hết hạn), `nbf` (chưa hiệu lực trước), `iat` (thời điểm phát), `jti` (id duy nhất, dùng để thu hồi/chống phát lại); cộng thêm claim tùy chỉnh (`roles`, `tenant`).

**5. Lỗi thường gặp**

- **Tin `alg` trong header:** tấn công `alg=none` hoặc đổi RS256→HS256 (dùng khóa công khai làm khóa HMAC). Luôn **chỉ định thuật toán cho phép** phía server.
- **Không kiểm `exp`, `iss`, `aud`.** **Khóa HS256 yếu/ngắn** (cần ≥ 256 bit ngẫu nhiên, không phải một từ đơn giản).
- **Nhét dữ liệu nhạy cảm** vào payload. **Token sống lâu** không thu hồi được: dùng **access token ngắn hạn + refresh token**, xem [JWT và thu hồi](#sec-jwt) · [Vòng đời token](#sec-token-lifecycle).
- Lưu token ở nơi dễ bị XSS: cân nhắc cookie `HttpOnly`+`SameSite` ([XSS và CSRF](#sec-xss-csrf)).

### English

**Short answer:** A JWT has **three Base64URL-encoded parts separated by dots**: `header.payload.signature`. To **create** one: build the header (`alg`, `typ`) and payload (**claims** like `sub`, `iss`, `aud`, `exp`), Base64URL-encode them, then **sign** the string `header.payload` with a secret key (HS256) or a private key (RS256). To **validate**: recompute the signature and compare, then check `exp`, `iss`, `aud`. **The payload is only Base64-encoded, not secret**; anyone can read it, and the signature only guarantees it has **not been altered**.

**1. Creating an HS256 JWT by hand in plain Java (run, JDK 21)**

```java
byte[] key = "my-secret-key-at-least-32-bytes-long!!".getBytes(UTF_8);
String header  = b64("{\"alg\":\"HS256\",\"typ\":\"JWT\"}");
String payload = b64("{\"sub\":\"42\",\"role\":\"USER\",\"exp\":1900000000}");

Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(key, "HmacSHA256"));
String signature = b64(mac.doFinal((header + "." + payload).getBytes(UTF_8)));
String jwt = header + "." + payload + "." + signature;
// b64 = Base64.getUrlEncoder().withoutPadding().encodeToString(...)
```

Result: the JWT has **3 parts**; the header encodes to `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`. Recomputing the signature with the same key **matches** (verify ok = true). **Changing the payload** to `"role":"ADMIN"` while keeping the old signature: the recomputed signature **does not match** (tampered verifies = **false**), so the server rejects it. That is exactly the value of the signature. Note: compare signatures with a **constant-time comparison** (`MessageDigest.isEqual`) to avoid timing attacks.

**2. Using a library in real applications (do not write your own)**

Spring Security (Nimbus) or JJWT. A JJWT example (not run in this environment):

```java
String token = Jwts.builder()
    .subject("42").issuer("auth.example.com").audience().add("orders-api").and()
    .claim("roles", List.of("USER"))
    .issuedAt(new Date()).expiration(Date.from(Instant.now().plus(15, ChronoUnit.MINUTES)))
    .signWith(secretKey)                         // HS256 with a long enough key
    .compact();

Claims claims = Jwts.parser().verifyWith(secretKey).requireIssuer("auth.example.com")
    .build().parseSignedClaims(token).getPayload();   // throws on a bad signature/expiry
```

With a Spring Security resource server just configure `oauth2ResourceServer().jwt()` and `issuer-uri`/`jwk-set-uri`; the framework validates the signature, `exp` and `iss` itself. See [Spring Security architecture](#sp-security-architecture).

**3. HS256 vs RS256**

| | **HS256** (HMAC) | **RS256** (RSA) |
|---|---|---|
| Key | **One shared secret** to sign and verify | **Private key signs**, **public key verifies** |
| Who can verify | Anyone holding the key (who can also sign) | Anyone with the public key, who **cannot sign** |
| Suits | A small system where issuer and verifier are the same party | **Many services** verifying tokens from one auth server (publish the public key via **JWKS**) |

**4. Standard claims**

`sub` (subject), `iss` (issuer), `aud` (audience), `exp` (expiry), `nbf` (not valid before), `iat` (issued at), `jti` (unique id, used for revocation/replay protection); plus custom claims (`roles`, `tenant`).

**5. Common mistakes**

- **Trusting the `alg` in the header:** the `alg=none` attack or switching RS256→HS256 (using the public key as an HMAC key). Always **fix the allowed algorithm** on the server.
- **Not checking `exp`, `iss`, `aud`.** **Weak/short HS256 keys** (needs ≥ 256 random bits, not a simple word).
- **Putting sensitive data** in the payload. **Long-lived tokens** cannot be revoked: use **short-lived access tokens + refresh tokens**, see [JWT and revocation](#sec-jwt) · [Token lifecycle](#sec-token-lifecycle).
- Storing tokens where XSS can steal them: consider `HttpOnly`+`SameSite` cookies ([XSS and CSRF](#sec-xss-csrf)).

@@@ db-load-thousands-rows | Một truy vấn load hàng nghìn dòng chạy chậm: tối ưu từng bước thế nào? / A query loading thousands of rows is slow: how do you optimise it step by step? | data | performance,pagination,keyset,jpa,projection,streaming,r3guide | qa | Database
### Tiếng Việt

**Trả lời ngắn:** Đừng đoán, **đo trước** để biết thời gian nằm ở đâu: **DB thực thi**, **truyền qua mạng**, hay **ánh xạ sang object ở ứng dụng**. Sau đó theo thứ tự: **(1) lấy ít dòng hơn** (lọc, phân trang), **(2) lấy ít cột hơn** (projection, không `SELECT *`), **(3) làm query nhanh hơn** (index, tránh N+1), **(4) xử lý theo luồng/lô** thay vì nạp hết vào bộ nhớ, **(5) tính trước/cache** khi dữ liệu lặp lại. Câu hỏi thật sự là "**người dùng có cần tất cả hàng nghìn dòng cùng lúc không?**"; thường là không.

**1. Đo trước**

- `EXPLAIN (ANALYZE, BUFFERS)` (PostgreSQL) để xem plan: quét tuần tự hay dùng index, số dòng ước lượng/thực tế, thời gian từng bước. Bật **slow query log**.
- Tách thời gian: **thực thi trong DB**, **lấy dữ liệu qua mạng**, **ORM tạo object**, **serialize JSON**. Trong ứng dụng, bật log SQL và đếm **số câu lệnh mỗi request** (dấu hiệu N+1). Xem [Query chậm ở production](#database-13) · [Tối ưu SQL](#db-query-optimization).

**2. Lấy ít dòng hơn**

- Thêm **điều kiện lọc** đúng chỗ, **phân trang**. Với trang sâu, **`OFFSET` chậm dần** vì DB vẫn phải quét và bỏ các dòng đầu. Dùng **keyset (seek) pagination**:

```sql
-- OFFSET: trang 5000 phải bỏ 100.000 dòng
SELECT id, name FROM orders ORDER BY id LIMIT 20 OFFSET 100000;
-- Keyset: dùng id cuối của trang trước, tận dụng index, ổn định về tốc độ
SELECT id, name FROM orders WHERE id > :lastId ORDER BY id LIMIT 20;
```

- Có thể **giới hạn số dòng tối đa** của API và buộc client lọc.

**3. Lấy ít cột hơn**

- Tránh `SELECT *` và tránh nạp cả **entity** khi chỉ cần vài cột. Dùng **projection/DTO**: `SELECT new com.x.OrderSummary(o.id, o.total) FROM Order o` hoặc interface projection của Spring Data. Với cột lớn (BLOB/TEXT) càng quan trọng.
- Với **đọc để hiển thị**, entity được Hibernate **theo dõi (dirty checking)** rất tốn: dùng `@Transactional(readOnly = true)`, hoặc `StatelessSession`, hoặc DTO.

**4. Làm query nhanh hơn**

- **Index** phù hợp cho cột trong `WHERE`/`JOIN`/`ORDER BY` (index **tổng hợp** theo thứ tự cột đúng, **covering index** để khỏi đọc bảng). Tránh hàm trên cột làm vô hiệu index (`WHERE LOWER(email) = ...` cần index biểu thức).
- **N+1:** nạp 1.000 đơn rồi mỗi đơn truy vấn thêm khách hàng = 1.001 câu lệnh. Sửa bằng `JOIN FETCH`, `@EntityGraph`, `@BatchSize`/`hibernate.default_batch_fetch_size`. Xem [N+1](#jpa-16).
- Cập nhật **thống kê** (`ANALYZE`), kiểm tra join order, tránh `OR`/`LIKE '%x'` không dùng được index.

**5. Xử lý theo luồng và theo lô**

- Cần xử lý **toàn bộ** (báo cáo, export): đừng `findAll()` đưa hàng triệu object vào heap (gây `OutOfMemoryError`, xem [OOM](#jvm-oom-production)). Dùng **streaming/cursor** (`Stream<T>` của Spring Data trong transaction, `JdbcTemplate` với `RowCallbackHandler`, `setFetchSize`) hoặc xử lý theo **lô** theo keyset (mỗi lô 500-1.000 dòng).
- **Ghi/cập nhật hàng loạt:** `JDBC batch`, `hibernate.jdbc.batch_size`, không từng dòng một.

**6. Tính trước, cache, tách tải**

- Dữ liệu tổng hợp lặp lại: **materialized view**, bảng tổng hợp cập nhật định kỳ, hoặc **cache** (Redis) với TTL ([Chiến lược cache](#cache-patterns)).
- Tác vụ nặng cho người dùng chờ: chuyển sang **job bất đồng bộ** và trả file/thông báo khi xong. **Read replica** cho báo cáo để không ảnh hưởng giao dịch.
- Nén response, **chỉ trả field cần**. Xem [Điểm nghẽn khi tải tăng](#sd-bottleneck).

**7. Cách trả lời trong phỏng vấn**

"Mình đo trước bằng EXPLAIN ANALYZE và log số câu lệnh để biết nút cổ chai ở DB, mạng hay ánh xạ. Sau đó giảm dòng bằng lọc và keyset pagination, giảm cột bằng DTO projection, sửa index và N+1, và nếu phải xử lý hết thì stream hoặc chia lô thay vì nạp vào bộ nhớ. Cuối cùng cân nhắc cache hoặc tính trước nếu dữ liệu lặp lại. Mình cũng hỏi xem người dùng có thật sự cần hàng nghìn dòng cùng lúc." 

*Ghi chú: mã mang tính minh họa, chưa chạy trên một CSDL cụ thể.*

### English

**Short answer:** Do not guess, **measure first** to see where the time goes: **DB execution**, **network transfer**, or **mapping into objects in the application**. Then in order: **(1) fetch fewer rows** (filter, paginate), **(2) fetch fewer columns** (projection, no `SELECT *`), **(3) make the query faster** (indexes, avoid N+1), **(4) process as a stream/in batches** instead of loading everything into memory, **(5) precompute/cache** when data repeats. The real question is "**does the user need all those thousands of rows at once?**"; usually not.

**1. Measure first**

- `EXPLAIN (ANALYZE, BUFFERS)` (PostgreSQL) to read the plan: sequential scan vs index, estimated vs actual rows, time per step. Turn on the **slow query log**.
- Split the time: **execution in the DB**, **fetching over the network**, **ORM object creation**, **JSON serialisation**. In the app, enable SQL logging and count **statements per request** (a sign of N+1). See [A slow query in production](#database-13) · [SQL optimisation](#db-query-optimization).

**2. Fetch fewer rows**

- Add the right **filter conditions** and **pagination**. For deep pages **`OFFSET` gets slower** because the DB still scans and discards the earlier rows. Use **keyset (seek) pagination**:

```sql
-- OFFSET: page 5000 must skip 100,000 rows
SELECT id, name FROM orders ORDER BY id LIMIT 20 OFFSET 100000;
-- Keyset: use the last id of the previous page, uses the index, stable speed
SELECT id, name FROM orders WHERE id > :lastId ORDER BY id LIMIT 20;
```

- Also **cap the maximum rows** an API returns and force clients to filter.

**3. Fetch fewer columns**

- Avoid `SELECT *` and avoid loading whole **entities** when you need a few columns. Use **projections/DTOs**: `SELECT new com.x.OrderSummary(o.id, o.total) FROM Order o` or Spring Data interface projections. It matters even more for large columns (BLOB/TEXT).
- For **read-only display**, entities tracked by Hibernate (**dirty checking**) are costly: use `@Transactional(readOnly = true)`, or `StatelessSession`, or DTOs.

**4. Make the query faster**

- Proper **indexes** for columns in `WHERE`/`JOIN`/`ORDER BY` (**composite** indexes in the right column order, **covering indexes** to avoid reading the table). Avoid functions on columns that defeat indexes (`WHERE LOWER(email) = ...` needs an expression index).
- **N+1:** loading 1,000 orders and then querying each order's customer = 1,001 statements. Fix with `JOIN FETCH`, `@EntityGraph`, `@BatchSize`/`hibernate.default_batch_fetch_size`. See [N+1](#jpa-16).
- Refresh **statistics** (`ANALYZE`), check join order, avoid `OR`/`LIKE '%x'` that cannot use indexes.

**5. Process as a stream and in batches**

- If you must process **everything** (reports, exports): do not `findAll()` millions of objects into the heap (causing `OutOfMemoryError`, see [OOM](#jvm-oom-production)). Use **streaming/cursors** (Spring Data's `Stream<T>` inside a transaction, `JdbcTemplate` with `RowCallbackHandler`, `setFetchSize`) or process in **batches** by keyset (500-1,000 rows per batch).
- **Bulk writes/updates:** `JDBC batch`, `hibernate.jdbc.batch_size`, never row by row.

**6. Precompute, cache, offload**

- Repeated aggregates: a **materialized view**, a periodically refreshed summary table, or a **cache** (Redis) with a TTL ([Cache strategies](#cache-patterns)).
- Heavy work the user waits for: move to an **asynchronous job** and deliver a file/notification when done. **Read replicas** for reporting so transactions are not affected.
- Compress responses and **return only the needed fields**. See [Bottlenecks under load](#sd-bottleneck).

**7. How to answer in an interview**

"I measure first with EXPLAIN ANALYZE and a count of statements to see whether the bottleneck is the DB, the network or the mapping. Then I reduce rows with filters and keyset pagination, reduce columns with DTO projections, fix indexes and N+1, and if everything must be processed I stream or batch instead of loading into memory. Finally I consider caching or precomputing if data repeats. I also ask whether users really need thousands of rows at once."

*Note: the code is illustrative and was not run on a specific database.*

@@@ k8s-helm | Helm là gì? Chart, values, release và vai trò trong triển khai Kubernetes. / What is Helm? Charts, values, releases and its role in Kubernetes deployment. | devops | helm,kubernetes,deployment,gitops,r3guide | qa | Docker và Kubernetes
### Tiếng Việt

**Trả lời ngắn:** **Helm là trình quản lý gói (package manager) cho Kubernetes**. Thay vì viết và `kubectl apply` hàng chục file YAML (Deployment, Service, ConfigMap, Ingress...) cho từng môi trường, bạn đóng gói chúng thành một **chart** dùng **template**, rồi cấu hình bằng **`values.yaml`**. Mỗi lần cài là một **release** có **phiên bản và lịch sử**, nên **nâng cấp và rollback** bằng một lệnh.

**1. Khái niệm**

- **Chart:** gói gồm `Chart.yaml` (tên, phiên bản), `values.yaml` (giá trị mặc định), thư mục `templates/` (YAML có placeholder) và có thể có chart phụ thuộc.
- **Values:** tham số cấu hình ghi đè khi cài; **mỗi môi trường một file** (`values-dev.yaml`, `values-prod.yaml`).
- **Release:** một lần cài một chart vào cluster với một tên, có số revision.
- **Repository:** nơi lưu và chia sẻ chart (chart công khai như PostgreSQL, Redis, Kafka).

**2. Template và values**

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: {{ .Release.Name }}-orders }
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: orders
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

```yaml
# values-prod.yaml
replicaCount: 6
image: { repository: registry.example.com/orders, tag: "1.8.2" }
resources: { requests: { cpu: 500m, memory: 512Mi }, limits: { memory: 1Gi } }
```

**3. Lệnh thường dùng**

```bash
helm install orders ./orders-chart -f values-prod.yaml -n prod     # cài
helm upgrade orders ./orders-chart -f values-prod.yaml --set image.tag=1.8.3   # nâng cấp
helm history orders           # xem các revision
helm rollback orders 2        # quay về revision 2
helm template ./orders-chart -f values-prod.yaml    # xem YAML đã render (không cài)
helm lint ./orders-chart
```

`helm upgrade --install` làm việc idempotent trong CI/CD. `--atomic` tự rollback nếu nâng cấp thất bại.

**4. Vì sao dùng Helm**

- **Tái sử dụng:** một chart cho nhiều service/môi trường, chỉ khác values.
- **Quản lý phiên bản và rollback**, theo dõi cái gì đang chạy.
- **Cài phần mềm có sẵn** (database, Kafka, monitoring) từ chart cộng đồng.
- **Hook** (chạy job migrate DB trước/sau khi nâng cấp), kiểm thử release (`helm test`).

**5. Hạn chế và lưu ý**

- Template YAML dễ **phức tạp và khó đọc** (logic điều kiện/vòng lặp lẫn trong YAML); giữ chart đơn giản.
- **Không đưa bí mật** vào `values.yaml` đưa lên Git; dùng **Secret** được quản lý (Sealed Secrets, External Secrets, Vault).
- Thay thế/bổ sung: **Kustomize** (overlay không template, có sẵn trong `kubectl`), và triển khai kiểu **GitOps** (Argo CD, Flux) dùng Helm/Kustomize làm nguồn khai báo từ Git.
- Helm 3 không còn Tiller (an toàn hơn so với Helm 2).

**6. Trong quy trình CI/CD**

Pipeline build image, đẩy lên registry, rồi `helm upgrade --install` với tag mới (hoặc cập nhật tag trong repo GitOps để Argo CD đồng bộ). Kết hợp với [Probe liveness/readiness](#docker-k8s-14) để rollout êm và [Rollout strategy](#cicd-5). Xem [Pod, Deployment, Service, Ingress](#docker-k8s-13) · [Dockerfile cho Java](#docker-k8s-12) · [Resource và scale](#docker-k8s-15).

*Ghi chú: các đoạn trên theo tài liệu Helm, chưa chạy trong môi trường này.*

### English

**Short answer:** **Helm is the package manager for Kubernetes**. Instead of writing and `kubectl apply`-ing dozens of YAML files (Deployment, Service, ConfigMap, Ingress...) for every environment, you package them as a **chart** using **templates** and configure it with **`values.yaml`**. Each install is a **release** with **versions and history**, so you **upgrade and roll back** with one command.

**1. Concepts**

- **Chart:** a package with `Chart.yaml` (name, version), `values.yaml` (defaults), a `templates/` directory (YAML with placeholders) and possibly dependency charts.
- **Values:** configuration parameters overridden at install time; **one file per environment** (`values-dev.yaml`, `values-prod.yaml`).
- **Release:** one installation of a chart into the cluster under a name, with a revision number.
- **Repository:** where charts are stored and shared (public charts like PostgreSQL, Redis, Kafka).

**2. Templates and values**

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: {{ .Release.Name }}-orders }
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: orders
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources: {{- toYaml .Values.resources | nindent 12 }}
```

```yaml
# values-prod.yaml
replicaCount: 6
image: { repository: registry.example.com/orders, tag: "1.8.2" }
resources: { requests: { cpu: 500m, memory: 512Mi }, limits: { memory: 1Gi } }
```

**3. Common commands**

```bash
helm install orders ./orders-chart -f values-prod.yaml -n prod     # install
helm upgrade orders ./orders-chart -f values-prod.yaml --set image.tag=1.8.3   # upgrade
helm history orders           # list revisions
helm rollback orders 2        # go back to revision 2
helm template ./orders-chart -f values-prod.yaml    # show rendered YAML (no install)
helm lint ./orders-chart
```

`helm upgrade --install` is idempotent in CI/CD. `--atomic` rolls back automatically if the upgrade fails.

**4. Why use Helm**

- **Reuse:** one chart for many services/environments, differing only in values.
- **Versioning and rollback**, and visibility of what is running.
- **Installing ready-made software** (databases, Kafka, monitoring) from community charts.
- **Hooks** (run a DB migration job before/after an upgrade), release tests (`helm test`).

**5. Limits and cautions**

- YAML templates become **complex and hard to read** (conditionals/loops mixed into YAML); keep charts simple.
- **Never put secrets** in a `values.yaml` committed to Git; use managed **Secrets** (Sealed Secrets, External Secrets, Vault).
- Alternatives/complements: **Kustomize** (template-free overlays, built into `kubectl`), and **GitOps** deployment (Argo CD, Flux) using Helm/Kustomize as the declarative source in Git.
- Helm 3 no longer has Tiller (safer than Helm 2).

**6. In a CI/CD pipeline**

The pipeline builds the image, pushes it to the registry, then runs `helm upgrade --install` with the new tag (or updates the tag in the GitOps repo so Argo CD syncs). Combine with [liveness/readiness probes](#docker-k8s-14) for smooth rollouts and [rollout strategies](#cicd-5). See [Pod, Deployment, Service, Ingress](#docker-k8s-13) · [Dockerfile for Java](#docker-k8s-12) · [Resources and scaling](#docker-k8s-15).

*Note: these snippets follow the Helm documentation and were not run in this environment.*

@@@ kafka-managed | Managed Kafka (MSK, Confluent Cloud...) so với tự vận hành Kafka: chọn thế nào? / Managed Kafka (MSK, Confluent Cloud...) vs self-hosted Kafka: how do you choose? | messaging | kafka,managed-service,msk,confluent,operations,r3guide | qa | Kafka và messaging
### Tiếng Việt

**Trả lời ngắn:** **Managed Kafka** là dịch vụ do nhà cung cấp **vận hành cụm Kafka** (cấp máy chủ, cài đặt, vá lỗi, nhân bản đa vùng sẵn sàng, giám sát hạ tầng), còn bạn **chỉ dùng**. Ví dụ: **Amazon MSK**, **Confluent Cloud**, Aiven, và Azure Event Hubs (hỗ trợ giao thức Kafka). **Đánh đổi:** bạn **bớt gánh nặng vận hành** nhưng **tốn phí cao hơn tính theo giá hạ tầng thô, ít kiểm soát chi tiết hơn** và phụ thuộc nhà cung cấp. Với đa số đội không có chuyên gia Kafka, managed là lựa chọn **mặc định hợp lý**.

**1. Việc nhà cung cấp lo và việc bạn vẫn phải lo**

| Nhà cung cấp lo | **Bạn vẫn sở hữu** |
|---|---|
| Máy chủ/broker, cài đặt, nâng cấp, vá bảo mật | **Thiết kế topic**: số partition, replication factor, retention, compaction |
| Nhân bản đa AZ, thay broker hỏng | **Producer/consumer**: idempotency, retry, DLQ, [xử lý trùng và thứ tự](#kafka-consumer-crash-idempotent) |
| Mở rộng dung lượng lưu trữ (tùy dịch vụ), sao lưu hạ tầng | **Schema** (Avro/Protobuf + schema registry), tương thích phiên bản |
| Giám sát mức hạ tầng | **Theo dõi consumer lag**, cảnh báo, ACL/quyền theo topic, mạng, chi phí |

Managed **không giải quyết** thiết kế sai (partition key kém, consumer chậm, không idempotent).

**2. Tiêu chí chọn**

- **Năng lực vận hành:** tự vận hành Kafka (broker, KRaft/ZooKeeper, rebalancing, nâng cấp không downtime, dung lượng đĩa) cần người có kinh nghiệm. Thiếu người thì chọn managed.
- **Chi phí:** managed đắt hơn máy chủ thô; với lưu lượng rất lớn và đội mạnh, **tự vận hành có thể rẻ hơn**. Tính cả **chi phí nhân sự** và **chi phí mạng** (truyền dữ liệu giữa AZ/vùng).
- **Kiểm soát và tính năng:** managed có **giới hạn cấu hình** và độ trễ cập nhật phiên bản; một số tính năng (ví dụ tiered storage, connector được quản lý, ksqlDB) tùy nhà cung cấp.
- **Tuân thủ và vị trí dữ liệu:** yêu cầu về vùng, mã hóa, kiểm toán, mạng riêng.
- **Phụ thuộc nhà cung cấp:** dùng **API Kafka chuẩn** để có thể chuyển đổi; tránh gắn chặt vào tính năng riêng.
- **Kết nối:** cùng mạng với ứng dụng (VPC peering, **PrivateLink**), tránh đi qua Internet công cộng.

**3. Kết nối từ Spring Boot (ví dụ xác thực SASL/SSL)**

```yaml
spring:
  kafka:
    bootstrap-servers: b-1.cluster.example.amazonaws.com:9096,b-2...:9096
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: SCRAM-SHA-512            # MSK có thể dùng SCRAM hoặc IAM
      sasl.jaas.config: org.apache.kafka.common.security.scram.ScramLoginModule required username="${KAFKA_USER}" password="${KAFKA_PASS}";
    producer: { acks: all, properties: { enable.idempotence: true } }
```

Thông tin đăng nhập lấy từ **secret manager**, không đặt trong mã nguồn. Cơ chế xác thực cụ thể (SCRAM, **IAM**, API key, mTLS) phụ thuộc dịch vụ; hãy **xem tài liệu của nhà cung cấp**.

**4. Điều cần nói khi phỏng vấn**

"Mình dùng managed Kafka để giảm gánh nặng vận hành, nhưng vẫn chịu trách nhiệm thiết kế topic, partition key, consumer idempotent, DLQ, và theo dõi lag. Mình chọn tự vận hành chỉ khi có đội chuyên trách và lưu lượng đủ lớn để bù chi phí." Xem thêm [Khi nào dùng Kafka](#kafka-use-cases) · [Topic, partition, consumer group](#kafka-10) · [Kafka và RabbitMQ](#kafka-15) · [DLQ](#kafka-13).

*Ghi chú: tên dịch vụ và cơ chế xác thực có thể thay đổi; kiểm tra tài liệu mới nhất của nhà cung cấp.*

### English

**Short answer:** **Managed Kafka** is a service where the provider **operates the Kafka cluster** (provisioning servers, installation, patching, multi-AZ replication, infrastructure monitoring) and you **just use it**. Examples: **Amazon MSK**, **Confluent Cloud**, Aiven, and Azure Event Hubs (which supports the Kafka protocol). **Trade-off:** you get **less operational burden** but pay **more than raw infrastructure, have less fine-grained control** and depend on the provider. For most teams without Kafka experts, managed is a **sensible default**.

**1. What the provider handles and what you still own**

| The provider handles | **You still own** |
|---|---|
| Servers/brokers, installation, upgrades, security patches | **Topic design**: partition count, replication factor, retention, compaction |
| Multi-AZ replication, replacing failed brokers | **Producers/consumers**: idempotency, retries, DLQ, [handling duplicates and ordering](#kafka-consumer-crash-idempotent) |
| Storage scaling (depends on the service), infrastructure backups | **Schemas** (Avro/Protobuf + schema registry), version compatibility |
| Infrastructure-level monitoring | **Monitoring consumer lag**, alerts, per-topic ACLs, networking, cost |

Managed does **not fix** bad design (poor partition keys, slow consumers, no idempotency).

**2. Selection criteria**

- **Operational capability:** self-hosting Kafka (brokers, KRaft/ZooKeeper, rebalancing, zero-downtime upgrades, disk capacity) needs experienced people. If you lack them, choose managed.
- **Cost:** managed costs more than raw servers; at very high throughput with a strong team, **self-hosting can be cheaper**. Include **staff cost** and **network cost** (data transfer between AZs/regions).
- **Control and features:** managed offers **limited configuration** and lags behind on versions; some features (tiered storage, managed connectors, ksqlDB) vary by provider.
- **Compliance and data location:** region, encryption, audit, private networking requirements.
- **Vendor lock-in:** stick to the **standard Kafka API** so you can switch; avoid tying yourself to proprietary features.
- **Connectivity:** same network as your apps (VPC peering, **PrivateLink**), avoiding the public Internet.

**3. Connecting from Spring Boot (an example with SASL/SSL authentication)**

```yaml
spring:
  kafka:
    bootstrap-servers: b-1.cluster.example.amazonaws.com:9096,b-2...:9096
    properties:
      security.protocol: SASL_SSL
      sasl.mechanism: SCRAM-SHA-512            # MSK can use SCRAM or IAM
      sasl.jaas.config: org.apache.kafka.common.security.scram.ScramLoginModule required username="${KAFKA_USER}" password="${KAFKA_PASS}";
    producer: { acks: all, properties: { enable.idempotence: true } }
```

Credentials come from a **secret manager**, never from source code. The exact authentication mechanism (SCRAM, **IAM**, API key, mTLS) depends on the service; **check the provider's documentation**.

**4. What to say in an interview**

"I use managed Kafka to cut the operational burden, but I remain responsible for topic design, partition keys, idempotent consumers, DLQs and lag monitoring. I would self-host only with a dedicated team and enough throughput to offset the cost." See also [When to use Kafka](#kafka-use-cases) · [Topics, partitions, consumer groups](#kafka-10) · [Kafka vs RabbitMQ](#kafka-15) · [DLQ](#kafka-13).

*Note: service names and authentication mechanisms can change; check the provider's latest documentation.*

@@@ eng-pi-planning | PI Planning (SAFe) là gì? Và các nghi thức Agile mà một developer tham gia. / What is PI Planning (SAFe), and which Agile ceremonies does a developer take part in? | behavioral | agile,scrum,safe,pi-planning,ceremonies,r3guide | qa | Engineering practice (EPAM rapid-fire)
### Tiếng Việt

**Trả lời ngắn:** **PI Planning** là sự kiện lập kế hoạch **mặt đối mặt (hoặc trực tuyến) kéo dài khoảng 2 ngày** trong **SAFe (Scaled Agile Framework)**, ở đó **tất cả các team trong một "Agile Release Train"** (khoảng 50-125 người) cùng lập kế hoạch cho **một Program Increment (PI)**, thường **8-12 tuần** (khoảng 5 iteration/sprint). Kết quả là **mục tiêu PI (PI objectives)** của từng team, một **bảng phụ thuộc (program board)** và một cam kết chung của cả train.

**1. Cấu trúc điển hình của PI Planning**

- **Ngày 1:** trình bày **tầm nhìn và ưu tiên kinh doanh**, kiến trúc; các team **lập kế hoạch nháp** theo iteration (chọn việc, ước lượng theo năng lực), **xác định phụ thuộc** giữa các team; cuối ngày có **bản rà soát nháp**.
- **Ngày 2:** quản lý rà soát, các team **chỉnh kế hoạch**, **quản lý rủi ro theo ROAM** (Resolved, Owned, Accepted, Mitigated), rồi **bỏ phiếu độ tự tin (confidence vote, "fist of five")**: nếu độ tự tin thấp thì **lập kế hoạch lại**.
- **Đầu ra:** mục tiêu PI có **giá trị kinh doanh** gán điểm, **program board** thể hiện phụ thuộc, và danh sách rủi ro.

**2. Vai trò của developer trong PI Planning**

- **Ước lượng** công sức và **xác định năng lực** (capacity) của team, trừ thời gian nghỉ phép và việc khác.
- **Nêu rõ phụ thuộc** vào team khác (API, dữ liệu, môi trường) và **rủi ro kỹ thuật** sớm.
- **Chia nhỏ** feature thành story có thể làm trong một iteration; cam kết **thực tế**, không "nhồi" quá tải.

**3. Các nghi thức Agile/Scrum (ôn nhanh)**

| Nghi thức | Mục đích | Developer làm gì |
|---|---|---|
| **Sprint planning** | Chọn việc cho sprint | Ước lượng, nhận story, hỏi làm rõ |
| **Daily stand-up** (~15 phút) | Đồng bộ, lộ **vướng mắc** | Hôm qua làm gì, hôm nay làm gì, đang bị chặn gì |
| **Backlog refinement** | Làm rõ và chia nhỏ story sắp tới | Đặt câu hỏi, đánh giá độ phức tạp |
| **Sprint review/demo** | Trình bày kết quả cho stakeholder | Demo, nhận phản hồi |
| **Retrospective** | Cải tiến quy trình | Nêu điều tốt/chưa tốt, đề xuất hành động |

Khái niệm liên quan: **Definition of Done**, **velocity**, **story point**, **burndown**, vai trò **Product Owner**, **Scrum Master**. Xem [SDLC và vì sao thường chọn Agile](#eng-sdlc-agile) · [TDD, BDD và test pyramid](#eng-testing).

**4. Cách trả lời tốt**

Nói được **ngữ cảnh** (SAFe dùng khi nhiều team phối hợp, chủ yếu ở doanh nghiệp lớn/outsourcing có nhiều đội), **kết quả** (mục tiêu PI và phụ thuộc) và **đóng góp của developer** (ước lượng thực tế, nêu phụ thuộc/rủi ro sớm). Nếu bạn **chưa từng tham gia** PI Planning, hãy nói thật và trình bày bạn hiểu mục đích thế nào, đồng thời nêu kinh nghiệm Agile/Scrum thực tế của mình (ví dụ ở DXC). SAFe cũng bị **phê bình** là nặng nghi thức; có thể đề cập sự cân bằng nếu được hỏi.

### English

**Short answer:** **PI Planning** is a **face-to-face (or virtual) planning event, about 2 days long**, in **SAFe (Scaled Agile Framework)** where **all the teams in an "Agile Release Train"** (roughly 50-125 people) plan **one Program Increment (PI)**, usually **8-12 weeks** (about 5 iterations/sprints). The outputs are each team's **PI objectives**, a **dependency board (program board)** and a shared commitment from the whole train.

**1. Typical structure of PI Planning**

- **Day 1:** presentation of the **business vision and priorities** and architecture; teams make a **draft plan** per iteration (choose work, estimate against capacity) and **identify dependencies** between teams; there is a **draft plan review** at the end of the day.
- **Day 2:** management review, teams **adjust their plans**, **manage risks with ROAM** (Resolved, Owned, Accepted, Mitigated), then a **confidence vote ("fist of five")**: if confidence is low, **re-plan**.
- **Outputs:** PI objectives with **business value** scores, a **program board** showing dependencies, and a risk list.

**2. A developer's role in PI Planning**

- **Estimate** effort and work out the team's **capacity** (minus leave and other duties).
- **Call out dependencies** on other teams (APIs, data, environments) and **technical risks** early.
- **Break features down** into stories that fit an iteration; commit **realistically**, without overloading.

**3. Agile/Scrum ceremonies (quick review)**

| Ceremony | Purpose | What a developer does |
|---|---|---|
| **Sprint planning** | Choose work for the sprint | Estimate, take stories, ask clarifying questions |
| **Daily stand-up** (~15 min) | Sync and surface **blockers** | What I did yesterday, what I do today, what blocks me |
| **Backlog refinement** | Clarify and split upcoming stories | Ask questions, assess complexity |
| **Sprint review/demo** | Show results to stakeholders | Demo, take feedback |
| **Retrospective** | Improve the process | Share what went well/badly, propose actions |

Related concepts: **Definition of Done**, **velocity**, **story points**, **burndown**, the **Product Owner** and **Scrum Master** roles. See [SDLC and why Agile is usually preferred](#eng-sdlc-agile) · [TDD, BDD and the test pyramid](#eng-testing).

**4. How to answer well**

Convey the **context** (SAFe is used when many teams coordinate, mostly in large enterprises/outsourcing firms with many teams), the **outcome** (PI objectives and dependencies) and the **developer's contribution** (realistic estimates, flagging dependencies/risks early). If you have **never taken part** in PI Planning, say so honestly and explain that you understand its purpose, while describing your real Agile/Scrum experience (for example at DXC). SAFe is also **criticised** as ceremony-heavy; mention the balance if asked.

@@@ sec-gdpr-pii | GDPR và PII: nguyên tắc, quyền của chủ thể dữ liệu và cách một backend hiện thực hóa. / GDPR and PII: principles, data-subject rights and how a backend implements them. | security | gdpr,pii,privacy,compliance,data-protection,r3guide | qa | Cryptography
### Tiếng Việt

**Trả lời ngắn:** **PII (Personally Identifiable Information)** là dữ liệu **nhận dạng được một cá nhân** (tên, email, số điện thoại, địa chỉ, số định danh, IP, dữ liệu vị trí...). **GDPR** là quy định bảo vệ dữ liệu của **EU** (áp dụng cả với công ty ngoài EU xử lý dữ liệu của người dùng EU), đặt ra **nguyên tắc xử lý**, **quyền của chủ thể dữ liệu** và **nghĩa vụ của bên kiểm soát/xử lý** (phạt nặng khi vi phạm). Với một backend, nghĩa là **thu thập tối thiểu, bảo vệ, cho phép truy cập/xóa, và ghi nhận mọi thứ**.

**1. Nguyên tắc xử lý dữ liệu (tóm tắt)**

Hợp pháp, công bằng và minh bạch; **giới hạn mục đích**; **tối thiểu hóa dữ liệu** (chỉ thu thập cái cần); **chính xác**; **giới hạn thời gian lưu trữ**; **toàn vẹn và bảo mật**; **trách nhiệm giải trình** (chứng minh được sự tuân thủ). Phải có **cơ sở pháp lý** (đồng ý, hợp đồng, nghĩa vụ pháp lý, lợi ích chính đáng...).

**2. Quyền của chủ thể dữ liệu**

Quyền **truy cập** dữ liệu của mình, **chỉnh sửa**, **xóa ("quyền được lãng quên")**, **hạn chế xử lý**, **di chuyển dữ liệu (portability)**, **phản đối**, và rút lại sự đồng ý. Hệ thống phải trả lời yêu cầu trong khung thời gian quy định (thường **một tháng**).

**3. Hiện thực hóa kỹ thuật trong backend**

- **Biết dữ liệu nằm ở đâu:** kiểm kê PII (data map), phân loại mức độ nhạy cảm. Không biết thì không bảo vệ và không xóa được.
- **Tối thiểu hóa:** đừng thu thập và đừng log thứ không cần.
- **Mã hóa** khi lưu (at rest) và khi truyền (TLS); mã hóa/băm **trường nhạy cảm**; quản lý khóa bằng KMS. Xem [Bảo vệ PII khi lưu mà vẫn tìm kiếm được](#sec-pii).
- **Giả danh hóa (pseudonymisation), tokenization, masking:** thay định danh bằng token; **che dữ liệu trong log và môi trường dev/test**.
- **Kiểm soát truy cập và nhật ký kiểm toán:** ai xem/sửa PII khi nào ([Phân quyền](#sec-rbac-abac)).
- **Lưu trữ có thời hạn:** tự động **xóa hoặc ẩn danh** sau thời gian cần thiết (TTL, job dọn dẹp).
- **Quyền xóa:** xóa ở **mọi nơi dữ liệu được sao chép**: DB chính, replica, cache, search index, data warehouse, **sao lưu**, và các hệ thống hạ nguồn. Với dữ liệu bất biến như **log sự kiện Kafka**, dùng **crypto-shredding** (mã hóa mỗi người dùng bằng khóa riêng, xóa khóa thì dữ liệu không đọc được) hoặc không đưa PII vào sự kiện (chỉ id).
- **Xuất dữ liệu (portability/access):** endpoint hoặc job gom dữ liệu của một người theo định dạng máy đọc được (JSON/CSV).
- **Chuyển dữ liệu ra ngoài EU** cần cơ chế hợp pháp; chú ý **vị trí lưu dữ liệu (data residency)** của dịch vụ cloud.
- **Thông báo vi phạm:** báo cơ quan quản lý trong **72 giờ** kể từ khi biết, nên cần quy trình phát hiện và phản ứng sự cố.
- **Privacy by design/default** và **DPIA** (đánh giá tác động) cho xử lý rủi ro cao; có thể cần **DPO**.

**4. Với Việt Nam**

Việt Nam có **Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân** (có hiệu lực từ **1/7/2023**) với các khái niệm tương tự (đồng ý, quyền chủ thể dữ liệu, dữ liệu nhạy cảm, đánh giá tác động). Nếu làm việc cho khách hàng nước ngoài, thường phải đáp ứng cả yêu cầu của khách (GDPR) lẫn luật địa phương; hãy **kiểm tra văn bản mới nhất**.

**5. Cách trả lời trong phỏng vấn**

"PII là dữ liệu định danh cá nhân; GDPR đặt ra nguyên tắc và quyền của người dùng. Ở backend mình tối thiểu hóa dữ liệu, mã hóa và che trong log, kiểm soát truy cập kèm audit log, đặt thời hạn lưu trữ, và thiết kế để đáp ứng yêu cầu truy cập và xóa ở mọi nơi dữ liệu được sao chép, gồm cả Kafka và backup bằng crypto-shredding." Đây là thông tin kỹ thuật, **không phải tư vấn pháp lý**.

### English

**Short answer:** **PII (Personally Identifiable Information)** is data that **identifies an individual** (name, email, phone, address, ID numbers, IP address, location data...). **GDPR** is the **EU** data-protection regulation (it also applies to non-EU companies processing EU users' data) setting **processing principles**, **data-subject rights** and **obligations for controllers/processors** (with heavy fines). For a backend, it means **collect the minimum, protect it, support access/erasure, and record everything**.

**1. Processing principles (summary)**

Lawfulness, fairness and transparency; **purpose limitation**; **data minimisation** (collect only what is needed); **accuracy**; **storage limitation**; **integrity and confidentiality**; **accountability** (be able to demonstrate compliance). You need a **lawful basis** (consent, contract, legal obligation, legitimate interest...).

**2. Data-subject rights**

The right to **access** their data, **rectify** it, **erase it ("right to be forgotten")**, **restrict processing**, **data portability**, **object**, and withdraw consent. The system must respond within the required time (generally **one month**).

**3. Technical implementation in a backend**

- **Know where the data is:** inventory PII (a data map), classify sensitivity. You cannot protect or delete what you do not know about.
- **Minimise:** do not collect or log what you do not need.
- **Encrypt** at rest and in transit (TLS); encrypt/hash **sensitive fields**; manage keys with a KMS. See [Protecting PII at rest while keeping it searchable](#sec-pii).
- **Pseudonymisation, tokenisation, masking:** replace identifiers with tokens; **mask data in logs and in dev/test environments**.
- **Access control and audit logs:** who viewed/changed PII and when ([Authorization](#sec-rbac-abac)).
- **Retention limits:** automatically **delete or anonymise** after the necessary period (TTLs, cleanup jobs).
- **Right to erasure:** delete in **every place the data is copied**: primary DB, replicas, caches, search indexes, data warehouse, **backups**, and downstream systems. For immutable data like a **Kafka event log**, use **crypto-shredding** (encrypt each user's data with its own key; deleting the key makes it unreadable) or keep PII out of events (ids only).
- **Data export (portability/access):** an endpoint or job that gathers one person's data in a machine-readable format (JSON/CSV).
- **Transfers outside the EU** need a lawful mechanism; mind the **data residency** of cloud services.
- **Breach notification:** notify the regulator within **72 hours** of becoming aware, so you need detection and incident-response processes.
- **Privacy by design/default** and a **DPIA** (impact assessment) for high-risk processing; a **DPO** may be required.

**4. For Vietnam**

Vietnam has **Decree 13/2023/ND-CP on personal data protection** (in force since **1 July 2023**) with similar concepts (consent, data-subject rights, sensitive data, impact assessment). When working for foreign clients you usually need to meet both the client's requirements (GDPR) and local law; **check the latest texts**.

**5. How to answer in an interview**

"PII is personally identifying data; GDPR sets principles and user rights. In the backend I minimise data, encrypt and mask it in logs, control access with audit logs, set retention limits, and design so access and erasure requests can be fulfilled everywhere data is copied, including Kafka and backups via crypto-shredding." This is technical information, **not legal advice**.
