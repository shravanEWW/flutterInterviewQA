# Dart Basics — Questions & Answers

---

## 1. What is Flutter?

Flutter is an open-source UI toolkit developed by Google for building natively compiled applications for mobile (Android & iOS), web, and desktop from a single codebase. It uses the Dart programming language and provides its own rendering engine (Skia/Impeller), meaning it doesn't rely on native platform UI components.

---

## 2. What is Dart and why does Flutter use it?

Dart is a statically typed, object-oriented programming language developed by Google. Flutter uses Dart because:

- **AOT (Ahead-of-Time) compilation** produces fast native code for production.
- **JIT (Just-in-Time) compilation** enables hot reload during development.
- Dart's syntax is easy to learn for developers familiar with Java, JavaScript, or C#.
- Strong null safety support reduces runtime errors.
- Dart is optimized for UI development with features like `async/await` and streams.

---

## 3. Difference between `final` and `const` in Dart?

| Feature | `final` | `const` |
|---|---|---|
| Assignment | Assigned once at runtime | Assigned at compile time |
| Value known at | Runtime | Compile time |
| Object mutability | The reference is immutable, object can be mutable | Deeply immutable |
| Usage | Instance variables, runtime values | Compile-time constants |

```dart
final DateTime now = DateTime.now(); // OK — runtime value
const double pi = 3.14159;           // OK — compile-time value
// const DateTime now = DateTime.now(); // ERROR — not compile-time
```

---

## 4. What is null safety in Dart?

Null safety is a feature (introduced in Dart 2.12) that prevents null reference errors at compile time. Variables are **non-nullable by default**, meaning they cannot hold `null` unless explicitly declared with `?`.

```dart
String name = "Flutter";   // Non-nullable
String? nickname;          // Nullable — can be null

int length = name.length;          // Safe
int? len = nickname?.length;       // Safe with null-aware operator
```

Key operators:
- `?` — nullable type
- `?.` — null-aware access
- `??` — null coalescing (fallback value)
- `!` — null assertion (force unwrap)

---

## 5. What is the difference between `var`, `dynamic`, and explicit types?

| | `var` | `dynamic` | Explicit type |
|---|---|---|---|
| Type inference | Inferred at compile time | No type checking | Declared explicitly |
| Type change | Not allowed after inference | Allowed at runtime | Not allowed |
| Safety | Type-safe | Not type-safe | Type-safe |

```dart
var name = "Dart";       // Inferred as String — cannot reassign to int
dynamic value = "Hello"; // Can later be reassigned to 42
String city = "Mumbai";  // Explicitly typed
```

---

## 6. What are Futures in Dart?

A `Future` represents a value or error that will be available at some point in the future — essentially a promise of a single asynchronous result.

```dart
Future<String> fetchData() async {
  await Future.delayed(Duration(seconds: 2));
  return "Data loaded";
}

void main() {
  fetchData().then((value) => print(value));
}
```

A `Future` can be in one of three states:
- **Uncompleted** — waiting for the result
- **Completed with a value**
- **Completed with an error**

---

## 7. What is `async` and `await`?

`async` and `await` are keywords that simplify working with `Future`s, making asynchronous code look and behave like synchronous code.

- `async` marks a function as asynchronous — it always returns a `Future`.
- `await` pauses execution inside an `async` function until the `Future` completes.

```dart
Future<void> loadUser() async {
  print("Fetching...");
  String user = await fetchUserFromAPI(); // waits here
  print("User: $user");
}
```

---

## 8. Difference between `Future` and `Stream`?

| | `Future` | `Stream` |
|---|---|---|
| Values emitted | Single value (once) | Multiple values over time |
| Use case | One-time async operation | Continuous data (events, sockets) |
| Listening | `.then()` or `await` | `.listen()` or `await for` |

```dart
// Future — single result
Future<int> getScore() async => 42;

// Stream — multiple results
Stream<int> countDown() async* {
  for (int i = 5; i >= 0; i--) {
    yield i;
    await Future.delayed(Duration(seconds: 1));
  }
}
```

---

## 9. What are mixins in Dart?

Mixins are a way to reuse code across multiple class hierarchies without using inheritance. A class can use multiple mixins using the `with` keyword.

```dart
mixin Swimmable {
  void swim() => print("Swimming");
}

mixin Flyable {
  void fly() => print("Flying");
}

class Duck with Swimmable, Flyable {}

void main() {
  Duck().swim(); // Swimming
  Duck().fly();  // Flying
}
```

> Mixins cannot be instantiated directly and should not have constructors.

---

## 10. What is an extension function in Dart?

Extensions allow you to add new functionality to existing classes (including built-in types) without modifying or subclassing them.

```dart
extension StringExtras on String {
  String capitalize() {
    if (isEmpty) return this;
    return this[0].toUpperCase() + substring(1);
  }
}

void main() {
  print("flutter".capitalize()); // Flutter
}
```

---

## 11. What are higher-order functions?

Higher-order functions are functions that take other functions as parameters or return functions as results. Common examples in Dart include `map`, `filter`, `reduce`, and `forEach`.

```dart
void applyTwice(Function f, int x) => print(f(f(x)));

applyTwice((n) => n * 2, 3); // 12

List<int> numbers = [1, 2, 3, 4, 5];
var doubled = numbers.map((n) => n * 2).toList(); // [2, 4, 6, 8, 10]
```

---

## 12. What is a lambda function?

A lambda (also called an arrow function or anonymous function) is a concise way to define a function without a name. In Dart, the `=>` syntax is used for single-expression functions.

```dart
// Regular function
int add(int a, int b) {
  return a + b;
}

// Lambda / Arrow function
int add(int a, int b) => a + b;

// Anonymous function assigned to a variable
var multiply = (int a, int b) => a * b;
print(multiply(3, 4)); // 12
```

---

## 13. What are isolates in Dart?

Isolates are Dart's model for concurrency. Each isolate has its own memory heap and runs in its own thread — they do **not share memory**. Communication happens by passing messages through ports.

```dart
import 'dart:isolate';

void heavyTask(SendPort sendPort) {
  int result = 0;
  for (int i = 0; i < 1000000000; i++) result += i;
  sendPort.send(result);
}

void main() async {
  ReceivePort receivePort = ReceivePort();
  await Isolate.spawn(heavyTask, receivePort.sendPort);
  print(await receivePort.first); // Result from isolate
}
```

> Use isolates for CPU-intensive tasks to avoid blocking the main UI thread.

---

## 14. Difference between `==` and `identical()`?

| | `==` | `identical()` |
|---|---|---|
| Checks | Value equality | Reference equality (same object in memory) |
| Can be overridden | Yes | No |
| Use case | Comparing contents | Checking if two variables point to same instance |

```dart
String a = "hello";
String b = "hello";

print(a == b);          // true  — same value
print(identical(a, b)); // true  — Dart interns string literals

List<int> x = [1, 2];
List<int> y = [1, 2];

print(x == y);          // false — default List equality is by reference
print(identical(x, y)); // false — different objects in memory
```

---

## 15. What is late initialization?

The `late` keyword defers the initialization of a non-nullable variable until it is first accessed, rather than at declaration time. It is useful when you know a variable will be set before use but cannot set it at declaration.

```dart
class UserProfile {
  late String username;

  void setup() {
    username = "FlutterDev"; // Initialized before use
  }

  void display() {
    print(username); // Safe to use here
  }
}
```

> If a `late` variable is accessed before it is initialized, a `LateInitializationError` is thrown at runtime.

---



# Flutter Basics — Questions & Answers

---

## 1. Difference between Flutter and Native Development?

| Feature | Flutter | Native |
|---|---|---|
| Language | Dart | Swift/Kotlin (or Java/ObjC) |
| Codebase | Single codebase | Separate per platform |
| UI Rendering | Own engine (Skia/Impeller) | Platform UI components |
| Performance | Near-native | Truly native |
| Access to platform APIs | Via plugins | Direct |

Flutter draws every pixel itself, so the UI looks identical across platforms but doesn't automatically follow platform-specific design changes.

---

## 2. What are Widgets in Flutter?

In Flutter, **everything is a widget** — the basic building block of the UI.

Widgets describe what the view should look like given their current configuration and state. They can represent:

- Structural elements (`Column`, `Row`)
- Visual elements (`Text`, `Icon`)
- Layout helpers (`Padding`, `Center`)
- Logic handlers (`GestureDetector`, `StreamBuilder`)

```dart
Text("Hello, Flutter!")   // A widget
Icon(Icons.star)          // A widget
Padding(...)              // A widget
```

---

## 3. Difference between StatelessWidget and StatefulWidget?

