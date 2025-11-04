# مبدأ فصل الواجهات (Interface Segregation Principle)

## فهم أساسيات ISP

مبدأ فصل الواجهات (ISP) هو رابع مبدأ من مبادئ SOLID الخمسة. المبدأ يقول:

> **العملاء (Clients) مش لازم يعتمدوا على methods مش بيستخدمونها.**

بكلمات أبسط، الواجهات (interfaces) لازم تكون صغيرة ومركزة. بدلاً من ما يكون عندك interface كبير واحد فيه methods كتير، لازم يكون عندك interfaces صغيرة كتير، كل واحدة بتخدم هدف محدد.

### ليه ISP مهم؟

لما ISP يتنتهك:
- **اعتمادات غير ضرورية**: الكلاسات مجبورة تنفذ methods مش محتاجينها
- **اقتران قوي**: التغييرات في methods مش مستخدمة بتاثر على كل المنفذين
- **تلوث الواجهات**: الواجهات بتبقى منفوخة بـ methods مش متعلقة
- **صعب الصيانة**: إضافة ميزات جديدة محتاجة تعديل كلاسات كتير مش متعلقة
- **بيخالف LSP**: الكلاسات ممكن ترمي استثناءات لـ methods مش بيدعموها

لما ISP يتبع:
- **واجهات مركزة**: كل interface عندها هدف واحد واضح
- **اقتران ضعيف**: الكلاسات بس بتعتمد على اللي فعلاً بتستخدمه
- **سهل التوسع**: الميزات الجديدة ممكن تضيف interfaces جديدة من غير ما تاثر على الكود الموجود
- **اختبار أحسن**: الـ mocking بيفضل أسهل مع interfaces صغيرة
- **تصميم مرن**: الكلاسات ممكن تنفذ بس الـ interfaces اللي محتاجينها

### الفكرة الأساسية

فكر في ISP زي قائمة المطعم:
- **سيء**: قائمة واحدة كبيرة فيها كل حاجة (مقبلات، أطباق رئيسية، حلويات، مشروبات، كيترنج، إلخ)
- **كويس**: قوائم منفصلة للاحتياجات المختلفة (قائمة العشاء، قائمة الحلويات، قائمة المشروبات، قائمة الكيترنج)

بالظبط نفس الحاجة في الكود:
- **سيء**: interface واحد فيه 20 method لأهداف مختلفة
- **كويس**: interfaces كتير مركزة، كل واحدة فيها methods متعلقة

### مثال واقعي من Flutter

تخيل عندك تطبيق Flutter بيشتغل مع أنواع مختلفة من العمال. من غير ISP:

```dart
// ❌ سيء: بيخالف ISP - interface واحد سمين
abstract class Worker {
  void work();
  void eat();
  void sleep();
  void code();
  void design();
  void manage();
  void test();
}

class Developer implements Worker {
  @override
  void work() { /* ... */ }
  
  @override
  void eat() { /* ... */ }
  
  @override
  void sleep() { /* ... */ }
  
  @override
  void code() { /* ... */ }
  
  @override
  void design() {
    // ❌ المطور مش بيصمم، لكن مجبر ينفذ
    throw UnsupportedOperationException('Developers don't design');
  }
  
  @override
  void manage() {
    // ❌ المطور مش بيدير، لكن مجبر ينفذ
    throw UnsupportedOperationException('Developers don't manage');
  }
  
  @override
  void test() { /* ... */ }
}

class Designer implements Worker {
  @override
  void work() { /* ... */ }
  
  @override
  void eat() { /* ... */ }
  
  @override
  void sleep() { /* ... */ }
  
  @override
  void code() {
    // ❌ المصمم مش بيكتب كود، لكن مجبر ينفذ
    throw UnsupportedOperationException('Designers don't code');
  }
  
  @override
  void design() { /* ... */ }
  
  @override
  void manage() {
    // ❌ المصمم مش بيدير، لكن مجبر ينفذ
    throw UnsupportedOperationException('Designers don't manage');
  }
  
  @override
  void test() {
    // ❌ المصمم مش بيختبر، لكن مجبر ينفذ
    throw UnsupportedOperationException('Designers don't test');
  }
}
```

مع ISP، بنفصل الواجهة:

```dart
// ✅ كويس: ب يتبع ISP - interfaces منفصلة
abstract class Human {
  void eat();
  void sleep();
}

abstract class Workable {
  void work();
}

abstract class Codeable {
  void code();
}

abstract class Designable {
  void design();
}

abstract class Manageable {
  void manage();
}

abstract class Testable {
  void test();
}

class Developer implements Human, Workable, Codeable, Testable {
  @override
  void eat() { /* ... */ }
  
  @override
  void sleep() { /* ... */ }
  
  @override
  void work() { /* ... */ }
  
  @override
  void code() { /* ... */ }
  
  @override
  void test() { /* ... */ }
  // ✅ بس ب ينفذ اللي محتاجه
}

class Designer implements Human, Workable, Designable {
  @override
  void eat() { /* ... */ }
  
  @override
  void sleep() { /* ... */ }
  
  @override
  void work() { /* ... */ }
  
  @override
  void design() { /* ... */ }
  // ✅ بس ب ينفذ اللي محتاجه
}

class Manager implements Human, Workable, Manageable {
  @override
  void eat() { /* ... */ }
  
  @override
  void sleep() { /* ... */ }
  
  @override
  void work() { /* ... */ }
  
  @override
  void manage() { /* ... */ }
  // ✅ بس ب ينفذ اللي محتاجه
}
```

## مشاكل الواجهة السمينة (Fat Interface)

الواجهة "السمينة" هي interface عندها methods كتير، بتيجبر الكلاسات المنفذة تعطي تطبيقات (أو ترمي استثناءات) لـ methods مش محتاجينها.

### مشاكل الواجهات السمينة

1. **تلوث الواجهات**: methods كتير مش متعلقة في interface واحد
2. **تطبيقات مجبرة**: الكلاسات لازم تنفذ methods مش بتستخدمها
3. **رمي الاستثناءات**: الكلاسات بترمي استثناءات لـ methods مش مدعومة (بيخالف LSP)
4. **اقتران قوي**: التغييرات في method واحد بتاثر على كل المنفذين
5. **صعب الاختبار**: الـ mocking بيفضل معقد مع methods كتير

### مثال: عمليات المستندات

```dart
// ❌ سيء: interface سمين
abstract class Document {
  void open();
  void close();
  void save();
  void delete();
  void print();
  void email();
  void fax();
  void scan();
  void edit();
  void view();
}

class ReadOnlyDocument implements Document {
  @override
  void open() { /* ... */ }
  
  @override
  void close() { /* ... */ }
  
  @override
  void save() {
    // ❌ المستندات للقراءة فقط مش ممكن تحفظ
    throw UnsupportedOperationException('Read-only document');
  }
  
  @override
  void delete() {
    // ❌ المستندات للقراءة فقط مش ممكن تتشال
    throw UnsupportedOperationException('Read-only document');
  }
  
  @override
  void print() { /* ... */ }
  
  @override
  void email() { /* ... */ }
  
  @override
  void fax() {
    // ❌ ممكن مش مدعوم
    throw UnsupportedOperationException('Fax not supported');
  }
  
  @override
  void scan() {
    // ❌ مش ممكن
    throw UnsupportedOperationException('Cannot scan read-only document');
  }
  
  @override
  void edit() {
    // ❌ المستندات للقراءة فقط مش ممكن تتعدل
    throw UnsupportedOperationException('Read-only document');
  }
  
  @override
  void view() { /* ... */ }
}
```

**المشاكل:**
- ReadOnlyDocument مجبر ينفذ methods مش بيدعمها
- methods كتير بترمي استثناءات (بيخالف LSP)
- إضافة أنواع مستندات جديدة محتاجة تنفيذ كل الـ methods
- الاختبار صعب بسبب الاستثناءات الكتير

## فصل الواجهات من خلال التقسيم

الحل هو تقسيم الواجهة السمينة لـ interfaces صغيرة ومركزة.

### الحل المعاد هيكلته

```dart
// ✅ كويس: interfaces منفصلة
abstract class Openable {
  void open();
}

abstract class Closable {
  void close();
}

abstract class Viewable {
  void view();
}

abstract class Savable {
  void save();
}

abstract class Deletable {
  void delete();
}

abstract class Printable {
  void print();
}

abstract class Emailable {
  void email();
}

abstract class Editable {
  void edit();
}

abstract class Scannable {
  void scan();
}

// interfaces مركبة للاستخدامات الشائعة
abstract class ReadableDocument implements Openable, Closable, Viewable, Printable, Emailable {}

abstract class WritableDocument implements ReadableDocument, Savable, Editable, Deletable {}

class ReadOnlyDocument implements ReadableDocument {
  @override
  void open() { /* ... */ }
  
  @override
  void close() { /* ... */ }
  
  @override
  void view() { /* ... */ }
  
  @override
  void print() { /* ... */ }
  
  @override
  void email() { /* ... */ }
  // ✅ بس ب ينفذ اللي محتاجه
}

class EditableDocument implements WritableDocument, Scannable {
  @override
  void open() { /* ... */ }
  
  @override
  void close() { /* ... */ }
  
  @override
  void view() { /* ... */ }
  
  @override
  void save() { /* ... */ }
  
  @override
  void delete() { /* ... */ }
  
  @override
  void print() { /* ... */ }
  
  @override
  void email() { /* ... */ }
  
  @override
  void edit() { /* ... */ }
  
  @override
  void scan() { /* ... */ }
  // ✅ ب ينفذ كل الـ methods المطلوبة
}
```

