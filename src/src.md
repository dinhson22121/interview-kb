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

"Inversion of control means the container creates objects and wires their dependencies instead of the objects doing it themselves. I prefer constructor injection: dependencies are explicit and can be `final`, the object is never half-initialized, circular dependencies fail at startup, and unit tests need no Spring context."

**Q2. Describe the bean lifecycle and scopes.**

"Spring reads bean definitions, instantiates the bean, injects dependencies, calls aware callbacks, runs `BeanPostProcessor`s before initialization, then `@PostConstruct` or `afterPropertiesSet`, then post-processors after initialization, which is where AOP proxies are created. On shutdown it calls `@PreDestroy`. Scopes are singleton by default, prototype, and the web scopes request and session. Injecting a prototype into a singleton gives one instance unless I use `ObjectProvider` or a scoped proxy."

**Q3. How does @Transactional work, and when does it silently not work?**

"Spring wraps the bean in a proxy that opens a transaction before the method and commits or rolls back after it. It fails in three common cases: self-invocation, because a call from another method of the same class bypasses the proxy; non-public methods with the default proxy mode; and checked exceptions, which don't trigger rollback unless I set `rollbackFor`. Catching the exception inside the method also prevents rollback."

**Q4. Explain propagation and isolation.**

"Propagation defines how a method joins transactions: `REQUIRED` joins or creates one, `REQUIRES_NEW` suspends the current one and starts an independent one, for example for audit logs, and `NESTED` uses a savepoint. Isolation controls what concurrent transactions see: read committed prevents dirty reads, repeatable read also prevents non-repeatable reads, serializable prevents phantoms. MySQL InnoDB defaults to repeatable read; PostgreSQL defaults to read committed."

**Q5. How does Spring Boot auto-configuration work?**

"`@SpringBootApplication` enables auto-configuration. Boot loads the configuration classes listed in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` and applies each only if its conditions match, such as `@ConditionalOnClass`, `@ConditionalOnMissingBean` and `@ConditionalOnProperty`. So if I define my own `DataSource` bean, the default one backs off. I use the `--debug` conditions report to see why something was or wasn't configured."

**Q6. How does Spring AOP work, and what are its limits?**

"It's proxy-based: a JDK dynamic proxy for interfaces, or a CGLIB subclass otherwise. Advice runs around calls that go through the proxy. So it only intercepts external calls to public methods of Spring beans, not internal calls, private methods or final classes."

**Q7. How does Spring Security process a request? How did authentication work in your last system?**

"A request passes through a filter chain. An authentication filter extracts credentials, such as a JWT from the `Authorization` header, validates them and stores an `Authentication` in the `SecurityContext`. Authorization is then checked by URL rules or method security such as `@PreAuthorize`. At Opswat we used forward auth: the gateway called an auth service that validated the token and added identity headers, so downstream services trusted those headers and didn't re-authenticate. The trade-off is that services must only be reachable through the gateway."

**Q8. How do you design and version a REST API?**

"Resource-oriented URLs with plural nouns, correct HTTP methods and status codes, pagination and filtering on collections, a consistent error format, and idempotency: `PUT` and `DELETE` are idempotent by definition, and for `POST` I accept an idempotency key. I version in the path, such as `/v1`, make only backward-compatible changes within a version, and document with OpenAPI."

**Q9. Which design patterns have you actually used? Explain SOLID briefly.**

"Strategy for interchangeable business rules, for example \[tính phí bảo hiểm theo sản phẩm ở DXC\]; Factory to choose an implementation; Builder for complex objects; Template Method and Proxy inside Spring itself; Observer through application events. SOLID: single responsibility, open for extension but closed for modification, subtypes must be substitutable, small specific interfaces, and depend on abstractions rather than concrete classes."

**Q10. How do you test a Spring Boot service?**

"Mostly unit tests with JUnit 5 and Mockito, without a Spring context. Slice tests such as `@WebMvcTest` and `@DataJpaTest` for the web and persistence layers. A smaller number of integration tests with `@SpringBootTest` and Testcontainers, so they run against a real database and broker. I test behaviour, not implementation, and I don't chase a coverage number."

### Database

**Q11. How do indexes work, and when does an index not get used?**

"Most are B+ trees, which keep keys sorted, so they serve equality, range and prefix lookups in O(log n). A composite index follows the leftmost-prefix rule. An index is skipped when I apply a function or implicit type conversion to the column, use a leading wildcard in `LIKE`, when selectivity is low, or when the leading column isn't in the predicate. Indexes cost write time and storage, so I add them based on real queries."

**Q12. What is a covering index? Clustered vs non-clustered?**

"A covering index contains every column the query needs, so the engine doesn't read the table row. In InnoDB the primary key is the clustered index and the rows live in it; secondary indexes store the primary key and need a second lookup unless they cover the query."

**Q13. A query is slow in production. What do you do?**

