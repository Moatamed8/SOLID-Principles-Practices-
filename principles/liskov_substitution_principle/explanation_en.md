# Liskov Substitution Principle (LSP)

## Understanding LSP Fundamentals

The Liskov Substitution Principle (LSP) is the third of the five SOLID principles. It was introduced by Barbara Liskov in 1987 and states that:

> **Objects of a superclass should be replaceable with objects of its subclasses without breaking the application.**

In simpler terms, if you have a base class and a derived class, you should be able to use the derived class anywhere you use the base class without causing errors or unexpected behavior.

### Why LSP Matters

When LSP is violated:
- **Unpredictable behavior**: Code using the base class might fail when a subclass is substituted
- **Hard to reason about**: Developers can't trust that subclasses will work as expected
- **Testing becomes difficult**: Tests that pass for the base class might fail for subclasses
- **Breaks polymorphism**: One of the core benefits of OOP is lost

When LSP is followed:
- **Reliable substitution**: Subclasses can be used anywhere the base class is expected
- **Predictable behavior**: Code behaves consistently regardless of which subclass is used
- **Easier testing**: Tests for base class work for all subclasses
- **True polymorphism**: Objects can be interchanged safely

### The Core Concept

Think of LSP like a real-world contract:
- **Base class defines a contract**: "I can do X"
- **Subclasses must honor that contract**: "I can also do X (and maybe more)"
- **Subclasses cannot weaken the contract**: They can't do less than the base class promises

### Real-World Flutter Example

Consider a Flutter app that works with different types of files. Without LSP:

```dart
// ❌ BAD: Violates LSP - subclasses don't honor the contract
abstract class File {
  void read() {
    // Base implementation
  }
  
  void write(String data) {
    // Base implementation
  }
}

class ReadOnlyFile extends File {
  @override
  void read() {
    // OK - can read
  }
  
  @override
  void write(String data) {
    throw UnsupportedOperationException('Read-only files cannot be written');
    // ❌ Violates LSP: Base class allows write, but subclass throws exception
  }
}

// This breaks!
void processFile(File file) {
  file.read(); // OK
  file.write('data'); // ❌ Throws exception for ReadOnlyFile!
}
```

The problem: Code that works with `File` expects to be able to write, but `ReadOnlyFile` breaks that expectation.

With LSP, we fix this:

```dart
// ✅ GOOD: Follows LSP - subclasses honor the contract
abstract class ReadableFile {
  void read();
}

abstract class WritableFile extends ReadableFile {
  void write(String data);
}

class RegularFile implements WritableFile {
  @override
  void read() {
    // Read implementation
  }
  
  @override
  void write(String data) {
    // Write implementation
  }
}

class ReadOnlyFile implements ReadableFile {
  @override
  void read() {
    // Read implementation
  }
  // No write method - this is fine!
}

// Now this works correctly
void processWritableFile(WritableFile file) {
  file.read(); // OK
  file.write('data'); // OK - only WritableFile instances
}

void processReadableFile(ReadableFile file) {
  file.read(); // OK - works for both RegularFile and ReadOnlyFile
}
```

## Substitutability Requirements

For a subclass to properly substitute its base class, it must meet several requirements:

### 1. Method Signatures Must Be Compatible

Subclasses cannot change method signatures in ways that break compatibility.

```dart
// ❌ BAD: Violates LSP - incompatible signatures
abstract class Shape {
  void draw(int x, int y);
}

class Circle extends Shape {
  @override
  void draw(int x, int y, int radius) {
    // ❌ Different signature - requires radius parameter
    // This breaks code expecting Shape.draw(x, y)
  }
}

// ✅ GOOD: Follows LSP - compatible signatures
abstract class Shape {
  void draw(int x, int y);
}

class Circle extends Shape {
  final int radius;
  
  Circle(this.radius);
  
  @override
  void draw(int x, int y) {
    // Uses instance radius - signature is compatible
    // Implementation uses radius from constructor
  }
}
```

### 2. Return Types Must Be Covariant

Subclasses can return more specific types (covariant return types).

```dart
// ✅ GOOD: Covariant return types are allowed
abstract class Animal {
  Animal getOffspring();
}

class Dog extends Animal {
  @override
  Dog getOffspring() {
    // ✅ Can return more specific type (Dog instead of Animal)
    return Dog();
  }
}

class Cat extends Animal {
  @override
  Cat getOffspring() {
    // ✅ Can return more specific type (Cat instead of Animal)
    return Cat();
  }
}
```

### 3. Preconditions Cannot Be Strengthened

Subclasses cannot impose stricter requirements than the base class.

