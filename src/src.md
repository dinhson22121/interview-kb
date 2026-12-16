# Backend Interview KB

Nov 17, 2026 · @Dinh Son

## Cách dùng tài liệu

Kho kiến thức gom câu hỏi và câu trả lời mẫu cho phỏng vấn Senior Backend (Java/Go), dùng chung cho nhiều công ty: HR screening, technical (Java, Spring, database, microservices, system design, CI/CD, coding) và behavioral. Quy trình và trọng tâm riêng của từng công ty nằm ở mục Công ty. Câu hỏi và câu trả lời viết bằng tiếng Anh vì bạn sẽ phải nói bằng tiếng Anh; ghi chú viết bằng tiếng Việt.

- **Trước mỗi cuộc phỏng vấn:** đọc trang của công ty đó để biết vòng nào nặng (coding, system design hay kiến thức Java) rồi ôn theo tag tương ứng.
- **Chỗ trong ngoặc vuông `[...]`** là thông tin chỉ bạn biết (số liệu, tên công cụ, sự cố thật). Hãy điền bằng sự thật, đừng dùng nguyên câu mẫu.
- **Cách luyện:** che câu trả lời, nói to trong 60–90 giây, ghi âm, rồi so lại. Câu mẫu là khung ý, không phải để học thuộc.
- **Khi bị hỏi vặn:** nêu trade-off và ví dụ từ dự án thật (Opswat, DXC) thay vì lặp lại định nghĩa.

## HR screening

Vòng này kiểm tra tiếng Anh, độ khớp với vị trí và kỳ vọng lương; trả lời ngắn, rõ, không đi sâu kỹ thuật.

**Q1. Tell me about yourself.**

"I'm a backend engineer with about five years of experience, mainly in Java and Spring Boot, plus two years of Go. I spent three years at DXC Technology building life insurance platforms for clients such as Shinhan Life, MapLife and MetLife. Then I moved to Opswat, where I worked on an endpoint management platform in the cybersecurity domain. My strengths are API design, microservices and working directly with international stakeholders. I'm now looking for a senior role where I can own larger parts of a system and mentor others."

*Ghi chú: giữ dưới 90 giây, kết thúc bằng lý do hợp với công ty đang phỏng vấn. Với công ty product (Grab, Axon) nhấn vào ownership và quy mô; với công ty dịch vụ (EPAM, mgm) nhấn vào kinh nghiệm làm với khách hàng nước ngoài.*

**Q2. Why did you leave your last company?**

"I left Opswat in August 2026 because \[lý do thật, nói trung tính: muốn phạm vi lớn hơn / thay đổi tổ chức / ...\]. I used the time since then to \[việc đã làm: ôn system design, luyện tiếng Anh, làm side project\]. I'm now ready to commit to a long-term role."

*Ghi chú: không chê công ty cũ. Chuẩn bị sẵn câu giải thích khoảng trống từ tháng 8 đến nay, vì gần như chắc chắn sẽ bị hỏi.*

**Q3. Why do you want to join our company?**

"Three reasons. First, \[điều cụ thể về sản phẩm hoặc khách hàng của công ty\], which matches what I want to work on. Second, my background fits: \[kinh nghiệm liên quan nhất\]. Third, \[văn hóa kỹ thuật / lộ trình phát triển / quy mô hệ thống\], which matters to me at the senior level."

*Ghi chú theo công ty:*

- *EPAM, mgm: dự án cho khách hàng toàn cầu, đa domain; bạn có 3 năm làm outsourcing cho khách hàng nước ngoài ở DXC.*
- *Grab: hệ thống quy mô Đông Nam Á, ownership end-to-end; bạn đã dùng Go và Java ở môi trường production.*
- *Axon: sản phẩm có sứ mệnh rõ (an toàn công cộng), domain bảo mật; bạn có kinh nghiệm nền tảng cybersecurity ở Opswat.*

**Q4. What are you looking for in your next role?**

"A senior backend role where I own features end to end, take part in design decisions, and help less experienced engineers. I'd like to stay hands-on with Java and cloud-native systems."

**Q5. What is your experience working with international clients or teams?**

"At DXC I worked on projects for Korean and international insurers. I joined requirement clarification calls, wrote technical documentation in English and handled production support with client teams. At Opswat the engineering organization was international, so English was the working language for \[design reviews / tickets / stand-ups\]."

**Q6. What is your salary expectation?**

"Based on my experience and the senior level of this role, I'm expecting around \[con số hoặc khoảng của bạn\] gross per month. I'm open to discussing the whole package."

*Ghi chú: tra mức lương thị trường trước và nêu một khoảng, cận dưới là mức bạn chấp nhận được.*

**Q7. When can you start? Are you interviewing elsewhere?**

"I can start \[ngay / trong vòng X tuần\]. I'm in discussions with a few other companies, but this role is one of my top choices because of \[lý do cụ thể\]."

**Q8. Are you open to working on a project chosen after you join, or in a different time zone?**

"Yes. I'm flexible about the domain. For time zones, I can overlap with \[EU/US\] hours for meetings as long as it's planned. I'd like to know the expected overlap for the project."

**Q9. What is your strongest technology, and your weakest?**

"My strongest area is Java with Spring Boot and relational databases. An area I'm actively improving is CI/CD: I've used pipelines daily, and recently I built a full pipeline myself with GitHub Actions, Docker and Kubernetes to understand each stage."

*Ghi chú: chỉ nói câu cuối sau khi bạn đã thực sự dựng pipeline đó.*

## Technical: Java core, JVM, concurrency

Đây là nhóm câu hỏi xuất hiện nhiều nhất; người hỏi thường đi từ định nghĩa sang "bên trong hoạt động thế nào" và "bạn đã gặp ở đâu".

### Collections và ngôn ngữ

**Q1. How does HashMap work internally?**


**Tiếng Việt**

**Nó là gì?** HashMap là một cái tủ có nhiều ngăn. Bạn đưa tên (key), nó bỏ đồ (value) vào đúng ngăn, lần sau tìm lại rất nhanh.

**Ví dụ đời thường:** tủ hồ sơ có 16 ngăn đánh số. Muốn cất hồ sơ "Nam", bạn tính một con số từ chữ "Nam" rồi bỏ vào ngăn có số đó. Lần sau tìm "Nam", bạn tính lại đúng số đó và tới đúng ngăn, không phải lục cả tủ.

**Thành phần:**
- Một mảng các ngăn (bucket), mặc định 16 ngăn.
- Mỗi món hàng là một node gồm key, value và một chỉ dẫn tới món kế tiếp trong cùng ngăn.
- Ngưỡng đầy 0,75: đầy 75% thì tủ to gấp đôi.

**Nó chạy ra sao:**
1. Tính số từ key để chọn ngăn.
2. Nếu ngăn đã có đồ (va chạm), xếp thêm vào cuối danh sách trong ngăn.
3. Ngăn quá đông (từ 8 món trở lên) thì đổi cách xếp thành cây cho nhanh hơn.
4. Đầy thì mua tủ gấp đôi và chia lại đồ.

```java
Map<String, Integer> tuoi = new HashMap<>();
tuoi.put("Nam", 20);        // cất vào đúng ngăn
System.out.println(tuoi.get("Nam"));  // 20, tìm rất nhanh
```

**Ưu điểm:** tìm, thêm, xóa nhanh (gần như ngay lập tức). Được phép một key là null.

**Nhược điểm:** hai người cùng lục tủ một lúc có thể làm hỏng. Cách tính số kém làm đồ dồn vào một ngăn, chậm như lục cả danh sách. Nếu đổi tên hồ sơ sau khi đã cất thì sẽ không tìm thấy nữa.

**Nên dùng khi nào:** mặc định khi chỉ một luồng làm việc với map. Biết trước số lượng thì tạo sẵn tủ đủ lớn để khỏi phải mua tủ mới liên tục.

**English**

**What it is:** a cabinet with many drawers. You give a name (the key), it puts an item (the value) in the right drawer, and you can find it fast later.

**Everyday example:** a filing cabinet with 16 numbered drawers. To file "Nam", you compute a number from the word "Nam" and put the folder in that drawer. To find it later, you compute the same number and go straight there.

**Components:**
- An array of drawers (buckets), 16 by default.
- Each item is a node with a key, a value and a pointer to the next item in the same drawer.
- A fill threshold of 0.75: at 75% full, the cabinet doubles in size.

**How it runs:**
1. Compute a number from the key to pick a drawer.
2. If the drawer already has something (a collision), add to the end of the list in that drawer.
3. If a drawer gets crowded (8 or more items), switch to a tree, which is faster to search.
4. When full, buy a cabinet twice as big and move the items.

```java
Map<String, Integer> ages = new HashMap<>();
ages.put("Nam", 20);                  // file into the right drawer
System.out.println(ages.get("Nam"));  // 20, found quickly
```

**Pros:** adding, finding and removing are very fast (almost instant). One null key is allowed.

**Cons:** two people searching and filing at the same time can corrupt it. A poor way of computing the number puts everything in one drawer, which is as slow as scanning a list. If you change a folder's name after filing it, you will never find it again.

**When to use:** the default map when one thread uses it. If you know the size up front, create a cabinet big enough so it never has to grow.

**Q2. HashMap vs ConcurrentHashMap vs Collections.synchronizedMap?**


**Tiếng Việt**

**Nó là gì?** Ba cách dùng map khi nhiều người (luồng) cùng dùng một lúc.

**Ví dụ đời thường:** một cuốn sổ ghi điểm trong lớp.
- **HashMap:** sổ để trên bàn, ai cũng có thể viết đè lên nhau. Nhanh nhưng dễ rối.
- **ConcurrentHashMap:** mỗi trang có một cái kẹp riêng. Hai bạn ghi hai trang khác nhau thì không phải chờ nhau.
- **synchronizedMap:** cả cuốn sổ chỉ có một cây bút. Ai muốn ghi hay đọc đều phải xếp hàng chờ cây bút.

```java
Map<String, Integer> diem = Collections.synchronizedMap(new HashMap<>());
// mọi thao tác đều chờ cùng một khóa
```

**Thành phần:**
- HashMap: không có khóa.
- ConcurrentHashMap: khóa từng ô nhỏ, và dùng phép "đổi nếu còn nguyên" (CAS) cho ô trống.
- synchronizedMap: một khóa duy nhất cho mọi thao tác.

**Nó chạy ra sao:** HashMap có thể mất dữ liệu khi hai luồng cùng ghi. ConcurrentHashMap cho đọc không cần khóa, chỉ khóa ô đang ghi. synchronizedMap khóa cả khi đọc.

**Ưu điểm:** HashMap nhanh nhất khi chỉ một người dùng. ConcurrentHashMap chịu tải đông tốt. synchronizedMap đơn giản.

**Nhược điểm:** HashMap không an toàn khi đông người. ConcurrentHashMap không nhận null. synchronizedMap chậm khi đông và phải tự khóa khi duyệt.

**Nên dùng khi nào:** HashMap khi một luồng. ConcurrentHashMap cho bộ nhớ đệm và bộ đếm dùng chung. synchronizedMap khi ít người dùng và chỉ cần cho đơn giản.

**English**

**What it is:** three ways to use a map when several threads (workers) use it at once.

**Everyday example:** a class score book.
- **HashMap:** the book sits on the desk, anyone can write over each other. Fast but messy.
- **ConcurrentHashMap:** each page has its own clip. Two students writing on different pages do not wait for each other.
- **synchronizedMap:** the whole book has one pen. Everyone queues for the pen to read or write.

```java
Map<String, Integer> scores = Collections.synchronizedMap(new HashMap<>());
// every operation waits for the same lock
```

**Components:**
- HashMap: no locks.
- ConcurrentHashMap: a lock per small section, and a "change only if unchanged" step (CAS) for empty slots.
- synchronizedMap: one lock for every operation.

**How it runs:** HashMap can lose data when two threads write together. ConcurrentHashMap reads without locks and locks only the section being written. synchronizedMap locks even for reads.

**Pros:** HashMap is fastest for one user. ConcurrentHashMap handles many users well. synchronizedMap is simple.

**Cons:** HashMap is unsafe with many users. ConcurrentHashMap rejects null. synchronizedMap slows down under load and needs manual locking while looping.

**When to use:** HashMap for one thread. ConcurrentHashMap for shared caches and counters. synchronizedMap when traffic is low and simplicity matters most.

**Q3. What is the contract between equals() and hashCode()?**


**Tiếng Việt**

**Nó là gì?** Luật chơi giữa equals và hashCode: nếu hai thứ được coi là "bằng nhau" thì phải có cùng số băm.

**Ví dụ đời thường:** hai tờ phiếu cùng tên và cùng số CMND. equals là cách kiểm tra hai tờ giống nhau; hashCode là số ghi trên ngăn tủ. Nếu hai tờ giống nhau mà lại được cất vào hai ngăn khác nhau, lần sau bạn tìm sẽ không thấy.

```java
class Nguoi {
    String cmnd;
    @Override public boolean equals(Object o) {
        return o instanceof Nguoi n && cmnd.equals(n.cmnd);   // so theo CMND
    }
    @Override public int hashCode() {
        return cmnd.hashCode();                                // băm theo đúng CMND
    }
}
```

**Thành phần:**
- equals: phải có tính phản xạ, đối xứng, bắc cầu, nhất quán, và trả về false khi so với null.
- hashCode: cùng một object phải trả về cùng số; và dựa trên đúng các trường equals đã dùng.

**Nó chạy ra sao:** HashMap và HashSet làm hai bước: dùng hashCode để chọn ngăn, rồi dùng equals để tìm đúng món. Nếu hashCode lệch thì sẽ tìm nhầm ngăn.

**Ưu điểm:** làm đúng luật thì collection hoạt động đúng với mọi loại key.

**Nhược điểm:** rất dễ quên override hashCode khi đã override equals. Nếu trường dùng để băm có thể thay đổi, món đồ sẽ "biến mất" khỏi map.

**Nên dùng khi nào:** khi class đại diện cho giá trị như tiền, tọa độ, mã đơn hàng. Dùng record thì Java tự làm cả hai.

**English**

**What it is:** the rule linking equals and hashCode: if two things count as equal, they must have the same hash number.

**Everyday example:** two forms with the same name and the same ID number. equals checks whether two forms match; hashCode is the number on the drawer. If two matching forms go into different drawers, you will never find one of them later.

```java
class Person {
    String id;
    @Override public boolean equals(Object o) {
        return o instanceof Person p && id.equals(p.id);   // compare by ID
    }
    @Override public int hashCode() {
        return id.hashCode();                               // hash by the same ID
    }
}
```

**Components:**
- equals: must be reflexive, symmetric, transitive, consistent, and return false for null.
- hashCode: the same object must always give the same number, based on exactly the fields equals uses.

**How it runs:** HashMap and HashSet work in two steps: hashCode chooses the drawer, then equals picks the right item. If hashCode is inconsistent, the search looks in the wrong drawer.

**Pros:** when the rule holds, collections work correctly for any key type.

**Cons:** easy to override equals and forget hashCode. If a field used in the hash can change, the item vanishes from the map.

**When to use:** for value-like classes such as money, coordinates or order codes. Records do both automatically.

**Q4. Why is String immutable?**


**Tiếng Việt**

**Nó là gì?** String là chữ đã in trên giấy. Bạn không thể sửa chữ đã in; muốn đổi thì in tờ mới.

**Ví dụ đời thường:** tấm biển tên đã khắc. Muốn đổi tên, bạn làm tấm biển mới, tấm cũ vẫn nguyên.

```java
String a = "Hà Nội";
String b = a.toUpperCase();   // tạo chuỗi mới "HÀ NỘI"
System.out.println(a);        // "Hà Nội" vẫn nguyên, không đổi
```

**Thành phần:**
- Class `final`, không ai kế thừa để phá luật.
- Dữ liệu nằm trong trường `private final`, không có method nào sửa.
- Một ô nhớ `hash` được tính một lần và lưu lại.

**Nó chạy ra sao:** các chữ giống nhau trong code dùng chung một tấm biển (string pool). Mọi phép biến đổi tạo tấm mới.

**Ưu điểm:** nhiều luồng đọc chung không sợ bị đổi. Dùng làm key của map an toàn. Tiết kiệm bộ nhớ nhờ dùng chung.

**Nhược điểm:** nối chuỗi trong vòng lặp tạo nhiều tấm biển tạm, rất tốn công.

**Nên dùng khi nào:** dùng String cho giá trị không đổi. Khi cần ghép nhiều lần, dùng `StringBuilder`, giống như có một tờ giấy nháp để viết rồi mới in một lần.

**English**

**What it is:** a String is text printed on paper. You cannot edit printed text; to change it you print a new sheet.

**Everyday example:** an engraved nameplate. To change the name you make a new plate, and the old one stays the same.

```java
String a = "Hanoi";
String b = a.toUpperCase();   // creates a new string "HANOI"
System.out.println(a);        // still "Hanoi", unchanged
```

**Components:**
- A `final` class, so no one can subclass it to break the rule.
- The data sits in a `private final` field, with no method that changes it.
- A cached `hash` slot, computed once.

**How it runs:** identical text literals share one plate (the string pool). Every transformation makes a new plate.

**Pros:** many threads can read the same text safely. Safe as a map key. Shared text saves memory.

**Cons:** joining text inside a loop makes many throwaway plates, which is slow.

**When to use:** String for values that do not change. When you build text in several steps, use `StringBuilder`, like writing on a scrap sheet and printing once at the end.

**Q5. ArrayList vs LinkedList? StringBuilder vs StringBuffer?**


**Tiếng Việt**

**Nó là gì?** ArrayList và LinkedList là hai cách xếp hàng; StringBuilder và StringBuffer là hai cách ghép chữ.

**Ví dụ đời thường:**
- **ArrayList** giống dãy ghế đánh số. Tìm ghế số 50 rất nhanh. Muốn chen một người vào giữa thì phải dời cả dãy sau đó.
- **LinkedList** giống chuỗi người nắm tay nhau. Chen vào giữa rất dễ (đổi tay hai người). Nhưng muốn tìm người thứ 50 thì phải đi qua 49 người.

```java
List<String> a = new ArrayList<>();   // dãy ghế
List<String> b = new LinkedList<>();  // chuỗi người nắm tay
a.get(50);   // nhảy thẳng tới ghế 50
b.get(50);   // phải đếm từ đầu
```

**Thành phần:**
- ArrayList: một mảng; khi đầy thì mua mảng to hơn khoảng 1,5 lần.
- LinkedList: các node, mỗi node nắm hai tay (trước và sau).
- StringBuilder: một tờ giấy nháp. StringBuffer: cũng là tờ nháp nhưng có khóa, mỗi lần viết phải xin khóa.

**Nó chạy ra sao:** ArrayList truy cập theo số thứ tự rất nhanh, chen giữa chậm. LinkedList thì ngược lại.

**Ưu điểm:** ArrayList nhanh và gọn trong hầu hết trường hợp. StringBuilder không có khóa nên nhanh.

**Nhược điểm:** ArrayList chen giữa tốn công. LinkedList tốn bộ nhớ hơn và thường chậm hơn. StringBuffer chậm vì khóa mà thường không cần.

**Nên dùng khi nào:** ArrayList là mặc định. Cần hàng đợi hay ngăn xếp thì dùng ArrayDeque. Ghép chữ trong một luồng thì dùng StringBuilder.

**English**

**What it is:** ArrayList and LinkedList are two ways to line people up; StringBuilder and StringBuffer are two ways to join text.

**Everyday example:**
- **ArrayList** is a row of numbered chairs. Jumping to chair 50 is instant. Squeezing a new person in the middle means shifting everyone after.
- **LinkedList** is a chain of people holding hands. Inserting in the middle is easy (two people let go and re-grip). But finding person 50 means counting from the start.

```java
List<String> a = new ArrayList<>();   // row of chairs
List<String> b = new LinkedList<>();  // chain of people
a.get(50);   // jump straight to chair 50
b.get(50);   // must count from the start
```

**Components:**
- ArrayList: one array; when full, it allocates about 1.5 times more space.
- LinkedList: nodes, each holding a link to the previous and next.
- StringBuilder: a scrap sheet. StringBuffer: the same sheet, but every write needs a lock.

**How it runs:** ArrayList is fast for jumping to an index, slow for middle inserts. LinkedList is the opposite.

**Pros:** ArrayList is fast and compact in most cases. StringBuilder has no locks, so it is fast.

**Cons:** ArrayList middle inserts cost a lot. LinkedList uses more memory and is usually slower. StringBuffer is slow because of locks you rarely need.

**When to use:** ArrayList by default. Use ArrayDeque for queues and stacks. Use StringBuilder for building text on one thread.

**Q6. Checked vs unchecked exceptions, and how do you design error handling in a service?**


**Tiếng Việt**

**Nó là gì?** Lỗi có hai loại. Checked: phải khai báo hoặc tự xử lý, giống bài tập về nhà bắt buộc nộp. Unchecked: không bắt buộc, thường là lỗi của chính lập trình viên.

**Ví dụ đời thường:** đi mua hàng.
- Checked: "hết tiền", bạn phải nghĩ cách xử lý trước khi đi.
- Unchecked: "quên mang ví", một lỗi do bạn bất cẩn, không ai ép bạn phải khai trước.

```java
void rutTien(int so) throws HetTienException { ... }   // checked: báo trước cho người gọi
void chiaCho0(int x) { int y = x / 0; }                // unchecked: lỗi lập trình
```

**Thành phần:**
- `try` để thử làm việc; `catch` để bắt lỗi; `finally` để luôn dọn dẹp.
- `try-with-resources` tự đóng file hoặc kết nối khi xong việc.

**Nó chạy ra sao:** khi có lỗi, chương trình nhảy ngược lên từng tầng gọi cho tới khi gặp chỗ bắt lỗi. Trên đường đi, `finally` vẫn được chạy.

**Ưu điểm:** checked buộc người dùng API xử lý lỗi có thể phục hồi. Unchecked giữ chữ ký hàm gọn.

**Nhược điểm:** checked dễ bị bắt rồi nuốt mất. Unchecked dễ bị quên nếu không có chỗ xử lý chung.

**Nên dùng khi nào:** trong service, tạo lỗi nghiệp vụ dạng unchecked (ví dụ không tìm thấy đơn hàng), rồi đổi thành một câu trả lời lỗi thống nhất ở một chỗ duy nhất. Ghi log một lần ở ngoài cùng và không nuốt lỗi.

**English**

**What it is:** there are two kinds of errors. Checked: you must declare or handle them, like homework you have to hand in. Unchecked: optional to handle, usually a mistake in the code.

**Everyday example:** going shopping.
- Checked: "no money left". You must plan what to do before you go.
- Unchecked: "forgot your wallet", a mistake you made; nobody forces you to plan for it.

```java
void withdraw(int amount) throws NoMoneyException { ... }  // checked: tell the caller up front
void divide(int x) { int y = x / 0; }                       // unchecked: a coding mistake
```

**Components:**
- `try` to attempt work, `catch` to handle an error, `finally` to always clean up.
- `try-with-resources` closes files or connections automatically when finished.

**How it runs:** when an error happens, execution jumps back up the call chain until a `catch` handles it. On the way, `finally` blocks still run.

**Pros:** checked exceptions force callers to deal with recoverable failures. Unchecked ones keep method signatures short.

**Cons:** checked exceptions are often caught and silently ignored. Unchecked ones are easy to forget without a central handler.

**When to use:** in services, create unchecked business errors (for example "order not found"), turn them into one standard error response in one place, log once at the outer edge, and never ignore an error silently.

### Java 8 đến 21

**Q7. Explain the Stream API. What is the difference between map and flatMap?**


**Tiếng Việt**

**Nó là gì?** Stream là cái băng chuyền trong nhà máy. Hàng đi qua từng trạm: lọc, biến đổi, rồi đóng gói.

**Ví dụ đời thường:** danh sách học sinh. Lấy ra những bạn trên 8 điểm, đổi thành tên viết hoa, rồi gom thành một danh sách.

```java
List<String> ten = hocSinh.stream()
    .filter(hs -> hs.diem() > 8)       // trạm 1: lọc
    .map(hs -> hs.ten().toUpperCase()) // trạm 2: biến đổi
    .toList();                         // trạm 3: đóng gói
```

**Thành phần (3 phần):**
1. **Nguồn:** nơi hàng bắt đầu. Ví dụ `list.stream()`.
2. **Trạm trung gian:** `filter` (lọc), `map` (đổi), `sorted` (sắp xếp)... Mỗi trạm chỉ ghi lại việc phải làm, chưa làm ngay.
3. **Trạm kết thúc:** `toList()`, `count()`, `forEach()`... Chỉ khi có trạm này, băng chuyền mới chạy thật.

