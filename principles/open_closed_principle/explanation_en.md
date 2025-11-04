# Open/Closed Principle (OCP)

## Understanding OCP Fundamentals

The Open/Closed Principle (OCP) is the second of the five SOLID principles. It states that:

> **Software entities (classes, modules, functions, etc.) should be open for extension but closed for modification.**

This means you should be able to add new functionality without changing existing code. This principle is fundamental to creating maintainable, scalable software that can evolve over time.

### Why OCP Matters

When code violates OCP:
- **Every change risks breaking existing functionality**: Modifying existing code can introduce bugs
- **Testing becomes expensive**: You must retest all existing features when you modify code
- **Deployment is risky**: Changes to production code can cause unexpected issues
- **Team conflicts increase**: Multiple developers modifying the same code leads to merge conflicts

When code follows OCP:
- **Safe to add features**: New functionality doesn't touch existing, working code
- **Easy to test**: New features can be tested independently
- **Reduced risk**: Existing functionality remains untouched
- **Better collaboration**: Developers can work on extensions without conflicts

### The Core Concept

Think of OCP like a USB port:
- **Closed for modification**: You can't change the USB port design easily
- **Open for extension**: You can plug in any USB device (mouse, keyboard, flash drive, etc.)

Similarly, in software:
- **Closed**: The core behavior shouldn't be modified
- **Open**: You can extend it with new features

### Real-World Flutter Example

Consider a Flutter app that calculates discounts. Without OCP:

```dart
// ❌ BAD: Violates OCP - must modify code to add new discount types
class DiscountCalculator {
  double calculateDiscount(double price, String discountType) {
    if (discountType == 'regular') {
      return price * 0.1; // 10% discount
    } else if (discountType == 'premium') {
      return price * 0.2; // 20% discount
    } else if (discountType == 'vip') {
      return price * 0.3; // 30% discount
    } else if (discountType == 'student') {
      return price * 0.15; // 15% discount
    }
    // Every new discount type requires modifying this method!
    return 0;
  }
}
```

Problems with this approach:
- Must modify `DiscountCalculator` for every new discount type
- Risk of breaking existing discount calculations
- Hard to test each discount type independently
- Violates OCP

With OCP, we can extend functionality without modification:

```dart
// ✅ GOOD: Follows OCP - can add new discount types without modifying existing code
abstract class DiscountStrategy {
  double calculateDiscount(double price);
}

class RegularDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.1; // 10% discount
  }
}

class PremiumDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.2; // 20% discount
  }
}

class VipDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.3; // 30% discount
  }
}

// New discount type - no modification needed!
class StudentDiscountStrategy implements DiscountStrategy {
  @override
  double calculateDiscount(double price) {
    return price * 0.15; // 15% discount
  }
}

class DiscountCalculator {
  final DiscountStrategy _strategy;
  
  DiscountCalculator(this._strategy);
  
  double calculateDiscount(double price) {
    return _strategy.calculateDiscount(price);
  }
}

// Usage
void main() {
  final regularCalculator = DiscountCalculator(RegularDiscountStrategy());
  final price = 100.0;
  print(regularCalculator.calculateDiscount(price)); // 10.0
  
  // Add new discount type without modifying existing code!
  final studentCalculator = DiscountCalculator(StudentDiscountStrategy());
  print(studentCalculator.calculateDiscount(price)); // 15.0
}
```

## Abstractions Enable OCP

Abstractions are the key to implementing OCP. By using abstractions (interfaces, abstract classes), we define contracts that can be extended without modifying the base implementation.

### What is an Abstraction?

An abstraction is a way to define **what** something should do without specifying **how** it does it. In Dart/Flutter:

- **Abstract classes**: Define contracts that subclasses must implement
- **Interfaces**: Define what methods a class must have
- **Mixins**: Share behavior across multiple classes

### Why Abstractions Enable OCP