```dart
// ❌ BAD: Strengthens preconditions
abstract class BankAccount {
  void withdraw(double amount) {
    // Base class allows any positive amount
    if (amount > 0) {
      // withdraw
    }
  }
}

class SavingsAccount extends BankAccount {
  @override
  void withdraw(double amount) {
    // ❌ Violates LSP: Requires amount >= 100
    // Base class allows any positive amount, but this strengthens the requirement
    if (amount >= 100) {
      // withdraw
    } else {
      throw ArgumentError('Minimum withdrawal is 100');
    }
  }
}

// Code that works with BankAccount might fail with SavingsAccount
void withdrawMoney(BankAccount account, double amount) {
  account.withdraw(50); // ❌ Fails for SavingsAccount but works for BankAccount
}
```

**Solution:**
```dart
// ✅ GOOD: Doesn't strengthen preconditions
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
    // ✅ Same precondition as base class
    if (amount > 0) {
      // Additional validation is OK as long as base precondition is met
      if (amount < 100 && _balance - amount < _minimumBalance) {
        throw ArgumentError('Would violate minimum balance');
      }
      // withdraw
    }
  }
}
```

### 4. Postconditions Cannot Be Weakened

Subclasses must fulfill at least the same promises as the base class.

```dart
// ❌ BAD: Weakens postconditions
abstract class Database {
  void save(String data) {
    // Base class guarantees: data is saved and persisted
    // Postcondition: data is permanently stored
  }
}

class InMemoryDatabase extends Database {
  @override
  void save(String data) {
    // ❌ Violates LSP: Data is not persisted
    // Postcondition is weaker - data might be lost
    _memory.add(data);
    // Data is lost when program exits
  }
}
```

**Solution:**
```dart
// ✅ GOOD: Maintains postconditions
abstract class Database {
  void save(String data) {
    // Base class guarantees: data is saved
  }
}

class PersistentDatabase extends Database {
  @override
  void save(String data) {
    // ✅ Same postcondition: data is saved
    _saveToDisk(data);
  }
}

// InMemoryDatabase should not extend Database
// Instead, create a separate hierarchy
abstract class DataStore {
  void save(String data);
}

class InMemoryDataStore implements DataStore {
  @override
  void save(String data) {
    _memory.add(data);
    // Clear contract: data is stored in memory (not persisted)
  }
}
```

### 5. Exception Types Must Be Compatible

Subclasses cannot throw exceptions that the base class doesn't throw.

```dart
// ❌ BAD: Throws exceptions not in base class contract
abstract class FileReader {
  String read() {
    // Base class might throw IOException
    return _readFromFile();
  }
}

class NetworkFileReader extends FileReader {
  @override
  String read() {
    // ❌ Violates LSP: Throws NetworkException
    // Base class doesn't declare this exception
    if (!_isConnected()) {
      throw NetworkException('Not connected');
    }
    return _readFromNetwork();
  }
}
```

**Solution:**
```dart
// ✅ GOOD: Exception types are compatible
abstract class FileReader {
  String read() throws IOException {
    // Base class declares IOException
    return _readFromFile();
  }
}

class NetworkFileReader extends FileReader {
  @override
  String read() throws IOException {
    // ✅ Can throw IOException (or subtypes)
    // NetworkException could extend IOException
    try {
      return _readFromNetwork();
    } catch (NetworkException e) {
      throw IOException('Network error: $e');
    }
  }
}
```

## Behavioral Subtyping

LSP is about **behavioral subtyping**, not just structural subtyping. A subclass must not only have the right methods but also behave correctly.

### The Rectangle-Square Problem

This is a classic LSP violation example:

```dart
// ❌ BAD: Classic LSP violation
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
    super.setHeight(width); // ❌ Changes height too!
  }
  
  @override
  void setHeight(double height) {
    super.setHeight(height);
    super.setWidth(height); // ❌ Changes width too!
  }
}

// This breaks LSP!
void testRectangle(Rectangle rectangle) {
  rectangle.setWidth(5);
  rectangle.setHeight(4);
  assert(rectangle.getArea() == 20); // ❌ Fails for Square!
  // Square would have area = 16 (4 * 4)
}
```

**Solution:**
```dart
// ✅ GOOD: Separate inheritance or immutable design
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
  
  // Factory methods for creating modified rectangles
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

// Now both work correctly
void testShape(Shape shape) {
  final area = shape.getArea();
  // Works correctly for both Rectangle and Square
}
```

## Preconditions and Postconditions

Understanding preconditions and postconditions is crucial for LSP.

### Preconditions

**Preconditions** are requirements that must be true before a method is called.