| Feature | `StatelessWidget` | `StatefulWidget` |
|---|---|---|
| State | No mutable state | Has mutable state |
| Rebuilds when | Parent rebuilds | Parent rebuilds OR `setState()` is called |
| Use case | Static UI | Dynamic/interactive UI |

```dart
// Stateless
class Greeting extends StatelessWidget {
  @override
  Widget build(BuildContext context) => Text("Hello!");
}

// Stateful
class Counter extends StatefulWidget {
  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;

  @override
  Widget build(BuildContext context) => Text("$count");
}
```

---

## 4. What is `BuildContext`?

`BuildContext` is a handle to the location of a widget in the widget tree.

It provides access to the widget's position, allowing widgets to look up inherited data such as:

- `Theme`
- `MediaQuery`
- `Navigator`

```dart
// Accessing theme using context
Color primary = Theme.of(context).colorScheme.primary;

// Navigating using context
Navigator.of(context).push(...);
```

> Every `build()` method receives a `BuildContext`. Never store or use it after the widget is disposed.

---

## 5. What is the Widget Tree?

The widget tree is the hierarchical structure of all widgets in a Flutter app.

Flutter maintains three parallel trees:

- **Widget Tree** — lightweight, immutable descriptions of UI
- **Element Tree** — manages lifecycle and links widgets to render objects
- **Render Tree** — handles layout, painting, and compositing

```text
MaterialApp
  └── Scaffold
        ├── AppBar
        │     └── Text("Title")
        └── Body
              └── Column
                    ├── Text("Hello")
                    └── ElevatedButton
```

---

## 6. Difference between `mainAxisAlignment` and `crossAxisAlignment`?

| Feature | `mainAxisAlignment` | `crossAxisAlignment` |
|---|---|---|
| Direction | Along the primary axis | Perpendicular to the primary axis |
| In `Row` | Horizontal | Vertical |
| In `Column` | Vertical | Horizontal |

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  crossAxisAlignment: CrossAxisAlignment.start,
  children: [...],
)
```

- `mainAxisAlignment` centers vertically in a `Column`
- `crossAxisAlignment` aligns horizontally in a `Column`

---

## 7. Difference between `padding` and `margin`?

| Feature | `padding` | `margin` |
|---|---|---|
| Location | Space inside the widget boundary | Space outside the widget boundary |
| Affects | Inner content spacing | Spacing from surrounding widgets |
| In Flutter | `Padding` widget or `Container(padding:)` | `Container(margin:)` |

```dart
Container(
  margin: EdgeInsets.all(16),   // space outside
  padding: EdgeInsets.all(8),   // space inside
  child: Text("Hello"),
)
```

---

## 8. What is Hot Reload and Hot Restart?

| Feature | Hot Reload | Hot Restart |
|---|---|---|
| Speed | Very fast (~ms) | Slower (~seconds) |
| State preserved | Yes | No |
| What updates | Widget tree (UI changes) | Entire app from scratch |
| Use case | UI tweaks | Logic/state changes |

### Hot Reload
Injects updated code into the running Dart VM and rebuilds the widget tree without losing app state.

### Hot Restart
Fully restarts the app and resets all state.

---

## 9. Difference between `Expanded`, `Flexible`, and `Spacer`?

| Feature | `Expanded` | `Flexible` | `Spacer` |
|---|---|---|---|
| Forces child to fill space | Yes | No | N/A |
| `flex` factor | Yes | Yes | Yes |
| Use case | Fill remaining space | Allow shrinking | Add gap between widgets |

```dart
Row(
  children: [
    Expanded(
      child: Text("Takes all remaining space"),
    ),

    Flexible(
      child: Text("Can be smaller"),
    ),

    Spacer(),

    Text("End"),
  ],
)
```

---

## 10. What is the Purpose of `MediaQuery`?

`MediaQuery` provides information about the device screen and environment, such as:

- Screen size
- Orientation
- Pixel density
- Text scale factor
- Safe area padding

```dart
final size = MediaQuery.of(context).size;

final width = size.width;
final height = size.height;

final isLandscape =
    MediaQuery.of(context).orientation ==
    Orientation.landscape;
```

It is essential for building responsive UIs.

---

## 11. What is `SafeArea`?

`SafeArea` automatically adds padding to avoid system UI intrusions like:

- Notches
- Status bars
- Home indicators

```dart
Scaffold(
  body: SafeArea(
    child: Text("This won't be behind the notch!"),
  ),
)
```

---

## 12. Difference between `SizedBox` and `Container`?

| Feature | `SizedBox` | `Container` |
|---|---|---|
| Purpose | Fixed size / spacing | General-purpose box |
| Decoration | Not supported | Supported |
| Padding/Margin | Not supported | Supported |
| Performance | Lightweight | Slightly heavier |

```dart
SizedBox(height: 16)

SizedBox(
  width: 100,
  height: 50,
  child: Text("Hi"),
)

Container(
  width: 100,
  color: Colors.blue,
  padding: EdgeInsets.all(8),
  child: Text("Hi"),
)
```

> Prefer `SizedBox` for spacing and `Container` when styling is needed.

---

## 13. What is `setState()`?

`setState()` notifies Flutter that the internal state of a `StatefulWidget` has changed.

This triggers a rebuild of the widget subtree.

```dart
int count = 0;

void increment() {
  setState(() {
    count++;
  });
}
```

> Only call `setState()` when the widget is mounted.

---

## 14. What Happens When `setState()` is Called?

1. State mutation inside the callback is applied.
2. Flutter marks the `Element` as dirty.
3. On the next frame, Flutter calls `build()` again.
4. Flutter compares the new widget tree with the old one.
5. Only changed render objects are updated.

This makes Flutter rebuilds efficient.

---

## 15. Why Should We Avoid Heavy Work Inside `build()`?

The `build()` method can run many times per second.

Heavy work inside `build()` can cause:

- Dropped frames
- UI lag (jank)
- Unnecessary recomputation
- Poor performance on low-end devices

### Bad Example

```dart
Widget build(BuildContext context) {
  final result = performHeavyCalculation();

  return Text("$result");
}
```

### Good Example

```dart
late final int result;

@override
void initState() {
  super.initState();

  result = performHeavyCalculation();
}

Widget build(BuildContext context) {
  return Text("$result");
}
```

> Keep `build()` pure, fast, and side-effect free.



# Flutter Interview Questions & Answers

---

## 📐 Layout & UI

### 1. Difference between ListView, Column, and SingleChildScrollView?

| | `Column` | `ListView` | `SingleChildScrollView` |
|---|---|---|---|
| Scrollable | ❌ | ✅ | ✅ |
| Lazy loading | ❌ | ✅ | ❌ |
| Overflow handling | RenderFlex error | Scrolls | Scrolls |
| Best for | Few static items | Long/dynamic lists | Custom scrollable layout |

```dart
// Column — no scroll, fixed children
Column(children: [Text("A"), Text("B")])

// ListView — scrollable list
ListView(children: [Text("A"), Text("B")])

// SingleChildScrollView — wraps any widget with scroll
SingleChildScrollView(child: Column(children: [...]))
```

---

### 2. What Causes RenderFlex Overflow?

A `RenderFlex overflow` error occurs when children of a `Row` or `Column` exceed the available space along the main axis.

**Common causes:**
- A `Column` inside an unbounded height container
- A `Row` with children that exceed screen width
- Nesting `Column` inside `ListView` without constraints

**Fixes:**
```dart
// Wrap with Expanded
Row(children: [Expanded(child: Text("Long text..."))])

// Or use Flexible
Row(children: [Flexible(child: Text("Long text..."))])

