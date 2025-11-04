# Solved Questions: Single Responsibility Principle

## Understanding SRP Fundamentals

### Question 1: What is the Single Responsibility Principle?

**Answer:**
The Single Responsibility Principle (SRP) states that a class should have only one reason to change. This means each class should have a single, well-defined responsibility or job. When a class has multiple responsibilities, it becomes harder to understand, test, maintain, and reuse.

**Example:**
```dart
// ❌ Violates SRP - multiple responsibilities
class UserManager {
  void saveUser(User user) { /* database operations */ }
  void sendEmail(User user) { /* email operations */ }
  void validateUser(User user) { /* validation logic */ }
}

// ✅ Follows SRP - single responsibility per class
class UserRepository {
  void saveUser(User user) { /* only database operations */ }
}

class EmailService {
  void sendEmail(User user) { /* only email operations */ }
}

class UserValidator {
  void validateUser(User user) { /* only validation logic */ }
}
```

---

### Question 2: Why is SRP important in Flutter development?

**Answer:**
SRP is crucial in Flutter development because:

1. **Widget Reusability**: When widgets have single responsibilities, they can be reused across different parts of the app without bringing unnecessary dependencies.

2. **Testability**: Classes with single responsibilities are easier to test because you only need to mock one dependency.

3. **Maintainability**: Changes to one feature don't affect unrelated features, reducing bugs and making updates easier.

4. **Team Collaboration**: Different developers can work on different classes without conflicts.

**Example:**
```dart
// ❌ Hard to test - multiple responsibilities
class ProductWidget extends StatefulWidget {
  // Handles UI, API calls, caching, and validation
}

// ✅ Easy to test - single responsibility
class ProductWidget extends StatelessWidget {
  final Product product;
  ProductWidget(this.product);
  // Only handles UI rendering
}

class ProductRepository {
  Future<Product> fetchProduct(String id) async {
    // Only handles data fetching
  }
}
```

---

### Question 3: How do you identify if a class follows SRP?

**Answer:**
You can identify if a class follows SRP by asking:

1. **Can you describe the class's purpose in one sentence without using "and"?**
   - If you need "and", it likely has multiple responsibilities.

2. **Does the class have a single reason to change?**
   - If different features might cause changes to different parts of the class, it violates SRP.

3. **Are all methods related to the same concern?**
   - If methods handle unrelated tasks, it's a violation.

**Example:**
```dart
// ❌ Multiple reasons to change
class UserManager {
  // Changes if database schema changes
  void saveToDatabase(User user) {}
  
  // Changes if email service changes
  void sendEmail(User user) {}
  
  // Changes if validation rules change
  void validate(User user) {}
}

// ✅ Single reason to change
class UserRepository {
  // Only changes if database operations change
  void save(User user) {}
  User? load(String id) {}
  void delete(String id) {}
}
```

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

**Answer:**
This class violates SRP because it has multiple responsibilities:

1. **Data persistence** (database operations)
2. **Email communication**
3. **Tax calculation**
4. **Logging**

**Refactored Solution:**
```dart
// Separate each responsibility
class OrderRepository {
  Future<void> save(Order order) async {
    final db = Database();
    await db.insert('orders', order.toJson());
  }
}

class OrderEmailService {
  Future<void> sendConfirmation(Order order) async {
    final emailService = EmailService();
    await emailService.send(order.customerEmail, 'Order confirmed');
  }
}

class TaxCalculator {
  double calculate(double amount, double rate) {
    return amount * rate;
  }
}

class OrderLogger {
  void log(String message) {
    Logger.log(message);
  }
}

// Coordinator class
class OrderProcessor {
  final OrderRepository _repository;
  final OrderEmailService _emailService;
  final TaxCalculator _taxCalculator;
  final OrderLogger _logger;
  
  OrderProcessor(
    this._repository,
    this._emailService,
    this._taxCalculator,
    this._logger,
  );
  
  Future<void> createOrder(Order order) async {
    await _repository.save(order);
    await _emailService.sendConfirmation(order);
    final tax = _taxCalculator.calculate(order.total, 0.15);
    _logger.log('Order created: ${order.id}');
  }
}
```

---

### Question 5: What are common signs of SRP violations in Flutter widgets?

**Answer:**
Common signs include:

1. **Widgets making direct API calls**
   ```dart
   // ❌ Widget handling API calls
   class ProductListWidget extends StatefulWidget {
     @override
     void initState() {
       super.initState();
       http.get(Uri.parse('https://api.example.com/products'));
     }
   }
   ```

2. **Widgets containing business logic**
   ```dart
   // ❌ Business logic in widget
   class CheckoutWidget extends StatelessWidget {
     Widget build(BuildContext context) {
       final total = calculateTotalWithTax(items);
       // ...
     }
   }
   ```

3. **Widgets handling data persistence**
   ```dart
   // ❌ Widget handling storage
   class SettingsWidget extends StatelessWidget {
     void saveSettings() {
       SharedPreferences.getInstance().then((prefs) {
         prefs.setString('theme', 'dark');
       });
     }
   }
   ```

**Solution:**
```dart
// ✅ Widget only handles UI
class ProductListWidget extends StatelessWidget {
  final List<Product> products;
  ProductListWidget(this.products);
  
  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: products.length,
      itemBuilder: (context, index) => ProductItem(products[index]),
    );
  }
}

// Business logic in separate class
class ProductRepository {
  Future<List<Product>> fetchProducts() async {
    final response = await http.get(Uri.parse('https://api.example.com/products'));
    return parseProducts(response.body);
  }
}

// Use in parent widget or ViewModel
class ProductListScreen extends StatefulWidget {
  @override
  _ProductListScreenState createState() => _ProductListScreenState();
}

class _ProductListScreenState extends State<ProductListScreen> {
  final _repository = ProductRepository();
  List<Product> _products = [];
  
  @override
  void initState() {
    super.initState();
    _loadProducts();
  }
  
  Future<void> _loadProducts() async {
    final products = await _repository.fetchProducts();
    setState(() => _products = products);
  }
  
  @override
  Widget build(BuildContext context) {
    return ProductListWidget(_products);
  }
}
```

---

### Question 6: How does SRP violation affect testability?

**Answer:**
SRP violations make testing difficult because:

1. **Multiple dependencies to mock**: You need to mock all services the class uses.
2. **Complex setup**: Test setup becomes lengthy and error-prone.
3. **Tight coupling**: Can't test one responsibility without affecting others.
4. **Hard to isolate failures**: When a test fails, it's unclear which responsibility broke.

**Example:**
```dart
// ❌ Hard to test - multiple dependencies
class OrderService {
  final Database _db;
  final EmailService _email;
  final PaymentGateway _payment;
  final Logger _logger;
  
  void processOrder(Order order) {
    _db.save(order);
    _email.send(order.customerEmail, 'Order confirmed');
    _payment.charge(order.total);
    _logger.log('Order processed');
  }
}

// Test requires mocking everything
test('processOrder', () {
  final mockDb = MockDatabase();
  final mockEmail = MockEmailService();
  final mockPayment = MockPaymentGateway();
  final mockLogger = MockLogger();
  
  final service = OrderService(mockDb, mockEmail, mockPayment, mockLogger);
  service.processOrder(order);
  
  verify(mockDb.save(any));
  verify(mockEmail.send(any, any));
  verify(mockPayment.charge(any));
  verify(mockLogger.log(any));
});

// ✅ Easy to test - single responsibility
class OrderRepository {
  final Database _db;
  OrderRepository(this._db);
  
  Future<void> save(Order order) async {
    await _db.save(order);
  }
}

// Simple, focused test
test('save order', () {
  final mockDb = MockDatabase();
  final repository = OrderRepository(mockDb);
  
  await repository.save(order);
  
  verify(mockDb.save(order)).called(1);
});
```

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

**Answer:**
Here's the refactored solution following SRP:

```dart
// Responsibility 1: User data management
class UserRepository {
  final List<User> _users = [];
  
  void add(User user) {
    _users.add(user);
  }
  
  User? findByEmail(String email) {
    try {
      return _users.firstWhere((u) => u.email == email);
    } catch (e) {
      return null;
    }
  }
  
  List<User> get all => List.unmodifiable(_users);
  int get count => _users.length;
}

// Responsibility 2: Email validation
class EmailValidator {
  bool validate(String email) {
    return email.contains('@') && email.contains('.');
  }
}

// Responsibility 3: File operations
class UserFileStorage {
  Future<void> save(User user) async {
    final file = File('users.json');
    final content = jsonEncode(user.toJson());
    await file.writeAsString(content);
  }
  
  Future<User?> load() async {
    try {
      final file = File('users.json');
      final content = await file.readAsString();
      return User.fromJson(jsonDecode(content));
    } catch (e) {
      return null;
    }
  }
}

// Responsibility 4: Email sending
class EmailService {
  Future<void> sendWelcomeEmail(String email) async {
    await send(email, 'Welcome!');
  }
  
  Future<void> send(String to, String subject) async {
    // Email sending implementation
  }
}

// Responsibility 5: Logging
class Logger {
  void log(String message) {
    print('LOG: $message');
  }
}

// Responsibility 6: User statistics
class UserStatistics {
  double calculateAverageAge(List<User> users) {
    if (users.isEmpty) return 0;
    final total = users.fold(0, (sum, u) => sum + u.age);
    return total / users.length;
  }
}

// Coordinator class
class UserService {
  final UserRepository _repository;
  final EmailValidator _validator;
  final UserFileStorage _storage;
  final EmailService _emailService;
  final Logger _logger;
  final UserStatistics _statistics;
  
  UserService({
    UserRepository? repository,
    EmailValidator? validator,
    UserFileStorage? storage,
    EmailService? emailService,
    Logger? logger,
    UserStatistics? statistics,
  })  : _repository = repository ?? UserRepository(),
        _validator = validator ?? EmailValidator(),
        _storage = storage ?? UserFileStorage(),
        _emailService = emailService ?? EmailService(),
        _logger = logger ?? Logger(),
        _statistics = statistics ?? UserStatistics();
  
  Future<void> addUser(User user) async {
    if (!_validator.validate(user.email)) {
      throw InvalidEmailError();
    }
    
    _repository.add(user);
    await _storage.save(user);
    await _emailService.sendWelcomeEmail(user.email);
    _logger.log('User added: ${user.email}');
  }
  
  User? findUser(String email) {
    return _repository.findByEmail(email);
  }
  
  int getUserCount() => _repository.count;
  
  double getAverageAge() {
    return _statistics.calculateAverageAge(_repository.all);
  }
}
```

**Benefits of this refactoring:**
- Each class can be tested independently
- Easy to swap implementations (e.g., different storage strategies)
- Changes to one responsibility don't affect others
- Classes can be reused in different contexts

---

### Question 8: How do you refactor a Flutter StatefulWidget that violates SRP?

**Answer:**
Here's a step-by-step approach:

**Step 1: Identify the monolithic widget**

```dart
// ❌ Monolithic widget
class ProductListScreen extends StatefulWidget {
  @override
  _ProductListScreenState createState() => _ProductListScreenState();
}

class _ProductListScreenState extends State<ProductListScreen> {
  List<Product> _products = [];
  bool _isLoading = false;
  String? _error;
  
  @override
  void initState() {
    super.initState();
    _fetchProducts();
  }
  
  // API call
  Future<void> _fetchProducts() async {
    setState(() => _isLoading = true);
    try {
      final response = await http.get(Uri.parse('https://api.example.com/products'));
      _products = (jsonDecode(response.body) as List)
          .map((json) => Product.fromJson(json))
          .toList();
    } catch (e) {
      _error = e.toString();
    } finally {
      setState(() => _isLoading = false);
    }
  }
  
  // Caching
  Future<void> _cacheProducts() async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('products', jsonEncode(_products.map((p) => p.toJson()).toList()));
  }
  
  // Filtering
  List<Product> _filterProducts(String query) {
    return _products.where((p) => p.name.toLowerCase().contains(query.toLowerCase())).toList();
  }
  
  // Sorting
  List<Product> _sortProducts(List<Product> products) {
    return List.from(products)..sort((a, b) => a.name.compareTo(b.name));
  }
  
  @override
  Widget build(BuildContext context) {
    if (_isLoading) return CircularProgressIndicator();
    if (_error != null) return Text('Error: $_error');
    return ListView.builder(
      itemCount: _products.length,
      itemBuilder: (context, index) => ProductItem(_products[index]),
    );
  }
}
```

**Step 2: Extract responsibilities**