**LSP Rule**: Subclasses cannot strengthen preconditions (make them stricter).

```dart
// Base class
abstract class PaymentProcessor {
  void processPayment(double amount) {
    // Precondition: amount > 0
    assert(amount > 0, 'Amount must be positive');
    // Process payment
  }
}

// ❌ Violates LSP: Strengthens precondition
class CreditCardProcessor extends PaymentProcessor {
  @override
  void processPayment(double amount) {
    // ❌ Precondition strengthened: now requires amount >= 10
    assert(amount >= 10, 'Minimum amount is 10');
    // This breaks code that works with base class
  }
}

// ✅ Follows LSP: Doesn't strengthen precondition
class CreditCardProcessor extends PaymentProcessor {
  @override
  void processPayment(double amount) {
    // ✅ Same precondition: amount > 0
    assert(amount > 0, 'Amount must be positive');
    
    // Additional validation is OK if it doesn't conflict
    if (amount < 10) {
      // Handle minimum differently, but don't fail the base precondition
      // Maybe add a small fee or show a warning
    }
    // Process payment
  }
}
```

### Postconditions

**Postconditions** are guarantees about the state after a method completes.

**LSP Rule**: Subclasses cannot weaken postconditions (must fulfill at least the same promises).

```dart
// Base class
abstract class Cache {
  void put(String key, String value) {
    // Postcondition: value is stored and can be retrieved
    _storage[key] = value;
  }
  
  String? get(String key) {
    // Postcondition: returns value if it exists, null otherwise
    return _storage[key];
  }
}

// ❌ Violates LSP: Weakens postcondition
class TimedCache extends Cache {
  @override
  void put(String key, String value) {
    _storage[key] = value;
    // ❌ Postcondition weakened: value might expire before retrieval
    _scheduleExpiration(key, Duration(minutes: 5));
  }
  
  @override
  String? get(String key) {
    if (_isExpired(key)) {
      return null; // ❌ Violates postcondition: value might not be retrievable
    }
    return _storage[key];
  }
}

// ✅ Follows LSP: Maintains postconditions
abstract class Cache {
  void put(String key, String value) {
    _storage[key] = value;
    // Postcondition: value is stored until explicitly removed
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
      remove(key); // ✅ Explicitly removes, maintaining contract
      return null;
    }
    return super.get(key);
  }
}
```

## Common LSP Violations

### 1. Throwing Exceptions in Subclasses

```dart
// ❌ BAD: Throwing exceptions not expected by base class
abstract class Animal {
  void makeSound() {
    // Base implementation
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
    // ❌ Violates LSP: Code expecting Animal.makeSound() will break
  }
}

// ✅ GOOD: Alternative design
abstract class Animal {
  void makeSound();
}

class Dog extends Animal {
  @override
  void makeSound() {
    print('Woof!');
  }
}

// MuteAnimal doesn't extend Animal
// Or use a different approach
abstract class Animal {
  bool canMakeSound();
  void makeSound();
}

class MuteAnimal extends Animal {
  @override
  bool canMakeSound() => false;
  
  @override
  void makeSound() {
    // ✅ No-op is OK, but check canMakeSound() first
    // Or use null object pattern
  }
}
```

### 2. Returning Null When Base Class Doesn't

```dart
// ❌ BAD: Weakening return guarantee
abstract class UserRepository {
  User getUser(int id) {
    // Base class guarantees: always returns a User
    return _users[id];
  }
}

class CachingUserRepository extends UserRepository {
  @override
  User getUser(int id) {
    // ❌ Violates LSP: Returns null when cache miss
    // Base class doesn't return null
    return _cache[id] ?? null;
  }
}

// ✅ GOOD: Maintains return guarantee
abstract class UserRepository {
  User? getUser(int id) {
    // Base class allows null
    return _users[id];
  }
}

class CachingUserRepository extends UserRepository {
  @override
  User? getUser(int id) {
    // ✅ Same return type - can return null
    return _cache[id] ?? _fetchFromDatabase(id);
  }
}
```

### 3. Changing Behavior in Unexpected Ways

```dart
// ❌ BAD: Changes behavior unexpectedly
abstract class List {
  void add(Object item) {
    // Base class adds to end
    _items.add(item);
  }
}

class SortedList extends List {
  @override
  void add(Object item) {
    // ❌ Violates LSP: Adds in sorted position, not end
    // Code expecting add() to append will break
    _insertInOrder(item);
  }
}

// ✅ GOOD: Clear contract or separate interface
abstract class List {
  void add(Object item) {
    // Contract: adds item (position may vary by implementation)
    _items.add(item);
  }
}

// Or use separate interfaces
abstract class AppendableList {
  void append(Object item);
}

abstract class SortedList {
  void insert(Object item);
}
```