// Or clip with overflow
Text("Long text", overflow: TextOverflow.ellipsis)
```

---

### 3. How to Optimize Long Lists in Flutter?

- Use `ListView.builder` instead of `ListView` — builds items lazily
- Use `const` constructors for list items where possible
- Avoid heavy work in `itemBuilder`
- Use `RepaintBoundary` around complex list items
- Implement pagination or infinite scroll to load data in chunks
- Cache network images with `cached_network_image`
- Use `AutomaticKeepAliveClientMixin` to preserve item state

```dart
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ListTile(title: Text(items[index])),
)
```

---

### 4. Difference between ListView.builder and ListView.separated?

| | `ListView.builder` | `ListView.separated` |
|---|---|---|
| Separator | ❌ | ✅ Required |
| Use case | Simple lists | Lists with dividers |
| Performance | Lazy | Lazy |

```dart
ListView.separated(
  itemCount: items.length,
  separatorBuilder: (_, __) => Divider(),
  itemBuilder: (_, index) => ListTile(title: Text(items[index])),
)
```

---

### 5. What is CustomScrollView?

`CustomScrollView` is a scrollable widget that allows combining multiple scroll effects (slivers) in a single scroll view — like a collapsing app bar, a pinned header, and a lazy list.

```dart
CustomScrollView(
  slivers: [
    SliverAppBar(expandedHeight: 200, floating: true, flexibleSpace: FlexibleSpaceBar()),
    SliverList(delegate: SliverChildBuilderDelegate((ctx, i) => ListTile(title: Text("$i"))))
  ],
)
```

---

### 6. What are Slivers?

Slivers are the building blocks of custom scroll views. Each sliver is a portion of the scrollable area that can have a different scroll behavior. Common slivers:

- `SliverAppBar` — collapsible app bar
- `SliverList` — lazy scrolling list
- `SliverGrid` — lazy scrolling grid
- `SliverToBoxAdapter` — wraps a regular widget in a sliver
- `SliverPersistentHeader` — sticky headers

---

### 7. Difference between Stack and IndexedStack?

| | `Stack` | `IndexedStack` |
|---|---|---|
| Shows | All children (layered) | Only one child at a time |
| Others are | Visible/layered | Hidden but kept in memory |
| Use case | Overlapping widgets | Tab-like switching with state preserved |

```dart
// IndexedStack — only shows child at `index`
IndexedStack(
  index: _currentIndex,
  children: [PageA(), PageB(), PageC()],
)
```

---

### 8. How Does Flutter Handle Screen Sizes?

Flutter uses logical pixels (dp) not physical pixels. Key tools:

- `MediaQuery.of(context).size` — screen width/height
- `LayoutBuilder` — builds widget based on parent constraints
- `FractionallySizedBox` — sizes relative to parent
- `AspectRatio` — maintains aspect ratio
- Responsive packages like `flutter_screenutil`

---

### 9. What is Responsive UI in Flutter?

Responsive UI adapts the layout to different screen sizes and orientations.

```dart
// Using LayoutBuilder
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth > 600) {
      return TabletLayout();
    } else {
      return MobileLayout();
    }
  },
)

// Using MediaQuery
final width = MediaQuery.of(context).size.width;
final isTablet = width > 600;
```

---

### 10. Difference between Positioned and Align?

| | `Positioned` | `Align` |
|---|---|---|
| Parent required | `Stack` | Any widget |
| Positioning | Absolute (top/left/right/bottom) | Fractional (alignment values) |
| Use case | Exact pixel placement | Proportional alignment |

```dart
Stack(children: [
  Positioned(top: 10, left: 20, child: Text("Exact position")),
  Align(alignment: Alignment.bottomRight, child: Text("Bottom right")),
])
```

---

## 🗂 State Management

### 11. What is State in Flutter?

State is any data that can change during the lifetime of a widget and affects what is shown on screen. Examples: user input, fetched data, loading status, toggle values.

---

### 12. Difference between Local State and Global State?

| | Local State | Global State |
|---|---|---|
| Scope | Single widget | Across the app |
| Managed with | `setState()`, `ValueNotifier` | Provider, Riverpod, Bloc |
| Example | Form field value | Logged-in user, cart items |

---

### 13. What State Management Approaches Have You Used?

Common options in Flutter:
- `setState` — simple local state
- `Provider` — InheritedWidget wrapper, widely used
- `Riverpod` — improved Provider with compile-time safety
- `Bloc/Cubit` — event-driven, great for complex flows
- `GetX` — all-in-one reactive solution
- `MobX` — observable-based reactive state

---

### 14. What is Provider?

`Provider` is a state management package that uses `InheritedWidget` under the hood to propagate state down the widget tree efficiently. It allows widgets to listen to and consume changes in a shared model.

```dart
// Provide
ChangeNotifierProvider(create: (_) => CounterModel(), child: MyApp())

// Consume
final counter = context.watch<CounterModel>();
Text("${counter.count}")
```

---

### 15. What is Riverpod?

Riverpod is an improved state management solution over Provider with:
- Compile-time safety (no runtime `ProviderNotFoundException`)
- No `BuildContext` required to read providers
- Better support for async state with `AsyncValue`
- Providers are global and testable

```dart
final counterProvider = StateProvider<int>((ref) => 0);

// In widget
final count = ref.watch(counterProvider);
```

---

### 16. Difference between Provider and Riverpod?

| | Provider | Riverpod |
|---|---|---|
| Requires `BuildContext` | Yes | No |
| Compile-time safety | No | Yes |
| Global providers | No | Yes |
| Async support | Manual | Built-in (`AsyncValue`) |
| Testability | Medium | Excellent |

---

### 17. What is Bloc Pattern?

BLoC (Business Logic Component) separates UI from business logic using **events** and **states**. The UI fires events; the BLoC processes them and emits new states; the UI rebuilds based on the state.

```dart
// Event
class IncrementEvent extends CounterEvent {}

// Bloc
class CounterBloc extends Bloc<CounterEvent, int> {
  CounterBloc() : super(0) {
    on<IncrementEvent>((event, emit) => emit(state + 1));
  }
}
```

---

### 18. Difference between Cubit and Bloc?

| | `Cubit` | `Bloc` |
|---|---|---|
| Input | Methods called directly | Events dispatched |
| Complexity | Simple | More structured |
| Traceability | Less | Full event log |
| Boilerplate | Low | Higher |

```dart
// Cubit — call method directly
class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);
  void increment() => emit(state + 1);
}
```

---

### 19. What is MVVM Architecture in Flutter?

MVVM (Model-View-ViewModel) separates:
- **Model** — data and business logic
- **View** — UI (Flutter widgets)
- **ViewModel** — exposes state and handles interaction (using `ChangeNotifier`, `StateNotifier`, etc.)

The ViewModel holds state and notifies the View when it changes, keeping UI logic out of widgets.

---

### 20. How Do You Manage API Loading, Success, and Error States?

Use a sealed class or `AsyncValue` (Riverpod):

```dart
// Custom state
enum Status { loading, success, error }

class ApiState<T> {
  final Status status;
  final T? data;
  final String? error;
  const ApiState({required this.status, this.data, this.error});
}

// With Riverpod AsyncValue
AsyncValue<User> userState = ref.watch(userProvider);
userState.when(
  loading: () => CircularProgressIndicator(),
  data: (user) => Text(user.name),
  error: (e, _) => Text("Error: $e"),
)
```

---

### 21. Why is Immutable State Important?

- Predictable — state changes are explicit and traceable
- Prevents accidental mutations that cause subtle bugs
- Enables efficient equality checks (rebuild only when state actually changes)
- Required for proper Bloc/Riverpod state comparison

```dart
// Immutable state with copyWith
@immutable
class UserState {
  final String name;
  final bool isLoading;
  const UserState({required this.name, this.isLoading = false});
  UserState copyWith({String? name, bool? isLoading}) =>
      UserState(name: name ?? this.name, isLoading: isLoading ?? this.isLoading);
}
```

---

### 22. How Do You Avoid Unnecessary Rebuilds?

- Use `const` constructors for static widgets
- Use `Consumer` / `Selector` to listen to specific fields only
- Use `ref.watch` selectively in Riverpod
- Split large widgets into smaller ones
- Use `BlocBuilder` with `buildWhen`
- Use `RepaintBoundary` to isolate repaint regions

---

## 🧭 Navigation

### 23. Difference between Navigator 1.0 and Navigator 2.0?

| | Navigator 1.0 | Navigator 2.0 |
|---|---|---|
| API | Imperative (`push`/`pop`) | Declarative (page stack) |
| Deep linking | Limited | Full support |
| Web support | Poor | Excellent |
| Complexity | Simple | Complex |

Navigator 2.0 uses a `Router` widget and `RouterDelegate` to reflect the navigation state declaratively — typically used via packages like `GoRouter`.

---

### 24. How Do You Pass Data Between Screens?

```dart
// Via constructor
Navigator.push(context, MaterialPageRoute(
  builder: (_) => DetailScreen(item: selectedItem),
))

// Via named route arguments
Navigator.pushNamed(context, '/detail', arguments: selectedItem)

// Via state management (Provider/Riverpod)
```

---

### 25. What is Named Routing?

Named routing uses string identifiers for routes, defined centrally in `MaterialApp`.

```dart
MaterialApp(
  routes: {
    '/home': (_) => HomeScreen(),
    '/detail': (_) => DetailScreen(),
  },
)

// Navigate
Navigator.pushNamed(context, '/detail');
```

---

### 26. How Do You Return Data from Another Screen?

```dart
// Push and await result
final result = await Navigator.push(context, MaterialPageRoute(
  builder: (_) => SelectionScreen(),
));
print(result); // value returned from SelectionScreen

