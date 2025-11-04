# مبدأ انعكاس التبعية (Dependency Inversion Principle)

## فهم أساسيات DIP

مبدأ انعكاس التبعية (DIP) هو خامس وآخر مبدأ من مبادئ SOLID الخمسة. المبدأ يقول:

> **الـ modules عالية المستوى مش لازم تعتمد على الـ modules منخفضة المستوى. الاتنين لازم يعتمدوا على التجريدات.**
> 
> **التجريدات مش لازم تعتمد على التفاصيل. التفاصيل لازم تعتمد على التجريدات.**

بكلمات أبسط، الكود بتاعك لازم يعتمد على interfaces (تجريدات) بدلاً من التطبيقات الملموسة. ده بيعمل الكود مرن أكتر، قابل للاختبار، وسهل الصيانة.

### ليه DIP مهم؟

لما DIP يتنتهك:
- **اقتران قوي**: الكود عالي المستوى مربوط بقوة بتطبيقات منخفضة المستوى
- **صعب الاختبار**: صعب تعمل mock للتبعيات للاختبار
- **صعب التغيير**: تغيير التطبيقات محتاج تعديل الكود عالي المستوى
- **بيخالف OCP**: صعب التوسع من غير تعديل الكود الموجود
- **تصميم صلب**: النظام بيفضل غير مرن وصعب التطوير

لما DIP يتبع:
- **اقتران ضعيف**: الكود عالي المستوى معتمد على تجريدات، مش تطبيقات
- **سهل الاختبار**: تقدر تعمل mock بسهولة
- **سهل التغيير**: تقدر تبدل التطبيقات من غير تعديل الكود عالي المستوى
- **يدعم OCP**: سهل التوسع بتطبيقات جديدة
- **تصميم مرن**: النظام يقدر يتطور ويتكيف بسهولة

### الفكرة الأساسية

فكر في DIP زي مخرج الكهرباء:
- **تصميم سيء**: الجهاز بتاعك معتمد مباشرة على مصدر طاقة محدد (مثلاً "أنا محتاج 110V AC من مخرج X")
- **تصميم كويس**: الجهاز بتاعك معتمد على تجريد (مثلاً "أنا محتاج طاقة بتطابق واجهة القابس دي")

بالظبط نفس الحاجة في الكود:
- **سيء**: الـ module عالي المستوى بيستخدم مباشرة `DatabaseService`
- **كويس**: الـ module عالي المستوى بيستخدم interface `IDataRepository`، و `DatabaseService` ب ينفذه

### مثال واقعي من Flutter

تخيل عندك تطبيق Flutter بيحفظ بيانات المستخدم. من غير DIP:

```dart
// ❌ سيء: بيخالف DIP - عالي المستوى معتمد على منخفض المستوى
class UserService {
  // معتمد مباشرة على تطبيق ملموس
  final DatabaseService _database = DatabaseService();
  
  void saveUser(User user) {
    // الـ module عالي المستوى معتمد على تطبيق منخفض المستوى
    _database.save('users', user.toJson());
  }
  
  User? getUser(int id) {
    final data = _database.query('users', where: 'id = $id');
    return data != null ? User.fromJson(data) : null;
  }
}

class DatabaseService {
  void save(String table, Map<String, dynamic> data) {
    // عمليات قاعدة البيانات منخفضة المستوى
  }
  
  Map<String, dynamic>? query(String table, {String? where}) {
    // عمليات قاعدة البيانات منخفضة المستوى
  }
}
```

المشاكل:
- `UserService` مربوط بقوة بـ `DatabaseService`
- مش ممكن تختبر `UserService` من غير قاعدة بيانات حقيقية
- مش ممكن تبدل بسهولة لآلية تخزين مختلفة
- صعب تعمل mock للاختبار

مع DIP، بنعكس التبعية:

```dart
// ✅ كويس: ب يتبع DIP - معتمد على تجريد
// التجريد (interface)
abstract class UserRepository {
  Future<void> saveUser(User user);
  Future<User?> getUser(int id);
}

// الـ module عالي المستوى معتمد على التجريد
class UserService {
  final UserRepository _repository; // معتمد على تجريد، مش تطبيق
  
  UserService(this._repository); // حقن التبعية
  
  Future<void> saveUser(User user) async {
    await _repository.saveUser(user);
    // المنطق عالي المستوى هنا
  }
  
  Future<User?> getUser(int id) async {
    return await _repository.getUser(id);
  }
}

// الـ module منخفض المستوى ب ينفذ التجريد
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

// تطبيق تاني - ممكن تبدله بسهولة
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

// الاستخدام - ممكن تبدل التطبيقات بسهولة
void main() {
  // استخدم قاعدة البيانات
  final dbService = DatabaseService();
  final dbRepo = DatabaseUserRepository(dbService);
  final userService1 = UserService(dbRepo);
  
  // استخدم API
  final apiService = ApiService();
  final apiRepo = ApiUserRepository(apiService);
  final userService2 = UserService(apiRepo);
  
  // الاتنين شغالين بنفس الطريقة!
}
```