**Nó chạy ra sao:** giống một bạn học sinh đứng đầu băng chuyền. Bạn lấy từng em, đưa qua trạm lọc, rồi trạm đổi, rồi cất đi. Xong một em mới lấy em kế. Vì vậy không cần tạo danh sách trung gian. Nếu tìm thấy đủ kết quả (ví dụ `findFirst`) thì dừng luôn, không chạy tiếp.

**map khác flatMap thế nào?**
- `map`: mỗi học sinh ra đúng một kết quả. Ví dụ đổi mỗi người thành tên viết hoa.
- `flatMap`: mỗi học sinh ra một nhóm kết quả, rồi gom các nhóm lại thành một danh sách phẳng. Ví dụ mỗi người có nhiều môn học, muốn có danh sách tất cả các môn:
```java
hocSinh.stream().flatMap(hs -> hs.monHoc().stream())  // ra một danh sách môn phẳng
```

**Ưu điểm:** code ngắn, đọc như kể chuyện. Dừng sớm khi đủ kết quả.

**Nhược điểm:** khó gỡ lỗi khi có nhiều bước. Lambda làm thay đổi bên ngoài thì khó đoán.

**Nên dùng khi nào:** lọc và biến đổi một danh sách vừa phải. Nếu chỉ là vòng lặp ngắn, `for` thường dễ đọc hơn.

**English**

**What it is:** a Stream is a factory conveyor belt. Items pass through stations: filter, transform, then pack.

**Everyday example:** a list of students. Pick those with over 8 points, turn their names into capitals, and collect them into a list.

```java
List<String> names = students.stream()
    .filter(s -> s.score() > 8)          // station 1: filter
    .map(s -> s.name().toUpperCase())    // station 2: transform
    .toList();                           // station 3: pack
```

**Components (3 parts):**
1. **Source:** where the items start, such as `list.stream()`.
2. **Intermediate stations:** `filter`, `map`, `sorted`. Each one only writes down the job; nothing runs yet.
3. **Terminal station:** `toList()`, `count()`, `forEach()`. Only now does the belt actually run.

**How it runs:** think of one student taking each item down the belt. Each item goes through filter, then transform, then gets packed. Then the next item starts. No middle list is built. If enough results are found (for example with `findFirst`), it stops early.

**map versus flatMap:**
- `map`: each student gives exactly one result, such as the capitalised name.
- `flatMap`: each student gives a group of results, and the groups are merged into one flat list. For example, every student has several subjects and you want all subjects in one list:
```java
students.stream().flatMap(s -> s.subjects().stream())   // one flat list of subjects
```

**Pros:** short code that reads like a sentence. Stops early when enough is found.

**Cons:** hard to debug with many steps. Lambdas that change outside variables are hard to predict.

**When to use:** filtering and transforming a moderate list. For a short loop, a plain `for` is often easier to read.

**Q8. What newer Java features have you used?**


**Tiếng Việt**

**Nó là gì?** Những tính năng mới của Java (từ 14 đến 21) giúp viết ít code hơn và để trình biên dịch bắt lỗi sớm.

**Ví dụ đời thường:** trước đây bạn phải viết cả một tờ khai dài để điền thông tin một học sinh. Giờ có tờ khai ngắn sẵn mẫu.

```java
record HocSinh(String ten, int diem) {}   // một dòng thay cho cả class dài dòng
```

**Thành phần chính:**
- **record:** một loại class chỉ để giữ dữ liệu, không đổi được. Java tự viết hàm khởi tạo, so sánh và in ra.
- **sealed:** một danh sách kiểu đóng, ví dụ "thanh toán chỉ có ba loại: thành công, thất bại, đang chờ".
- **pattern matching:** kiểm tra kiểu và lấy dữ liệu ra cùng lúc.
- **var, text block, virtual thread:** những cải tiến nhỏ giúp viết gọn và chạy nhiều việc cùng lúc.

```java
sealed interface KetQua permits ThanhCong, ThatBai {}
record ThanhCong(String ma) implements KetQua {}
record ThatBai(String ly do) implements KetQua {}

String noi(KetQua kq) {
    return switch (kq) {
        case ThanhCong t -> "Được rồi, mã " + t.ma();
        case ThatBai f   -> "Lỗi: " + f.reason();   // thiếu nhánh nào thì báo lỗi lúc biên dịch
    };
}
```

**Nó chạy ra sao:** trình biên dịch kiểm tra `switch` đã xử lý hết các loại trong `sealed`. Nếu thiếu, code không biên dịch được.

**Ưu điểm:** ít code lặp, lỗi bị bắt sớm.

**Nhược điểm:** record không hợp với đối tượng có dữ liệu hay đổi (như entity trong database). Người quen code cũ thấy lạ.

**Nên dùng khi nào:** record cho dữ liệu trao đổi; sealed cho những tập trạng thái cố định; pattern matching khi cần rẽ nhánh theo loại.

**English**

**What it is:** Java features from versions 14 to 21 that make code shorter and let the compiler catch mistakes early.

**Everyday example:** before, you had to fill a long form for each student. Now there is a short pre-printed form.

```java
record Student(String name, int score) {}   // one line instead of a long class
```

**Main components:**
- **record:** a class that only holds data and cannot change. Java writes the constructor, comparison and printing for you.
- **sealed:** a closed list of types, for example "a payment is only: success, failure, or pending".
- **pattern matching:** check the type and pull out its data in one step.
- **var, text blocks, virtual threads:** smaller improvements that make code tidier and allow many jobs at once.

```java
sealed interface Result permits Success, Failure {}
record Success(String code) implements Result {}
record Failure(String reason) implements Result {}

String show(Result r) {
    return switch (r) {
        case Success s -> "OK, code " + s.code();
        case Failure f -> "Error: " + f.reason();   // a missing case is a compile error
    };
}
```

**How it runs:** the compiler checks that the `switch` covers every type in the `sealed` list. If one is missing, the code will not compile.

**Pros:** less repeated code, mistakes caught early.

**Cons:** records do not suit objects whose data changes (such as database entities). People used to older code find it unfamiliar.

**When to use:** records for data passed around; sealed types for fixed sets of states; pattern matching when branching by type.

**Q9. What is Optional for, and how is it misused?**


**Tiếng Việt**

**Nó là gì?** Optional là cái hộp có thể rỗng. Trên hộp ghi rõ: "có thể không có gì bên trong".

**Ví dụ đời thường:** bạn hỏi bạn "có ai ở nhà không?". Câu trả lời có thể là "có", hoặc "không có ai". Optional buộc bạn phải nghĩ tới trường hợp "không có ai" thay vì mở cửa mà không nhìn.

```java
Optional<HocSinh> hs = timTheoTen("Nam");   // có thể rỗng
hs.ifPresent(h -> System.out.println(h.ten()));   // chỉ in khi có
String ten = hs.map(HocSinh::ten).orElse("Không ai");
```

**Thành phần:**
- Cách tạo: `of`, `ofNullable`, `empty`.
- Cách biến đổi: `map`, `flatMap`, `filter`.
- Cách lấy ra: `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`.

**Nó chạy ra sao:** nếu hộp có đồ thì `map` đổi đồ. Nếu hộp rỗng thì `map` không chạy, trả về hộp rỗng. `orElse(x)` luôn tính sẵn `x`, còn `orElseGet` chỉ tính khi hộp rỗng.

**Ưu điểm:** nhìn kiểu trả về là biết có thể rỗng. Buộc người dùng phải xử lý.

**Nhược điểm:** tốn thêm một cái hộp mỗi lần dùng. Gọi `get()` mà không kiểm tra là lỗi phổ biến nhất. Không nên làm trường của class hay tham số hàm.

**Nên dùng khi nào:** làm kiểu trả về của hàm tìm kiếm như `timTheoId`. Không dùng cho trường, tham số, hay danh sách (danh sách rỗng đã đủ rồi).

**English**

**What it is:** Optional is a box that may be empty. The label on the box says "there might be nothing inside".

**Everyday example:** you ask "is anyone home?" The answer might be "yes" or "no one is home". Optional forces you to think about the "no one" case instead of opening the door without looking.

```java
Optional<Student> s = findByName("Nam");               // might be empty
s.ifPresent(st -> System.out.println(st.name()));      // print only if present
String name = s.map(Student::name).orElse("Nobody");
```

**Components:**
- Creating: `of`, `ofNullable`, `empty`.
- Transforming: `map`, `flatMap`, `filter`.
- Taking the value out: `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`.

**How it runs:** if the box has something, `map` changes it. If the box is empty, `map` does nothing and returns an empty box. `orElse(x)` always computes `x` first, while `orElseGet` computes only when empty.

**Pros:** the return type shows the result may be missing, so callers must handle it.

**Cons:** each use creates an extra box. Calling `get()` without a check is the most common mistake. Not meant for class fields or method parameters.

**When to use:** as the return type of lookup methods such as `findById`. Not for fields, parameters or lists (an empty list already means "nothing").

### JVM và bộ nhớ

**Q10. Describe the JVM memory areas.**


**Tiếng Việt**

**Nó là gì?** JVM chia bộ nhớ thành các ngăn khác nhau, mỗi ngăn có một việc riêng. Giống như nhà có phòng khách, phòng ngủ và kho.

**Ví dụ đời thường:** một nhà hàng.
- **Heap** là kho chứa đồ ăn (object). Đồ mới được đưa vào "bếp nhỏ" (Eden). Đồ còn dùng được thì chuyển sang "tủ tạm" (survivor). Đồ dùng lâu thì chuyển sang "kho lớn" (old generation).
- **Stack** là bàn làm việc riêng của mỗi đầu bếp (luồng): ghi những việc đang làm.
- **Metaspace** là sổ ghi công thức nấu ăn (thông tin về class).

```java
void a() { int x = 5; b(); }   // x nằm trên bàn làm việc (stack)
Person p = new Person();       // đối tượng nằm trong kho (heap)
```

**Thành phần:** heap (eden, survivor, old), stack của từng luồng, metaspace, code cache, và vài vùng nhỏ khác.

**Nó chạy ra sao:** đồ mới vào bếp nhỏ. Dọn bếp (minor GC) thì đồ còn dùng chuyển sang tủ tạm, đồ dùng lâu chuyển sang kho. Dọn kho lớn là major GC. Nếu gọi hàm lồng nhau quá sâu, bàn làm việc đầy và sinh ra `StackOverflowError`. Nếu kho đầy, sinh ra `OutOfMemoryError`.

**Ưu điểm:** tự dọn dẹp, không cần tự xóa.

**Nhược điểm:** lúc dọn có thể đứng hình một chút; OOM có nhiều nguyên nhân.

**Nên dùng khi nào:** khi chỉnh cấu hình như `-Xmx` (kích cỡ kho). Đo bằng GC log trước khi chỉnh.

**English**

**What it is:** the JVM splits memory into areas, each with a job, like the rooms of a house.

**Everyday example:** a restaurant kitchen.
- **Heap** is the food storage (objects). New food goes to the small prep counter (Eden). Food that is still in use moves to a small fridge (survivor spaces). Food kept a long time goes to the big warehouse (old generation).
- **Stack** is each cook's (thread's) personal notepad for the current task.
- **Metaspace** is the recipe book (class information).

```java
void a() { int x = 5; b(); }   // x sits on the notepad (stack)
Person p = new Person();       // the object lives in the warehouse (heap)
```

**Components:** the heap (Eden, survivors, old generation), each thread's stack, metaspace, the code cache, and a few smaller areas.

**How it runs:** new items go to the prep counter. Cleaning the counter (minor GC) moves items still in use to the fridge, and long-kept items to the warehouse. Cleaning the warehouse is a major GC. Calls nested too deeply fill the notepad and cause `StackOverflowError`. A full warehouse causes `OutOfMemoryError`.

**Pros:** cleanup is automatic; nobody has to free memory by hand.

**Cons:** cleaning can cause short pauses; OOM has many possible causes.

**When to use:** when tuning settings such as `-Xmx` (warehouse size). Measure with GC logs before changing anything.

**Q11. Which garbage collectors do you know, and how do you choose?**


**Tiếng Việt**

**Nó là gì?** Garbage collector là người dọn rác: nó tìm và xóa những object không còn ai dùng.

**Ví dụ đời thường:** dọn nhà. Có người dọn nhanh mà vẫn làm nhà chật cứng, có người dọn kỹ nhưng mỗi lần phải dừng cả nhà.

**Các loại chính:**
- **G1:** dọn từng khu nhỏ, cố giữ thời gian dừng dưới một mục tiêu. Mặc định của Java.
- **ZGC:** dọn gần như song song với việc đang làm, dừng rất ngắn (thường dưới 1 mili giây), kể cả với kho lớn.
- **Parallel:** dừng nhà rồi dọn thật nhanh bằng nhiều người. Ít dừng nhiều nhưng mỗi lần dừng hơi lâu.

```bash
java -XX:+UseG1GC -jar app.jar     # chọn G1
java -XX:+UseZGC -jar app.jar      # chọn ZGC
```

**Nó chạy ra sao:** G1 chia kho thành nhiều ô, dọn ô nào có nhiều rác nhất trước. ZGC đánh dấu và dời đồ trong lúc nhà vẫn hoạt động. Parallel dừng nhà rồi dùng nhiều người dọn.

**Ưu điểm:** G1 cân bằng, dễ dùng. ZGC dừng rất ngắn. Parallel làm được nhiều việc nhất trong một lần.

**Nhược điểm:** G1 vẫn có lúc dừng nhẹ khi tải lớn. ZGC tốn thêm CPU và bộ nhớ. Parallel dừng lâu với kho lớn.

**Nên dùng khi nào:** G1 mặc định cho đa số service. ZGC khi cần phản hồi nhanh như API thanh toán. Parallel cho batch chạy đêm không cần nhanh. Chỉ đổi khi đã đo.

**English**

**What it is:** the garbage collector is the cleaner that finds and removes objects nobody uses anymore.

**Everyday example:** cleaning a house. One cleaner is quick but leaves the house cluttered; another is thorough but stops the whole house each time.

**The main types:**
- **G1:** cleans small zones at a time and tries to keep each pause under a target. The Java default.
- **ZGC:** cleans almost while the house keeps running, with pauses usually under 1 millisecond, even with large heaps.
- **Parallel:** stops the house and cleans fast with many people. Fewer cleanings, but each stop is longer.

```bash
java -XX:+UseG1GC -jar app.jar     # choose G1
java -XX:+UseZGC -jar app.jar      # choose ZGC
```

**How it runs:** G1 splits the heap into zones and cleans the zones with the most garbage first. ZGC marks and moves objects while the application keeps running. Parallel pauses the application and cleans with several threads.

**Pros:** G1 is balanced and easy. ZGC pauses very briefly. Parallel does the most work per cleaning.

**Cons:** G1 can still pause a little under heavy load. ZGC uses more CPU and memory. Parallel pauses long on big heaps.

**When to use:** G1 as the default for most services. ZGC when quick responses matter, such as payment APIs. Parallel for overnight batch jobs. Change settings only after measuring.

**Q12. How do you find a memory leak?**


**Tiếng Việt**

**Nó là gì?** Memory leak là khi một object không còn cần nữa, nhưng vẫn có ai đó giữ nó, nên người dọn rác không dám xóa.

**Ví dụ đời thường:** bạn giữ mọi tờ báo cũ trong nhà "phòng khi cần". Dần dần nhà đầy báo, không còn chỗ đi lại.

```java
static List<byte[]> cache = new ArrayList<>();   // static: không bao giờ được dọn
void xuLy() { cache.add(new byte[1_000_000]); }  // mỗi lần gọi thêm 1 MB, không bao giờ bớt
```

**Thành phần:**
- Những "điểm gốc" mà GC luôn coi là đang dùng: biến static, các luồng đang chạy.
- Chuỗi tham chiếu từ điểm gốc đến object.
- Công cụ: GC log (xem bộ nhớ tăng), heap dump (chụp ảnh toàn bộ bộ nhớ), Eclipse MAT (phân tích ảnh đó).

**Nó chạy ra sao:**
1. Thấy bộ nhớ cứ tăng dần qua nhiều lần dọn, không giảm.
2. Chụp heap dump khi service đang chậm.
3. Dùng MAT để tìm object chiếm nhiều chỗ nhất, rồi xem nó được giữ bởi ai.
4. Sửa chỗ giữ: giới hạn cache, gỡ listener, đóng tài nguyên.

**Ưu điểm:** heap dump chỉ ra chính xác ai đang giữ.

**Nhược điểm:** file dump rất lớn, tạo ra có thể làm chậm service một lúc; phân tích cần kinh nghiệm.

**Nên dùng khi nào:** khi bộ nhớ tăng đều và không giảm sau khi dọn kỹ. Chụp dump khi còn chạy được, đừng chờ đến khi OOM.

**English**

**What it is:** a memory leak is when an object is no longer needed but something still holds it, so the cleaner cannot remove it.

**Everyday example:** you keep every old newspaper "just in case". Slowly the house fills up and there is no room to walk.

```java
static List<byte[]> cache = new ArrayList<>();   // static: never cleaned up
void process() { cache.add(new byte[1_000_000]); } // adds 1 MB each call, never removed
```

**Components:**
- "Root" points that the GC always treats as in use: static fields and running threads.
- The chain of references from a root to an object.
- Tools: GC logs (show memory growing), heap dumps (a snapshot of all memory), Eclipse MAT (analyses that snapshot).

**How it runs:**
1. Notice memory keeps growing across many cleanings and never drops.
2. Take a heap dump while the service is still slow.
3. Use MAT to find the biggest object and see what holds it.
4. Fix the holder: limit the cache, remove listeners, close resources.

**Pros:** a heap dump points to exactly what is holding the memory.

**Cons:** dumps are big and can briefly slow the service; reading them takes practice.

**When to use:** when memory keeps climbing and does not fall after full cleanings. Take the dump while the service still runs, not after it has crashed.

**Q13. How do class loaders work?**


**Tiếng Việt**

**Nó là gì?** Class loader là người mang sách (file .class) vào nhà (JVM) và làm cho nó thành class dùng được.

**Ví dụ đời thường:** thư viện có nhiều cấp. Muốn mượn một cuốn, thủ thư trường hỏi thư viện thành phố trước; nếu không có mới tự đi tìm. Nhờ vậy sách chuẩn không bị ai thay thế.

**Các người mang sách:**
- **Bootstrap:** mang sách nền của Java (như String, List).
- **Platform:** mang các sách hệ thống khác.
- **Application:** mang sách của chính ứng dụng bạn.

**Nó chạy ra sao:** mỗi người mang sách hỏi cấp trên trước. Chỉ khi cấp trên không có mới tự mang. Một class được nhận diện bằng tên và người mang nó. Cùng một tên nhưng do hai người mang khác nhau thì là hai class khác nhau, nên ép kiểu sẽ lỗi `ClassCastException`.

**Ưu điểm:** an toàn; tách được plugin khỏi ứng dụng chính.

**Nhược điểm:** lỗi thiếu class khó đoán (`ClassNotFoundException` hoặc `NoClassDefFoundError`).

**Nên dùng khi nào:** thường không cần tự viết. Chỉ cần khi làm plugin hoặc nạp class lúc đang chạy.

**English**

**What it is:** a class loader is the person who carries a book (a .class file) into the house (the JVM) and makes it usable as a class.

**Everyday example:** a library with several levels. To borrow a book, the school librarian first asks the city library; only if it is not there does the school search on its own. That way, standard books are never replaced by someone else's copy.

**The carriers:**
- **Bootstrap:** carries Java's core books (such as String and List).
- **Platform:** carries other system books.
- **Application:** carries your own application's books.

**How it runs:** each carrier asks its superior first and only fetches the book itself if the superior has none. A class is identified by its name and by who carried it. The same name carried by two different carriers gives two different classes, so casting between them fails with `ClassCastException`.

**Pros:** safe; keeps plugins separate from the main application.

**Cons:** missing-class errors are hard to read (`ClassNotFoundException` or `NoClassDefFoundError`).

**When to use:** you rarely write one yourself. Only for plugins or loading classes while the program runs.

### Concurrency

**Q14. volatile vs synchronized vs Atomic classes?**


**Tiếng Việt**

**Nó là gì?** Ba cách để nhiều luồng không làm hỏng dữ liệu chung: `volatile`, `synchronized`, và `Atomic`.

**Ví dụ đời thường:** một cuốn sổ chung để đếm khách vào cửa.
- **volatile:** có một cái bảng lớn ghi số hiện tại ngoài cửa. Ai nhìn cũng thấy số mới nhất. Nhưng hai người cùng viết số mới một lúc vẫn có thể sai.
- **synchronized:** chỉ một người được cầm bút ghi sổ. Muốn ghi thì xếp hàng, xong trả bút.
- **Atomic (ví dụ AtomicInteger):** một cây bút thông minh: "nếu số đang là 5 thì đổi thành 6, không thì thử lại". Không ai phải đứng chờ nhau.

```java
AtomicInteger dem = new AtomicInteger();
dem.incrementAndGet();          // đếm an toàn, không cần khóa
```

**Thành phần:**
- volatile: đánh dấu biến để mọi luồng đều thấy giá trị mới nhất.
- synchronized: một khóa; luồng vào trước, luồng sau phải chờ.
- Atomic: thao tác "so sánh rồi đổi" trong một bước (CAS).

**Nó chạy ra sao:** `count++` gồm ba bước (đọc, cộng, ghi), `volatile` không khóa được ba bước này, nên vẫn sai. `synchronized` và Atomic thì an toàn.

**Ưu điểm:** volatile rất nhẹ. synchronized đơn giản và dùng được cho nhiều biến cùng lúc. Atomic không cần chờ khi ít tranh chấp.

**Nhược điểm:** volatile không đủ cho thao tác nhiều bước. synchronized có thể làm luồng chờ lâu và có thể deadlock.

**Nên dùng khi nào:** volatile cho cờ "dừng lại" hoặc giá trị đọc nhiều. Atomic cho bộ đếm. synchronized khi phải đổi nhiều biến cùng lúc.

**English**

**What it is:** three ways to keep shared data correct when several threads use it: `volatile`, `synchronized`, and `Atomic`.

**Everyday example:** a shared board counting visitors at the door.
- **volatile:** a big board shows the current number. Everyone can see the latest value. But if two people write new numbers at the same moment, it can still go wrong.
- **synchronized:** only one person holds the pen. Others queue up and wait their turn.
- **Atomic (such as AtomicInteger):** a smart pen: "if the number is 5, change it to 6; otherwise try again." Nobody has to wait in a queue.

```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();          // safe counting without a lock
```

**Components:**
- volatile: a marker making every thread see the latest value.
- synchronized: a lock; the first thread in makes the others wait.
- Atomic: a "compare and swap" step done in one go (CAS).

**How it runs:** `count++` has three steps (read, add, write). `volatile` does not lock those steps together, so it can still go wrong. `synchronized` and Atomic keep them together safely.

**Pros:** volatile is very light. synchronized is simple and can protect several variables. Atomic does not make threads wait when there is little conflict.

**Cons:** volatile is not enough for multi-step work. synchronized can make threads wait a long time and can deadlock.

**When to use:** volatile for a "stop" flag or values read often and written rarely. Atomic for counters. synchronized when several variables must change together.

**Q15. How does ThreadPoolExecutor decide when to create threads?**


**Tiếng Việt**

**Nó là gì?** ThreadPoolExecutor là một đội nhân viên (luồng) với một hàng chờ việc.

**Ví dụ đời thường:** một quán cà phê.
- Có một số nhân viên cố định (corePoolSize).
- Khi đông quá, có thể gọi thêm nhân viên tạm thời (maximumPoolSize).
- Khách đợi ở hàng chờ (workQueue). Hàng chờ đầy và đã gọi hết người thì phải từ chối khách (handler).

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    4, 8,                                   // 4 người cố định, tối đa 8
    60, TimeUnit.SECONDS,                   // người tạm nghỉ sau 60 giây rảnh
    new ArrayBlockingQueue<>(100),          // hàng chờ tối đa 100 khách
    new ThreadPoolExecutor.CallerRunsPolicy()); // hết chỗ thì người gọi tự làm
