# 🎯 Dart Programming Crash Course
### From Beginner to Intermediate — Practical, Clean & Structured

---

## Table of Contents

1. [Introduction to Dart](#1-introduction-to-dart)
2. [Setup & Basics](#2-setup--basics)
3. [Control Flow](#3-control-flow)
4. [Functions](#4-functions)
5. [Collections](#5-collections)
6. [Null Safety](#6-null-safety)
7. [Object-Oriented Programming](#7-object-oriented-programming)
8. [Asynchronous Programming](#8-asynchronous-programming)
9. [Error Handling](#9-error-handling)
10. [File Structure & Best Practices](#10-file-structure--best-practices)
11. [Final Project](#11-final-project--cli-student-grade-manager)
12. [Summary & Next Steps](#12-summary--next-steps)

---

## 1. Introduction to Dart

### What is Dart?

Dart is a modern, strongly-typed, object-oriented programming language developed by **Google**. It was designed to be fast, productive, and easy to learn — especially for developers coming from Java, JavaScript, or C#.

Dart compiles to native machine code (for performance) or JavaScript (for web). It has a clean syntax, sound null safety, and excellent tooling.

### Where is Dart Used?

| Platform | Tool/Framework |
|---|---|
| Mobile (iOS & Android) | Flutter |
| Web | Dart compiled to JS |
| Backend/Server | Dart CLI, shelf package |
| Desktop | Flutter Desktop |
| Scripts & Tools | Dart CLI scripts |

The biggest reason to learn Dart today is **Flutter** — Google's UI framework for building cross-platform apps from a single codebase.

### Why Dart?

- Easy to read and write
- Strongly typed with type inference
- Sound null safety (fewer runtime crashes)
- Fast (AOT + JIT compiled)
- Great standard library

---

## 2. Setup & Basics

### Installing Dart

**Option 1 — Install Dart SDK directly:**
1. Visit [dart.dev/get-dart](https://dart.dev/get-dart)
2. Follow the steps for your OS (Windows, macOS, Linux)
3. Verify installation: `dart --version`

**Option 2 — Install Flutter (includes Dart):**
If you plan to use Flutter, installing Flutter automatically includes the Dart SDK.

**Option 3 — Try Online:**
Use [DartPad](https://dartpad.dev) — a free browser-based Dart editor. No installation needed. Great for practicing.

---

### Hello, World!

Every Dart program starts with a `main()` function — this is the entry point.

```dart
void main() {
  print('Hello, World!');
}
```

**Output:**
```
Hello, World!
```

- `void` means the function returns nothing.
- `print()` outputs text to the console.
- Statements end with a semicolon `;`.

---

### Variables & Data Types

Dart is **statically typed**, but you can use `var` to let Dart infer the type automatically.

#### Declaring Variables

```dart
void main() {
  // Explicit type
  String name = 'Alice';
  int age = 25;
  double height = 5.7;
  bool isStudent = true;

  // Type inference with var
  var city = 'Mumbai';       // Dart infers String
  var score = 98;            // Dart infers int

  // Constant values
  const pi = 3.14159;        // Compile-time constant
  final today = DateTime.now(); // Runtime constant (set once)

  print('$name is $age years old and lives in $city.');
}
```

**Output:**
```
Alice is 25 years old and lives in Mumbai.
```

#### Core Data Types

| Type | Example | Description |
|---|---|---|
| `int` | `42` | Whole numbers |
| `double` | `3.14` | Decimal numbers |
| `String` | `'Hello'` | Text |
| `bool` | `true / false` | Boolean |
| `dynamic` | any value | No type checking (avoid when possible) |
| `var` | inferred | Dart infers the type |

#### String Features

```dart
void main() {
  String firstName = 'John';
  String lastName = 'Doe';

  // Concatenation
  String fullName = firstName + ' ' + lastName;

  // String interpolation (preferred)
  print('Full name: $fullName');
  print('Name length: ${fullName.length}');

  // Multi-line string
  String message = '''
  Hello,
  Welcome to Dart!
  ''';
  print(message);
}
```

#### `const` vs `final`

```dart
void main() {
  const gravity = 9.8;         // Known at compile time, cannot change
  final loginTime = DateTime.now(); // Set once at runtime, cannot change

  // gravity = 10;   // ERROR — const cannot be reassigned
  // loginTime = DateTime.now();  // ERROR — final cannot be reassigned
}
```

---

### ✏️ Practice — Section 2

1. Create variables for your name, age, and favourite programming language. Print them using string interpolation.
2. Declare a `const` for the number of days in a week and a `final` for the current date. Print both.
3. Try changing a `const` variable and observe the error.

---

## 3. Control Flow

### if / else

```dart
void main() {
  int marks = 72;

  if (marks >= 90) {
    print('Grade: A');
  } else if (marks >= 75) {
    print('Grade: B');
  } else if (marks >= 60) {
    print('Grade: C');
  } else {
    print('Grade: F');
  }
}
```

**Output:**
```
Grade: C
```

#### Ternary Operator

A shorthand for simple if/else:

```dart
void main() {
  int age = 20;
  String status = age >= 18 ? 'Adult' : 'Minor';
  print(status); // Adult
}
```

---

### switch

Use `switch` when checking a single variable against multiple fixed values.

```dart
void main() {
  String day = 'Monday';

  switch (day) {
    case 'Monday':
    case 'Tuesday':
    case 'Wednesday':
    case 'Thursday':
    case 'Friday':
      print('Weekday');
      break;
    case 'Saturday':
    case 'Sunday':
      print('Weekend');
      break;
    default:
      print('Unknown day');
  }
}
```

**Output:**
```
Weekday
```

---

### Loops

#### for Loop

```dart
void main() {
  // Standard for loop
  for (int i = 1; i <= 5; i++) {
    print('Count: $i');
  }

  // for-in loop (iterating a list)
  List<String> fruits = ['Apple', 'Banana', 'Cherry'];
  for (String fruit in fruits) {
    print(fruit);
  }
}
```

#### while Loop

```dart
void main() {
  int n = 1;
  while (n <= 5) {
    print('n = $n');
    n++;
  }
}
```

#### do-while Loop

The body executes **at least once**, even if the condition is false.

```dart
void main() {
  int x = 10;
  do {
    print('x = $x');
    x++;
  } while (x < 5);
  // Prints once even though 10 < 5 is false
}
```

#### break & continue

```dart
void main() {
  for (int i = 1; i <= 10; i++) {
    if (i == 4) continue; // Skip 4
    if (i == 7) break;    // Stop at 7
    print(i);
  }
  // Output: 1 2 3 5 6
}
```

---

### ✏️ Practice — Section 3

1. Write a program that prints whether a number is positive, negative, or zero.
2. Use a `switch` statement to print the name of a season given a month number (1–12).
3. Print the multiplication table of 7 using a `for` loop.
4. Use a `while` loop to find the sum of digits of a number (e.g., 456 → 4+5+6 = 15).

---

## 4. Functions

Functions let you group reusable logic. In Dart, every function has a return type, a name, and an optional list of parameters.

### Basic Function

```dart
// Function that returns a value
int add(int a, int b) {
  return a + b;
}

// Function that returns nothing
void greet(String name) {
  print('Hello, $name!');
}

void main() {
  int result = add(10, 20);
  print(result);   // 30
  greet('Alice');  // Hello, Alice!
}
```

---

### Named Parameters

Named parameters are passed by name, not by position. They make function calls more readable.

```dart
void showProfile({required String name, required int age, String city = 'Unknown'}) {
  print('$name | Age: $age | City: $city');
}

void main() {
  showProfile(name: 'Bob', age: 30, city: 'Delhi');
  showProfile(name: 'Priya', age: 25); // city defaults to 'Unknown'
}
```

**Output:**
```
Bob | Age: 30 | City: Delhi
Priya | Age: 25 | City: Unknown
```

- `required` means the caller must provide this argument.
- Parameters with default values are optional.

---

### Optional Positional Parameters

Wrap with `[]` to make positional parameters optional.

```dart
void introduce(String name, [String? role]) {
  if (role != null) {
    print('$name is a $role');
  } else {
    print('Hi, I am $name');
  }
}

void main() {
  introduce('Alice', 'Developer'); // Alice is a Developer
  introduce('Bob');                // Hi, I am Bob
}
```

---

### Arrow Functions

For simple, single-expression functions, use `=>` as a shorthand.

```dart
// Regular function
int square(int n) {
  return n * n;
}

// Arrow function (equivalent)
int squareArrow(int n) => n * n;

// Arrow with no return value
void sayHi(String name) => print('Hi, $name!');

void main() {
  print(square(5));       // 25
  print(squareArrow(5));  // 25
  sayHi('Dart');          // Hi, Dart!
}
```

---

### First-Class Functions

In Dart, functions are objects. You can pass them as arguments.

```dart
void applyOperation(int a, int b, int Function(int, int) operation) {
  print(operation(a, b));
}

void main() {
  applyOperation(4, 5, (a, b) => a + b); // 9
  applyOperation(4, 5, (a, b) => a * b); // 20
}
```

---

### ✏️ Practice — Section 4

1. Write a function `celsiusToFahrenheit(double c)` that returns the Fahrenheit value.
2. Create a function with named parameters to describe a book (title, author, optional year).
3. Write an arrow function `isEven(int n)` that returns `true` if `n` is even.
4. Create a function that accepts another function as a parameter and calls it twice.

---

## 5. Collections

Dart has three main collection types: **List**, **Set**, and **Map**.

---

### List

A `List` is an ordered collection that allows duplicates. Similar to arrays.

```dart
void main() {
  // Creating a list
  List<String> colors = ['Red', 'Green', 'Blue'];

  // Access by index
  print(colors[0]); // Red

  // Add & Remove
  colors.add('Yellow');
  colors.remove('Green');
  print(colors); // [Red, Blue, Yellow]

  // Iterate
  for (String color in colors) {
    print(color);
  }

  // Useful properties
  print(colors.length);          // 3
  print(colors.contains('Red')); // true
  print(colors.reversed.toList()); // [Yellow, Blue, Red]

  // Map and where (filter)
  List<int> numbers = [1, 2, 3, 4, 5, 6];
  List<int> evens = numbers.where((n) => n % 2 == 0).toList();
  List<int> doubled = numbers.map((n) => n * 2).toList();

  print(evens);   // [2, 4, 6]
  print(doubled); // [2, 4, 6, 8, 10, 12]
}
```

---

### Set

A `Set` is an **unordered** collection with **no duplicates**.

```dart
void main() {
  Set<String> fruits = {'Apple', 'Banana', 'Apple', 'Cherry'};
  print(fruits); // {Apple, Banana, Cherry} — duplicates removed

  fruits.add('Mango');
  fruits.remove('Banana');
  print(fruits); // {Apple, Cherry, Mango}

  // Set operations
  Set<int> a = {1, 2, 3, 4};
  Set<int> b = {3, 4, 5, 6};

  print(a.union(b));        // {1, 2, 3, 4, 5, 6}
  print(a.intersection(b)); // {3, 4}
  print(a.difference(b));   // {1, 2}
}
```

---

### Map

A `Map` stores **key-value pairs**. Keys must be unique.

```dart
void main() {
  // Creating a map
  Map<String, int> scores = {
    'Alice': 95,
    'Bob': 80,
    'Charlie': 88,
  };

  // Access by key
  print(scores['Alice']); // 95

  // Add & Update
  scores['David'] = 76;
  scores['Bob'] = 85;     // Update existing

  // Remove
  scores.remove('Charlie');

  // Iterate
  scores.forEach((name, score) {
    print('$name: $score');
  });

  // Useful checks
  print(scores.containsKey('Alice'));   // true
  print(scores.containsValue(100));     // false
  print(scores.keys.toList());          // [Alice, Bob, David]
  print(scores.values.toList());        // [95, 85, 76]
  print(scores.length);                 // 3
}
```

---

### ✏️ Practice — Section 5

1. Create a `List` of 5 city names. Sort it alphabetically and print.
2. Create a `Set` from a list that has duplicates and print the unique values.
3. Create a `Map` of student names and their grades. Print only students who scored above 80.
4. Use `.map()` to create a new list where each number from `[1, 2, 3, 4, 5]` is squared.

---

## 6. Null Safety

Null safety is one of Dart's most powerful features. It prevents **null reference errors** — one of the most common bugs in programming.

### The Core Idea

In Dart (with null safety enabled), variables **cannot be null by default**.

```dart
void main() {
  String name = 'Alice';  // Cannot be null
  // name = null;         // ERROR at compile time

  String? nickname;       // Nullable — can be null
  print(nickname);        // null (no crash)
}
```

- `String` → cannot be null
- `String?` → can be null (the `?` makes it nullable)

---

### Working with Nullable Variables

```dart
void main() {
  String? city;

  // Null check before use
  if (city != null) {
    print(city.toUpperCase());
  }

  // Null-aware operator (?.)
  print(city?.toUpperCase()); // null — no crash

  // Null coalescing operator (??)
  String displayCity = city ?? 'Unknown City';
  print(displayCity); // Unknown City

  // Null assertion operator (!) — use with caution
  city = 'Delhi';
  print(city!.toUpperCase()); // DELHI
  // Using ! on a null value throws an error at runtime
}
```

#### Key Operators

| Operator | Meaning | Example |
|---|---|---|
| `?` | Nullable type | `String? name` |
| `?.` | Call method only if not null | `name?.length` |
| `??` | Default if null | `name ?? 'Guest'` |
| `??=` | Assign if null | `name ??= 'Guest'` |
| `!` | Assert non-null (risky) | `name!.length` |

---

### The `late` Keyword

Use `late` when you know a variable will be assigned before it is used, but can't assign it immediately at declaration.

```dart
class DatabaseService {
  late String connectionString; // Will be set before use

  void initialize(String host) {
    connectionString = 'db://$host:5432';
  }

  void connect() {
    print('Connecting to $connectionString');
  }
}

void main() {
  var db = DatabaseService();
  db.initialize('localhost');
  db.connect(); // Connecting to db://localhost:5432
}
```

> ⚠️ If you access a `late` variable before assigning it, Dart throws a runtime error.

---

### ✏️ Practice — Section 6

1. Declare a nullable `int?` variable. Use `??` to print a default value if it's null.
2. Write a function that accepts a `String?` and returns its length, or `0` if null.
3. Create a class with a `late` variable and initialize it in a method before using it.

---

## 7. Object-Oriented Programming

Dart is a fully object-oriented language. Everything is an object — even numbers and functions.

---

### Classes & Objects

A **class** is a blueprint. An **object** is an instance of that class.

```dart
class Car {
  String brand;
  String model;
  int year;

  Car(this.brand, this.model, this.year); // Constructor

  void describe() {
    print('$year $brand $model');
  }
}

void main() {
  Car myCar = Car('Toyota', 'Corolla', 2022);
  myCar.describe(); // 2022 Toyota Corolla

  Car anotherCar = Car('Honda', 'Civic', 2021);
  anotherCar.describe(); // 2021 Honda Civic
}
```

---

### Constructors

#### Default Constructor

```dart
class Point {
  double x;
  double y;

  Point(this.x, this.y); // Shorthand constructor
}
```

#### Named Constructor

Use named constructors to provide multiple ways to create an object.

```dart
class Temperature {
  double celsius;

  Temperature(this.celsius);

  // Named constructor
  Temperature.fromFahrenheit(double f) : celsius = (f - 32) * 5 / 9;

  void display() => print('${celsius.toStringAsFixed(1)}°C');
}

void main() {
  Temperature t1 = Temperature(100);
  Temperature t2 = Temperature.fromFahrenheit(212);

  t1.display(); // 100.0°C
  t2.display(); // 100.0°C
}
```

#### Factory Constructor

Returns an instance (can return existing or subclass instances).

```dart
class Logger {
  static Logger? _instance;
  String name;

  Logger._internal(this.name);

  factory Logger(String name) {
    _instance ??= Logger._internal(name);
    return _instance!;
  }
}
```

---

### Encapsulation

Use `_` prefix to make a property or method **private** to its library.

```dart
class BankAccount {
  String owner;
  double _balance; // Private

  BankAccount(this.owner, this._balance);

  // Getter
  double get balance => _balance;

  // Methods to control access
  void deposit(double amount) {
    if (amount > 0) _balance += amount;
  }

  void withdraw(double amount) {
    if (amount > 0 && amount <= _balance) {
      _balance -= amount;
    } else {
      print('Insufficient funds!');
    }
  }

  void showBalance() {
    print('${owner}\'s balance: ₹${_balance.toStringAsFixed(2)}');
  }
}

void main() {
  var account = BankAccount('Ravi', 5000);
  account.deposit(2000);
  account.withdraw(1000);
  account.showBalance(); // Ravi's balance: ₹6000.00

  // print(account._balance); // Not accessible outside the file
}
```

---

### Inheritance

A child class can **inherit** properties and methods from a parent class.

```dart
class Animal {
  String name;

  Animal(this.name);

  void speak() {
    print('$name makes a sound.');
  }
}

class Dog extends Animal {
  String breed;

  Dog(String name, this.breed) : super(name);

  @override
  void speak() {
    print('$name barks! Woof!');
  }

  void fetch() {
    print('$name fetches the ball!');
  }
}

class Cat extends Animal {
  Cat(String name) : super(name);

  @override
  void speak() {
    print('$name meows! Purr...');
  }
}

void main() {
  Animal genericAnimal = Animal('Parrot');
  Dog dog = Dog('Rex', 'Labrador');
  Cat cat = Cat('Whiskers');

  genericAnimal.speak(); // Parrot makes a sound.
  dog.speak();           // Rex barks! Woof!
  dog.fetch();           // Rex fetches the ball!
  cat.speak();           // Whiskers meows! Purr...
}
```

---

### Polymorphism

Polymorphism means the same interface can behave differently for different types.

```dart
class Shape {
  double area() => 0;
}

class Circle extends Shape {
  double radius;
  Circle(this.radius);

  @override
  double area() => 3.14159 * radius * radius;
}

class Rectangle extends Shape {
  double width, height;
  Rectangle(this.width, this.height);

  @override
  double area() => width * height;
}

void printArea(Shape shape) {
  print('Area: ${shape.area().toStringAsFixed(2)}');
}

void main() {
  List<Shape> shapes = [Circle(5), Rectangle(4, 6)];

  for (Shape s in shapes) {
    printArea(s);
  }
  // Area: 78.54
  // Area: 24.00
}
```

---

### Abstract Classes & Interfaces

```dart
// Abstract class — cannot be instantiated directly
abstract class Vehicle {
  String brand;
  Vehicle(this.brand);

  void start(); // Abstract method — must be implemented by subclass

  void stop() {  // Concrete method — can be inherited
    print('$brand stopped.');
  }
}

class ElectricCar extends Vehicle {
  ElectricCar(String brand) : super(brand);

  @override
  void start() {
    print('$brand starts silently. ⚡');
  }
}

void main() {
  ElectricCar tesla = ElectricCar('Tesla');
  tesla.start(); // Tesla starts silently. ⚡
  tesla.stop();  // Tesla stopped.
}
```

---

### Mixins

Mixins let you reuse code across multiple class hierarchies without using inheritance.

```dart
mixin Swimmable {
  void swim() => print('$runtimeType is swimming!');
}

mixin Flyable {
  void fly() => print('$runtimeType is flying!');
}

class Duck extends Animal with Swimmable, Flyable {
  Duck(String name) : super(name);
}

void main() {
  Duck duck = Duck('Donald');
  duck.speak(); // Donald makes a sound.
  duck.swim();  // Duck is swimming!
  duck.fly();   // Duck is flying!
}
```

---

### ✏️ Practice — Section 7

1. Create a `Person` class with `name` and `age`. Add a method `greet()` that prints a greeting. Create two objects and call `greet()`.
2. Create a `Shape` abstract class with an `area()` method. Implement it in `Triangle` and `Square` subclasses.
3. Add a private `_password` field to a `User` class. Add a getter and a `changePassword()` method with validation.
4. Create a `Vehicle` class and extend it to `Bike` and `Truck` — override a `describe()` method in each.

---

## 8. Asynchronous Programming

Asynchronous code lets your program do other work while waiting for slow operations (like reading a file, calling an API, or querying a database) to complete.

---

### Future

A `Future` represents a value that will be available at some point in the future.

```dart
Future<String> fetchUserName() {
  // Simulates a 2-second network delay
  return Future.delayed(Duration(seconds: 2), () => 'Alice');
}

void main() {
  print('Fetching user...');

  fetchUserName().then((name) {
    print('User: $name');
  }).catchError((error) {
    print('Error: $error');
  });

  print('This runs while waiting...');
}
```

**Output:**
```
Fetching user...
This runs while waiting...
User: Alice    ← (after 2 seconds)
```

---

### async / await

`async` and `await` make asynchronous code look like synchronous code — much easier to read and write.

```dart
Future<String> fetchData(String url) async {
  await Future.delayed(Duration(seconds: 1)); // Simulate network call
  return 'Data from $url';
}

Future<void> main() async {
  print('Starting...');

  String result = await fetchData('https://api.example.com/users');
  print(result);

  print('Done.');
}
```

**Output:**
```
Starting...
Data from https://api.example.com/users    ← (after 1 second)
Done.
```

#### A More Realistic Example

```dart
Future<Map<String, dynamic>> getUserProfile(int userId) async {
  await Future.delayed(Duration(milliseconds: 800));
  return {
    'id': userId,
    'name': 'John Doe',
    'email': 'john@example.com',
    'role': 'developer',
  };
}

Future<void> main() async {
  print('Loading profile...');

  Map<String, dynamic> profile = await getUserProfile(101);

  print('Name: ${profile['name']}');
  print('Email: ${profile['email']}');
  print('Role: ${profile['role']}');
}
```

---

### Streams (Basic Idea)

A `Stream` is like a `Future` that delivers **multiple values over time** — similar to a live feed or event listener.

```dart
// A stream that emits a value every second
Stream<int> countUp(int max) async* {
  for (int i = 1; i <= max; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i; // Emit one value at a time
  }
}

Future<void> main() async {
  print('Counting...');

  await for (int value in countUp(5)) {
    print('Value: $value');
  }

  print('Stream complete!');
}
```

**Output (one per second):**
```
Counting...
Value: 1
Value: 2
Value: 3
Value: 4
Value: 5
Stream complete!
```

> In Flutter, Streams power real-time updates like live chat, sensor data, and database listeners (e.g., Firebase Firestore).

---

### ✏️ Practice — Section 8

1. Write an `async` function that simulates fetching a weather report after a 1-second delay and returns a string.
2. Write a program that calls two async functions in sequence using `await`.
3. Create a stream that emits the squares of numbers from 1 to 5, one per second.

---

## 9. Error Handling

Errors are inevitable. Dart gives you tools to handle them gracefully so your app doesn't crash.

---

### try / catch / finally

```dart
void main() {
  try {
    int result = 10 ~/ 0; // Integer division by zero
    print(result);
  } catch (e) {
    print('Error caught: $e');
  } finally {
    print('This always runs — cleanup code goes here.');
  }
}
```

**Output:**
```
Error caught: IntegerDivisionByZeroException
This always runs — cleanup code goes here.
```

---

### Catching Specific Exception Types

```dart
void riskyOperation(int value) {
  if (value < 0) throw ArgumentError('Value cannot be negative!');
  if (value == 0) throw UnsupportedError('Value cannot be zero!');
  print('Result: ${100 / value}');
}

void main() {
  List<int> testValues = [5, 0, -3];

  for (int v in testValues) {
    try {
      riskyOperation(v);
    } on ArgumentError catch (e) {
      print('Argument error: ${e.message}');
    } on UnsupportedError catch (e) {
      print('Unsupported: ${e.message}');
    } catch (e, stackTrace) {
      print('Unknown error: $e');
      print(stackTrace);
    }
  }
}
```

---

### Custom Exceptions

```dart
class InsufficientFundsException implements Exception {
  double amount;
  InsufficientFundsException(this.amount);

  @override
  String toString() => 'InsufficientFundsException: Need ₹$amount more.';
}

class Wallet {
  double _balance;

  Wallet(this._balance);

  void withdraw(double amount) {
    if (amount > _balance) {
      throw InsufficientFundsException(amount - _balance);
    }
    _balance -= amount;
    print('Withdrawn ₹$amount. Balance: ₹$_balance');
  }
}

void main() {
  Wallet wallet = Wallet(500);

  try {
    wallet.withdraw(200);  // Withdrawn ₹200. Balance: ₹300
    wallet.withdraw(400);  // Throws exception
  } on InsufficientFundsException catch (e) {
    print(e); // InsufficientFundsException: Need ₹100.0 more.
  }
}
```

---

### Error Handling in Async Code

```dart
Future<String> fetchData() async {
  await Future.delayed(Duration(seconds: 1));
  throw Exception('Network timeout!');
}

Future<void> main() async {
  try {
    String data = await fetchData();
    print(data);
  } catch (e) {
    print('Async error: $e');
  }
}
```

---

### ✏️ Practice — Section 9

1. Write a function `divide(int a, int b)` that throws a custom exception when `b` is zero. Handle it in `main()`.
2. Create a custom `AgeValidationException` and throw it if an age is less than 0 or greater than 150.
3. Write an async function that simulates a failing API call and handle the error with `try/catch`.

---

## 10. File Structure & Best Practices

### Recommended Project Structure

```
my_dart_app/
├── bin/
│   └── main.dart          ← Entry point
├── lib/
│   ├── models/
│   │   └── user.dart
│   ├── services/
│   │   └── auth_service.dart
│   └── utils/
│       └── helpers.dart
├── test/
│   └── user_test.dart
└── pubspec.yaml           ← Project config & dependencies
```

---

### pubspec.yaml

```yaml
name: my_dart_app
description: A sample Dart application
version: 1.0.0

environment:
  sdk: ^3.0.0

dependencies:
  http: ^1.1.0        # For HTTP requests

dev_dependencies:
  test: ^1.24.0       # For testing
```

Run `dart pub get` to install dependencies.

---

### Best Practices

**1. Prefer `const` constructors when possible**
```dart
const Text('Hello'); // More efficient — compiled as constant
```

**2. Use meaningful names**
```dart
// Bad
var d = DateTime.now();
int x = 0;

// Good
var currentDate = DateTime.now();
int studentCount = 0;
```

**3. Keep functions small and focused**
Each function should do one thing well.

**4. Use `final` over `var` when values won't change**
```dart
final String appName = 'MyApp'; // Communicates intent
```

**5. Handle null explicitly — don't assume**
```dart
String displayName(String? name) {
  return name ?? 'Guest';
}
```

**6. Use `async/await` instead of raw `.then()` chains**
```dart
// Less readable
fetchUser().then((u) => fetchPosts(u.id)).then((posts) => print(posts));

// Better
final user = await fetchUser();
final posts = await fetchPosts(user.id);
print(posts);
```

**7. Organize imports**
```dart
// Dart SDK
import 'dart:io';
import 'dart:convert';

// External packages
import 'package:http/http.dart' as http;

// Local files
import '../models/user.dart';
import '../services/auth_service.dart';
```

**8. Write tests**
```dart
// test/calculator_test.dart
import 'package:test/test.dart';

void main() {
  test('add returns correct sum', () {
    expect(add(2, 3), equals(5));
  });
}
```

---

## 11. Final Project — CLI Student Grade Manager

This project combines everything you've learned: classes, collections, null safety, async programming, and error handling.

### Project Description

A command-line app that:
- Adds students with their grades
- Calculates average grades
- Displays a ranked leaderboard
- Handles invalid input gracefully

---

```dart
import 'dart:io';

// ─── Custom Exception ─────────────────────────────────────────────────────────

class InvalidGradeException implements Exception {
  final String message;
  InvalidGradeException(this.message);

  @override
  String toString() => 'InvalidGradeException: $message';
}

// ─── Model ────────────────────────────────────────────────────────────────────

class Student {
  final String name;
  final List<double> grades;

  Student(this.name, this.grades);

  double get average {
    if (grades.isEmpty) return 0;
    return grades.reduce((a, b) => a + b) / grades.length;
  }

  String get letterGrade {
    double avg = average;
    if (avg >= 90) return 'A';
    if (avg >= 75) return 'B';
    if (avg >= 60) return 'C';
    if (avg >= 45) return 'D';
    return 'F';
  }

  @override
  String toString() {
    return '${name.padRight(15)} | Avg: ${average.toStringAsFixed(1).padLeft(5)} | Grade: $letterGrade';
  }
}

// ─── Service ──────────────────────────────────────────────────────────────────

class GradeManager {
  final List<Student> _students = [];

  void addStudent(String name, List<double> grades) {
    for (double g in grades) {
      if (g < 0 || g > 100) {
        throw InvalidGradeException(
          'Grade $g for $name is out of range (0–100).'
        );
      }
    }
    _students.add(Student(name, grades));
    print('✅ Student "$name" added successfully.\n');
  }

  void showLeaderboard() {
    if (_students.isEmpty) {
      print('No students registered yet.\n');
      return;
    }

    List<Student> sorted = List.from(_students)
      ..sort((a, b) => b.average.compareTo(a.average));

    print('\n🏆 ── LEADERBOARD ──────────────────────────');
    print('${'Rank'} | ${'Name'.padRight(15)} | Average | Grade');
    print('─' * 47);

    for (int i = 0; i < sorted.length; i++) {
      print('${(i + 1).toString().padLeft(4)} | ${sorted[i]}');
    }

    double classAvg = _students
        .map((s) => s.average)
        .reduce((a, b) => a + b) / _students.length;

    print('─' * 47);
    print('📊 Class Average: ${classAvg.toStringAsFixed(1)}');
    print('👥 Total Students: ${_students.length}\n');
  }

  Student? findStudent(String name) {
    try {
      return _students.firstWhere(
        (s) => s.name.toLowerCase() == name.toLowerCase()
      );
    } catch (_) {
      return null;
    }
  }
}

// ─── Simulated Async Data Load ────────────────────────────────────────────────

Future<List<Map<String, dynamic>>> loadSeedData() async {
  await Future.delayed(Duration(milliseconds: 500));
  return [
    {'name': 'Alice',   'grades': [92.0, 88.0, 95.0]},
    {'name': 'Bob',     'grades': [74.0, 68.0, 72.0]},
    {'name': 'Charlie', 'grades': [55.0, 60.0, 58.0]},
    {'name': 'Diana',   'grades': [98.0, 96.0, 100.0]},
    {'name': 'Evan',    'grades': [40.0, 45.0, 38.0]},
  ];
}

// ─── Main ─────────────────────────────────────────────────────────────────────

Future<void> main() async {
  print('═' * 50);
  print('   🎓 Student Grade Manager — Dart CLI App');
  print('═' * 50);

  GradeManager manager = GradeManager();

  // Load initial data asynchronously
  print('\n⏳ Loading student data...');
  List<Map<String, dynamic>> seedData = await loadSeedData();

  for (var data in seedData) {
    try {
      manager.addStudent(
        data['name'] as String,
        (data['grades'] as List).cast<double>(),
      );
    } on InvalidGradeException catch (e) {
      print('⚠️ $e');
    }
  }

  // Show leaderboard
  manager.showLeaderboard();

  // Interactive input
  print('\n➕ Add a new student (or type "quit" to exit):');

  while (true) {
    stdout.write('Student name: ');
    String? nameInput = stdin.readLineSync()?.trim();

    if (nameInput == null || nameInput.toLowerCase() == 'quit') break;
    if (nameInput.isEmpty) {
      print('Name cannot be empty.\n');
      continue;
    }

    stdout.write('Enter grades (comma-separated, e.g. 85,90,78): ');
    String? gradesInput = stdin.readLineSync()?.trim();

    if (gradesInput == null || gradesInput.isEmpty) {
      print('No grades entered.\n');
      continue;
    }

    try {
      List<double> grades = gradesInput
          .split(',')
          .map((g) => double.parse(g.trim()))
          .toList();

      manager.addStudent(nameInput, grades);
      manager.showLeaderboard();
    } on FormatException {
      print('⚠️  Invalid input. Please enter numbers separated by commas.\n');
    } on InvalidGradeException catch (e) {
      print('⚠️  $e\n');
    }
  }

  print('\nThank you for using the Grade Manager! 👋');
}
```

### What This Project Demonstrates

| Concept | Where Used |
|---|---|
| Classes & OOP | `Student`, `GradeManager` |
| Encapsulation | `_students` private list |
| Getters | `average`, `letterGrade` |
| Collections | `List<Student>`, sorting |
| Null Safety | `Student?`, null-aware returns |
| Custom Exceptions | `InvalidGradeException` |
| try/catch/on | Grade validation & input parsing |
| Async/Await | `loadSeedData()` |
| String manipulation | `.padRight()`, `.toStringAsFixed()` |
| I/O | `stdin.readLineSync()`, `print()` |

---

## 12. Summary & Next Steps

### What You've Learned

| Topic | Key Takeaway |
|---|---|
| Variables & Types | Dart is statically typed; use `var`, `final`, `const` wisely |
| Control Flow | `if/else`, `switch`, `for`, `while` — same as most languages |
| Functions | Named params, optional params, arrow functions |
| Collections | `List` (ordered), `Set` (unique), `Map` (key-value) |
| Null Safety | Use `?`, `??`, `?.` — nulls are explicit, not accidental |
| OOP | Classes, inheritance, polymorphism, encapsulation |
| Async | `Future`, `async/await`, `Stream` for async workflows |
| Error Handling | `try/catch`, `throw`, custom exceptions |
| Best Practices | Clean naming, small functions, organized files |

---

### Next Steps

#### 🚀 Path 1 — Mobile & Desktop Development with Flutter

Flutter is the #1 reason to learn Dart. With Flutter, you use Dart to build apps for Android, iOS, Web, and Desktop from a single codebase.

- **Start here:** [flutter.dev/learn](https://flutter.dev/learn)
- **Learn:** Widgets, State Management (Provider, Riverpod, Bloc), Navigation, REST APIs
- **Build:** A weather app, a todo app, or a social feed

#### 🌐 Path 2 — Backend Development with Dart

Dart can power servers using frameworks like **Shelf** or **Dart Frog**.

- **Start here:** [pub.dev/packages/shelf](https://pub.dev/packages/shelf)
- **Learn:** HTTP servers, REST APIs, database connections (PostgreSQL, SQLite)
- **Build:** A REST API for your Flutter app

#### 📦 Path 3 — CLI Tools & Automation

Write powerful command-line tools and scripts with Dart.

- **Learn:** `dart:io`, argument parsing with `args` package, file I/O
- **Build:** Automated report generators, file processors, build tools

---

### Recommended Resources

- 📖 [Official Dart Documentation](https://dart.dev/guides)
- 🛝 [DartPad — Online Playground](https://dartpad.dev)
- 📦 [pub.dev — Dart Packages](https://pub.dev)
- 🎓 [Dart Codelabs](https://dart.dev/codelabs)
- 💬 [Flutter/Dart Community on Reddit](https://reddit.com/r/FlutterDev)

---

> **Keep coding. The best way to learn Dart is to build things. Start small, stay consistent, and you'll be writing Flutter apps before you know it.** 🎯
