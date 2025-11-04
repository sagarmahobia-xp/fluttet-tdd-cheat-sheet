# Appendix 1 — Matchers (Flutter/Dart)

Central index of commonly used matchers across unit tests (`package:test`), widget tests (`flutter_test`), streams, and BLoC tests (`bloc_test`). Each item includes a short purpose and a minimal example.

> See also:
> - Unit tests: `1- unit_tests.md`
> - BLoC tests: `2- bloc_test.md`
> - Widget tests: `3- widget_tests.md`
> - Integration tests: `4- integration_test.md`

---

## 1) Core Matchers (package:test + matcher)

### A. Values & Types
- `equals(value)` — exact equality
  - `expect(result, equals(42));`
- `isA<T>()` — type check
  - `expect(obj, isA<MyClass>());`
- `same(instance)` — identical object (reference)
  - `expect(x, same(x));`
- `isNull` / `isNotNull`
  - `expect(optional, isNotNull);`
- `isTrue` / `isFalse`
  - `expect(flag, isTrue);`
- `isEmpty` / `isNotEmpty`
  - `expect(items, isNotEmpty);`
- `hasLength(matcher|int)`
  - `expect(list, hasLength(greaterThan(2)));`

### B. Numbers
- `greaterThan(n)` / `lessThan(n)`
  - `expect(score, greaterThan(0));`
- `greaterThanOrEqualTo(n)` / `lessThanOrEqualTo(n)`
  - `expect(n, greaterThanOrEqualTo(10));`
- `inInclusiveRange(a, b)`
  - `expect(age, inInclusiveRange(18, 99));`
- `closeTo(value, delta)`
  - `expect(piApprox, closeTo(3.14, 0.01));`
- `moreOrLessEquals(value, epsilon: e)` (double tolerant)
  - `expect(opacity, moreOrLessEquals(0.5, epsilon: 0.01));`

### C. Strings
- `startsWith(sub)` / `endsWith(sub)`
  - `expect('main.dart', endsWith('.dart'));`
- `contains(sub)`
  - `expect(message, contains('success'));`
- `stringContainsInOrder([subs])`
  - `expect('a-b-c', stringContainsInOrder(['a','b','c']));`
- `equalsIgnoringCase(str)`
  - `expect('OK', equalsIgnoringCase('ok'));`
- `equalsIgnoringWhitespace(str)`
  - `expect('a  b', equalsIgnoringWhitespace('a b'));`
- `matches(RegExp|pattern)`
  - `expect('2025-11-04', matches(RegExp(r'^\d{4}-\d{2}-\d{2}$')));`

### D. Collections (List/Set/Map/Iterable)
- `contains(valueOrMatcher)`
  - `expect(items, contains(3));`
- `containsAll(list)` / `containsAllInOrder(list)`
  - `expect(['a','b','c'], containsAllInOrder(['a','c']));`
- `orderedEquals(list)` / `unorderedEquals(list)`
  - `expect([1,2,3], unorderedEquals([3,2,1]));`
- `anyElement(matcher)` / `everyElement(matcher)`
  - `expect(nums, anyElement(greaterThan(10)));`
- `containsPair(key, value)` (Map)
  - `expect({'a':1}, containsPair('a', 1));`

### E. Errors & Exceptions
- `throwsA(matcher)`
  - `expect(() => fn(), throwsA(isA<StateError>()));`
- `throwsException`
  - `expect(() => parse('bad'), throwsException);`
- `returnsNormally`
  - `expect(() { final _ = 2+2; }, returnsNormally);`

### F. Async (Futures)
- `completion(matcher)`
  - `expect(fetchValue(), completion(equals('ok')));`

---

## 2) Stream Matchers (expectLater)
Use with `expectLater(stream, matcher)`.

- `emits(valueOrMatcher)`
  - `expectLater(stream, emits(isA<int>()));`
- `emitsInOrder([...])`
  - `expectLater(stream, emitsInOrder([1, 2, 3, emitsDone]));`
- `emitsThrough(matcher)`
  - `expectLater(stream, emitsThrough(contains('OK')));`
- `emitsError(matcher)`
  - `expectLater(stream, emitsError(isA<Exception>()));`
- `emitsDone`
  - `expectLater(stream, emitsDone);`

---

## 3) Widget Matchers (flutter_test)
Use with finders: `expect(finder, matcher)`.

- `findsOneWidget` / `findsNothing`
  - `expect(find.text('Login'), findsOneWidget);`
- `findsNWidgets(n)` / `findsWidgets`
  - `expect(find.byType(ListTile), findsNWidgets(3));`
- `matchesGoldenFile(path)` (golden testing)
  - `await expectLater(find.byType(MyWidget), matchesGoldenFile('goldens/my_widget.png'));`

Handy numeric checks within widget tests:
- `closeTo(value, delta)`
- `moreOrLessEquals(value, epsilon: e)`

---

## 4) BLoC/Cubit Matchers (bloc_test)
Used inside `expect: () => [ ... ]` in `blocTest`:

- Type and equality: `isA<T>()`, `equals(value)`, `isNot(...)`, `same(instance)`
- Property checks: `predicate<State>((s) => s.count > 0)`, `hasLength(...)`
- Combinators: `allOf([...])`, `anyOf([...])`

Example:
```dart
blocTest<MyBloc, MyState>(
  'emits [Loading, Loaded] with data',
  build: () => MyBloc(),
  act: (b) => b.add(Fetch()),
  expect: () => [
    isA<Loading>(),
    predicate<MyState>((s) => s.items.isNotEmpty),
  ],
);
```

Direct stream assertions (alternative to `expect:`):
```dart
expectLater(bloc.stream, emitsInOrder([isA<Loading>(), isA<Loaded>(), emitsDone]));
```

---

## 5) Quick Picks by Situation

- Check a value within range: `inInclusiveRange(a, b)`
- Compare doubles: `closeTo` or `moreOrLessEquals`
- Partial list content in order: `containsAllInOrder([...])`
- Verify thrown error type: `throwsA(isA<SomeError>())`
- Wait for a Future result: `completion(matcher)`
- Verify BLoC emitted sequence: `blocTest expect: []` or `emitsInOrder([...])`

---

## 6) References
- package:test: https://pub.dev/packages/test
- matcher package: https://pub.dev/packages/matcher
- flutter_test: https://api.flutter.dev/flutter/flutter_test/flutter_test-library.html
- bloc_test: https://pub.dev/packages/bloc_test