## الـ Modules عالية المستوى مقابل منخفضة المستوى

فهم الفرق بين الـ modules عالية ومنخفضة المستوى مهم جداً لـ DIP.

### الـ Modules عالية المستوى

**الـ modules عالية المستوى** فيها منطق الأعمال وقواعد التطبيق المحددة. بيعرّفوا إيه اللي التطبيق بيعمله، مش إزاي بيعمله.

**الخصائص:**
- فيها قواعد الأعمال والسياسات
- لازم تكون مستقلة عن تفاصيل التطبيق
- لازم تعتمد على تجريدات
- أمثلة: `UserService`، `OrderProcessor`، `PaymentHandler`

### الـ Modules منخفضة المستوى

**الـ modules منخفضة المستوى** فيها تفاصيل التطبيق ومخاوف البنية التحتية. بتتعامل مع إزاي الحاجات بتتعمل.

**الخصائص:**
- فيها تفاصيل التطبيق
- بتتعامل مع مخاوف البنية التحتية (قاعدة البيانات، الشبكة، نظام الملفات)
- لازم تنفذ تجريدات
- أمثلة: `DatabaseService`، `HttpClient`， `FileSystem`

### مشكلة التبعية

من غير DIP، الـ modules عالية المستوى معتمدة مباشرة على modules منخفضة المستوى:

```dart
// ❌ سيء: عالي المستوى معتمد على منخفض المستوى
class OrderService {
  // معتمد مباشرة على تطبيق منخفض المستوى
  final DatabaseService _db = DatabaseService();
  final EmailService _email = EmailService();
  final PaymentGateway _payment = PaymentGateway();
  
  void processOrder(Order order) {
    // منطق الأعمال عالي المستوى
    _db.save('orders', order.toJson()); // معتمد على DatabaseService
    _email.send(order.customerEmail, 'Order confirmed'); // معتمد على EmailService
    _payment.charge(order.total); // معتمد على PaymentGateway
  }
}

// الـ modules منخفضة المستوى
class DatabaseService { /* ... */ }
class EmailService { /* ... */ }
class PaymentGateway { /* ... */ }
```

**المشاكل:**
- `OrderService` مربوط بقوة بتطبيقات محددة
- مش ممكن تختبر من غير قاعدة بيانات حقيقية، إيميل، وخدمة دفع
- مش ممكن تبدل التطبيقات
- التغييرات في الـ modules منخفضة المستوى بتاثر على عالية المستوى

### الحل مع DIP

مع DIP، الاتنين معتمدين على تجريدات:

```dart
// ✅ كويس: الاتنين معتمدين على تجريدات
// التجريدات
abstract class OrderRepository {
  Future<void> save(Order order);
}

abstract class NotificationService {
  Future<void> send(String to, String message);
}

abstract class PaymentService {
  Future<void> processPayment(double amount);
}

// الـ module عالي المستوى معتمد على تجريدات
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
    // منطق الأعمال عالي المستوى
    await _repository.save(order);
    await _notification.send(order.customerEmail, 'Order confirmed');
    await _payment.processPayment(order.total);
  }
}

// الـ modules منخفضة المستوى بتنفذ التجريدات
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

## انعكاس التبعية من خلال التجريدات

المفتاح لـ DIP هو استخدام التجريدات (interfaces) لعكس التبعيات.

### إنشاء التجريدات

التجريدات بتحدد العقود بدون تفاصيل التطبيق:

```dart
// ✅ تجريد كويس
abstract class DataStorage {
  Future<void> save(String key, String value);
  Future<String?> load(String key);
  Future<void> delete(String key);
}

// التجريد ده ممكن يتنفذ بطرق كتير:
class FileStorage implements DataStorage {
  // تطبيق نظام الملفات
}

class DatabaseStorage implements DataStorage {
  // تطبيق قاعدة البيانات
}

class MemoryStorage implements DataStorage {
  // تطبيق الذاكرة
}

class CloudStorage implements DataStorage {
  // تطبيق التخزين السحابي
}
```

### استخدام التجريدات في الـ Modules عالية المستوى

الـ modules عالية المستوى لازم تعتمد بس على تجريدات:

```dart
// ✅ الـ module عالي المستوى معتمد على تجريد
class SettingsManager {
  final DataStorage _storage; // معتمد على تجريد
  
  SettingsManager(this._storage);
  
  Future<void> saveSetting(String key, String value) async {
    await _storage.save(key, value);
  }
  
  Future<String?> getSetting(String key) async {
    return await _storage.load(key);
  }
  
