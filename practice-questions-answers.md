# 🎯 Dart Crash Course — Practice Questions & Answers

> All practice exercises from the Dart Crash Course, with full solutions and explanations.

---

## Table of Contents

1. [Section 2 — Setup & Basics](#section-2--setup--basics)
2. [Section 3 — Control Flow](#section-3--control-flow)
3. [Section 4 — Functions](#section-4--functions)
4. [Section 5 — Collections](#section-5--collections)
5. [Section 6 — Null Safety](#section-6--null-safety)
6. [Section 7 — Object-Oriented Programming](#section-7--object-oriented-programming)
7. [Section 8 — Asynchronous Programming](#section-8--asynchronous-programming)
8. [Section 9 — Error Handling](#section-9--error-handling)

---

## Section 2 — Setup & Basics

---

### ❓ Question 1
Create variables for your name, age, and favourite programming language. Print them using string interpolation.

### ✅ Answer

```dart
void main() {
  String name = 'Arjun';
  int age = 22;
  String favouriteLanguage = 'Dart';

  print('My name is $name.');
  print('I am $age years old.');
  print('My favourite programming language is $favouriteLanguage.');
}
```

**Output:**
```
My name is Arjun.
I am 22 years old.
My favourite programming language is Dart.
```

**Key concept:** String interpolation uses `$variableName` to embed values directly inside a string. For expressions, use `${expression}`.

---

### ❓ Question 2
Declare a `const` for the number of days in a week and a `final` for the current date. Print both.

### ✅ Answer

```dart
void main() {
  const int daysInWeek = 7;
  final DateTime today = DateTime.now();

  print('Days in a week: $daysInWeek');
  print('Today\'s date: ${today.year}-${today.month}-${today.day}');
}
```

**Output:**
```
Days in a week: 7
Today's date: 2025-07-15   ← (depends on when you run it)
```

**Key concept:**
- `const` is a compile-time constant — the value must be known before the program runs.
- `final` is a runtime constant — it is set once when the program runs and cannot change after that.

---

### ❓ Question 3
Try changing a `const` variable and observe the error.

### ✅ Answer

```dart
void main() {
  const double gravity = 9.8;
  print('Gravity: $gravity');

  // Uncommenting the line below causes a compile-time error:
  // gravity = 10.0; // Error: Constant variables can't be assigned a value.
}
```

**Output (without the reassignment):**
```
Gravity: 9.8
```

**Error you would see:**
```
Error: Constant variables can't be assigned a value.
```

**Key concept:** `const` variables are immutable at the compiler level. The error is caught before the program even runs — this is one of Dart's safety features.

---

## Section 3 — Control Flow

---

### ❓ Question 1
Write a program that prints whether a number is positive, negative, or zero.

### ✅ Answer

```dart
void checkNumber(double number) {
  if (number > 0) {
    print('$number is Positive.');
  } else if (number < 0) {
    print('$number is Negative.');
  } else {
    print('The number is Zero.');
  }
}

void main() {
  checkNumber(42);
  checkNumber(-7.5);
  checkNumber(0);
}
```

**Output:**
```
42.0 is Positive.
-7.5 is Negative.
The number is Zero.
```

**Key concept:** `if / else if / else` chains handle multiple conditions. Only the first matching condition executes.

---

### ❓ Question 2
Use a `switch` statement to print the name of a season given a month number (1–12).

### ✅ Answer

```dart
void printSeason(int month) {
  switch (month) {
    case 12:
    case 1:
    case 2:
      print('Month $month → ❄️  Winter');
      break;
    case 3:
    case 4:
    case 5:
      print('Month $month → 🌸 Spring');
      break;
    case 6:
    case 7:
    case 8:
      print('Month $month → ☀️  Summer');
      break;
    case 9:
    case 10:
    case 11:
      print('Month $month → 🍂 Autumn');
      break;
    default:
      print('Month $month → ❓ Invalid month. Enter 1–12.');
  }
}

void main() {
  printSeason(1);
  printSeason(5);
  printSeason(8);
  printSeason(11);
  printSeason(13); // Invalid
}
```

**Output:**
```
Month 1  → ❄️  Winter
Month 5  → 🌸 Spring
Month 8  → ☀️  Summer
Month 11 → 🍂 Autumn
Month 13 → ❓ Invalid month. Enter 1–12.
```

**Key concept:** Multiple `case` labels can share the same block (fall-through). `default` catches anything that doesn't match.

---

### ❓ Question 3
Print the multiplication table of 7 using a `for` loop.

### ✅ Answer

```dart
void main() {
  int number = 7;

  print('Multiplication Table of $number:');
  print('─' * 25);

  for (int i = 1; i <= 10; i++) {
    int result = number * i;
    print('$number × ${i.toString().padLeft(2)} = ${result.toString().padLeft(3)}');
  }
}
```

**Output:**
```
Multiplication Table of 7:
─────────────────────────
7 ×  1 =   7
7 ×  2 =  14
7 ×  3 =  21
7 ×  4 =  28
7 ×  5 =  35
7 ×  6 =  42
7 ×  7 =  49
7 ×  8 =  56
7 ×  9 =  63
7 × 10 =  70
```

**Key concept:** `for (int i = 1; i <= 10; i++)` — initialise, condition, increment. `.padLeft(n)` aligns numbers neatly.

---

### ❓ Question 4
Use a `while` loop to find the sum of digits of a number (e.g., 456 → 4+5+6 = 15).

### ✅ Answer

```dart
int sumOfDigits(int number) {
  int sum = 0;
  int n = number.abs(); // Handle negative numbers safely

  while (n > 0) {
    sum += n % 10; // Extract the last digit
    n ~/= 10;      // Remove the last digit (integer division)
  }

  return sum;
}

void main() {
  print('Sum of digits of 456  = ${sumOfDigits(456)}');   // 15
  print('Sum of digits of 1234 = ${sumOfDigits(1234)}');  // 10
  print('Sum of digits of 999  = ${sumOfDigits(999)}');   // 27
  print('Sum of digits of -73  = ${sumOfDigits(-73)}');   // 10
}
```

**Output:**
```
Sum of digits of 456  = 15
Sum of digits of 1234 = 10
Sum of digits of 999  = 27
Sum of digits of -73  = 10
```

**Step-by-step for 456:**
```
n=456 → 456 % 10 = 6, sum=6,  n=45
n=45  → 45  % 10 = 5, sum=11, n=4
n=4   → 4   % 10 = 4, sum=15, n=0
Loop ends. Return 15.
```

**Key concept:** `%` (modulo) gives the remainder. `~/` is integer division in Dart. `.abs()` handles negative inputs.

---

## Section 4 — Functions

---

### ❓ Question 1
Write a function `celsiusToFahrenheit(double c)` that returns the Fahrenheit value.

### ✅ Answer

```dart
double celsiusToFahrenheit(double celsius) {
  return (celsius * 9 / 5) + 32;
}

void main() {
  List<double> temperatures = [0, 25, 37, 100, -40];

  for (double c in temperatures) {
    double f = celsiusToFahrenheit(c);
    print('${c}°C = ${f.toStringAsFixed(1)}°F');
  }
}
```

**Output:**
```
0.0°C   = 32.0°F
25.0°C  = 77.0°F
37.0°C  = 98.6°F
100.0°C = 212.0°F
-40.0°C = -40.0°F
```

**Key concept:** The formula is `F = (C × 9/5) + 32`. `.toStringAsFixed(1)` rounds the output to 1 decimal place.

---

### ❓ Question 2
Create a function with named parameters to describe a book (title, author, optional year).

### ✅ Answer

```dart
void describeBook({
  required String title,
  required String author,
  int? year,
}) {
  String yearInfo = year != null ? ' ($year)' : ' (Year unknown)';
  print('"$title" by $author$yearInfo');
}

void main() {
  describeBook(title: 'Clean Code', author: 'Robert C. Martin', year: 2008);
  describeBook(title: 'The Pragmatic Programmer', author: 'Andrew Hunt', year: 1999);
  describeBook(title: 'Project Hail Mary', author: 'Andy Weir'); // No year
}
```

**Output:**
```
"Clean Code" by Robert C. Martin (2008)
"The Pragmatic Programmer" by Andrew Hunt (1999)
"Project Hail Mary" by Andy Weir (Year unknown)
```

**Key concept:** Named parameters use `{}`. `required` forces the caller to provide a value. `int?` makes `year` optional (nullable).

---

### ❓ Question 3
Write an arrow function `isEven(int n)` that returns `true` if `n` is even.

### ✅ Answer

```dart
// Arrow function
bool isEven(int n) => n % 2 == 0;

// Bonus: isOdd as a one-liner too
bool isOdd(int n) => !isEven(n);

void main() {
  List<int> numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

  for (int n in numbers) {
    print('$n is ${isEven(n) ? "Even" : "Odd"}');
  }

  // Using with filter
  List<int> evens = numbers.where(isEven).toList();
  print('\nEven numbers: $evens');
}
```

**Output:**
```
1 is Odd
2 is Even
3 is Odd
4 is Even
5 is Odd
6 is Even
7 is Odd
8 is Even
9 is Odd
10 is Even

Even numbers: [2, 4, 6, 8, 10]
```

**Key concept:** `=>` replaces `{ return ...; }` for single-expression functions. `n % 2 == 0` checks divisibility by 2.

---

### ❓ Question 4
Create a function that accepts another function as a parameter and calls it twice.

### ✅ Answer

```dart
// Accepts any function that takes no args and returns nothing
void runTwice(void Function() action) {
  action();
  action();
}

// Accepts a function with an int argument
void applyTwice(int value, int Function(int) transform) {
  print(transform(value));
  print(transform(value));
}

void main() {
  // Pass a simple function
  runTwice(() => print('Hello from a function!'));

  print('---');

  // Pass an arrow function
  runTwice(() => print('Dart is awesome!'));

  print('---');

  // Apply a transformation twice
  applyTwice(3, (n) => n * n); // Squares the number twice
}
```

**Output:**
```
Hello from a function!
Hello from a function!
---
Dart is awesome!
Dart is awesome!
---
9
9
```

**Key concept:** `void Function()` is the type for a function with no parameters that returns nothing. `int Function(int)` is a function taking an `int` and returning an `int`. Functions are first-class citizens in Dart.

---

## Section 5 — Collections

---

### ❓ Question 1
Create a `List` of 5 city names. Sort it alphabetically and print.

### ✅ Answer

```dart
void main() {
  List<String> cities = ['Mumbai', 'Delhi', 'Ahmedabad', 'Chennai', 'Bengaluru'];

  print('Original: $cities');

  cities.sort(); // Alphabetical sort (in-place)
  print('Sorted:   $cities');

  // Bonus: reverse alphabetical
  cities.sort((a, b) => b.compareTo(a));
  print('Reversed: $cities');
}
```

**Output:**
```
Original: [Mumbai, Delhi, Ahmedabad, Chennai, Bengaluru]
Sorted:   [Ahmedabad, Bengaluru, Chennai, Delhi, Mumbai]
Reversed: [Mumbai, Delhi, Chennai, Bengaluru, Ahmedabad]
```

**Key concept:** `.sort()` sorts in-place. Pass a comparator `(a, b) => b.compareTo(a)` to reverse the order.

---

### ❓ Question 2
Create a `Set` from a list that has duplicates and print the unique values.

### ✅ Answer

```dart
void main() {
  List<String> rawTags = [
    'dart', 'flutter', 'dart', 'mobile', 'flutter',
    'backend', 'dart', 'ui', 'mobile'
  ];

  print('Original list (${rawTags.length} items): $rawTags');

  // Convert to Set — removes all duplicates automatically
  Set<String> uniqueTags = rawTags.toSet();
  print('Unique tags (${uniqueTags.length} items): $uniqueTags');

  // Bonus: Convert back to sorted list
  List<String> sortedUnique = uniqueTags.toList()..sort();
  print('Sorted unique: $sortedUnique');
}
```

**Output:**
```
Original list (9 items): [dart, flutter, dart, mobile, flutter, backend, dart, ui, mobile]
Unique tags (5 items): {dart, flutter, mobile, backend, ui}
Sorted unique: [backend, dart, flutter, mobile, ui]
```

**Key concept:** `.toSet()` is the easiest way to remove duplicates from a list. Sets do not preserve insertion order or allow duplicates.

---

### ❓ Question 3
Create a `Map` of student names and their grades. Print only students who scored above 80.

### ✅ Answer

```dart
void main() {
  Map<String, int> studentGrades = {
    'Alice':   95,
    'Bob':     72,
    'Charlie': 88,
    'Diana':   64,
    'Evan':    91,
    'Fiona':   78,
  };

  print('All students:');
  studentGrades.forEach((name, grade) {
    print('  $name: $grade');
  });

  print('\nStudents scoring above 80:');
  studentGrades.forEach((name, grade) {
    if (grade > 80) {
      print('  ✅ $name: $grade');
    }
  });

  // Bonus: Get only the high scorers as a new Map
  Map<String, int> topStudents = Map.fromEntries(
    studentGrades.entries.where((entry) => entry.value > 80),
  );
  print('\nTop students map: $topStudents');
}
```

**Output:**
```
All students:
  Alice: 95
  Bob: 72
  Charlie: 88
  Diana: 64
  Evan: 91
  Fiona: 78

Students scoring above 80:
  ✅ Alice: 95
  ✅ Charlie: 88
  ✅ Evan: 91

Top students map: {Alice: 95, Charlie: 88, Evan: 91}
```

**Key concept:** `.forEach()` iterates over key-value pairs. `.entries.where()` filters map entries. `Map.fromEntries()` constructs a new map from filtered entries.

---

### ❓ Question 4
Use `.map()` to create a new list where each number from `[1, 2, 3, 4, 5]` is squared.

### ✅ Answer

```dart
void main() {
  List<int> numbers = [1, 2, 3, 4, 5];

  // Using .map() — transforms each element
  List<int> squared = numbers.map((n) => n * n).toList();

  print('Original: $numbers');
  print('Squared:  $squared');

  // Bonus: chain .map() with .where() to square only even numbers
  List<int> evenSquared = numbers
      .where((n) => n % 2 == 0)
      .map((n) => n * n)
      .toList();

  print('Even numbers squared: $evenSquared');

  // Bonus: use .fold() to sum all squared values
  int sumOfSquares = squared.fold(0, (acc, n) => acc + n);
  print('Sum of squares: $sumOfSquares'); // 1+4+9+16+25 = 55
}
```

**Output:**
```
Original: [1, 2, 3, 4, 5]
Squared:  [1, 4, 9, 16, 25]
Even numbers squared: [4, 16]
Sum of squares: 55
```

**Key concept:** `.map()` returns a lazy `Iterable`, so `.toList()` is needed to convert it to a `List`. You can chain `.where()` and `.map()` together for expressive data transformations.

---

## Section 6 — Null Safety

---

### ❓ Question 1
Declare a nullable `int?` variable. Use `??` to print a default value if it's null.

### ✅ Answer

```dart
void main() {
  int? userScore;

  // Before assignment — it's null
  print('Score: ${userScore ?? 'Not yet set'}');

  // Assign a value
  userScore = 42;
  print('Score: ${userScore ?? 'Not yet set'}');

  // Reset to null
  userScore = null;
  int displayScore = userScore ?? 0;
  print('Display score: $displayScore');
}
```

**Output:**
```
Score: Not yet set
Score: 42
Display score: 0
```

**Key concept:** `??` returns the right-hand value when the left side is `null`. It is called the **null coalescing operator**.

---

### ❓ Question 2
Write a function that accepts a `String?` and returns its length, or `0` if null.

### ✅ Answer

```dart
int safeLength(String? text) {
  return text?.length ?? 0;
}

// Arrow version
int safeLengthArrow(String? text) => text?.length ?? 0;

void main() {
  String? a = 'Hello, Dart!';
  String? b = null;
  String? c = '';

  print('Length of "$a": ${safeLength(a)}');  // 12
  print('Length of null:  ${safeLength(b)}');  // 0
  print('Length of "":   ${safeLength(c)}');   // 0

  // Bonus: show the difference between null and empty
  print('\nis null?  ${b == null}');    // true
  print('is empty? ${c?.isEmpty}');    // true
}
```

**Output:**
```
Length of "Hello, Dart!": 12
Length of null:  0
Length of "":   0

is null?  true
is empty? true
```

**Key concept:** `text?.length` safely accesses `.length` — if `text` is null, the whole expression is null instead of crashing. `?? 0` then provides the fallback.

---

### ❓ Question 3
Create a class with a `late` variable and initialize it in a method before using it.

### ✅ Answer

```dart
class AppConfig {
  late String apiUrl;
  late int timeout;
  late bool isDebugMode;

  void initialize({
    required String url,
    int timeoutSeconds = 30,
    bool debug = false,
  }) {
    apiUrl = url;
    timeout = timeoutSeconds;
    isDebugMode = debug;
    print('✅ Config initialized.');
  }

  void showConfig() {
    // Safe to use late variables here — they've been set by initialize()
    print('API URL:    $apiUrl');
    print('Timeout:    ${timeout}s');
    print('Debug mode: $isDebugMode');
  }
}

void main() {
  AppConfig config = AppConfig();

  // Accessing a late variable before initialization throws:
  // LateInitializationError: Field 'apiUrl' has not been initialized.

  config.initialize(url: 'https://api.myapp.com', debug: true);
  config.showConfig();
}
```

**Output:**
```
✅ Config initialized.
API URL:    https://api.myapp.com
Timeout:    30s
Debug mode: true
```

**Key concept:** `late` tells Dart "I promise this will be set before it's used." It avoids initializing a variable right away while keeping it non-nullable. Use it carefully — accessing a `late` variable before assignment causes a runtime error.

---

## Section 7 — Object-Oriented Programming

---

### ❓ Question 1
Create a `Person` class with `name` and `age`. Add a method `greet()` that prints a greeting. Create two objects and call `greet()`.

### ✅ Answer

```dart
class Person {
  String name;
  int age;

  Person(this.name, this.age);

  void greet() {
    print('Hi! I am $name and I am $age years old.');
  }

  bool isAdult() => age >= 18;
}

void main() {
  Person p1 = Person('Aarav', 25);
  Person p2 = Person('Meera', 16);

  p1.greet();
  p2.greet();

  print('${p1.name} is adult: ${p1.isAdult()}'); // true
  print('${p2.name} is adult: ${p2.isAdult()}'); // false
}
```

**Output:**
```
Hi! I am Aarav and I am 25 years old.
Hi! I am Meera and I am 16 years old.
Aarav is adult: true
Meera is adult: false
```

**Key concept:** `this.name` in the constructor is a shorthand that assigns the parameter to the instance variable. Each `Person` object has its own copy of `name` and `age`.

---

### ❓ Question 2
Create a `Shape` abstract class with an `area()` method. Implement it in `Triangle` and `Square` subclasses.

### ✅ Answer

```dart
import 'dart:math';

abstract class Shape {
  String get name; // Abstract getter
  double area();   // Abstract method

  // Concrete method — shared by all shapes
  void describe() {
    print('$name → Area: ${area().toStringAsFixed(2)} sq units');
  }
}

class Triangle extends Shape {
  double base;
  double height;

  Triangle(this.base, this.height);

  @override
  String get name => 'Triangle';

  @override
  double area() => 0.5 * base * height;
}

class Square extends Shape {
  double side;

  Square(this.side);

  @override
  String get name => 'Square';

  @override
  double area() => side * side;
}

class Circle extends Shape {
  double radius;

  Circle(this.radius);

  @override
  String get name => 'Circle';

  @override
  double area() => pi * radius * radius;
}

void main() {
  List<Shape> shapes = [
    Triangle(6, 4),
    Square(5),
    Circle(3),
  ];

  for (Shape shape in shapes) {
    shape.describe();
  }
}
```

**Output:**
```
Triangle → Area: 12.00 sq units
Square   → Area: 25.00 sq units
Circle   → Area: 28.27 sq units
```

**Key concept:** Abstract classes cannot be instantiated directly. Subclasses must implement all abstract methods. `@override` marks intentional overrides. `dart:math` provides `pi`.

---

### ❓ Question 3
Add a private `_password` field to a `User` class. Add a getter and a `changePassword()` method with validation.

### ✅ Answer

```dart
class User {
  String username;
  String email;
  String _password; // Private — only accessible within this file

  User({
    required this.username,
    required this.email,
    required String password,
  }) : _password = password;

  // Getter — read-only access (returns masked version)
  String get maskedPassword {
    if (_password.length <= 2) return '***';
    return _password[0] + ('*' * (_password.length - 2)) + _password[_password.length - 1];
  }

  bool verifyPassword(String input) => input == _password;

  void changePassword(String currentPassword, String newPassword) {
    if (!verifyPassword(currentPassword)) {
      print('❌ Incorrect current password.');
      return;
    }
    if (newPassword.length < 8) {
      print('❌ New password must be at least 8 characters.');
      return;
    }
    if (newPassword == currentPassword) {
      print('❌ New password must be different from the current one.');
      return;
    }
    _password = newPassword;
    print('✅ Password changed successfully.');
  }

  void showProfile() {
    print('Username: $username');
    print('Email:    $email');
    print('Password: $maskedPassword');
  }
}

void main() {
  User user = User(username: 'dart_dev', email: 'dev@dart.com', password: 'hello123');

  user.showProfile();
  print('');

  user.changePassword('wrongpass', 'newpass99');       // Wrong current
  user.changePassword('hello123', 'short');            // Too short
  user.changePassword('hello123', 'hello123');         // Same as old
  user.changePassword('hello123', 'securePass2025');   // Success

  print('');
  user.showProfile();
}
```

**Output:**
```
Username: dart_dev
Email:    dev@dart.com
Password: h*****3

❌ Incorrect current password.
❌ New password must be at least 8 characters.
❌ New password must be different from the current one.
✅ Password changed successfully.

Username: dart_dev
Email:    dev@dart.com
Password: s************5
```

**Key concept:** `_password` is private (library-level in Dart). Getters provide controlled read access. Validation in `changePassword()` demonstrates encapsulation — internal state is only changed through safe, controlled methods.

---

### ❓ Question 4
Create a `Vehicle` class and extend it to `Bike` and `Truck`. Override a `describe()` method in each.

### ✅ Answer

```dart
class Vehicle {
  String brand;
  int year;
  double engineCC;

  Vehicle(this.brand, this.year, this.engineCC);

  void describe() {
    print('Vehicle: $brand ($year) — ${engineCC}cc engine');
  }

  String get type => 'Vehicle';
}

class Bike extends Vehicle {
  bool hasFairing; // Whether it has an aerodynamic fairing

  Bike(String brand, int year, double engineCC, {this.hasFairing = false})
      : super(brand, year, engineCC);

  @override
  String get type => 'Bike';

  @override
  void describe() {
    print('🏍️  Bike: $brand ($year)');
    print('   Engine: ${engineCC}cc');
    print('   Fairing: ${hasFairing ? "Yes" : "No"}');
  }
}

class Truck extends Vehicle {
  double payloadTons; // Max cargo capacity

  Truck(String brand, int year, double engineCC, this.payloadTons)
      : super(brand, year, engineCC);

  @override
  String get type => 'Truck';

  @override
  void describe() {
    print('🚚 Truck: $brand ($year)');
    print('   Engine: ${engineCC}cc');
    print('   Payload: ${payloadTons} tons');
  }
}

void main() {
  List<Vehicle> fleet = [
    Bike('Royal Enfield', 2023, 350, hasFairing: false),
    Bike('Kawasaki Ninja', 2022, 650, hasFairing: true),
    Truck('Tata Prima', 2021, 5000, 25),
    Truck('Volvo FH', 2023, 12000, 40),
  ];

  for (Vehicle v in fleet) {
    v.describe();
    print('');
  }
}
```

**Output:**
```
🏍️  Bike: Royal Enfield (2023)
   Engine: 350.0cc
   Fairing: No

🏍️  Bike: Kawasaki Ninja (2022)
   Engine: 650.0cc
   Fairing: Yes

🚚 Truck: Tata Prima (2021)
   Engine: 5000.0cc
   Payload: 25.0 tons

🚚 Truck: Volvo FH (2023)
   Engine: 12000.0cc
   Payload: 40.0 tons
```

**Key concept:** `super(brand, year, engineCC)` passes arguments to the parent constructor. `@override` is used on `describe()` so each subclass has its own tailored output. The `List<Vehicle>` holds both `Bike` and `Truck` objects — this is polymorphism in action.

---

## Section 8 — Asynchronous Programming

---

### ❓ Question 1
Write an `async` function that simulates fetching a weather report after a 1-second delay and returns a string.

### ✅ Answer

```dart
Future<String> fetchWeatherReport(String city) async {
  print('⏳ Fetching weather for $city...');
  await Future.delayed(Duration(seconds: 1));

  // Simulated weather data
  Map<String, String> weatherData = {
    'Delhi':    '☀️  Sunny, 38°C — Stay hydrated!',
    'Mumbai':   '🌧️  Rainy, 28°C — Carry an umbrella.',
    'Shimla':   '❄️  Cold, 8°C  — Bundle up!',
    'Chennai':  '🌤️  Partly Cloudy, 33°C — Warm day.',
  };

  return weatherData[city] ?? '❓ Weather data not available for $city.';
}

Future<void> main() async {
  print('🌍 Weather App\n');

  List<String> cities = ['Delhi', 'Mumbai', 'Shimla', 'Kolkata'];

  for (String city in cities) {
    String report = await fetchWeatherReport(city);
    print('$city: $report\n');
  }

  print('✅ All weather reports loaded.');
}
```

**Output (each after ~1 second):**
```
🌍 Weather App

⏳ Fetching weather for Delhi...
Delhi: ☀️  Sunny, 38°C — Stay hydrated!

⏳ Fetching weather for Mumbai...
Mumbai: 🌧️  Rainy, 28°C — Carry an umbrella.

⏳ Fetching weather for Shimla...
Shimla: ❄️  Cold, 8°C  — Bundle up!

⏳ Fetching weather for Kolkata...
Kolkata: ❓ Weather data not available for Kolkata.

✅ All weather reports loaded.
```

**Key concept:** `async` marks a function as asynchronous. `await` pauses execution until the `Future` completes. The function still returns a `Future<String>` — callers can `await` it too.

---

### ❓ Question 2
Write a program that calls two async functions in sequence using `await`.

### ✅ Answer

```dart
Future<String> authenticateUser(String username, String password) async {
  print('🔐 Authenticating "$username"...');
  await Future.delayed(Duration(milliseconds: 800));

  if (username == 'admin' && password == 'secret') {
    return 'auth_token_xyz_789';
  } else {
    throw Exception('Invalid credentials.');
  }
}

Future<Map<String, dynamic>> fetchDashboard(String token) async {
  print('📊 Fetching dashboard with token: $token...');
  await Future.delayed(Duration(milliseconds: 600));

  return {
    'user': 'Admin User',
    'notifications': 5,
    'tasks': 12,
    'lastLogin': '2025-07-15 09:30 AM',
  };
}

Future<void> main() async {
  print('🚀 App Starting...\n');

  try {
    // Step 1: Authenticate
    String token = await authenticateUser('admin', 'secret');
    print('✅ Auth successful. Token received.\n');

    // Step 2: Fetch dashboard — only runs AFTER step 1 completes
    Map<String, dynamic> dashboard = await fetchDashboard(token);
    print('✅ Dashboard loaded.\n');

    print('─' * 30);
    print('Welcome, ${dashboard['user']}!');
    print('Notifications: ${dashboard['notifications']}');
    print('Pending Tasks: ${dashboard['tasks']}');
    print('Last Login:    ${dashboard['lastLogin']}');

  } catch (e) {
    print('❌ Error: $e');
  }
}
```

**Output:**
```
🚀 App Starting...

🔐 Authenticating "admin"...
✅ Auth successful. Token received.

📊 Fetching dashboard with token: auth_token_xyz_789...
✅ Dashboard loaded.

──────────────────────────────
Welcome, Admin User!
Notifications: 5
Pending Tasks: 12
Last Login:    2025-07-15 09:30 AM
```

**Key concept:** Each `await` blocks that function until the result is ready — so the dashboard fetch only starts after authentication succeeds. This makes async code read like synchronous code, top to bottom.

---

### ❓ Question 3
Create a stream that emits the squares of numbers from 1 to 5, one per second.

### ✅ Answer

```dart
// async* marks a function as a stream generator
// yield emits one value at a time
Stream<int> squaresStream(int count) async* {
  for (int i = 1; i <= count; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i * i; // Emit the square
  }
}

Future<void> main() async {
  print('📡 Starting stream of squares...\n');

  int total = 0;

  // await for loops over stream values as they arrive
  await for (int square in squaresStream(5)) {
    total += square;
    print('Received: $square  (Running total: $total)');
  }

  print('\n✅ Stream complete!');
  print('Sum of squares 1²+2²+3²+4²+5² = $total');
}
```

**Output (one line per second):**
```
📡 Starting stream of squares...

Received: 1   (Running total: 1)
Received: 4   (Running total: 5)
Received: 9   (Running total: 14)
Received: 16  (Running total: 30)
Received: 25  (Running total: 55)

✅ Stream complete!
Sum of squares 1²+2²+3²+4²+5² = 55
```

**Key concept:** `async*` + `yield` creates a `Stream`. `await for` listens to each value as it arrives. Streams are perfect for real-time data: sensor readings, chat messages, live scores, etc.

---

## Section 9 — Error Handling

---

### ❓ Question 1
Write a function `divide(int a, int b)` that throws a custom exception when `b` is zero. Handle it in `main()`.

### ✅ Answer

```dart
// Custom exception
class DivisionByZeroException implements Exception {
  final int dividend;

  DivisionByZeroException(this.dividend);

  @override
  String toString() =>
      'DivisionByZeroException: Cannot divide $dividend by zero.';
}

double divide(int a, int b) {
  if (b == 0) {
    throw DivisionByZeroException(a);
  }
  return a / b;
}

void main() {
  List<List<int>> testCases = [
    [10, 2],
    [15, 3],
    [7, 0],  // Will throw
    [20, 4],
    [9, 0],  // Will throw
  ];

  for (List<int> pair in testCases) {
    try {
      double result = divide(pair[0], pair[1]);
      print('${pair[0]} ÷ ${pair[1]} = $result');
    } on DivisionByZeroException catch (e) {
      print('⚠️  $e');
    }
  }
}
```

**Output:**
```
10 ÷ 2 = 5.0
15 ÷ 3 = 5.0
⚠️  DivisionByZeroException: Cannot divide 7 by zero.
20 ÷ 4 = 5.0
⚠️  DivisionByZeroException: Cannot divide 9 by zero.
```

**Key concept:** `implements Exception` is the standard way to define custom exceptions in Dart. Overriding `toString()` gives a helpful error message. `on DivisionByZeroException` catches only that specific type.

---

### ❓ Question 2
Create a custom `AgeValidationException` and throw it if an age is less than 0 or greater than 150.

### ✅ Answer

```dart
class AgeValidationException implements Exception {
  final int age;
  final String reason;

  AgeValidationException(this.age, this.reason);

  @override
  String toString() => 'AgeValidationException: Age "$age" — $reason';
}

class Person {
  String name;
  int _age;

  Person(this.name, int age) : _age = _validateAge(age);

  static int _validateAge(int age) {
    if (age < 0) {
      throw AgeValidationException(age, 'Age cannot be negative.');
    }
    if (age > 150) {
      throw AgeValidationException(age, 'Age exceeds the maximum limit of 150.');
    }
    return age;
  }

  int get age => _age;

  set age(int newAge) {
    _age = _validateAge(newAge);
  }

  @override
  String toString() => 'Person($name, age: $_age)';
}

void main() {
  List<Map<String, dynamic>> testData = [
    {'name': 'Alice', 'age': 30},
    {'name': 'Bob',   'age': -5},
    {'name': 'Carol', 'age': 200},
    {'name': 'David', 'age': 0},
    {'name': 'Eve',   'age': 150},
  ];

  for (var data in testData) {
    try {
      Person p = Person(data['name'], data['age']);
      print('✅ Created: $p');
    } on AgeValidationException catch (e) {
      print('❌ $e');
    }
  }
}
```

**Output:**
```
✅ Created: Person(Alice, age: 30)
❌ AgeValidationException: Age "-5" — Age cannot be negative.
❌ AgeValidationException: Age "200" — Age exceeds the maximum limit of 150.
✅ Created: Person(David, age: 0)
✅ Created: Person(Eve, age: 150)
```

**Key concept:** Validation in the constructor (via a static helper) ensures that a `Person` can never exist with an invalid age. Setters can also throw exceptions to protect state after construction. This is encapsulation and error handling working together.

---

### ❓ Question 3
Write an async function that simulates a failing API call and handle the error with `try/catch`.

### ✅ Answer

```dart
class ApiException implements Exception {
  final int statusCode;
  final String message;

  ApiException(this.statusCode, this.message);

  @override
  String toString() => 'ApiException [$statusCode]: $message';
}

Future<Map<String, dynamic>> fetchUserFromApi(int userId) async {
  await Future.delayed(Duration(milliseconds: 700));

  // Simulate different outcomes based on userId
  if (userId <= 0) {
    throw ApiException(400, 'Bad Request — Invalid user ID: $userId');
  }
  if (userId == 13) {
    throw ApiException(404, 'Not Found — No user with ID $userId');
  }
  if (userId > 1000) {
    throw ApiException(503, 'Service Unavailable — Server overloaded');
  }

  // Success
  return {
    'id': userId,
    'name': 'User $userId',
    'email': 'user$userId@example.com',
  };
}

Future<void> loadUser(int userId) async {
  print('📡 Fetching user #$userId...');
  try {
    Map<String, dynamic> user = await fetchUserFromApi(userId);
    print('✅ Loaded: ${user['name']} (${user['email']})');
  } on ApiException catch (e) {
    print('❌ API Error: $e');
  } catch (e) {
    print('❌ Unexpected error: $e');
  } finally {
    print('   Request for user #$userId complete.\n');
  }
}

Future<void> main() async {
  await loadUser(42);   // Success
  await loadUser(-1);   // 400 Bad Request
  await loadUser(13);   // 404 Not Found
  await loadUser(9999); // 503 Service Unavailable
}
```

**Output:**
```
📡 Fetching user #42...
✅ Loaded: User 42 (user42@example.com)
   Request for user #42 complete.

📡 Fetching user #-1...
❌ API Error: ApiException [400]: Bad Request — Invalid user ID: -1
   Request for user #-1 complete.

📡 Fetching user #13...
❌ API Error: ApiException [404]: Not Found — No user with ID 13
   Request for user #13 complete.

📡 Fetching user #9999...
❌ API Error: ApiException [503]: Service Unavailable — Server overloaded
   Request for user #9999 complete.
```

**Key concept:** `try/catch` works seamlessly with `async/await`. `on ApiException` catches the specific type. The `finally` block always runs — ideal for cleanup like closing connections or hiding loading spinners.

---

## 🏁 Quick Reference — Key Concepts Summary

| Concept | Example |
|---|---|
| String interpolation | `'Hello, $name! Age: ${age + 1}'` |
| Arrow function | `bool isEven(int n) => n % 2 == 0;` |
| Null coalescing | `String s = value ?? 'default';` |
| Safe call | `user?.email` |
| List filter | `list.where((x) => x > 0).toList()` |
| List transform | `list.map((x) => x * 2).toList()` |
| Async function | `Future<String> fetch() async { ... }` |
| Await result | `String s = await fetchData();` |
| Custom exception | `class MyEx implements Exception { ... }` |
| Catch specific | `on MyException catch (e) { ... }` |
| Abstract class | `abstract class Shape { double area(); }` |
| Override | `@override void describe() { ... }` |
| Private field | `String _password;` |
| Getter | `double get avg => total / count;` |
| Named params | `void fn({required String x, int y = 0})` |

---

> **Tip:** Run every code example yourself. Modify the values, break things on purpose, and observe how Dart responds. That is how real understanding is built. 💡
