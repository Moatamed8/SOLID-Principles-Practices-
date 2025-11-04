# Solved Questions: Open/Closed Principle

## Understanding OCP Fundamentals

### Question 1: What is the Open/Closed Principle?

**Answer:**
The Open/Closed Principle (OCP) states that software entities (classes, modules, functions, etc.) should be **open for extension but closed for modification**. This means you should be able to add new functionality without changing existing, working code.

**Key points:**
- **Open for extension**: You can add new features or behaviors
- **Closed for modification**: You don't modify existing code that's already working

**Example:**
```dart
// ❌ Violates OCP - must modify to add new discount types
class DiscountCalculator {
  double calculateDiscount(double price, String type) {
    if (type == 'regular') return price * 0.1;
    if (type == 'premium') return price * 0.2;
    // Must modify this method for each new type!
    return 0;
  }
}

// ✅ Follows OCP - can extend without modification
abstract class DiscountStrategy {
  double calculate(double price);
}

class RegularDiscountStrategy implements DiscountStrategy {
  @override
  double calculate(double price) => price * 0.1;
}

class PremiumDiscountStrategy implements DiscountStrategy {
  @override
  double calculate(double price) => price * 0.2;
}

class DiscountCalculator {
  final DiscountStrategy _strategy;
  DiscountCalculator(this._strategy);
  
  double calculateDiscount(double price) {
    return _strategy.calculate(price);
  }
}

// New discount type - no modification needed!
class StudentDiscountStrategy implements DiscountStrategy {
  @override
  double calculate(double price) => price * 0.15;
}
```

---

### Question 2: Why is OCP important in software development?

**Answer:**
OCP is crucial because it:

1. **Reduces risk**: Modifying existing code can introduce bugs. OCP keeps working code untouched.

2. **Enables safe extension**: New features can be added without affecting existing functionality.

3. **Improves testability**: New extensions can be tested independently without retesting existing code.

4. **Facilitates team collaboration**: Multiple developers can work on extensions simultaneously without conflicts.

5. **Reduces deployment risk**: Changes to production code are minimized.

**Example showing the problem:**
```dart
// ❌ Every new feature requires modifying existing code
class OrderProcessor {
  void process(Order order) {
    if (order.type == 'standard') {
      // Standard processing
    } else if (order.type == 'express') {
      // Express processing
    }
    // Adding 'premium' requires modifying this method
    // Risk of breaking existing 'standard' and 'express' logic
  }
}
```

**Solution with OCP:**
```dart
// ✅ New features added without modifying existing code
abstract class OrderProcessor {
  void process(Order order);
}

class StandardOrderProcessor implements OrderProcessor {
  @override
  void process(Order order) { /* Standard logic */ }
}

class ExpressOrderProcessor implements OrderProcessor {
  @override
  void process(Order order) { /* Express logic */ }
}

// New processor - no modification to existing code!
class PremiumOrderProcessor implements OrderProcessor {
  @override
  void process(Order order) { /* Premium logic */ }
}
```

---

### Question 3: How do you identify when code violates OCP?

**Answer:**
You can identify OCP violations by looking for:

1. **Multiple if/else or switch statements** based on type or category
   ```dart
   // ❌ Violation indicator
   if (type == 'A') { /* ... */ }
   else if (type == 'B') { /* ... */ }
   else if (type == 'C') { /* ... */ }
   ```

2. **Frequent modifications** to the same class when adding features

3. **Tight coupling** between behavior and type checking

4. **Hard to extend** without touching existing code

5. **Test failures** when adding new features (indicating existing code was modified)

**Example:**
```dart
// ❌ Violates OCP - multiple type checks
class ShapeRenderer {
  void render(String shapeType, double size) {
    if (shapeType == 'circle') {
      // Circle rendering
    } else if (shapeType == 'square') {
      // Square rendering
    } else if (shapeType == 'triangle') {
      // Triangle rendering
    }
    // Adding 'pentagon' requires modifying this method
  }
}

// ✅ Follows OCP - no type checking needed
abstract class Shape {
  void render(double size);
}

class Circle extends Shape {
  @override
  void render(double size) { /* Circle logic */ }
}

class Square extends Shape {
  @override
  void render(double size) { /* Square logic */ }
}

// New shape - no modification needed!
class Pentagon extends Shape {
  @override
  void render(double size) { /* Pentagon logic */ }
}
```