  // يقدر يشتغل مع أي تطبيق DataStorage!
}
```

## حقن التبعية (Dependency Injection)

حقن التبعية (DI) هو تقنية بتستخدم لتطبيق DIP. بيديل التبعيات لـ class من بره بدلاً من إنشائها جواه.

### أنواع حقن التبعية

#### 1. حقن الـ Constructor

التبعيات ب تتديل من خلال الـ constructor:

```dart
// ✅ حقن الـ constructor
class UserService {
  final UserRepository _repository;
  
  UserService(this._repository); // التبعية اتحقنت من خلال الـ constructor
  
  Future<void> saveUser(User user) async {
    await _repository.saveUser(user);
  }
}

// الاستخدام
final repository = DatabaseUserRepository(database);
final service = UserService(repository); // حقن التبعية
```

#### 2. حقن الـ Setter

التبعيات ب تتديل من خلال الـ setter methods:

```dart
// ✅ حقن الـ setter
class UserService {
  UserRepository? _repository;
  
  void setRepository(UserRepository repository) {
    _repository = repository; // التبعية اتحقنت من خلال الـ setter
  }
  
  Future<void> saveUser(User user) async {
    if (_repository == null) {
      throw StateError('Repository not set');
    }
    await _repository!.saveUser(user);
  }
}

// الاستخدام
final service = UserService();
service.setRepository(DatabaseUserRepository(database));
```

#### 3. حقن الـ Interface

التبعيات ب تتديل من خلال interface:

```dart
// ✅ حقن الـ interface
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

### حقن الـ Constructor (مُوصى به)

حقن الـ constructor عموماً مفضّل لأن:
- التبعيات واضحة
- الـ class مش ممكن يتنشأ من غير التبعيات
- التبعيات غير قابلة للتغيير (ممكن تكون final)
- سهل الاختبار

```dart
// ✅ مُوصى به: حقن الـ constructor
class OrderService {
  final OrderRepository _repository;
  final PaymentService _payment;
  final NotificationService _notification;
  
  OrderService(
    this._repository,
    this._payment,
    this._notification,
  );
  
  // كل التبعيات واضحة ومطلوبة
}
```

## DIP في Flutter/Dart

### مثال 1: استمرارية البيانات

```dart
// ❌ سيء: بيخالف DIP
class UserViewModel extends ChangeNotifier {
  final SharedPreferences _prefs = SharedPreferences.getInstance() as SharedPreferences;
  
  void saveUser(User user) {
    _prefs.setString('user', jsonEncode(user.toJson()));
  }
  
  // مربوط بقوة بـ SharedPreferences
}

// ✅ كويس: ب يتبع DIP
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
  final UserStorage _storage; // معتمد على تجريد
  
  UserViewModel(this._storage);
  
  Future<void> saveUser(User user) async {
    await _storage.saveUser(user);
    notifyListeners();
  }
  
  Future<User?> getUser() async {
    return await _storage.getUser();
  }
}

// الاستخدام
void main() {
  final prefs = await SharedPreferences.getInstance();
  final storage = SharedPreferencesUserStorage(prefs);
  final viewModel = UserViewModel(storage);
  
  // سهل تبدل لتخزين مختلف
  // final storage = DatabaseUserStorage(db);
  // final viewModel = UserViewModel(storage);
}
```

### مثال 2: استدعاءات الشبكة

```dart
// ❌ سيء: بيخالف DIP
class ProductService {
  final http.Client _client = http.Client();
  
  Future<List<Product>> getProducts() async {
    final response = await _client.get(Uri.parse('https://api.example.com/products'));
    return parseProducts(response.body);
  }
  
  // مربوط بقوة بـ http.Client
}

// ✅ كويس: ب يتبع DIP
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
  final ApiClient _client; // معتمد على تجريد
  
  ProductService(this._client);
  
  Future<List<Product>> getProducts() async {
    final response = await _client.get('https://api.example.com/products');
    return parseProducts(response.body);
  }
}

// الاستخدام
void main() {
  final httpClient = HttpClient(http.Client());
  final productService = ProductService(httpClient);
  
  // سهل تبدل لـ mock للاختبار
  // final mockClient = MockApiClient();
  // final productService = ProductService(mockClient);
}
```

### مثال 3: إدارة الحالة

```dart
// ❌ سيء: بيخالف DIP
class CounterBloc {
  int _count = 0;
  
  void increment() {
    _count++;
    // بيحفظ مباشرة في SharedPreferences
    SharedPreferences.getInstance().then((prefs) {
      prefs.setInt('count', _count);
    });
  }
  
  // مربوط بقوة بـ SharedPreferences
}

// ✅ كويس: ب يتبع DIP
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
  final CounterStorage _storage; // معتمد على تجريد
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

### مثال 4: حاوية حقن التبعية

في تطبيقات Flutter الأكبر، ممكن تستخدم حاوية DI:

```dart
// حاوية DI بسيطة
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