Abstractions allow us to:
1. **Define stable contracts**: The abstraction doesn't change
2. **Extend through new implementations**: Create new classes that implement the abstraction
3. **Keep existing code untouched**: The code using the abstraction doesn't need to change

### Example: Payment Processing

```dart
// ❌ BAD: No abstraction - must modify for each payment method
class PaymentProcessor {
  void processPayment(double amount, String paymentType) {
    if (paymentType == 'credit_card') {
      // Credit card processing logic
      print('Processing credit card payment of \$$amount');
    } else if (paymentType == 'paypal') {
      // PayPal processing logic
      print('Processing PayPal payment of \$$amount');
    } else if (paymentType == 'crypto') {
      // Crypto processing logic
      print('Processing crypto payment of \$$amount');
    }
    // Must modify this class for every new payment method!
  }
}
```

Using abstraction:

```dart
// ✅ GOOD: Abstraction enables OCP
abstract class PaymentMethod {
  Future<void> processPayment(double amount);
}

class CreditCardPayment implements PaymentMethod {
  final String cardNumber;
  final String cvv;
  
  CreditCardPayment(this.cardNumber, this.cvv);
  
  @override
  Future<void> processPayment(double amount) async {
    // Credit card specific logic
    print('Processing credit card payment of \$$amount');
    // Simulate API call
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful via credit card');
  }
}

class PayPalPayment implements PaymentMethod {
  final String email;
  
  PayPalPayment(this.email);
  
  @override
  Future<void> processPayment(double amount) async {
    // PayPal specific logic
    print('Processing PayPal payment of \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful via PayPal');
  }
}

class CryptoPayment implements PaymentMethod {
  final String walletAddress;
  
  CryptoPayment(this.walletAddress);
  
  @override
  Future<void> processPayment(double amount) async {
    // Crypto specific logic
    print('Processing crypto payment of \$$amount');
    await Future.delayed(Duration(seconds: 2));
    print('Payment successful via crypto');
  }
}

// Payment processor - closed for modification, open for extension
class PaymentProcessor {
  final PaymentMethod _paymentMethod;
  
  PaymentProcessor(this._paymentMethod);
  
  Future<void> process(double amount) async {
    await _paymentMethod.processPayment(amount);
  }
}

// Usage - can add new payment methods without modifying PaymentProcessor
void main() async {
  final creditCardProcessor = PaymentProcessor(
    CreditCardPayment('1234-5678-9012-3456', '123')
  );
  await creditCardProcessor.process(100.0);
  
  // New payment method - no modification needed!
  final applePayProcessor = PaymentProcessor(
    ApplePayPayment('user@example.com')
  );
  await applePayProcessor.process(100.0);
}

// New payment method - extends without modification
class ApplePayPayment implements PaymentMethod {
  final String appleId;
  
  ApplePayPayment(this.appleId);
  
  @override
  Future<void> processPayment(double amount) async {
    print('Processing Apple Pay payment of \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful via Apple Pay');
  }
}
```

### Flutter Widget Example with Abstractions

```dart
// ❌ BAD: Must modify widget for each notification type
class NotificationWidget extends StatelessWidget {
  final String type;
  final String message;
  
  NotificationWidget(this.type, this.message);
  
  @override
  Widget build(BuildContext context) {
    if (type == 'success') {
      return Container(
        color: Colors.green,
        child: Text(message),
      );
    } else if (type == 'error') {
      return Container(
        color: Colors.red,
        child: Text(message),
      );
    } else if (type == 'warning') {
      return Container(
        color: Colors.orange,
        child: Text(message),
      );
    }
    // Must modify for each new notification type!
    return Container();
  }
}
```

Using abstraction:

```dart
// ✅ GOOD: Abstraction enables OCP
abstract class NotificationStyle {
  Color get backgroundColor;
  Color get textColor;
  IconData get icon;
}

class SuccessNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.green;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.check_circle;
}

class ErrorNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.red;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.error;
}

class WarningNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.orange;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.warning;
}

// Widget - closed for modification, open for extension
class NotificationWidget extends StatelessWidget {
  final String message;
  final NotificationStyle style;
  
  NotificationWidget({
    required this.message,
    required this.style,
  });
  
  @override
  Widget build(BuildContext context) {
    return Container(
      color: style.backgroundColor,
      child: Row(
        children: [
          Icon(style.icon, color: style.textColor),
          SizedBox(width: 8),
          Text(
            message,
            style: TextStyle(color: style.textColor),
          ),
        ],
      ),
    );
  }
}

// Usage - can add new notification types without modifying widget
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      body: Column(
        children: [
          NotificationWidget(
            message: 'Success!',
            style: SuccessNotificationStyle(),
          ),
          // New notification type - no modification needed!
          NotificationWidget(
            message: 'Info message',
            style: InfoNotificationStyle(),
          ),
        ],
      ),
    ),
  ));
}

// New notification style - extends without modification
class InfoNotificationStyle implements NotificationStyle {
  @override
  Color get backgroundColor => Colors.blue;
  
  @override
  Color get textColor => Colors.white;
  
  @override
  IconData get icon => Icons.info;
}
```

## OCP Through Inheritance

Inheritance is one way to implement OCP. By creating a base class and extending it, we can add new functionality without modifying the base class.

### How Inheritance Enables OCP

1. **Base class is closed**: The base class defines the core behavior and doesn't need to change
2. **Subclasses extend**: New subclasses can extend functionality without modifying the base
3. **Polymorphism**: Code using the base class can work with any subclass

### Example: Shape Drawing

```dart
// ❌ BAD: Must modify for each new shape
class ShapeDrawer {
  void draw(String shapeType) {
    if (shapeType == 'circle') {
      print('Drawing a circle');
    } else if (shapeType == 'rectangle') {
      print('Drawing a rectangle');
    } else if (shapeType == 'triangle') {
      print('Drawing a triangle');
    }
    // Must modify for each new shape!
  }
  
  double calculateArea(String shapeType, Map<String, double> params) {
    if (shapeType == 'circle') {
      return 3.14159 * params['radius']! * params['radius']!;
    } else if (shapeType == 'rectangle') {
      return params['width']! * params['height']!;
    }
    // Must modify for each new shape!
    return 0;
  }
}
```

Using inheritance:

```dart
// ✅ GOOD: Inheritance enables OCP
abstract class Shape {
  void draw();
  double calculateArea();
}

class Circle extends Shape {
  final double radius;
  
  Circle(this.radius);
  
  @override
  void draw() {
    print('Drawing a circle with radius $radius');
  }
  
  @override
  double calculateArea() {
    return 3.14159 * radius * radius;
  }
}

class Rectangle extends Shape {
  final double width;
  final double height;
  
  Rectangle(this.width, this.height);
  
  @override
  void draw() {
    print('Drawing a rectangle ${width}x$height');
  }
  
  @override
  double calculateArea() {
    return width * height;
  }
}

class Triangle extends Shape {
  final double base;
  final double height;
  
  Triangle(this.base, this.height);
  
  @override
  void draw() {
    print('Drawing a triangle with base $base and height $height');
  }
  
  @override
  double calculateArea() {
    return 0.5 * base * height;
  }
}

// Shape drawer - closed for modification, open for extension
class ShapeDrawer {
  void drawShape(Shape shape) {
    shape.draw();
  }
  
  double getArea(Shape shape) {
    return shape.calculateArea();
  }
}

// Usage
void main() {
  final drawer = ShapeDrawer();
  
  final circle = Circle(5.0);
  drawer.drawShape(circle);
  print('Area: ${drawer.getArea(circle)}');
  
  // New shape - no modification needed!
  final pentagon = Pentagon(5.0);
  drawer.drawShape(pentagon);
  print('Area: ${drawer.getArea(pentagon)}');
}

// New shape - extends without modification
class Pentagon extends Shape {
  final double sideLength;
  
  Pentagon(this.sideLength);
  
  @override
  void draw() {
    print('Drawing a pentagon with side length $sideLength');
  }
  
  @override
  double calculateArea() {
    // Simplified calculation
    return 1.72048 * sideLength * sideLength;
  }
}
```