---

## Abstractions Enable OCP

### Question 4: Explain how abstractions enable OCP with a practical Flutter example.

**Answer:**
Abstractions (interfaces, abstract classes) define contracts that can be extended without modifying the base implementation. They separate "what" something should do from "how" it does it.

**Flutter Example: Payment Methods**

```dart
// ❌ Without abstraction - violates OCP
class PaymentService {
  void processPayment(double amount, String method) {
    if (method == 'credit_card') {
      // Credit card logic
      print('Processing credit card: \$$amount');
    } else if (method == 'paypal') {
      // PayPal logic
      print('Processing PayPal: \$$amount');
    }
    // Must modify for each new payment method!
  }
}
```

**Solution with abstraction:**
```dart
// ✅ Abstraction enables OCP
abstract class PaymentMethod {
  Future<void> process(double amount);
  String get name;
}

class CreditCardPayment implements PaymentMethod {
  final String cardNumber;
  final String cvv;
  
  CreditCardPayment(this.cardNumber, this.cvv);
  
  @override
  Future<void> process(double amount) async {
    print('Processing credit card $cardNumber: \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful');
  }
  
  @override
  String get name => 'Credit Card';
}

class PayPalPayment implements PaymentMethod {
  final String email;
  
  PayPalPayment(this.email);
  
  @override
  Future<void> process(double amount) async {
    print('Processing PayPal $email: \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful');
  }
  
  @override
  String get name => 'PayPal';
}

// Payment service - closed for modification, open for extension
class PaymentService {
  final PaymentMethod _paymentMethod;
  
  PaymentService(this._paymentMethod);
  
  Future<void> processPayment(double amount) async {
    print('Using ${_paymentMethod.name}');
    await _paymentMethod.process(amount);
  }
}

// Usage in Flutter
class CheckoutScreen extends StatelessWidget {
  final PaymentMethod paymentMethod;
  
  CheckoutScreen(this.paymentMethod);
  
  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () async {
        final service = PaymentService(paymentMethod);
        await service.processPayment(100.0);
      },
      child: Text('Pay with ${paymentMethod.name}'),
    );
  }
}

// New payment method - extends without modification!
class ApplePayPayment implements PaymentMethod {
  final String appleId;
  
  ApplePayPayment(this.appleId);
  
  @override
  Future<void> process(double amount) async {
    print('Processing Apple Pay $appleId: \$$amount');
    await Future.delayed(Duration(seconds: 1));
    print('Payment successful');
  }
  
  @override
  String get name => 'Apple Pay';
}
```

**Why this works:**
- The `PaymentMethod` abstraction defines the contract
- `PaymentService` depends on the abstraction, not concrete classes
- New payment methods implement the abstraction without modifying existing code
- The service remains closed for modification but open for extension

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

**Answer:**
Here's the refactored solution using abstractions:

```dart
// ✅ Abstraction enables OCP
abstract class NotificationChannel {
  Future<void> send(String message);
  String get channelName;
}

class EmailChannel implements NotificationChannel {
  final String recipient;
  
  EmailChannel(this.recipient);
  
  @override
  Future<void> send(String message) async {
    print('Sending email to $recipient: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Email sent successfully');
  }
  
  @override
  String get channelName => 'Email';
}

class SmsChannel implements NotificationChannel {
  final String phoneNumber;
  
  SmsChannel(this.phoneNumber);
  
  @override
  Future<void> send(String message) async {
    print('Sending SMS to $phoneNumber: $message');
    await Future.delayed(Duration(seconds: 1));
    print('SMS sent successfully');
  }
  
  @override
  String get channelName => 'SMS';
}

class PushChannel implements NotificationChannel {
  final String deviceToken;
  
  PushChannel(this.deviceToken);
  
  @override
  Future<void> send(String message) async {
    print('Sending push notification to $deviceToken: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Push notification sent successfully');
  }
  
  @override
  String get channelName => 'Push';
}

// Notification service - closed for modification, open for extension
class NotificationService {
  final NotificationChannel _channel;
  
  NotificationService(this._channel);
  
  Future<void> sendNotification(String message) async {
    print('Using ${_channel.channelName} channel');
    await _channel.send(message);
  }
}

// Usage
void main() async {
  final emailService = NotificationService(
    EmailChannel('user@example.com')
  );
  await emailService.sendNotification('Hello!');
  
  // New channel - no modification needed!
  final slackService = NotificationService(
    SlackChannel('#general')
  );
  await slackService.sendNotification('New message');
}

// New notification channel - extends without modification
class SlackChannel implements NotificationChannel {
  final String channel;
  
  SlackChannel(this.channel);
  
  @override
  Future<void> send(String message) async {
    print('Sending Slack message to $channel: $message');
    await Future.delayed(Duration(seconds: 1));
    print('Slack message sent successfully');
  }
  
  @override
  String get channelName => 'Slack';
}
```

