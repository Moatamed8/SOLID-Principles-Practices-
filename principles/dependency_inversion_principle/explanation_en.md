# Dependency Inversion Principle (DIP)

## Understanding DIP Fundamentals

The Dependency Inversion Principle (DIP) is the fifth and final of the five SOLID principles. It states that:

> **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
> 
> **Abstractions should not depend on details. Details should depend on abstractions.**

In simpler terms, your code should depend on interfaces (abstractions) rather than concrete implementations. This makes your code more flexible, testable, and maintainable.

### Why DIP Matters

When DIP is violated:
- **Tight coupling**: High-level code is tightly coupled to low-level implementations
- **Hard to test**: Difficult to mock dependencies for testing
- **Hard to change**: Changing implementations requires modifying high-level code
- **Violates OCP**: Hard to extend without modifying existing code
- **Rigid design**: System becomes inflexible and hard to evolve

When DIP is followed:
- **Loose coupling**: High-level code depends on abstractions, not implementations
- **Easy to test**: Can easily mock dependencies
- **Easy to change**: Can swap implementations without changing high-level code
- **Supports OCP**: Easy to extend with new implementations
- **Flexible design**: System can evolve and adapt easily

### The Core Concept

Think of DIP like a power outlet:
- **Bad design**: Your device directly depends on a specific power source (e.g., "I need 110V AC from wall outlet X")
- **Good design**: Your device depends on an abstraction (e.g., "I need power that matches this plug interface")

Similarly, in code:
- **Bad**: High-level module directly uses `DatabaseService`
- **Good**: High-level module uses `IDataRepository` interface, and `DatabaseService` implements it

### Real-World Flutter Example

Consider a Flutter app that saves user data. Without DIP:

```dart
// ❌ BAD: Violates DIP - high-level depends on low-level
class UserService {
  // Directly depends on concrete implementation
  final DatabaseService _database = DatabaseService();
  
  void saveUser(User user) {
    // High-level module depends on low-level implementation
    _database.save('users', user.toJson());
  }
  
  User? getUser(int id) {
    final data = _database.query('users', where: 'id = $id');
    return data != null ? User.fromJson(data) : null;
  }
}

class DatabaseService {
  void save(String table, Map<String, dynamic> data) {
    // Low-level database operations
  }
  
  Map<String, dynamic>? query(String table, {String? where}) {
    // Low-level database operations
  }
}
```

Problems:
- `UserService` is tightly coupled to `DatabaseService`
- Can't test `UserService` without a real database
- Can't easily switch to a different storage mechanism
- Hard to mock for testing

With DIP, we invert the dependency:

```dart
// ✅ GOOD: Follows DIP - depends on abstraction
// Abstraction (interface)
abstract class UserRepository {
  Future<void> saveUser(User user);
  Future<User?> getUser(int id);
}

// High-level module depends on abstraction
class UserService {
  final UserRepository _repository; // Depends on abstraction, not implementation
  
  UserService(this._repository); // Dependency injection
  
  Future<void> saveUser(User user) async {
    await _repository.saveUser(user);
    // High-level logic here
  }
  
  Future<User?> getUser(int id) async {
    return await _repository.getUser(id);
  }
}

// Low-level module implements abstraction
class DatabaseUserRepository implements UserRepository {
  final DatabaseService _database;
  
  DatabaseUserRepository(this._database);
  
  @override
  Future<void> saveUser(User user) async {
    await _database.save('users', user.toJson());
  }
  
  @override
  Future<User?> getUser(int id) async {
    final data = await _database.query('users', where: 'id = $id');
    return data != null ? User.fromJson(data) : null;
  }
}

// Another implementation - can swap easily
class ApiUserRepository implements UserRepository {
  final ApiService _api;
  
  ApiUserRepository(this._api);
  
  @override
  Future<void> saveUser(User user) async {
    await _api.post('/users', user.toJson());
  }
  
  @override
  Future<User?> getUser(int id) async {
    final data = await _api.get('/users/$id');
    return data != null ? User.fromJson(data) : null;
  }
}

// Usage - can swap implementations easily
void main() {
  // Use database
  final dbService = DatabaseService();
  final dbRepo = DatabaseUserRepository(dbService);
  final userService1 = UserService(dbRepo);
  
  // Use API
  final apiService = ApiService();
  final apiRepo = ApiUserRepository(apiService);
  final userService2 = UserService(apiRepo);
  
  // Both work the same way!
}
```

## High-Level vs Low-Level Modules