// In SelectionScreen
Navigator.pop(context, "selected value");
```

---

### 27. What is Deep Linking?

Deep linking allows opening a specific screen in the app from an external URL or notification. For example, `myapp://product/123` opens the product detail page.

Flutter supports deep linking via:
- `go_router` — most recommended
- Android `intent-filter` and iOS `CFBundleURLTypes` configuration
- Firebase Dynamic Links

---

### 28. What is GoRouter?

`GoRouter` is a declarative routing package for Flutter that supports:
- Deep linking and URL-based navigation
- Nested routes and shell routes
- Path parameters and query parameters
- Redirect logic and guards

```dart
final router = GoRouter(routes: [
  GoRoute(path: '/', builder: (_, __) => HomeScreen()),
  GoRoute(path: '/detail/:id', builder: (_, state) => DetailScreen(id: state.pathParameters['id']!)),
]);
```

---

### 29. How Do You Clear Navigation Stack?

```dart
// Remove all routes and push new one
Navigator.pushAndRemoveUntil(
  context,
  MaterialPageRoute(builder: (_) => HomeScreen()),
  (route) => false, // removes all previous routes
);

// With GoRouter
context.go('/home'); // replaces entire stack
```

---

## 🌐 API & Networking

### 30. How Do You Call APIs in Flutter?

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<User> fetchUser() async {
  final response = await http.get(Uri.parse('https://api.example.com/user'));
  if (response.statusCode == 200) {
    return User.fromJson(jsonDecode(response.body));
  } else {
    throw Exception('Failed to load user');
  }
}
```

---

### 31. Difference between http and dio?

| | `http` | `dio` |
|---|---|---|
| Interceptors | ❌ | ✅ |
| Cancel requests | ❌ | ✅ |
| File upload progress | ❌ | ✅ |
| Timeout config | Basic | Advanced |
| Built-in retry | ❌ | ✅ (via interceptors) |

`dio` is preferred for production apps due to interceptors, cancel tokens, and multipart support.

---

### 32. What is Retrofit in Flutter?

`retrofit` is a type-safe HTTP client generator for Dart. It uses `dio` under the hood and generates API code from annotations — similar to Retrofit for Android.

```dart
@RestApi(baseUrl: "https://api.example.com")
abstract class ApiService {
  factory ApiService(Dio dio) = _ApiService;

