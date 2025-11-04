# 🧪 Flutter Widget Tests Guide (`flutter_test`)

Practical guide for writing effective widget tests in Flutter—patterns, mocking, and interaction testing.
 

## I. 🗂️ Mocking and UI State Control

Widget tests often require _mocking_ state or BLoCs/Cubits to control the UI behaviour.

### A. Mocking BLoC/Cubit Streams for Widgets

Use `whenListen` (from `bloc_test`) to inject desired state sequences for UI tests.

```dart
whenListen(
  mockBloc,
  Stream.fromIterable([
    MyLoadingState(),
    MyLoadedState(data: testData),
  ]),
  initialState: MyInitialState(),
);

await tester.pumpWidget(
  BlocProvider.value(
    value: mockBloc,
    child: MyWidgetUnderTest(),
  ),
);
```
- Useful for forcing widget into loading/loaded/error state without real repo calls.

### B. Mocking Callbacks & Controllers

For stateless widgets or widgets relying on callbacks:

```dart
final wasTapped = ValueNotifier(false);

await tester.pumpWidget(
  MyButton(onTap: () => wasTapped.value = true),
);

await tester.tap(find.byType(MyButton));
expect(wasTapped.value, isTrue);
```

For TextFields:

```dart
final controller = TextEditingController();

await tester.pumpWidget(
  TextField(controller: controller),
);

await tester.enterText(find.byType(TextField), 'new value');
expect(controller.text, equals('new value'));
```

---

## II. 🚦 Common Widget Test Patterns

### A. Arrangement & Setup

- Prepare mock BLoC/Controllers before the test.
- Pump widget within any necessary providers/material apps.

### B. Action/Interaction

- Simulate user input or touch (`tester.tap`, `tester.enterText`, etc).
- Use `await tester.pump()` or `pumpAndSettle()` to progress animations, state, or transitions.

### C. Assertion/Expectation

- Use Finders+Matchers to assert presence, count, and properties.
- Example:
  ```dart
  expect(find.text('Welcome'), findsOneWidget);        // existence
  expect(find.byType(ElevatedButton), findsNWidgets(2)); // count
  expect(find.byKey(Key('errorMsg')), findsNothing);   // absence
  ```

---

## III. 🏆 Example: Widget Test with BLoC Mocking

```dart
testWidgets('shows loaded data after loading', (tester) async {
  // Arrange: mock bloc stream sequence
  whenListen(
    mockBloc,
    Stream.fromIterable([
      LoadingState(),
      LoadedState(items: ['A', 'B']),
    ]),
    initialState: InitialState(),
  );

  // Pump widget
  await tester.pumpWidget(
    BlocProvider.value(
      value: mockBloc,
      child: MyListView(),
    ),
  );

  // Loading spinner is visible first
  expect(find.byType(CircularProgressIndicator), findsOneWidget);

  // Transition to loaded state
  await tester.pump(); 

  // Assert loaded items
  expect(find.text('A'), findsOneWidget);
  expect(find.text('B'), findsOneWidget);

  // Assert error is absent
  expect(find.text('Error'), findsNothing);
});
```

---

## IV. 📝 Widget Test Quick Reference

| Step        | Action                            | Example                               |
|-------------|-----------------------------------|---------------------------------------|
| Arrange     | Build widget, set up mocks        | `whenListen(...)`<br/>providers setup |
| Act         | Simulate interaction/input        | `tester.tap(find.byType(...))`        |
| Assert      | Expect widget(s) state/value      | `expect(find.text('OK'), findsOneWidget)` |
| Pump        | Progress widget state/animation   | `await tester.pump()`<br/>`pumpAndSettle()` |

