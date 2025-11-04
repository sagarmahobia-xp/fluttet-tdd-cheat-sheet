# 🏗️ Dependency Injection & Clean Architecture Cheat Sheet (Flutter with GetIt + Injectable)

This guide combines **Flutter dependency injection** with the [GetIt](https://pub.dev/packages/get_it) and [injectable](https://pub.dev/packages/injectable) packages plus **Clean Architecture** with layer breakdowns: **Data, Domain, Presentation** and their DI roles.

---

## I. 🚦 Dependency Injection (DI) in Flutter

### A. What is GetIt?

GetIt is a simple service locator (like DI container).
Register your types once and access them anywhere:
```dart
// Register
GetIt.instance.registerSingleton<UserService>(UserService());

// Retrieve
final userService = GetIt.instance<UserService>();
```

### B. What is Injectable?

Injectable works with GetIt to:
- Generate DI code via annotations and build_runner.
- Autowire dependencies and manage scopes.

#### Annotate Classes for Injectable

```dart
@injectable
class UserRepository implements IUserRepository {
  // constructor...
}
```

#### Define DI Entry Point (`@injectableInit`)
```dart
@GetItInit() // (From injectable)
void configureDependencies() => $initGetIt(GetIt.instance);
```
Call `configureDependencies()` at app startup.

---

## II. 🏛️ Clean Architecture Layers

Clean Architecture divides your app into strict layers.

### A. Layer Responsibilities

| Layer         | Role & Typical Code                                | DI Role                        |
|---------------|----------------------------------------------------|-------------------------------|
| **Data**      | Data sources, APIs, local DB, models, implementation of repositories | Registered as concrete classes / singletons (ex: `ApiService`) |
| **Domain**    | Entities, use cases, repository interfaces         | Registered as abstract classes or factories (ex: `FetchUserUseCase`) |
| **Presentation** | UI, state management, Bloc/Cubit/ViewModel      | Registered as factories (create new instance when needed) `UserBloc` |

---

### B. Layer Example Structure

```
lib/
  data/
    sources/
    repositories/
    models/
  domain/
    entities/
    usecases/
    repositories/
  presentation/
    blocs/
    pages/
    widgets/
```

#### Example Interface & Implementation
```dart
// domain/repositories/user_repository.dart
abstract class UserRepository { ... }

// data/repositories/user_repository_impl.dart
@LazySingleton(as: UserRepository)
class UserRepositoryImpl implements UserRepository { ... }
```

---

## III. 🔄 Wiring Up DI with Injectable

1. **Annotate your services, classes, Blocs:**
   - Use `@injectable`, `@lazySingleton`, `@singleton`, etc.
   - Use `as:` argument for interface binding.

2. **Run Code Generator:**
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```
   - This generates `*.config.dart` files containing `$initGetIt()`.

3. **Initialize at App Startup (`main.dart`):**
   ```dart
   void main() async {
     WidgetsFlutterBinding.ensureInitialized();
     configureDependencies(); // <-- Injectable config
     runApp(MyApp());
   }
   ```

4. **Resolve anywhere:**
   ```dart
   final bloc = GetIt.instance<UserBloc>();
   ```

---

## IV. 🧑‍💻 Example: Use Case, Repository and Bloc

```dart
// domain/usecases/get_user_usecase.dart
@injectable
class GetUserUseCase {
  final UserRepository repo;
  GetUserUseCase(this.repo);

  Future<User> call(int id) => repo.getUser(id);
}
```
```dart
// presentation/blocs/user_bloc.dart
@injectable
class UserBloc extends Bloc<UserEvent, UserState> {
  final GetUserUseCase getUser;
  UserBloc(this.getUser) : super(UserInitial());
}
```
```dart
// data/repositories/user_repository_impl.dart
@LazySingleton(as: UserRepository)
class UserRepositoryImpl implements UserRepository {
  final ApiService api;
  UserRepositoryImpl(this.api);
  @override
  Future<User> getUser(int id) => api.fetchUser(id);
}
```

---

## V. 🔨 Injectable Annotations Quick Reference

| Annotation                | Purpose                                                  |
|---------------------------|---------------------------------------------------------|
| `@injectable`             | Registers a type as a factory or singleton, auto wires dependencies |
| `@lazySingleton`          | Creates lazy singleton (instance created on first use)   |
| `@singleton`              | Eager singleton (created on container init)             |
| `@factoryMethod`          | Annotates factory method for custom construction        |
| `as:` argument            | Binds an interface to implementation (`as: Interface`)  |

---

## VI. 💡 Common Patterns

- **Decoupling:** Presentation depends on Domain (`usecases`), Domain depends on abstractions, Data implements abstractions.
- **Testing:** Easily swap/fake implementations using overrides in GetIt.
- **Layer flow:**  
  UI ➡ Bloc ➡ UseCase ➡ Repository ➡ DataSource or API

---

## VII. ⭐ Sample File: DI Setup (`di.dart`)

```dart
import 'package:get_it/get_it.dart';
import 'package:injectable/injectable.dart';
import 'di.config.dart'; // generated

final getIt = GetIt.instance;

@InjectableInit()
void configureDependencies() => $initGetIt(getIt);
```
