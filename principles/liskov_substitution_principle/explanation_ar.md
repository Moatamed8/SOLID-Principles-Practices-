# مبدأ استبدال لسكوف (Liskov Substitution Principle)

## فهم أساسيات LSP

مبدأ استبدال لسكوف (LSP) هو ثالث مبدأ من مبادئ SOLID الخمسة. تم تقديمه من قبل باربرا لسكوف في 1987 ويقول:

> **الأشياء من الكلاس الأساسي لازم تكون قابلة للاستبدال بأشياء من الكلاسات الفرعية من غير ما تكسر التطبيق.**

بكلمات أبسط، لو عندك كلاس أساسي وكلاس مشتق، لازم تقدر تستخدم الكلاس المشتق في أي مكان بتستخدم فيه الكلاس الأساسي من غير ما يسبب أخطاء أو سلوك غير متوقع.

### ليه LSP مهم؟

لما LSP يتنتهك:
- **سلوك غير متوقع**: الكود اللي بيستخدم الكلاس الأساسي ممكن يفشل لما يستبدله بكلاس فرعي
- **صعب التفكير فيه**: المطورين مش يقدرون يثقوا إن الـ subclasses هتشتغل كما متوقع
- **الاختبار بيفضل صعب**: الاختبارات اللي بتمر للكلاس الأساسي ممكن تفشل للـ subclasses
- **بيكسر تعدد الأشكال**: واحد من الفوائد الأساسية للبرمجة الكائنية بيضيع

لما LSP يتبع:
- **استبدال موثوق**: الـ subclasses ممكن تستخدم في أي مكان الكلاس الأساسي متوقع
- **سلوك متوقع**: الكود بيسلك بشكل متسق بغض النظر عن إيه الـ subclass المستخدم
- **سهولة الاختبار**: الاختبارات للكلاس الأساسي تشتغل لكل الـ subclasses
- **تعدد أشكال حقيقي**: الأشياء ممكن تتتبادل بأمان

### الفكرة الأساسية

فكر في LSP زي عقد في العالم الحقيقي:
- **الكلاس الأساسي بيعرّف عقد**: "أنا أقدر أعمل X"
- **الـ subclasses لازم تحترم العقد**: "أنا كمان أقدر أعمل X (وممكن أكتر)"
- **الـ subclasses مش ممكن تضعف العقد**: مش ممكن تعمل أقل من اللي الكلاس الأساسي بيعده

### مثال واقعي من Flutter

تخيل عندك تطبيق Flutter بيشتغل مع أنواع مختلفة من الملفات. من غير LSP:

```dart
// ❌ سيء: بيخالف LSP - الـ subclasses مش بتحترم العقد
abstract class File {
  void read() {
    // التطبيق الأساسي
  }
  
  void write(String data) {
    // التطبيق الأساسي
  }
}

class ReadOnlyFile extends File {
  @override
  void read() {
    // كويس - يقدر يقرأ
  }
  
  @override
  void write(String data) {
    throw UnsupportedOperationException('Read-only files cannot be written');
    // ❌ بيخالف LSP: الكلاس الأساسي بيسمح بالكتابة، لكن الـ subclass بيعمل throw
  }
}

// ده بيتكسر!
void processFile(File file) {
  file.read(); // كويس
  file.write('data'); // ❌ بيعمل throw للـ ReadOnlyFile!
}
```

المشكلة: الكود اللي بيشتغل مع `File` متوقع إنه يقدر يكتب، لكن `ReadOnlyFile` بيكسر التوقع ده.

مع LSP، بنصلح ده:

```dart
// ✅ كويس: ب يتبع LSP - الـ subclasses بتحترم العقد
abstract class ReadableFile {
  void read();
}

abstract class WritableFile extends ReadableFile {
  void write(String data);
}

class RegularFile implements WritableFile {
  @override
  void read() {
    // تطبيق القراءة
  }
  
  @override
  void write(String data) {
    // تطبيق الكتابة
  }
}

class ReadOnlyFile implements ReadableFile {
  @override
  void read() {
    // تطبيق القراءة
  }
  // بدون method الكتابة - ده كويس!
}

// دلوقتي ده شغال صح
void processWritableFile(WritableFile file) {
  file.read(); // كويس
  file.write('data'); // كويس - بس instances من WritableFile
}

void processReadableFile(ReadableFile file) {
  file.read(); // كويس - شغال لكل من RegularFile و ReadOnlyFile
}
```

