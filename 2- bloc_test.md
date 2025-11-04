# 🛠️ Comprehensive Matchers for Flutter BLoC Testing

This reference covers primary and advanced matchers for testing BLoCs/Cubits across **state logic (`bloc_test`)**, **UI layer (`flutter_test`)**, and **mocking Bloc streams in widget tests**.

---

## I. 🎯 BLoC/State Logic Matchers (`bloc_test`)

These matchers verify the sequence, content, and type of states emitted by a BLoC/Cubit. They are used in the `expect: () => [...]` block of `blocTest`.

### A. Type, Identity & Comparison

| Matcher         | Purpose                                                            | Example                                    |
|-----------------|--------------------------------------------------------------------|--------------------------------------------|
| `isA<T>()`      | Asserts the object is an instance of type **T**                    | `isA<LoadingState>()`                      |
| `equals(value)` | Asserts exact equality (`==`/`hashCode` must be implemented)       | `equals(UserState(id: 1))`                 |
| `same(value)`   | Checks reference (identity) equality (same instance, not content)  | `same(initialState)`                       |
| `isNot(matcher)`| Asserts the object does **not** match the given matcher            | `isNot(isA<ErrorState>())`                 |
| `isNull`        | Checks if the value is `null`                                      | `isNull`                                   |
| `isNotNull`     | Checks if the value is **not** `null`                              | `isNotNull`                                |

#### Usage in `blocTest`
```dart
blocTest<MyBloc, MyState>(
  'emits [LoadingState, SuccessState] in order',
  build: () => MyBloc(),
  act: (bloc) => bloc.add(FetchEvent()),
  expect: () => [
    isA<LoadingState>(),
    equals(SuccessState(data: [1,2,3])),
  ],
);
```

---

### B. Property & Custom Logic Matchers (Advanced)

These matchers let you check for more granular state properties or custom validation.

| Matcher               | Purpose                                                                | Example                                                       |
|-----------------------|------------------------------------------------------------------------|---------------------------------------------------------------|
| `predicate<T>(fn)`    | Checks if object satisfies a custom boolean test function              | `predicate<UserState>((s) => s.count > 5)`                    |
| `hasLength(matcher)`  | Checks the `length` property of iterables/strings                      | `hasLength(greaterThan(0))`                                   |
| `isTrue` / `isFalse`  | Checks a boolean field                                                 | `expect(someCondition, isTrue)`                               |
| `inRange(low, high)`  | Checks that a value falls within an inclusive numeric range            | `predicate<ProductState>((s) => s.price, inRange(10, 100))`   |
| `allOf([m])`          | Asserts that **all** matchers pass                                     | `allOf(isA<ProductState>(), predicate((s) => s.price > 0))`   |
| `anyOf([m])`          | Asserts that **any** matcher passes                                    | `anyOf(isA<Success>(), isA<Empty>())`                         |

#### Custom Predicate Example
```dart
blocTest<MyBloc, MyState>(
  'emits a state with count > 5',
  build: () => MyBloc(),
  act: (bloc) => bloc.add(IncrementManyEvent()),
  expect: () => [
    predicate<MyState>((s) => s.count > 5),
  ],
);
```

---

### C. Collection Matchers (Iterables, Maps)

| Matcher                | Purpose                                                  | Example                                              |
|------------------------|----------------------------------------------------------|------------------------------------------------------|
| `contains(itemOrMatcher)`      | Checks if an iterable contains a matching element        | `contains(equals('Error'))`                          |
| `containsAllInOrder([items])`  | Checks for all elements in a list in order               | `containsAllInOrder(['a','b','c'])`                  |
| `everyElement(matcher)`        | Checks that **every** element matches a matcher         | `everyElement(isA<Product>())`                       |
| `isEmpty` / `isNotEmpty`       | Checks if iterable/map/string is empty/not empty         | `isNotEmpty`                                         |

#### List Emitted States Example
```dart
blocTest<ListBloc, ListState>(
  'emits states with non-empty results',
  build: () => ListBloc(),
  act: (bloc) => bloc.add(FetchListEvent()),
  expect: () => [
    isA<Loading>(),
    predicate<ListLoaded>((s) => s.items.isNotEmpty),
  ],
);
```

---

### D. Partial State Matching & Subset Checks

When states are complex, you may want to assert only a few fields.

| Matcher             | Purpose                                       | Example                                              |
|---------------------|-----------------------------------------------|------------------------------------------------------|
| `TypeMatcher`       | Only matches type                             | `isA<MyState>()`                                     |
| `predicate`         | Custom inline checks                          | `predicate<MyState>((s) => s.value == 42)`           |
| `mapContains(Map)`  | Partial match for Map fields                  | `predicate<MyState>((s) => {...} == {...})`          |

---

### E. Quick Matcher Reference