```

**Nó chạy ra sao:**
1. Có việc mới: còn dưới 4 người thì thuê thêm.
2. Đủ 4 người rồi: xếp việc vào hàng chờ.
3. Hàng chờ đầy: thuê thêm người, đến tối đa 8.
4. Vẫn đầy: áp dụng cách từ chối.

**Ưu điểm:** kiểm soát được số luồng; tái dùng nhân viên nên khỏi thuê lại liên tục.

**Nhược điểm:** cài đặt sai dễ gây sự cố. `newFixedThreadPool` có hàng chờ không giới hạn, có thể tràn bộ nhớ. `newCachedThreadPool` có thể thuê vô số người.

**Nên dùng khi nào:** tự tạo ThreadPoolExecutor với hàng chờ có giới hạn, đặt tên cho luồng và chọn cách từ chối rõ ràng.

**English**

**What it is:** ThreadPoolExecutor is a team of workers (threads) with a waiting line of jobs.

**Everyday example:** a coffee shop.
- A fixed number of staff (corePoolSize).
- When it gets busy, you can call in temporary staff (maximumPoolSize).
- Customers wait in line (workQueue). If the line is full and all staff are busy, you turn customers away (the handler).

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
    4, 8,                                       // 4 fixed staff, at most 8
    60, TimeUnit.SECONDS,                       // temporary staff leave after 60 idle seconds
    new ArrayBlockingQueue<>(100),              // waiting line of at most 100
    new ThreadPoolExecutor.CallerRunsPolicy()); // when full, the caller does the work
```

**How it runs:**
1. A new job arrives: if fewer than 4 workers exist, hire one.
2. Four workers already: put the job in the line.
3. Line full: hire more, up to 8.
4. Still full: use the rejection rule.

**Pros:** controls how many threads run; reuses workers instead of hiring again and again.

**Cons:** wrong settings can cause real trouble. `newFixedThreadPool` has an unlimited line that can use up memory. `newCachedThreadPool` can hire unlimited workers.

**When to use:** build your own ThreadPoolExecutor with a limited line, named threads and a clear rule for when it is full.

**Q16. What are virtual threads and when would you use them?**


**Tiếng Việt**

**Nó là gì?** Virtual thread (từ Java 21) là luồng nhẹ: có thể có hàng triệu cái, JVM chia chúng lên vài luồng thật.

**Ví dụ đời thường:** một đầu bếp (luồng thật) có thể nấu nhiều món. Khi món đang chờ lò (I/O), bếp chuyển sang món khác. Khi lò xong, quay lại tiếp tục. Thay vì thuê một đầu bếp riêng cho mỗi món, một người làm được rất nhiều việc.

```java
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        exec.submit(() -> goiApi());   // mỗi việc có một virtual thread riêng, rất rẻ
    }
}
```

**Thành phần:** virtual thread (việc), carrier thread (luồng thật chạy việc), và bộ lập lịch của JVM.

**Nó chạy ra sao:** khi virtual thread chờ I/O (gọi mạng, đọc DB), JVM tạm gỡ nó khỏi carrier để carrier làm việc khác. Khi I/O xong, JVM gắn lại. Code vẫn viết kiểu tuần tự, dễ đọc.

**Ưu điểm:** nhiều việc chờ I/O chạy cùng lúc mà không tốn nhiều bộ nhớ. Code đơn giản.

**Nhược điểm:** không giúp gì với việc tính toán nặng bằng CPU. Đôi khi `synchronized` khiến việc bị "dính" vào carrier (pinning), làm chậm.

**Nên dùng khi nào:** service gọi nhiều API hoặc DB cho mỗi request. Không dùng cho tính toán nặng. Không nên gom virtual thread vào pool, cứ tạo mới cho mỗi việc.

**English**

**What it is:** a virtual thread (Java 21) is a light thread: you can have millions, and the JVM maps them onto a few real threads.

**Everyday example:** one cook can handle many dishes. While one dish waits for the oven (I/O), the cook switches to another. When the oven is done, the cook returns. Instead of hiring one cook per dish, one person handles a lot.

```java
try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        exec.submit(() -> callApi());   // each task gets a cheap virtual thread
    }
}
```

**Components:** virtual threads (the tasks), carrier threads (the real threads that run them), and the JVM scheduler.

**How it runs:** when a virtual thread waits for I/O (a network call, a DB read), the JVM takes it off its carrier so the carrier can run another. When the I/O finishes, the JVM puts it back on a carrier. The code still reads top to bottom, like normal code.

**Pros:** many I/O waits can run at the same time without much memory. Code stays simple.

**Cons:** no help for heavy CPU calculation. Sometimes `synchronized` pins a virtual thread to its carrier, which slows things down.

**When to use:** services that make many API or DB calls per request. Not for heavy calculation. Do not pool virtual threads; create one per task.

**Q17. What is a deadlock and how do you prevent and diagnose it?**


**Tiếng Việt**

**Nó là gì?** Deadlock là bế tắc: A chờ B nhường đồ, B chờ A nhường đồ, và không ai nhường, nên cả hai đứng mãi.

**Ví dụ đời thường:** hai đứa trẻ cùng giữ một quả bóng và một cái xô. Bé A cầm bóng, chờ bé B đưa xô. Bé B cầm xô, chờ bé A đưa bóng. Cả hai đứng im mãi.

```java
// Luồng 1
synchronized (khoa1) {
    synchronized (khoa2) { ... }   // giữ khoa1, chờ khoa2
}
// Luồng 2
synchronized (khoa2) {
    synchronized (khoa1) { ... }   // giữ khoa2, chờ khoa1 => bế tắc
}
```

**Thành phần:** bốn điều kiện phải cùng xảy ra (không ai cướp đồ của ai, mỗi người giữ đồ và chờ, chờ thành vòng tròn, và đồ chỉ dùng được một người). Và công cụ tìm như `jstack`.

**Nó chạy ra sao:** mỗi luồng giữ một khóa và chờ khóa mà luồng kia đang giữ. Không luồng nào có thể tiến lên.

**Ưu điểm:** khi có deadlock, lỗi rõ ràng, `jstack` chỉ ra được ai đang chờ ai.

**Nhược điểm:** khó tái hiện vì phụ thuộc may rủi về thời điểm. Có thể chỉ xảy ra khi tải lớn.

**Nên dùng khi nào:** phòng từ đầu: luôn lấy khóa theo cùng một thứ tự, dùng `tryLock` có thời gian chờ, và tránh khóa lồng nhau. Khi service bị treo, chạy `jstack` để tìm.

**English**

**What it is:** a deadlock is a standoff: A waits for B to give up an item, B waits for A to give up an item, and neither moves, so both wait forever.

**Everyday example:** two children each hold one thing. Child A holds a ball and waits for child B's bucket. Child B holds the bucket and waits for child A's ball. Neither gives in, so both stand still forever.

```java
// Thread 1
synchronized (lock1) {
    synchronized (lock2) { ... }   // holds lock1, waits for lock2
}
// Thread 2
synchronized (lock2) {
    synchronized (lock1) { ... }   // holds lock2, waits for lock1 => deadlock
}
```

**Components:** four conditions that must all hold (items cannot be taken by force, each holder keeps what they have while waiting, the waits form a circle, and each item is used by one holder at a time). Plus tools like `jstack` that find it.

**How it runs:** each thread holds one lock and waits for a lock the other is holding. No thread can move forward.

**Pros:** once found, the problem is clear; `jstack` shows who is waiting for whom.

**Cons:** hard to reproduce because it depends on timing. It may only appear under heavy load.

**When to use:** prevent it from the start: always take locks in the same order, use `tryLock` with a timeout, and avoid nested locks. When a service freezes, run `jstack` to find it.

**Q18. How do you run several remote calls in parallel and combine the results?**


**Tiếng Việt**

**Nó là gì?** Gọi nhiều dịch vụ từ xa cùng lúc, rồi gom kết quả. Thời gian tổng gần bằng lời gọi chậm nhất, không phải cộng cả hết.

**Ví dụ đời thường:** bạn cần thông tin từ ba nơi: thời tiết, giá vàng, tỷ giá. Thay vì hỏi lần lượt (mất 3 phút), bạn nhờ ba người cùng đi hỏi, mỗi người mất 1 phút, và cả ba xong trong khoảng 1 phút.

```java
CompletableFuture<String> tt = CompletableFuture.supplyAsync(() -> goiThoiTiet());
CompletableFuture<String> gv = CompletableFuture.supplyAsync(() -> goiGiaVang());
CompletableFuture<String> tg = CompletableFuture.supplyAsync(() -> goiTyGia());
CompletableFuture.allOf(tt, gv, tg).join();   // đợi cả ba xong
System.out.println(tt.join() + gv.join() + tg.join());
```

**Thành phần:**
- `CompletableFuture`: một "phiếu hẹn" cho kết quả sẽ có sau.
- `supplyAsync`: bắt đầu một việc trên luồng khác.
- `allOf`: đợi tất cả xong.
- Giới hạn thời gian (`orTimeout`) và xử lý lỗi (`exceptionally`).

**Nó chạy ra sao:** mỗi lời gọi chạy trên một luồng riêng. `allOf` đợi hết. Nếu một lời gọi lỗi hoặc quá hạn thì chạy đường dự phòng đã đặt sẵn.

**Ưu điểm:** nhanh hơn gọi lần lượt; code vẫn khá đơn giản.

**Nhược điểm:** lỗi khó theo dõi; nếu không giới hạn thời gian thì có thể đợi mãi; dễ làm nghẽn luồng dùng chung.

**Nên dùng khi nào:** các lời gọi độc lập với nhau. Không dùng khi lời gọi sau cần kết quả của lời gọi trước.

**English**

**What it is:** calling several remote services at the same time and combining the answers. The total time is close to the slowest call, not the sum of all calls.

**Everyday example:** you need information from three places: weather, gold price, exchange rate. Instead of asking one after another (3 minutes), you send three people at once; each takes 1 minute, and all three are back in about 1 minute.

```java
CompletableFuture<String> w = CompletableFuture.supplyAsync(() -> callWeather());
CompletableFuture<String> g = CompletableFuture.supplyAsync(() -> callGold());
CompletableFuture<String> x = CompletableFuture.supplyAsync(() -> callRate());
CompletableFuture.allOf(w, g, x).join();   // wait for all three
System.out.println(w.join() + g.join() + x.join());
```

**Components:**
- `CompletableFuture`: a "receipt" for a result that will arrive later.
- `supplyAsync`: starts a job on another thread.
- `allOf`: waits until all jobs finish.
- A time limit (`orTimeout`) and error handling (`exceptionally`).

**How it runs:** each call runs on its own thread. `allOf` waits for all of them. If one call fails or runs too long, the fallback you set up runs instead.

**Pros:** faster than calling in order; the code stays fairly simple.

**Cons:** errors are harder to trace; without a time limit it can wait forever; it can clog a shared thread pool.

**When to use:** calls that do not depend on each other. Not when the second call needs the first call's answer.
## Technical: Spring, database, JPA

Người hỏi muốn thấy bạn hiểu Spring hoạt động bên trong, không chỉ dùng annotation; phần database xoay quanh index, transaction và các bẫy của Hibernate.

### Spring và Spring Boot

**Q1. What are IoC and dependency injection? Which injection type do you prefer?**


**Tiếng Việt**

**Nó là gì?** IoC (Inversion of Control) là việc bạn không tự tạo object phụ thuộc nữa; khung làm việc đó. DI (Dependency Injection) là cách khung đưa object phụ thuộc vào cho bạn.

**Ví dụ đời thường:** bạn mở quán cà phê. Thay vì tự đi mua cà phê, máy pha, ly từng thứ, bạn đặt hàng với nhà cung cấp, họ giao đúng đồ đến cửa quầy.

```java
@Service
public class OrderService {
    private final PaymentClient payment;     // Spring đưa vào, không tự new
    public OrderService(PaymentClient payment) { this.payment = payment; }
}
```

**Thành phần:**
- Container (ApplicationContext) quản lý toàn bộ bean.
- Bean là object do container tạo và quản lý, đánh dấu bằng `@Component`, `@Service`, `@Repository`, `@Bean`.
- Ba cách tiêm: constructor, setter, field (`@Autowired` lên trường).

**Nó chạy ra sao:** lúc khởi động, container quét package, tạo các bean, vẽ đồ thị phụ thuộc, rồi tiêm từng bean vào chỗ cần. Nếu hai bean phụ thuộc vòng tròn, container báo lỗi.

**Ưu điểm:** code tách rời, dễ viết test bằng object giả, dễ thay đổi cài đặt.

**Nhược điểm:** nhiều phép màu, khó đọc khi chưa quen; khởi động chậm hơn; tiêm qua field làm test khó.

**Nên dùng khi nào:** luôn ưu tiên constructor injection với trường `final`. Đây là cách Spring khuyên và cũng giúp phát hiện thiếu phụ thuộc ngay lúc biên dịch.

**English**

**What it is:** IoC means you stop creating your dependencies yourself; the framework does it. DI is the way the framework hands those dependencies to your object.

**Everyday example:** you open a coffee shop. Instead of buying beans and cups yourself, you place an order with suppliers, and they deliver exactly what you need to the counter.

```java
@Service
public class OrderService {
    private final PaymentClient payment;     // Spring supplies it, you do not call new
    public OrderService(PaymentClient payment) { this.payment = payment; }
}
```

**Components:**
- The container (ApplicationContext) manages all beans.
- A bean is an object the container creates and owns, marked with `@Component`, `@Service`, `@Repository` or `@Bean`.
- Three injection styles: constructor, setter, and field (`@Autowired` on a field).

**How it runs:** at startup the container scans packages, creates beans, builds the dependency graph and injects each bean where it is needed. If two beans depend on each other in a loop, startup fails with an error.

**Pros:** loosely coupled code, easy to test with fake objects, easy to swap implementations.

**Cons:** much is hidden "magic" that is hard to follow at first; slower startup; field injection makes tests harder.

**When to use:** always prefer constructor injection with `final` fields. Spring recommends it, and missing dependencies show up at compile time.

**Q2. Describe the bean lifecycle and scopes.**



**Tiếng Việt**

**Nó là gì?** Vòng đời bean là chuỗi bước container thực hiện từ lúc tạo bean đến lúc hủy nó. Scope quyết định có bao nhiêu instance tồn tại và chúng sống bao lâu.

**Ví dụ đời thường:** một nhân viên mới vào công ty. Có thủ tục nhận việc (tạo instance), được cấp thẻ và máy tính (tiêm dependency), có buổi giới thiệu trước khi làm việc (khởi tạo), làm việc (sử dụng), rồi làm thủ tục nghỉ việc (hủy).

**Thành phần và thứ tự thực tế:**
1. Tạo instance: gọi constructor. Lúc này dependency chưa được tiêm.
2. Tiêm dependency qua constructor, setter hoặc field.
3. Aware callbacks: `BeanNameAware`, `ApplicationContextAware`.
4. BeanPostProcessor trước khởi tạo.
5. Khởi tạo, theo thứ tự: `@PostConstruct`, rồi `InitializingBean.afterPropertiesSet()`, rồi `initMethod`.
6. BeanPostProcessor sau khởi tạo: chỗ Spring tạo proxy cho `@Transactional`, `@Async`, AOP. Vì vậy bean bạn nhận được có thể là proxy.
7. Sẵn sàng sử dụng.
8. Hủy khi context đóng: `@PreDestroy`, rồi `DisposableBean.destroy()`, rồi `destroyMethod`.

```java
@Component
public class Cache {
    @PostConstruct public void init()  { /* mở kết nối, nạp dữ liệu */ }
    @PreDestroy  public void close()   { /* đóng kết nối */ }
}
```

**Scope:**
- `singleton` (mặc định): một instance cho mỗi container, tạo lúc khởi động (trừ khi `@Lazy`), hủy khi container đóng. An toàn nhất cho service nếu không giữ trạng thái thay đổi.
- `prototype`: mỗi lần lấy là một instance mới. Spring không gọi hủy, bạn phải tự dọn tài nguyên.
- `request`: một instance cho mỗi HTTP request, chỉ dùng trong web.
- `session`: một instance cho mỗi HTTP session, chỉ dùng trong web.
- `application`, `websocket`: gần giống singleton, dùng trong web.

**Nó chạy ra sao:** singleton được giữ trong container suốt vòng đời app. Prototype được tạo mỗi khi có yêu cầu, và container quên nó ngay sau khi đưa ra.

**Bẫy hay gặp:** singleton tiêm prototype qua constructor. Prototype chỉ được tạo một lần, lúc singleton được tạo, nên mất ý nghĩa. Cách sửa: tiêm `ObjectProvider<T>` và gọi `getObject()` mỗi lần cần, hoặc dùng `@Lookup`.

**Ưu điểm:** kiểm soát được việc mở và đóng tài nguyên; singleton tiết kiệm bộ nhớ và dễ quản lý.

**Nhược điểm:** singleton có trạng thái thay đổi sẽ lỗi khi nhiều luồng dùng chung; prototype dễ rò rỉ tài nguyên nếu quên dọn; scope web không dùng được ngoài web.

**Nên dùng khi nào:** giữ service là singleton không trạng thái. Dùng `@PostConstruct` và `@PreDestroy` để mở và đóng tài nguyên. Chỉ dùng prototype khi mỗi lần dùng cần trạng thái riêng.

**English**

**What it is:** the bean lifecycle is the sequence of steps the container runs from creating a bean to destroying it. The scope decides how many instances exist and how long they live.

**Everyday example:** a new employee joins a company. There is onboarding (instantiation), a badge and laptop (dependencies), an orientation before work starts (initialisation), the work itself (use), and the exit process (destruction).

**Components and actual order:**
1. Instantiation: the constructor is called. Dependencies are not yet injected.
2. Dependency injection through constructor, setter or field.
3. Aware callbacks: `BeanNameAware`, `ApplicationContextAware`.
4. BeanPostProcessor before initialisation.
5. Initialisation, in order: `@PostConstruct`, then `InitializingBean.afterPropertiesSet()`, then `initMethod`.
6. BeanPostProcessor after initialisation: where Spring creates proxies for `@Transactional`, `@Async` and AOP. The bean you receive may therefore be a proxy.
7. Ready for use.
8. Destruction when the context closes: `@PreDestroy`, then `DisposableBean.destroy()`, then `destroyMethod`.

```java
@Component
public class Cache {
    @PostConstruct public void init()  { /* open connections, load data */ }
    @PreDestroy  public void close()   { /* close connections */ }
}
```

**Scopes:**
- `singleton` (default): one instance per container, created at startup (unless `@Lazy`), destroyed when the container closes. The safest choice for services when they hold no mutable state.
- `prototype`: a new instance each time it is requested. Spring does not call destroy on it, so you must release its resources yourself.
- `request`: one instance per HTTP request, web only.
- `session`: one instance per HTTP session, web only.
- `application` and `websocket`: similar to singleton, used in web apps.

**How it runs:** a singleton stays in the container for the application's whole life. A prototype is created on each request, and the container forgets it once it is handed out.

**Common trap:** a singleton injecting a prototype through its constructor. The prototype is created only once, when the singleton is created, so it stops being a prototype. Fix: inject `ObjectProvider<T>` and call `getObject()` each time, or use `@Lookup`.

**Pros:** control over opening and closing resources; singletons save memory and are easy to manage.

**Cons:** singletons with mutable state break under concurrent use; prototypes leak resources if not cleaned up; web scopes do not work outside web applications.

**When to use:** keep services as stateless singletons. Use `@PostConstruct` and `@PreDestroy` to open and close resources. Use prototype only when each use needs its own state.

**Q3. How does @Transactional work, and when does it silently not work?**


**Tiếng Việt**

**Nó là gì?** `@Transactional` bọc một method trong một giao dịch database. Method chạy xong thì commit; có lỗi thì rollback.

**Ví dụ đời thường:** chuyển tiền từ ví A sang ví B. Trừ tiền A và cộng tiền B phải cùng thành công; nếu một bước lỗi thì hoàn tác cả hai.

```java
@Service
public class TransferService {
    @Transactional
    public void transfer(long from, long to, long amount) {
        accountRepo.debit(from, amount);
        accountRepo.credit(to, amount);   // lỗi ở đây thì cả hai bước được hoàn tác
    }
}
```

**Thành phần:**
- Proxy: Spring bọc bean trong một đối tượng trung gian.
- TransactionManager: mở, commit và rollback giao dịch.
- Quy tắc rollback: mặc định chỉ với `RuntimeException` và `Error`, không với checked exception.

**Nó chạy ra sao:** khi gọi method từ bên ngoài, proxy mở giao dịch, gọi method thật, rồi commit hoặc rollback. Vì vậy mọi thứ đi qua proxy mới có tác dụng.

**Khi nào nó im lặng không chạy?**
- Gọi method trong cùng class (self-invocation): không đi qua proxy.
- Method không public, hoặc là `private`, `final`.
- Bean không do Spring quản lý (tự `new`).
- Ném checked exception mà không có `rollbackFor`.
- Bắt exception bên trong method và không ném lại.

**Ưu điểm:** code nghiệp vụ gọn, không phải tự viết begin, commit, rollback.

**Nhược điểm:** rất dễ tưởng là có giao dịch trong khi không có; khó debug vì không có lỗi nào báo.

**Nên dùng khi nào:** đặt ở tầng service, public method. Với checked exception thì ghi rõ `rollbackFor = Exception.class`.

**English**

**What it is:** `@Transactional` wraps a method in a database transaction. The method commits if it finishes, and rolls back if it fails.

**Everyday example:** transferring money from wallet A to wallet B. Debiting A and crediting B must both succeed; if one fails, undo both.

```java
@Service
public class TransferService {
    @Transactional
    public void transfer(long from, long to, long amount) {
        accountRepo.debit(from, amount);
        accountRepo.credit(to, amount);   // if this fails, both steps roll back
    }
}
```

**Components:**
- A proxy: Spring wraps the bean in an intermediary object.
- A TransactionManager: opens, commits and rolls back transactions.
- The rollback rule: by default only on `RuntimeException` and `Error`, not on checked exceptions.

**How it runs:** when a caller invokes the method, the proxy opens a transaction, calls the real method, then commits or rolls back. Only calls that go through the proxy get this behaviour.

**When it silently does nothing:**
- Self-invocation: a method calls another method in the same class, bypassing the proxy.
- The method is not public, or is `private` or `final`.
- The class was created with `new` and is not a Spring bean.
- A checked exception is thrown without `rollbackFor`.
- An exception is caught inside the method and not rethrown.

**Pros:** business code stays short; no manual begin, commit or rollback.

**Cons:** easy to believe a transaction exists when it does not; no error is raised, so it is hard to debug.

**When to use:** on service-layer public methods. For checked exceptions, set `rollbackFor = Exception.class` explicitly.

**Q4. Explain propagation and isolation.**


**Tiếng Việt**

**Nó là gì?** Propagation quyết định một method có tham gia giao dịch đang chạy hay mở giao dịch mới. Isolation quyết định các giao dịch cùng lúc nhìn thấy dữ liệu của nhau tới mức nào.

**Ví dụ đời thường:**
- Propagation: bạn đang làm việc trong một phiên họp. `REQUIRED` là tham gia luôn phiên họp đó. `REQUIRES_NEW` là bỏ phiên họp hiện tại và mở một phiên mới, độc lập.
- Isolation: hai người cùng sửa một tờ giấy. Có người cho thấy bản nháp của người kia, có người chỉ thấy bản đã chốt.

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void writeAuditLog(String msg) { ... }  // commit riêng, không bị rollback cùng việc chính

@Transactional(isolation = Isolation.REPEATABLE_READ)
public Report buildReport() { ... }
```

**Thành phần:**
- Propagation phổ biến: `REQUIRED` (mặc định), `REQUIRES_NEW`, `NESTED`, `SUPPORTS`, `MANDATORY`, `NEVER`, `NOT_SUPPORTED`.
- Isolation: `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`.

**Nó chạy ra sao:** với `REQUIRED`, nếu đã có giao dịch thì dùng chung, không có thì tạo mới. Với `REQUIRES_NEW`, giao dịch cũ bị tạm dừng và giao dịch mới commit hoặc rollback riêng. Isolation do database thực thi; mỗi database có mặc định khác nhau (PostgreSQL thường là `READ_COMMITTED`, MySQL InnoDB là `REPEATABLE_READ`).

**Ưu điểm:** kiểm soát chính xác ranh giới giao dịch và mức độ nhìn thấy dữ liệu.

**Nhược điểm:** `REQUIRES_NEW` tốn thêm kết nối; isolation cao hơn làm giảm đồng thời và có thể gây khóa chờ.

**Nên dùng khi nào:** giữ `REQUIRED` cho đa số. Dùng `REQUIRES_NEW` cho log kiểm toán cần ghi dù việc chính có lỗi. Chỉ nâng isolation khi có bài toán cụ thể như báo cáo cần số liệu nhất quán.

**English**

**What it is:** propagation decides whether a method joins the running transaction or starts a new one. Isolation decides how much one transaction can see of another transaction's uncommitted or changing data.

**Everyday example:**
- Propagation: you are in a meeting. `REQUIRED` means you join that meeting. `REQUIRES_NEW` means you leave it and open a separate, independent one.
- Isolation: two people edit one sheet of paper. Some readers see the other person's draft; stricter readers only see the final version.

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void writeAuditLog(String msg) { ... }  // commits on its own, survives an outer rollback

@Transactional(isolation = Isolation.REPEATABLE_READ)
public Report buildReport() { ... }
```