## متطلبات الاستبدال

عشان الـ subclass يستبدل الكلاس الأساسي بشكل صحيح، لازم يحقق متطلبات كتير:

### 1. توقيعات الـ Methods لازم تكون متوافقة

الـ subclasses مش ممكن تغير توقيعات الـ methods بشكل بيكسر التوافق.

```dart
// ❌ سيء: بيخالف LSP - توقيعات غير متوافقة
abstract class Shape {
  void draw(int x, int y);
}

class Circle extends Shape {
  @override
  void draw(int x, int y, int radius) {
    // ❌ توقيع مختلف - محتاج parameter الـ radius
    // ده بيكسر الكود اللي متوقع Shape.draw(x, y)
  }
}

// ✅ كويس: ب يتبع LSP - توقيعات متوافقة
abstract class Shape {
  void draw(int x, int y);
}

class Circle extends Shape {
  final int radius;
  
  Circle(this.radius);
  
  @override
  void draw(int x, int y) {
    // بيستخدم الـ radius من الـ instance - التوقيع متوافق
    // التطبيق بيستخدم radius من الـ constructor
  }
}
```

### 2. أنواع الإرجاع لازم تكون متغايرة (Covariant)

الـ subclasses ممكن ترجع أنواع أدق (covariant return types).

```dart
// ✅ كويس: أنواع الإرجاع المتغايرة مسموحة
abstract class Animal {
  Animal getOffspring();
}

class Dog extends Animal {
  @override
  Dog getOffspring() {
    // ✅ يقدر يرجع نوع أدق (Dog بدلاً من Animal)
    return Dog();
  }
}

class Cat extends Animal {
  @override
  Cat getOffspring() {
    // ✅ يقدر يرجع نوع أدق (Cat بدلاً من Animal)
    return Cat();
  }
}
```

### 3. الشروط المسبقة (Preconditions) مش ممكن تتقوى

الـ subclasses مش ممكن تضع شروط أشد من الكلاس الأساسي.

```dart
// ❌ سيء: بيقوي الشروط المسبقة
abstract class BankAccount {
  void withdraw(double amount) {
    // الكلاس الأساسي بيسمح بأي مبلغ موجب
    if (amount > 0) {
      // withdraw
    }
  }
}

class SavingsAccount extends BankAccount {
  @override
  void withdraw(double amount) {
    // ❌ بيخالف LSP: محتاج amount >= 100
    // الكلاس الأساسي بيسمح بأي مبلغ موجب، لكن ده بيقوي المتطلب
    if (amount >= 100) {
      // withdraw
    } else {
      throw ArgumentError('Minimum withdrawal is 100');
    }
  }
}

// الكود اللي بيشتغل مع BankAccount ممكن يفشل مع SavingsAccount
void withdrawMoney(BankAccount account, double amount) {
  account.withdraw(50); // ❌ بيفشل للـ SavingsAccount لكن شغال للـ BankAccount
}
```

**الحل:**
```dart
// ✅ كويس: مش بيقوي الشروط المسبقة
abstract class BankAccount {
  void withdraw(double amount) {
    if (amount > 0) {
      // withdraw
    }
  }
}

class SavingsAccount extends BankAccount {
  @override
  void withdraw(double amount) {
    // ✅ نفس الشرط المسبق زي الكلاس الأساسي
    if (amount > 0) {
      // التحقق الإضافي كويس طالما الشرط المسبق الأساسي متحقق
      if (amount < 100 && _balance - amount < _minimumBalance) {
        throw ArgumentError('Would violate minimum balance');
      }
      // withdraw
    }
  }
}
```

### 4. الشروط اللاحقة (Postconditions) مش ممكن تضعف

الـ subclasses لازم تحقق على الأقل نفس الوعود زي الكلاس الأساسي.

```dart
// ❌ سيء: بيضعف الشروط اللاحقة
abstract class Database {
  void save(String data) {
    // الكلاس الأساسي بيعهد: البيانات محفوظة ومستمرة
    // الشرط اللاحق: البيانات محفوظة بشكل دائم
  }
}

class InMemoryDatabase extends Database {
  @override
  void save(String data) {
    // ❌ بيخالف LSP: البيانات مش مستمرة
    // الشرط اللاحق أضعف - البيانات ممكن تضيع
    _memory.add(data);
    // البيانات بتضيع لما البرنامج يخلص
  }
}
```