### Flutter Example: Data Exporters

```dart
// ❌ BAD: Must modify for each export format
class DataExporter {
  void export(List<Map<String, dynamic>> data, String format) {
    if (format == 'json') {
      print(jsonEncode(data));
    } else if (format == 'csv') {
      // CSV export logic
      final csv = data.map((row) => row.values.join(',')).join('\n');
      print(csv);
    } else if (format == 'xml') {
      // XML export logic
      print('<data>...</data>');
    }
    // Must modify for each new format!
  }
}
```

Using inheritance:

```dart
// ✅ GOOD: Inheritance enables OCP
abstract class DataExporter {
  void export(List<Map<String, dynamic>> data);
}

class JsonExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    print(jsonEncode(data));
  }
}

class CsvExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    final headers = data.first.keys.join(',');
    final rows = data.map((row) => row.values.join(',')).join('\n');
    print('$headers\n$rows');
  }
}

class XmlExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    final xml = StringBuffer('<data>');
    for (final row in data) {
      xml.write('<row>');
      row.forEach((key, value) {
        xml.write('<$key>$value</$key>');
      });
      xml.write('</row>');
    }
    xml.write('</data>');
    print(xml.toString());
  }
}

// Export manager - closed for modification, open for extension
class ExportManager {
  final DataExporter _exporter;
  
  ExportManager(this._exporter);
  
  void exportData(List<Map<String, dynamic>> data) {
    _exporter.export(data);
  }
}

// Usage
void main() {
  final data = [
    {'name': 'John', 'age': 30},
    {'name': 'Jane', 'age': 25},
  ];
  
  final jsonManager = ExportManager(JsonExporter());
  jsonManager.exportData(data);
  
  // New export format - no modification needed!
  final pdfManager = ExportManager(PdfExporter());
  pdfManager.exportData(data);
}

// New exporter - extends without modification
class PdfExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    // PDF export logic
    print('Exporting to PDF format...');
    // Implementation details
  }
}
```

## OCP Through Composition

Composition is often preferred over inheritance for implementing OCP. Composition allows for more flexibility and avoids the limitations of inheritance hierarchies.

### Composition vs Inheritance

- **Inheritance**: "is-a" relationship (Circle IS-A Shape)
- **Composition**: "has-a" relationship (Calculator HAS-A Strategy)

### Why Composition is Often Better

1. **Flexibility**: Can change behavior at runtime
2. **Avoids deep hierarchies**: No need for complex inheritance trees
3. **Multiple behaviors**: Can compose multiple strategies
4. **Easier testing**: Can mock composed behaviors easily

### Example: Notification System

```dart
// ❌ BAD: Must modify for each notification channel
class NotificationService {
  void send(String message, String channel) {
    if (channel == 'email') {
      // Email sending logic
      print('Sending email: $message');
    } else if (channel == 'sms') {
      // SMS sending logic
      print('Sending SMS: $message');
    } else if (channel == 'push') {
      // Push notification logic
      print('Sending push notification: $message');
    }
    // Must modify for each new channel!
  }
}
```

Using composition:

```dart
// ✅ GOOD: Composition enables OCP
abstract class NotificationChannel {
  Future<void> send(String message);
}

class EmailChannel implements NotificationChannel {
  final String recipient;
  
  EmailChannel(this.recipient);
  
  @override
  Future<void> send(String message) async {
    // Email sending logic
    print('Sending email to $recipient: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Email sent successfully');
  }
}

class SmsChannel implements NotificationChannel {
  final String phoneNumber;
  
  SmsChannel(this.phoneNumber);
  
  @override
  Future<void> send(String message) async {
    // SMS sending logic
    print('Sending SMS to $phoneNumber: $message');
    await Future.delayed(Duration(seconds: 1));
    print('SMS sent successfully');
  }
}

class PushChannel implements NotificationChannel {
  final String deviceToken;
  
  PushChannel(this.deviceToken);
  
  @override
  Future<void> send(String message) async {
    // Push notification logic
    print('Sending push notification to $deviceToken: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Push notification sent successfully');
  }
}

// Notification service - closed for modification, open for extension
class NotificationService {
  final List<NotificationChannel> _channels;
  
  NotificationService(this._channels);
  
  Future<void> send(String message) async {
    for (final channel in _channels) {
      await channel.send(message);
    }
  }
  
  // Can add channels dynamically
  void addChannel(NotificationChannel channel) {
    _channels.add(channel);
  }
}

// Usage
void main() async {
  final service = NotificationService([
    EmailChannel('user@example.com'),
    SmsChannel('+1234567890'),
  ]);
  
  await service.send('Hello, world!');
  
  // New channel - no modification needed!
  service.addChannel(SlackChannel('#general'));
  await service.send('New message');
}

// New channel - extends without modification
class SlackChannel implements NotificationChannel {
  final String channel;
  
  SlackChannel(this.channel);
  
  @override
  Future<void> send(String message) async {
    print('Sending Slack message to $channel: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Slack message sent successfully');
  }
}
```

### Flutter Example: Theme System

```dart
// ❌ BAD: Must modify for each theme
class ThemeManager {
  ThemeData getTheme(String themeName) {
    if (themeName == 'light') {
      return ThemeData(
        brightness: Brightness.light,
        primaryColor: Colors.blue,
      );
    } else if (themeName == 'dark') {
      return ThemeData(
        brightness: Brightness.dark,
        primaryColor: Colors.blue,
      );
    } else if (themeName == 'high_contrast') {
      return ThemeData(
        brightness: Brightness.dark,
        primaryColor: Colors.yellow,
      );
    }
    // Must modify for each new theme!
    return ThemeData();
  }
}
```

Using composition:

```dart
// ✅ GOOD: Composition enables OCP
abstract class ThemeStrategy {
  ThemeData getTheme();
}

class LightThemeStrategy implements ThemeStrategy {
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.light,
      primaryColor: Colors.blue,
      scaffoldBackgroundColor: Colors.white,
    );
  }
}

class DarkThemeStrategy implements ThemeStrategy {
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.dark,
      primaryColor: Colors.blue,
      scaffoldBackgroundColor: Colors.black,
    );
  }
}

class HighContrastThemeStrategy implements ThemeStrategy {
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.dark,
      primaryColor: Colors.yellow,
      scaffoldBackgroundColor: Colors.black,
      textTheme: TextTheme(
        bodyText1: TextStyle(color: Colors.white, fontSize: 16),
      ),
    );
  }
}

// Theme manager - closed for modification, open for extension
class ThemeManager {
  ThemeStrategy _strategy;
  
  ThemeManager(this._strategy);
  
  ThemeData getTheme() {
    return _strategy.getTheme();
  }
  
  void setStrategy(ThemeStrategy strategy) {
    _strategy = strategy;
  }
}

// Usage in Flutter app
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final themeManager = ThemeManager(LightThemeStrategy());
    
    return MaterialApp(
      theme: themeManager.getTheme(),
      home: HomeScreen(),
    );
  }
}

// New theme - extends without modification
class CustomThemeStrategy implements ThemeStrategy {
  final Color primaryColor;
  final Color backgroundColor;
  
  CustomThemeStrategy({
    required this.primaryColor,
    required this.backgroundColor,
  });
  
  @override
  ThemeData getTheme() {
    return ThemeData(
      brightness: Brightness.light,
      primaryColor: primaryColor,
      scaffoldBackgroundColor: backgroundColor,
    );
  }
}
```

