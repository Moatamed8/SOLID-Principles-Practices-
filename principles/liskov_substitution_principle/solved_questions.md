# Solved Questions: Liskov Substitution Principle

## Understanding LSP Fundamentals

### Question 1: What is the Liskov Substitution Principle?

**Answer:**
The Liskov Substitution Principle (LSP) states that objects of a superclass should be replaceable with objects of its subclasses without breaking the application. In other words, if you have a base class and a derived class, you should be able to use the derived class anywhere you use the base class without causing errors or unexpected behavior.

**Key points:**
- Subclasses must be substitutable for their base classes
- Code using the base class should work with any subclass
- Subclasses should extend behavior, not change it
- The principle is about behavioral subtyping, not just structural

**Example:**
```dart
// ❌ Violates LSP
abstract class Bird {
  void fly() {
    print('Flying');
  }
}

class Sparrow extends Bird {
  @override
  void fly() {
    print('Sparrow flying');
  }
}

class Penguin extends Bird {
  @override
  void fly() {
    throw UnsupportedOperationException('Penguins cannot fly');
    // ❌ Breaks LSP: Code expecting Bird.fly() will fail
  }
}

// ✅ Follows LSP
abstract class Bird {
  void move();
}

class FlyingBird extends Bird {
  void fly() {
    print('Flying');
  }
  
  @override
  void move() {
    fly();
  }
}

class Sparrow extends FlyingBird {
  @override
  void fly() {
    print('Sparrow flying');
  }
}

class Penguin extends Bird {
  @override
  void move() {
    swim();
  }
  
  void swim() {
    print('Penguin swimming');
  }
}
```

---

### Question 2: Why is LSP important in object-oriented design?

**Answer:**
LSP is crucial because it:

1. **Ensures polymorphism works correctly**: Code using base classes can trust that subclasses will work as expected

2. **Prevents unexpected failures**: Without LSP, substituting a subclass might cause errors that weren't present with the base class

3. **Makes code predictable**: Developers can reason about code behavior without knowing the specific subclass

4. **Enables safe refactoring**: You can refactor to use base class types without worrying about subclass-specific behavior

5. **Supports testing**: Tests written for base classes should work for all subclasses

**Example showing the problem:**
```dart
// ❌ Without LSP - unpredictable behavior
abstract class List {
  void add(Object item) {
    _items.add(item);
  }
}

class SortedList extends List {
  @override
  void add(Object item) {
    _insertInOrder(item); // Unexpected behavior
  }
}

void processList(List list) {
  list.add('item1');
  list.add('item2');
  // Expects items in order added, but SortedList sorts them
  // This breaks the expected behavior
}
```

**Solution:**
```dart
// ✅ With LSP - predictable behavior
abstract class List {
  void add(Object item);
  // Contract: adds item (position may vary, but clearly documented)
}

class RegularList implements List {
  @override
  void add(Object item) {
    _items.add(item); // Adds to end
  }
}

class SortedList implements List {
  @override
  void add(Object item) {
    _insertInOrder(item); // Adds in sorted position
    // Contract is clear: adds in sorted order
  }
}
```

---

### Question 3: Explain the difference between structural subtyping and behavioral subtyping.

**Answer:**
- **Structural subtyping**: A subclass has the same methods and signatures as the base class (syntax matches)
- **Behavioral subtyping**: A subclass not only has the right structure but also behaves correctly (semantics match)

LSP requires **behavioral subtyping**, not just structural.

**Example:**
```dart
// Structural subtyping only (violates LSP)
abstract class Collection {
  void add(int item);
  int get(int index);
}

class ListCollection implements Collection {
  @override
  void add(int item) {
    _items.add(item);
  }
  
  @override
  int get(int index) {
    return _items[index];
  }
}

class SetCollection implements Collection {
  @override
  void add(int item) {
    _items.add(item); // Structure matches
  }
  
  @override
  int get(int index) {
    // ❌ Behavior doesn't match: Sets don't have indices!
    // Structural subtyping exists, but behavioral doesn't
    throw UnsupportedOperationException('Sets don't support indexing');
  }
}

// Behavioral subtyping (follows LSP)
abstract class Collection {
  void add(int item);
  bool contains(int item);
}

class ListCollection implements Collection {
  @override
  void add(int item) {
    _items.add(item);
  }
  
  @override
  bool contains(int item) {
    return _items.contains(item);
  }
}

class SetCollection implements Collection {
  @override
  void add(int item) {
    _items.add(item);
  }
  
  @override
  bool contains(int item) {
    return _items.contains(item);
  }
  // ✅ Both structure and behavior match
}
```

