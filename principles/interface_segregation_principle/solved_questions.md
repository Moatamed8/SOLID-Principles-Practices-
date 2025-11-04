# Solved Questions: Interface Segregation Principle

## Understanding ISP Fundamentals

### Question 1: What is the Interface Segregation Principle?

**Answer:**
The Interface Segregation Principle (ISP) states that clients should not be forced to depend on methods they do not use. In practice, this means interfaces should be small and focused, with each interface serving a specific purpose rather than having one large interface with many unrelated methods.

**Key points:**
- Split large interfaces into smaller, focused ones
- Classes should only implement what they need
- Avoid forcing classes to implement methods they don't use
- Use interface composition for common combinations

**Example:**
```dart
// ❌ Violates ISP - fat interface
abstract class Worker {
  void work();
  void eat();
  void code();
  void design();
  void manage();
}

class Developer implements Worker {
  @override
  void work() { /* ... */ }
  
  @override
  void eat() { /* ... */ }
  
  @override
  void code() { /* ... */ }
  
  @override
  void design() {
    // ❌ Forced to implement, but doesn't design
    throw UnsupportedOperationException();
  }
  
  @override
  void manage() {
    // ❌ Forced to implement, but doesn't manage
    throw UnsupportedOperationException();
  }
}

// ✅ Follows ISP - segregated interfaces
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

class Developer implements Workable, Codeable {
  @override
  void work() { /* ... */ }
  
  @override
  void code() { /* ... */ }
  // ✅ Only implements what it needs
}
```

---

### Question 2: Why is ISP important in software design?

**Answer:**
ISP is crucial because it:

1. **Prevents unnecessary dependencies**: Classes only depend on what they actually use
2. **Reduces coupling**: Changes to unused methods don't affect implementers
3. **Avoids interface pollution**: Interfaces stay focused and clear
4. **Improves maintainability**: Adding features doesn't require changing many unrelated classes
5. **Prevents LSP violations**: Classes don't need to throw exceptions for unsupported methods
6. **Makes testing easier**: Mocking becomes simpler with smaller interfaces

**Example showing the problem:**
```dart
// ❌ Without ISP - tight coupling
abstract class Repository {
  void save();
  void delete();
  void export();
  void import();
  void sync();
  void backup();
}

class SimpleRepository implements Repository {
  @override
  void save() { /* ... */ }
  
  @override
  void delete() { /* ... */ }
  
  @override
  void export() {
    // ❌ Not needed, but must implement
    throw UnsupportedOperationException();
  }
  
  // ... many exceptions
}

// ✅ With ISP - loose coupling
abstract class Writable {
  void save();
  void delete();
}

abstract class Exportable {
  void export();
}

class SimpleRepository implements Writable {
  @override
  void save() { /* ... */ }
  
  @override
  void delete() { /* ... */ }
  // ✅ Only implements what it needs
}
```

---

### Question 3: What is a "fat interface" and why is it problematic?

**Answer:**
A "fat interface" is an interface that has too many methods, often mixing unrelated responsibilities. It forces implementing classes to provide implementations (or throw exceptions) for methods they don't need.

**Problems with fat interfaces:**

1. **Interface pollution**: Too many unrelated methods in one interface
2. **Forced implementations**: Classes must implement methods they don't use
3. **Exception throwing**: Classes throw exceptions for unsupported methods (violates LSP)
4. **Tight coupling**: Changes to one method affect all implementers
5. **Hard to test**: Mocking becomes complex with many methods
6. **Difficult to extend**: Adding new features requires modifying many classes

**Example:**
```dart
// ❌ Fat interface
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
  // Must implement all methods, even unsupported ones
  @override
  void save() {
    throw UnsupportedOperationException(); // ❌ Problem
  }
  
  @override
  void delete() {
    throw UnsupportedOperationException(); // ❌ Problem
  }
  
  // ... many exceptions
}

// ✅ Segregated interfaces
abstract class Readable {
  void open();
  void close();
  void view();
}

abstract class Writable {
  void save();
  void edit();
}

abstract class Deletable {
  void delete();
}

class ReadOnlyDocument implements Readable {
  // ✅ Only implements what it needs
  @override
  void open() { /* ... */ }
  
  @override
  void close() { /* ... */ }
  
  @override
  void view() { /* ... */ }
}
```