### فوائد الفصل

1. **الكلاسات ب تنفذ بس اللي محتاجاه**: بدون تطبيقات مجبرة
2. **بدون رمي استثناءات**: كل الـ methods المنفذة فعلاً بتشتغل
3. **سهل التوسع**: أنواع المستندات الجديدة ب تنفذ بس الـ interfaces ذات الصلة
4. **اختبار أحسن**: اعمل mock بس للـ interfaces اللي محتاجها
5. **عقود واضحة**: كل interface عندها هدف واحد واضح

## ISP في Flutter/Dart

### مثال 1: واجهات الـ Widgets

```dart
// ❌ سيء: interface سمين للـ widgets
abstract class Widget {
  Widget build(BuildContext context);
  void onTap();
  void onLongPress();
  void onDragStart();
  void onDragEnd();
  void onSwipe();
  void onPinch();
  void onRotate();
  void animate();
  void dispose();
}

class TextWidget implements Widget {
  @override
  Widget build(BuildContext context) {
    return Text('Hello');
  }
  
  @override
  void onTap() { /* ... */ }
  
  @override
  void onLongPress() {
    // ❌ Text widget مش بيدعم long press
    throw UnsupportedOperationException();
  }
  
  @override
  void onDragStart() {
    // ❌ مش مدعوم
    throw UnsupportedOperationException();
  }
  
  // ... استثناءات كتير
}
```

**الحل:**
```dart
// ✅ كويس: واجهات منفصلة للـ widgets
abstract class Buildable {
  Widget build(BuildContext context);
}

abstract class Tappable {
  void onTap();
}

abstract class LongPressable {
  void onLongPress();
}

abstract class Draggable {
  void onDragStart();
  void onDragEnd();
}

abstract class Gestureable implements Tappable, LongPressable, Draggable {}

abstract class Animatable {
  void animate();
}

abstract class Disposable {
  void dispose();
}

class TextWidget implements Buildable, Tappable {
  @override
  Widget build(BuildContext context) {
    return Text('Hello');
  }
  
  @override
  void onTap() {
    print('Text tapped');
  }
  // ✅ بس ب ينفذ اللي محتاجه
}

class InteractiveWidget implements Buildable, Gestureable, Animatable, Disposable {
  @override
  Widget build(BuildContext context) {
    return Container();
  }
  
  @override
  void onTap() { /* ... */ }
  
  @override
  void onLongPress() { /* ... */ }
  
  @override
  void onDragStart() { /* ... */ }
  
  @override
  void onDragEnd() { /* ... */ }
  
  @override
  void animate() { /* ... */ }
  
  @override
  void dispose() { /* ... */ }
  // ✅ ب ينفذ كل الـ interfaces المطلوبة
}
```

### مثال 2: نمط المستودع (Repository Pattern)

```dart
// ❌ سيء: interface مستودع سمين
abstract class Repository<T> {
  T? findById(int id);
  List<T> findAll();
  void save(T entity);
  void update(T entity);
  void delete(int id);
  void deleteAll();
  List<T> search(String query);
  List<T> filter(Map<String, dynamic> criteria);
  void exportToCsv();
  void exportToJson();
  void importFromCsv(String csv);
  void importFromJson(String json);
  void sync();
  void backup();
  void restore();
}

class InMemoryRepository<T> implements Repository<T> {
  // لازم ينفذ كل الـ methods، حتى لو مش مناسبة
  @override
  void exportToCsv() {
    // ❌ مش مناسبة للذاكرة
    throw UnsupportedOperationException();
  }
  
  @override
  void sync() {
    // ❌ الذاكرة مش بت sync
    throw UnsupportedOperationException();
  }
  
  // ... استثناءات كتير
}
```

