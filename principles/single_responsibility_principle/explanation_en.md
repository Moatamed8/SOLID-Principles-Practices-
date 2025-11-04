# Single Responsibility Principle (SRP)

## Understanding SRP Fundamentals

The Single Responsibility Principle (SRP) is the first of the five SOLID principles of object-oriented design. It states that:

> **A class should have only one reason to change.**

In other words, a class should have only one job or responsibility. This principle is fundamental to writing maintainable, testable, and scalable code.

### Why SRP Matters

When a class has multiple responsibilities, it becomes:
- **Hard to understand**: Developers need to understand multiple concerns to work with the class
- **Hard to test**: You need to mock multiple dependencies and test various behaviors
- **Hard to maintain**: Changes to one responsibility might affect others
- **Hard to reuse**: You can't reuse a class without bringing along all its responsibilities

### The Core Concept

Think of SRP like a worker in a factory. Each worker has one specific job:
- A welder welds
- A painter paints
- A quality inspector inspects

Similarly, in software:
- A `UserRepository` handles user data operations
- A `EmailService` handles email sending
- A `PasswordHasher` handles password hashing

### Real-World Flutter Example

Consider a Flutter app that manages user authentication. Without SRP, you might have:

```dart
// ❌ BAD: Multiple responsibilities
class UserManager {
  // User data management
  Future<User?> getUser(String id) async {
    // Fetch from database
  }
  
  void saveUser(User user) {
    // Save to database
  }
  
  // Authentication
  Future<bool> login(String email, String password) async {
    // Validate credentials
  }
  
  // Email handling
  void sendWelcomeEmail(User user) {
    // Send email
  }
  
  // Password management
  String hashPassword(String password) {
    // Hash password
  }
}
```

This class has too many responsibilities:
1. Data persistence (database operations)
2. Authentication logic
3. Email sending
4. Password hashing

With SRP, we separate these concerns:

```dart
// ✅ GOOD: Single responsibility per class
class UserRepository {
  Future<User?> getUser(String id) async {
    // Only handles data operations
  }
  
  Future<void> saveUser(User user) async {
    // Only handles data operations
  }
}

class AuthService {
  final UserRepository _userRepository;
  final PasswordHasher _passwordHasher;
  
  AuthService(this._userRepository, this._passwordHasher);
  
  Future<bool> login(String email, String password) async {
    // Only handles authentication logic
    final user = await _userRepository.getUserByEmail(email);
    if (user == null) return false;
    
    final hashedPassword = _passwordHasher.hash(password);
    return hashedPassword == user.hashedPassword;
  }
}

class EmailService {
  void sendWelcomeEmail(User user) {
    // Only handles email operations
  }
}

class PasswordHasher {
  String hash(String password) {
    // Only handles password hashing
  }
}
```

## What is an SRP Violation?

An SRP violation occurs when a class has more than one reason to change. Here are common indicators of SRP violations:

### Signs of SRP Violation

1. **Multiple "and" statements in class description**
   - "This class handles user authentication AND sends emails AND manages user data"
   - If you need "and" to describe what a class does, it likely violates SRP

2. **Large number of methods**
   - Classes with 10+ methods often mix responsibilities

3. **Multiple dependencies**
   - A class that depends on many different services likely does too much

4. **Hard to test**
   - If setting up tests requires mocking many services, SRP is likely violated

5. **Frequent changes**
   - If different parts of the class change for unrelated reasons, it's a sign

### Example: Flutter Widget Violation

```dart
// ❌ BAD: Violates SRP
class UserProfileWidget extends StatefulWidget {
  @override
  _UserProfileWidgetState createState() => _UserProfileWidgetState();
}

class _UserProfileWidgetState extends State<UserProfileWidget> {
  User? _user;
  bool _isLoading = false;
  String? _error;
  
  @override
  void initState() {
    super.initState();
    _loadUser();
  }
  
  // Responsibility 1: Data fetching
  Future<void> _loadUser() async {
    setState(() => _isLoading = true);
    try {
      final response = await http.get(Uri.parse('https://api.example.com/user'));
      _user = User.fromJson(jsonDecode(response.body));
    } catch (e) {
      _error = e.toString();
    } finally {
      setState(() => _isLoading = false);
    }
  }
  
  // Responsibility 2: Data validation
  bool _validateUser(User user) {
    return user.email.isNotEmpty && user.name.length > 2;
  }
  
  // Responsibility 3: Data formatting
  String _formatUserData(User user) {
    return '${user.name} (${user.email})';
  }
  
  // Responsibility 4: Data persistence
  Future<void> _saveUserLocally(User user) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('user', jsonEncode(user.toJson()));
  }
  
  @override
  Widget build(BuildContext context) {
    // Responsibility 5: UI rendering
    if (_isLoading) return CircularProgressIndicator();
    if (_error != null) return Text('Error: $_error');
    if (_user == null) return Text('No user');
    
    return Column(
      children: [
        Text(_formatUserData(_user!)),
        ElevatedButton(
          onPressed: () => _saveUserLocally(_user!),
          child: Text('Save'),
        ),
      ],
    );
  }
}
```

