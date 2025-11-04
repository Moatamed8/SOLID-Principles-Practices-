# Solved Questions: Dependency Inversion Principle

## Understanding DIP Fundamentals

### Question 1: What is the Dependency Inversion Principle?

**Answer:**
The Dependency Inversion Principle (DIP) states that:
1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
2. Abstractions should not depend on details. Details should depend on abstractions.

In practice, this means your code should depend on interfaces (abstractions) rather than concrete implementations, making the code more flexible, testable, and maintainable.

**Key points:**
- Depend on abstractions, not concrete classes
- High-level code defines what, low-level code defines how
- Both depend on abstractions, inverting traditional dependency direction
- Use dependency injection to provide dependencies

**Example:**
```dart
// ❌ Violates DIP - high-level depends on low-level
class UserService {
  final DatabaseService _db = DatabaseService(); // Depends on concrete class
  
  void saveUser(User user) {
    _db.save('users', user.toJson());
  }
}

// ✅ Follows DIP - depends on abstraction
abstract class UserRepository {
  Future<void> saveUser(User user);
}

class UserService {
  final UserRepository _repository; // Depends on abstraction
  
  UserService(this._repository);
  
  Future<void> saveUser(User user) async {
    await _repository.saveUser(user);
  }
}

class DatabaseUserRepository implements UserRepository {
  final DatabaseService _db;
  
  DatabaseUserRepository(this._db);
  
  @override
  Future<void> saveUser(User user) async {
    await _db.save('users', user.toJson());
  }
}
```

---

### Question 2: What is the difference between high-level and low-level modules?

**Answer:**
**High-level modules** contain business logic and application-specific rules. They define what the application does, not how it does it. Examples include `UserService`, `OrderProcessor`, `PaymentHandler`.

**Low-level modules** contain implementation details and infrastructure concerns. They handle how things are done. Examples include `DatabaseService`, `HttpClient`, `FileSystem`.

**Key differences:**
- **High-level**: Business logic, policies, rules → "What"
- **Low-level**: Implementation details, infrastructure → "How"
- **DIP rule**: Both should depend on abstractions, not on each other

**Example:**
```dart
// High-level module - business logic
class OrderService {
  final OrderRepository _repository; // Depends on abstraction
  
  OrderService(this._repository);
  
  Future<void> processOrder(Order order) async {
    // Business logic: what to do
    await _repository.save(order);
    // More business logic...
  }
}

// Abstraction
abstract class OrderRepository {
  Future<void> save(Order order);
}

// Low-level module - implementation details
class DatabaseOrderRepository implements OrderRepository {
  final DatabaseService _db; // Infrastructure concern
  
  DatabaseOrderRepository(this._db);
  
  @override
  Future<void> save(Order order) async {
    // Implementation: how to do it
    await _db.execute('INSERT INTO orders ...');
  }
}
```

---

### Question 3: Why is DIP important in software design?

**Answer:**
DIP is crucial because it:

1. **Reduces coupling**: High-level code is decoupled from low-level implementations
2. **Enables testing**: Can easily mock dependencies for unit testing
3. **Increases flexibility**: Can swap implementations without changing high-level code
4. **Supports OCP**: Easy to extend with new implementations
5. **Improves maintainability**: Changes to implementations don't affect business logic
6. **Enables parallel development**: Teams can work on different layers independently

**Example showing the benefits:**
```dart
// ❌ Without DIP - tightly coupled
class UserService {
  final DatabaseService _db = DatabaseService();
  
  void saveUser(User user) {
    _db.save('users', user.toJson());
  }
}

// Problems:
// - Can't test without real database
// - Can't swap to different storage
// - Changes to DatabaseService affect UserService

// ✅ With DIP - loosely coupled
abstract class UserRepository {
  Future<void> saveUser(User user);
}

class UserService {
  final UserRepository _repository;
  
  UserService(this._repository);
  
  Future<void> saveUser(User user) async {
    await _repository.saveUser(user);
  }
}

// Benefits:
// - Can test with mock repository
// - Can swap implementations easily
// - Changes to implementations don't affect UserService
```