**الحل:**
```dart
// ✅ كويس: واجهات مستودع منفصلة
abstract class ReadableRepository<T> {
  T? findById(int id);
  List<T> findAll();
  List<T> search(String query);
  List<T> filter(Map<String, dynamic> criteria);
}

abstract class WritableRepository<T> {
  void save(T entity);
  void update(T entity);
  void delete(int id);
  void deleteAll();
}

abstract class ExportableRepository<T> {
  void exportToCsv();
  void exportToJson();
}

abstract class ImportableRepository<T> {
  void importFromCsv(String csv);
  void importFromJson(String json);
}

abstract class SyncableRepository {
  void sync();
}

abstract class BackupableRepository {
  void backup();
  void restore();
}

// interfaces مركبة
abstract class CrudRepository<T> implements ReadableRepository<T>, WritableRepository<T> {}

abstract class FullRepository<T> implements CrudRepository<T>, ExportableRepository<T>, ImportableRepository<T>, SyncableRepository, BackupableRepository {}

class InMemoryRepository<T> implements CrudRepository<T> {
  final List<T> _items = [];
  
  @override
  T? findById(int id) {
    // التطبيق
  }
  
  @override
  List<T> findAll() {
    return List.unmodifiable(_items);
  }
  
  @override
  List<T> search(String query) {
    // التطبيق
  }
  
  @override
  List<T> filter(Map<String, dynamic> criteria) {
    // التطبيق
  }
  
  @override
  void save(T entity) {
    _items.add(entity);
  }
  
  @override
  void update(T entity) {
    // التطبيق
  }
  
  @override
  void delete(int id) {
    // التطبيق
  }
  
  @override
  void deleteAll() {
    _items.clear();
  }
  // ✅ بس ب ينفذ اللي محتاجه
}

class DatabaseRepository<T> implements FullRepository<T> {
  // ب ينفذ كل الـ interfaces
  // ✅ مناسب لمستودعات قاعدة البيانات
}
```

### مثال 3: إدارة الحالة

```dart
// ❌ سيء: interface إدارة حالة سمين
abstract class StateManager {
  void setState(Map<String, dynamic> state);
  Map<String, dynamic> getState();
  void subscribe(void Function(Map<String, dynamic>) callback);
  void unsubscribe();
  void persist();
  void restore();
  void clear();
  void reset();
  void undo();
  void redo();
  void export();
  void import(String data);
  void sync();
  void validate();
}

class SimpleStateManager implements StateManager {
  @override
  void setState(Map<String, dynamic> state) { /* ... */ }
  
  @override
  Map<String, dynamic> getState() { /* ... */ }
  
  @override
  void persist() {
    // ❌ مدير الحالة البسيط مش ب يحفظ
    throw UnsupportedOperationException();
  }
  
  @override
  void undo() {
    // ❌ مش بيدعم undo
    throw UnsupportedOperationException();
  }
  
  // ... استثناءات كتير
}
```

**الحل:**
```dart
// ✅ كويس: واجهات إدارة حالة منفصلة
abstract class StateStorage {
  void setState(Map<String, dynamic> state);
  Map<String, dynamic> getState();
}

abstract class StateObservable {
  void subscribe(void Function(Map<String, dynamic>) callback);
  void unsubscribe();
}

abstract class StatePersistable {
  void persist();
  void restore();
}

abstract class StateClearable {
  void clear();
  void reset();
}

abstract class StateUndoable {
  void undo();
  void redo();
}

abstract class StateExportable {
  void export();
  void import(String data);
}

abstract class StateSyncable {
  void sync();
}

abstract class StateValidatable {
  void validate();
}

// interfaces مركبة
abstract class BasicStateManager implements StateStorage, StateObservable {}

abstract class PersistentStateManager implements BasicStateManager, StatePersistable {}

abstract class AdvancedStateManager implements PersistentStateManager, StateUndoable, StateExportable, StateSyncable, StateValidatable {}

class SimpleStateManager implements BasicStateManager {
  Map<String, dynamic> _state = {};
  final List<void Function(Map<String, dynamic>)> _subscribers = [];
  
  @override
  void setState(Map<String, dynamic> state) {
    _state = state;
    _notifySubscribers();
  }
  
  @override
  Map<String, dynamic> getState() {
    return Map.unmodifiable(_state);
  }
  
  @override
  void subscribe(void Function(Map<String, dynamic>) callback) {
    _subscribers.add(callback);
  }
  
  @override
  void unsubscribe() {
    // التطبيق
  }
  
  void _notifySubscribers() {
    for (final subscriber in _subscribers) {
      subscriber(_state);
    }
  }
  // ✅ بس ب ينفذ اللي محتاجه
}
```

## أفضل الممارسات

### 1. خلي الـ Interfaces صغيرة ومركزة

كل interface لازم يكون عندها مسؤولية واحدة واضحة. لو محتاج تستخدم "و" عشان توصف الـ interface، غالباً كبير زيادة.