  @GET("/users/{id}")
  Future<User> getUser(@Path("id") String id);
}
```

---

### 33. How Do You Handle API Errors?

```dart
try {
  final response = await dio.get('/user');
  return User.fromJson(response.data);
} on DioException catch (e) {
  if (e.response?.statusCode == 401) throw UnauthorizedException();
  if (e.response?.statusCode == 404) throw NotFoundException();
  if (e.type == DioExceptionType.connectionTimeout) throw TimeoutException();
  throw ServerException(e.message);
}
```

---

### 34. What is JSON Serialization?

JSON serialization is the process of converting Dart objects to/from JSON format. Two approaches:

- **Manual** — write `fromJson`/`toJson` by hand
- **Code generation** — use `json_serializable` + `build_runner`

```dart
// With json_serializable
@JsonSerializable()
class User {
  final String name;
  final int age;
  User({required this.name, required this.age});
  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

---

### 35. What is fromJson() and toJson()?

- `fromJson(Map<String, dynamic> json)` — factory constructor that creates a Dart object from a JSON map (deserialization)
- `toJson()` — method that converts a Dart object back to a JSON map (serialization)

---

### 36. How Do You Upload Files Using API?

```dart
final formData = FormData.fromMap({
  'name': 'profile_photo',
  'file': await MultipartFile.fromFile('/path/to/image.jpg', filename: 'photo.jpg'),
});
final response = await dio.post('/upload', data: formData);
```

---

### 37. What is a Multipart Request?

A multipart request is an HTTP request that sends multiple parts (binary files + text fields) in a single request using `multipart/form-data` content type. Commonly used for file uploads alongside metadata.

---

### 38. How Do You Implement Retry Logic?

```dart
// Using dio_smart_retry package or manual interceptor
class RetryInterceptor extends Interceptor {
  final Dio dio;
  RetryInterceptor(this.dio);

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    if (err.type == DioExceptionType.connectionTimeout) {
      try {
        final response = await dio.fetch(err.requestOptions);
        return handler.resolve(response);
      } catch (e) { /* give up */ }
    }
    super.onError(err, handler);
  }
}
```

---

### 39. How Do You Handle Refresh Tokens?

Use a Dio interceptor to:
1. Catch 401 responses
2. Call the refresh token endpoint
3. Update stored tokens
4. Retry the original request

```dart
onError: (err, handler) async {
  if (err.response?.statusCode == 401) {
    final newToken = await refreshToken();
    err.requestOptions.headers['Authorization'] = 'Bearer $newToken';
    final response = await dio.fetch(err.requestOptions);
    return handler.resolve(response);
  }
  handler.next(err);
}
```

---

## ⚡ Async Programming

### 40. What is the Event Loop in Dart?

Dart runs on a single thread using an event loop. It processes tasks from two queues:
1. **Microtask queue** — high priority (Futures, `scheduleMicrotask`)
2. **Event queue** — lower priority (I/O, timers, user input)

The event loop drains all microtasks before processing the next event.

---

### 41. Difference between Microtask Queue and Event Queue?

| | Microtask Queue | Event Queue |
|---|---|---|
| Priority | Higher | Lower |
| Examples | `Future.value()`, `.then()` | Timers, I/O, user events |
| Draining | All microtasks before next event | One event at a time |

---

### 42. What Happens if an Async Task Takes Too Long?

Since Dart is single-threaded, a long-running synchronous task blocks the event loop, causing UI jank. To avoid this:
- Use `compute()` to run heavy tasks in a separate isolate
- Break work into smaller async chunks
- Use `Isolate.spawn` for CPU-intensive work

---

### 43. What is Future.wait()?

`Future.wait()` runs multiple futures concurrently and waits for all of them to complete.

```dart
final results = await Future.wait([
  fetchUser(),
  fetchOrders(),
  fetchSettings(),
]);
// results[0] = user, results[1] = orders, results[2] = settings
```

---

### 44. What is Stream Subscription?

A stream subscription is the object returned when you call `.listen()` on a stream. It gives control over the stream — you can pause, resume, or cancel it.

```dart
final subscription = stream.listen(
  (data) => print(data),
  onError: (e) => print("Error: $e"),
  onDone: () => print("Done"),
);

subscription.cancel(); // stop listening
```

---

### 45. Difference between Single Subscription Stream and Broadcast Stream?

| | Single Subscription | Broadcast |
|---|---|---|
| Listeners | One at a time | Multiple simultaneously |
| Replay | Buffers until listener | No buffering |
| Use case | File reads, HTTP | UI events, WebSocket |

```dart
// Broadcast stream
final controller = StreamController<int>.broadcast();
controller.stream.listen((d) => print("Listener 1: $d"));
controller.stream.listen((d) => print("Listener 2: $d"));
```

---

### 46. What is Debounce and Throttle?

- **Debounce** — delays execution until a specified time has passed since the last call. Useful for search-as-you-type.
- **Throttle** — limits execution to once per time interval regardless of call frequency.

```dart
// Debounce with Timer
Timer? _debounce;
void onSearchChanged(String query) {
  _debounce?.cancel();
  _debounce = Timer(Duration(milliseconds: 500), () => fetchResults(query));
}
```

---

## 🔥 Firebase

### 47. What Firebase Services Have You Used?

Common Flutter Firebase services:
- **Firebase Auth** — user authentication
- **Cloud Firestore** — NoSQL real-time database
- **Firebase Storage** — file/media storage
- **FCM** — push notifications
- **Firebase Crashlytics** — crash reporting
- **Remote Config** — feature flags
- **Analytics** — user behavior tracking

---

### 48. How Do You Implement Firebase Authentication?

```dart
// Sign in with email/password
final credential = await FirebaseAuth.instance.signInWithEmailAndPassword(
  email: email,
  password: password,
);

// Listen to auth state
FirebaseAuth.instance.authStateChanges().listen((User? user) {
  if (user == null) print('Logged out');
  else print('Logged in: ${user.email}');
});
```

---

### 49. Difference between Firestore and Realtime Database?

| | Cloud Firestore | Realtime Database |
|---|---|---|
| Structure | Document/Collection | JSON tree |
| Querying | Advanced | Basic |
| Offline support | Better | Basic |
| Scalability | Higher | Lower |
| Pricing | Per read/write/delete | Per bandwidth |

Firestore is preferred for most new apps.

---

### 50. How Do You Handle Push Notifications?

```dart
// Initialize FCM
FirebaseMessaging messaging = FirebaseMessaging.instance;

// Request permission (iOS)
await messaging.requestPermission();

// Foreground messages
FirebaseMessaging.onMessage.listen((RemoteMessage message) {
  print('Title: ${message.notification?.title}');
});

// Background tap handler
FirebaseMessaging.onMessageOpenedApp.listen((message) => navigateToScreen(message));
```

---

### 51. What is FCM?

FCM (Firebase Cloud Messaging) is a cross-platform messaging service that lets you send push notifications and data messages to Android, iOS, and web apps for free.

---

### 52. Why Might Device Token Not Generate?

- App not connected to internet
- `google-services.json` / `GoogleService-Info.plist` missing or incorrect
- Firebase not initialized before calling `getToken()`
- iOS: APNs not configured or permissions not granted
- Simulator (iOS) does not support push notifications — must use real device

---

### 53. How Do You Handle Background Notifications?

```dart
// Must be a top-level function (not inside a class)
@pragma('vm:entry-point')
Future<void> _firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp();
  print("Background message: ${message.messageId}");
}

// Register in main()
FirebaseMessaging.onBackgroundMessage(_firebaseMessagingBackgroundHandler);
```

---

### 54. How Do You Implement Crash Reporting?

```dart
// Initialize Crashlytics
await FirebaseCrashlytics.instance.setCrashlyticsCollectionEnabled(true);

// Catch Flutter errors
FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;

// Catch non-Flutter async errors
PlatformDispatcher.instance.onError = (error, stack) {
  FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
  return true;
};

// Log custom error
FirebaseCrashlytics.instance.recordError(exception, stackTrace);
```

---

## 🚀 Performance Optimization

### 55. How Do You Improve Flutter App Performance?

- Use `const` widgets wherever possible
- Use `ListView.builder` for long lists
- Avoid heavy logic in `build()`
- Split large widgets into smaller ones
- Use `RepaintBoundary` to limit repaint areas
- Lazy load images with `cached_network_image`
- Profile with Flutter DevTools
- Avoid transparent layers unnecessarily
- Use `compute()` for heavy computation

---

### 56. What Causes Widget Rebuilds?

- `setState()` is called
- Parent widget rebuilds
- `InheritedWidget` it depends on changes (Theme, MediaQuery, Provider)
- `context.watch` / `ref.watch` notifies a change

---

### 57. What is const Optimization?

Marking widgets as `const` tells Flutter they will never change. Flutter can skip rebuilding and reusing them across frames — they are created once and reused.

```dart
// Without const — new instance on every build
Text("Hello")

// With const — reused, never rebuilt
const Text("Hello")
```

---

### 58. Why Use ListView.builder Instead of Column?

`Column` renders all children at once, even if they're off-screen. `ListView.builder` only builds items currently visible on screen (lazy rendering), significantly improving performance for long lists.

---

### 59. How Do You Reduce App Size?

- Enable `--tree-shaking` (default in release)
- Use `flutter build apk --split-per-abi`
- Use vector assets (SVG) over large PNGs
- Remove unused dependencies
- Compress images
- Use deferred loading for large features (`deferred as`)
- Use `--obfuscate` and `--split-debug-info`

---

### 60. What is Tree Shaking?

Tree shaking is a build optimization that removes unused code from the final binary. Flutter automatically performs tree shaking in release builds — only code that is actually used is included.

---

### 61. How Do You Debug Performance Issues?

- Use **Flutter DevTools** → Performance tab to view frame timings
- Use **Widget Inspector** to identify unnecessary rebuilds
- Enable `debugRepaintRainbowEnabled = true` to see which areas repaint
- Use `Timeline` API for custom tracing
- Check **CPU profiler** in DevTools for heavy computations

---

### 62. What is RepaintBoundary?

`RepaintBoundary` creates a new compositing layer for its child. When the child repaints, only that layer is updated — surrounding widgets are unaffected.

```dart
RepaintBoundary(
  child: AnimatedWidget(), // repaints independently
)
```

Use it around frequently animating or changing widgets to reduce paint workload.

---

### 63. What is Lazy Loading?

Lazy loading means loading data or widgets only when they're needed, not all at once. In Flutter:
- `ListView.builder` — lazy widget building
- Pagination — load next page when reaching end of list
- `Image.network` with caching — load images on demand

---

### 64. How Do You Optimize Images?

- Use `cached_network_image` for network images
- Resize images to display size before uploading
- Use `WebP` format for smaller file sizes
- Specify `width`/`height` on `Image` widget to hint the decoder
- Use `ResizeImage` to decode at a lower resolution

---

## 📱 Platform & Native Integration

### 65. What are Platform Channels?

Platform channels allow Flutter (Dart) to communicate with platform-specific (Android/iOS) code. There are three types:
- `MethodChannel` — call a method and get a result (request/response)
- `EventChannel` — receive a stream of events from native
- `BasicMessageChannel` — send/receive raw messages

---

### 66. How Do You Call Native Android/iOS Code from Flutter?

```dart
// Dart side
const platform = MethodChannel('com.example/battery');
final batteryLevel = await platform.invokeMethod('getBatteryLevel');

// Android (Kotlin)
MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "com.example/battery")
  .setMethodCallHandler { call, result ->
    if (call.method == "getBatteryLevel") result.success(getBatteryLevel())
  }
```

---

### 67. Difference between MethodChannel and EventChannel?

| | `MethodChannel` | `EventChannel` |
|---|---|---|
| Direction | Bidirectional (call/response) | Native → Flutter stream |
| Use case | One-time operations | Continuous native events |
| Example | Get battery level | Accelerometer data, network changes |

---

### 68. How Do You Handle Permissions in Flutter?

Use the `permission_handler` package:

```dart
final status = await Permission.camera.request();
if (status.isGranted) {
  // proceed
} else if (status.isPermanentlyDenied) {
  openAppSettings();
}
```

---

### 69. What is Foreground Service in Android?

A foreground service is an Android service that runs while showing a persistent notification. It keeps the app's process alive even when the user navigates away — essential for tasks like music playback, live location tracking, or socket connections.

Use `flutter_foreground_task` or `flutter_background_service` packages in Flutter.

---

### 70. How Do You Keep Sockets Alive in Background?

- Use a **foreground service** (Android) to keep the process alive
- Use `flutter_background_service` to run Dart code in background
- Implement **reconnect logic** with exponential backoff
- Use `WorkManager` for periodic background sync (Android)
- On iOS, use background modes (limited — `Background Fetch`, VoIP push)

---

### 71. What are App Lifecycle States?

Flutter provides `AppLifecycleState`:
- `resumed` — app is visible and active (foreground)
- `inactive` — app is transitioning (e.g., phone call overlay)
- `paused` — app is in background, not visible
- `detached` — app is being terminated

```dart
class MyWidget extends StatefulWidget with WidgetsBindingObserver {
  @override
  void didChangeAppLifecycleState(AppLifecycleState state) {
    if (state == AppLifecycleState.paused) print("App went to background");
  }
}
```

---

### 72. How Do You Detect Internet Connectivity Changes?

Use the `connectivity_plus` package:

```dart
final connectivity = Connectivity();
connectivity.onConnectivityChanged.listen((result) {
  if (result == ConnectivityResult.none) print("Offline");
  else print("Online: $result");
});
```

---

## 💾 Local Storage

### 73. Difference between SharedPreferences and Hive?

| | `SharedPreferences` | `Hive` |
|---|---|---|
| Data type | Primitives only | Any Dart object |
| Speed | Slower | Very fast (binary) |
| Storage format | Key-value XML/plist | Binary boxes |
| Encryption | ❌ | ✅ (HiveAES) |
| Best for | Simple settings | Complex local data |

---

### 74. What is SQLite?

SQLite is a relational, embedded database engine. In Flutter, it's used via the `sqflite` package for structured, queryable local data storage with full SQL support — suitable for offline-first apps with relational data.

---

### 75. How Do You Cache API Data?

- Store API responses in `Hive` or `sqflite` with a timestamp
- On next request, check if cached data is still fresh
- If fresh, return cached data; if stale, fetch from network and update cache
- Use packages like `dio_cache_interceptor` for automatic HTTP caching

---

### 76. What Local Database Have You Used?

Common choices:
- `Hive` — fast, lightweight, no-SQL
- `sqflite` — SQLite, full SQL support
- `Drift` (formerly Moor) — type-safe SQLite ORM
- `Isar` — extremely fast, type-safe, supports complex queries
- `ObjectBox` — high-performance object database

---

### 77. Difference between Secure Storage and Shared Preferences?

| | `flutter_secure_storage` | `SharedPreferences` |
|---|---|---|
| Encryption | ✅ (Keychain/Keystore) | ❌ Plain text |
| Best for | Tokens, passwords, sensitive data | Non-sensitive settings |
| Speed | Slightly slower | Fast |

---

## 🏗 Architecture

### 78. What Architecture Do You Use in Flutter?

Common architectures:
- **Clean Architecture** — layers: Presentation, Domain, Data
- **MVVM** — Model, View, ViewModel
- **MVC** — Model, View, Controller
- Feature-first folder structure with state management (Riverpod/Bloc)

---

### 79. Explain Clean Architecture

Clean Architecture divides the app into three layers:

- **Presentation** — UI widgets, state management, ViewModels
- **Domain** — business logic, use cases, entity models (no Flutter/external dependencies)
- **Data** — repositories, API clients, local DB, data models

Dependencies flow inward: Presentation → Domain ← Data

```
lib/
  features/
    auth/
      presentation/   # widgets, bloc, viewmodel
      domain/         # use_cases/, entities/, repositories (abstract)
      data/           # repositories (impl), models, datasources
```

---

### 80. What is Dependency Injection?

Dependency injection is the practice of providing a class's dependencies from outside rather than creating them internally. This makes code testable and modular.

```dart
// Without DI — hard to test
class UserRepo {
  final api = ApiService(); // tight coupling
}

// With DI
class UserRepo {
  final ApiService api;
  UserRepo(this.api); // injected from outside
}

// Using get_it
GetIt.instance.registerSingleton<ApiService>(ApiService());
```

---

### 81. What is Repository Pattern?

The repository pattern abstracts data sources behind a single interface. The domain layer only knows the abstract repository; the data layer provides the implementation.

```dart
// Abstract
abstract class UserRepository {
  Future<User> getUser(String id);
}

// Implementation
class UserRepositoryImpl implements UserRepository {
  final ApiService api;
  UserRepositoryImpl(this.api);
  @override
  Future<User> getUser(String id) => api.fetchUser(id);
}
```

---

### 82. Why Use Use-Cases/Interactors?

Use-cases encapsulate a single business operation, keeping the domain layer clean. Benefits:
- Single responsibility — each use-case does one thing
- Reusable across different ViewModels/Blocs
- Easily testable in isolation
- Shields UI from data layer changes

---

### 83. What is Separation of Concerns?

Separation of concerns means each part of the code handles one responsibility:
- UI widgets only display data and capture input
- ViewModels/Blocs handle presentation logic
- Use-cases handle business rules
- Repositories handle data access

This makes code easier to maintain, test, and extend.

---

### 84. How Do You Structure Large Flutter Projects?

```
lib/
  core/              # shared utilities, constants, theme
  features/
    auth/
    home/
    profile/
      presentation/
      domain/
      data/
  shared/            # reusable widgets, models
  main.dart
```

Feature-first (by feature, not by layer) scales better for large teams.

---

## 🧪 Testing

### 85. Difference between Unit Test, Widget Test, and Integration Test?

| | Unit Test | Widget Test | Integration Test |
|---|---|---|---|
| Tests | Functions/logic | Single widget | Full app flows |
| Speed | Very fast | Fast | Slow |
| Dependencies | Mocked | Mocked | Real/device |
| Package | `test` | `flutter_test` | `integration_test` |

---

### 86. How Do You Test Riverpod/Bloc?

```dart
// Riverpod
final container = ProviderContainer(overrides: [
  apiProvider.overrideWithValue(MockApiService()),
]);
final state = container.read(userProvider);

// Bloc
blocTest<CounterBloc, int>(
  'emits 1 when increment added',
  build: () => CounterBloc(),
  act: (bloc) => bloc.add(IncrementEvent()),
  expect: () => [1],
);
```

---

### 87. What is Mocking?

Mocking replaces real dependencies with fake implementations in tests. This allows testing a unit in isolation without needing a real network, database, or device.

```dart
// Using mockito
@GenerateMocks([UserRepository])
void main() {
  final mockRepo = MockUserRepository();
  when(mockRepo.getUser('1')).thenAnswer((_) async => User(name: 'Test'));
}
```

---

### 88. Which Testing Libraries Have You Used?

- `test` — Dart unit testing
- `flutter_test` — widget testing
- `integration_test` — end-to-end testing
- `mockito` — mocking
- `bloc_test` — BLoC/Cubit testing
- `mocktail` — null-safe mocking alternative

---

### 89. How Do You Test API Calls?

Mock the HTTP client or repository:

```dart
test('returns user on success', () async {
  final mockDio = MockDio();
  when(mockDio.get('/user/1')).thenAnswer((_) async =>
    Response(data: {'name': 'Alice'}, statusCode: 200, requestOptions: RequestOptions()));

  final repo = UserRepo(mockDio);
  final user = await repo.getUser('1');
  expect(user.name, 'Alice');
});
```

---

## 🔬 Advanced Flutter

### 90. What are Keys in Flutter?

Keys help Flutter identify widgets across rebuilds, preserving their state when the widget tree changes. Used when reordering, removing, or replacing widgets of the same type.

```dart
ListView(children: [
  ListTile(key: ValueKey(item.id), title: Text(item.name))
])
```

---

### 91. Difference between GlobalKey and ValueKey?

| | `GlobalKey` | `ValueKey` |
|---|---|---|
| Scope | Entire app | Local (parent widget) |
| Access | Widget state, size, position | Identity comparison |
| Use case | Forms, imperative state access | Reordering lists |
| Cost | Expensive | Lightweight |

---

### 92. What is InheritedWidget?

`InheritedWidget` allows data to propagate down the widget tree efficiently. Descendant widgets can access it via `context` without being passed the data explicitly. It's the foundation for `Provider`, `Theme`, `MediaQuery`.

```dart
class MyData extends InheritedWidget {
  final int value;
  const MyData({required this.value, required super.child});

  static MyData of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<MyData>()!;

  @override
  bool updateShouldNotify(MyData old) => value != old.value;
}
```

---

### 93. What are Render Objects?

Render objects are the actual objects responsible for **layout**, **painting**, and **hit testing**. They sit in the Render Tree and do the heavy lifting — widgets just describe what render objects should exist.

- `RenderBox` — box layout model (most widgets)
- `RenderSliver` — scrollable region
- `RenderParagraph` — text rendering

---

### 94. Difference between Widget, Element, and Render Object?

| | Widget | Element | Render Object |
|---|---|---|---|
| Role | Configuration/description | Lifecycle management | Layout & painting |
| Mutability | Immutable | Mutable | Mutable |
| Rebuilds | Every rebuild | Reused/updated | Reused/updated |
| Tree | Widget Tree | Element Tree | Render Tree |

---

### 95. What is Scheduler Binding?

`SchedulerBinding` manages the frame lifecycle in Flutter. It schedules callbacks to run at specific points:
- `scheduleFrameCallback` — before each frame
- `addPostFrameCallback` — after the current frame is rendered
- Drives the animation system and `Ticker`

```dart
WidgetsBinding.instance.addPostFrameCallback((_) {
  // runs after first frame is drawn
});
```

---

### 96. What is the Frame Rendering Pipeline?

Flutter renders a frame through these stages:
1. **Animate** — tick animations
2. **Build** — call `build()` on dirty widgets
3. **Layout** — calculate sizes and positions (render objects)
4. **Paint** — paint render objects to layers
5. **Composite** — merge layers and send to GPU

Target: complete all stages within 16ms (60fps) or 8ms (120fps).

---

### 97. What are Isolates Used For?

Isolates handle CPU-intensive tasks that would block the main thread:
- Image processing
- Complex JSON parsing of large data
- Encryption/decryption
- Data compression
- Heavy mathematical computation

```dart
// Simple isolate via compute
final result = await compute(parseHeavyJson, jsonString);
```

---

### 98. What is Dependency Override in Riverpod?

Dependency overrides replace a provider's implementation — commonly used in testing or for environment-specific configs.

```dart
// Override for testing
final container = ProviderContainer(overrides: [
  apiServiceProvider.overrideWithValue(MockApiService()),
]);

// Override in widget tests
ProviderScope(
  overrides: [userProvider.overrideWith((ref) => mockUser)],
  child: MyApp(),
)
```

---

### 99. How Does Flutter Render UI on Screen?

1. Flutter's framework builds the **Widget Tree**
2. Creates/updates the **Element Tree** (manages lifecycle)
3. Elements create/update **Render Objects** (layout & paint)
4. Render objects calculate layout (size, position)
5. Render objects paint to **Layer Tree**
6. Layers are composited and sent to **Skia/Impeller** (GPU)
7. GPU renders the frame on screen

This entire pipeline targets 16ms per frame for 60fps.

---

## 💼 Real Project-Based Questions

### 100. Explain Your Recent Flutter Project

*(Answer based on your own project — structure it as: problem → solution → tech stack → challenges → results)*

Example structure:
> "I built a ride-hailing app using Flutter with Riverpod for state management, GoRouter for navigation, Dio for APIs, and Google Maps for tracking. Key challenges included real-time socket management in the background and smooth map animation during live rides."

---

### 101. What Challenges Did You Face?

*(Personal answer — common examples)*
- Background socket disconnection on iOS
- State sync issues between map and order status
- Managing complex loading/error/success states across screens
- Handling token refresh concurrently with multiple API calls

---

### 102. How Did You Optimize App Performance?

- Replaced `Column` with `ListView.builder` for long lists
- Added `RepaintBoundary` around map widget
- Used `const` constructors throughout
- Moved image processing to isolates
- Implemented lazy loading and pagination

---

### 103. How Did You Manage Sockets in Background?

- Used `flutter_background_service` to run a Dart isolate in background
- Ran socket connection inside the background service
- Implemented reconnection logic with exponential backoff
- Used a foreground service with a persistent notification on Android

---

### 104. How Did You Implement Ride Tracking?

- Used `google_maps_flutter` for map display
- Streamed driver location via WebSocket
- Animated marker movement with `Tween` + `AnimationController`
- Calculated ETA and distance with Google Directions API

---

### 105. How Did You Manage State in Large Apps?

- Used Riverpod with `StateNotifier` for all feature states
- Separated global state (auth, user profile) from local state (form inputs)
- Used `AsyncValue` for all API states
- Organized providers by feature folder

---

### 106. Explain Your API Architecture

- `Retrofit` + `Dio` for type-safe API calls
- Interceptors for auth token injection and retry
- Repository pattern to abstract data sources
- Use-cases to encapsulate business logic
- `AsyncValue` in Riverpod to handle loading/error/data states

---

### 107. How Did You Handle Offline Support?

- Cached API responses in `Hive` with expiry timestamps
- Showed cached data when network unavailable
- Used `connectivity_plus` to detect network state
- Queued offline actions and synced when back online

---

### 108. How Did You Manage App Lifecycle?

- Used `WidgetsBindingObserver` to detect foreground/background transitions
- Disconnected socket on `paused`, reconnected on `resumed`
- Saved draft data locally on `paused`
- Refreshed auth token on `resumed` if expired

---

### 109. How Did You Debug Production Issues?

- Firebase Crashlytics for crash reports
- Firebase Analytics for funnel drop-offs
- Remote Config for feature flags and kill-switches
- Custom error logging with user context
- Sentry for detailed error tracking

---

## 👤 HR + Scenario Questions

### 110. Tell Me About Yourself

*(Personal — structure: years of experience → tech stack → recent work → what you're looking for)*

---

### 111. Why Flutter?

- Single codebase for iOS, Android (and web/desktop)
- Fast development with hot reload
- Rich widget ecosystem
- Strong performance with native compilation
- Growing community and Google backing

---

### 112. Why Should We Hire You?

*(Personal — highlight: technical depth, problem-solving, ownership, communication)*

---

### 113. Explain a Difficult Bug You Solved

*(Personal — structure: problem → investigation → root cause → fix → prevention)*

Example: "A memory leak in a `StreamController` that wasn't disposed caused the app to crash after extended use. I traced it using DevTools memory profiler and fixed it by properly cancelling subscriptions in `dispose()`."

---

### 114. How Do You Handle Deadlines?

- Break the work into smaller milestones
- Communicate early if a deadline is at risk
- Prioritize core functionality; defer nice-to-haves
- Time-box unknowns and escalate blockers

---

### 115. Have You Worked in a Team?

*(Personal — mention: code reviews, Git workflow, communication tools, collaboration)*

---

### 116. How Do You Review Code?

- Check for logic correctness and edge cases
- Ensure consistent architecture (no business logic in UI)
- Look for performance issues (unnecessary rebuilds, missing const)
- Verify error handling
- Give constructive, specific feedback with suggestions

---

### 117. What Happens if App Crashes in Production?

1. Crashlytics/Sentry alert fires
2. Identify crash source — stack trace + device info
3. Reproduce locally
4. Hot-fix if critical; otherwise schedule in next sprint
5. Add regression test
6. Deploy fix via CodePush (if possible) or app store update

---

### 118. How Do You Learn New Technologies?

- Official documentation first
- Build a small proof-of-concept project
- Read source code of popular packages
- Follow Flutter community (pub.dev, GitHub, YouTube, Medium)
- Apply in a real feature as soon as possible

---

### 119. Where Do You See Yourself in 5 Years?

*(Personal — example: senior/lead mobile engineer, architecture ownership, mentoring junior devs, contributing to open source)*

---

## 💻 Common Coding Questions

### 120. Reverse a String in Dart

```dart
String reverseString(String s) => s.split('').reversed.join('');
// Or
String reverseString(String s) => String.fromCharCodes(s.runes.toList().reversed);

print(reverseString("flutter")); // rettulf
```

---

### 121. Find Duplicate Elements in a List

```dart
List<int> findDuplicates(List<int> list) {
  final seen = <int>{};
  return list.where((e) => !seen.add(e)).toList();
}

print(findDuplicates([1, 2, 3, 2, 4, 1])); // [2, 1]
```

---

### 122. Implement Debounce

```dart
class Debouncer {
  final int milliseconds;
  Timer? _timer;
  Debouncer({required this.milliseconds});

  void run(VoidCallback action) {
    _timer?.cancel();
    _timer = Timer(Duration(milliseconds: milliseconds), action);
  }

  void dispose() => _timer?.cancel();
}

// Usage
final debouncer = Debouncer(milliseconds: 500);
onChanged: (val) => debouncer.run(() => search(val));
```

---

### 123. Create Custom Reusable Widget

```dart
class PrimaryButton extends StatelessWidget {
  final String label;
  final VoidCallback onPressed;
  final bool isLoading;

  const PrimaryButton({
    super.key,
    required this.label,
    required this.onPressed,
    this.isLoading = false,
  });

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: isLoading ? null : onPressed,
      child: isLoading
          ? const SizedBox(width: 20, height: 20, child: CircularProgressIndicator(strokeWidth: 2))
          : Text(label),
    );
  }
}
```

---

### 124. Parse Nested JSON

```dart
final json = {
  "user": {
    "name": "Alice",
    "address": {"city": "Mumbai", "zip": "400001"}
  }
};

final city = json['user']['address']['city']; // Mumbai

// Safe parsing
final city = (json['user'] as Map?)?['address']?['city'] ?? 'Unknown';
```

---

### 125. Create Pagination Logic

```dart
class PaginationController {
  int _page = 1;
  bool _isLoading = false;
  bool _hasMore = true;
  final List items = [];

  Future<void> loadMore(Future<List> Function(int page) fetcher) async {
    if (_isLoading || !_hasMore) return;
    _isLoading = true;
    final newItems = await fetcher(_page);
    if (newItems.isEmpty) _hasMore = false;
    else { items.addAll(newItems); _page++; }
    _isLoading = false;
  }
}
```

---

### 126. Implement Search with API

```dart
final _debouncer = Debouncer(milliseconds: 500);

TextField(
  onChanged: (query) {
    _debouncer.run(() async {
      final results = await apiService.search(query);
      setState(() => _searchResults = results);
    });
  },
)
```

---

### 127. Build Timer Using Stream

```dart
Stream<int> buildTimer(int seconds) async* {
  for (int i = seconds; i >= 0; i--) {
    yield i;
    await Future.delayed(Duration(seconds: 1));
  }
}

// Usage
StreamBuilder<int>(
  stream: buildTimer(60),
  builder: (context, snapshot) => Text("${snapshot.data ?? 0}s"),
)
```

---

### 128. Implement Infinite Scrolling

```dart
final _scrollController = ScrollController();

@override
void initState() {
  super.initState();
  _scrollController.addListener(() {
    if (_scrollController.position.pixels >=
        _scrollController.position.maxScrollExtent - 200) {
      _loadMore(); // trigger next page
    }
  });
}
```

---

### 129. Create OTP Input Field

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
  children: List.generate(6, (index) =>
    SizedBox(
      width: 45,
      child: TextField(
        maxLength: 1,
        textAlign: TextAlign.center,
        keyboardType: TextInputType.number,
        decoration: InputDecoration(counterText: '', border: OutlineInputBorder()),
        onChanged: (val) {
          if (val.isNotEmpty && index < 5) FocusScope.of(context).nextFocus();
          if (val.isEmpty && index > 0) FocusScope.of(context).previousFocus();
        },
      ),
    ),
  ),
)
```

---

## 🆕 Flutter 3+ / Modern Questions

### 130. What is Impeller in Flutter?

Impeller is Flutter's new rendering engine replacing Skia. It pre-compiles shaders at build time (instead of at runtime), eliminating shader compilation jank — resulting in smoother animations on first render.

- Default on iOS since Flutter 3.10
- Available on Android since Flutter 3.16

---

### 131. What is Material 3?

Material 3 (Material You) is Google's latest design system. In Flutter, it introduces:
- Dynamic color theming based on device wallpaper
- New components (updated buttons, chips, navigation bar)
- `useMaterial3: true` in `ThemeData`

```dart
MaterialApp(theme: ThemeData(useMaterial3: true, colorSchemeSeed: Colors.blue))
```

---

### 132. What is Dart FFI?

Dart FFI (Foreign Function Interface) allows Dart code to call native C libraries directly, without platform channels. Useful for high-performance native code or using existing C libraries.

```dart
import 'dart:ffi';
final dylib = DynamicLibrary.open('libnative.so');
```

---

### 133. What are Records and Patterns in Dart?

**Records** (Dart 3.0) are anonymous immutable data structures that hold multiple values:

```dart
(String, int) user = ('Alice', 30);
print(user.$1); // Alice
print(user.$2); // 30
```

**Patterns** enable destructuring and matching:

```dart
final (name, age) = user; // destructure record
switch (shape) {
  case Circle(radius: var r): print("Circle: $r");
  case Rectangle(width: var w, height: var h): print("Rect: $w x $h");
}
```

---

### 134. What is Sealed Class in Dart?

A sealed class (Dart 3.0) restricts which classes can extend or implement it — only classes in the same library can. Combined with `switch`, the compiler enforces exhaustive pattern matching.

```dart
sealed class ApiResult {}
class Success extends ApiResult { final data; Success(this.data); }
class Failure extends ApiResult { final error; Failure(this.error); }

// Exhaustive switch — compiler warns if a case is missing
switch (result) {
  case Success(data: var d): print(d);
  case Failure(error: var e): print(e);
}
```

---

### 135. Difference between Switch and Pattern Matching?

Traditional `switch` compares values. Pattern matching (Dart 3.0) allows matching on **shape** and **structure** of objects, with destructuring.

```dart
// Traditional
switch (status) {
  case 200: print("OK");
}

// Pattern matching
switch (response) {
  case Response(statusCode: 200, body: var body): print(body);
  case Response(statusCode: 404): print("Not found");
}
```

---

### 136. What is FutureOr?

`FutureOr<T>` is a type that can be either `T` or `Future<T>`. Useful for functions that may return synchronously or asynchronously.

```dart
FutureOr<String> getName(bool async) {
  if (async) return Future.value("Alice");
  return "Alice"; // sync
}
```

---

### 137. What are Extension Types?

Extension types (Dart 3.3) wrap an existing type with a new interface at zero runtime cost. Unlike regular classes, they don't create a new object — they're erased at runtime.

```dart
extension type Celsius(double value) {
  double toFahrenheit() => value * 9 / 5 + 32;
}

Celsius(100).toFahrenheit(); // 212.0
```

---

### 138. What is Code Generation?

Code generation automatically creates boilerplate Dart code using `build_runner`. Common uses:
- `json_serializable` — generates `fromJson`/`toJson`
- `freezed` — immutable classes with `copyWith`, equality
- `riverpod_generator` — generates Riverpod providers
- `retrofit` — generates API client code

```bash
dart run build_runner build --delete-conflicting-outputs
```

---

### 139. What are Flutter Web Limitations?

- No access to native device features (camera, Bluetooth) easily
- SEO is limited (canvas-based rendering)
- Initial load time can be large
- Some packages don't support web
- Text rendering differs from native HTML
- Performance is behind native mobile
- No hot reload on web production builds

---

## 🏆 Experienced Developer Questions

### 140. How Do You Architect Scalable Flutter Apps?

- Feature-first folder structure
- Clean Architecture layers (Presentation / Domain / Data)
- Dependency injection with `get_it` + `injectable`
- Riverpod or Bloc for state management
- Abstract repositories — swap implementations without touching business logic
- Centralized error handling and logging
- Environment-based config (`dev`, `staging`, `prod`)

---

### 141. How Do You Manage Memory Leaks?

Common causes and fixes:
- Not cancelling stream subscriptions → cancel in `dispose()`
- Not disposing `AnimationController`, `TextEditingController` → always dispose
- Storing `BuildContext` → never store context beyond current frame
- `Timer` not cancelled → cancel in `dispose()`

```dart
@override
void dispose() {
  _controller.dispose();
  _subscription.cancel();
  _timer?.cancel();
  super.dispose();
}
```

---

### 142. How Do You Optimize Startup Time?

- Defer heavy initialization with `Future.microtask` or `compute`
- Use `flutter_native_splash` for immediate splash
- Lazy-load features with deferred imports
- Minimize work in `main()` before `runApp()`
- Use `flutter build` with `--tree-shake-icons`
- Reduce initial widget tree depth

---

### 143. Explain Flutter Rendering Pipeline Deeply

1. **Widget Tree** — rebuilt on every `setState` / provider change
2. **Element Tree** — diffed against previous; elements are reused when possible
3. **Render Object Tree** — receives layout constraints from parent; calculates size and position
4. **Layer Tree** — render objects paint into layers; `RepaintBoundary` creates new layers
5. **Scene** — layers composited into a single scene
6. **GPU** — Skia/Impeller rasterizes to pixels and displays on screen

---

### 144. How Do You Handle WebSocket Reconnection?

```dart
class SocketManager {
  WebSocket? _socket;
  int _retryDelay = 1;