---

## Substitutability Requirements

### Question 4: What are the key requirements for a subclass to properly substitute its base class?

**Answer:**
The key requirements are:

1. **Method signatures must be compatible**: Subclasses cannot change method signatures in ways that break compatibility

2. **Return types must be covariant**: Subclasses can return more specific types (covariant return types)

3. **Preconditions cannot be strengthened**: Subclasses cannot impose stricter requirements than the base class

4. **Postconditions cannot be weakened**: Subclasses must fulfill at least the same promises as the base class

5. **Exception types must be compatible**: Subclasses cannot throw exceptions that the base class doesn't throw

6. **Invariants must be preserved**: Properties that are always true for the base class must remain true for subclasses

**Example demonstrating these requirements:**
```dart
// Base class
abstract class BankAccount {
  double balance = 0;
  
  // Precondition: amount > 0
  // Postcondition: balance increased by amount
  void deposit(double amount) {
    assert(amount > 0, 'Amount must be positive');
    balance += amount;
  }
  
  // Precondition: amount > 0 and amount <= balance
  // Postcondition: balance decreased by amount
  void withdraw(double amount) {
    assert(amount > 0, 'Amount must be positive');
    assert(amount <= balance, 'Insufficient funds');
    balance -= amount;
  }
}

// ✅ Good subclass - follows all requirements
class SavingsAccount extends BankAccount {
  // ✅ Same preconditions
  @override
  void deposit(double amount) {
    assert(amount > 0, 'Amount must be positive'); // Same precondition
    balance += amount; // Same postcondition
    // Can add bonus interest, but doesn't weaken postcondition
  }
  
  @override
  void withdraw(double amount) {
    assert(amount > 0, 'Amount must be positive'); // Same precondition
    assert(amount <= balance, 'Insufficient funds'); // Same precondition
    balance -= amount; // Same postcondition
    // Can add withdrawal fee, but postcondition still met
  }
}

// ❌ Bad subclass - violates requirements
class RestrictedAccount extends BankAccount {
  @override
  void deposit(double amount) {
    // ❌ Strengthens precondition: requires amount >= 100
    assert(amount >= 100, 'Minimum deposit is 100');
    balance += amount;
  }
  
  @override
  void withdraw(double amount) {
    // ❌ Strengthens precondition: requires amount >= 50
    assert(amount >= 50, 'Minimum withdrawal is 50');
    balance -= amount;
  }
}
```

---

### Question 5: Explain preconditions and postconditions with examples.

**Answer:**
- **Preconditions**: Requirements that must be true before a method is called. LSP rule: Subclasses cannot strengthen preconditions (make them stricter).
- **Postconditions**: Guarantees about the state after a method completes. LSP rule: Subclasses cannot weaken postconditions (must fulfill at least the same promises).

**Example:**
```dart
// Base class
abstract class Stack<T> {
  // Precondition: none (can push anytime)
  // Postcondition: item is on top of stack
  void push(T item) {
    _items.add(item);
  }
  
  // Precondition: stack is not empty
  // Postcondition: top item is removed and returned
  T pop() {
    if (_items.isEmpty) {
      throw StateError('Stack is empty');
    }
    return _items.removeLast();
  }
}

// ❌ Violates LSP: Strengthens precondition
class BoundedStack<T> extends Stack<T> {
  final int maxSize;
  
  BoundedStack(this.maxSize);
  
  @override
  void push(T item) {
    // ❌ Strengthens precondition: requires stack.size < maxSize
    if (_items.length >= maxSize) {
      throw StateError('Stack is full');
    }
    super.push(item);
  }
}

// ✅ Follows LSP: Doesn't strengthen precondition
class BoundedStack<T> extends Stack<T> {
  final int maxSize;
  
  BoundedStack(this.maxSize);
  
  @override
  void push(T item) {
    // ✅ Same precondition: none
    // Can check capacity, but doesn't fail the base precondition
    if (_items.length >= maxSize) {
      // Handle gracefully without breaking contract
      _items.removeFirst(); // Remove oldest
    }
    super.push(item); // Same postcondition: item is on top
  }
}
```