```dart
// ❌ كبير زيادة
abstract class DocumentOperations {
  void open();
  void save();
  void print();
  void email();
  void fax();
}

// ✅ أحسن - منفصلة
abstract class Openable {
  void open();
}

abstract class Savable {
  void save();
}

abstract class Printable {
  void print();
}
```

### 2. استخدم تركيب الـ Interfaces

اعمل interfaces مركبة للتركيبات الشائعة:

```dart
abstract class Readable {
  String read();
}

abstract class Writable {
  void write(String data);
}

abstract class Deletable {
  void delete();
}

// interface مركب للاستخدام الشائع
abstract class ReadWriteDeleteable implements Readable, Writable, Deletable {}
```

### 3. تجنّب التطبيقات الفارغة

لو الكلاس مش محتاج method، مش لازم ينفذ الـ interface ده. استخدم فصل الواجهات بدلاً من كده.

```dart
// ❌ سيء
class ReadOnlyFile implements File {
  @override
  void write(String data) {
    // فارغ أو بيعمل throw
  }
}

// ✅ كويس
class ReadOnlyFile implements Readable {
  // مش محتاج method الكتابة
}
```

### 4. صمّم للعملاء، مش للتطبيقات

فكّر في إيه اللي العملاء فعلاً محتاجينه، مش إيه اللي مريح نضعه في interface واحد.

```dart
// ❌ بيفكر في التطبيق
abstract class Worker {
  void work();
  void eat();
  void sleep();
  void code();
  void design();
}

// ✅ بيفكر في العملاء
void processWorkers(List<Workable> workers) {
  // بس محتاج method العمل
}

void feedHumans(List<Eatable> humans) {
  // بس محتاج method الأكل
}
```

### 5. استخدم Dependency Inversion مع ISP

اجمع ISP مع DIP لتصميم أحسن:

```dart
// موديول عالي المستوى معتمد على التجريدات
class DocumentProcessor {
  final Readable _reader;
  final Writable _writer;
  
  DocumentProcessor(this._reader, this._writer);
  
  void process() {
    final data = _reader.read();
    // معالجة البيانات
    _writer.write(data);
  }
}

// ✅ بس معتمد على اللي محتاجه
```

## الأخطاء الشائعة

### 1. الفصل الزائد

ما تعملش interface لكل method. دور على التوازن الصحيح.

```dart
// ❌ فصل زائد
abstract class Openable {
  void open();
}

abstract class Closeable {
  void close();
}

abstract class Readable {
  String read();
}

// ✅ أحسن - methods متعلقة مع بعض
abstract class FileOperations {
  void open();
  void close();
  String read();
}
```

### 2. إنشاء Interfaces باكر زيادة

ما تعملش interfaces قبل ما تعرف إيه اللي العملاء فعلاً محتاجينه.

```dart
// ❌ إنشاء interface مبكر
abstract class IUserRepository {
  // اتعمل قبل معرفة المطلوب
}

// ✅ اعمل interfaces لما تعرف الاحتياجات
// ابدأ بتطبيقات ملموسة، بعدين استخرج الـ interfaces
```

### 3. تجاهل تركيب الـ Interfaces

ما تنساش إن الـ interfaces ممكن تمتدّد من interfaces تانية.

```dart
// ❌ متكرر
abstract class AdvancedRepository {
  void find();
  void save();
  void delete();
  void export();
  void import();
}

// ✅ استخدم التركيب
abstract class BasicRepository {
  void find();
  void save();
  void delete();
}

abstract class AdvancedRepository extends BasicRepository {
  void export();
  void import();
}
```

## الخلاصة

مبدأ فصل الواجهات ب يضمن:
- **الواجهات مركزة**: كل interface عندها هدف واحد واضح
- **الكلاسات ب تنفذ بس اللي محتاجاه**: بدون تطبيقات مجبرة
- **بدون رمي استثناءات**: كل الـ methods المنفذة فعلاً بتشتغل
- **اقتران ضعيف**: الكلاسات بس بتعتمد على اللي فعلاً بتستخدمه
- **سهل التوسع**: الميزات الجديدة ممكن تضيف interfaces جديدة من غير ما تاثر على الكود الموجود

النقاط الأساسية:
- **اقسم الـ interfaces السمينة** لـ interfaces صغيرة ومركزة
- **استخدم تركيب الـ interfaces** للتركيبات الشائعة
- **فكّر من منظور العميل**: إيه اللي العملاء فعلاً محتاجينه؟
- **تجنّب التطبيقات الفارغة**: لو مش محتاج، ما تنفذش
- **التوازن مهم**: ما تفرقش زيادة وما تقسمش قليل

تذكر: **العملاء مش لازم يعتمدوا على methods مش بيستخدمونها.**