### Advanced Example: Filtering System

```dart
// ✅ GOOD: Composition with multiple filters
abstract class Filter<T> {
  bool apply(T item);
}

class PriceFilter implements Filter<Product> {
  final double minPrice;
  final double maxPrice;
  
  PriceFilter({required this.minPrice, required this.maxPrice});
  
  @override
  bool apply(Product item) {
    return item.price >= minPrice && item.price <= maxPrice;
  }
}

class CategoryFilter implements Filter<Product> {
  final String category;
  
  CategoryFilter(this.category);
  
  @override
  bool apply(Product item) {
    return item.category == category;
  }
}

class RatingFilter implements Filter<Product> {
  final double minRating;
  
  RatingFilter(this.minRating);
  
  @override
  bool apply(Product item) {
    return item.rating >= minRating;
  }
}

// Product filter - closed for modification, open for extension
class ProductFilter {
  final List<Filter<Product>> _filters;
  
  ProductFilter(this._filters);
  
  List<Product> filter(List<Product> products) {
    return products.where((product) {
      return _filters.every((filter) => filter.apply(product));
    }).toList();
  }
  
  void addFilter(Filter<Product> filter) {
    _filters.add(filter);
  }
}

// Usage
void main() {
  final products = [
    Product(name: 'Laptop', price: 1000, category: 'Electronics', rating: 4.5),
    Product(name: 'Book', price: 20, category: 'Books', rating: 4.8),
    Product(name: 'Phone', price: 800, category: 'Electronics', rating: 4.2),
  ];
  
  final filter = ProductFilter([
    PriceFilter(minPrice: 100, maxPrice: 900),
    CategoryFilter('Electronics'),
    RatingFilter(4.0),
  ]);
  
  final filtered = filter.filter(products);
  print(filtered); // Only products matching all filters
  
  // New filter - no modification needed!
  filter.addFilter(AvailabilityFilter(true));
}

// New filter - extends without modification
class AvailabilityFilter implements Filter<Product> {
  final bool inStock;
  
  AvailabilityFilter(this.inStock);
  
  @override
  bool apply(Product item) {
    return item.inStock == inStock;
  }
}

class Product {
  final String name;
  final double price;
  final String category;
  final double rating;
  final bool inStock;
  
  Product({
    required this.name,
    required this.price,
    required this.category,
    required this.rating,
    this.inStock = true,
  });
}
```

## Best Practices

### 1. Identify Extension Points Early

Look for areas where new functionality will likely be added:
- Payment methods
- Export formats
- Notification channels
- Validation rules
- UI themes

### 2. Use Abstractions Wisely

- Don't over-abstract: Only create abstractions where extension is likely
- Keep abstractions simple: Focus on essential behavior
- Document the contract: Make it clear what implementations must do

### 3. Prefer Composition Over Inheritance

- Use composition for behavior that might change
- Use inheritance for true "is-a" relationships
- Composition offers more flexibility

### 4. Design for Extension

- Make base classes stable: They shouldn't change often
- Use dependency injection: Makes code more flexible and testable
- Keep extension points clear: Make it obvious how to extend

### 5. Test Extensions Independently

- Each extension should be testable in isolation
- Use dependency injection for testing
- Mock dependencies to test behavior

## Summary

The Open/Closed Principle enables you to:
- **Extend functionality** without modifying existing code
- **Reduce risk** by leaving working code untouched
- **Improve collaboration** by allowing parallel development
- **Create maintainable** software that evolves gracefully

Key takeaways:
- **Abstractions** are the foundation of OCP
- **Inheritance** can implement OCP for "is-a" relationships
- **Composition** is often preferred for flexibility
- **Design for extension** from the start

Remember: **Open for extension, closed for modification.**