Understanding the difference between high-level and low-level modules is crucial for DIP.

### High-Level Modules

**High-level modules** contain business logic and application-specific rules. They define what the application does, not how it does it.

**Characteristics:**
- Contain business rules and policies
- Should be independent of implementation details
- Should depend on abstractions
- Examples: `UserService`, `OrderProcessor`, `PaymentHandler`

### Low-Level Modules

**Low-level modules** contain implementation details and infrastructure concerns. They handle how things are done.

**Characteristics:**
- Contain implementation details
- Handle infrastructure concerns (database, network, file system)
- Should implement abstractions
- Examples: `DatabaseService`, `HttpClient`, `FileSystem`

### The Dependency Problem

Without DIP, high-level modules depend directly on low-level modules:

```dart
// ❌ BAD: High-level depends on low-level
class OrderService {
  // Directly depends on low-level implementation
  final DatabaseService _db = DatabaseService();
  final EmailService _email = EmailService();
  final PaymentGateway _payment = PaymentGateway();
  
  void processOrder(Order order) {
    // High-level business logic
    _db.save('orders', order.toJson()); // Depends on DatabaseService
    _email.send(order.customerEmail, 'Order confirmed'); // Depends on EmailService
    _payment.charge(order.total); // Depends on PaymentGateway
  }
}

// Low-level modules
class DatabaseService { /* ... */ }
class EmailService { /* ... */ }
class PaymentGateway { /* ... */ }
```

**Problems:**
- `OrderService` is tightly coupled to specific implementations
- Can't test without real database, email, and payment services
- Can't swap implementations
- Changes to low-level modules affect high-level modules

### The Solution with DIP

With DIP, both depend on abstractions:

```dart
// ✅ GOOD: Both depend on abstractions
// Abstractions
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
    // High-level business logic
    await _repository.save(order);
    await _notification.send(order.customerEmail, 'Order confirmed');
    await _payment.processPayment(order.total);
  }
}

// Low-level modules implement abstractions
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
```

## Dependency Inversion Through Abstractions

The key to DIP is using abstractions (interfaces) to invert dependencies.

### Creating Abstractions

Abstractions define contracts without implementation details:

```dart
// ✅ Good abstraction
abstract class DataStorage {
  Future<void> save(String key, String value);
  Future<String?> load(String key);
  Future<void> delete(String key);
}

// This abstraction can be implemented in many ways:
class FileStorage implements DataStorage {
  // File system implementation
}

class DatabaseStorage implements DataStorage {
  // Database implementation
}

class MemoryStorage implements DataStorage {
  // In-memory implementation
}

class CloudStorage implements DataStorage {
  // Cloud storage implementation
}
```

### Using Abstractions in High-Level Modules

High-level modules should depend only on abstractions:

```dart
// ✅ High-level module depends on abstraction
class SettingsManager {
  final DataStorage _storage; // Depends on abstraction
  
  SettingsManager(this._storage);
  
  Future<void> saveSetting(String key, String value) async {
    await _storage.save(key, value);
  }
  
  Future<String?> getSetting(String key) async {
    return await _storage.load(key);
  }
  
  // Can work with any DataStorage implementation!
}
```

## Dependency Injection

Dependency Injection (DI) is a technique used to implement DIP. It provides dependencies to a class from the outside rather than creating them inside.

### Types of Dependency Injection

#### 1. Constructor Injection

Dependencies are provided through the constructor:

```dart
// ✅ Constructor injection
class UserService {
  final UserRepository _repository;
  
  UserService(this._repository); // Dependency injected via constructor
  
  Future<void> saveUser(User user) async {
    await _repository.saveUser(user);
  }
}

// Usage
final repository = DatabaseUserRepository(database);
final service = UserService(repository); // Inject dependency
```

#### 2. Setter Injection

Dependencies are provided through setter methods:

```dart
// ✅ Setter injection
class UserService {
  UserRepository? _repository;
  
  void setRepository(UserRepository repository) {
    _repository = repository; // Dependency injected via setter
  }
  
  Future<void> saveUser(User user) async {
    if (_repository == null) {
      throw StateError('Repository not set');
    }
    await _repository!.saveUser(user);
  }
}

// Usage
final service = UserService();
service.setRepository(DatabaseUserRepository(database));
```

#### 3. Interface Injection

Dependencies are provided through an interface:

```dart
// ✅ Interface injection
abstract class ServiceContainer {
  UserRepository getUserRepository();
}

class UserService {
  final ServiceContainer _container;
  
  UserService(this._container);
  
  Future<void> saveUser(User user) async {
    final repository = _container.getUserRepository();
    await repository.saveUser(user);
  }
}
```

### Constructor Injection (Recommended)

Constructor injection is generally preferred because:
- Dependencies are explicit
- Class cannot be instantiated without dependencies
- Immutable dependencies (can be final)
- Easy to test

```dart
// ✅ Recommended: Constructor injection
class OrderService {
  final OrderRepository _repository;
  final PaymentService _payment;
  final NotificationService _notification;
  
  OrderService(
    this._repository,
    this._payment,
    this._notification,
  );
  
  // All dependencies are explicit and required
}
```

## DIP in Flutter/Dart

### Example 1: Data Persistence

```dart
// ❌ BAD: Violates DIP
class UserViewModel extends ChangeNotifier {
  final SharedPreferences _prefs = SharedPreferences.getInstance() as SharedPreferences;
  
  void saveUser(User user) {
    _prefs.setString('user', jsonEncode(user.toJson()));
  }
  
  // Tightly coupled to SharedPreferences
}

// ✅ GOOD: Follows DIP
abstract class UserStorage {
  Future<void> saveUser(User user);
  Future<User?> getUser();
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

class UserViewModel extends ChangeNotifier {
  final UserStorage _storage; // Depends on abstraction
  
  UserViewModel(this._storage);
  
  Future<void> saveUser(User user) async {
    await _storage.saveUser(user);
    notifyListeners();
  }
  
  Future<User?> getUser() async {
    return await _storage.getUser();
  }
}

// Usage
void main() {
  final prefs = await SharedPreferences.getInstance();
  final storage = SharedPreferencesUserStorage(prefs);
  final viewModel = UserViewModel(storage);
  
  // Can easily swap to different storage
  // final storage = DatabaseUserStorage(db);
  // final viewModel = UserViewModel(storage);
}
```

### Example 2: Network Calls

```dart
// ❌ BAD: Violates DIP
class ProductService {
  final http.Client _client = http.Client();
  
  Future<List<Product>> getProducts() async {
    final response = await _client.get(Uri.parse('https://api.example.com/products'));
    return parseProducts(response.body);
  }
  
  // Tightly coupled to http.Client
}

// ✅ GOOD: Follows DIP
abstract class ApiClient {
  Future<Response> get(String url);
  Future<Response> post(String url, Map<String, dynamic> data);
}

class HttpClient implements ApiClient {
  final http.Client _client;
  
  HttpClient(this._client);
  
  @override
  Future<Response> get(String url) async {
    final httpResponse = await _client.get(Uri.parse(url));
    return Response(httpResponse.body, httpResponse.statusCode);
  }
  
  @override
  Future<Response> post(String url, Map<String, dynamic> data) async {
    final httpResponse = await _client.post(
      Uri.parse(url),
      body: jsonEncode(data),
    );
    return Response(httpResponse.body, httpResponse.statusCode);
  }
}

class ProductService {
  final ApiClient _client; // Depends on abstraction
  
  ProductService(this._client);
  
  Future<List<Product>> getProducts() async {
    final response = await _client.get('https://api.example.com/products');
    return parseProducts(response.body);
  }
}

// Usage
void main() {
  final httpClient = HttpClient(http.Client());
  final productService = ProductService(httpClient);
  
  // Can easily swap to mock for testing
  // final mockClient = MockApiClient();
  // final productService = ProductService(mockClient);
}
```

### Example 3: State Management

```dart
// ❌ BAD: Violates DIP
class CounterBloc {
  int _count = 0;
  
  void increment() {
    _count++;
    // Directly saves to SharedPreferences
    SharedPreferences.getInstance().then((prefs) {
      prefs.setInt('count', _count);
    });
  }
  
  // Tightly coupled to SharedPreferences
}

// ✅ GOOD: Follows DIP
abstract class CounterStorage {
  Future<void> save(int count);
  Future<int> load();
}

class SharedPreferencesCounterStorage implements CounterStorage {
  final SharedPreferences _prefs;
  
  SharedPreferencesCounterStorage(this._prefs);
  
  @override
  Future<void> save(int count) async {
    await _prefs.setInt('count', count);
  }
  
  @override
  Future<int> load() async {
    return _prefs.getInt('count') ?? 0;
  }
}

class CounterBloc {
  final CounterStorage _storage; // Depends on abstraction
  int _count = 0;
  
  CounterBloc(this._storage);
  
  Future<void> loadCount() async {
    _count = await _storage.load();
  }
  
  Future<void> increment() async {
    _count++;
    await _storage.save(_count);
  }
  
  int get count => _count;
}
```