---

## Behavioral Subtyping

### Question 6: Explain the Rectangle-Square problem and how it violates LSP.

**Answer:**
The Rectangle-Square problem is a classic LSP violation. Mathematically, a square is a rectangle, but in code, making Square extend Rectangle violates LSP because they have incompatible behavioral contracts.

**The Problem:**
```dart
// ❌ Violates LSP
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

// This breaks!
void testRectangle(Rectangle rectangle) {
  rectangle.setWidth(5);
  rectangle.setHeight(4);
  // Expects area = 20
  assert(rectangle.getArea() == 20); // ❌ Fails for Square (would be 16)
}
```

**Why it violates LSP:**
- Code using Rectangle expects that setting width and height independently works
- Square breaks this expectation by maintaining width == height
- The behavioral contract is different, even though the structure is similar

**Solutions:**
```dart
// Solution 1: Separate inheritance hierarchy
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
}

class Square extends Shape {
  final double side;
  
  Square(this.side);
  
  @override
  double getArea() {
    return side * side;
  }
}

// Solution 2: Immutable design
class Rectangle {
  final double width;
  final double height;
  
  Rectangle(this.width, this.height);
  
  Rectangle withWidth(double width) {
    return Rectangle(width, height);
  }
  
  Rectangle withHeight(double height) {
    return Rectangle(width, height);
  }
  
  double getArea() {
    return width * height;
  }
}

class Square {
  final double side;
  
  Square(this.side);
  
  Square withSide(double side) {
    return Square(side);
  }
  
  double getArea() {
    return side * side;
  }
}

// Solution 3: Composition
class Square {
  final Rectangle _rectangle;
  
  Square(double side) : _rectangle = Rectangle(side, side);
  
  double getArea() => _rectangle.getArea();
}
```

---

### Question 7: Refactor the following code to follow LSP:

```dart
abstract class Animal {
  void makeSound() {
    print('Animal makes sound');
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
    throw UnsupportedOperationException('Cannot make sound');
  }
}
```

**Answer:**
The violation here is that `MuteAnimal` throws an exception when `makeSound()` is called, breaking the contract that `Animal.makeSound()` should work.

**Solution:**
```dart
// ✅ Follows LSP
abstract class Animal {
  bool canMakeSound();
  void makeSound();
}

class Dog extends Animal {
  @override
  bool canMakeSound() => true;
  
  @override
  void makeSound() {
    print('Woof!');
  }
}

class MuteAnimal extends Animal {
  @override
  bool canMakeSound() => false;
  
  @override
  void makeSound() {
    // ✅ No-op is acceptable - check canMakeSound() first
    // Or use null object pattern
  }
}

// Usage
void makeAnimalSound(Animal animal) {
  if (animal.canMakeSound()) {
    animal.makeSound();
  } else {
    print('This animal cannot make sounds');
  }
}

// Alternative: Separate hierarchy
abstract class SoundMakingAnimal {
  void makeSound();
}

class Dog extends SoundMakingAnimal {
  @override
  void makeSound() {
    print('Woof!');
  }
}

abstract class Animal {
  void move();
}

class MuteAnimal extends Animal {
  @override
  void move() {
    print('Moving silently');
  }
}
```

---

## Common LSP Violations

### Question 8: Identify and fix the LSP violation in this code:

```dart
abstract class Database {
  void save(String data) {
    print('Saving to database: $data');
    // Postcondition: data is permanently stored
  }
}

class InMemoryDatabase extends Database {
  @override
  void save(String data) {
    print('Saving to memory: $data');
    _memory.add(data);
    // Postcondition violated: data is not permanently stored
  }
}
```

