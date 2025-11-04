# 🚀 Comprehensive Cheat Sheet for Flutter Integration Tests (`integration_test`)

This guide summarizes best practices and patterns for integration testing in Flutter apps—how to set up, interact with widgets, verify outcomes, and control app state across screens.

---

## I. 📦 Setting Up Integration Tests

- Use [`integration_test`](https://pub.dev/packages/integration_test) for full app/run tests.
- Recommended directory: `integration_test/` at project root.
- Entry file typical: `integration_test/app_test.dart`

### A. Boilerplate

```dart
import 'package:integration_test/integration_test.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:my_app/main.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('full app integration test', (tester) async {
    // Pump the main app
    await tester.pumpWidget(MyApp());
    // ... rest of the test
  });
}
```

---

## II. 🔎 Finders & Interactions

### A. Widget Finders

| Finder                    | Purpose                             | Example                                     |
|---------------------------|-------------------------------------|---------------------------------------------|
| `find.byType(Type)`       | Find widgets by type                | `find.byType(TextField)`                    |
| `find.byKey(Key)`         | Find widget by key                  | `find.byKey(const Key('nextBtn'))`          |
| `find.text(String)`       | Find widget displaying text         | `find.text('Welcome')`                      |

### B. Widget Actions

| Action                      | Purpose                                   | Example                                        |
|-----------------------------|-------------------------------------------|------------------------------------------------|
| `tester.tap(finder)`        | Tap on a widget                           | `await tester.tap(find.byType(ElevatedButton))`|
| `tester.enterText(finder, text)` | Enter text in widget                 | `await tester.enterText(find.byKey(inputKey), 'test@mail.com')` |
| `tester.pump()` or `pumpAndSettle()` | Advance frame/render               | `await tester.pumpAndSettle()`                 |
| `tester.scrollUntilVisible()` | Scroll until widget visible             | `await tester.scrollUntilVisible(find.text('Buy Now'), 100)`     |

### C. Navigation

Assert the presence of widgets indicating screen transitions.

```dart
await tester.tap(find.text('Login'));
await tester.pumpAndSettle();
// Now check for a widget on the new screen
expect(find.text('Dashboard'), findsOneWidget);
```

---

## III. 🧪 Matchers for Verifying Outcomes

Use standard widget test matchers:

| Matcher             | Purpose                         | Example                                         |
|---------------------|---------------------------------|-------------------------------------------------|
| `findsOneWidget`    | One widget found                | `expect(find.text('Logout'), findsOneWidget)`   |
| `findsNothing`      | No widget found                 | `expect(find.byKey(Key('error')), findsNothing)`|
| `findsNWidgets(n)`  | n widgets found                 | `expect(find.byType(ItemCard), findsNWidgets(5))`|
| `findsWidgets`      | >=1 widgets found               | `expect(find.byType(Icon), findsWidgets)`       |

---

## IV. 🤖 Mocking & App State in Integration Tests

- **Integration tests favor real data/endpoints;** only mock services if absolutely necessary.
- App-level state (e.g., logged-in user) can be controlled via:
  - Launching with a test/fixture account
  - Interacting with login screens directly
  - Using dependency injection for test environments

#### Example: BLoC State Control

If your app uses BLoC, you can inject test Cubit/BLoC via providers:

```dart
await tester.pumpWidget(
  BlocProvider.value(
    value: testBloc, // Test-configured or mock bloc/cubit
    child: MyApp(),
  ),
);
```
> Note: Integration tests typically validate the whole widget tree and real services (not just mocked states).

---

## V. 🏃‍♂️ Multi-step/Workflow Example

```dart
testWidgets('completes purchase workflow', (tester) async {
  await tester.pumpWidget(MyApp());
  
  // Go to product list
  expect(find.text('Products'), findsOneWidget);

  // Select item
  await tester.tap(find.text('Item 1'));
  await tester.pumpAndSettle();

  // Add to cart
  await tester.tap(find.byKey(Key('addToCartBtn')));
  await tester.pumpAndSettle();

  // Go to checkout
  await tester.tap(find.byKey(Key('cartIcon')));
  await tester.pumpAndSettle();

  // Complete checkout
  await tester.enterText(find.byKey(Key('addressField')), '123 Main St');
  await tester.tap(find.text('Order'));
  await tester.pumpAndSettle();

  // Final assertion: thank you screen
  expect(find.text('Thank you for your purchase!'), findsOneWidget);
});
```

---

## VI. 🚦 Integration Test Patterns & Table

| Step      | Purpose                           | Example                                        |
|-----------|-----------------------------------|------------------------------------------------|
| Arrange   | Pump main app, prepare services   | `await tester.pumpWidget(MyApp())`             |
| Act       | Simulate gestures, input, nav     | `await tester.tap(...)`, `enterText(...)`      |
| Assert    | Expect widget(s) outcome/state    | `expect(find.text('Success'), findsOneWidget)` |
| Pump      | Advance app state/frame           | `await tester.pumpAndSettle()`                 |

---

## VII. 📄 Running Integration Tests

```bash
# Run a specific integration test
flutter test integration_test/app_test.dart

# Run all integration tests
flutter test integration_test/

# Run on web
flutter test integration_test/app_test.dart -d chrome
```