**الحل:**
```dart
// ✅ كويس: بيحافظ على الشروط اللاحقة
abstract class Database {
  void save(String data) {
    // الكلاس الأساسي بيعهد: البيانات محفوظة
  }
}

class PersistentDatabase extends Database {
  @override
  void save(String data) {
    // ✅ نفس الشرط اللاحق: البيانات محفوظة
    _saveToDisk(data);
  }
}

// InMemoryDatabase مش لازم يمتدّد من Database
// بدلاً من كده، اعمل تسلسل منفصل
abstract class DataStore {
  void save(String data);
}

class InMemoryDataStore implements DataStore {
  @override
  void save(String data) {
    _memory.add(data);
    // عقد واضح: البيانات محفوظة في الذاكرة (مش مستمرة)
  }
}
```

### 5. أنواع الاستثناءات لازم تكون متوافقة

الـ subclasses مش ممكن ترمي استثناءات الكلاس الأساسي مش بيعرفها.

```dart
// ❌ سيء: بترمي استثناءات مش في عقد الكلاس الأساسي
abstract class FileReader {
  String read() {
    // الكلاس الأساسي ممكن يرمي IOException
    return _readFromFile();
  }
}

class NetworkFileReader extends FileReader {
  @override
  String read() {
    // ❌ بيخالف LSP: بيرمي NetworkException
    // الكلاس الأساسي مش بيعرّف الاستثناء ده
    if (!_isConnected()) {
      throw NetworkException('Not connected');
    }
    return _readFromNetwork();
  }
}
```

**الحل:**
```dart
// ✅ كويس: أنواع الاستثناءات متوافقة
abstract class FileReader {
  String read() throws IOException {
    // الكلاس الأساسي بيعرّف IOException
    return _readFromFile();
  }
}

class NetworkFileReader extends FileReader {
  @override
  String read() throws IOException {
    // ✅ يقدر يرمي IOException (أو الأنواع الفرعية)
    // NetworkException ممكن يمتدّد من IOException
    try {
      return _readFromNetwork();
    } catch (NetworkException e) {
      throw IOException('Network error: $e');
    }
  }
}
```

## التصنيف السلوكي (Behavioral Subtyping)

LSP بيتكلم عن **التصنيف السلوكي**، مش بس الهيكلي. الـ subclass لازم مش بس يكون عنده الـ methods الصحيحة، لكن لازم كمان يسلك بشكل صحيح.

### مشكلة المستطيل-المربع

ده مثال كلاسيكي لانتهاك LSP:

```dart
// ❌ سيء: انتهاك LSP كلاسيكي
class Rectangle {
  double width;
  double height;
  
  Rectangle(this.width, this.height);
  
  void setWidth(double width) {
    this.width = width;
  }
  
  void setHeight(double height) {
    this.height = height;
  }
  
  double getArea() {
    return width * height;
  }
}

class Square extends Rectangle {
  Square(double side) : super(side, side);
  
  @override
  void setWidth(double width) {
    super.setWidth(width);
    super.setHeight(width); // ❌ بيغير الـ height كمان!
  }
  
  @override
  void setHeight(double height) {
    super.setHeight(height);
    super.setWidth(height); // ❌ بيغير الـ width كمان!
  }
}

// ده بيكسر LSP!
void testRectangle(Rectangle rectangle) {
  rectangle.setWidth(5);
  rectangle.setHeight(4);
  assert(rectangle.getArea() == 20); // ❌ بيفشل للـ Square!
  // المربع هيبقى عنده مساحة = 16 (4 * 4)
}
```

**الحل:**
```dart
// ✅ كويس: وراثة منفصلة أو تصميم غير قابل للتغيير
abstract class Shape {
  double getArea();
}

class Rectangle extends Shape {
  final double width;
  final double height;
  
  Rectangle(this.width, this.height);
  
  @override
  double getArea() {
    return width * height;
  }
  
  // Factory methods لإنشاء مستطيلات معدلة
  Rectangle withWidth(double width) {
    return Rectangle(width, height);
  }
  
  Rectangle withHeight(double height) {
    return Rectangle(width, height);
  }
}

class Square extends Shape {
  final double side;
  
  Square(this.side);
  
  @override
  double getArea() {
    return side * side;
  }
  
  Square withSide(double side) {
    return Square(side);
  }
}

// دلوقتي الاتنين شغالين صح
void testShape(Shape shape) {
  final area = shape.getArea();
  // شغال صح لكل من Rectangle و Square
}
```