// الإعداد
void setupDependencies() {
  final locator = ServiceLocator();
  
  // تسجيل التجريدات مع التطبيقات
  locator.register<ApiClient>(HttpClient(http.Client()));
  locator.register<UserRepository>(DatabaseUserRepository(DatabaseService()));
  locator.register<UserService>(UserService(locator.get<UserRepository>()));
}

// الاستخدام
void main() {
  setupDependencies();
  final userService = ServiceLocator().get<UserService>();
  // كل التبعيات ب تتحقن تلقائياً
}
```

## أفضل الممارسات

### 1. اعتمد على التجريدات، مش التطبيقات الملموسة

دائماً اعتمد على interfaces أو abstract classes، مش classes ملموسة:

```dart
// ❌ سيء: معتمد على تطبيق ملموس
class UserService {
  final DatabaseService _db; // معتمد على class ملموس
}

// ✅ كويس: معتمد على تجريد
class UserService {
  final UserRepository _repository; // معتمد على interface
}
```

### 2. استخدم حقن التبعية

احقن التبعيات بدلاً من إنشائها:

```dart
// ❌ سيء: ب يعمل التبعية
class UserService {
  final DatabaseService _db = DatabaseService(); // معمول جواه
}

// ✅ كويس: ب يحقن التبعية
class UserService {
  final UserRepository _repository;
  
  UserService(this._repository); // محقون من بره
}
```

### 3. اعمل التجريدات في المستوى الصحيح

التجريدات لازم تكون في المستوى الصحيح من التجريد:

```dart
// ❌ منخفض المستوى زيادة
abstract class DatabaseOperations {
  void executeQuery(String sql);
  void executeUpdate(String sql);
}

// ✅ تجريد أفضل
abstract class UserRepository {
  Future<User?> findById(int id);
  Future<void> save(User user);
}
```

### 4. استخدم Factory Pattern لما تحتاجه

استخدم الـ factories لإنشاء التطبيقات:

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

### 5. اختبر بالـ Mocks

استخدم الـ mocks للاختبار:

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

// الاختبار
void testUserService() {
  final mockRepo = MockUserRepository();
  final service = UserService(mockRepo);
  
  // اختبار من غير قاعدة بيانات حقيقية
  service.saveUser(User(id: 1, name: 'Test'));
  // التحقق من السلوك
}
```

## الأخطاء الشائعة

### 1. إنشاء التجريدات باكر زيادة

ما تعملش تجريدات قبل ما تعرف إيه اللي محتاجه:

```dart
// ❌ تجريد مبكر
abstract class IUserService {
  // اتعمل قبل معرفة المتطلبات
}

// ✅ اعمل لما تحتاجه
class UserService {
  // ابدأ ملموس، استخرج interface لما تحتاجه
}
```

### 2. التجريد الزائد

ما تعملش تجريدات للحالات البسيطة:

```dart
// ❌ تجريد زائد
abstract class IStringFormatter {
  String format(String input);
}

class SimpleFormatter implements IStringFormatter {
  @override
  String format(String input) => input.toUpperCase();
}

// ✅ الحالة البسيطة مش محتاجة تجريد
class StringFormatter {
  String format(String input) => input.toUpperCase();
}
```

### 3. انتهاك DIP مع الـ Factories

الـ factories لازم كمان تعتمد على تجريدات:

```dart
// ❌ Factory معتمد على تطبيق ملموس
class RepositoryFactory {
  UserRepository create() {
    return DatabaseUserRepository(DatabaseService()); // معتمد على ملموس
  }
}

// ✅ Factory معتمد على تجريد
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

## الخلاصة

مبدأ انعكاس التبعية ب يضمن:
- **الـ modules عالية المستوى مستقلة**: مش معتمدة على تطبيقات منخفضة المستوى
- **الاتنين معتمدين على تجريدات**: بيعمل تصميم مرن ومفكوك
- **سهل الاختبار**: تقدر تعمل mock للتبعيات بسهولة
- **سهل التغيير**: تقدر تبدل التطبيقات من غير تعديل الكود عالي المستوى
- **يدعم مبادئ SOLID التانية**: بيشتغل مع OCP، ISP، و LSP

النقاط الأساسية:
- **اعتمد على التجريدات**، مش التطبيقات الملموسة
- **استخدم حقن التبعية** لتديل التبعيات
- **اعمل التجريدات في المستوى الصحيح** - مش عالي زيادة، مش منخفض زيادة
- **الـ modules عالية المستوى بيعرّفوا إيه**، منخفضة المستوى بيعرّفوا إزاي
- **الاتنين معتمدين على تجريدات**، بيعكس اتجاه التبعية التقليدي

تذكر: **اعتمد على التجريدات، مش التطبيقات الملموسة.**