"I find it in the slow query log or APM, run `EXPLAIN ANALYZE`, and look for full scans, wrong join order, filesort or temporary tables. Then I fix the cause: add or adjust an index, rewrite the query, fetch fewer columns, or paginate with keyset pagination instead of a large `OFFSET`. I verify with the plan and with production-like data volume. At \[công ty\] I reduced \[query\] from \[X\] to \[Y\]."

**Q14. Optimistic vs pessimistic locking?**

"Optimistic locking uses a version column: the update succeeds only if the version is unchanged, otherwise I retry or report a conflict. It suits low contention. Pessimistic locking uses `SELECT ... FOR UPDATE` to block others; it suits high contention on the same rows, such as balance updates, but needs short transactions and consistent lock order to avoid deadlocks."

**Q15. What is ACID? When would you choose NoSQL?**

"Atomicity, consistency, isolation, durability. I default to a relational database for transactional data with relationships. I'd choose a document or key-value store for flexible schemas, very high write volume or simple access by key, and Redis for caching, rate limiting and short-lived data."

### JPA và Hibernate

**Q16. What is the N+1 problem and how do you fix it?**

"Loading N parent entities and then touching a lazy association triggers one extra query per parent. I fix it with `JOIN FETCH` or an `@EntityGraph`, with batch fetching through `@BatchSize`, or with a DTO projection when I only need a few fields. I detect it by logging SQL or asserting query counts in tests."

**Q17. Lazy vs eager loading? What is LazyInitializationException?**

"Lazy loads the association on first access; eager loads it with the parent. I keep everything lazy and fetch explicitly per use case, because eager loading can't be turned off per query. The exception happens when a lazy association is accessed after the session is closed. The fix is to fetch what I need inside the transaction and return DTOs, not to enable open-session-in-view."

**Q18. Explain entity states and the first- and second-level cache.**

"Entities are transient, managed, detached or removed. Managed entities are tracked by the persistence context, which is the first-level cache: it's per session, guarantees one instance per row, and flushes changes automatically through dirty checking. The second-level cache is shared across sessions, optional, and useful for read-mostly reference data; it needs an invalidation strategy."

**Q19. How do you handle large batch inserts or updates with JPA?**

"Enable JDBC batching with `hibernate.jdbc.batch_size`, order inserts and updates, flush and clear the persistence context every batch to keep memory flat, and avoid `IDENTITY` generation because it disables insert batching. For very large volumes I use plain JDBC or a bulk statement."

## Technical: microservices, Kafka, system design

Ở mức senior, điểm được chấm là trade-off: mỗi câu trả lời nên có "khi nào dùng, khi nào không, và cái giá phải trả".

### Microservices

**Q1. Monolith vs microservices: when would you choose each?**

"Microservices give independent deployment, scaling and team ownership, but add network failures, distributed data, and operational cost. I'd start with a well-modularized monolith for a small team or an unclear domain, and split out services when there is a clear bounded context with different scaling or release needs. A distributed monolith, where services must be deployed together, is the worst of both."

**Q2. How do services communicate, and how do you choose sync vs async?**

"Synchronous REST or gRPC when the caller needs the answer now. Asynchronous messaging when the work can complete later, when I want to decouple availability, or when several consumers react to one event. Sync chains multiply latency and failure probability, so I keep them short and use events for everything else."

**Q3. How do you keep data consistent across services?**

"Each service owns its database, so I don't use distributed transactions. I use the saga pattern: a sequence of local transactions, each publishing an event, with compensating actions on failure. Choreography suits simple flows; an orchestrator suits long flows that need visibility. The result is eventual consistency, so the UI and APIs must tolerate intermediate states."

**Q4. What is the outbox pattern?**

"It solves the dual-write problem: updating the database and publishing a message can't be atomic. I write the business change and an outbox row in the same local transaction; a relay, by polling or change data capture such as Debezium, publishes the row to the broker. Delivery is at least once, so consumers must be idempotent."

**Q5. How do you make an operation idempotent?**

"The client sends an idempotency key, or I derive one from the message ID. I store processed keys with a unique constraint, in the same transaction as the business change, and return the stored result on a repeat. For updates I prefer absolute values or version checks over increments."

**Q6. How do you make calls between services resilient?**

"Timeouts on every call, retries with exponential backoff and jitter only for idempotent operations, a circuit breaker to stop calling a failing dependency, bulkheads to isolate thread pools, and a fallback where one makes sense. In Java I use Resilience4j. Retries without timeouts or limits cause retry storms."

**Q7. What does an API gateway do? How is authentication handled across services?**

"It's the single entry point: routing, TLS termination, authentication, rate limiting and request logging. At Opswat the gateway used forward auth to an auth service, which validated the token and passed identity as headers. The alternative is each service validating a JWT itself, which removes the trust assumption but duplicates logic. Between services I'd use mTLS or short-lived service tokens."

**Q8. How do you observe and debug a distributed system?**

