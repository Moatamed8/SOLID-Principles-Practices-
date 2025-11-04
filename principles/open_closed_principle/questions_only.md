# Questions: Open/Closed Principle

## Understanding OCP Fundamentals

### Question 1: What is the Open/Closed Principle?

Provide a clear definition and explain what "open for extension" and "closed for modification" mean in practice.

---

### Question 2: Why is OCP important in software development?

List the key benefits of following OCP and explain how it helps reduce risk and improve maintainability.

---

### Question 3: How do you identify when code violates OCP?

What are the common signs and patterns that indicate a violation of the Open/Closed Principle?

---

## Abstractions Enable OCP

### Question 4: Explain how abstractions enable OCP with a practical Flutter example.

Demonstrate how using interfaces or abstract classes allows you to extend functionality without modifying existing code.

---

### Question 5: Refactor the following code to use abstractions and follow OCP:

```dart
class NotificationService {
  void sendNotification(String message, String type) {
    if (type == 'email') {
      // Email sending logic
      print('Sending email: $message');
    } else if (type == 'sms') {
      // SMS sending logic
      print('Sending SMS: $message');
    } else if (type == 'push') {
      // Push notification logic
      print('Sending push: $message');
    }
  }
}
```

---

### Question 6: What is the role of abstractions in implementing OCP?

Explain how abstractions separate "what" from "how" and why this separation is crucial for OCP.

---

## OCP Through Inheritance

### Question 7: Explain how inheritance enables OCP with a Flutter example.

Show how creating a base class and extending it allows you to add new functionality without modifying the base class.

---

### Question 8: Refactor the following code to use inheritance and follow OCP:

```dart
class ShapeCalculator {
  double calculateArea(String shapeType, Map<String, double> params) {
    if (shapeType == 'circle') {
      return 3.14159 * params['radius']! * params['radius']!;
    } else if (shapeType == 'rectangle') {
      return params['width']! * params['height']!;
    } else if (shapeType == 'triangle') {
      return 0.5 * params['base']! * params['height']!;
    }
    return 0;
  }
}
```

---

### Question 9: What are the advantages and disadvantages of using inheritance for OCP?

Compare inheritance-based OCP implementation with other approaches.

---

## OCP Through Composition

### Question 10: Explain how composition enables OCP and why it's often preferred over inheritance.

Provide examples showing the flexibility that composition offers.

---

### Question 11: Refactor the following filtering system to use composition and follow OCP:

```dart
class ProductFilter {
  List<Product> filter(List<Product> products, String filterType, dynamic value) {
    if (filterType == 'price') {
      return products.where((p) => p.price <= value).toList();
    } else if (filterType == 'category') {
      return products.where((p) => p.category == value).toList();
    } else if (filterType == 'rating') {
      return products.where((p) => p.rating >= value).toList();
    }
    return products;
  }
}
```

---

### Question 12: When should you use inheritance vs composition for OCP?

Provide guidelines for choosing between inheritance and composition when implementing OCP.

---

## Additional Practice Questions

### Question 13: Design a Flutter widget system that follows OCP for displaying different types of content cards.

Create a design where new card types can be added without modifying existing code.

---

### Question 14: Refactor the following validation system to follow OCP:

```dart
class Validator {
  bool validate(String value, String type) {
    if (type == 'email') {
      return value.contains('@') && value.contains('.');
    } else if (type == 'phone') {
      return RegExp(r'^\d{10}$').hasMatch(value);
    } else if (type == 'password') {
      return value.length >= 8;
    }
    return false;
  }
}
```

---

### Question 15: How does OCP relate to the Strategy pattern?

Explain the relationship between OCP and design patterns like Strategy, and show how they work together.

---

### Question 16: Create a logging system that follows OCP, allowing new log destinations to be added without modifying existing code.

---

### Question 17: Refactor this authentication system to follow OCP:

```dart
class AuthService {
  Future<bool> authenticate(String username, String password, String method) async {
    if (method == 'local') {
      // Local authentication
      return await checkLocalCredentials(username, password);
    } else if (method == 'oauth') {
      // OAuth authentication
      return await checkOAuthCredentials(username, password);
    } else if (method == 'ldap') {
      // LDAP authentication
      return await checkLDAPCredentials(username, password);
    }
    return false;
  }
}
```

---

### Question 18: What are the potential drawbacks of following OCP too strictly?

Discuss scenarios where over-applying OCP might lead to unnecessary complexity.

---

### Question 19: How can you refactor a Flutter StatefulWidget to follow OCP when it needs to handle multiple data sources?

---

### Question 20: Design a report generation system that follows OCP, allowing new report formats to be added without modifying the core generation logic.