**Components:**
- Common propagation values: `REQUIRED` (default), `REQUIRES_NEW`, `NESTED`, `SUPPORTS`, `MANDATORY`, `NEVER`, `NOT_SUPPORTED`.
- Isolation levels: `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`.

**How it runs:** with `REQUIRED`, an existing transaction is reused, otherwise a new one starts. With `REQUIRES_NEW`, the outer transaction is suspended and the inner one commits or rolls back on its own. The database enforces isolation, and defaults differ (PostgreSQL usually uses `READ_COMMITTED`, MySQL InnoDB uses `REPEATABLE_READ`).

**Pros:** precise control over transaction boundaries and what each one can see.

**Cons:** `REQUIRES_NEW` uses an extra connection; stricter isolation reduces concurrency and can cause lock waits.

**When to use:** keep `REQUIRED` for most methods. Use `REQUIRES_NEW` for audit logs that must be saved even if the main work fails. Raise isolation only for a specific need, such as a report that must be consistent.

**Q5. How does Spring Boot auto-configuration work?**


**Tiếng Việt**

**Nó là gì?** Auto-configuration là cơ chế Spring Boot tự cấu hình bean dựa trên những thứ có trong classpath và trong file cấu hình, để bạn không phải viết tay phần lớn cấu hình.

**Ví dụ đời thường:** bạn mua một chiếc máy giặt có chế độ tự động. Máy thấy có nước và điện thì tự bật chương trình phù hợp. Bạn vẫn có thể tự chỉnh nếu muốn.

```java
@SpringBootApplication   // = @Configuration + @EnableAutoConfiguration + @ComponentScan
public class App { public static void main(String[] a) { SpringApplication.run(App.class, a); } }
```

**Thành phần:**
- `@EnableAutoConfiguration` nạp danh sách các lớp cấu hình ứng viên.
- Các điều kiện: `@ConditionalOnClass` (có thư viện không), `@ConditionalOnMissingBean` (bạn đã tự định nghĩa bean chưa), `@ConditionalOnProperty` (có bật trong cấu hình không).

**Nó chạy ra sao:** lúc khởi động, Spring đọc danh sách ứng viên, đánh giá từng điều kiện, rồi đăng ký các bean phù hợp. Nếu bạn đã tự khai báo một bean cùng loại, cấu hình mặc định sẽ lùi lại.

**Ưu điểm:** khởi động nhanh, ít code lặp, mặc định hợp lý.

**Nhược điểm:** khó biết vì sao một bean xuất hiện hay không xuất hiện; có thể bị bất ngờ khi thêm một thư viện mới.

**Nên dùng khi nào:** dùng mặc định trước. Khi cần khác, tự khai báo bean để ghi đè. Muốn xem lý do, dùng `--debug` hoặc endpoint `/actuator/conditions`.

**English**

**What it is:** auto-configuration is how Spring Boot configures beans for you, based on the libraries on the classpath and your properties, so you rarely write that setup by hand.

**Everyday example:** a washing machine with an automatic mode. It sees water and power and picks the right programme. You can still change settings yourself.

```java
@SpringBootApplication   // = @Configuration + @EnableAutoConfiguration + @ComponentScan
public class App { public static void main(String[] a) { SpringApplication.run(App.class, a); } }
```

**Components:**
- `@EnableAutoConfiguration` loads a list of candidate configuration classes.
- Conditions: `@ConditionalOnClass` (is the library present), `@ConditionalOnMissingBean` (did you define your own bean), `@ConditionalOnProperty` (is it enabled in configuration).

**How it runs:** at startup Spring reads the candidate list, evaluates each condition, and registers the matching beans. If you already declare a bean of the same type, the default steps back.

**Pros:** fast setup, little repetitive code, sensible defaults.

**Cons:** hard to see why a bean appeared or did not; adding a library can change behaviour unexpectedly.

**When to use:** start with the defaults. Define your own bean to override when needed. To see the reasons, use `--debug` or the `/actuator/conditions` endpoint.

**Q6. How does Spring AOP work, and what are its limits?**


**Tiếng Việt**

**Nó là gì?** AOP (lập trình hướng khía cạnh) là cách tách các việc lặp đi lặp lại, như ghi log, đo thời gian, kiểm tra quyền, ra khỏi code nghiệp vụ. Spring AOP làm việc này bằng proxy.

**Ví dụ đời thường:** một nhà hàng có người gác cổng. Mọi khách vào đều phải qua người gác để ghi tên, không cần từng đầu bếp tự làm việc đó.

```java
@Aspect @Component
public class TimingAspect {
    @Around("execution(* com.app.service..*(..))")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        long t = System.nanoTime();
        try { return pjp.proceed(); }
        finally { log.info("{} {} ms", pjp.getSignature(), (System.nanoTime() - t) / 1_000_000); }
    }
}
```

**Thành phần:**
- Aspect: lớp chứa logic chung.
- Pointcut: chọn method nào được áp dụng.
- Advice: đoạn code chạy (`@Before`, `@After`, `@Around`).
- Join point: điểm mà advice được gắn vào (ở Spring AOP là lời gọi method).

**Nó chạy ra sao:** Spring tạo proxy (JDK proxy nếu có interface, CGLIB nếu không). Khi có lời gọi qua proxy, advice chạy trước hoặc sau method thật.

**Giới hạn:**
- Self-invocation: lời gọi nội bộ không qua proxy, advice không chạy.
- Chỉ áp dụng được cho method public của bean được proxy.
- Với CGLIB, class và method `final` không proxy được.
- Không chặn được việc gọi `new` trực tiếp.

**Ưu điểm:** tách việc chung khỏi nghiệp vụ, dễ bật tắt.

**Nhược điểm:** luồng chạy khó đoán vì code không hiện ra trực tiếp; các giới hạn ở trên dễ gây bug âm thầm.

**Nên dùng khi nào:** logging, metric, tracing, kiểm tra quyền ở mức method. Không dùng cho logic nghiệp vụ phức tạp.

**English**

**What it is:** AOP (aspect-oriented programming) moves repeated concerns, such as logging, timing or permission checks, out of business code. Spring AOP does this with proxies.

**Everyday example:** a restaurant with a doorman. Every guest passes the doorman to be logged, so no chef has to do it.

```java
@Aspect @Component
public class TimingAspect {
    @Around("execution(* com.app.service..*(..))")
    public Object time(ProceedingJoinPoint pjp) throws Throwable {
        long t = System.nanoTime();
        try { return pjp.proceed(); }
        finally { log.info("{} {} ms", pjp.getSignature(), (System.nanoTime() - t) / 1_000_000); }
    }
}
```

**Components:**
- Aspect: the class that holds the shared logic.
- Pointcut: selects which methods the advice applies to.
- Advice: the code that runs (`@Before`, `@After`, `@Around`).
- Join point: where advice attaches; in Spring AOP it is a method call.

**How it runs:** Spring creates a proxy, a JDK proxy when an interface exists or CGLIB otherwise. When a call goes through the proxy, the advice runs before or after the real method.

**Limits:**
- Self-invocation: an internal call skips the proxy, so advice does not run.
- Only public methods of proxied beans are intercepted.
- With CGLIB, `final` classes and methods cannot be proxied.
- Code that calls `new` directly is never intercepted.

**Pros:** shared concerns live in one place and can be switched on or off.

**Cons:** the flow is hard to follow because the code is not visible at the call site; the limits above cause silent bugs.

**When to use:** logging, metrics, tracing, method-level permission checks. Not for complex business rules.

**Q7. How does Spring Security process a request? How did authentication work in your last system?**


**Tiếng Việt**

**Nó là gì?** Spring Security là một chuỗi filter chạy trước controller. Mỗi filter làm một việc: lấy thông tin đăng nhập, kiểm tra, rồi gắn kết quả vào ngữ cảnh bảo mật.

**Ví dụ đời thường:** một tòa nhà có nhiều cửa kiểm soát liên tiếp. Cửa đầu xem thẻ, cửa sau kiểm tra bạn được vào tầng nào. Chỉ khi qua hết mới tới được phòng làm việc.

```java
@Bean
SecurityFilterChain chain(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(a -> a
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
        .build();
}
```

**Thành phần:**
- SecurityFilterChain: danh sách filter theo thứ tự.
- Filter xác thực: ví dụ đọc Bearer token hoặc username/password.
- AuthenticationManager và AuthenticationProvider: kiểm tra thông tin.
- SecurityContextHolder: lưu người dùng hiện tại, gắn theo luồng xử lý.

**Nó chạy ra sao:** request đi qua từng filter. Filter xác thực đọc token, kiểm tra chữ ký hoặc hỏi nơi lưu người dùng, rồi đặt `Authentication` vào SecurityContext. Sau đó filter phân quyền so với luật `authorizeHttpRequests`. Không đạt thì trả 401 (chưa đăng nhập) hoặc 403 (không đủ quyền).

**Ưu điểm:** tập trung, đã được kiểm chứng, dễ thêm cơ chế mới.

**Nhược điểm:** cấu hình phức tạp, thứ tự filter quan trọng và dễ sai; lỗi thường khó hiểu.

**Nên dùng khi nào:** dùng cho mọi API có người dùng. Với hệ thống nhiều service, bạn có thể đặt xác thực ở gateway và để service tin header đã được xác thực. Khi trả lời phỏng vấn, hãy kể đúng cách hệ thống của bạn xác thực: ai kiểm tra token, service nhận thông tin ra sao.

**English**

**What it is:** Spring Security is a chain of filters that runs before your controllers. Each filter does one job: read credentials, check them, then attach the result to the security context.

**Everyday example:** a building with several access gates in a row. The first gate checks the badge, the next checks which floors you may enter. You reach the office only after passing all of them.

```java
@Bean
SecurityFilterChain chain(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(a -> a
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
        .build();
}
```

**Components:**
- SecurityFilterChain: the ordered list of filters.
- Authentication filters: for example, read a Bearer token or username and password.
- AuthenticationManager and AuthenticationProvider: verify the credentials.
- SecurityContextHolder: stores the current user, tied to the request thread.

**How it runs:** the request passes through each filter. The authentication filter reads the token, verifies its signature or looks up the user, and puts an `Authentication` into the SecurityContext. Then the authorization step compares the request with the `authorizeHttpRequests` rules. If it fails, the response is 401 (not logged in) or 403 (not allowed).

**Pros:** centralised, well tested, and new mechanisms plug in easily.

**Cons:** configuration is complex, filter order matters, and errors are often confusing.

**When to use:** for any API with users. In a system with many services, authentication can sit at a gateway, and services trust the verified headers it sends. In an interview, describe exactly how your own system authenticates: who verifies the token and how downstream services learn the user.

**Q8. How do you design and version a REST API?**


**Tiếng Việt**

**Nó là gì?** Thiết kế REST API là định nghĩa tài nguyên, động từ, mã trạng thái và định dạng lỗi sao cho client dùng được lâu dài. Versioning là cách thay đổi API mà không làm hỏng client cũ.

**Ví dụ đời thường:** một quầy dịch vụ có biểu mẫu chuẩn. Nếu bạn đổi biểu mẫu, người đã quen điền theo mẫu cũ sẽ lỗi. Vì vậy cần giữ biểu mẫu cũ chạy song song một thời gian.

```
GET    /v1/orders/42          -> 200 OK, lấy một đơn hàng
POST   /v1/orders             -> 201 Created, tạo đơn mới
GET    /v1/orders?page=2      -> phân trang
404 / 422 -> lỗi có cấu trúc (RFC 7807 problem details)
```

**Thành phần:**
- Tài nguyên dạng danh từ, động từ là phương thức HTTP.
- Mã trạng thái rõ nghĩa (200, 201, 400, 401, 403, 404, 409, 422, 500).
- Versioning: trong đường dẫn (`/v1`), trong header, hoặc media type.
- Phân trang, lọc, và một định dạng lỗi thống nhất.

**Nó chạy ra sao:** client gọi theo hợp đồng. Thay đổi tương thích ngược (thêm trường tùy chọn) thì giữ nguyên version. Thay đổi phá vỡ (đổi tên trường, bỏ trường) thì tạo version mới và báo trước cho client.

**Ưu điểm:** dễ hiểu, dễ cache, công cụ hỗ trợ tốt.

**Nhược điểm:** nhiều version làm tăng chi phí bảo trì; over-fetching hoặc under-fetching khi client cần dữ liệu khác nhau.

**Nên dùng khi nào:** REST cho API công khai và giao tiếp giữa service khi dữ liệu có dạng tài nguyên rõ ràng. Luôn dùng version từ đầu và thêm trường thay vì đổi trường.

**English**

**What it is:** REST API design defines resources, verbs, status codes and error formats so clients can depend on them for a long time. Versioning changes an API without breaking old clients.

**Everyday example:** a service counter with a standard form. If you change the form, people who learned the old one will make mistakes. So you keep the old form working for a while.

```
GET    /v1/orders/42          -> 200 OK, get one order
POST   /v1/orders             -> 201 Created, create an order
GET    /v1/orders?page=2      -> paging
404 / 422 -> structured errors (RFC 7807 problem details)
```

**Components:**
- Nouns for resources; HTTP methods as the verbs.
- Clear status codes (200, 201, 400, 401, 403, 404, 409, 422, 500).
- Versioning in the path (`/v1`), in a header, or in the media type.
- Paging, filtering, and one consistent error format.

**How it runs:** clients call according to the contract. Backward-compatible changes, such as adding an optional field, keep the same version. Breaking changes, such as renaming or removing a field, create a new version and notify clients.

**Pros:** easy to understand, cacheable, well supported by tools.

**Cons:** many versions raise maintenance cost; clients may receive too much or too little data.

**When to use:** REST for public APIs and for service calls where the data maps naturally to resources. Version from the start, and add fields rather than renaming them.

**Q9. Which design patterns have you actually used? Explain SOLID briefly.**


**Tiếng Việt**

**Nó là gì?** Design pattern là cách giải quyết các bài toán thiết kế thường gặp. SOLID là năm nguyên tắc giúp class dễ thay đổi và dễ test.

**Ví dụ đời thường:** một bếp ăn có công thức chuẩn (template), có nhiều cách thanh toán có thể thay nhau (strategy), và có một người chuyên tạo món theo đơn (factory).

**Các pattern hay gặp:**
- **Strategy:** nhiều cách làm cùng một việc, chọn lúc chạy. Ví dụ nhiều cách tính phí vận chuyển.
- **Factory:** một chỗ tạo object theo loại.
- **Builder:** tạo object phức tạp từng bước.
- **Template method:** khung cố định, bước cụ thể để lớp con điền. `JdbcTemplate` là ví dụ trong Spring.
- **Observer:** phát sự kiện và để nhiều bên lắng nghe. Spring dùng `ApplicationEvent`.

**SOLID, nói ngắn:**
- S: một class chỉ có một lý do để thay đổi.
- O: mở để mở rộng, đóng để sửa đổi.
- L: lớp con thay được lớp cha mà không làm hỏng chương trình.
- I: interface nhỏ, đừng ép người dùng phụ thuộc vào thứ họ không cần.
- D: phụ thuộc vào interface, không phụ thuộc vào class cụ thể.

```java
interface ShippingFee { int of(Order o); }          // Strategy
class Express implements ShippingFee { ... }
class Standard implements ShippingFee { ... }
class Checkout { Checkout(ShippingFee fee) { ... } } // D: nhận interface qua constructor
```

**Nó chạy ra sao:** Spring tiêm các bean cùng interface vào một chỗ, chọn cái cần dùng theo qualifier hoặc điều kiện. Vì vậy Strategy và Dependency Inversion gắn chặt với DI.

**Ưu điểm:** code linh hoạt, dễ thay đổi và dễ test.

**Nhược điểm:** dễ over-engineering; thêm interface cho mọi thứ làm code khó đọc.

**Nên dùng khi nào:** chỉ áp dụng pattern khi có nhu cầu thật, ví dụ có ít nhất hai cách làm khác nhau. Khi phỏng vấn, nêu một ví dụ cụ thể bạn đã dùng và lý do.

**English**

**What it is:** design patterns are reusable answers to common design problems. SOLID is five principles that keep classes easy to change and test.

**Everyday example:** a kitchen has a standard recipe (template), interchangeable payment methods (strategy), and a person who prepares dishes to order (factory).

**Patterns you will meet:**
- **Strategy:** several ways to do the same job, chosen at run time, such as shipping fee rules.
- **Factory:** one place that creates objects by type.
- **Builder:** constructs a complex object step by step.
- **Template method:** a fixed skeleton where subclasses fill in steps. `JdbcTemplate` is a Spring example.
- **Observer:** publish an event and let many listeners react. Spring uses `ApplicationEvent`.

**SOLID in short:**
- S: a class has one reason to change.
- O: open for extension, closed for modification.
- L: a subclass can replace its parent without breaking the program.
- I: small interfaces; do not force clients to depend on methods they do not use.
- D: depend on abstractions, not concrete classes.

```java
interface ShippingFee { int of(Order o); }          // Strategy
class Express implements ShippingFee { ... }
class Standard implements ShippingFee { ... }
class Checkout { Checkout(ShippingFee fee) { ... } } // D: receives the interface via constructor
```

**How it runs:** Spring injects beans sharing an interface and selects one by qualifier or condition. That is why Strategy and dependency inversion fit naturally with DI.

**Pros:** flexible, easy to change and to test.

**Cons:** easy to over-engineer; interfaces everywhere make code harder to read.

**When to use:** apply a pattern only when there is a real need, such as two or more genuinely different behaviours. In an interview, give one concrete example from your own work and why you chose it.

**Q10. How do you test a Spring Boot service?**


**Tiếng Việt**

**Nó là gì?** Kiểm thử một service Spring Boot là viết test ở nhiều tầng: unit test không cần Spring, test từng lớp (slice), và integration test chạy cả hệ thống gần thật.

**Ví dụ đời thường:** kiểm tra một chiếc xe. Kiểm từng bánh xe riêng (unit), kiểm riêng động cơ (slice), rồi lái thử cả xe trên đường (integration).

```java
// Unit test: không cần Spring
@Test void tinhPhi() {
    var fee = new StandardFee();
    assertEquals(10, fee.of(order));
}

// Slice test: chỉ nạp tầng web
@WebMvcTest(OrderController.class)
class OrderControllerTest { @Autowired MockMvc mvc; @MockBean OrderService svc; }

// Integration test: database thật trong Docker
@SpringBootTest @Testcontainers
class OrderFlowIT { @Container static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16"); }
```

**Thành phần:**
- JUnit 5 và Mockito cho unit test.
- `@WebMvcTest`, `@DataJpaTest` nạp một phần context.
- `@SpringBootTest` nạp toàn bộ.
- Testcontainers chạy database hoặc Kafka thật trong Docker.

**Nó chạy ra sao:** unit test không khởi động Spring nên chạy trong mili giây. Slice test chỉ nạp một phần bean, nhanh hơn integration. Integration test khởi động cả context và kết nối hạ tầng thật.

**Ưu điểm:** phát hiện lỗi ở đúng tầng, test nhanh khi chạy nhiều.

**Nhược điểm:** integration test chậm và có thể không ổn định; mock quá nhiều làm test không còn ý nghĩa.

**Nên dùng khi nào:** unit test cho logic nghiệp vụ; slice test cho controller và repository; một ít integration test cho các luồng chính, dùng Testcontainers thay vì H2 để giống production.

**English**

**What it is:** testing a Spring Boot service means writing tests at several levels: plain unit tests without Spring, slice tests for one layer, and integration tests that run the system close to production.

**Everyday example:** checking a car. Test each wheel alone (unit), test the engine alone (slice), then take the whole car for a drive (integration).

```java
// Unit test: no Spring needed
@Test void calculatesFee() {
    var fee = new StandardFee();
    assertEquals(10, fee.of(order));
}

// Slice test: loads only the web layer
@WebMvcTest(OrderController.class)
class OrderControllerTest { @Autowired MockMvc mvc; @MockBean OrderService svc; }

// Integration test: a real database in Docker
@SpringBootTest @Testcontainers
class OrderFlowIT { @Container static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16"); }
```

**Components:**
- JUnit 5 and Mockito for unit tests.
- `@WebMvcTest` and `@DataJpaTest` load part of the context.
- `@SpringBootTest` loads everything.
- Testcontainers runs a real database or Kafka in Docker.

**How it runs:** unit tests do not start Spring, so they finish in milliseconds. Slice tests load only some beans, so they are faster than integration tests. Integration tests start the whole context and connect to real infrastructure.

**Pros:** errors are caught at the right layer, and fast tests give quick feedback.

**Cons:** integration tests are slow and can be flaky; too many mocks make tests meaningless.

**When to use:** unit tests for business logic; slice tests for controllers and repositories; a few integration tests for key flows, with Testcontainers rather than H2 so the setup matches production.
### Database

**Q11. How do indexes work, and when does an index not get used?**


**Tiếng Việt**

**Nó là gì?** Index là cấu trúc phụ giúp database tìm dòng nhanh hơn, giống mục lục cuối sách. Không phải mọi truy vấn đều dùng được index.

**Ví dụ đời thường:** tìm từ "database" trong một cuốn sách. Không có mục lục thì phải lật từng trang. Có mục lục (sắp xếp theo chữ cái) thì tìm ngay.

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
SELECT * FROM orders WHERE customer_id = 42;   -- dùng index
SELECT * FROM orders WHERE LOWER(email) = 'a@b.com';  -- không dùng index thường
```

**Thành phần:**
- B-tree là loại phổ biến nhất: cây cân bằng, dữ liệu sắp xếp.
- Index đơn cột hoặc ghép nhiều cột (thứ tự cột quan trọng).
- Trang dữ liệu trỏ tới dòng thật.

**Nó chạy ra sao:** optimizer đọc thống kê, rồi chọn giữa quét toàn bảng và đi qua index. Index không được dùng khi: hàm bọc cột (`LOWER(col)`), kiểu dữ liệu không khớp (so chuỗi với số), `LIKE '%abc'` có ký tự đại diện đầu, hoặc optimizer thấy quét bảng rẻ hơn (bảng nhỏ, tỷ lệ khớp lớn).

**Ưu điểm:** đọc nhanh hơn rất nhiều.

**Nhược điểm:** tốn dung lượng; mỗi lần insert, update, delete đều phải cập nhật index, làm ghi chậm hơn.

**Nên dùng khi nào:** cột thường dùng trong WHERE, JOIN, ORDER BY có độ chọn lọc cao. Kiểm tra bằng `EXPLAIN` trước và sau khi tạo index.

**English**

**What it is:** an index is an extra structure that lets the database find rows faster, like a book's index. Not every query can use one.

**Everyday example:** finding the word "database" in a book. Without an index you flip every page; with an alphabetical index you go straight there.

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
SELECT * FROM orders WHERE customer_id = 42;          -- uses the index
SELECT * FROM orders WHERE LOWER(email) = 'a@b.com';  -- usually does not use it
```

**Components:**
- B-tree is the most common type: a balanced tree with sorted keys.
- Single-column or composite indexes (column order matters).
- Leaf entries that point to the actual rows.

**How it runs:** the optimizer reads statistics and chooses between a full table scan and the index. An index is often skipped when a function wraps the column (`LOWER(col)`), when types do not match (comparing text with a number), when `LIKE` starts with a wildcard, or when a scan is cheaper (small table, many matching rows).

**Pros:** reads become much faster.

**Cons:** takes storage; every insert, update and delete must also maintain the index, so writes slow down.

**When to use:** columns used in WHERE, JOIN and ORDER BY that are selective. Check with `EXPLAIN` before and after adding one.

**Q12. What is a covering index? Clustered vs non-clustered?**


**Tiếng Việt**

**Nó là gì?** Covering index là index chứa đủ mọi cột mà truy vấn cần, nên database không phải đọc thêm dữ liệu từ bảng. Clustered index quyết định thứ tự lưu của chính bảng; non-clustered là index riêng trỏ về bảng.

**Ví dụ đời thường:** clustered giống một cuốn từ điển, các từ được xếp theo thứ tự trên trang. Non-clustered giống bảng tra ở cuối sách, ghi từ và số trang.