```dart
// Responsibility 1: Data fetching
class ProductRepository {
  Future<List<Product>> fetchProducts() async {
    final response = await http.get(Uri.parse('https://api.example.com/products'));
    return (jsonDecode(response.body) as List)
        .map((json) => Product.fromJson(json))
        .toList();
  }
}

// Responsibility 2: Caching
class ProductCache {
  Future<void> save(List<Product> products) async {
    final prefs = await SharedPreferences.getInstance();
    await prefs.setString('products', jsonEncode(products.map((p) => p.toJson()).toList()));
  }
  
  Future<List<Product>?> load() async {
    final prefs = await SharedPreferences.getInstance();
    final json = prefs.getString('products');
    if (json == null) return null;
    return (jsonDecode(json) as List)
        .map((json) => Product.fromJson(json))
        .toList();
  }
}

// Responsibility 3: Filtering
class ProductFilter {
  List<Product> filter(List<Product> products, String query) {
    return products.where((p) => p.name.toLowerCase().contains(query.toLowerCase())).toList();
  }
}

// Responsibility 4: Sorting
class ProductSorter {
  List<Product> sortByName(List<Product> products) {
    return List.from(products)..sort((a, b) => a.name.compareTo(b.name));
  }
}

// Responsibility 5: State management (using a simple state class)
class ProductListState {
  List<Product> products = [];
  bool isLoading = false;
  String? error;
}

// Refactored widget - only UI concerns
class ProductListScreen extends StatefulWidget {
  @override
  _ProductListScreenState createState() => _ProductListScreenState();
}

class _ProductListScreenState extends State<ProductListScreen> {
  final _repository = ProductRepository();
  final _cache = ProductCache();
  final _filter = ProductFilter();
  final _sorter = ProductSorter();
  
  final _state = ProductListState();
  
  @override
  void initState() {
    super.initState();
    _loadProducts();
  }
  
  Future<void> _loadProducts() async {
    setState(() {
      _state.isLoading = true;
      _state.error = null;
    });
    
    try {
      // Try cache first
      final cached = await _cache.load();
      if (cached != null && cached.isNotEmpty) {
        setState(() {
          _state.products = cached;
          _state.isLoading = false;
        });
      }
      
      // Fetch fresh data
      final products = await _repository.fetchProducts();
      await _cache.save(products);
      
      setState(() {
        _state.products = products;
        _state.isLoading = false;
      });
    } catch (e) {
      setState(() {
        _state.error = e.toString();
        _state.isLoading = false;
      });
    }
  }
  
  @override
  Widget build(BuildContext context) {
    if (_state.isLoading) return CircularProgressIndicator();
    if (_state.error != null) return Text('Error: ${_state.error}');
    
    final sortedProducts = _sorter.sortByName(_state.products);
    
    return ListView.builder(
      itemCount: sortedProducts.length,
      itemBuilder: (context, index) => ProductItem(sortedProducts[index]),
    );
  }
}
```

**Better approach: Use a ViewModel/State Management**

```dart
// ViewModel handles all business logic
class ProductListViewModel extends ChangeNotifier {
  final ProductRepository _repository;
  final ProductCache _cache;
  final ProductFilter _filter;
  final ProductSorter _sorter;
  
  ProductListState _state = ProductListState();
  ProductListState get state => _state;
  
  ProductListViewModel({
    ProductRepository? repository,
    ProductCache? cache,
    ProductFilter? filter,
    ProductSorter? sorter,
  })  : _repository = repository ?? ProductRepository(),
        _cache = cache ?? ProductCache(),
        _filter = filter ?? ProductFilter(),
        _sorter = sorter ?? ProductSorter();
  
  Future<void> loadProducts() async {
    _state.isLoading = true;
    _state.error = null;
    notifyListeners();
    
    try {
      final cached = await _cache.load();
      if (cached != null && cached.isNotEmpty) {
        _state.products = cached;
        _state.isLoading = false;
        notifyListeners();
      }
      
      final products = await _repository.fetchProducts();
      await _cache.save(products);
      
      _state.products = products;
      _state.isLoading = false;
      notifyListeners();
    } catch (e) {
      _state.error = e.toString();
      _state.isLoading = false;
      notifyListeners();
    }
  }
}

// Widget only handles UI
class ProductListScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) => ProductListViewModel()..loadProducts(),
      child: Consumer<ProductListViewModel>(
        builder: (context, viewModel, _) {
          final state = viewModel.state;
          
          if (state.isLoading) return CircularProgressIndicator();
          if (state.error != null) return Text('Error: ${state.error}');
          
          return ListView.builder(
            itemCount: state.products.length,
            itemBuilder: (context, index) => ProductItem(state.products[index]),
          );
        },
      ),
    );
  }
}
```