  Future<void> connect(String url) async {
    try {
      _socket = await WebSocket.connect(url);
      _retryDelay = 1; // reset on success
      _socket!.listen(onData, onDone: () => _reconnect(url), onError: (_) => _reconnect(url));
    } catch (_) {
      _reconnect(url);
    }
  }

  void _reconnect(String url) {
    Future.delayed(Duration(seconds: _retryDelay), () => connect(url));
    _retryDelay = (_retryDelay * 2).clamp(1, 60); // exponential backoff
  }
}
```

---

### 145. How Do You Secure APIs?

- Store tokens in `flutter_secure_storage`, never in `SharedPreferences`
- Use HTTPS only; implement SSL pinning for high-security apps
- Add token expiry and refresh logic
- Never expose API keys in client-side code — use backend proxies
- Obfuscate release builds: `flutter build apk --obfuscate --split-debug-info`
- Validate and sanitize all inputs

---

### 146. How Do You Implement Background Services?

- **Android**: `flutter_background_service` (runs Dart in a foreground service) or `WorkManager` (periodic tasks)
- **iOS**: Limited — use Background Fetch, BGTaskScheduler, or VoIP pushes
- Use `flutter_foreground_task` for persistent foreground work
- Communicate between background isolate and UI via `IsolateNameServer` and `SendPort`

---

### 147. Explain State Restoration

State restoration preserves and restores the app's UI state across process kills (e.g., low memory). In Flutter:

- Use `RestorationMixin` in `State`
- Register `RestorableProperty` (e.g., `RestorableInt`, `RestorableString`)
- Provide `restorationId` on widgets and `MaterialApp`

```dart
class _CounterState extends State<Counter> with RestorationMixin {
  final RestorableInt _count = RestorableInt(0);

  @override
  String get restorationId => 'counter';

  @override
  void restoreState(RestorationBucket? oldBucket, bool initialRestore) {
    registerForRestoration(_count, 'count');
  }
}
```

---

### 148. How Do You Reduce Rebuilds in Riverpod?

- Use `ref.watch` only for values the widget directly displays
- Use `select` to listen to a specific field: `ref.watch(provider.select((s) => s.name))`
- Split large providers into smaller focused ones
- Use `Consumer` widget to scope rebuilds to a subtree
- Avoid `ref.watch` in loops or conditionals

```dart
// Only rebuild when name changes, not entire UserState
final name = ref.watch(userProvider.select((user) => user.name));
```

---

### 149. How Do You Monitor Production Apps?

- **Firebase Crashlytics** — crash reports with full stack traces
- **Firebase Analytics** — user behavior funnels, screen views
- **Firebase Performance** — network latency, app startup time
- **Sentry** — error tracking with context and breadcrumbs
- **Remote Config** — feature flags, kill switches without releasing
- Custom logging with structured metadata (user ID, session ID, device info)

---
