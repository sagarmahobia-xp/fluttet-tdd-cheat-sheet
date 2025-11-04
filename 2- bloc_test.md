# 🛠️ Comprehensive Matchers for Flutter BLoC Testing

This reference covers primary and advanced matchers for testing BLoCs/Cubits across **state logic (`bloc_test`)**, **UI layer (`flutter_test`)**, and **mocking Bloc streams in widget tests**.

---

## I. 🤖 Mocking BLoC in Widget/UI Tests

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

## II. ✨ Advanced BLoC Testing (`bloc_test`) Utilities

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

## III. Quick Reference Table: `blocTest` Parameters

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

## IV. 📡 Stream Matchers for BLoC Streams

Prefer `blocTest`’s `expect: () => [...]`. For direct stream assertions, see Appendix 1 (Stream Matchers).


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