| Matcher | Purpose | Example |
| :--- | :--- | :--- |
| `isA<T>()` | Type check | `isA<LoadingState>()` |
| `equals(value)` | Exact equality (requires `==`/`hashCode`) | `equals(UserState(id: 1))` |
| `predicate<T>(fn)` | Custom boolean test | `predicate<UserState>((s) => s.count > 5)` |
| `contains(item)` | Iterable contains element | `contains(equals('Error'))` |
| `everyElement(m)` | All elements match | `everyElement(isA<Product>())` |
| `isEmpty` / `isNotEmpty` | Empty/non-empty check | `isNotEmpty` |

---

## II. 🤖 Mocking BLoC in Widget/UI Tests

Sometimes you need to control your BLoC/Cubit state sequence in a widget test (for the UI layer).  
**This does NOT refer to mocking underlying repo/services, but directly controlling the Bloc stream itself.**

### Mocking Bloc/Cubit Output Stream Using `whenListen`

```dart
whenListen(
  mockBloc,
  Stream.fromIterable([
    TodoListLoading(),
    TodoListLoaded(todos: testTodos),
  ]),
  initialState: TodoListInitial(),
);
```

- **Purpose:**  
  This sets up the `mockBloc` so that when it is used in a widget, it will "emit" a controlled flow of states.  
  This is most useful when pumping your widget with a mocked Bloc using `BlocProvider.value` or similar.

#### Example Usage in a Widget Test

```dart
testWidgets('renders todo list loaded state', (tester) async {
  whenListen(
    mockBloc,
    Stream.fromIterable([
      TodoListLoading(),
      TodoListLoaded(todos: testTodos),
    ]),
    initialState: TodoListInitial(),
  );

  await tester.pumpWidget(
    BlocProvider.value(
      value: mockBloc,
      child: TodoListView(),
    ),
  );

  expect(find.byType(CircularProgressIndicator), findsOneWidget);
  await tester.pump(); // Triggers next state
  expect(find.text('First Todo'), findsOneWidget); // e.g., testTodos[0]
});
```
- **Notes:**  
  - This only mocks the stream of the Bloc/Cubit for widget tests; you can omit mocking repositories or services.
  - Use this when you want to control exactly which states your UI will receive in a test.

---

## III. ✨ Advanced BLoC Testing (`bloc_test`) Utilities

Handy utilities for more control over bloc/cubit testing logic.

| Utility                 | Description                                                      | Example                                  |
|-------------------------|------------------------------------------------------------------|------------------------------------------|
| `build: () => bloc`     | **Required:** Instantiates the BLoC/Cubit for testing            | `build: () => CounterCubit()`            |
| `act: (bloc) => ...`    | Triggers state changes, e.g., by sending events                  | `act: (bloc) => bloc.add(FetchEvent())`  |
| `skip: n`               | Skips `n` first emitted states before assertion                  | `skip: 1`                                |
| `wait: Duration`        | Waits before verifying expectations (async flows)                | `wait: const Duration(milliseconds: 100)`|
| `verify: () => ...`     | Confirms correct calls to mocks/dependencies after tests         | `verify(() => mock.fetch()).called(1)`   |
| `setUp: () {}`          | Set up resources/mocks before test starts                        | `setUp: () => {...}`                     |
| `tearDown: () {}`       | Clean up resources after each test                               | `tearDown: () => {...}`                  |

---

### IV. Quick Reference Table: `blocTest` Parameters

| Param       | Purpose                          | Example                                  |
|-------------|----------------------------------|------------------------------------------|
| `build`     | Returns BLoC/Cubit instance      | `build: () => CounterCubit()`            |
| `act`       | Runs actions/events on BLoC      | `act: (bloc) => bloc.increment()`        |
| `expect`    | List of matchers/states expected | `expect: () => [Loading(), Loaded()]`    |
| `wait`      | Delay before expectation         | `wait: const Duration(milliseconds: 50)` |
| `skip`      | Skip first n states              | `skip: 1`                                |
| `verify`    | After expectations, verify calls | `verify: (_) => mockRepo.called(1)`      |
| `setUp`     | Prepare environment              | `setUp: () => {...}`                     |
| `tearDown`  | Clean up                         | `tearDown: () => {...}`                  |

---

## V. Example: Full BLoC Test Using All Patterns

```dart
blocTest<UserBloc, UserState>(
  'emits [Loading, Loaded] with correct user when fetched',
  build: () {
    // Arrange
    final mockRepository = MockRepository();
    when(() => mockRepository.fetchUser())
        .thenAnswer((_) async => User(id: 42));
    return UserBloc(mockRepository);
  },
  act: (bloc) => bloc.add(FetchUser()),
  expect: () => [
    isA<Loading>(),
    predicate<UserState>((s) => s.user?.id == 42),
  ],
  verify: (bloc) {
    verify(() => bloc.repository.fetchUser()).called(1);
  },
  skip: 1,
  wait: const Duration(milliseconds: 20),
);
```