---

## Interface Segregation Through Splitting

### Question 4: How do you segregate a fat interface?

**Answer:**
To segregate a fat interface, follow these steps:

1. **Identify responsibilities**: Group methods by their purpose
2. **Create focused interfaces**: Each interface should have a single, clear responsibility
3. **Use composition**: Create composed interfaces for common combinations
4. **Update implementations**: Classes implement only the interfaces they need
5. **Update clients**: Change code using the interface to use the new segregated interfaces

**Example:**
```dart
// Step 1: Identify the fat interface
abstract class MediaPlayer {
  void play();
  void pause();
  void stop();
  void next();
  void previous();
  void volumeUp();
  void volumeDown();
  void mute();
  void record();
  void edit();
  void save();
  void delete();
}

// Step 2: Identify responsibilities
// - Playback control: play, pause, stop, next, previous
// - Volume control: volumeUp, volumeDown, mute
// - Recording: record
// - Editing: edit, save, delete

// Step 3: Create focused interfaces
abstract class PlaybackController {
  void play();
  void pause();
  void stop();
  void next();
  void previous();
}

abstract class VolumeController {
  void volumeUp();
  void volumeDown();
  void mute();
}

abstract class Recordable {
  void record();
}

abstract class Editable {
  void edit();
  void save();
  void delete();
}

// Step 4: Create composed interfaces
abstract class BasicMediaPlayer implements PlaybackController, VolumeController {}

abstract class FullMediaPlayer implements BasicMediaPlayer, Recordable, Editable {}

// Step 5: Update implementations
class SimplePlayer implements BasicMediaPlayer {
  @override
  void play() { /* ... */ }
  
  @override
  void pause() { /* ... */ }
  
  @override
  void stop() { /* ... */ }
  
  @override
  void next() { /* ... */ }
  
  @override
  void previous() { /* ... */ }
  
  @override
  void volumeUp() { /* ... */ }
  
  @override
  void volumeDown() { /* ... */ }
  
  @override
  void mute() { /* ... */ }
  // ✅ Only implements what it needs
}

class AdvancedPlayer implements FullMediaPlayer {
  // Implements all interfaces
  // ✅ Appropriate for advanced players
}
```

---

### Question 5: Refactor the following code to follow ISP:

```dart
abstract class UserService {
  void createUser(User user);
  User? getUser(int id);
  void updateUser(User user);
  void deleteUser(int id);
  void authenticate(String username, String password);
  void sendEmail(String to, String subject, String body);
  void logActivity(String activity);
  void generateReport();
  void exportData();
  void backup();
  void restore();
}
```

**Answer:**
Here's the refactored solution following ISP:

```dart
// ✅ Segregated interfaces
abstract class UserRepository {
  void createUser(User user);
  User? getUser(int id);
  void updateUser(User user);
  void deleteUser(int id);
}

abstract class AuthenticationService {
  void authenticate(String username, String password);
}

abstract class EmailService {
  void sendEmail(String to, String subject, String body);
}

abstract class LoggingService {
  void logActivity(String activity);
}

abstract class ReportGenerator {
  void generateReport();
}

abstract class DataExportable {
  void exportData();
}

abstract class Backupable {
  void backup();
  void restore();
}

// Composed interfaces for common use cases
abstract class CrudUserService implements UserRepository {}

abstract class UserManagementService implements CrudUserService, AuthenticationService, LoggingService {}

abstract class FullUserService implements UserManagementService, EmailService, ReportGenerator, DataExportable, Backupable {}

// Implementations
class BasicUserService implements CrudUserService {
  final List<User> _users = [];
  
  @override
  void createUser(User user) {
    _users.add(user);
  }
  
  @override
  User? getUser(int id) {
    return _users.firstWhere((u) => u.id == id, orElse: () => throw UserNotFoundException());
  }
  
  @override
  void updateUser(User user) {
    final index = _users.indexWhere((u) => u.id == user.id);
    if (index != -1) {
      _users[index] = user;
    }
  }
  
  @override
  void deleteUser(int id) {
    _users.removeWhere((u) => u.id == id);
  }
  // ✅ Only implements CRUD operations
}

class FullUserService implements FullUserService {
  final UserRepository _repository;
  final AuthenticationService _auth;
  final EmailService _email;
  final LoggingService _logger;
  final ReportGenerator _reportGenerator;
  final DataExportable _exporter;
  final Backupable _backup;
  
  FullUserService(
    this._repository,
    this._auth,
    this._email,
    this._logger,
    this._reportGenerator,
    this._exporter,
    this._backup,
  );
  
  // Delegates to composed services
  @override
  void createUser(User user) => _repository.createUser(user);
  
  @override
  void authenticate(String username, String password) => _auth.authenticate(username, password);
  
  @override
  void sendEmail(String to, String subject, String body) => _email.sendEmail(to, subject, body);
  
  // ... other delegations
}
```

