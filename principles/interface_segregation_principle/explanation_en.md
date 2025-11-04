# Interface Segregation Principle (ISP)

## Understanding ISP Fundamentals

The Interface Segregation Principle (ISP) is the fourth of the five SOLID principles. It states that:

> **Clients should not be forced to depend on methods they do not use.**

In simpler terms, interfaces should be small and focused. Instead of having one large interface with many methods, you should have multiple smaller interfaces, each serving a specific purpose.

### Why ISP Matters

When ISP is violated:
- **Unnecessary dependencies**: Classes are forced to implement methods they don't need
- **Tight coupling**: Changes to unused methods affect all implementers
- **Interface pollution**: Interfaces become bloated with unrelated methods
- **Hard to maintain**: Adding new features requires changing many unrelated classes
- **Violates LSP**: Classes might throw exceptions for methods they don't support

When ISP is followed:
- **Focused interfaces**: Each interface has a single, clear purpose
- **Loose coupling**: Classes only depend on what they actually use
- **Easy to extend**: New features can add new interfaces without affecting existing code
- **Better testability**: Mocking becomes simpler with smaller interfaces
- **Flexible design**: Classes can implement only the interfaces they need

### The Core Concept

Think of ISP like a restaurant menu:
- **Bad**: One giant menu with everything (appetizers, main courses, desserts, drinks, catering, etc.)
- **Good**: Separate menus for different needs (dinner menu, dessert menu, drinks menu, catering menu)

Similarly, in code:
- **Bad**: One interface with 20 methods for different purposes
- **Good**: Multiple focused interfaces, each with a few related methods

### Real-World Flutter Example

Consider a Flutter app that works with different types of workers. Without ISP:

```dart
// ❌ BAD: Violates ISP - one fat interface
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
    // ❌ Developer doesn't design, but forced to implement
    throw UnsupportedOperationException('Developers don't design');
  }
  
  @override
  void manage() {
    // ❌ Developer doesn't manage, but forced to implement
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
    // ❌ Designer doesn't code, but forced to implement
    throw UnsupportedOperationException('Designers don't code');
  }
  
  @override
  void design() { /* ... */ }
  
  @override
  void manage() {
    // ❌ Designer doesn't manage, but forced to implement
    throw UnsupportedOperationException('Designers don't manage');
  }
  
  @override
  void test() {
    // ❌ Designer doesn't test, but forced to implement
    throw UnsupportedOperationException('Designers don't test');
  }
}
```

With ISP, we segregate the interface:

```dart
// ✅ GOOD: Follows ISP - segregated interfaces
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
  // ✅ Only implements what it needs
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
  // ✅ Only implements what it needs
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
  // ✅ Only implements what it needs
}
```

## Fat Interface Problems

A "fat interface" is an interface that has too many methods, forcing implementing classes to provide implementations (or throw exceptions) for methods they don't need.

### Problems with Fat Interfaces

1. **Interface Pollution**: Too many unrelated methods in one interface
2. **Forced Implementations**: Classes must implement methods they don't use
3. **Exception Throwing**: Classes throw exceptions for unsupported methods (violates LSP)
4. **Tight Coupling**: Changes to one method affect all implementers
5. **Hard to Test**: Mocking becomes complex with many methods

### Example: Document Operations

```dart
// ❌ BAD: Fat interface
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
    // ❌ Read-only documents can't save
    throw UnsupportedOperationException('Read-only document');
  }
  
  @override
  void delete() {
    // ❌ Read-only documents can't delete
    throw UnsupportedOperationException('Read-only document');
  }
  
  @override
  void print() { /* ... */ }
  
  @override
  void email() { /* ... */ }
  
  @override
  void fax() {
    // ❌ Maybe not supported
    throw UnsupportedOperationException('Fax not supported');
  }
  
  @override
  void scan() {
    // ❌ Not applicable
    throw UnsupportedOperationException('Cannot scan read-only document');
  }
  
  @override
  void edit() {
    // ❌ Read-only documents can't be edited
    throw UnsupportedOperationException('Read-only document');
  }
  
  @override
  void view() { /* ... */ }
}
```

**Problems:**
- ReadOnlyDocument is forced to implement methods it doesn't support
- Many methods throw exceptions (violates LSP)
- Adding new document types requires implementing all methods
- Testing is difficult due to many exception-throwing methods

## Interface Segregation Through Splitting

The solution is to split the fat interface into smaller, focused interfaces.

### Refactored Solution

```dart
// ✅ GOOD: Segregated interfaces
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

// Composed interfaces for common use cases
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
  // ✅ Only implements what it needs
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
  // ✅ Implements all needed methods
}
```

### Benefits of Segregation

1. **Classes implement only what they need**: No forced implementations
2. **No exception throwing**: All implemented methods actually work
3. **Easy to extend**: New document types implement only relevant interfaces
4. **Better testing**: Mock only the interfaces you need
5. **Clear contracts**: Each interface has a single, clear purpose

## ISP in Flutter/Dart

### Example 1: Widget Interfaces

```dart
// ❌ BAD: Fat interface for widgets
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
    // ❌ Text widget doesn't support long press
    throw UnsupportedOperationException();
  }
  
  @override
  void onDragStart() {
    // ❌ Not supported
    throw UnsupportedOperationException();
  }
  
  // ... many more exceptions
}
```