---

## OCP Through Inheritance

### Question 6: Explain how inheritance enables OCP with a Flutter example.

**Answer:**
Inheritance enables OCP by allowing you to create a base class that defines the contract, and then extend it with subclasses that implement specific behaviors. The base class remains closed for modification, while subclasses provide extensions.

**Flutter Example: Data Exporters**

```dart
// ❌ Violates OCP - must modify for each format
class DataExporter {
  void export(List<Map<String, dynamic>> data, String format) {
    if (format == 'json') {
      print(jsonEncode(data));
    } else if (format == 'csv') {
      final csv = data.map((row) => row.values.join(',')).join('\n');
      print(csv);
    }
    // Must modify for new formats!
  }
}
```

**Solution with inheritance:**
```dart
// ✅ Inheritance enables OCP
abstract class DataExporter {
  void export(List<Map<String, dynamic>> data);
  String get formatName;
}

class JsonExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    print(jsonEncode(data));
  }
  
  @override
  String get formatName => 'JSON';
}

class CsvExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    if (data.isEmpty) return;
    
    final headers = data.first.keys.join(',');
    final rows = data.map((row) => row.values.join(',')).join('\n');
    print('$headers\n$rows');
  }
  
  @override
  String get formatName => 'CSV';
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
  
  @override
  String get formatName => 'XML';
}

// Export manager - closed for modification, open for extension
class ExportManager {
  final DataExporter _exporter;
  
  ExportManager(this._exporter);
  
  void exportData(List<Map<String, dynamic>> data) {
    print('Exporting in ${_exporter.formatName} format');
    _exporter.export(data);
  }
}

// Usage in Flutter
class ExportScreen extends StatelessWidget {
  final List<Map<String, dynamic>> data;
  
  ExportScreen(this.data);
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ElevatedButton(
          onPressed: () {
            final manager = ExportManager(JsonExporter());
            manager.exportData(data);
          },
          child: Text('Export as JSON'),
        ),
        ElevatedButton(
          onPressed: () {
            final manager = ExportManager(CsvExporter());
            manager.exportData(data);
          },
          child: Text('Export as CSV'),
        ),
      ],
    );
  }
}

// New exporter - extends without modification!
class PdfExporter extends DataExporter {
  @override
  void export(List<Map<String, dynamic>> data) {
    // PDF export logic
    print('Exporting to PDF format...');
    // Implementation details
  }
  
  @override
  String get formatName => 'PDF';
}
```

**Benefits:**
- Base class (`DataExporter`) defines the contract and doesn't change
- New formats extend through inheritance without modifying base class
- `ExportManager` works with any exporter through polymorphism
- Each exporter can be tested independently

---

### Question 7: Refactor the following code to use inheritance and follow OCP:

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

**Answer:**
Here's the refactored solution using inheritance:

```dart
// ✅ Inheritance enables OCP
abstract class Shape {
  double calculateArea();
  void draw();
}

class Circle extends Shape {
  final double radius;
  
  Circle(this.radius);
  
  @override
  double calculateArea() {
    return 3.14159 * radius * radius;
  }
  
  @override
  void draw() {
    print('Drawing circle with radius $radius');
  }
}

class Rectangle extends Shape {
  final double width;
  final double height;
  
  Rectangle(this.width, this.height);
  
  @override
  double calculateArea() {
    return width * height;
  }
  
  @override
  void draw() {
    print('Drawing rectangle ${width}x$height');
  }
}

class Triangle extends Shape {
  final double base;
  final double height;
  
  Triangle(this.base, this.height);
  
  @override
  double calculateArea() {
    return 0.5 * base * height;
  }
  
  @override
  void draw() {
    print('Drawing triangle with base $base and height $height');
  }
}

// Shape calculator - closed for modification, open for extension
class ShapeCalculator {
  double calculateArea(Shape shape) {
    return shape.calculateArea();
  }
  
  void drawShape(Shape shape) {
    shape.draw();
  }
}

// Usage
void main() {
  final calculator = ShapeCalculator();
  
  final circle = Circle(5.0);
  print('Circle area: ${calculator.calculateArea(circle)}');
  calculator.drawShape(circle);
  
  // New shape - no modification needed!
  final pentagon = Pentagon(5.0);
  print('Pentagon area: ${calculator.calculateArea(pentagon)}');
  calculator.drawShape(pentagon);
}

// New shape - extends without modification
class Pentagon extends Shape {
  final double sideLength;
  
  Pentagon(this.sideLength);
  
  @override
  double calculateArea() {
    // Formula for regular pentagon area
    return 1.72048 * sideLength * sideLength;
  }
  
  @override
  void draw() {
    print('Drawing pentagon with side length $sideLength');
  }
}
```

---

## OCP Through Composition

### Question 8: Explain how composition enables OCP and why it's often preferred over inheritance.

**Answer:**
Composition enables OCP by allowing objects to have behaviors (strategies) that can be swapped at runtime. Unlike inheritance, composition provides more flexibility and avoids the limitations of inheritance hierarchies.

**Why composition is often preferred:**

1. **Runtime flexibility**: Can change behavior dynamically
2. **Avoids deep hierarchies**: No need for complex inheritance trees
3. **Multiple behaviors**: Can compose multiple strategies
4. **Easier testing**: Can mock composed behaviors easily
5. **Follows "has-a" relationship**: More natural for many scenarios

**Example: Theme System**

```dart
// ❌ Violates OCP - must modify for each theme
class ThemeManager {
  ThemeData getTheme(String themeName) {
    if (themeName == 'light') {
      return ThemeData(brightness: Brightness.light);
    } else if (themeName == 'dark') {
      return ThemeData(brightness: Brightness.dark);
    }
    // Must modify for new themes!
    return ThemeData();
  }
}
```

**Solution with composition:**
```dart
// ✅ Composition enables OCP
abstract class ThemeStrategy {
  ThemeData getTheme();
  String get name;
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
  
  @override
  String get name => 'Light';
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
  
  @override
  String get name => 'Dark';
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
  
  @override
  String get name => 'High Contrast';
}

// Theme manager - closed for modification, open for extension
class ThemeManager {
  ThemeStrategy _strategy;
  
  ThemeManager(this._strategy);
  
  ThemeData getTheme() {
    return _strategy.getTheme();
  }
  
  // Can change strategy at runtime!
  void setStrategy(ThemeStrategy strategy) {
    _strategy = strategy;
  }
  
  String get currentThemeName => _strategy.name;
}

// Usage in Flutter app
class MyApp extends StatefulWidget {
  @override
  _MyAppState createState() => _MyAppState();
}

class _MyAppState extends State<MyApp> {
  late ThemeManager _themeManager;
  
  @override
  void initState() {
    super.initState();
    _themeManager = ThemeManager(LightThemeStrategy());
  }
  
  void _toggleTheme() {
    setState(() {
      if (_themeManager.currentThemeName == 'Light') {
        _themeManager.setStrategy(DarkThemeStrategy());
      } else {
        _themeManager.setStrategy(LightThemeStrategy());
      }
    });
  }
  
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: _themeManager.getTheme(),
      home: Scaffold(
        appBar: AppBar(
          title: Text('Theme Demo'),
          actions: [
            IconButton(
              icon: Icon(Icons.brightness_6),
              onPressed: _toggleTheme,
            ),
          ],
        ),
      ),
    );
  }
}

// New theme - extends without modification!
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
  
  @override
  String get name => 'Custom';
}
```

**Advantages of composition here:**
- Can switch themes at runtime
- Easy to add new themes without modifying existing code
- Each theme strategy is independently testable
- No inheritance hierarchy needed

---

### Question 9: Refactor the following filtering system to use composition and follow OCP:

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

**Answer:**
Here's the refactored solution using composition:

```dart
// ✅ Composition enables OCP
abstract class Filter<T> {
  bool apply(T item);
}

class PriceFilter implements Filter<Product> {
  final double maxPrice;
  
  PriceFilter(this.maxPrice);
  
  @override
  bool apply(Product item) {
    return item.price <= maxPrice;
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
  
  ProductFilter([List<Filter<Product>>? filters])
      : _filters = filters ?? [];
  
  List<Product> filter(List<Product> products) {
    if (_filters.isEmpty) return products;
    
    return products.where((product) {
      return _filters.every((filter) => filter.apply(product));
    }).toList();
  }
  
  // Can add filters dynamically
  void addFilter(Filter<Product> filter) {
    _filters.add(filter);
  }
  
  void removeFilter(Filter<Product> filter) {
    _filters.remove(filter);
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
  
  @override
  String toString() => '$name (\$$price, $category, ⭐$rating)';
}

// Usage
void main() {
  final products = [
    Product(name: 'Laptop', price: 1000, category: 'Electronics', rating: 4.5),
    Product(name: 'Book', price: 20, category: 'Books', rating: 4.8),
    Product(name: 'Phone', price: 800, category: 'Electronics', rating: 4.2),
    Product(name: 'Tablet', price: 600, category: 'Electronics', rating: 4.7),
  ];
  
  // Single filter
  final priceFilter = ProductFilter([PriceFilter(900)]);
  final filteredByPrice = priceFilter.filter(products);
  print('Filtered by price: $filteredByPrice');
  
  // Multiple filters
  final multiFilter = ProductFilter([
    PriceFilter(900),
    CategoryFilter('Electronics'),
    RatingFilter(4.0),
  ]);
  final filtered = multiFilter.filter(products);
  print('Multi-filtered: $filtered');
  
  // Dynamic filter addition
  final dynamicFilter = ProductFilter([PriceFilter(900)]);
  dynamicFilter.addFilter(AvailabilityFilter(true));
  final dynamicFiltered = dynamicFilter.filter(products);
  print('Dynamic filtered: $dynamicFiltered');
}

// New filter - extends without modification!
class AvailabilityFilter implements Filter<Product> {
  final bool inStock;
  
  AvailabilityFilter(this.inStock);
  
  @override
  bool apply(Product item) {
    return item.inStock == inStock;
  }
}

// Another new filter - no modification needed!
class NameFilter implements Filter<Product> {
  final String searchTerm;
  
  NameFilter(this.searchTerm);
  
  @override
  bool apply(Product item) {
    return item.name.toLowerCase().contains(searchTerm.toLowerCase());
  }
}
```

**Benefits:**
- Can combine multiple filters
- Easy to add new filter types
- Filters can be added/removed dynamically
- Each filter is independently testable
- Follows composition pattern

---

### Question 10: When should you use inheritance vs composition for OCP?

**Answer:**
The choice depends on the relationship and requirements:

**Use Inheritance when:**
- **True "is-a" relationship**: When the subclass truly is a type of the base class
- **Shared base behavior**: When subclasses share common implementation
- **Polymorphism needed**: When you need to treat all subclasses the same way
- **Template method pattern**: When base class defines algorithm structure

**Example:**
```dart
// ✅ Good use of inheritance - Circle IS-A Shape
abstract class Shape {
  void draw();
  double calculateArea();
}

class Circle extends Shape {
  final double radius;
  Circle(this.radius);
  
  @override
  void draw() { /* Circle specific */ }
  
  @override
  double calculateArea() { /* Circle formula */ }
}
```

**Use Composition when:**
- **"has-a" relationship**: When object has/uses a behavior
- **Runtime flexibility needed**: When behavior might change at runtime
- **Multiple behaviors**: When object needs multiple strategies
- **Avoiding inheritance hierarchy**: When inheritance would create deep trees

**Example:**
```dart
// ✅ Good use of composition - Calculator HAS-A Strategy
abstract class CalculationStrategy {
  double calculate(double a, double b);
}

class AdditionStrategy implements CalculationStrategy {
  @override
  double calculate(double a, double b) => a + b;
}

class Calculator {
  CalculationStrategy _strategy;
  
  Calculator(this._strategy);
  
  void setStrategy(CalculationStrategy strategy) {
    _strategy = strategy; // Can change at runtime!
  }
  
  double calculate(double a, double b) {
    return _strategy.calculate(a, b);
  }
}
```

**General rule**: Prefer composition over inheritance when possible, but use inheritance for true "is-a" relationships.