## الشروط المسبقة واللاحقة

فهم الشروط المسبقة واللاحقة مهم جداً لـ LSP.

### الشروط المسبقة

**الشروط المسبقة** هي المتطلبات اللي لازم تكون صح قبل ما الـ method يتستدعى.

**قاعدة LSP**: الـ subclasses مش ممكن تقوي الشروط المسبقة (تعملها أشد).

```dart
// الكلاس الأساسي
abstract class PaymentProcessor {
  void processPayment(double amount) {
    // الشرط المسبق: amount > 0
    assert(amount > 0, 'Amount must be positive');
    // معالجة الدفع
  }
}

// ❌ بيخالف LSP: بيقوي الشرط المسبق
class CreditCardProcessor extends PaymentProcessor {
  @override
  void processPayment(double amount) {
    // ❌ الشرط المسبق اتقوى: دلوقتي محتاج amount >= 10
    assert(amount >= 10, 'Minimum amount is 10');
    // ده بيكسر الكود اللي شغال مع الكلاس الأساسي
  }
}

// ✅ ب يتبع LSP: مش بيقوي الشرط المسبق
class CreditCardProcessor extends PaymentProcessor {
  @override
  void processPayment(double amount) {
    // ✅ نفس الشرط المسبق: amount > 0
    assert(amount > 0, 'Amount must be positive');
    
    // التحقق الإضافي كويس لو مش بيعارض الشرط المسبق الأساسي
    if (amount < 10) {
      // تعامل مع الحد الأدنى بشكل مختلف، لكن متفشلش الشرط المسبق الأساسي
      // ممكن تضيف رسوم صغيرة أو تعرض تحذير
    }
    // معالجة الدفع
  }
}
```

### الشروط اللاحقة

**الشروط اللاحقة** هي الضمانات عن الحالة بعد ما الـ method يخلص.

**قاعدة LSP**: الـ subclasses مش ممكن تضعف الشروط اللاحقة (لازم تحقق على الأقل نفس الوعود).

```dart
// الكلاس الأساسي
abstract class Cache {
  void put(String key, String value) {
    // الشرط اللاحق: القيمة محفوظة وممكن تسترجع
    _storage[key] = value;
  }
  
  String? get(String key) {
    // الشرط اللاحق: يرجع القيمة لو موجودة، null لو لأ
    return _storage[key];
  }
}

// ❌ بيخالف LSP: بيضعف الشرط اللاحق
class TimedCache extends Cache {
  @override
  void put(String key, String value) {
    _storage[key] = value;
    // ❌ الشرط اللاحق اتضعف: القيمة ممكن تنتهي قبل الاسترجاع
    _scheduleExpiration(key, Duration(minutes: 5));
  }
  
  @override
  String? get(String key) {
    if (_isExpired(key)) {
      return null; // ❌ بيخالف الشرط اللاحق: القيمة ممكن ما تكونش قابلة للاسترجاع
    }
    return _storage[key];
  }
}

// ✅ ب يتبع LSP: بيحافظ على الشروط اللاحقة
abstract class Cache {
  void put(String key, String value) {
    _storage[key] = value;
    // الشرط اللاحق: القيمة محفوظة لحد ما تتشال صراحة
  }
  
  String? get(String key) {
    return _storage[key];
  }
  
  void remove(String key) {
    _storage.remove(key);
  }
}

class TimedCache extends Cache {
  @override
  void put(String key, String value) {
    super.put(key, value);
    _scheduleExpiration(key, Duration(minutes: 5));
  }
  
  @override
  String? get(String key) {
    if (_isExpired(key)) {
      remove(key); // ✅ بيشيل صراحة، بيحافظ على العقد
      return null;
    }
    return super.get(key);
  }
}
```

## انتهاكات LSP الشائعة

### 1. رمي الاستثناءات في الـ Subclasses