---

### Question 9: What are the steps to refactor a monolithic class?

**Answer:**
The steps to refactor a monolithic class are:

1. **Identify responsibilities**
   - List all things the class does
   - Group related operations
   - Identify distinct concerns

2. **Extract classes**
   - Create a new class for each responsibility
   - Move related methods to the new class
   - Ensure each class has a single, clear purpose

3. **Use dependency injection**
   - Pass dependencies through constructors
   - Makes classes testable and flexible
   - Allows swapping implementations

4. **Update the original class**
   - Keep only coordination logic
   - Delegate to extracted classes
   - Maintain the same public interface (if needed)

5. **Test thoroughly**
   - Test each extracted class independently
   - Test the coordinator class
   - Ensure behavior remains the same

6. **Refactor incrementally**
   - Extract one responsibility at a time
   - Test after each extraction
   - Don't break existing functionality

**Example workflow:**

```dart
// Before: Monolithic
class OrderService {
  void processOrder(Order order) {
    // 50 lines of mixed responsibilities
  }
}

// Step 1: Identify
// - Validation
// - Payment processing
// - Email sending
// - Database operations

// Step 2: Extract
class OrderValidator { /* ... */ }
class PaymentProcessor { /* ... */ }
class OrderEmailService { /* ... */ }
class OrderRepository { /* ... */ }

// Step 3: Refactor original
class OrderService {
  final OrderValidator _validator;
  final PaymentProcessor _payment;
  final OrderEmailService _email;
  final OrderRepository _repository;
  
  void processOrder(Order order) {
    _validator.validate(order);
    _payment.process(order);
    _repository.save(order);
    _email.sendConfirmation(order);
  }
}

// Step 4: Test
test('OrderService processes order', () {
  // Test with mocked dependencies
});
```

---

### Question 10: How do you balance SRP with practical development needs?

**Answer:**
Balancing SRP with practical needs involves:

1. **Avoid over-engineering**
   - Don't create a class for every single method
   - Keep related operations together
   - Use judgment: does separation add value?

2. **Start simple, refactor when needed**
   - Begin with a working solution
   - Refactor when you see multiple reasons to change
   - Don't prematurely optimize

3. **Use appropriate granularity**
   ```dart
   // ❌ Too granular
   class UserNameGetter { String getName(User user) => user.name; }
   class UserEmailGetter { String getEmail(User user) => user.email; }
   
   // ✅ Appropriate granularity
   class UserDataAccessor {
     String getName(User user) => user.name;
     String getEmail(User user) => user.email;
     int getAge(User user) => user.age;
   }
   ```

4. **Consider team size and project scale**
   - Small projects: can be more lenient
   - Large teams: stricter SRP helps collaboration
   - Long-term projects: SRP pays off over time

5. **Use composition over extraction**
   ```dart
   // ✅ Good: Uses composition
   class UserService {
     final UserRepository _repository;
     final EmailService _email;
     
     UserService(this._repository, this._email);
   }
   
   // ❌ Bad: Over-extraction
   class UserService {
     final UserNameRepository _nameRepo;
     final UserEmailRepository _emailRepo;
     final UserAgeRepository _ageRepo;
   }
   ```

6. **Apply SRP at appropriate levels**
   - Strict at service/repository level
   - More flexible at utility/helper level
   - Widgets can coordinate but shouldn't contain business logic

**Practical example:**
```dart
// Acceptable for small utilities
class StringUtils {
  static String capitalize(String text) { /* ... */ }
  static String trim(String text) { /* ... */ }
  static bool isEmpty(String text) { /* ... */ }
}

// But separate for complex operations
class UserDataManager {
  // Handles user data operations
}

class UserAuthenticationManager {
  // Handles authentication
}
```

