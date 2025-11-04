# 🧪 Comprehensive Cheat Sheet for Flutter Unit Tests (`test`)

This guide covers essentials and advanced practices for writing pure Dart/Flutter unit tests with the [`test`](https://pub.dev/packages/test) package—assertions, matchers, arrangement, mocking logic, and patterns.

---

## I. 🎯 Common Matchers for Unit Assertions

Matchers check variable values, error types, and collection contents.

### A. Basic Value Matchers

| Matcher             | Purpose                                        | Example                            |
|---------------------|------------------------------------------------|------------------------------------|
| `equals(value)`     | Checks for equality                            | `expect(actual, equals(42))`       |
| `isA<T>()`          | Checks for type                                | `expect(obj, isA<MyClass>())`      |
| `isNot(value)`      | Checks value not equal                         | `expect(actual, isNot('error'))`   |
| `isNull`            | Asserts value is null                          | `expect(actual, isNull)`           |
| `isNotNull`         | Asserts value is non-null                      | `expect(actual, isNotNull)`        |
| `isTrue` / `isFalse`| Checks for boolean value                       | `expect(condition, isTrue)`        |

### B. Error and Exception Matchers

| Matcher                 | Purpose                               | Example                                      |
|-------------------------|---------------------------------------|----------------------------------------------|
| `throwsException`       | Checks that code throws any exception | `expect(() => throwSome(), throwsException)` |
| `throwsA(matcher)`      | Checks throws specific error/matcher  | `expect(() => throwSome(), throwsA(isA<MyErr>()))` |

### C. Collection Matchers

| Matcher                | Purpose                                    | Example                                    |
|------------------------|--------------------------------------------|--------------------------------------------|
| `contains(value)`      | List/map/iterable contains value           | `expect(items, contains(3))`               |
| `containsAll([...])`   | Contains all values                        | `expect(items, containsAll([1, 2]))`       |
| `everyElement(matcher)`| All elements match                         | `expect(items, everyElement(isNonNegative))`|
| `hasLength(n)`         | Has length                                 | `expect(items, hasLength(3))`              |
| `isEmpty` / `isNotEmpty`| Is empty/non-empty iterable              | `expect(map, isNotEmpty)`                  |


### D. Advanced Matchers

| Matcher                   | Purpose                                 | Example                                     |
|---------------------------|-----------------------------------------|---------------------------------------------|
| `predicate(fn)`           | Custom boolean function for match       | `expect(val, predicate((x) => x > 5))`      |
| `allOf([m, ...])`         | Satisfies all matchers                  | `expect(val, allOf(isA<int>(), greaterThan(0)))` |
| `anyOf([m, ...])`         | Satisfies any matcher                   | `expect(status, anyOf(isOk, isPending))`    |
| `greaterThan(n)` / `lessThan(n)` | Greater/Less than             | `expect(num, greaterThan(10))`              |
| `closeTo(value, delta)`   | Value is close to within delta          | `expect(x, closeTo(3.14, 0.01))`            |

---

## II. 🔎 Organizing Unit Tests

### A. Basic Structure

```dart
void main() {
  group('Calculator', () {
    test('adds two values', () {
      final result = add(2, 3);
      expect(result, equals(5));
    });

    test('throws on null input', () {
      expect(() => add(null, 2), throwsA(isA<ArgumentError>()));
    });
  });
}
```
- Use `group` to logically organize related tests.
- Use `setUp`/`tearDown` for per-test resource management.

### B. Test Lifecycle Hooks

| Hook       | Purpose                              | Example                                       |
|------------|--------------------------------------|-----------------------------------------------|
| `setUp`    | Runs before each test in a group     | `setUp(() { /* reset variables */ })`         |
| `tearDown` | Runs after each test in a group      | `tearDown(() { /* cleanup */ })`              |

---

## III. 🤖 Mocking Dependencies in Unit Tests

Mock objects/services/libraries to isolate the unit under test, using packages like [`mocktail`](https://pub.dev/packages/mocktail) or [`mockito`](https://pub.dev/packages/mockito).

### A. Creating a Mock Class

| Purpose | Syntax (Mocktail) | Example |
| :--- | :--- | :--- |
| **Create Mock** | `class MockT extends Mock implements T {}` | `class MockAuthRepo extends Mock implements AuthRepository {}` |
| **Instantiate** | Create a `late` instance in `main()` or `setUp()`. | `late MockAuthRepo mockRepo;` <br> `setUp(() => mockRepo = MockAuthRepo());` |
| **Fallback Values** | Register a default value for complex, custom types used in `any()`. | `setUpAll(() { registerFallbackValue(const User.empty()); });` |

### B. Stubbing (The `when` Phase)

Pre-program the mock to return a specific value or throw an exception.

| Scenario | Async Method (`Future`) | Sync Method |
| :--- | :--- | :--- |
| **Success / Value** | `when(() => mock.fetch()).**thenAnswer**((_) async => 'data');` | `when(() => mock.getSync()).**thenReturn**('value');` |
| **Return Null** | `when(() => mock.fetch()).thenAnswer((_) async => null);` | `when(() => mock.getSync()).thenReturn(null);` |
| **Throw Exception** | `when(() => mock.fetch()).**thenThrow**('Error!');` | `when(() => mock.getSync()).**thenThrow**(Exception());` |

> **💡 Note:** Always use **`thenAnswer`** for `Future` methods.

### C. Verification (The `verify` Phase)

Confirm that the mocked method was called with the correct arguments.

| Purpose | Syntax | Description |
| :--- | :--- | :--- |
| **Called Exactly N Times** | `verify(() => mock.method()).called(2);` | Assert method was called exactly twice. |
| **Never Called** | `verifyNever(() => mock.method());` | Assert method was *never* invoked. |
| **No More Calls** | `verifyNoMoreInteractions(mock);` | Assert *no other* methods on this mock were called. |

### D. Argument Matching

Use these **only** inside `when()` for stubbing and `verify()` for verification.

| Matcher | Purpose | Example |
| :--- | :--- | :--- |
| `any()` | Matches **any argument** of the expected type. | `verify(() => mock.save(any()));` |
| `any(named: 'param')` | Matches any value for a **named argument**. | `verify(() => mock.update(id: any(named: 'id')));` |
| `argThat(matcher)` | Matches an argument that satisfies a matcher. | `verify(() => mock.save(argThat(isA<User>())));` |
| `captureAny()` | Captures the argument value for later inspection. | `final args = verify(() => mock.save(captureAny())).captured;` |

### E. Mock Utility Commands

| Command | Purpose |
| :--- | :--- |
| `reset(mock)` | Clears all **stubbing** (`when`) and **interaction history** (`verify`). Use in `tearDown`. |
| `clearInteractions(mock)` | Only clears the **interaction history**, leaving stubbing intact. |

### F. Creating/Using Mocks - Example

```dart
// With mocktail:
class MockApi extends Mock implements ApiService {}

void main() {
  late MockApi api;
  setUp(() {
    api = MockApi();
  });

  test('calls getData', () async {
    when(() => api.getData()).thenAnswer((_) async => 'ok');
    final result = await api.getData();
    expect(result, equals('ok'));
    verify(() => api.getData()).called(1);
  });
}
```

---

## IV. 🚦 Common Unit Test Patterns

### A. Arrange-Act-Assert (AAA)

- **Arrange:** Set up mocks, dependencies, values.
- **Act:** Run the function being tested.
- **Assert:** Check results using `expect` and matchers.

```dart
test('should return true for even numbers', () {
  // Arrange
  final number = 4;
  
  // Act
  final result = isEven(number);
  
  // Assert
  expect(result, isTrue);
});
```

### B. Exception Testing

```dart
test('should throw on null input', () {
  expect(() => parseData(null), throwsA(isA<ArgumentError>()));
});
```

### C. Collection/Multiple Value Pattern

```dart
test('all users are active', () {
  final users = [User(active: true), User(active: true)];
  expect(users, everyElement(predicate((u) => u.active)));
});
```

---

## V. 📝 Unit Test Quick Reference Table

| Step     | Purpose                      | Example                                |
|----------|------------------------------|----------------------------------------|
| Arrange  | Prepare data, mocks, setup   | `final mockRepo = MockRepo()`          |
| Act      | Invoke function/method       | `final result = api.fetch()`           |
| Assert   | Validate results/behavior    | `expect(result, equals(...))`          |
| Error    | Assert thrown exceptions     | `expect(() => call(), throwsException)`|
| setUp    | Per-test setup               | `setUp(() {})`                         |

---

## VI. 🏆 Example: Unit Test with Mocking

```dart
void main() {
  group('AuthService', () {
    late MockAuthRepo mockRepo;
    late AuthService service;

    setUp(() {
      mockRepo = MockAuthRepo();
      service = AuthService(repo: mockRepo);
    });

    test('returns user on login', () async {
      when(() => mockRepo.login('user', 'pass')).thenAnswer((_) async => User(id: 1));
      final user = await service.login('user', 'pass');
      expect(user, isA<User>());
      verify(() => mockRepo.login('user', 'pass')).called(1);
    });

    test('throws on invalid credentials', () async {
      when(() => mockRepo.login(any(), any())).thenThrow(AuthException('fail'));
      expect(() => service.login('bad', 'bad'), throwsA(isA<AuthException>()));
    });
  });
}
```