---

## Dependency Inversion Through Abstractions

### Question 4: How do you create good abstractions for DIP?

**Answer:**
Good abstractions for DIP should:

1. **Be at the right level**: Not too high (too abstract), not too low (too specific)
2. **Define clear contracts**: What methods are needed, not how they're implemented
3. **Be focused**: Each abstraction should have a single, clear purpose
4. **Be stable**: Abstractions shouldn't change frequently
5. **Hide implementation details**: Clients shouldn't know about implementation specifics

**Example:**
```dart
// ❌ Too low-level - exposes implementation details
abstract class DatabaseOperations {
  void executeQuery(String sql);
  void executeUpdate(String sql);
  void beginTransaction();
  void commit();
}

// ❌ Too high-level - too abstract
abstract class DataOperations {
  void doSomething();
}

// ✅ Good abstraction - right level
abstract class UserRepository {
  Future<User?> findById(int id);
  Future<List<User>> findAll();
  Future<void> save(User user);
  Future<void> delete(int id);
}

// Implementation details are hidden
class DatabaseUserRepository implements UserRepository {
  final DatabaseService _db;
  
  DatabaseUserRepository(this._db);
  
  @override
  Future<User?> findById(int id) async {
    // Implementation details hidden
    final result = await _db.query('SELECT * FROM users WHERE id = ?', [id]);
    return result != null ? User.fromJson(result) : null;
  }
  
  // Other methods...
}
```

---

### Question 5: Explain dependency injection and its types.

**Answer:**
Dependency Injection (DI) is a technique to provide dependencies to a class from outside rather than creating them inside. It's used to implement DIP.

**Types of Dependency Injection:**

1. **Constructor Injection**: Dependencies provided through constructor
   ```dart
   class UserService {
     final UserRepository _repository;
     
     UserService(this._repository); // Constructor injection
   }
   ```

2. **Setter Injection**: Dependencies provided through setter methods
   ```dart
   class UserService {
     UserRepository? _repository;
     
     void setRepository(UserRepository repo) { // Setter injection
       _repository = repo;
     }
   }
   ```

3. **Interface Injection**: Dependencies provided through an interface
   ```dart
   abstract class ServiceContainer {
     UserRepository getUserRepository();
   }
   
   class UserService {
     final ServiceContainer _container;
     
     UserService(this._container);
     
     void saveUser(User user) {
       final repo = _container.getUserRepository(); // Interface injection
       repo.saveUser(user);
     }
   }
   ```

**Constructor injection is generally preferred** because:
- Dependencies are explicit and required
- Class cannot be instantiated without dependencies
- Dependencies can be final (immutable)
- Easy to test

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

**Answer:**
Here's the refactored solution following DIP:

```dart
// ✅ Abstractions
abstract class OrderRepository {
  Future<void> save(Order order);
}

abstract class NotificationService {
  Future<void> send(String to, String message);
}

abstract class PaymentService {
  Future<void> processPayment(double amount);
}

// High-level module depends on abstractions
class OrderService {
  final OrderRepository _repository;
  final NotificationService _notification;
  final PaymentService _payment;
  
  OrderService(
    this._repository,
    this._notification,
    this._payment,
  );
  
  Future<void> processOrder(Order order) async {
    await _repository.save(order);
    await _notification.send(order.customerEmail, 'Order confirmed');
    await _payment.processPayment(order.total);
  }
}

// Low-level implementations
class DatabaseOrderRepository implements OrderRepository {
  final DatabaseService _db;
  
  DatabaseOrderRepository(this._db);
  
  @override
  Future<void> save(Order order) async {
    await _db.save('orders', order.toJson());
  }
}

class EmailNotificationService implements NotificationService {
  final EmailService _email;
  
  EmailNotificationService(this._email);
  
  @override
  Future<void> send(String to, String message) async {
    await _email.send(to, message);
  }
}

class StripePaymentService implements PaymentService {
  final PaymentGateway _gateway;
  
  StripePaymentService(this._gateway);
  
  @override
  Future<void> processPayment(double amount) async {
    await _gateway.charge(amount);
  }
}

// Usage
void main() {
  final dbService = DatabaseService();
  final emailService = EmailService();
  final paymentGateway = PaymentGateway();
  
  final orderService = OrderService(
    DatabaseOrderRepository(dbService),
    EmailNotificationService(emailService),
    StripePaymentService(paymentGateway),
  );
  
  // Can easily swap implementations
  // final orderService = OrderService(
  //   ApiOrderRepository(apiService),
  //   SmsNotificationService(smsService),
  //   PayPalPaymentService(paypalGateway),
  // );
}
```