This widget has 5 responsibilities! Let's fix it:

```dart
// ✅ GOOD: Separated responsibilities

// Responsibility 1: Data fetching
class UserRepository {
  Future<User> fetchUser() async {
    final response = await http.get(Uri.parse('https://api.example.com/user'));
    return User.fromJson(jsonDecode(response.body));
  }
}

// Responsibility 2: Data validation
class UserValidator {
  bool validate(User user) {
    return user.email.isNotEmpty && user.name.length > 2;
  }
}

// Responsibility 3: Data formatting
class UserFormatter {
  String format(User user) {
    return '${user.name} (${user.email})';
  }
}

// Responsibility 4: Data persistence
class UserLocalStorage {
  Future<void> save(User user) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('user', jsonEncode(user.toJson()));
  }
}

// Responsibility 5: UI rendering (only UI concerns)
class UserProfileWidget extends StatefulWidget {
  @override
  _UserProfileWidgetState createState() => _UserProfileWidgetState();
}

class _UserProfileWidgetState extends State<UserProfileWidget> {
  final _repository = UserRepository();
  final _validator = UserValidator();
  final _formatter = UserFormatter();
  final _storage = UserLocalStorage();
  
  User? _user;
  bool _isLoading = false;
  String? _error;
  
  @override
  void initState() {
    super.initState();
    _loadUser();
  }
  
  Future<void> _loadUser() async {
    setState(() => _isLoading = true);
    try {
      final user = await _repository.fetchUser();
      if (_validator.validate(user)) {
        _user = user;
      } else {
        _error = 'Invalid user data';
      }
    } catch (e) {
      _error = e.toString();
    } finally {
      setState(() => _isLoading = false);
    }
  }
  
  @override
  Widget build(BuildContext context) {
    if (_isLoading) return CircularProgressIndicator();
    if (_error != null) return Text('Error: $_error');
    if (_user == null) return Text('No user');
    
    return Column(
      children: [
        Text(_formatter.format(_user!)),
        ElevatedButton(
          onPressed: () => _storage.save(_user!),
          child: Text('Save'),
        ),
      ],
    );
  }
}
```

## Monolithic Class Refactoring

A monolithic class is a large class that does too much. Refactoring it involves:
1. Identifying distinct responsibilities
2. Extracting each responsibility into its own class
3. Using dependency injection to connect them

### Step-by-Step Refactoring Example

Let's refactor a monolithic `ShoppingCart` class:

#### Step 1: Identify the Monolithic Class

```dart
// ❌ BAD: Monolithic class
class ShoppingCart {
  final List<CartItem> _items = [];
  double _total = 0;
  
  // Responsibility 1: Item management
  void addItem(Product product, int quantity) {
    _items.add(CartItem(product, quantity));
    _calculateTotal();
  }
  
  void removeItem(String productId) {
    _items.removeWhere((item) => item.product.id == productId);
    _calculateTotal();
  }
  
  // Responsibility 2: Price calculation
  void _calculateTotal() {
    _total = _items.fold(0, (sum, item) => sum + item.total);
  }
  
  // Responsibility 3: Discount application
  void applyDiscount(String code) {
    if (code == 'SAVE10') {
      _total *= 0.9;
    } else if (code == 'SAVE20') {
      _total *= 0.8;
    }
  }
  
  // Responsibility 4: Tax calculation
  double calculateTax(double taxRate) {
    return _total * taxRate;
  }
  
  // Responsibility 5: Data persistence
  Future<void> saveToDatabase() async {
    final db = await Database.open();
    await db.insert('cart', {
      'items': jsonEncode(_items.map((i) => i.toJson()).toList()),
      'total': _total,
    });
  }
  
  // Responsibility 6: Data serialization
  Map<String, dynamic> toJson() {
    return {
      'items': _items.map((i) => i.toJson()).toList(),
      'total': _total,
    };
  }
  
  // Responsibility 7: Validation
  bool validate() {
    return _items.isNotEmpty && _total > 0;
  }
  
  List<CartItem> get items => _items;
  double get total => _total;
}
```

#### Step 2: Extract Each Responsibility

