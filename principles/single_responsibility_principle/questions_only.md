# Questions: Single Responsibility Principle

## Understanding SRP Fundamentals

### Question 1: What is the Single Responsibility Principle?

Provide a clear definition and a practical example showing both a violation and a correct implementation.

---

### Question 2: Why is SRP important in Flutter development?

Explain the benefits of following SRP in Flutter applications with concrete examples.

---

### Question 3: How do you identify if a class follows SRP?

List the key questions you should ask yourself when evaluating whether a class follows the Single Responsibility Principle.

---

## What is an SRP Violation?

### Question 4: Identify the SRP violation in the following code:

```dart
class OrderProcessor {
  void createOrder(Order order) {
    // Save to database
    final db = Database();
    db.insert('orders', order.toJson());
    
    // Send confirmation email
    final emailService = EmailService();
    emailService.send(order.customerEmail, 'Order confirmed');
    
    // Calculate tax
    final tax = order.total * 0.15;
    
    // Log the order
    Logger.log('Order created: ${order.id}');
  }
}
```

Refactor this code to follow SRP.

---

### Question 5: What are common signs of SRP violations in Flutter widgets?

List the common patterns that indicate a Flutter widget is violating SRP, and provide examples of how to fix them.

---

### Question 6: How does SRP violation affect testability?

Explain how violating SRP makes code harder to test, and provide examples comparing testable vs. non-testable code.

---

## Monolithic Class Refactoring

### Question 7: Refactor the following monolithic class following SRP:

```dart
class UserService {
  final List<User> _users = [];
  
  // User management
  void addUser(User user) {
    if (_validateEmail(user.email)) {
      _users.add(user);
      _saveToFile(user);
      _sendWelcomeEmail(user);
      _logAction('User added: ${user.email}');
    }
  }
  
  // Validation
  bool _validateEmail(String email) {
    return email.contains('@') && email.contains('.');
  }
  
  // File operations
  void _saveToFile(User user) {
    final file = File('users.json');
    final content = jsonEncode(user.toJson());
    file.writeAsStringSync(content);
  }
  
  // Email operations
  void _sendWelcomeEmail(User user) {
    final emailService = EmailService();
    emailService.send(user.email, 'Welcome!');
  }
  
  // Logging
  void _logAction(String message) {
    print('LOG: $message');
  }
  
  // Search
  User? findUser(String email) {
    return _users.firstWhere(
      (u) => u.email == email,
      orElse: () => throw UserNotFoundError(),
    );
  }
  
  // Statistics
  int getUserCount() => _users.length;
  double getAverageAge() {
    final total = _users.fold(0, (sum, u) => sum + u.age);
    return total / _users.length;
  }
}
```

Identify all responsibilities and refactor into separate classes. Explain the benefits of your refactoring.

---

### Question 8: How do you refactor a Flutter StatefulWidget that violates SRP?

Provide a step-by-step guide with code examples showing how to extract responsibilities from a monolithic Flutter widget.

---

### Question 9: What are the steps to refactor a monolithic class?

List and explain the general steps you should follow when refactoring a monolithic class to follow SRP.

---

### Question 10: How do you balance SRP with practical development needs?

Discuss when it's appropriate to be strict about SRP and when flexibility might be acceptable. Provide guidelines for making this decision.

---

## Additional Practice Questions

### Question 11: Analyze the following code and identify SRP violations:

```dart
class ShoppingCart {
  List<CartItem> items = [];
  double total = 0;
  
  void addItem(Product product, int quantity) {
    items.add(CartItem(product, quantity));
    _calculateTotal();
    _applyDiscountIfEligible();
    _saveToLocalStorage();
    _updateUI();
  }
  
  void _calculateTotal() {
    total = items.fold(0, (sum, item) => sum + item.total);
  }
  
  void _applyDiscountIfEligible() {
    if (total > 100) {
      total *= 0.9;
    }
  }
  
  void _saveToLocalStorage() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('cart', jsonEncode(toJson()));
  }
  
  void _updateUI() {
    // Update UI logic
  }
  
  Map<String, dynamic> toJson() {
    return {
      'items': items.map((i) => i.toJson()).toList(),
      'total': total,
    };
  }
}
```

Refactor this code to follow SRP.

---

### Question 12: In a Flutter app, when is it acceptable for a widget to have multiple responsibilities?

Provide examples of when a widget might legitimately handle multiple concerns, and when it should be refactored.

---

### Question 13: How does SRP relate to other SOLID principles?

Explain how SRP supports and relates to the other SOLID principles (Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion).

---

### Question 14: Design a Flutter service class that handles user authentication following SRP.

Create a design that separates concerns properly, showing how different responsibilities (validation, storage, network calls, etc.) should be organized.

---

### Question 15: What are the potential drawbacks of following SRP too strictly?

Discuss scenarios where over-applying SRP might lead to unnecessary complexity or reduced productivity.

