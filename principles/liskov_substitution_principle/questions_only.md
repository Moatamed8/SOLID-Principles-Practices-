# Questions: Liskov Substitution Principle

## Understanding LSP Fundamentals

### Question 1: What is the Liskov Substitution Principle?

Provide a clear definition and explain what substitutability means in practice.

---

### Question 2: Why is LSP important in object-oriented design?

Explain the benefits of following LSP and the problems that arise when it's violated.

---

### Question 3: Explain the difference between structural subtyping and behavioral subtyping.

Why does LSP require behavioral subtyping, not just structural?

---

## Substitutability Requirements

### Question 4: What are the key requirements for a subclass to properly substitute its base class?

List all the requirements and explain each one with examples.

---

### Question 5: Explain preconditions and postconditions with examples.

What are the LSP rules regarding preconditions and postconditions in subclasses?

---

### Question 6: What does it mean for return types to be covariant?

Provide examples showing how covariant return types work and why they're allowed in LSP.

---

## Behavioral Subtyping

### Question 7: Explain the Rectangle-Square problem and how it violates LSP.

Provide multiple solutions to this classic problem.

---

### Question 8: Refactor the following code to follow LSP:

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

---

### Question 9: What is the difference between "is-a" and "behaves-like-a" relationships?

How does this distinction relate to LSP?

---

## Common LSP Violations

### Question 10: Identify and fix the LSP violation in this code:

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

---

### Question 11: How does LSP relate to exception handling?

What are the rules for exceptions in subclasses according to LSP?

---

### Question 12: What is the problem with returning null when the base class doesn't?

Provide an example and show how to fix it.

---

### Question 13: Explain why changing behavior in unexpected ways violates LSP.

Give examples of unexpected behavior changes and how to prevent them.

---

## Flutter-Specific Examples

### Question 14: Design a Flutter widget hierarchy that follows LSP.

Create a widget system where subclasses can be safely substituted for base classes.

---

### Question 15: Refactor this Flutter state management code to follow LSP:

```dart
abstract class StateManager {
  void updateState(Map<String, dynamic> newState) {
    // Synchronous update
    _state = newState;
  }
}

class AsyncStateManager extends StateManager {
  @override
  void updateState(Map<String, dynamic> newState) {
    // Asynchronous update
    Future.microtask(() => _state = newState);
  }
}
```

---

### Question 16: How would you design a repository pattern that follows LSP?

Create a repository hierarchy where different implementations (in-memory, database, network) can be safely substituted.

---

## Advanced Topics

### Question 17: What are invariants in the context of LSP?

Explain how subclasses must preserve invariants from the base class.

---

### Question 18: How does LSP relate to the Design by Contract principle?

Explain the relationship between LSP and contract-based programming.

---

### Question 19: What are the trade-offs between following LSP strictly and practical design needs?

Discuss scenarios where strict LSP adherence might conflict with other design goals.

---

### Question 20: How can you test that a subclass properly follows LSP?

Provide testing strategies to verify substitutability.

---

## Additional Practice Questions

### Question 21: Refactor this collection hierarchy to follow LSP:

```dart
abstract class Collection {
  void add(Object item);
  Object get(int index);
}

class ListCollection implements Collection {
  // Implementation
}

class SetCollection implements Collection {
  // How should this work?
}
```

---

### Question 22: Explain why the "is-a" relationship alone is not sufficient for LSP.

Provide examples where "is-a" is true but LSP is violated.

---

### Question 23: How would you handle a situation where a subclass needs to do less than the base class?

For example, a read-only file that extends a read-write file class.

---

### Question 24: What is the relationship between LSP and the Interface Segregation Principle?

How do these two principles work together?

---

### Question 25: Design a payment processing system that follows LSP.

Create a hierarchy where different payment methods (credit card, PayPal, crypto) can be safely substituted.

