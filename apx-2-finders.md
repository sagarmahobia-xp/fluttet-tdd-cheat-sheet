# Appendix 2 — Finders (Flutter)

A consolidated reference for locating widgets in tests using `flutter_test`'s `find` API. Includes core finders, composition patterns, refinement helpers, and practical recipes.

> Related:
> - Matchers: `apx-1.md`
> - Widget tests guide: `3- widget_tests.md`
> - Integration tests guide: `4- integration_test.md`

---

## 1) Core Finders

| Finder | Purpose | Example |
|---|---|---|
| `find.byType(Type)` | Find widgets by concrete type | `find.byType(TextField)` |
| `find.bySubtype<T>()` | Find widgets by subtype/interface | `find.bySubtype<StatefulWidget>()` |
| `find.byKey(Key)` | Find widgets by a unique key | `find.byKey(const Key('submitBtn'))` |
| `find.text(String)` | Find text widgets with exact string | `find.text('Confirm')` |
| `find.textContaining(Pattern, {findRichText})` | Find text by substring/regex; can search RichText | `find.textContaining(RegExp('^Err'), findRichText: true)` |
| `find.byTooltip(String)` | Find widgets with tooltip | `find.byTooltip('Back')` |
| `find.byIcon(IconData)` | Find widgets by icon | `find.byIcon(Icons.add)` |
| `find.bySemanticsLabel(Pattern)` | Find by accessibility label (supports RegExp) | `find.bySemanticsLabel(RegExp('Profile'))` |
| `find.byWidget(Widget)` | Find by an exact widget instance | `find.byWidget(myCustomWidget)` |
| `find.byWidgetPredicate(bool Function(Widget))` | Find by custom widget predicate | `find.byWidgetPredicate((w) => w is Text && (w as Text).data!.startsWith('Hi'))` |
| `find.byElementPredicate(bool Function(Element))` | Find by custom element predicate | `find.byElementPredicate((e) => e.renderObject.attached)` |
| `find.descendant({required of, required matching, bool matchRoot = false})` | Find descendants of a parent Finder | `find.descendant(of: find.byType(Card), matching: find.text('Name'))` |
| `find.ancestor({required of, required matching, bool matchRoot = false})` | Find ancestors of a child Finder | `find.ancestor(of: find.text('Error'), matching: find.byType(AlertDialog))` |

---

## 2) Refinement Helpers

- `finder.first`, `finder.last`, `finder.at(index)`, `finder.hitTestable()`

---

## 3) Composition Patterns

- Descendant in a parent:
```dart
find.descendant(of: find.byType(Card), matching: find.text('Name'));
```

- Ancestor of a child:
```dart
find.ancestor(of: find.text('Error'), matching: find.byType(AlertDialog));
```

---

## 4) Rich Text & i18n

- `find.textContaining(pattern, findRichText: true)` for `RichText`
- `find.bySemanticsLabel(Pattern)` for accessibility/localized labels

---

## 5) Practical Recipes

- Nth item in a list + tap:
```dart
await tester.scrollUntilVisible(find.byType(ListTile).at(20), 200.0);
await tester.tap(find.byType(ListTile).at(20));
```

- Icon inside AppBar:
```dart
await tester.tap(find.descendant(of: find.byType(AppBar), matching: find.byIcon(Icons.search)).first);
```

---

## 6) References
- flutter_test finders API: https://api.flutter.dev/flutter/flutter_test/CommonFinders-class.html
- Widgets testing overview: https://docs.flutter.dev/cookbook/testing/widget