```sql
CREATE INDEX idx_cover ON orders(customer_id, status, total);
SELECT status, total FROM orders WHERE customer_id = 42;  -- đọc xong trong index, không chạm bảng
```

**Thành phần:**
- Clustered: dữ liệu bảng được sắp xếp theo khóa chính (InnoDB). Mỗi bảng chỉ có một.
- Non-clustered: một cấu trúc riêng chứa cột index và con trỏ về dòng (hoặc khóa chính).
- Covering: index đã có đủ cột trong SELECT và WHERE.

**Nó chạy ra sao:** với non-clustered, database tìm trong index rồi nhảy về bảng để lấy cột còn thiếu (gọi là lookup). Nếu index đã đủ cột, bước nhảy này bỏ đi.

**Ưu điểm:** covering index giảm I/O mạnh; clustered giúp truy vấn theo khoảng khóa chính nhanh.

**Nhược điểm:** index ghép nhiều cột nặng và dễ thừa; khóa chính dài làm mọi non-clustered index to ra (với InnoDB).

**Nên dùng khi nào:** chọn khóa chính ngắn, tăng dần để clustered hiệu quả. Tạo covering index cho truy vấn chạy rất thường xuyên.

**English**

**What it is:** a covering index contains every column a query needs, so the database never reads the table itself. A clustered index decides the physical order of the table; a non-clustered index is a separate structure that points back to the rows.

**Everyday example:** a clustered index is a dictionary whose entries are physically in alphabetical order. A non-clustered index is the lookup table at the back of a book, listing words and page numbers.

```sql
CREATE INDEX idx_cover ON orders(customer_id, status, total);
SELECT status, total FROM orders WHERE customer_id = 42;  -- answered from the index alone
```

**Components:**
- Clustered: table rows are stored in primary key order (InnoDB). Only one per table.
- Non-clustered: a separate structure holding indexed columns plus a pointer to the row (or the primary key).
- Covering: the index already has every column in SELECT and WHERE.

**How it runs:** with a non-clustered index, the database searches the index, then jumps to the table to fetch missing columns, called a lookup. If the index already contains every needed column, the jump is skipped.

**Pros:** a covering index cuts I/O sharply; a clustered index makes primary-key range queries fast.

**Cons:** wide composite indexes take space and may overlap; in InnoDB, a long primary key makes every non-clustered index larger.

**When to use:** pick a short, increasing primary key so the clustered index stays efficient. Build a covering index for frequent, important queries.

**Q13. A query is slow in production. What do you do?**


**Tiếng Việt**

**Nó là gì?** Đây là quy trình chẩn đoán một truy vấn chậm trên production: đo trước, xác định nguyên nhân, sửa, rồi đo lại.

**Ví dụ đời thường:** xe chạy chậm. Không thay bộ phận ngay mà gắn máy đo, xem đồng hồ, tìm đúng chỗ tắc, rồi mới sửa.

```sql
EXPLAIN ANALYZE
SELECT o.* FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE o.created_at > now() - interval '7 days';
```

**Thành phần:**
- Slow query log hoặc APM để tìm truy vấn chậm nhất.
- `EXPLAIN` / `EXPLAIN ANALYZE` để xem kế hoạch chạy và số dòng thật.
- Thống kê bảng, index hiện có, số kết nối đang chờ khóa.

**Nó chạy ra sao:** các bước làm chắc chắn: (1) tìm truy vấn tốn tài nguyên nhất. (2) Xem kế hoạch: có quét toàn bảng không, số dòng ước lượng có khớp thực tế không. (3) Kiểm tra index và các hàm bọc cột. (4) Xem khóa và giao dịch dài. (5) Sửa: thêm index, viết lại truy vấn, phân trang, hoặc cache. (6) Đo lại trên dữ liệu gần thật.

**Ưu điểm:** cách làm có hệ thống, sửa đúng nguyên nhân.

**Nhược điểm:** cần quyền truy cập và công cụ; `EXPLAIN ANALYZE` tự chạy truy vấn, nên cẩn thận với lệnh ghi.

**Nên dùng khi nào:** khi có cảnh báo latency hoặc khi một endpoint chậm đột ngột. Trong phỏng vấn, kể quy trình này theo thứ tự, và nói rõ bạn đo gì trước khi sửa.

**English**

**What it is:** a repeatable process for diagnosing a slow query in production: measure first, find the cause, fix it, then measure again.

**Everyday example:** a car runs slowly. You do not replace parts first; you plug in a diagnostic reader, look at the data, find the real bottleneck, then repair it.

```sql
EXPLAIN ANALYZE
SELECT o.* FROM orders o JOIN customers c ON c.id = o.customer_id
WHERE o.created_at > now() - interval '7 days';
```

**Components:**
- The slow query log or an APM tool to find the worst queries.
- `EXPLAIN` / `EXPLAIN ANALYZE` to see the plan and actual row counts.
- Table statistics, existing indexes, and sessions waiting on locks.

**How it runs:** (1) Find the most expensive query. (2) Read the plan: is there a full scan, and do estimated row counts match reality? (3) Check indexes and functions wrapped around columns. (4) Look for long transactions and lock waits. (5) Fix it: add an index, rewrite the query, paginate, or cache. (6) Measure again on realistic data.

**Pros:** a systematic method that fixes the real cause.

**Cons:** needs access and tools; `EXPLAIN ANALYZE` actually runs the query, so be careful with writes.

**When to use:** when a latency alert fires or an endpoint suddenly slows down. In an interview, walk through the steps in order and say what you measure before changing anything.

**Q14. Optimistic vs pessimistic locking?**


**Tiếng Việt**

**Nó là gì?** Đây là hai cách kiểm soát tranh chấp khi nhiều giao dịch cùng sửa một dòng. Optimistic: không khóa trước, khi lưu thì kiểm tra xem có ai sửa không. Pessimistic: khóa dòng ngay từ đầu.

**Ví dụ đời thường:**
- Optimistic: hai người cùng sửa một bản tài liệu. Khi lưu, hệ thống kiểm tra số phiên bản; nếu đã đổi thì báo "có người sửa trước rồi, tải lại".
- Pessimistic: chỉ một người được mở tài liệu để sửa, người khác phải chờ.

```java
@Version private Long version;           // optimistic: JPA tự kiểm tra khi update

@Lock(LockModeType.PESSIMISTIC_WRITE)     // pessimistic: SELECT ... FOR UPDATE
Optional<Account> findForUpdateById(Long id);
```

**Thành phần:**
- Optimistic: cột version hoặc timestamp; khi update có điều kiện `WHERE version = ?`.
- Pessimistic: khóa hàng (`SELECT ... FOR UPDATE`) và khóa có thời gian chờ.

**Nó chạy ra sao:** với optimistic, nếu số dòng cập nhật bằng 0 thì ném `OptimisticLockException`, và bạn thử lại. Với pessimistic, giao dịch thứ hai chờ tới khi giao dịch đầu commit hoặc rollback.

**Ưu điểm:** optimistic không chặn ai, tốt khi tranh chấp thấp. Pessimistic đảm bảo không xung đột khi tranh chấp cao.

**Nhược điểm:** optimistic phải xử lý retry; tranh chấp cao thì retry nhiều. Pessimistic có thể gây chờ, deadlock và giảm thông lượng.

**Nên dùng khi nào:** mặc định optimistic cho form sửa thông thường. Dùng pessimistic cho bài toán tồn kho, số dư tài khoản khi tranh chấp lớn và thao tác không được phép thất bại.

**English**

**What it is:** two ways to handle conflicts when several transactions change the same row. Optimistic: do not lock up front; when saving, check whether someone else changed it. Pessimistic: lock the row from the start.

**Everyday example:**
- Optimistic: two people edit one document. On save the system compares version numbers; if they differ, it says "someone changed it, reload".
- Pessimistic: only one person may open the document to edit; others wait.

```java
@Version private Long version;           // optimistic: JPA checks it on update

@Lock(LockModeType.PESSIMISTIC_WRITE)     // pessimistic: SELECT ... FOR UPDATE
Optional<Account> findForUpdateById(Long id);
```

**Components:**
- Optimistic: a version or timestamp column; updates use `WHERE version = ?`.
- Pessimistic: a row lock (`SELECT ... FOR UPDATE`), usually with a timeout.

**How it runs:** with optimistic locking, if zero rows are updated, JPA throws `OptimisticLockException` and you retry. With pessimistic locking, the second transaction waits until the first commits or rolls back.

**Pros:** optimistic never blocks anyone and suits low contention. Pessimistic prevents conflicts when contention is high.

**Cons:** optimistic needs retry logic, and high contention means many retries. Pessimistic can cause waits, deadlocks and lower throughput.

**When to use:** optimistic by default for ordinary edit forms. Pessimistic for inventory or account balances under heavy contention, where a conflict must not be silently retried.

**Q15. What is ACID? When would you choose NoSQL?**


**Tiếng Việt**

**Nó là gì?** ACID là bốn đảm bảo của giao dịch database: Atomicity (tất cả hoặc không gì cả), Consistency (luôn đúng luật), Isolation (các giao dịch không nhìn thấy trạng thái dở dang của nhau), Durability (đã commit thì không mất). NoSQL là nhóm database linh hoạt schema và mở rộng ngang, thường đánh đổi một phần ACID.

**Ví dụ đời thường:**
- Atomicity: chuyển tiền, hoặc cả hai đầu cùng đúng, hoặc không ai nhận được gì.
- Durability: đã ký biên lai thì không bị mất kể cả khi cúp điện.

**Thành phần:** transaction log (WAL), cơ chế khóa hoặc MVCC để cách ly, và quy tắc ràng buộc (khóa ngoại, unique, check).

**Nó chạy ra sao:** database ghi thay đổi vào log trước rồi mới cập nhật dữ liệu. Nếu lỗi, rollback bằng log. Khi commit, log được ghi xuống đĩa nên không mất khi mất điện.

**Khi nào chọn NoSQL?**
- Dữ liệu bán cấu trúc, schema thay đổi thường xuyên.
- Cần mở rộng ngang với khối lượng rất lớn.
- Mô hình truy cập đơn giản, theo khóa (cache, session, catalog).
- Chấp nhận nhất quán cuối cùng ở một số chỗ.

**Ưu điểm NoSQL:** mở rộng dễ, linh hoạt. **Nhược điểm:** join và giao dịch nhiều bảng yếu hơn, phải tự xử lý nhất quán.

**Nên dùng khi nào:** giữ quan hệ và ACID cho dữ liệu nghiệp vụ như đơn hàng, thanh toán. Chọn NoSQL khi bài toán thật sự cần, không chọn chỉ vì mốt.

**English**