**Solution:**
```dart
// ✅ GOOD: Segregated widget interfaces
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
  // ✅ Only implements what it needs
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
  // ✅ Implements all needed interfaces
}
```

### Example 2: Repository Pattern

```dart
// ❌ BAD: Fat repository interface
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
  // Must implement all methods, even if not applicable
  @override
  void exportToCsv() {
    // ❌ Not really applicable for in-memory
    throw UnsupportedOperationException();
  }
  
  @override
  void sync() {
    // ❌ In-memory doesn't sync
    throw UnsupportedOperationException();
  }
  
  // ... many exceptions
}
```

**Solution:**
```dart
// ✅ GOOD: Segregated repository interfaces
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

// Composed interfaces
abstract class CrudRepository<T> implements ReadableRepository<T>, WritableRepository<T> {}

abstract class FullRepository<T> implements CrudRepository<T>, ExportableRepository<T>, ImportableRepository<T>, SyncableRepository, BackupableRepository {}

class InMemoryRepository<T> implements CrudRepository<T> {
  final List<T> _items = [];
  
  @override
  T? findById(int id) {
    // Implementation
  }
  
  @override
  List<T> findAll() {
    return List.unmodifiable(_items);
  }
  
  @override
  List<T> search(String query) {
    // Implementation
  }
  
  @override
  List<T> filter(Map<String, dynamic> criteria) {
    // Implementation
  }
  
  @override
  void save(T entity) {
    _items.add(entity);
  }
  
  @override
  void update(T entity) {
    // Implementation
  }
  
  @override
  void delete(int id) {
    // Implementation
  }
  
  @override
  void deleteAll() {
    _items.clear();
  }
  // ✅ Only implements what it needs
}

class DatabaseRepository<T> implements FullRepository<T> {
  // Implements all interfaces
  // ✅ Appropriate for database repositories
}
```

### Example 3: State Management

```dart
// ❌ BAD: Fat state management interface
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
    // ❌ Simple state manager doesn't persist
    throw UnsupportedOperationException();
  }
  
  @override
  void undo() {
    // ❌ Doesn't support undo
    throw UnsupportedOperationException();
  }
  
  // ... many exceptions
}
```

**Solution:**
```dart
// ✅ GOOD: Segregated state management interfaces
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

// Composed interfaces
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
    // Implementation
  }
  
  void _notifySubscribers() {
    for (final subscriber in _subscribers) {
      subscriber(_state);
    }
  }
  // ✅ Only implements what it needs
}
```

## Best Practices

### 1. Keep Interfaces Small and Focused

Each interface should have a single, clear responsibility. If you need "and" to describe what an interface does, it might be too large.

```dart
// ❌ Too large
abstract class DocumentOperations {
  void open();
  void save();
  void print();
  void email();
  void fax();
}

// ✅ Better - segregated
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

### 2. Use Interface Composition

Create composed interfaces for common combinations:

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

// Composed interface for common use case
abstract class ReadWriteDeleteable implements Readable, Writable, Deletable {}
```

### 3. Avoid Empty Implementations

If a class doesn't need a method, it shouldn't implement that interface. Use interface segregation instead.

```dart
// ❌ Bad
class ReadOnlyFile implements File {
  @override
  void write(String data) {
    // Empty or throws exception
  }
}

// ✅ Good
class ReadOnlyFile implements Readable {
  // No write method needed
}
```

### 4. Design for Clients, Not Implementations

Think about what clients actually need, not what seems convenient to put in one interface.

```dart
// ❌ Thinking about implementation
abstract class Worker {
  void work();
  void eat();
  void sleep();
  void code();
  void design();
}

// ✅ Thinking about clients
void processWorkers(List<Workable> workers) {
  // Only needs work() method
}

void feedHumans(List<Eatable> humans) {
  // Only needs eat() method
}
```

### 5. Use Dependency Inversion with ISP

Combine ISP with DIP for better design:

```dart
// High-level module depends on abstractions
class DocumentProcessor {
  final Readable _reader;
  final Writable _writer;
  
  DocumentProcessor(this._reader, this._writer);
  
  void process() {
    final data = _reader.read();
    // Process data
    _writer.write(data);
  }
}

// ✅ Only depends on what it needs
```

## Common Mistakes

### 1. Over-Segregation

Don't create an interface for every single method. Find the right balance.

```dart
// ❌ Over-segregated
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

### 2. Creating Interfaces Too Early

Don't create interfaces before you know what clients actually need.

```dart
// ❌ Premature interface creation
abstract class IUserRepository {
  // Created before knowing what's needed
}

// ✅ Create interfaces when you know the needs
// Start with concrete implementations, then extract interfaces
```

### 3. Ignoring Interface Composition

Don't forget that interfaces can extend other interfaces.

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

## Summary

The Interface Segregation Principle ensures that:
- **Interfaces are focused**: Each interface has a single, clear purpose
- **Classes implement only what they need**: No forced implementations
- **No exception throwing**: All implemented methods actually work
- **Loose coupling**: Classes only depend on what they use
- **Easy to extend**: New features can add new interfaces without affecting existing code

Key takeaways:
- **Split fat interfaces** into smaller, focused ones
- **Use interface composition** for common combinations
- **Think from client's perspective**: What do clients actually need?
- **Avoid empty implementations**: If not needed, don't implement
- **Balance is key**: Don't over-segregate or under-segregate

Remember: **Clients should not depend on methods they do not use.**