**Answer:**
The violation is that `InMemoryDatabase` weakens the postcondition. The base class promises permanent storage, but the subclass only stores in memory (temporary).

**Solution:**
```dart
// ✅ Follows LSP
abstract class Database {
  void save(String data);
  // Contract: saves data (persistence may vary by implementation)
}

class PersistentDatabase implements Database {
  @override
  void save(String data) {
    print('Saving to disk: $data');
    _saveToDisk(data);
    // Postcondition: data is permanently stored
  }
}

// InMemoryDatabase doesn't extend Database
// Instead, use a separate hierarchy or interface
abstract class DataStore {
  void save(String data);
}

class InMemoryDataStore implements DataStore {
  @override
  void save(String data) {
    print('Saving to memory: $data');
    _memory.add(data);
    // Clear contract: data stored in memory (not persisted)
  }
}

// Or make the contract explicit
abstract class Database {
  void save(String data);
  bool isPersistent(); // Makes contract clear
}

class PersistentDatabase implements Database {
  @override
  bool isPersistent() => true;
  
  @override
  void save(String data) {
    _saveToDisk(data);
  }
}

class InMemoryDatabase implements Database {
  @override
  bool isPersistent() => false; // Clear about behavior
  
  @override
  void save(String data) {
    _memory.add(data);
  }
}
```

---

### Question 9: How does LSP relate to exception handling?

**Answer:**
LSP requires that subclasses cannot throw exceptions that the base class doesn't declare. Subclasses can throw the same exceptions or subtypes of declared exceptions, but not new exception types.

**Example:**
```dart
// ❌ Violates LSP: Throws new exception type
abstract class FileReader {
  String read() {
    // Base class might throw IOException
    return _readFromFile();
  }
}

class NetworkFileReader extends FileReader {
  @override
  String read() {
    // ❌ Throws NetworkException - not declared by base class
    if (!_isConnected()) {
      throw NetworkException('Not connected');
    }
    return _readFromNetwork();
  }
}

// ✅ Follows LSP: Compatible exceptions
abstract class FileReader {
  String read() throws IOException {
    // Base class declares IOException
    return _readFromFile();
  }
}

class NetworkFileReader extends FileReader {
  @override
  String read() throws IOException {
    // ✅ Can throw IOException or subtypes
    try {
      return _readFromNetwork();
    } on NetworkException catch (e) {
      // Wrap in declared exception type
      throw IOException('Network error: ${e.message}');
    }
  }
}

// Or make NetworkException extend IOException
class NetworkException extends IOException {
  NetworkException(String message) : super(message);
}

class NetworkFileReader extends FileReader {
  @override
  String read() throws IOException {
    // ✅ NetworkException is a subtype of IOException
    if (!_isConnected()) {
      throw NetworkException('Not connected');
    }
    return _readFromNetwork();
  }
}
```

---

### Question 10: Design a Flutter widget hierarchy that follows LSP.

**Answer:**
Here's a design that follows LSP:

```dart
// ✅ Follows LSP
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

class AlwaysVisibleWidget extends ViewableWidget {
  @override
  bool canShow() => true;
  
  @override
  Widget buildContent(BuildContext context) {
    return Container(
      child: Text('Always visible'),
    );
  }
}

class ConditionalWidget extends ViewableWidget {
  final bool shouldShow;
  
  ConditionalWidget(this.shouldShow);
  
  @override
  bool canShow() => shouldShow;
  
  @override
  Widget buildContent(BuildContext context) {
    return Container(
      child: Text('Conditionally visible'),
    );
  }
}

// Usage
void showWidget(ViewableWidget widget) {
  // ✅ Can safely use any ViewableWidget
  // All honor the contract: canShow() and build() work correctly
  runApp(MaterialApp(
    home: Scaffold(
      body: widget,
    ),
  ));
}
```

**Key points:**
- All subclasses honor the `canShow()` contract
- `build()` works correctly for all subclasses
- No subclasses throw unexpected exceptions
- Behavior is predictable and substitutable

