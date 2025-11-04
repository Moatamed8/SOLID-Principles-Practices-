# Questions: Interface Segregation Principle

## Understanding ISP Fundamentals

### Question 1: What is the Interface Segregation Principle?

Provide a clear definition and explain what it means in practice.

---

### Question 2: Why is ISP important in software design?

List the key benefits of following ISP and explain how it improves code quality.

---

### Question 3: What is a "fat interface" and why is it problematic?

Explain the problems that arise from having interfaces with too many methods.

---

## Interface Segregation Through Splitting

### Question 4: How do you segregate a fat interface?

Provide a step-by-step guide for breaking down a large interface into smaller, focused ones.

---

### Question 5: Refactor the following code to follow ISP:

```dart
abstract class UserService {
  void createUser(User user);
  User? getUser(int id);
  void updateUser(User user);
  void deleteUser(int id);
  void authenticate(String username, String password);
  void sendEmail(String to, String subject, String body);
  void logActivity(String activity);
  void generateReport();
  void exportData();
  void backup();
  void restore();
}
```

---

### Question 6: Explain interface composition and when to use it.

What is interface composition and in what scenarios should you use it?

---

### Question 7: What is the difference between interface segregation and creating separate classes?

When should you segregate interfaces versus creating separate classes?

---

## ISP in Flutter/Dart

### Question 8: How would you apply ISP to Flutter widgets?

Design a widget system that follows ISP principles.

---

### Question 9: Refactor this repository pattern to follow ISP:

```dart
abstract class Repository<T> {
  T? findById(int id);
  List<T> findAll();
  void save(T entity);
  void update(T entity);
  void delete(int id);
  void search(String query);
  void filter(Map<String, dynamic> criteria);
  void exportToCsv();
  void exportToJson();
  void sync();
  void backup();
}
```

---

### Question 10: How would you apply ISP to a state management system in Flutter?

Design a state management system with segregated interfaces.

---

## Best Practices and Common Mistakes

### Question 11: What are common mistakes when applying ISP?

List common pitfalls and how to avoid them.

---

### Question 12: How do you find the right balance between too much and too little segregation?

Provide guidelines for determining when to split interfaces.

---

### Question 13: Should you always split interfaces, or are there cases where a larger interface is acceptable?

Discuss when it's appropriate to keep interfaces larger.

---

### Question 14: How does ISP relate to other SOLID principles?

Explain how ISP works with SRP, OCP, LSP, and DIP.

---

## Advanced Topics

### Question 15: How does ISP help with testing and mocking?

Explain how smaller interfaces make testing easier.

---

### Question 16: Design a payment processing system that follows ISP.

Create interfaces for different payment operations and show how classes implement only what they need.

---

### Question 17: Refactor this notification system to follow ISP:

```dart
abstract class NotificationService {
  void sendEmail(String to, String subject, String body);
  void sendSms(String to, String message);
  void sendPush(String deviceToken, String message);
  void sendSlack(String channel, String message);
  void sendWhatsApp(String number, String message);
  void sendTelegram(String chatId, String message);
  void schedule(String type, DateTime time);
  void cancelSchedule(String id);
  void getStatus(String id);
  void getHistory();
  void exportLogs();
}
```

---

### Question 18: How would you handle backward compatibility when segregating interfaces?

What strategies can you use to maintain compatibility while refactoring to follow ISP?

---

### Question 19: Design a file system abstraction that follows ISP.

Create interfaces for different file operations (read, write, delete, etc.) and show how different file types implement only what they need.

---

### Question 20: How does ISP relate to the Adapter pattern?

Explain how ISP can be used with the Adapter pattern to create flexible designs.

---

## Additional Practice Questions

### Question 21: Refactor this data access layer to follow ISP:

```dart
abstract class DataAccess {
  void connect();
  void disconnect();
  void query(String sql);
  void execute(String sql);
  void beginTransaction();
  void commit();
  void rollback();
  void backup();
  void restore();
  void optimize();
  void analyze();
}
```

---

### Question 22: How would you apply ISP to a logging system?

Design a logging system with segregated interfaces for different logging capabilities.

---

### Question 23: What are the trade-offs between ISP and code duplication?

Discuss when interface segregation might lead to duplication and how to handle it.

---

### Question 24: Design a media player system that follows ISP.

Create interfaces for playback, recording, editing, and other media operations.

---

### Question 25: How does ISP help with dependency injection?

Explain how smaller interfaces make dependency injection more flexible and easier to manage.