## Flutter-Specific Examples

### Example 1: Widget Hierarchy

```dart
// ❌ BAD: LSP violation in widgets
abstract class ViewableWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container();
  }
  
  void show() {
    // Base class: widget can be shown
  }
}

class AlwaysVisibleWidget extends ViewableWidget {
  @override
  void show() {
    // OK
  }
}

class ConditionalWidget extends ViewableWidget {
  @override
  void show() {
    if (!_shouldShow()) {
      throw CannotShowException('Widget cannot be shown');
      // ❌ Violates LSP: Base class allows show(), this throws
    }
  }
}

// ✅ GOOD: Proper design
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

### Example 2: State Management

```dart
// ❌ BAD: LSP violation in state management
abstract class StateManager {
  void updateState(Map<String, dynamic> newState) {
    // Base class: updates state synchronously
    _state = newState;
  }
}

class AsyncStateManager extends StateManager {
  @override
  void updateState(Map<String, dynamic> newState) {
    // ❌ Violates LSP: Updates asynchronously
    // Code expecting synchronous update will break
    Future.microtask(() => _state = newState);
  }
}

// ✅ GOOD: Clear contract
abstract class StateManager {
  Future<void> updateState(Map<String, dynamic> newState);
  // Contract: updates state (may be async)
}

class SyncStateManager implements StateManager {
  @override
  Future<void> updateState(Map<String, dynamic> newState) async {
    _state = newState;
    // ✅ Returns Future even though it's synchronous
  }
}

class AsyncStateManager implements StateManager {
  @override
  Future<void> updateState(Map<String, dynamic> newState) async {
    await Future.microtask(() => _state = newState);
    // ✅ Clear contract: returns Future
  }
}
```

### Example 3: Repository Pattern

```dart
// ❌ BAD: LSP violation in repository
abstract class Repository<T> {
  T findById(int id) {
    // Base class: always returns T
    return _items[id];
  }
}

class CachingRepository<T> extends Repository<T> {
  @override
  T findById(int id) {
    // ❌ Violates LSP: Returns null when not in cache
    return _cache[id] ?? null; // null is not T
  }
}

// ✅ GOOD: Proper null handling
abstract class Repository<T> {
  T? findById(int id) {
    // Base class: can return null
    return _items[id];
  }
}

class CachingRepository<T> extends Repository<T> {
  @override
  T? findById(int id) {
    // ✅ Same return type - can return null
    return _cache[id] ?? _fetchFromSource(id);
  }
  
  T? _fetchFromSource(int id) {
    // Fetch and cache
  }
}
```

## Best Practices

### 1. Design by Contract

- Clearly define contracts (preconditions, postconditions, invariants)
- Document what methods promise and what they require
- Use assertions or validation to enforce contracts

### 2. Favor Composition Over Inheritance

When inheritance might violate LSP, consider composition:

```dart
// Instead of inheritance that might violate LSP
class Square extends Rectangle { /* ... */ }

// Use composition
class Square {
  final Rectangle _rectangle;
  
  Square(double side) : _rectangle = Rectangle(side, side);
  
  double getArea() => _rectangle.getArea();
}
```

### 3. Use Interfaces for Behavior

Define contracts through interfaces:

```dart
abstract class Readable {
  String read();
}

abstract class Writable {
  void write(String data);
}

class File implements Readable, Writable {
  // Implements both
}

class ReadOnlyFile implements Readable {
  // Only implements Readable
}
```

### 4. Test Substitutability

Write tests that verify subclasses can be substituted:

```dart
void testSubstitutability(List<Shape> shapes) {
  for (final shape in shapes) {
    // All should work the same way
    final area = shape.getArea();
    assert(area >= 0);
  }
}
```

### 5. Avoid Overriding Methods That Shouldn't Be Overridden

If a method shouldn't have different behavior in subclasses, make it final or use composition.

## Summary

The Liskov Substitution Principle ensures that:
- **Subclasses are truly substitutable** for their base classes
- **Contracts are honored** - preconditions and postconditions are maintained
- **Polymorphism works correctly** - code using base classes works with subclasses
- **Code is predictable** - behavior is consistent across the inheritance hierarchy

Key takeaways:
- **Subclasses must honor base class contracts**
- **Preconditions cannot be strengthened**
- **Postconditions cannot be weakened**
- **Exception types must be compatible**
- **Behavioral subtyping is required**, not just structural

Remember: **Subclasses should extend behavior, not change it.**