```dart
// ❌ سيء: بيرمي استثناءات مش متوقعة من الكلاس الأساسي
abstract class Animal {
  void makeSound() {
    // التطبيق الأساسي
  }
}

class Dog extends Animal {
  @override
  void makeSound() {
    print('Woof!');
  }
}

class MuteAnimal extends Animal {
  @override
  void makeSound() {
    throw UnsupportedOperationException('This animal cannot make sounds');
    // ❌ بيخالف LSP: الكود اللي متوقع Animal.makeSound() هيتكسر
  }
}

// ✅ كويس: تصميم بديل
abstract class Animal {
  void makeSound();
}

class Dog extends Animal {
  @override
  void makeSound() {
    print('Woof!');
  }
}

// MuteAnimal مش بيمتدّد من Animal
// أو استخدم طريقة مختلفة
abstract class Animal {
  bool canMakeSound();
  void makeSound();
}

class MuteAnimal extends Animal {
  @override
  bool canMakeSound() => false;
  
  @override
  void makeSound() {
    // ✅ No-op كويس، لكن تحقق من canMakeSound() الأول
    // أو استخدم null object pattern
  }
}
```

### 2. إرجاع Null لما الكلاس الأساسي مش بيعمل كده

```dart
// ❌ سيء: بيضعف ضمان الإرجاع
abstract class UserRepository {
  User getUser(int id) {
    // الكلاس الأساسي بيعهد: دائماً بيرجع User
    return _users[id];
  }
}

class CachingUserRepository extends UserRepository {
  @override
  User getUser(int id) {
    // ❌ بيخالف LSP: بيرجع null لما cache miss
    // الكلاس الأساسي مش بيرجع null
    return _cache[id] ?? null;
  }
}

// ✅ كويس: بيحافظ على ضمان الإرجاع
abstract class UserRepository {
  User? getUser(int id) {
    // الكلاس الأساسي بيسمح بـ null
    return _users[id];
  }
}

class CachingUserRepository extends UserRepository {
  @override
  User? getUser(int id) {
    // ✅ نفس نوع الإرجاع - ممكن يرجع null
    return _cache[id] ?? _fetchFromDatabase(id);
  }
}
```

### 3. تغيير السلوك بشكل غير متوقع

```dart
// ❌ سيء: بيغير السلوك بشكل غير متوقع
abstract class List {
  void add(Object item) {
    // الكلاس الأساسي بيضيف في النهاية
    _items.add(item);
  }
}

class SortedList extends List {
  @override
  void add(Object item) {
    // ❌ بيخالف LSP: بيضيف في موضع مرتب، مش في النهاية
    // الكود اللي متوقع add() يضيف في النهاية هيتكسر
    _insertInOrder(item);
  }
}

// ✅ كويس: عقد واضح أو interface منفصل
abstract class List {
  void add(Object item) {
    // العقد: بيضيف item (الموضع ممكن يختلف حسب التطبيق)
    _items.add(item);
  }
}

// أو استخدم interfaces منفصلة
abstract class AppendableList {
  void append(Object item);
}

abstract class SortedList {
  void insert(Object item);
}
```

## أمثلة خاصة بـ Flutter

### مثال 1: تسلسل الـ Widgets

```dart
// ❌ سيء: انتهاك LSP في الـ widgets
abstract class ViewableWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container();
  }
  
  void show() {
    // الكلاس الأساسي: الـ widget ممكن يتعرض
  }
}

class AlwaysVisibleWidget extends ViewableWidget {
  @override
  void show() {
    // كويس
  }
}

class ConditionalWidget extends ViewableWidget {
  @override
  void show() {
    if (!_shouldShow()) {
      throw CannotShowException('Widget cannot be shown');
      // ❌ بيخالف LSP: الكلاس الأساسي بيسمح بـ show()، لكن ده بيعمل throw
    }
  }
}

// ✅ كويس: تصميم صحيح
abstract class ViewableWidget extends StatelessWidget {
  bool canShow();
  
  @override
  Widget build(BuildContext context) {
    if (!canShow()) {
      return SizedBox.shrink();
    }
    return buildContent(context);
  }
  
  Widget buildContent(BuildContext context);
}

class ConditionalWidget extends ViewableWidget {
  @override
  bool canShow() {
    return _shouldShow();
  }
  
  @override
  Widget buildContent(BuildContext context) {
    return Container();
  }
}
```

### مثال 2: إدارة الحالة