### Example 4: Dependency Injection Container

In larger Flutter apps, you might use a DI container:

```dart
// Simple DI container
class ServiceLocator {
  static final ServiceLocator _instance = ServiceLocator._internal();
  factory ServiceLocator() => _instance;
  ServiceLocator._internal();
  
  final Map<Type, dynamic> _services = {};
  
  void register<T>(T service) {
    _services[T] = service;
  }
  
  T get<T>() {
    final service = _services[T];
    if (service == null) {
      throw Exception('Service $T not registered');
    }
    return service as T;
  }
}

// Setup
void setupDependencies() {
  final locator = ServiceLocator();
  
  // Register abstractions with implementations
  locator.register<ApiClient>(HttpClient(http.Client()));
  locator.register<UserRepository>(DatabaseUserRepository(DatabaseService()));
  locator.register<UserService>(UserService(locator.get<UserRepository>()));
}

// Usage
void main() {
  setupDependencies();
  final userService = ServiceLocator().get<UserService>();
  // All dependencies are automatically injected
}
```

## Best Practices

### 1. Depend on Abstractions, Not Concretions

Always depend on interfaces or abstract classes, not concrete classes:

```dart
// ❌ Bad: Depends on concretion
class UserService {
  final DatabaseService _db; // Depends on concrete class
}

// ✅ Good: Depends on abstraction
class UserService {
  final UserRepository _repository; // Depends on interface
}
```

### 2. Use Dependency Injection

Inject dependencies rather than creating them:

```dart
// ❌ Bad: Creates dependency
class UserService {
  final DatabaseService _db = DatabaseService(); // Creates internally
}

// ✅ Good: Injects dependency
class UserService {
  final UserRepository _repository;
  
  UserService(this._repository); // Injected from outside
}
```

### 3. Create Abstractions at the Right Level

Abstractions should be at the right level of abstraction:

```dart
// ❌ Too low-level
abstract class DatabaseOperations {
  void executeQuery(String sql);
  void executeUpdate(String sql);
}

// ✅ Better abstraction
abstract class UserRepository {
  Future<User?> findById(int id);
  Future<void> save(User user);
}
```

### 4. Use Factory Pattern When Needed

Use factories to create implementations:

```dart
abstract class RepositoryFactory {
  UserRepository createUserRepository();
  OrderRepository createOrderRepository();
}

class DatabaseRepositoryFactory implements RepositoryFactory {
  final DatabaseService _db;
  
  DatabaseRepositoryFactory(this._db);
  
  @override
  UserRepository createUserRepository() {
    return DatabaseUserRepository(_db);
  }
  
  @override
  OrderRepository createOrderRepository() {
    return DatabaseOrderRepository(_db);
  }
}
```

### 5. Test with Mocks

Use mocks for testing:

```dart
class MockUserRepository implements UserRepository {
  User? _user;
  
  @override
  Future<void> saveUser(User user) async {
    _user = user;
  }
  
  @override
  Future<User?> getUser(int id) async {
    return _user;
  }
}

// Test
void testUserService() {
  final mockRepo = MockUserRepository();
  final service = UserService(mockRepo);
  
  // Test without real database
  service.saveUser(User(id: 1, name: 'Test'));
  // Verify behavior
}
```

## Common Mistakes

### 1. Creating Abstractions Too Early

Don't create abstractions before you know what you need:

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

### 2. Over-Abstracting

Don't create abstractions for simple cases:

```dart
// ❌ Over-abstraction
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

### 3. Violating DIP with Factories

Factories should also depend on abstractions:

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

## Summary

The Dependency Inversion Principle ensures that:
- **High-level modules are independent**: They don't depend on low-level implementations
- **Both depend on abstractions**: Creates flexible, decoupled design
- **Easy to test**: Can mock dependencies easily
- **Easy to change**: Can swap implementations without changing high-level code
- **Supports other SOLID principles**: Works with OCP, ISP, and LSP

Key takeaways:
- **Depend on abstractions**, not concrete implementations
- **Use dependency injection** to provide dependencies
- **Create abstractions at the right level** - not too high, not too low
- **High-level modules define what**, low-level modules define how
- **Both depend on abstractions**, inverting the traditional dependency direction

Remember: **Depend on abstractions, not concretions.**