---

### Question 6: Explain interface composition and when to use it.

**Answer:**
Interface composition is creating interfaces that extend or implement multiple other interfaces. It's useful for common combinations of interfaces.

**When to use:**
- When certain interfaces are often used together
- To provide convenience for common use cases
- To maintain backward compatibility
- To create logical groupings

**Example:**
```dart
// Base interfaces
abstract class Readable {
  String read();
}

abstract class Writable {
  void write(String data);
}

abstract class Deletable {
  void delete();
}

abstract class Closable {
  void close();
}

// Composed interfaces
abstract class ReadWriteable implements Readable, Writable {}

abstract class ReadWriteDeleteable implements ReadWriteable, Deletable {}

abstract class FileOperations implements ReadWriteDeleteable, Closable {}

// Usage
class TextFile implements FileOperations {
  @override
  String read() { /* ... */ }
  
  @override
  void write(String data) { /* ... */ }
  
  @override
  void delete() { /* ... */ }
  
  @override
  void close() { /* ... */ }
  // ✅ Implements composed interface
}

// Clients can use specific interfaces
void readData(Readable reader) {
  final data = reader.read();
  // ✅ Only needs Readable interface
}

void writeData(Writable writer) {
  writer.write('data');
  // ✅ Only needs Writable interface
}

void manageFile(FileOperations file) {
  file.read();
  file.write('data');
  file.delete();
  file.close();
  // ✅ Needs all operations
}
```

---

## ISP in Flutter/Dart

### Question 7: How would you apply ISP to Flutter widgets?

**Answer:**
Apply ISP to Flutter widgets by creating focused interfaces for different widget capabilities:

```dart
// ✅ Segregated widget interfaces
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

abstract class Swipeable {
  void onSwipeLeft();
  void onSwipeRight();
}

abstract class Gestureable implements Tappable, LongPressable, Draggable, Swipeable {}

abstract class Animatable {
  void animate();
  void stopAnimation();
}

abstract class Disposable {
  void dispose();
}

// Widget implementations
class SimpleTextWidget implements Buildable, Tappable {
  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      child: Text('Hello'),
    );
  }
  
  @override
  void onTap() {
    print('Tapped');
  }
  // ✅ Only implements what it needs
}

class InteractiveWidget implements Buildable, Gestureable, Animatable, Disposable {
  AnimationController? _controller;
  
  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: onTap,
      onLongPress: onLongPress,
      child: Container(),
    );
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
  void onSwipeLeft() { /* ... */ }
  
  @override
  void onSwipeRight() { /* ... */ }
  
  @override
  void animate() {
    _controller?.forward();
  }
  
  @override
  void stopAnimation() {
    _controller?.stop();
  }
  
  @override
  void dispose() {
    _controller?.dispose();
  }
  // ✅ Implements all needed interfaces
}
```

---

### Question 8: Refactor this repository pattern to follow ISP:

```dart
abstract class Repository<T> {
  T? findById(int id);
  List<T> findAll();
  void save(T entity);
  void update(T entity);
  void delete(int id);
  void search(String query);
  void filter(Map<String, dynamic> criteria);
  void exportToCsv();
  void exportToJson();
  void sync();
  void backup();
}
```

**Answer:**
Here's the refactored solution:

```dart
// ✅ Segregated repository interfaces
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
}

abstract class ExportableRepository<T> {
  void exportToCsv();
  void exportToJson();
}

abstract class SyncableRepository {
  void sync();
}

abstract class BackupableRepository {
  void backup();
}

// Composed interfaces
abstract class CrudRepository<T> implements ReadableRepository<T>, WritableRepository<T> {}

abstract class FullRepository<T> implements CrudRepository<T>, ExportableRepository<T>, SyncableRepository, BackupableRepository {}

// Implementations
class InMemoryRepository<T> implements CrudRepository<T> {
  final List<T> _items = [];
  
  @override
  T? findById(int id) {
    try {
      return _items.firstWhere((item) => (item as dynamic).id == id);
    } catch (e) {
      return null;
    }
  }
  
  @override
  List<T> findAll() {
    return List.unmodifiable(_items);
  }
  
  @override
  List<T> search(String query) {
    // Search implementation
    return _items.where((item) {
      // Search logic
      return true;
    }).toList();
  }
  
  @override
  List<T> filter(Map<String, dynamic> criteria) {
    // Filter implementation
    return _items.where((item) {
      // Filter logic
      return true;
    }).toList();
  }
  
  @override
  void save(T entity) {
    _items.add(entity);
  }
  
  @override
  void update(T entity) {
    final index = _items.indexWhere((item) => (item as dynamic).id == (entity as dynamic).id);
    if (index != -1) {
      _items[index] = entity;
    }
  }
  
  @override
  void delete(int id) {
    _items.removeWhere((item) => (item as dynamic).id == id);
  }
  // ✅ Only implements CRUD operations
}

class DatabaseRepository<T> implements FullRepository<T> {
  // Implements all interfaces
  // ✅ Appropriate for database repositories
}
```

---

### Question 9: What are common mistakes when applying ISP?

**Answer:**
Common mistakes include:

1. **Over-segregation**: Creating an interface for every single method
2. **Under-segregation**: Keeping interfaces too large
3. **Premature segregation**: Creating interfaces before knowing what clients need
4. **Ignoring composition**: Not using interface composition for common combinations
5. **Empty implementations**: Implementing methods that do nothing instead of segregating

**Examples:**

**Over-segregation:**
```dart
// ❌ Too granular
abstract class Openable {
  void open();
}

abstract class Closeable {
  void close();
}

abstract class Readable {
  String read();
}

// ✅ Better - related methods together
abstract class FileOperations {
  void open();
  void close();
  String read();
}
```

**Under-segregation:**
```dart
// ❌ Too large
abstract class DocumentOperations {
  void open();
  void close();
  void save();
  void delete();
  void print();
  void email();
  void fax();
  void scan();
}

// ✅ Better - segregated
abstract class BasicOperations {
  void open();
  void close();
}

abstract class WritableOperations {
  void save();
  void delete();
}

abstract class PrintableOperations {
  void print();
  void email();
}
```

**Ignoring composition:**
```dart
// ❌ Repetitive
abstract class AdvancedRepository {
  void find();
  void save();
  void delete();
  void export();
  void import();
}

// ✅ Use composition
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

---

### Question 10: How does ISP relate to other SOLID principles?

**Answer:**
ISP works closely with other SOLID principles:

**ISP and SRP:**
- Both promote single responsibility
- ISP focuses on interfaces, SRP focuses on classes
- Segregating interfaces often reveals SRP violations

**ISP and LSP:**
- ISP prevents LSP violations
- Fat interfaces force classes to throw exceptions (violates LSP)
- Segregated interfaces ensure all methods work (supports LSP)

**ISP and OCP:**
- ISP enables OCP
- Small interfaces are easier to extend
- New features can add new interfaces without modifying existing ones

**ISP and DIP:**
- ISP supports DIP
- DIP requires depending on abstractions
- Segregated interfaces provide better abstractions
- Clients depend only on what they need

**Example showing the relationship:**
```dart
// Without ISP - violates LSP and makes OCP harder
abstract class Worker {
  void work();
  void code();
  void design();
  void manage();
}

class Developer implements Worker {
  @override
  void design() {
    throw UnsupportedOperationException(); // ❌ Violates LSP
  }
}

// With ISP - supports LSP and OCP
abstract class Codeable {
  void code();
}

abstract class Designable {
  void design();
}

class Developer implements Codeable {
  // ✅ No exceptions needed (supports LSP)
}

// ✅ Easy to extend (supports OCP)
abstract class Manageable {
  void manage();
}

class Manager implements Codeable, Manageable {
  // ✅ New combination without modifying existing code
}
```