**What it is:** ACID is the four guarantees of a database transaction: Atomicity (all or nothing), Consistency (rules always hold), Isolation (transactions do not see each other's half-finished state), Durability (committed data survives crashes). NoSQL is a family of databases with flexible schemas and horizontal scaling, often trading away part of ACID.

**Everyday example:**
- Atomicity: a money transfer either fully happens or does not happen at all.
- Durability: once a receipt is signed, it is not lost even if the power cuts out.

**Components:** a transaction log (write-ahead log), locking or MVCC for isolation, and constraints (foreign keys, unique, check).

**How it runs:** the database writes the change to the log first, then updates the data. On error it rolls back using the log. On commit the log is flushed to disk, so a power cut does not lose the commit.

**When to choose NoSQL?**
- Semi-structured data whose schema changes often.
- Horizontal scaling for very large volumes.
- Simple access patterns by key, such as caches, sessions and catalogues.
- Eventual consistency is acceptable in some places.

**NoSQL pros:** easy scaling, flexibility. **Cons:** weaker joins and multi-table transactions, consistency becomes your job.

**When to use:** keep relational ACID for core business data such as orders and payments. Choose NoSQL when the problem truly requires it, not because it is fashionable.
### JPA và Hibernate

**Q16. What is the N+1 problem and how do you fix it?**


**Tiếng Việt**

**Nó là gì?** N+1 là lỗi hiệu năng khi lấy N đối tượng cha rồi, với mỗi cha lại chạy thêm một truy vấn để lấy con. Tổng cộng là 1 + N truy vấn thay vì 1 hoặc 2.

**Ví dụ đời thường:** bạn cần danh sách 10 đơn hàng và tên khách của từng đơn. Thay vì hỏi một lần, bạn đi hỏi từng khách riêng, tổng cộng 11 lần.

```java
List<Order> orders = orderRepo.findAll();      // 1 truy vấn
for (Order o : orders) {
    o.getCustomer().getName();                  // mỗi vòng lặp thêm 1 truy vấn: N truy vấn
}
```

**Thành phần:**
- Quan hệ lazy: entity con chưa được tải cho tới khi truy cập.
- Cách sửa: `JOIN FETCH`, `@EntityGraph`, hoặc batch fetching (`@BatchSize`).

**Nó chạy ra sao:** Hibernate chạy truy vấn cha, sau đó khi code chạm vào thuộc tính của từng con, nó chạy một truy vấn riêng. Với `JOIN FETCH`, một truy vấn duy nhất lấy cả cha và con.

```java
@Query("select o from Order o join fetch o.customer")
List<Order> findAllWithCustomer();
```

**Ưu điểm của cách sửa:** giảm số truy vấn từ N xuống 1 hoặc vài truy vấn.

**Nhược điểm:** `JOIN FETCH` nhiều collection cùng lúc gây bùng nổ dòng (cartesian); phân trang với fetch collection cần cẩn thận.

**Nên dùng khi nào:** bật log SQL trong môi trường dev để thấy N+1. Với mỗi endpoint trả danh sách, chủ động chọn cách tải dữ liệu cần thiết thay vì để lazy mặc định.

**English**

**What it is:** the N+1 problem happens when you load N parent objects and then run one extra query per parent to load its children. The total is 1 + N queries instead of one or two.

**Everyday example:** you need 10 orders and each customer's name. Instead of one question, you ask each customer separately, eleven trips in total.

```java
List<Order> orders = orderRepo.findAll();      // 1 query
for (Order o : orders) {
    o.getCustomer().getName();                  // one extra query per loop: N queries
}
```

**Components:**
- Lazy associations: the child is not loaded until it is accessed.
- Fixes: `JOIN FETCH`, `@EntityGraph`, or batch fetching (`@BatchSize`).

**How it runs:** Hibernate runs the parent query, then, when the code touches each child, runs a separate query. With `JOIN FETCH` a single query brings parents and children together.

```java
@Query("select o from Order o join fetch o.customer")
List<Order> findAllWithCustomer();
```

**Pros of the fix:** the number of queries drops from N to one or a few.

**Cons:** fetching several collections at once creates a row explosion (cartesian product); pagination combined with a fetched collection needs care.

**When to use:** turn on SQL logging in development to spot N+1. For every endpoint that returns a list, choose deliberately how to load what it needs instead of relying on lazy defaults.

**Q17. Lazy vs eager loading? What is LazyInitializationException?**


**Tiếng Việt**

**Nó là gì?** Lazy loading là chỉ tải dữ liệu liên quan khi thật sự cần. Eager loading là tải luôn từ đầu. `LazyInitializationException` xảy ra khi bạn truy cập một quan hệ lazy nhưng session Hibernate đã đóng.

**Ví dụ đời thường:** bạn mượn một cuốn sách, nhưng phụ lục nằm trong một kho khác. Lazy là chỉ đi lấy phụ lục khi bạn mở đến nó. Nếu thư viện đã đóng cửa lúc đó, bạn không lấy được và báo lỗi.

```java
@ManyToOne(fetch = FetchType.LAZY)    // mặc định của @ManyToOne là EAGER, nên hãy đặt rõ
Customer customer;
```

**Thành phần:**
- `FetchType.LAZY` và `FetchType.EAGER`.
- Session (hoặc persistence context) của Hibernate: nơi lazy proxy truy vấn dữ liệu.

**Nó chạy ra sao:** lazy tạo một proxy thay cho đối tượng thật. Khi bạn gọi getter lần đầu, proxy mở session để truy vấn. Nếu session đã đóng (ví dụ sau khi method service kết thúc và đang render JSON), truy cập sẽ ném `LazyInitializationException`.

**Cách xử lý đúng:**
- Lấy dữ liệu cần trong cùng transaction (`@Transactional`) bằng `JOIN FETCH`.
- Dùng DTO trả về thay vì entity, để lúc render không chạm vào lazy.
- Tránh `spring.jpa.open-in-view=true` như một cách che lỗi.

**Ưu điểm:** lazy giảm truy vấn không cần thiết.

**Nhược điểm:** lazy dễ gây N+1 và lỗi lúc runtime; eager mặc định làm tải thừa dữ liệu.

**Nên dùng khi nào:** mặc định lazy cho mọi quan hệ. Chỉ lấy đúng những gì cần cho từng use case.

**English**

**What it is:** lazy loading fetches related data only when it is actually used. Eager loading fetches it up front. `LazyInitializationException` happens when you touch a lazy association after the Hibernate session has closed.

**Everyday example:** you borrow a book, but its appendix is stored in another warehouse. Lazy means you fetch the appendix only when you open to it. If the warehouse has closed by then, you cannot get it and you get an error.

```java
@ManyToOne(fetch = FetchType.LAZY)    // @ManyToOne defaults to EAGER, so state it explicitly
Customer customer;
```

**Components:**
- `FetchType.LAZY` and `FetchType.EAGER`.
- The Hibernate session (persistence context), which the lazy proxy uses to query.

**How it runs:** lazy loading puts a proxy in place of the real object. The first getter call makes the proxy use the session to query. If the session is closed (for example after the service method returns and JSON is being rendered), the access throws `LazyInitializationException`.

**Proper fixes:**
- Load what you need inside the same transaction (`@Transactional`) with `JOIN FETCH`.
- Return DTOs instead of entities, so rendering never touches a lazy field.
- Avoid `spring.jpa.open-in-view=true` as a way to hide the problem.

**Pros:** lazy avoids unnecessary queries.

**Cons:** lazy easily causes N+1 and runtime errors; eager defaults fetch too much data.

**When to use:** lazy by default for every association. Fetch exactly what each use case needs.

**Q18. Explain entity states and the first- and second-level cache.**


**Tiếng Việt**

**Nó là gì?** Entity state mô tả vòng đời một entity trong Hibernate: transient, managed, detached, removed. Cache là nơi lưu lại đối tượng đã tải để không phải truy vấn lại: first-level gắn với session, second-level dùng chung giữa các session.

**Ví dụ đời thường:** một món đồ có bốn trạng thái: mới mua chưa đăng ký (transient), đã đăng ký vào kho và đang được theo dõi (managed), đã mang ra ngoài kho (detached), đã bị bỏ đi (removed). Cache giống như kệ để đồ đã dùng gần đây: lấy trên kệ nhanh hơn đi kho.

```java
Order o = new Order();          // transient
em.persist(o);                  // managed: Hibernate theo dõi thay đổi
em.detach(o);                   // detached: thay đổi không được lưu nữa
em.remove(o);                   // removed
```

**Thành phần:**
- Persistence context (session): bộ nhớ đệm cấp một, bật mặc định.
- Second-level cache: cache dùng chung, cần cấu hình (ví dụ Caffeine, Ehcache, Redis).
- Query cache: lưu kết quả truy vấn, dùng ít vì dễ lỗi nhất quán.

**Nó chạy ra sao:** trong một session, lần thứ hai tìm cùng một id không truy vấn database nữa. Với second-level cache, các session khác cũng dùng được; khi entity thay đổi, cache được cập nhật hoặc xóa.

**Ưu điểm:** giảm truy vấn, tăng tốc đọc.

**Nhược điểm:** second-level cache có thể trả dữ liệu cũ; nhiều node mà cache cục bộ thì không đồng bộ; cache sai làm bug khó thấy.

**Nên dùng khi nào:** first-level cho mọi giao dịch. Second-level cho dữ liệu đọc nhiều, ít đổi (danh mục, cấu hình). Không cache dữ liệu thay đổi liên tục hoặc cần đúng ngay lập tức.

**English**

**What it is:** entity states describe an entity's life in Hibernate: transient, managed, detached, removed. Caches store loaded objects so they need not be queried again: the first-level cache belongs to a session, the second-level cache is shared across sessions.

**Everyday example:** an item has four states: newly bought and not yet registered (transient), registered in the warehouse and tracked (managed), taken out of the warehouse (detached), thrown away (removed). A cache is a shelf for things used recently; grabbing from the shelf beats walking to the warehouse.

```java
Order o = new Order();          // transient
em.persist(o);                  // managed: Hibernate tracks changes
em.detach(o);                   // detached: changes are no longer saved
em.remove(o);                   // removed
```

**Components:**
- The persistence context (session): the first-level cache, on by default.
- The second-level cache: shared, needs configuration (for example Caffeine, Ehcache, Redis).
- The query cache: stores query results; use sparingly because it is easy to get stale.

**How it runs:** inside one session, a second lookup of the same id does not query the database. With the second-level cache, other sessions benefit too; when an entity changes, the cache entry is updated or evicted.

**Pros:** fewer queries and faster reads.

**Cons:** the second-level cache can return stale data; with several nodes a local cache is not synchronised; a wrong cache setting creates hard-to-see bugs.

**When to use:** the first-level cache is always there. Use the second-level cache for read-heavy, rarely changing data such as catalogues and configuration. Do not cache data that changes constantly or must be exact at all times.

**Q19. How do you handle large batch inserts or updates with JPA?**


**Tiếng Việt**

**Nó là gì?** Batch insert hoặc update là ghi nhiều dòng trong một lần gửi, thay vì mỗi dòng một truy vấn riêng. Với JPA, nếu không cấu hình đúng thì mỗi dòng vẫn là một round-trip.

**Ví dụ đời thường:** bạn gửi 1000 lá thư. Gửi từng lá một thì mất 1000 chuyến bưu điện. Gom 100 lá vào một bao thì chỉ mất 10 chuyến.

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=100
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

```java
for (int i = 0; i < rows.size(); i++) {
    em.persist(rows.get(i));
    if (i % 100 == 0 && i > 0) { em.flush(); em.clear(); }   // đẩy và dọn bộ nhớ đệm
}
```

**Thành phần:**
- `hibernate.jdbc.batch_size`: số câu lệnh gom vào một batch.
- `flush` và `clear` của EntityManager: đẩy thay đổi xuống database và giải phóng bộ nhớ.
- Sinh id: `IDENTITY` làm tắt batch insert trong nhiều database; `SEQUENCE` với allocation size hỗ trợ batch tốt.

**Nó chạy ra sao:** Hibernate gom các câu INSERT hoặc UPDATE cùng loại thành batch khi flush. Nếu không gọi `clear`, persistence context giữ mọi entity và bộ nhớ tăng mãi, có thể gây OOM.

**Ưu điểm:** nhanh hơn nhiều lần khi lượng lớn.

**Nhược điểm:** `IDENTITY` cản trở batch; quên `clear` làm tràn bộ nhớ; batch lớn giữ khóa lâu.

**Nên dùng khi nào:** khi import hoặc xử lý hàng chục nghìn dòng. Với khối lượng rất lớn, cân nhắc JDBC thuần hoặc công cụ bulk của database.

**English**

**What it is:** batch insert or update sends many rows in fewer round-trips instead of one statement per row. With JPA, unless it is configured, each row still costs its own trip.

**Everyday example:** sending 1000 letters. Posting each one separately means 1000 trips to the post office. Bundling 100 per parcel means only 10 trips.

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=100
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

```java
for (int i = 0; i < rows.size(); i++) {
    em.persist(rows.get(i));
    if (i % 100 == 0 && i > 0) { em.flush(); em.clear(); }   // push and free memory
}
```

**Components:**
- `hibernate.jdbc.batch_size`: how many statements go into one batch.
- The EntityManager's `flush` and `clear`: push changes to the database and release memory.
- ID generation: `IDENTITY` disables JDBC batch inserts on many databases; `SEQUENCE` with an allocation size batches well.

**How it runs:** on flush, Hibernate groups INSERT or UPDATE statements of the same type into batches. Without `clear`, the persistence context keeps every entity, memory grows, and an OOM can follow.

**Pros:** much faster for large volumes.

**Cons:** `IDENTITY` blocks batching; forgetting `clear` exhausts memory; very large batches hold locks longer.

**When to use:** imports or processing tens of thousands of rows. For very large volumes, consider plain JDBC or the database's bulk loading tool.
## Technical: microservices, Kafka, system design

Ở mức senior, điểm được chấm là trade-off: mỗi câu trả lời nên có "khi nào dùng, khi nào không, và cái giá phải trả".

### Microservices

**Q1. Monolith vs microservices: when would you choose each?**


**Tiếng Việt**

**Nó là gì?** Monolith là một ứng dụng triển khai một khối. Microservices là nhiều dịch vụ nhỏ, mỗi cái sở hữu một miền nghiệp vụ và được triển khai riêng.

**Ví dụ đời thường:** một cửa hàng lớn một tòa nhà, mọi phòng chung một cửa và một hệ thống điện. Microservices giống một khu phố, mỗi cửa hàng tự lo kho, tự thuê nhân viên, và giao tiếp qua đường đi chung.

**Thành phần:**
- Monolith: một artifact, một database chung, một quy trình deploy.
- Microservices: nhiều service, database riêng cho từng service, pipeline riêng, và cần hạ tầng như gateway, service discovery, tracing.

**Nó chạy ra sao:** monolith gọi nhau trong bộ nhớ, nhanh và đơn giản để giao dịch. Microservices gọi nhau qua mạng, nên phải xử lý lỗi mạng, timeout, và nhất quán dữ liệu giữa các service.

**Ưu điểm microservices:** team độc lập, scale từng phần, cô lập lỗi tốt hơn.

**Nhược điểm microservices:** phức tạp vận hành, debug khó, chi phí mạng và nhất quán dữ liệu cao.

**Nên dùng khi nào:** bắt đầu với monolith có module rõ ràng. Tách service khi có nhiều team, miền nghiệp vụ tách bạch, và cần scale hoặc deploy độc lập. Tách sớm khi chưa hiểu domain thường gây hậu quả xấu.

**English**

**What it is:** a monolith is one application deployed as a single unit. Microservices are many small services, each owning a business domain and deployed separately.

**Everyday example:** a big store under one roof, with one entrance and one electrical system, versus a shopping street where each shop manages its own stock and staff and they share the road.

**Components:**
- Monolith: one artifact, one shared database, one deployment pipeline.
- Microservices: many services, a database per service, separate pipelines, and supporting infrastructure such as a gateway, service discovery and tracing.

**How it runs:** monolith modules call each other in memory: fast, and transactions are simple. Microservices call each other over the network, so you must handle network failures, timeouts and data consistency across services.

**Pros of microservices:** independent teams, scaling per part, better failure isolation.

**Cons of microservices:** operational complexity, harder debugging, higher network cost and consistency work.

**When to use:** start with a monolith that has clear modules. Split when several teams need independent release, the domains are clearly separate, and parts must scale or deploy independently. Splitting before the domain is understood usually hurts.

**Q2. How do services communicate, and how do you choose sync vs async?**


**Tiếng Việt**

**Nó là gì?** Giao tiếp đồng bộ là gọi và chờ trả lời ngay (HTTP, gRPC). Giao tiếp bất đồng bộ là gửi một thông điệp rồi tiếp tục, bên nhận xử lý sau (message broker như Kafka, RabbitMQ).

**Ví dụ đời thường:** đồng bộ là gọi điện hỏi và đứng chờ câu trả lời. Bất đồng bộ là gửi tin nhắn rồi làm việc khác, người kia đọc và trả lời khi rảnh.

```java
// Đồng bộ: chờ kết quả
PaymentResponse r = restClient.post().uri("/payments").body(req).retrieve().body(PaymentResponse.class);
// Bất đồng bộ: gửi sự kiện rồi đi tiếp
kafka.send("orders.created", order.id(), orderCreatedEvent);
```

**Thành phần:**
- Đồng bộ: REST, gRPC, timeout, retry.
- Bất đồng bộ: broker, topic hoặc queue, consumer.

**Nó chạy ra sao:** đồng bộ có chuỗi phụ thuộc trực tiếp, nếu một service chậm thì người gọi cũng chậm. Bất đồng bộ tách thời gian: người gửi không cần service nhận đang sống.

**Ưu điểm đồng bộ:** dễ hiểu, phản hồi ngay, dễ debug.

**Nhược điểm đồng bộ:** lan truyền lỗi và độ trễ theo chuỗi gọi.

**Ưu điểm bất đồng bộ:** tách rời, chịu tải đột biến tốt, dễ thêm consumer mới.

**Nhược điểm bất đồng bộ:** khó theo dõi luồng, nhất quán cuối cùng, phải xử lý trùng và thứ tự.

**Nên dùng khi nào:** cần kết quả ngay để trả cho người dùng thì dùng đồng bộ. Khi chỉ cần thông báo sự kiện hoặc tác vụ nặng có thể làm sau thì dùng bất đồng bộ.

**English**

**What it is:** synchronous communication means calling a service and waiting for the reply (HTTP, gRPC). Asynchronous means sending a message and carrying on, while the receiver processes it later (a broker such as Kafka or RabbitMQ).

**Everyday example:** synchronous is phoning someone and waiting on the line. Asynchronous is sending a text and getting on with your work; they reply when they are free.

```java
// Synchronous: wait for the result
PaymentResponse r = restClient.post().uri("/payments").body(req).retrieve().body(PaymentResponse.class);
// Asynchronous: publish an event and move on
kafka.send("orders.created", order.id(), orderCreatedEvent);
```

**Components:**
- Synchronous: REST, gRPC, timeouts, retries.
- Asynchronous: a broker, topics or queues, consumers.

**How it runs:** synchronous calls form a direct chain, so if one service is slow every caller is slow. Asynchronous calls decouple time: the sender does not need the receiver to be alive at that moment.

**Pros of synchronous:** simple, immediate responses, easy to debug.

**Cons of synchronous:** failures and latency spread along the call chain.

**Pros of asynchronous:** loose coupling, good at absorbing spikes, easy to add consumers.

**Cons of asynchronous:** harder to trace, eventual consistency, duplicates and ordering must be handled.

**When to use:** synchronous when the user needs the answer now. Asynchronous for event notifications and heavy work that can happen later.

**Q3. How do you keep data consistent across services?**


**Tiếng Việt**

**Nó là gì?** Nhất quán dữ liệu giữa nhiều service nghĩa là các service không dùng chung một transaction, nên phải dùng cách khác để đảm bảo trạng thái đúng cuối cùng. Cách phổ biến là Saga.

**Ví dụ đời thường:** đặt một chuyến du lịch gồm vé máy bay, khách sạn, xe đưa đón. Không có một giao dịch chung. Nếu khách sạn hết chỗ, bạn phải hủy vé máy bay đã đặt (bù trừ).

**Thành phần của Saga:**
- Các bước cục bộ, mỗi bước là một transaction trong một service.
- Bước bù (compensation) để hoàn tác khi bước sau thất bại.
- Hai kiểu điều phối: choreography (các service phát sự kiện cho nhau) và orchestration (một bộ điều phối ra lệnh).

**Nó chạy ra sao:** Saga chạy từng bước. Nếu bước N lỗi, chạy bù ngược lại các bước đã thành công. Trong thời gian chạy, hệ thống có trạng thái trung gian, nên UI và API phải chịu được điều đó.

```
Order: tạo đơn -> Payment: trừ tiền -> Stock: giữ hàng
Stock lỗi -> Payment: hoàn tiền -> Order: hủy đơn
```

**Ưu điểm:** không khóa toàn cục, các service vẫn độc lập.

**Nhược điểm:** phức tạp để viết và kiểm thử; có trạng thái trung gian; bước bù không phải lúc nào cũng hoàn tác hoàn toàn được.

**Nên dùng khi nào:** khi một nghiệp vụ trải nhiều service và cần nhất quán. Trước khi dùng Saga, thử xem có thể gộp thành một service không.

**English**

**What it is:** keeping data consistent across services means there is no single shared transaction, so you use other mechanisms to reach a correct final state. The common approach is the saga.

**Everyday example:** booking a trip with a flight, a hotel and a transfer. No single transaction covers all three. If the hotel is full, you must cancel the flight you already booked, which is a compensation.

**Saga components:**
- Local steps, each a transaction inside one service.
- Compensating steps that undo earlier work when a later step fails.
- Two coordination styles: choreography (services react to each other's events) and orchestration (one coordinator issues commands).

**How it runs:** a saga executes its steps in order. If step N fails, the completed steps are compensated in reverse. During the process the system is in intermediate states, so the UI and API must tolerate that.

```
Order: create order -> Payment: charge -> Stock: reserve
Stock fails -> Payment: refund -> Order: cancel
```

**Pros:** no global lock, each service stays autonomous.

**Cons:** hard to design and test; intermediate states are visible; some compensations cannot fully undo an action.

**When to use:** when one business process spans services and must end consistently. Before adopting a saga, check whether the work can stay inside one service.

**Q4. What is the outbox pattern?**


**Tiếng Việt**

**Nó là gì?** Outbox pattern đảm bảo việc ghi database và việc gửi sự kiện luôn đi cùng nhau. Thay vì gửi event trực tiếp (có thể mất nếu lỗi giữa chừng), bạn ghi event vào một bảng outbox trong cùng transaction với dữ liệu nghiệp vụ.

**Ví dụ đời thường:** một tờ phiếu được đặt vào hộp thư trong nhà trước. Một nhân viên định kỳ lấy phiếu đó đem đi gửi. Phiếu không bị thất lạc vì nó đã nằm an toàn trong nhà.

```sql
-- trong cùng transaction
INSERT INTO orders (...) VALUES (...);
INSERT INTO outbox (id, aggregate, type, payload) VALUES (..., 'Order', 'OrderCreated', '{...}');
```

**Thành phần:**
- Bảng outbox trong cùng database.
- Một tiến trình relay đọc outbox và gửi lên broker (polling, hoặc CDC như Debezium).
- Đánh dấu hoặc xóa bản ghi sau khi gửi thành công.

**Nó chạy ra sao:** commit đơn hàng và ghi outbox là một giao dịch nguyên tử. Relay gửi các dòng chưa gửi theo thứ tự. Nếu relay gửi xong nhưng chưa đánh dấu rồi bị lỗi, nó sẽ gửi lại, nên consumer phải xử lý trùng.

**Ưu điểm:** không mất sự kiện, không cần transaction phân tán.

**Nhược điểm:** thêm bảng và tiến trình relay; sự kiện đến với độ trễ nhỏ; cần xử lý trùng.

**Nên dùng khi nào:** khi service vừa ghi database vừa phát sự kiện và không được phép mất sự kiện. Kết hợp với idempotent consumer.

**English**

**What it is:** the outbox pattern guarantees that a database change and its event are published together. Instead of publishing directly (which can be lost if a crash happens in between), you write the event into an outbox table in the same transaction as the business data.

**Everyday example:** you place the delivery slip in an internal box first. A courier collects it regularly and sends it. The slip cannot get lost, because it is already safely inside.

```sql
-- inside the same transaction
INSERT INTO orders (...) VALUES (...);
INSERT INTO outbox (id, aggregate, type, payload) VALUES (..., 'Order', 'OrderCreated', '{...}');
```

**Components:**
- An outbox table in the same database.
- A relay process that reads the outbox and publishes to the broker (polling, or change data capture such as Debezium).
- Marking or deleting rows after successful publishing.

**How it runs:** committing the order and writing the outbox row is one atomic transaction. The relay publishes unsent rows in order. If it publishes but crashes before marking the row, it publishes again, so consumers must handle duplicates.

**Pros:** events are not lost, and no distributed transaction is needed.

**Cons:** an extra table and relay process; events arrive with a small delay; duplicates must be handled.

**When to use:** when a service writes to its database and also publishes events that must not be lost. Combine it with idempotent consumers.

**Q5. How do you make an operation idempotent?**


**Tiếng Việt**

**Nó là gì?** Idempotent nghĩa là thực hiện một thao tác nhiều lần vẫn cho kết quả như chỉ thực hiện một lần. Điều này quan trọng vì mạng hay retry, và một thao tác có thể được gửi hai lần.

**Ví dụ đời thường:** nút thang máy. Bấm nút "tầng 5" nhiều lần thì thang máy vẫn chỉ dừng ở tầng 5 một lần.

```java
// Client gửi một idempotency key cùng request
POST /payments   Idempotency-Key: 7f3c...-abc
// Server lưu key và kết quả; cùng key lần hai thì trả lại kết quả cũ, không trừ tiền lần nữa
```

**Thành phần:**
- Idempotency key do client tạo, gửi trong header.
- Bảng lưu key, trạng thái và kết quả đã trả.
- Ràng buộc unique trên key để chặn xử lý song song.

**Nó chạy ra sao:** server kiểm tra key. Nếu đã có và đã xong, trả kết quả cũ. Nếu đang xử lý, trả 409 hoặc chờ. Nếu chưa có, ghi key rồi xử lý. Consumer của message dùng cùng ý tưởng với event id đã xử lý.

**Ưu điểm:** retry an toàn, chống trùng khi lỗi mạng hoặc người dùng bấm hai lần.

**Nhược điểm:** phải lưu thêm trạng thái; cần dọn key cũ; thao tác bên ngoài (gọi API bên thứ ba) không tự idempotent.

**Nên dùng khi nào:** mọi API tạo tài nguyên quan trọng như thanh toán, đặt hàng; mọi consumer xử lý event.

**English**

**What it is:** an operation is idempotent if doing it several times has the same effect as doing it once. This matters because networks retry and requests can arrive twice.

**Everyday example:** a lift button. Pressing "floor 5" repeatedly still stops the lift at floor 5 only once.

```java
// The client sends an idempotency key with the request
POST /payments   Idempotency-Key: 7f3c...-abc
// The server stores key and result; a repeat with the same key returns the old result, no second charge
```

**Components:**
- An idempotency key generated by the client and sent in a header.
- A table storing the key, its status and the stored response.
- A unique constraint on the key to block concurrent duplicates.

**How it runs:** the server checks the key. If it exists and finished, it returns the stored response. If it is still in progress, it returns 409 or waits. If it is new, it records the key and processes the request. Message consumers apply the same idea by remembering processed event ids.

**Pros:** safe retries, protection against duplicates from network errors or double clicks.

**Cons:** extra state to store; old keys must be cleaned up; external calls, such as a third-party API, are not idempotent on their own.

**When to use:** every important create operation, such as payments and orders, and every event consumer.

**Q6. How do you make calls between services resilient?**


**Tiếng Việt**

**Nó là gì?** Resilience là khả năng hệ thống vẫn hoạt động ổn khi một service phụ thuộc chậm hoặc lỗi. Các kỹ thuật chính: timeout, retry có backoff, circuit breaker, bulkhead.

**Ví dụ đời thường:** cầu dao điện trong nhà. Khi quá tải thì tự ngắt để tránh cháy cả nhà; sau một lúc thử lại xem đã ổn chưa.

```java
@CircuitBreaker(name = "payment", fallbackMethod = "paymentFallback")
@Retry(name = "payment")
@TimeLimiter(name = "payment")
public CompletableFuture<Receipt> pay(Order o) { ... }
```

**Thành phần:**
- Timeout: không chờ mãi.
- Retry: thử lại có giới hạn và có khoảng chờ tăng dần (exponential backoff, có jitter).
- Circuit breaker: ba trạng thái đóng, mở, nửa mở. Khi lỗi nhiều thì mở và trả lỗi ngay.
- Bulkhead: giới hạn số lời gọi đồng thời tới một dịch vụ để không làm cạn tài nguyên chung.

**Nó chạy ra sao:** lời gọi có timeout. Lỗi tạm thời thì retry với khoảng chờ tăng. Nếu tỷ lệ lỗi vượt ngưỡng, circuit breaker mở và trả fallback ngay, cho dịch vụ kia thời gian hồi phục.

**Ưu điểm:** chặn lỗi lan rộng, hệ thống giữ được một phần chức năng.

**Nhược điểm:** cấu hình khó; retry quá tay có thể đánh sập dịch vụ đang yếu; fallback có thể trả dữ liệu cũ.

**Nên dùng khi nào:** mọi lời gọi qua mạng. Retry chỉ cho thao tác idempotent. Fallback cho chức năng không thiết yếu.

**English**

**What it is:** resilience means the system keeps working reasonably when a dependency is slow or failing. Core techniques: timeouts, retries with backoff, circuit breakers and bulkheads.

**Everyday example:** a circuit breaker in your house. When the load is too high it cuts power to prevent a fire, then after a while tries again to see if it is safe.

```java
@CircuitBreaker(name = "payment", fallbackMethod = "paymentFallback")
@Retry(name = "payment")
@TimeLimiter(name = "payment")
public CompletableFuture<Receipt> pay(Order o) { ... }
```

**Components:**
- Timeout: never wait forever.
- Retry: a bounded number of attempts with growing waits (exponential backoff, with jitter).
- Circuit breaker: three states, closed, open and half-open. When failures pile up it opens and fails fast.
- Bulkhead: caps concurrent calls to one dependency so it cannot drain shared resources.

**How it runs:** each call has a timeout. Temporary errors trigger a retry with a longer wait. If the failure rate passes the threshold, the breaker opens and returns the fallback immediately, giving the dependency time to recover.

**Pros:** stops failures from spreading, and the system keeps part of its function.

**Cons:** tricky to configure; aggressive retries can crush a struggling service; fallbacks may return stale data.

**When to use:** every network call. Retry only idempotent operations. Use fallbacks for non-critical features.

**Q7. What does an API gateway do? How is authentication handled across services?**


**Tiếng Việt**

**Nó là gì?** API gateway là điểm vào duy nhất cho client, đứng trước các service. Nó làm các việc chung như định tuyến, xác thực, giới hạn tốc độ, và ghi log.

**Ví dụ đời thường:** lễ tân của một tòa nhà văn phòng. Khách đến hỏi lễ tân, lễ tân kiểm tra thẻ, rồi dẫn đến đúng tầng.

**Thành phần:**
- Routing: chọn service theo đường dẫn.
- Xác thực: kiểm tra token một lần ở gateway.
- Rate limiting, logging, và đôi khi biến đổi request.

**Nó chạy ra sao:** client gửi request tới gateway. Gateway xác thực token (kiểm tra chữ ký hoặc gọi auth server), rồi chuyển tiếp tới service kèm thông tin người dùng đã xác thực, thường qua header. Service tin header đó vì chỉ gateway được truy cập nó trực tiếp.

```
Client -> Gateway (xác thực JWT, gắn X-User-Id) -> Order Service (tin X-User-Id)
```

**Ưu điểm:** xác thực một chỗ, thay đổi tập trung, client chỉ biết một địa chỉ.

**Nhược điểm:** gateway trở thành điểm nghẽn và điểm lỗi; phải bảo vệ kỹ để các service không bị bỏ qua gateway.

**Nên dùng khi nào:** khi có nhiều service và nhiều client. Đảm bảo mạng nội bộ chặn truy cập trực tiếp tới service.

**English**

**What it is:** an API gateway is the single entry point for clients in front of the services. It handles shared concerns such as routing, authentication, rate limiting and logging.

**Everyday example:** the reception desk of an office building. Visitors check in with reception, who verifies the badge and sends them to the right floor.

**Components:**
- Routing: choose the service by path.
- Authentication: verify the token once, at the gateway.
- Rate limiting, logging, and sometimes request transformation.

**How it runs:** clients send requests to the gateway. It verifies the token (checks its signature or calls the auth server), then forwards the request to the service with the verified user information, usually as a header. Services trust that header because they are reachable only through the gateway.

```
Client -> Gateway (verify JWT, add X-User-Id) -> Order Service (trusts X-User-Id)
```

**Pros:** authentication in one place, central policies, clients know one address.

**Cons:** the gateway can become a bottleneck and a single point of failure; services must not be reachable without it.

**When to use:** many services and many clients. Make sure the internal network blocks direct access to services.

**Q8. How do you observe and debug a distributed system?**


**Tiếng Việt**

**Nó là gì?** Observability là khả năng hiểu hệ thống đang làm gì từ dữ liệu nó phát ra. Ba trụ cột: log, metric, trace. Trong hệ phân tán, trace là thứ nối các service lại với nhau.

**Ví dụ đời thường:** một đoàn tàu qua nhiều ga. Log là nhật ký từng ga. Metric là đồng hồ đo tổng quát (đúng giờ bao nhiêu phần trăm). Trace là vé đi suốt hành trình, ghi thời điểm vào từng ga.

**Thành phần:**
- Log có cấu trúc, kèm `traceId` và `requestId`.
- Metric: số request, độ trễ (p95, p99), tỷ lệ lỗi.
- Trace: một trace ID đi xuyên suốt các service qua header, mỗi bước là một span.
- Công cụ: OpenTelemetry để thu thập, Prometheus, Grafana, Jaeger hoặc Tempo.

**Nó chạy ra sao:** service nhận request, tạo hoặc tiếp nhận trace ID, và truyền sang lời gọi tiếp theo. Mỗi service ghi span của mình. Khi có sự cố, mở trace để xem bước nào chậm hoặc lỗi, rồi xem log cùng trace ID.

**Ưu điểm:** tìm nguyên nhân nhanh, thấy được đường đi của một request.

**Nhược điểm:** thu thập quá nhiều dữ liệu tốn chi phí; cần kỷ luật đặt tên và trường log.

**Nên dùng khi nào:** ngay từ đầu, không đợi có sự cố. Đặt alert trên p99 và tỷ lệ lỗi, không chỉ trên CPU.

**English**

**What it is:** observability is the ability to understand what a system is doing from the data it emits. Three pillars: logs, metrics and traces. In a distributed system, traces are what connect services together.

**Everyday example:** a train passing several stations. Logs are the diary at each station. Metrics are the gauges (what share arrived on time). A trace is the ticket that records the time at each stop of one journey.

**Components:**
- Structured logs carrying `traceId` and `requestId`.
- Metrics: request counts, latency (p95, p99), error rate.
- Traces: one trace ID travels through services in headers; each step is a span.
- Tools: OpenTelemetry for collection, Prometheus and Grafana, Jaeger or Tempo.

**How it runs:** a service receives a request, creates or accepts a trace ID, and passes it along to the next call. Each service records its own span. During an incident you open the trace to see which step is slow or failing, then check logs using the same trace ID.

**Pros:** faster root-cause analysis and a clear view of one request's path.

**Cons:** collecting everything is expensive; naming and log fields need discipline.

**When to use:** from the start, not after the first outage. Alert on p99 latency and error rate, not only on CPU.

**Q9. Explain the CAP theorem in practical terms.**


**Tiếng Việt**

**Nó là gì?** CAP nói rằng khi có phân vùng mạng (P), một hệ thống phân tán chỉ chọn được một trong hai: Consistency (mọi node trả về dữ liệu mới nhất) hoặc Availability (mọi yêu cầu đều được trả lời, có thể là dữ liệu cũ).

**Ví dụ đời thường:** hai chi nhánh ngân hàng mất liên lạc với nhau. Hoặc một bên từ chối giao dịch để giữ số liệu chính xác (chọn C), hoặc cả hai vẫn phục vụ nhưng số dư có thể lệch tạm thời (chọn A).

**Thành phần:**
- Partition tolerance: mạng có thể đứt, và hệ thống phải tiếp tục chạy.
- Consistency và availability: hai mục tiêu xung đột trong lúc phân vùng.

**Nó chạy ra sao:** lúc bình thường, bạn có thể có cả hai. Khi mạng đứt giữa các node, mỗi node phải quyết định: chặn hay trả dữ liệu cũ. CAP không nói về lúc không có sự cố.

**Trong thực tế:** nhiều hệ thống chọn CP cho dữ liệu cần chính xác (số dư, tồn kho) và AP cho dữ liệu chấp nhận trễ (đếm lượt xem, feed). Phần lớn lựa chọn không phải là tất cả hay không gì cả; có thể đổi theo từng chức năng.

**Ưu điểm của cách nghĩ này:** giúp chọn có chủ đích thay vì mặc định.

**Nhược điểm:** CAP quá đơn giản, không nói về độ trễ (PACELC) hay mức nhất quán chi tiết.

**Nên dùng khi nào:** khi thiết kế một lưu trữ phân tán, hoặc khi giải thích vì sao một luồng dùng nhất quán cuối cùng.

**English**

**What it is:** CAP says that when a network partition (P) happens, a distributed system must choose between Consistency (every node returns the latest data) and Availability (every request gets a response, possibly stale).

**Everyday example:** two bank branches lose contact. Either one refuses transactions to keep figures exact (choosing C), or both keep serving customers and balances may briefly disagree (choosing A).

**Components:**
- Partition tolerance: networks can fail, and the system must keep running.
- Consistency and availability: the two goals that conflict during a partition.

**How it runs:** when things are healthy you can have both. When nodes lose contact, each must decide whether to refuse or answer with possibly old data. CAP says nothing about the normal, healthy case.

**In practice:** many systems choose CP for data that must be exact, such as balances or stock, and AP for data where delay is acceptable, such as view counts or feeds. The choice is usually per feature, not for the whole system.

**Pros of this view:** it helps you choose deliberately rather than by default.

**Cons:** CAP is a simplification; it ignores latency trade-offs (PACELC) and finer consistency levels.

**When to use:** when designing a distributed store, or when explaining why one flow accepts eventual consistency.
### Kafka và messaging

**Q10. Explain topics, partitions, offsets and consumer groups.**


**Tiếng Việt**

**Nó là gì?** Kafka lưu sự kiện trong các topic. Mỗi topic chia thành partition. Mỗi message có một offset trong partition. Consumer group là nhóm consumer cùng chia nhau đọc một topic.

**Ví dụ đời thường:** một tờ báo (topic) có nhiều tập (partition). Mỗi trang có số thứ tự (offset). Một nhóm người đọc chia nhau các tập, mỗi người đọc một tập, và nhớ mình đã đọc tới trang nào.

```java
@KafkaListener(topics = "orders", groupId = "billing")
public void onOrder(OrderCreated e) { ... }
```

**Thành phần:**
- Topic: tên luồng sự kiện.
- Partition: đơn vị song song và đơn vị thứ tự. Thứ tự chỉ đảm bảo trong một partition.
- Offset: vị trí của message trong partition.
- Consumer group: mỗi partition chỉ được một consumer trong nhóm đọc tại một thời điểm.

**Nó chạy ra sao:** producer ghi message vào một partition. Consumer đọc từ offset và commit offset sau khi xử lý. Nếu consumer chết, một consumer khác trong nhóm tiếp tục từ offset đã commit.

**Ưu điểm:** giữ được lịch sử, đọc lại được, thông lượng cao.

**Nhược điểm:** số consumer song song bị giới hạn bởi số partition; thứ tự toàn topic không có.

**Nên dùng khi nào:** khi nhiều consumer cần cùng một luồng sự kiện, hoặc cần đọc lại lịch sử. Chọn số partition theo lượng consumer muốn chạy song song.

**English**

**What it is:** Kafka stores events in topics. Each topic is split into partitions. Each message has an offset within its partition. A consumer group is a set of consumers that share the work of reading a topic.

**Everyday example:** a newspaper (topic) printed in several volumes (partitions). Each page has a number (offset). A group of readers splits the volumes, each reads one, and each remembers the last page they finished.

```java
@KafkaListener(topics = "orders", groupId = "billing")
public void onOrder(OrderCreated e) { ... }
```

**Components:**
- Topic: the named stream of events.
- Partition: the unit of parallelism and of ordering. Order is guaranteed only within one partition.
- Offset: the position of a message inside its partition.
- Consumer group: each partition is read by at most one consumer in the group at a time.

**How it runs:** a producer writes each message to one partition. Consumers read from their offset and commit the offset after processing. If a consumer dies, another consumer in the group resumes from the last committed offset.

**Pros:** keeps history, allows replay, high throughput.

**Cons:** the number of parallel consumers is capped by the number of partitions; there is no ordering across a whole topic.

**When to use:** when several consumers need the same event stream, or when history and replay matter. Choose the partition count based on how many consumers you want running in parallel.

**Q11. What is a message key and why use it?**


**Tiếng Việt**

**Nó là gì?** Message key là giá trị gắn với message để quyết định nó vào partition nào. Các message cùng key luôn vào cùng một partition.

**Ví dụ đời thường:** các đơn hàng của cùng một khách luôn được chuyển vào cùng một quầy, để quầy đó xử lý theo đúng thứ tự.

```java
kafka.send("orders", order.customerId(), event);   // cùng customerId -> cùng partition
```

**Thành phần:**
- Key: thường là id của thực thể cần giữ thứ tự (khách, đơn, tài khoản).
- Hàm băm trên key chọn partition.

**Nó chạy ra sao:** producer băm key, lấy số dư theo số partition, rồi gửi vào partition đó. Vì vậy cùng key luôn đi cùng một partition, và thứ tự trong partition đó được giữ.

**Ưu điểm:** giữ thứ tự cho từng thực thể, dữ liệu liên quan nằm cùng một chỗ.

**Nhược điểm:** key không đều (một khách cực lớn) gây lệch tải giữa các partition; đổi số partition làm thay đổi cách băm.

**Nên dùng khi nào:** khi thứ tự của một thực thể quan trọng. Nếu không cần thứ tự, có thể gửi không key để phân tải đều hơn.

**English**

**What it is:** a message key is a value attached to a message that decides which partition it goes to. Messages with the same key always land in the same partition.

**Everyday example:** all orders from one customer go to the same counter, so that counter processes them in the right order.

```java
kafka.send("orders", order.customerId(), event);   // same customerId -> same partition
```

**Components:**
- The key: usually the id of the entity whose order matters, such as a customer, order or account.
- A hash of the key that selects the partition.

**How it runs:** the producer hashes the key, takes it modulo the partition count, and sends to that partition. Identical keys therefore always share a partition, so their order is preserved.

**Pros:** per-entity ordering, related data stays together.

**Cons:** skewed keys (one very large customer) overload one partition; changing the partition count changes the mapping.

**When to use:** when the order of one entity matters. If order does not matter, send without a key for more even load.

**Q12. What delivery guarantees does Kafka offer?**


**Tiếng Việt**

**Nó là gì?** Delivery guarantee là cam kết về số lần một message được xử lý: at-most-once (có thể mất, không lặp), at-least-once (không mất, có thể lặp), exactly-once (đúng một lần trong phạm vi Kafka).

**Ví dụ đời thường:** gửi thư bảo đảm. Có thể gửi một lần và không biết có tới không (at-most-once). Có thể gửi lại tới khi có biên nhận, nhưng đôi khi người nhận nhận hai bản (at-least-once).

**Thành phần:**
- Producer: `acks`, idempotence, transaction.
- Consumer: thời điểm commit offset.
- Xử lý bên đích: idempotent consumer.

**Nó chạy ra sao:**
- At-least-once: consumer xử lý xong rồi mới commit offset. Nếu chết sau khi xử lý và trước khi commit, message được gửi lại.
- At-most-once: commit offset trước khi xử lý. Nếu chết giữa chừng thì message bị bỏ.
- Exactly-once: producer idempotent và transaction trong Kafka, cộng với commit offset và ghi kết quả trong cùng transaction. Ngoài Kafka (ví dụ ghi vào database) thì vẫn cần idempotent.

**Ưu điểm:** at-least-once là mặc định hợp lý, ít mất dữ liệu.

**Nhược điểm:** at-least-once cần xử lý trùng; exactly-once tốn hiệu năng và phức tạp hơn.

**Nên dùng khi nào:** at-least-once cộng idempotent consumer cho đa số trường hợp. Chỉ dùng exactly-once khi thật sự cần, và hiểu rõ phạm vi của nó.

**English**

**What it is:** a delivery guarantee is the promise about how many times a message is processed: at-most-once (may be lost, never duplicated), at-least-once (never lost, may be duplicated), exactly-once (effectively once within Kafka's scope).

**Everyday example:** registered post. Sending once and hoping is at-most-once. Resending until you get a receipt is at-least-once, but the recipient may get two copies.

**Components:**
- Producer settings: `acks`, idempotence, transactions.
- Consumer settings: when the offset is committed.
- Destination handling: idempotent consumers.

**How it runs:**
- At-least-once: the consumer processes, then commits the offset. A crash after processing but before the commit causes redelivery.
- At-most-once: the consumer commits first, then processes. A crash in between loses the message.
- Exactly-once: idempotent producers and Kafka transactions, with the offset commit and output written atomically. Outside Kafka, for example writing to a database, you still need idempotence.

**Pros:** at-least-once is a sensible default and rarely loses data.

**Cons:** at-least-once requires deduplication; exactly-once adds overhead and complexity.

**When to use:** at-least-once plus idempotent consumers in most cases. Use exactly-once only when truly needed, and understand its boundaries.

**Q13. What is a dead letter queue? What happens after a message lands there?**


**Tiếng Việt**

**Nó là gì?** Dead letter queue (DLQ) là nơi chứa message không xử lý được sau nhiều lần thử, để chúng không chặn các message khác và có thể xem xét sau.

**Ví dụ đời thường:** một hộp thư "chưa giao được". Thư sai địa chỉ không được giữ mãi ở bưu cục làm nghẽn đường; nó được chuyển vào hộp đó để nhân viên xem lại.

```java
@RetryableTopic(attempts = "4", backoff = @Backoff(delay = 2000, multiplier = 2))
@DltHandler
public void handleDlt(OrderCreated e, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String err) { ... }
```

**Thành phần:**
- Topic chính và các topic retry có độ trễ.
- Topic DLT (dead letter topic).
- Handler ghi log và cảnh báo khi message vào DLT.

**Nó chạy ra sao:** consumer lỗi thì retry theo lịch (có thể qua topic retry). Hết số lần thì đẩy sang DLT kèm lý do lỗi. Con người hoặc một công cụ sẽ kiểm tra, sửa, rồi đưa lại vào topic chính (replay).

**Ưu điểm:** không để một message lỗi làm kẹt cả partition; giữ lại dữ liệu để xử lý sau.

**Nhược điểm:** message trong DLT dễ bị bỏ quên nếu không có cảnh báo; đưa lại không đúng thứ tự.

**Nên dùng khi nào:** luôn có DLT cho mọi consumer quan trọng. Lỗi tạm thời thì retry; lỗi dữ liệu không đổi được thì đưa vào DLT ngay.

**English**

**What it is:** a dead letter queue (DLQ) holds messages that still fail after several attempts, so they do not block the others and can be examined later.

**Everyday example:** a "could not be delivered" tray in a post office. A letter with a wrong address is not held forever at the front counter; it goes to the tray for staff to check.

```java
@RetryableTopic(attempts = "4", backoff = @Backoff(delay = 2000, multiplier = 2))
@DltHandler
public void handleDlt(OrderCreated e, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String err) { ... }
```

**Components:**
- The main topic and delayed retry topics.
- A dead letter topic (DLT).
- A handler that logs and alerts when a message lands there.

**How it runs:** a failing consumer retries on a schedule, possibly through retry topics. After the limit, the message moves to the DLT with the error reason. A person or a tool inspects it, fixes the cause, and replays it to the main topic.

**Pros:** one bad message cannot stall a partition; the data is kept for later handling.

**Cons:** messages in the DLT are easy to forget without alerts; replay can change ordering.

**When to use:** every important consumer should have a DLT. Retry temporary errors; send permanent data errors to the DLT right away.

**Q14. What is a rebalance, and what is consumer lag?**


**Tiếng Việt**

**Nó là gì?** Rebalance là việc Kafka phân lại partition cho các consumer trong group khi có consumer vào, ra, hoặc bị coi là chết. Consumer lag là khoảng cách giữa offset mới nhất trong partition và offset consumer đã xử lý.

**Ví dụ đời thường:** một nhóm nhân viên chia nhau các khu vực. Khi có người nghỉ, các khu vực được chia lại. Trong lúc chia lại, không ai làm việc khu vực của mình. Lag là số thư đang chờ trong hộp của mỗi khu vực.

**Thành phần:**
- Group coordinator và các heartbeat của consumer.
- Chiến lược assignment (range, round-robin, cooperative sticky).
- Metric lag cho từng consumer group và partition.

**Nó chạy ra sao:** consumer gửi heartbeat. Nếu hết hạn (session timeout) hoặc xử lý quá lâu giữa hai lần poll (max.poll.interval), coordinator coi là rời nhóm và rebalance. Với eager rebalance, mọi consumer dừng; với cooperative, chỉ partition bị ảnh hưởng dừng.

**Lag tăng khi nào:** consumer chậm hơn tốc độ sinh message, hoặc đang rebalance liên tục.

**Ưu điểm:** rebalance tự động, không cần can thiệp; lag là chỉ số trực tiếp để biết hệ thống có theo kịp không.

**Nhược điểm:** rebalance thường xuyên làm chậm xử lý; lag có thể âm thầm tăng nếu không có alert.

**Nên dùng khi nào:** dùng cooperative rebalance, giữ xử lý mỗi message ngắn, và đặt alert trên lag. Tránh làm việc nặng trong listener làm quá max.poll.interval.

**English**

**What it is:** a rebalance is when Kafka reassigns partitions among the consumers of a group, because a consumer joined, left or was considered dead. Consumer lag is the gap between the latest offset in a partition and the offset the consumer has processed.

**Everyday example:** a team divides up areas. When someone leaves, the areas are reshuffled. During the reshuffle nobody works their area. Lag is the number of letters waiting in each area's tray.

**Components:**
- The group coordinator and consumer heartbeats.
- Assignment strategies (range, round-robin, cooperative sticky).
- The lag metric per consumer group and partition.

**How it runs:** consumers send heartbeats. If one expires (session timeout), or takes too long between polls (max.poll.interval), the coordinator treats it as gone and rebalances. With eager rebalancing every consumer stops; with cooperative rebalancing only affected partitions pause.

**When lag grows:** consumers process slower than messages arrive, or the group keeps rebalancing.

**Pros:** rebalancing is automatic; lag shows directly whether you keep up.

**Cons:** frequent rebalances slow processing; lag can grow silently without alerts.

**When to use:** prefer cooperative rebalancing, keep each message's processing short, and alert on lag. Avoid heavy work in listeners that exceeds max.poll.interval.

**Q15. Kafka vs RabbitMQ?**


**Tiếng Việt**

**Nó là gì?** Kafka là một log phân tán lưu sự kiện lâu dài để nhiều consumer đọc lại được. RabbitMQ là message broker truyền thống, đẩy message tới consumer và thường xóa khi đã được nhận và xác nhận.

**Ví dụ đời thường:** Kafka giống sổ nhật ký chung của công ty: ai cũng đọc được, đọc lại được, sổ giữ lại nhiều ngày. RabbitMQ giống hộp thư riêng: thư được giao cho người nhận, xong việc thì bỏ đi.

**Thành phần:**
- Kafka: topic, partition, offset, consumer group, retention theo thời gian hoặc dung lượng.
- RabbitMQ: exchange, queue, binding, routing key, acknowledgment.

**Nó chạy ra sao:** Kafka ghi tuần tự vào log và consumer tự theo dõi offset. RabbitMQ định tuyến message từ exchange vào queue, đẩy tới consumer, và xóa sau khi ack.

**Ưu điểm Kafka:** thông lượng rất cao, replay được, phù hợp event streaming và nhiều consumer độc lập.

**Nhược điểm Kafka:** vận hành phức tạp hơn, định tuyến linh hoạt kém hơn, và không có sẵn cơ chế ưu tiên hay delay phức tạp.

**Ưu điểm RabbitMQ:** định tuyến linh hoạt, hàng đợi đơn giản, ưu tiên và delay có sẵn.

**Nhược điểm RabbitMQ:** thông lượng thấp hơn ở quy mô rất lớn; không giữ lịch sử lâu để đọc lại.

**Nên dùng khi nào:** Kafka khi cần event log, nhiều consumer, replay và thông lượng cao. RabbitMQ khi cần work queue, định tuyến phức tạp, hoặc tác vụ nền đơn giản.

**English**

**What it is:** Kafka is a distributed log that keeps events for a long time so many consumers can read them again. RabbitMQ is a traditional message broker that pushes messages to consumers and usually deletes them once acknowledged.

**Everyday example:** Kafka is a company logbook: everyone can read it, read it again, and it is kept for days. RabbitMQ is a personal mailbox: a letter is delivered to a recipient and discarded once handled.

**Components:**
- Kafka: topics, partitions, offsets, consumer groups, retention by time or size.
- RabbitMQ: exchanges, queues, bindings, routing keys, acknowledgements.

**How it runs:** Kafka appends to a log and consumers track their own offsets. RabbitMQ routes messages from an exchange into queues, pushes them to consumers, and removes them after ack.

**Kafka pros:** very high throughput, replay, suits event streaming and many independent consumers.

**Kafka cons:** more operational work, less flexible routing, no built-in priority or complex delays.

**RabbitMQ pros:** flexible routing, simple queues, priority and delay features available.

**RabbitMQ cons:** lower throughput at very large scale; history is not kept for replay.

**When to use:** Kafka when you need an event log, many consumers, replay and high throughput. RabbitMQ for work queues, complex routing or simple background tasks.
### System design

*Khung trả lời cho mọi bài: làm rõ yêu cầu chức năng và phi chức năng → ước lượng tải → API → data model → kiến trúc tổng thể → đi sâu điểm nghẽn → lỗi và vận hành. Luôn hỏi lại trước khi vẽ.*

**Q16. Describe the architecture of your last project.**

"It was an endpoint management platform. \[Số lượng\] services in Go and Java behind an API gateway with forward auth. Agents on endpoints reported \[dữ liệu gì\] through \[giao thức\]; services communicated by \[REST/gRPC/message broker\]; data was stored in \[database\]. I owned \[service/module\]. The main challenges were \[quy mô, độ trễ, multi-tenant...\], which we handled by \[giải pháp\]."

*Ghi chú: câu này gần như chắc chắn được hỏi. Vẽ sẵn sơ đồ và tập nói trong 3 phút, kèm 2–3 quyết định thiết kế bạn bảo vệ được.*

**Q17. Design a URL shortener.**


**Tiếng Việt**

**Nó là gì?** URL shortener là dịch vụ biến một URL dài thành một mã ngắn, và khi có người truy cập mã đó thì chuyển hướng về URL gốc.

**Ví dụ đời thường:** một số phòng khách sạn. Khách không nhớ tên đầy đủ của khách sạn, nhưng nhớ số phòng; lễ tân tra số đó ra địa chỉ đầy đủ.

**Thành phần:**
- API tạo mã: nhận URL, trả mã ngắn.
- Bộ sinh mã: base62 từ một ID tăng dần, hoặc hash rồi cắt, hoặc sinh ngẫu nhiên có kiểm tra trùng.
- Kho lưu: bảng `code -> url`, đọc nhiều hơn ghi rất nhiều.
- Cache: Redis cho các mã được truy cập nhiều.
- Redirect: HTTP 301 hoặc 302 tới URL gốc.

```
POST /shorten {url} -> {code: "aB3x9"}
GET /aB3x9 -> 302 Location: https://...
```

**Nó chạy ra sao:** khi tạo, sinh mã, kiểm tra không trùng, lưu xuống kho. Khi redirect, tra cache trước; nếu không có thì đọc kho rồi đưa vào cache. Đọc chiếm đa số, nên hệ thống được tối ưu cho đọc.

**Ưu điểm của thiết kế:** đọc rất nhanh nhờ cache; dễ mở rộng bằng cách thêm bản đọc và chia shard theo mã.

**Nhược điểm và đánh đổi:** dùng ID tăng dần thì mã đoán được; dùng hash thì có thể trùng; cần dọn link hết hạn và thống kê lượt bấm không làm chậm đường redirect.

**Nên dùng khi nào:** thiết kế này là bài tập tốt để nói về ước lượng tải, cache, sharding và chọn kiểu mã. Trong phỏng vấn, bắt đầu từ yêu cầu và ước lượng số lượt đọc và ghi trước khi vẽ.

**English**

**What it is:** a URL shortener turns a long URL into a short code, and when someone opens the code it redirects them to the original URL.

**Everyday example:** a hotel room number. Guests do not remember the full hotel name, but they know the room number, and the front desk turns it into the full address.

**Components:**
- A create API: takes a URL and returns a short code.
- A code generator: base62 from an increasing ID, a hash truncated, or random codes with a uniqueness check.
- A store: a `code -> url` table, read far more than written.
- A cache: Redis for codes accessed often.
- The redirect: HTTP 301 or 302 to the original URL.

```
POST /shorten {url} -> {code: "aB3x9"}
GET /aB3x9 -> 302 Location: https://...
```

**How it runs:** on create, generate a code, check it is unused, store it. On redirect, check the cache first; on a miss, read the store and fill the cache. Reads dominate, so the design is optimised for reads.

**Pros:** very fast reads thanks to the cache; scales by adding read replicas and sharding by code.

**Cons and trade-offs:** sequential IDs make codes guessable; hashes can collide; expired links must be cleaned up, and click analytics must not slow the redirect.

**When to use:** a good exercise for talking about traffic estimates, caching, sharding and code design. In an interview, start from requirements and estimate reads and writes before drawing boxes.

**Q18. Design a rate limiter.**


**Tiếng Việt**

**Nó là gì?** Rate limiter giới hạn số request một client được gửi trong một khoảng thời gian, để bảo vệ hệ thống khỏi bị quá tải hoặc lạm dụng.

**Ví dụ đời thường:** quầy phát vé chỉ cho mỗi người lấy tối đa 3 vé mỗi phút. Ai lấy quá thì phải chờ.

**Thành phần:**
- Thuật toán: token bucket (có lượng token, mỗi request lấy một, nạp dần), sliding window, fixed window.
- Khóa định danh: theo user, IP, API key.
- Kho trạng thái: bộ nhớ trong máy cho một node, Redis cho nhiều node dùng chung.

**Nó chạy ra sao:** với token bucket, mỗi client có một xô chứa tối đa N token, nạp đều đặn. Request đến lấy một token; hết token thì trả 429 (Too Many Requests) kèm thời gian thử lại. Với nhiều node, các node phải dùng chung trạng thái, thường qua Redis với lệnh nguyên tử.

**Ưu điểm:** bảo vệ hệ thống, công bằng giữa client, phản ứng nhanh.

**Nhược điểm:** Redis thành điểm nghẽn hoặc điểm lỗi; trạng thái phân tán có thể không chính xác tuyệt đối; cần chọn cấu hình theo từng API.

**Nên dùng khi nào:** ở cổng vào hệ thống (gateway) cho API công khai. Với giới hạn nội bộ giữa service, dùng bulkhead hoặc giới hạn đồng thời thay vì chỉ rate limit.

**English**

**What it is:** a rate limiter caps how many requests a client can make in a time window, to protect the system from overload and abuse.

**Everyday example:** a ticket counter that gives each person at most 3 tickets a minute. Anyone who asks for more has to wait.

**Components:**
- Algorithms: token bucket (a bucket of tokens, each request takes one, tokens refill over time), sliding window, fixed window.
- An identity key: per user, IP address or API key.
- A state store: in memory for one node, or Redis shared across nodes.

**How it runs:** with a token bucket, each client has a bucket holding at most N tokens that refills steadily. A request takes a token; if none is left, the server returns 429 (Too Many Requests) with a retry hint. With several nodes they must share state, usually in Redis with atomic operations.

**Pros:** protects the system, fair among clients, reacts quickly.

**Cons:** Redis can become a bottleneck or point of failure; distributed counts are approximate; limits must be tuned per API.

**When to use:** at the entry point (the gateway) for public APIs. For limits between internal services, consider bulkheads or concurrency limits instead of rate limits alone.

**Q19. How do you use caching, and what can go wrong?**


**Tiếng Việt**

**Nó là gì?** Caching là lưu lại kết quả đã tính hoặc đã đọc ở nơi nhanh hơn, để lần sau lấy ra mà không phải tính lại hoặc đọc lại từ nguồn chậm.

**Ví dụ đời thường:** bạn để chìa khóa nhà ở móc gần cửa. Lần sau ra khỏi nhà không phải lục cả túi. Nhưng nếu bạn đổi ổ khóa mà quên đổi chìa trên móc, bạn sẽ mở cửa bằng chìa cũ.

**Thành phần:**
- Cache cục bộ (trong bộ nhớ app, như Caffeine) và cache phân tán (Redis, Memcached).
- Chiến lược: cache-aside (app tự đọc và ghi cache), write-through, write-behind.
- Thời gian sống (TTL) và cơ chế xóa (eviction, LRU).

**Nó chạy ra sao:** với cache-aside, app tìm trong cache; nếu không có thì đọc từ database, ghi vào cache với TTL, rồi trả về. Khi dữ liệu đổi, app xóa hoặc cập nhật cache.

**Những gì có thể sai:**
- Dữ liệu cũ: cache không được cập nhật khi nguồn đổi.
- Cache stampede: khi một key hết hạn, nhiều request cùng đập vào database.
- Cache penetration: liên tục hỏi khóa không tồn tại, cache không bao giờ hit.
- Cache không đồng bộ giữa nhiều node cục bộ.

**Ưu điểm:** giảm tải database, giảm độ trễ đáng kể.

**Nhược điểm:** tăng độ phức tạp, có nguy cơ trả dữ liệu cũ, và lỗi cache khó nhìn thấy.

**Nên dùng khi nào:** dữ liệu đọc nhiều, ít đổi, hoặc tính toán tốn kém. Đặt TTL hợp lý, xóa cache khi ghi, và có cách chống stampede (khóa nhẹ, TTL ngẫu nhiên).

**English**

**What it is:** caching keeps the result of a computation or a read in a faster place, so the next request does not recompute it or read the slow source again.

**Everyday example:** you keep your house key on a hook by the door. Next time you leave, you do not search your bag. But if you change the lock and forget to change the hook key, you will open the door with an old key.

**Components:**
- A local cache (inside the app, such as Caffeine) and a distributed cache (Redis, Memcached).
- Strategies: cache-aside (the app reads and writes the cache), write-through, write-behind.
- Time to live (TTL) and eviction (for example LRU).

**How it runs:** with cache-aside, the app checks the cache; on a miss it reads the database, stores the value with a TTL, and returns it. When the data changes, the app deletes or updates the cache entry.

**What can go wrong:**
- Stale data: the cache is not updated when the source changes.
- Cache stampede: when a hot key expires, many requests hit the database at once.
- Cache penetration: repeated requests for keys that do not exist, so the cache never helps.
- Local caches that disagree across nodes.

**Pros:** removes load from the database and cuts latency sharply.

**Cons:** adds complexity, risks stale reads, and cache failures are hard to see.

**When to use:** read-heavy, rarely changing data, or expensive computations. Set sensible TTLs, invalidate on write, and guard against stampedes with a short lock or randomised TTLs.

**Q20. How do you scale a database?**


**Tiếng Việt**

**Nó là gì?** Mở rộng database là tăng khả năng đọc và ghi của database khi dữ liệu và lưu lượng lớn lên. Có hai hướng: mở rộng dọc (máy mạnh hơn) và mở rộng ngang (nhiều máy).

**Ví dụ đời thường:** một quầy thu ngân. Mở rộng dọc là thuê nhân viên giỏi hơn làm một quầy. Mở rộng ngang là mở thêm quầy, và chia khách ra các quầy.

**Các kỹ thuật theo thứ tự thường làm:**
1. Tối ưu truy vấn và index.
2. Thêm cache cho dữ liệu đọc nhiều.
3. Read replica: nhiều bản sao chỉ đọc, phân tải đọc.
4. Phân vùng (partitioning) trong một database theo thời gian hoặc khóa.
5. Sharding: chia dữ liệu ra nhiều database theo khóa, mỗi shard một phần dữ liệu.

```
shard = hash(customer_id) % 4   -> chọn một trong 4 database
```

**Nó chạy ra sao:** replica nhận bản sao từ primary, có độ trễ, nên đọc từ replica có thể cũ. Sharding cần một khóa phân chia; truy vấn xuyên shard, join và giao dịch nhiều shard trở nên khó và chậm.

**Ưu điểm:** đọc tăng theo số replica; ghi tăng theo số shard.

**Nhược điểm:** replica có độ trễ; sharding làm phức tạp truy vấn, migration và vận hành; đổi số shard rất khó.

**Nên dùng khi nào:** làm từng bước, đo trước. Đừng shard khi tối ưu truy vấn và cache vẫn đủ. Chọn khóa shard theo mẫu truy cập chính để tránh truy vấn xuyên shard.

**English**

**What it is:** scaling a database means increasing its capacity to read and write as data and traffic grow. There are two directions: vertical scaling (a bigger machine) and horizontal scaling (more machines).

**Everyday example:** one cashier desk. Vertical scaling is hiring a faster cashier. Horizontal scaling is opening more desks and splitting customers between them.

**Techniques, usually in this order:**
1. Tune queries and indexes.
2. Add a cache for read-heavy data.
3. Read replicas: read-only copies that spread read load.
4. Partitioning inside one database, by time or key.
5. Sharding: split data across several databases by key, each shard holding part of the data.

```
shard = hash(customer_id) % 4   -> pick one of 4 databases
```

**How it runs:** replicas receive changes from the primary with some lag, so reads from a replica can be stale. Sharding needs a partition key; queries spanning shards, joins across shards and transactions across shards become hard and slow.

**Pros:** read capacity grows with replicas; write capacity grows with shards.

**Cons:** replication lag; sharding complicates queries, migrations and operations; changing the shard count is hard.

**When to use:** step by step, measuring at each step. Do not shard while tuning queries and caching are still enough. Choose the shard key from the main access pattern to avoid cross-shard queries.
## Technical: CI/CD, cloud, DevOps

Đây là điểm yếu bạn tự nhận, và cách vá nhanh nhất là tự dựng một pipeline thật trong 2–3 ngày rồi trả lời bằng kinh nghiệm đó. Developer senior chỉ cần hiểu và đã từng làm, không cần sâu như DevOps engineer.

### Bài thực hành: dựng pipeline cho một Spring Boot service (8–10 giờ)

1. **CI cơ bản:** GitHub Actions chạy build và unit test trên mọi push và pull request; bật branch protection để test fail thì không merge được.
2. **Quality gate:** thêm Checkstyle hoặc SonarCloud, coverage bằng JaCoCo, và dependency scan.
3. **Đóng gói:** Dockerfile multi-stage, tag image theo commit SHA, push lên GitHub Container Registry.
4. **CD:** deploy lên Kubernetes local (`kind`) hoặc một dịch vụ cloud free tier; thêm manual approval trước production.
5. **Vận hành:** readiness và liveness probe, rollback về image trước, secrets lấy từ GitHub Secrets.

Workflow tối thiểu để bắt đầu (kiểm tra lại phiên bản action mới nhất khi dùng):

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - run: mvn -B verify
      - uses: docker/login-action@v3
        if: github.ref == 'refs/heads/main'
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        if: github.ref == 'refs/heads/main'
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

### CI/CD

**Q1. What is the difference between CI, continuous delivery and continuous deployment?**

"Continuous integration means everyone merges small changes often and each change is built and tested automatically. Continuous delivery means every change that passes the pipeline is releasable, and the production release is a manual decision. Continuous deployment removes that manual step: every passing change goes to production automatically."

**Q2. Walk me through the pipeline of your last project.**

"At \[Opswat/DXC\] we used \[Jenkins/GitLab CI/...\]. A merge request triggered compile, unit tests, static analysis and \[scan\]. After merge, the pipeline built a Docker image, pushed it to \[registry\] and deployed to \[dev/staging\] automatically. Production releases needed \[approval của ai\] and ran \[tần suất\]. I didn't own the pipeline, so I rebuilt an equivalent one myself with GitHub Actions, Docker and Kubernetes to understand each stage."

*Ghi chú: câu cuối biến điểm yếu thành bằng chứng chủ động học; chỉ nói khi đã làm xong bài thực hành.*

**Q3. What stages should a good pipeline have, and in what order?**

"Fast checks first: compile, unit tests, lint and static analysis. Then security scans for dependencies and secrets, then build the artifact once, run integration tests against it, publish it, deploy to a test environment, run smoke or end-to-end tests, and finally promote to production with an approval or automatically. The principle is fail fast and build once."

**Q4. What does 'build once, deploy many' mean?**

"The same immutable artifact, identified by commit SHA or version, is promoted through dev, staging and production. Only configuration changes per environment, injected through environment variables, config maps or a secret manager. Rebuilding per environment means production runs something that was never tested."

**Q5. Compare rolling, blue-green and canary deployments.**

"Rolling replaces instances gradually: no extra infrastructure, but two versions run together and rollback is slower. Blue-green runs the new version in a parallel environment and switches traffic at once: instant rollback, double the resources. Canary sends a small percentage of traffic to the new version and increases it while watching metrics: lowest risk, needs good monitoring and traffic control. All three require backward-compatible changes."

**Q6. How do you deploy database changes without downtime?**

"Schema changes are versioned with Flyway or Liquibase and run in the pipeline. I use expand and contract: first add the new column or table in a backward-compatible way, deploy code that writes both and reads the new one, backfill, then remove the old column in a later release. That way the old and new application versions can both run during a rolling deployment, and I can roll the code back."

**Q7. How do you roll back a bad release?**

"Redeploy the previous image tag, which is quick because artifacts are immutable; in Kubernetes that's `kubectl rollout undo`. Feature flags let me switch off a feature without redeploying. Database changes are the hard part, which is why migrations must be backward compatible. Afterwards I'd write up the cause and add a test or check so the pipeline catches it next time."

**Q8. Trunk-based development vs GitFlow?**

"Trunk-based uses short-lived branches merged to main at least daily, with feature flags hiding unfinished work; it suits continuous delivery and reduces merge conflicts. GitFlow uses long-lived develop and release branches; it suits scheduled releases and supporting several versions, at the cost of slower integration. I prefer trunk-based when the test suite is trustworthy."

**Q9. How do you manage secrets in a pipeline?**

"Never in the repository or image. They live in the CI system's secret store or a manager such as Vault or AWS Secrets Manager, are injected at runtime, masked in logs, scoped per environment and rotated. I prefer short-lived credentials through OIDC over long-lived keys, and I run secret scanning on commits."

**Q10. The pipeline takes 40 minutes. How do you speed it up?**

"Measure which stage is slow first. Then cache dependencies and Docker layers, run independent jobs in parallel, split or shard the test suite, move slow end-to-end tests to a later stage or nightly run, build only affected modules, and fix flaky tests that cause reruns."

**Q11. What quality gates do you put in a pipeline?**

"Tests must pass, static analysis with no new critical issues, coverage on new code above an agreed threshold, no known critical vulnerabilities in dependencies or the image, and at least one approving code review. Gates should be fast and trusted; a gate people routinely bypass is worse than none."

### Docker và Kubernetes

**Q12. Image vs container? How do you write a good Dockerfile for a Java service?**

"An image is an immutable, layered template; a container is a running instance of it. For Java I use a multi-stage build: compile with a JDK image, run on a slim JRE image. I order instructions so dependencies are cached before source code, run as a non-root user, pin base image versions, and let the JVM size the heap from the container limit with `-XX:MaxRAMPercentage`."

**Q13. Explain Pod, Deployment, Service, Ingress, ConfigMap and Secret.**

"A Pod is one or more containers sharing network and storage. A Deployment manages replicas and rolling updates. A Service gives a stable address and load-balances across pods. An Ingress routes external HTTP traffic to services. ConfigMaps and Secrets hold configuration and sensitive values outside the image."

**Q14. Liveness vs readiness probes?**

"Readiness says whether the pod can receive traffic; failing it removes the pod from the Service but doesn't restart it. Liveness says whether the process is stuck; failing it restarts the container. Liveness shouldn't check dependencies such as the database, otherwise a database outage restarts every pod. Spring Boot Actuator exposes both. With graceful shutdown they give zero-downtime rollouts."

**Q15. How do you set resources and scale?**

"Requests are what the scheduler reserves; limits are the cap. Exceeding the memory limit gets the container killed, and exceeding the CPU limit throttles it. The Horizontal Pod Autoscaler adds replicas based on CPU or custom metrics such as queue lag. The service has to be stateless for this to work."

### Cloud

**Q16. Which cloud services have you used?**

"\[Trả lời thật.\] On \[AWS/Azure/GCP\] I've worked with \[compute\], \[database\] and \[storage/queue\]. In AWS terms I know the building blocks: EC2 or ECS/EKS for compute, RDS for relational data, S3 for objects, SQS and SNS for messaging, IAM for access, and CloudWatch for logs and metrics."

*Ghi chú: nếu kinh nghiệm cloud còn mỏng, nói rõ phần nào đã làm thật, phần nào mới tự học. Người phỏng vấn senior nhận ra ngay câu trả lời thuộc lòng.*

**Q17. What is infrastructure as code, and why use it?**

"Infrastructure is defined in versioned files, with Terraform or CloudFormation, and applied automatically. It makes environments reproducible, changes reviewable and auditable, and recovery faster than clicking in a console."

**Q18. What are the twelve-factor principles you apply most?**

"Configuration in the environment, stateless processes, logs as event streams written to stdout, backing services as attached resources, fast startup and graceful shutdown, and keeping dev, staging and production as similar as possible."

## Technical: coding và SQL

Bài code ở vòng này thường ở mức easy đến medium; điểm nằm ở cách bạn nói ra suy nghĩ và phân tích độ phức tạp, không chỉ ở đáp án.

*Cách làm mỗi bài: nhắc lại đề và hỏi ràng buộc (input rỗng, ký tự gì, kích thước) → nêu cách brute force và độ phức tạp → nêu cách tối ưu → code → chạy tay một ví dụ → nói time và space complexity.*

### Coding

**Q1. Find the length of the longest substring without repeating characters.**

Sliding window: giữ vị trí gần nhất của mỗi ký tự, khi gặp lại thì dời mép trái. Time O(n), space O(k) với k là số ký tự khác nhau.

```java
int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> last = new HashMap<>();
    int best = 0, left = 0;
    for (int right = 0; right < s.length(); right++) {
        Integer prev = last.put(s.charAt(right), right);
        if (prev != null && prev >= left) {
            left = prev + 1;
        }
        best = Math.max(best, right - left + 1);
    }
    return best;
}
```

**Q2. Given an int array, group the numbers into ranges 0–9, 10–19, and so on, using Java 8.**

Group theo `n / 10`; dùng `TreeMap` để các khoảng được sắp xếp. Giả định số không âm; hãy hỏi lại điều này.

```java
Map<String, List<Integer>> groupByRange(int[] nums) {
    Map<Integer, List<Integer>> byBucket = Arrays.stream(nums).boxed()
        .collect(Collectors.groupingBy(n -> n / 10, TreeMap::new, Collectors.toList()));
    Map<String, List<Integer>> result = new LinkedHashMap<>();
    byBucket.forEach((b, list) -> result.put(b * 10 + "-" + (b * 10 + 9), list));
    return result;
}
```

**Q3. Two Sum: return the indices of two numbers that add up to a target.**

Một lượt duyệt với map từ giá trị sang chỉ số. Time O(n), space O(n); brute force là O(n²).

```java
int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        Integer j = seen.get(target - nums[i]);
        if (j != null) {
            return new int[] {j, i};
        }
        seen.put(nums[i], i);
    }
    return new int[0];
}
```

**Q4. Find the first non-repeated character in a string, using streams.**

`LinkedHashMap` giữ thứ tự xuất hiện. Time O(n).

```java
Character firstUnique(String s) {
    return s.chars().mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(Function.identity(), LinkedHashMap::new, Collectors.counting()))
        .entrySet().stream()
        .filter(e -> e.getValue() == 1)
        .map(Map.Entry::getKey)
        .findFirst()
        .orElse(null);
}
```

**Q5. Check whether a string of brackets is valid.**

Dùng stack: gặp ngoặc mở thì push ngoặc đóng tương ứng, gặp ngoặc đóng thì pop và so sánh. Time O(n), space O(n).

```java
boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        switch (c) {
            case '(' -> stack.push(')');
            case '[' -> stack.push(']');
            case '{' -> stack.push('}');
            default -> {
                if (stack.isEmpty() || stack.pop() != c) {
                    return false;
                }
            }
        }
    }
    return stack.isEmpty();
}
```

**Q6. Given a list of employees, find the highest-paid employee in each department and the average salary per department.**

```java
Map<String, Optional<Employee>> topByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
        Collectors.maxBy(Comparator.comparingDouble(Employee::salary))));

Map<String, Double> avgByDept = employees.stream()
    .collect(Collectors.groupingBy(Employee::department,
        Collectors.averagingDouble(Employee::salary)));
```

*Các dạng nên luyện thêm: đảo chuỗi và palindrome, anagram, merge hai mảng đã sắp xếp, binary search, tìm phần tử trùng, LRU cache bằng `LinkedHashMap`, duyệt cây BFS/DFS.*

### SQL

**Q7. Find the second highest salary.**

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

"It returns NULL when there is no second value. For the Nth highest I'd use `DENSE_RANK()`."

**Q8. Find the top 3 salaries in each department.**

```sql
SELECT department_id, name, salary
FROM (
    SELECT e.*,
           DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rnk
    FROM employees e
) ranked
WHERE rnk <= 3;
```

"`ROW_NUMBER` gives exactly three rows per department; `RANK` leaves gaps after ties; `DENSE_RANK` doesn't."

**Q9. Find duplicate emails, and customers who have never placed an order.**

```sql
SELECT email, COUNT(*) AS cnt
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

SELECT c.id, c.name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

**Q10. WHERE vs HAVING? INNER vs LEFT JOIN? UNION vs UNION ALL?**

"`WHERE` filters rows before grouping; `HAVING` filters groups after aggregation. An inner join returns only matching rows; a left join keeps every row from the left table with NULLs where there is no match. `UNION` removes duplicates, which costs a sort or hash; `UNION ALL` keeps them and is faster."

## Behavioral và manager interview

Vòng này đánh giá bạn có làm việc được với khách hàng và team hay không; mọi câu trả lời nên là một câu chuyện thật theo STAR, dài khoảng 2 phút.

*STAR: Situation (bối cảnh, 1–2 câu) → Task (trách nhiệm của bạn) → Action (bạn đã làm gì, dùng "I" chứ không phải "we") → Result (con số hoặc kết quả cụ thể, và bài học). Các câu mẫu dưới đây là khung; phần trong ngoặc vuông phải là chuyện thật của bạn. Chuẩn bị 6–8 câu chuyện là đủ dùng cho hầu hết câu hỏi.*

### Behavioral

**Q1. Tell me about the most challenging project you've worked on.**

"At \[Opswat/DXC\] we had to \[mục tiêu\] under \[ràng buộc: deadline, quy mô, hệ thống cũ\]. I was responsible for \[phần của bạn\]. The hard part was \[vấn đề kỹ thuật cụ thể\]. I \[các bước: đo đạc, đề xuất phương án, thử nghiệm, triển khai\]. As a result \[kết quả có số liệu\]. I learned \[bài học\]."

**Q2. Describe a production incident you handled.**

"\[Thời điểm\], \[triệu chứng\] affected \[ai, bao nhiêu\]. I first mitigated by \[rollback / tắt feature / scale\], then found the root cause through \[log, metric, trace\]: \[nguyên nhân\]. I fixed it with \[giải pháp\] and added \[test, alert, runbook\] so it can't recur silently. I kept stakeholders updated every \[X\] minutes."

*Ghi chú: thứ tự "giảm thiệt hại trước, tìm nguyên nhân sau, rồi ngăn tái diễn" là thứ người phỏng vấn muốn nghe.*

**Q3. Tell me about a disagreement with a teammate or lead.**

"We disagreed on \[quyết định kỹ thuật\]. I thought \[quan điểm của bạn\]; they preferred \[quan điểm kia\]. I asked for their reasoning, wrote down the trade-offs of both options, and proposed \[prototype / benchmark / ý kiến bên thứ ba\]. We went with \[kết quả\]. Whether or not my option won, I committed to the decision. The relationship stayed \[tốt / tốt hơn\]."

**Q4. How do you handle unclear or changing requirements from a client?**

"On the insurance projects at DXC, requirements from \[khách hàng\] often \[thay đổi như thế nào\]. I clarified by restating the requirement in writing with concrete examples and edge cases, and confirmed it before estimating. When a change arrived mid-sprint, I explained the impact on scope and timeline and offered options, rather than just saying yes or no. That reduced \[rework / bug\] by \[kết quả\]."

**Q5. Tell me about a time you had to push back on a client or say no.**

"The client asked for \[yêu cầu\] by \[deadline\]. It wasn't feasible without \[rủi ro\]. I explained the risk with data, proposed \[phương án thay thế: chia giai đoạn, giảm phạm vi\], and we agreed on \[kết quả\]. The key was offering an alternative instead of only refusing."

**Q6. Tell me about a deadline you were at risk of missing.**

"We were \[X ngày\] from the release of \[tính năng\] when \[vấn đề\]. I flagged it early to \[lead/PM\] instead of hoping to catch up, split the work into must-have and can-wait, and \[hành động\]. We delivered \[phạm vi\] on time and \[phần còn lại\] in the next release."

**Q7. Have you mentored or led other engineers?**

"I \[onboard / review code / hướng dẫn\] \[số người\] engineers at \[công ty\]. My approach is to explain the reasoning in code reviews, pair on the first task in a new area, and give them ownership of something small but complete. One example: \[người đó tiến bộ thế nào\]."

*Ghi chú: nếu chưa từng lead chính thức, nói thật và dùng ví dụ mentoring không chính thức.*

**Q8. Tell me about a mistake you made.**

"I \[lỗi thật, có hậu quả vừa phải\]. I noticed it when \[cách phát hiện\], told the team immediately, and fixed it by \[hành động\]. Since then I \[thay đổi trong cách làm việc\]."

*Ghi chú: chọn lỗi thật, không chọn "lỗi" kiểu "tôi làm việc quá chăm".*

**Q9. How do you do code review, and how do you handle technical debt?**

"In reviews I look at correctness, readability, tests and design, in that order of risk; I ask questions rather than give orders, and separate blocking issues from suggestions. For technical debt I make it visible as tickets with the cost it causes, fix small items as part of related work, and negotiate time for larger ones with a clear benefit, such as fewer incidents or faster delivery."

**Q10. How do you estimate work and work in Scrum?**

"I break a story into tasks, identify unknowns, and spike the risky ones before committing. I estimate relatively in story points with the team and include testing, review and deployment. I raise blockers in the daily stand-up, and use retrospectives to change one concrete thing per sprint."

**Q11. How do you learn a new domain or technology quickly?**

"I moved from life insurance at DXC to cybersecurity at Opswat, and from Java to also writing Go. I start with the official docs and the existing codebase, build something small end to end, and ask domain experts focused questions. Within \[thời gian\] I was \[đóng góp gì\]."

**Q12. Where do you see yourself in three years?**

"As a strong senior or lead engineer who owns the design of a system and helps a team deliver. I want to deepen system design and cloud skills, and \[công ty\] is a good place for that."

### AI-assisted development

Câu hỏi về công cụ AI khi lập trình đang xuất hiện ngày càng nhiều; ví dụ một báo cáo phỏng vấn EPAM tháng 7/2026 ghi câu hỏi về Claude Code, prompt và token usage ([Glassdoor](https://www.glassdoor.com.hk/Interview/EPAM-Systems-Interview-E15544-RVW85790472.htm)).

**Q13. How do you use AI coding tools in your work?**

"I use \[công cụ bạn dùng thật\] for exploring unfamiliar code, generating tests and boilerplate, refactoring, and drafting documentation. I stay responsible for the result: I review every change, run the tests, and don't accept code I can't explain. I don't paste secrets or client data, and I follow the client's policy on AI tools."

**Q14. How do you write an effective prompt for a coding task?**

"I give context, the goal, constraints and the expected output: which files matter, what done looks like, what must not change, and how to verify, for example which tests to run. I split large tasks into small steps, ask for a plan before code on anything non-trivial, and provide examples of the existing style."

**Q15. What are tokens, and how do you control token usage and cost?**

"Models read and write text as tokens, and both cost and the context window are measured in them. Usage grows with everything in the context: the conversation history, files read and tool output. To control it I keep tasks focused, start a fresh session for a new task, point the tool at specific files instead of the whole repository, keep project instructions short, and use a smaller model for simple work. Long sessions also lose accuracy as the context fills, so this is about quality as well as cost."

## Câu hỏi cho interviewer và checklist

Luôn hỏi lại 2–3 câu ở cuối mỗi vòng; không hỏi gì bị xem là thiếu quan tâm.

### Câu hỏi nên hỏi

**Vòng HR**

- "What does the rest of the interview process look like, and what is the timeline?"
- "Is this position for a specific project, or will I be assigned after joining?"
- "What does the career path from Senior to Lead look like here?"

**Vòng technical**

- "What does the tech stack and architecture of the project look like?"
- "How does the team handle code review, testing and releases? How often do you deploy?"
- "What is the biggest technical challenge the team is facing now?"

**Vòng manager/client**

- "What would you expect me to achieve in the first three months?"
- "How is the team structured, and how much overlap with the client's time zone is expected?"
- "How do you measure success for this role?"

### Checklist trước ngày phỏng vấn

- [ ] Self-introduction 90 giây, đã ghi âm và nghe lại
- [ ] Câu trả lời về lý do rời Opswat và khoảng trống từ tháng 8
- [ ] Sơ đồ kiến trúc dự án Opswat và một dự án DXC, nói được trong 3 phút mỗi cái
- [ ] 6–8 câu chuyện STAR đã điền đủ phần trong ngoặc vuông
- [ ] Pipeline CI/CD tự dựng đã chạy được, repo sẵn sàng để chia sẻ
- [ ] Mọi công nghệ ghi trong CV đều trả lời được câu "bạn đã dùng nó như thế nào"
- [ ] Hai buổi mock bằng tiếng Anh đã xong, ba điểm yếu nhất đã vá
- [ ] Mức lương kỳ vọng và ngày có thể bắt đầu
- [ ] Kiểm tra camera, micro, mạng và IDE cho phần live coding