```dart
// ❌ سيء: انتهاك LSP في إدارة الحالة
abstract class StateManager {
  void updateState(Map<String, dynamic> newState) {
    // الكلاس الأساسي: بيحدث الحالة بشكل متزامن
    _state = newState;
  }
}

class AsyncStateManager extends StateManager {
  @override
  void updateState(Map<String, dynamic> newState) {
    // ❌ بيخالف LSP: بيحدث بشكل غير متزامن
    // الكود اللي متوقع تحديث متزامن هيتكسر
    Future.microtask(() => _state = newState);
  }
}

// ✅ كويس: عقد واضح
abstract class StateManager {
  Future<void> updateState(Map<String, dynamic> newState);
  // العقد: بيحدث الحالة (ممكن يكون async)
}

class SyncStateManager implements StateManager {
  @override
  Future<void> updateState(Map<String, dynamic> newState) async {
    _state = newState;
    // ✅ بيرجع Future حتى لو كان متزامن
  }
}

class AsyncStateManager implements StateManager {
  @override
  Future<void> updateState(Map<String, dynamic> newState) async {
    await Future.microtask(() => _state = newState);
    // ✅ عقد واضح: بيرجع Future
  }
}
```

### مثال 3: نمط المستودع (Repository Pattern)

```dart
// ❌ سيء: انتهاك LSP في المستودع
abstract class Repository<T> {
  T findById(int id) {
    // الكلاس الأساسي: دائماً بيرجع T
    return _items[id];
  }
}

class CachingRepository<T> extends Repository<T> {
  @override
  T findById(int id) {
    // ❌ بيخالف LSP: بيرجع null لما مش موجود في الـ cache
    return _cache[id] ?? null; // null مش T
  }
}

// ✅ كويس: معالجة صحيحة للـ null
abstract class Repository<T> {
  T? findById(int id) {
    // الكلاس الأساسي: ممكن يرجع null
    return _items[id];
  }
}

class CachingRepository<T> extends Repository<T> {
  @override
  T? findById(int id) {
    // ✅ نفس نوع الإرجاع - ممكن يرجع null
    return _cache[id] ?? _fetchFromSource(id);
  }
  
  T? _fetchFromSource(int id) {
    // جلب وحفظ في الـ cache
  }
}
```

## أفضل الممارسات

### 1. صمّم بالعقد

- حدد العقود بشكل واضح (الشروط المسبقة، اللاحقة، الثوابت)
- وثّق إيه اللي الـ methods بوعده وإيه اللي محتاجاه
- استخدم assertions أو التحقق لفرض العقود

### 2. فضّل التركيب على الوراثة

لما الوراثة ممكن تخالف LSP، فكّر في التركيب:

```dart
// بدلاً من وراثة ممكن تخالف LSP
class Square extends Rectangle { /* ... */ }

// استخدم التركيب
class Square {
  final Rectangle _rectangle;
  
  Square(double side) : _rectangle = Rectangle(side, side);
  
  double getArea() => _rectangle.getArea();
}
```

### 3. استخدم Interfaces للسلوك

عرّف العقود من خلال interfaces:

```dart
abstract class Readable {
  String read();
}

abstract class Writable {
  void write(String data);
}

class File implements Readable, Writable {
  // ينفذ الاتنين
}

class ReadOnlyFile implements Readable {
  // بس ب ينفذ Readable
}
```

### 4. اختبر الاستبدال

اكتب اختبارات تتحقق إن الـ subclasses ممكن تستبدل:

```dart
void testSubstitutability(List<Shape> shapes) {
  for (final shape in shapes) {
    // كلهم لازم يشتغلوا بنفس الطريقة
    final area = shape.getArea();
    assert(area >= 0);
  }
}
```

### 5. تجنّب Override Methods اللي مش لازم تتعدّل

لو الـ method مش لازم يكون عنده سلوك مختلف في الـ subclasses، خليه final أو استخدم التركيب.

## الخلاصة

مبدأ استبدال لسكوف ب يضمن:
- **الـ subclasses قابلة للاستبدال فعلاً** للكلاسات الأساسية بتاعتها
- **العقود محترمة** - الشروط المسبقة واللاحقة محفوظة
- **تعدد الأشكال شغال صح** - الكود اللي بيستخدم الكلاسات الأساسية شغال مع الـ subclasses
- **الكود متوقع** - السلوك متسق عبر تسلسل الوراثة

النقاط الأساسية:
- **الـ subclasses لازم تحترم عقود الكلاس الأساسي**
- **الشروط المسبقة مش ممكن تتقوى**
- **الشروط اللاحقة مش ممكن تضعف**
- **أنواع الاستثناءات لازم تكون متوافقة**
- **التصنيف السلوكي مطلوب**، مش بس الهيكلي

تذكر: **الـ subclasses لازم تمتدّد السلوك، مش تغيره.**