"Three signals: structured logs with a correlation or trace ID, metrics such as rate, errors and latency percentiles, and distributed tracing with OpenTelemetry. I alert on symptoms users feel, such as error rate and p99 latency, and use traces to find which hop is slow."

**Q9. Explain the CAP theorem in practical terms.**

"During a network partition a system must choose between consistency and availability. So the real question per feature is: should it reject requests or serve possibly stale data? Payments choose consistency; a product catalogue chooses availability."

### Kafka và messaging

**Q10. Explain topics, partitions, offsets and consumer groups.**

"A topic is split into partitions, each an ordered, append-only log. Each record has an offset. Within a consumer group each partition is read by exactly one consumer, so partitions are the unit of parallelism; adding consumers beyond the partition count gives no benefit. Different groups each receive all records."

**Q11. What is a message key and why use it?**

"The key determines the partition, by hash. Records with the same key go to the same partition and keep their order. So I key by the entity ID, such as order ID, when order per entity matters. A poorly distributed key creates hot partitions."

**Q12. What delivery guarantees does Kafka offer?**

"At most once if I commit offsets before processing; at least once if I commit after, which is the usual choice and requires idempotent consumers. Exactly once is available within Kafka through idempotent producers and transactions, but as soon as a database or external call is involved I still need idempotency on my side."

**Q13. What is a dead letter queue? What happens after a message lands there?**

"It's a separate topic for messages that fail after the configured retries, so one poison message doesn't block the partition. I include the error and original metadata in headers, alert on DLQ volume, and have a process: inspect, fix the cause, then replay to the main topic or discard. A DLQ nobody monitors is just data loss with extra steps."

**Q14. What is a rebalance, and what is consumer lag?**

"A rebalance reassigns partitions when consumers join, leave or exceed `max.poll.interval.ms`. During it consumption pauses and uncommitted work can be reprocessed. Lag is the gap between the latest offset and the group's committed offset; growing lag means consumers are too slow, so I scale consumers up to the partition count or speed up processing."

**Q15. Kafka vs RabbitMQ?**

"Kafka is a durable distributed log: high throughput, replay, ordering per partition, many independent consumers. RabbitMQ is a broker with flexible routing, per-message acknowledgement and priorities, good for task queues. I pick Kafka for event streams and RabbitMQ for work distribution with complex routing."

### System design

*Khung trả lời cho mọi bài: làm rõ yêu cầu chức năng và phi chức năng → ước lượng tải → API → data model → kiến trúc tổng thể → đi sâu điểm nghẽn → lỗi và vận hành. Luôn hỏi lại trước khi vẽ.*

**Q16. Describe the architecture of your last project.**

"It was an endpoint management platform. \[Số lượng\] services in Go and Java behind an API gateway with forward auth. Agents on endpoints reported \[dữ liệu gì\] through \[giao thức\]; services communicated by \[REST/gRPC/message broker\]; data was stored in \[database\]. I owned \[service/module\]. The main challenges were \[quy mô, độ trễ, multi-tenant...\], which we handled by \[giải pháp\]."

*Ghi chú: câu này gần như chắc chắn được hỏi. Vẽ sẵn sơ đồ và tập nói trong 3 phút, kèm 2–3 quyết định thiết kế bạn bảo vệ được.*

**Q17. Design a URL shortener.**

"Requirements: create a short link, redirect fast, read-heavy. API: `POST /links` and `GET /{code}`. I generate the code by base62-encoding a unique ID from a sequence or ID generator, which avoids collisions. Storage is a key-value lookup from code to URL. Redirects are served from a cache such as Redis in front of the database, with a CDN for popular links. I'd add rate limiting on creation, expiry, and async click analytics through a queue."

**Q18. Design a rate limiter.**

"I'd use a token bucket per client key: it allows short bursts and is cheap. State lives in Redis so all instances share it, updated atomically with a Lua script. It sits in the gateway, returns 429 with `Retry-After`, and fails open if Redis is unavailable unless the endpoint is security-sensitive. A sliding window counter is the alternative when I need smoother limits."

**Q19. How do you use caching, and what can go wrong?**

"Cache-aside: read from cache, on miss read the database and populate with a TTL; on write, update the database and invalidate the key. Risks are stale data, a stampede when a hot key expires, which I handle with a lock or jittered TTLs, and cache penetration for missing keys, handled by caching negative results. A CDN applies the same idea at the edge for static and cacheable responses."

*Ghi chú: bạn chưa làm thực tế với CDN, nên nếu bị hỏi sâu hãy nói thẳng là bạn hiểu nguyên lý (edge cache, TTL, cache key, invalidation) nhưng chưa vận hành.*

**Q20. How do you scale a database?**

"In order: optimize queries and indexes, add caching, scale vertically, add read replicas for read-heavy load while accepting replication lag, then partition tables, and only last shard by a key such as tenant ID, because sharding complicates joins, transactions and rebalancing."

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
