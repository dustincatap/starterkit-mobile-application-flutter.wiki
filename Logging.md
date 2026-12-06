The project uses a custom logging system built on Dart's `dart:developer` package. The `Logger` provides structured logging with scoped contexts and multiple log levels.

## Logger Interface

```dart
abstract interface class Logger {
  void logFor<T>([T? object]);
  void log(LogLevel level, String message, [Object? error, StackTrace? stackTrace]);
}
```

## Log Levels

```dart
enum LogLevel {
  off(0),       // No logging
  debug(100),   // Debug information
  info(200),    // General information
  warning(300), // Warning messages
  error(400)    // Error messages
}
```

## Basic Usage

**Inject Logger**

```dart
@lazySingleton
class PostService {
  final Logger _logger;
  
  PostService(this._logger);
}
```

**Set Logging Scope**

Use `logFor<T>()` to set the owner context for all subsequent log messages:

```dart
@lazySingleton
class PostService {
  final Logger _logger;
  
  PostService(this._logger) {
    _logger.logFor<PostService>();
  }
}
```

**Log Messages**

```dart
_logger.log(LogLevel.info, 'Getting posts');
_logger.log(LogLevel.debug, 'Cache hit for post: $postId');
_logger.log(LogLevel.warning, 'Network request took longer than expected');
_logger.log(LogLevel.error, 'Failed to fetch posts', error, stackTrace);
```

## Usage in Services

Services should log key operations, errors, and important state changes:

```dart
@lazySingleton
class PostService {
  final Logger _logger;
  final PostApi _postApi;
  final PostRepository _postRepository;
  
  PostService(this._logger, this._postApi, this._postRepository) {
    _logger.logFor<PostService>();
  }
  
  Future<Result<Iterable<PostEntity>>> getPosts() async {
    try {
      _logger.log(LogLevel.info, 'Getting posts');
      
      final List<PostDataContract> contracts = await _postApi.getPosts();
      
      _logger.log(LogLevel.info, '${contracts.length} posts retrieved from API');
      
      // Process data...
      
      return Success<Iterable<PostEntity>>(entities);
    } catch (e, st) {
      _logger.log(LogLevel.error, 'Error getting posts', e, st);
      return Failure<Iterable<PostEntity>>(GetPostsException('Error getting posts', e, st));
    }
  }
}
```

## Usage in View Models

View models should log lifecycle events and user interactions:

```dart
@injectable
class AppViewModel with AppLifeCycleAwareMixin {
  final Logger _logger;
  
  AppViewModel(this._logger) {
    _logger.logFor<AppViewModel>();
  }
  
  @override
  Future<void> onAppResumed() async {
    _logger.log(LogLevel.info, 'App resumed');
  }
  
  @override
  Future<void> onAppPaused() async {
    _logger.log(LogLevel.info, 'App paused');
  }
}
```

## Usage in Infrastructure

Infrastructure components like interceptors and observers use logging:

```dart
@lazySingleton
class NavigationLogger extends RouteObserver<ModalRoute<Object?>> {
  final Logger _logger;
  
  NavigationLogger(this._logger) {
    _logger.logFor<NavigationLogger>();
  }
  
  @override
  void didPush(Route<Object?> route, Route<Object?>? previousRoute) {
    super.didPush(route, previousRoute);
    _logger.log(
      LogLevel.info,
      '${_getRoutePath(previousRoute)} === PUSHED ==> ${_getRoutePath(route)}'
    );
  }
}
```

## Global Error Handler

The logger is used in the global error handler in `main.dart`:

```dart
Future<void> main() async {
  ServiceRegistrar.registerDependencies();
  
  final Logger zoneLogger = ServiceLocator.get<Logger>();
  await runZonedGuarded(
    () async {
      WidgetsFlutterBinding.ensureInitialized();
      await Localization.load(const Locale('en'));
      runApp(const App());
    },
    (Object ex, StackTrace st) => zoneLogger.log(LogLevel.error, 'Unhandled error', ex, st),
  );
}
```

## Log Output Format

The logger formats messages with tags and context:

```
[INFO] Getting posts
[DEBUG] Cache hit for post: 1
[ERROR] Failed to fetch posts
  Exception: Network error
  <stack trace>
```

Each log entry includes:
- **Tag**: Log level in brackets (e.g., `[INFO]`, `[ERROR]`)
- **Message**: The log message
- **Owner**: The class or context that generated the log
- **Time**: Timestamp of the log event
- **Error** (for errors): Exception type and message
- **Stack Trace** (for errors): Full stack trace

## Best Practices

**Use Appropriate Log Levels**

- `LogLevel.debug` - Detailed debugging information (cache hits, intermediate values)
- `LogLevel.info` - Key operations and state changes (API calls, navigation)
- `LogLevel.warning` - Recoverable issues (slow operations, fallback behaviors)
- `LogLevel.error` - Errors and exceptions

**Log Key Operations**

```dart
Future<Result<PostEntity>> getPost(int postId) async {
  _logger.log(LogLevel.info, 'Getting post with ID: $postId');
  
  // ... operation ...
  
  _logger.log(LogLevel.info, 'Post with ID: $postId loaded successfully');
}
```

**Always Log Errors with Context**

```dart
try {
  await _api.getPosts();
} catch (e, st) {
  _logger.log(LogLevel.error, 'Error getting posts', e, st);
  return Failure<Iterable<PostEntity>>(GetPostsException('Error getting posts', e, st));
}
```

**Set Scope Once in Constructor**

```dart
@injectable
class MyService {
  final Logger _logger;
  
  MyService(this._logger) {
    _logger.logFor<MyService>(); // Set scope once
  }
}
```

**Don't Log Sensitive Information**

```dart
// ❌ Bad - logs password
_logger.log(LogLevel.debug, 'Login attempt: $email $password');

// ✅ Good - no sensitive data
_logger.log(LogLevel.debug, 'Login attempt for user: $email');
```

**Use Structured Messages**

```dart
// ❌ Bad - unclear context
_logger.log(LogLevel.info, 'Success');

// ✅ Good - clear context
_logger.log(LogLevel.info, 'Post $postId saved successfully');
```

## Viewing Logs

**In VS Code**

1. Run the app in debug mode
2. Open the Debug Console
3. Filter logs by searching for `[INFO]`, `[ERROR]`, etc.

**In DevTools**

1. Run `flutter run`
2. Open DevTools from the terminal link
3. Go to the Logging tab
4. Filter by level or owner

**In Android Studio**

1. Run the app
2. Open the Run/Logcat panel
3. Filter logs using the search bar

:bulb: **<span style="color: green">TIP</span>**

- Use `logFor<T>()` without an instance for static contexts: `_logger.logFor<MyService>()`
- Logger is automatically injected by the DI container - no manual setup needed
- All logs include timestamps for performance analysis
- The logging system is excluded from code coverage (marked with `// coverage:ignore-file`)
