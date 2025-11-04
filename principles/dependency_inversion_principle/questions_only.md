# Questions: Dependency Inversion Principle

## Understanding DIP Fundamentals

### Question 1: What is the Dependency Inversion Principle?

Provide a clear definition and explain what it means in practice.

---

### Question 2: What is the difference between high-level and low-level modules?

Explain the distinction and provide examples of each.

---

### Question 3: Why is DIP important in software design?

List the key benefits of following DIP and explain how it improves code quality.

---

## Dependency Inversion Through Abstractions

### Question 4: How do you create good abstractions for DIP?

What makes an abstraction good for dependency inversion?

---

### Question 5: Explain dependency injection and its types.

What are the different types of dependency injection and when should you use each?

---

### Question 6: Refactor the following code to follow DIP:

```dart
class OrderService {
  final DatabaseService _db = DatabaseService();
  final EmailService _email = EmailService();
  final PaymentGateway _payment = PaymentGateway();
  
  void processOrder(Order order) {
    _db.save('orders', order.toJson());
    _email.send(order.customerEmail, 'Order confirmed');
    _payment.charge(order.total);
  }
}
```

---

### Question 7: What is the difference between dependency injection and dependency inversion?

Explain how these two concepts relate to each other.

---

## DIP in Flutter/Dart

### Question 8: How would you apply DIP to Flutter state management?

Design a state management solution that follows DIP principles.

---

### Question 9: How does DIP relate to testing?

Explain how DIP makes testing easier and provide examples.

---

### Question 10: Refactor this Flutter ViewModel to follow DIP:

```dart
class ProductViewModel extends ChangeNotifier {
  final http.Client _client = http.Client();
  
  List<Product> _products = [];
  
  Future<void> loadProducts() async {
    final response = await _client.get(Uri.parse('https://api.example.com/products'));
    _products = parseProducts(response.body);
    notifyListeners();
  }
}
```

---

## Best Practices and Common Mistakes

### Question 11: What are common mistakes when applying DIP?

List common pitfalls and how to avoid them.

---

### Question 12: When should you create abstractions?

Provide guidelines for when to create interfaces vs when to use concrete classes.

---

### Question 13: How do you determine the right level of abstraction?

What factors should you consider when creating abstractions for DIP?

---

### Question 14: How does DIP work with other SOLID principles?

Explain how DIP relates to SRP, OCP, LSP, and ISP.

---

## Advanced Topics

### Question 15: How would you implement a dependency injection container in Dart?

Design a simple service locator or DI container for a Flutter application.

---

### Question 16: What is the difference between dependency injection and service locator pattern?

Compare these two dependency management approaches and their trade-offs.

---

### Question 17: How would you apply DIP to a Flutter widget that needs to fetch data?

Design a widget system that follows DIP for data fetching.

---

### Question 18: Refactor this code to use dependency injection:

```dart
class NotificationService {
  final EmailService _email = EmailService();
  final SmsService _sms = SmsService();
  final PushService _push = PushService();
  
  void sendNotification(String type, String message) {
    if (type == 'email') {
      _email.send(message);
    } else if (type == 'sms') {
      _sms.send(message);
    } else if (type == 'push') {
      _push.send(message);
    }
  }
}
```

---

### Question 19: How does DIP help with mocking in tests?

Explain how dependency inversion enables easier mocking and provide examples.

---

### Question 20: Design a repository pattern that follows DIP.

Create a repository system where different data sources (database, API, cache) can be easily swapped.

---

## Additional Practice Questions

### Question 21: How would you handle circular dependencies when applying DIP?

What strategies can you use to resolve circular dependencies while maintaining DIP?

---

### Question 22: What is the difference between dependency injection and inversion of control (IoC)?

Explain how these concepts relate and differ.

---

### Question 23: How would you apply DIP to a logging system?

Design a logging system where different log destinations (file, console, remote) can be easily swapped.

---

### Question 24: Refactor this authentication system to follow DIP:

```dart
class AuthService {
  final DatabaseService _db = DatabaseService();
  final JwtService _jwt = JwtService();
  final PasswordHasher _hasher = PasswordHasher();
  
  Future<bool> login(String email, String password) async {
    final user = await _db.query('SELECT * FROM users WHERE email = ?', [email]);
    if (user == null) return false;
    
    final isValid = await _hasher.verify(password, user['password']);
    if (!isValid) return false;
    
    final token = _jwt.generate(user['id']);
    return true;
  }
}
```

---

### Question 25: How does DIP support the Open/Closed Principle?

Explain how following DIP makes it easier to extend systems without modifying existing code.