---

## DIP in Flutter/Dart

### Question 7: How would you apply DIP to Flutter state management?

**Answer:**
Apply DIP to Flutter state management by creating abstractions for data storage and operations:

```dart
// ✅ Abstractions
abstract class UserStorage {
  Future<void> saveUser(User user);
  Future<User?> getUser();
}

abstract class UserRepository {
  Future<User?> fetchUser(int id);
  Future<void> saveUser(User user);
}

// ViewModel depends on abstractions
class UserViewModel extends ChangeNotifier {
  final UserRepository _repository;
  final UserStorage _storage;
  
  User? _user;
  bool _isLoading = false;
  
  UserViewModel(this._repository, this._storage);
  
  bool get isLoading => _isLoading;
  User? get user => _user;
  
  Future<void> loadUser(int id) async {
    _isLoading = true;
    notifyListeners();
    
    try {
      _user = await _repository.fetchUser(id);
      if (_user != null) {
        await _storage.saveUser(_user!);
      }
    } catch (e) {
      // Handle error
    } finally {
      _isLoading = false;
      notifyListeners();
    }
  }
}

// Implementations
class ApiUserRepository implements UserRepository {
  final ApiClient _client;
  
  ApiUserRepository(this._client);
  
  @override
  Future<User?> fetchUser(int id) async {
    final response = await _client.get('/users/$id');
    return User.fromJson(response.data);
  }
  
  @override
  Future<void> saveUser(User user) async {
    await _client.post('/users', user.toJson());
  }
}

class SharedPreferencesUserStorage implements UserStorage {
  final SharedPreferences _prefs;
  
  SharedPreferencesUserStorage(this._prefs);
  
  @override
  Future<void> saveUser(User user) async {
    await _prefs.setString('user', jsonEncode(user.toJson()));
  }
  
  @override
  Future<User?> getUser() async {
    final json = _prefs.getString('user');
    return json != null ? User.fromJson(jsonDecode(json)) : null;
  }
}

// Usage in Flutter
class UserScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ChangeNotifierProvider(
      create: (_) {
        final apiClient = HttpClient(http.Client());
        final repository = ApiUserRepository(apiClient);
        final prefs = await SharedPreferences.getInstance();
        final storage = SharedPreferencesUserStorage(prefs);
        return UserViewModel(repository, storage);
      },
      child: Consumer<UserViewModel>(
        builder: (context, viewModel, _) {
          if (viewModel.isLoading) {
            return CircularProgressIndicator();
          }
          return Text(viewModel.user?.name ?? 'No user');
        },
      ),
    );
  }
}
```

---

### Question 8: How does DIP relate to testing?

**Answer:**
DIP makes testing much easier by allowing you to inject mock dependencies:

**Benefits for testing:**
1. **Isolated testing**: Test business logic without real infrastructure
2. **Fast tests**: No need for real databases, networks, or file systems
3. **Predictable tests**: Mock behavior is controlled and predictable
4. **Easy mocking**: Simple to create mock implementations