```dart
// ✅ GOOD: Separated responsibilities

// Responsibility 1: Item management
class CartItemManager {
  final List<CartItem> _items = [];
  
  void addItem(Product product, int quantity) {
    _items.add(CartItem(product, quantity));
  }
  
  void removeItem(String productId) {
    _items.removeWhere((item) => item.product.id == productId);
  }
  
  List<CartItem> get items => List.unmodifiable(_items);
  bool get isEmpty => _items.isEmpty;
}

// Responsibility 2: Price calculation
class PriceCalculator {
  double calculateTotal(List<CartItem> items) {
    return items.fold(0, (sum, item) => sum + item.total);
  }
}

// Responsibility 3: Discount application
class DiscountApplier {
  final Map<String, double> _discounts = {
    'SAVE10': 0.9,
    'SAVE20': 0.8,
    'SAVE30': 0.7,
  };
  
  double applyDiscount(double total, String code) {
    final discount = _discounts[code] ?? 1.0;
    return total * discount;
  }
}

// Responsibility 4: Tax calculation
class TaxCalculator {
  double calculate(double subtotal, double taxRate) {
    return subtotal * taxRate;
  }
}

// Responsibility 5: Data persistence
class CartRepository {
  Future<void> save(List<CartItem> items, double total) async {
    final db = await Database.open();
    await db.insert('cart', {
      'items': jsonEncode(items.map((i) => i.toJson()).toList()),
      'total': total,
    });
  }
  
  Future<CartData> load() async {
    final db = await Database.open();
    final data = await db.query('cart');
    // Parse and return
  }
}

// Responsibility 6: Data serialization
class CartSerializer {
  Map<String, dynamic> toJson(List<CartItem> items, double total) {
    return {
      'items': items.map((i) => i.toJson()).toList(),
      'total': total,
    };
  }
  
  CartData fromJson(Map<String, dynamic> json) {
    // Parse and return
  }
}

// Responsibility 7: Validation
class CartValidator {
  bool validate(List<CartItem> items, double total) {
    return items.isNotEmpty && total > 0;
  }
}

// Refactored ShoppingCart - now only coordinates
class ShoppingCart {
  final CartItemManager _itemManager;
  final PriceCalculator _priceCalculator;
  final DiscountApplier _discountApplier;
  final TaxCalculator _taxCalculator;
  final CartRepository _repository;
  final CartSerializer _serializer;
  final CartValidator _validator;
  
  double _total = 0;
  
  ShoppingCart({
    CartItemManager? itemManager,
    PriceCalculator? priceCalculator,
    DiscountApplier? discountApplier,
    TaxCalculator? taxCalculator,
    CartRepository? repository,
    CartSerializer? serializer,
    CartValidator? validator,
  })  : _itemManager = itemManager ?? CartItemManager(),
        _priceCalculator = priceCalculator ?? PriceCalculator(),
        _discountApplier = discountApplier ?? DiscountApplier(),
        _taxCalculator = taxCalculator ?? TaxCalculator(),
        _repository = repository ?? CartRepository(),
        _serializer = serializer ?? CartSerializer(),
        _validator = validator ?? CartValidator();
  
  void addItem(Product product, int quantity) {
    _itemManager.addItem(product, quantity);
    _recalculateTotal();
  }
  
  void removeItem(String productId) {
    _itemManager.removeItem(productId);
    _recalculateTotal();
  }
  
  void applyDiscount(String code) {
    _total = _discountApplier.applyDiscount(_total, code);
  }
  
  double calculateTax(double taxRate) {
    return _taxCalculator.calculate(_total, taxRate);
  }
  
  void _recalculateTotal() {
    _total = _priceCalculator.calculateTotal(_itemManager.items);
  }
  
  Future<void> saveToDatabase() async {
    await _repository.save(_itemManager.items, _total);
  }
  
  Map<String, dynamic> toJson() {
    return _serializer.toJson(_itemManager.items, _total);
  }
  
  bool validate() {
    return _validator.validate(_itemManager.items, _total);
  }
  
  List<CartItem> get items => _itemManager.items;
  double get total => _total;
}
```

### Benefits of Refactoring

1. **Testability**: Each class can be tested independently
2. **Maintainability**: Changes to one responsibility don't affect others
3. **Reusability**: Each class can be reused in different contexts
4. **Readability**: Smaller, focused classes are easier to understand
5. **Flexibility**: Easy to swap implementations (e.g., different discount strategies)

### Best Practices

1. **Start small**: Refactor incrementally, one responsibility at a time
2. **Use dependency injection**: Makes classes more testable and flexible
3. **Keep related logic together**: Don't over-separate (e.g., getter/setter pairs)
4. **Document responsibilities**: Use clear class and method names
5. **Test after refactoring**: Ensure behavior remains the same

## Summary

The Single Responsibility Principle is about creating focused, maintainable classes. By ensuring each class has one reason to change, we make our code:
- Easier to understand
- Easier to test
- Easier to maintain
- More reusable

Remember: **One class, one job.**