**Example:**
```dart
// Production code with DIP
class UserService {
  final UserRepository _repository;
  
  UserService(this._repository);
  
  Future<User?> getUser(int id) async {
    return await _repository.getUser(id);
  }
}

// Mock for testing
class MockUserRepository implements UserRepository {
  User? _user;
  
  @override
  Future<User?> getUser(int id) async {
    return _user;
  }
  
  void setUser(User user) {
    _user = user;
  }
}

// Test
void testUserService() {
  final mockRepo = MockUserRepository();
  final service = UserService(mockRepo);
  
  // Test without real database
  final testUser = User(id: 1, name: 'Test User');
  mockRepo.setUser(testUser);
  
  final result = await service.getUser(1);
  
  expect(result, equals(testUser));
}
```

---

### Question 9: What are common mistakes when applying DIP?

**Answer:**
Common mistakes include:

1. **Creating abstractions too early**: Don't create interfaces before knowing what you need
2. **Over-abstraction**: Don't create abstractions for simple cases
3. **Violating DIP with factories**: Factories should also depend on abstractions
4. **Wrong abstraction level**: Abstractions too high or too low
5. **Not using dependency injection**: Creating dependencies internally instead of injecting

**Examples:**

**Creating abstractions too early:**
```dart
// ❌ Premature abstraction
abstract class IUserService {
  // Created before knowing requirements
}

// ✅ Create when needed
class UserService {
  // Start concrete, extract interface when needed
}
```

**Over-abstraction:**
```dart
// ❌ Over-abstraction for simple case
abstract class IStringFormatter {
  String format(String input);
}

class SimpleFormatter implements IStringFormatter {
  @override
  String format(String input) => input.toUpperCase();
}

// ✅ Simple case doesn't need abstraction
class StringFormatter {
  String format(String input) => input.toUpperCase();
}
```

**Violating DIP with factories:**
```dart
// ❌ Factory depends on concretion
class RepositoryFactory {
  UserRepository create() {
    return DatabaseUserRepository(DatabaseService()); // Depends on concrete
  }
}

// ✅ Factory depends on abstraction
abstract class RepositoryFactory {
  UserRepository create();
}

class DatabaseRepositoryFactory implements RepositoryFactory {
  final DatabaseService _db;
  
  DatabaseRepositoryFactory(this._db);
  
  @override
  UserRepository create() {
    return DatabaseUserRepository(_db);
  }
}
```

---

### Question 10: How does DIP work with other SOLID principles?

**Answer:**
DIP works closely with other SOLID principles:

**DIP and SRP:**
- DIP helps separate concerns by creating focused abstractions
- Each abstraction can represent a single responsibility

**DIP and OCP:**
- DIP enables OCP by allowing new implementations without modifying high-level code
- Can extend system by adding new implementations of abstractions

**DIP and LSP:**
- DIP ensures subclasses can substitute base classes through abstractions
- Abstractions define contracts that implementations must honor

**DIP and ISP:**
- DIP uses interfaces, and ISP ensures those interfaces are focused
- Small, focused interfaces make dependency injection more effective

**Example showing the relationship:**
```dart
// DIP: Depends on abstraction
abstract class UserRepository { // ISP: Focused interface
  Future<User?> getUser(int id); // SRP: Single responsibility
  Future<void> saveUser(User user);
}

class UserService {
  final UserRepository _repository; // DIP: Depends on abstraction
  
  UserService(this._repository);
  
  Future<User?> getUser(int id) async {
    return await _repository.getUser(id); // OCP: Can extend with new implementations
  }
}

// LSP: Can substitute implementations
class DatabaseUserRepository implements UserRepository {
  // Implementation
}

class ApiUserRepository implements UserRepository {
  // Different implementation, but substitutable
}
```

All SOLID principles work together to create maintainable, flexible, and testable code.

