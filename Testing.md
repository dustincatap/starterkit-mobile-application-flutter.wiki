The project uses a comprehensive testing strategy covering both unit tests and visual regression testing with golden files.

**Testing Frameworks:**
- [test](https://pub.dev/packages/test) - Standard way of writing and running tests in Dart
- [flutter_test](https://api.flutter.dev/flutter/flutter_test/flutter_test-library.html) - Testing Flutter widgets ([widget testing guide](https://docs.flutter.dev/cookbook/testing/widget/introduction))
- [mockito](https://pub.dev/packages/mockito) - Creating mocks in Dart with null safety (uses code generation)

## Unit Testing

Unit tests verify the behavior of individual classes and methods in isolation. They test business logic in services, view models, and repositories without rendering UI.

### Naming Convention

| Items        | Naming Pattern                                                     | Target        | Example                                                |
| ------------ | ------------------------------------------------------------------ | ------------- | ------------------------------------------------------ |
| Test Files   | {{class_name_to_be_tested}}_test.dart                              | MainViewModel | main_view_model_test.dart                              |
| Test Methods | {{methodNameToBeTested}} should {{expected result}} when {{state}} | openLink()    | openLink should trigger open uri when link text tapped |


### Testing Code Style

Given that we have the following class to be tested:

```dart
class MainViewModel extends ViewModel {
  final UriHandler _uriHandler;

  MainViewModel(this._uriHandler);

  Future<void> openLink(Uri uri) async {
    await _uriHandler.openUri(uri);
  }
}
```

Below is an example of a unit test code:

```dart
import 'package:mockito/mockito.dart';
import 'package:test/test.dart';

import 'main_view_model_test.mocks.dart';

@GenerateNiceMocks([
  MockSpec<UriHandler>(),
])
void main() {
  group(MainViewModel, () {
    late MockUriHandler mockUriHandler;

    setUp(() {
      mockUriHandler = MockUriHandler();
    });

    MainViewModel createUnitToTest() {
      return MainViewModel(mockUriHandler);
    }

    group('openLink', () {
      test('should trigger open uri when link text tapped', () async {
        final expectedUri = Uri.parse('http://sample.com');
        when(mockUriHandler.openUri(expectedUri)).thenAnswer((_) async => true);

        final unit = createUnitToTest();
        await unit.openLink(expectedUri);

        verify(mockUriHandler.openUri(expectedUri)).called(1);
      });
    });
  });
}
```

- The main enclosing group should be named after the class to be tested.
- Create specific group for each method to be tested.
- Create a seperate method to create the unit to be tested.
- Seperate each part (arrange, act, assert) of the test code with a blank line for readability.
- Run `build_runner` first to generate the mocks. See [code generation](code-generation) for more details.

:bulb: **<span style="color: green">TIP</span>**

- Use the snippet shortcut `gtest` to create a test file similar above.

### Test Utilities

The project uses [`full_coverage`](https://pub.dev/packages/full_coverage) to ensure all files are included in coverage reports, and a script to exclude generated files.

### Running Coverage

```bash
# Generate coverage report
make full_coverage

# Generate coverage with HTML report and open in browser
make gen_coverage
```

The `full_coverage` target:
1. Runs `dart run full_coverage` to generate `test/full_coverage_test.dart`
2. Runs script to ignore generated files from coverage
3. Runs `flutter test --coverage` to generate coverage data

The `gen_coverage` target does the same plus generates and opens an HTML report in `coverage/html/index.html`.

### Coverage Notes

- There is an [existing issue](https://github.com/flutter/flutter/issues/27997) regarding untested files not being included in coverage reports. The `full_coverage` package works around this by generating a file that imports all source files.
- The [`ignore_generated_files_from_coverage.sh`](https://github.com/dustincatap/starterkit-mobile-application-flutter/blob/main/scripts/ignore_generated_files_from_coverage.sh) script removes generated files from the coverage report.

## File Naming Conventions

- Unit test files: `{class_name}_test.dart`
- Widget test files: `{widget_name}_test.dart`
- Mock files: `{test_file}.mocks.dart` (generated)
- Golden files: `goldens/{os}/{device}/{name}_golden.png`
- Test assets: `test/assets/{file_name}`
```dart
test('should set secondary text to cancel when null', () async {
  final Il8n il8n = await setupLocale();
  
  await unit.confirm(
    message: expectedMessage,
    secondaryText: null,
  );

  verify(
    mockNavigationService.push(
      argThat(isA<AlertDialogViewRoute>().having(
        (r) => r.rawQueryParams['secondaryText'],
        'secondaryText',
        il8n.generalCancel,
      )),
    ),
  ).called(1);
});
```

**readFileAsString()** - Reads test asset files from `test/assets/` directory. Useful for loading JSON responses for API mocking.

```dart
void setUpApi({
  required Matcher expectedPath,
  required String expectedResponseFile,
}) {
  final String jsonString = readFileAsString(expectedResponseFile);
  
  when(mockDio.fetch(argThat(
    isA<RequestOptions>().having((r) => r.path, 'path', expectedPath),
  ))).thenAnswer((_) async {
    return Response(
      data: jsonDecode(jsonString),
      requestOptions: RequestOptions(),
    );
  });
}
```

**anyInstanceOf<T>()** - Matches any argument of the specified type. More type-safe alternative to `any`.

```dart
// In test setup
when(mockNavigationService.push<DialogAction>(anyInstanceOf<AlertDialogViewRoute>()))
    .thenAnswer((_) async => DialogAction.primary);

// In verification
verify(mockLogger.log(LogLevel.info, anyInstanceOf<String>())).called(1);
```

**captureAnyInstanceOf<T>()** - Captures any argument for later inspection.

```dart
await viewModel.saveData('test value');

final String captured = verify(
  mockRepository.save(captureAnyInstanceOf<String>()),
).captured.single as String;

expect(captured, equals('test value'));
```

### Mock Creation

Use mockito's `@GenerateNiceMocks` annotation for type-safe mock generation:

```dart
import 'package:mockito/annotations.dart';
import 'package:mockito/mockito.dart';
import 'my_test.mocks.dart';

@GenerateNiceMocks([
  MockSpec<Logger>(),
  MockSpec<NavigationService>(),
])
void main() {
  group(MyViewModel, () {
    late MockLogger mockLogger;
    
    setUp(() {
      mockLogger = MockLogger();
    });

    test('should do something', () {
      // Test implementation
    });
  });
}
```

After adding `@GenerateNiceMocks`, run code generation:

```bash
dart run build_runner build --delete-conflicting-outputs
```

### Best Practices

- Use `group()` to organize related tests hierarchically
- Create a `createUnitToTest()` helper function for consistent test subject creation
- Place all mock setup in `setUp()` blocks
- Test one behavior per test case
- Separate arrange, act, and assert sections with blank lines
- Follow the naming pattern: `should {expected behavior} when {condition}`

## Golden Testing

Golden testing provides visual regression testing by comparing rendered widgets against baseline images. This ensures UI consistency and catches unintended visual changes.

### Setup

Call `setUpWidgetTest()` in every widget test's `setUp()`:

```dart
void main() {
  group(PostsView, () {
    setUp(() async {
      await setUpWidgetTest();
    });

    // Tests here
  });
}
```

This initializes dependencies, loads localization, fonts, and configures database options.

### Device Testing

Test across multiple device sizes using the `Device` class:

```dart
class Device {
  static const Device phone = Device(name: 'phone', pixelRatio: 2.0, size: Size(828, 1792));
  static const Device tablet = Device(name: 'tablet', pixelRatio: 2.0, size: Size(1536, 2048));
  static const List<Device> all = [phone, tablet];
}
```

**Usage:**

```dart
group('should display correctly', () {
  for (final Device device in Device.all) {
    testWidgets('for ${device.name}', (WidgetTester tester) async {
      tester.setupDevice(device);

      await tester.pumpWidget(const App(initialRoute: PostsViewRoute()));
      await tester.pumpAndSettle();

      await expectLater(
        find.byType(PostsView),
        tester.matchGoldenFile('posts_view_loaded', device),
      );
    });
  }
});
```

### Golden File Matching

The `matchGoldenFile()` extension generates platform and device-specific paths:

```dart
testWidgets('should match golden file', (WidgetTester tester) async {
  tester.setupDevice(Device.phone);

  await tester.pumpWidget(const MyWidget());
  await tester.pumpAndSettle();

  await expectLater(
    find.byType(MyWidget),
    tester.matchGoldenFile('my_widget_state', Device.phone),
  );
});
```

Golden files are stored in: `test/goldens/{os}/{device}/{name}_golden.png`

### Updating Golden Files

After intentional UI changes, update golden files:

```bash
fvm flutter test --update-goldens
```

⚠️ **Warning**: Only update golden files after intentional UI changes. Don't update them to fix failing tests without reviewing the visual differences first.

### Mocking Dependencies

Override dependencies with mocks before rendering widgets:

```dart
setUp(() async {
  await setUpWidgetTest();
  
  mockConnectivityService = MockConnectivityService();
  mockDio = MockDio();

  ServiceRegistrar.registerLazySingleton<PostApi>(() => PostApi(mockDio));
  ServiceRegistrar.registerLazySingleton<ConnectivityService>(() => mockConnectivityService);
  
  // Provide dummy values for generic types
  provideDummy<Result<Iterable<PostEntity>>>(
    Failure<Iterable<PostEntity>>(Exception())
  );
});
```

### Widget Testing Extensions

**setupDevice()** - Configures test view with device dimensions:

```dart
tester.setupDevice(Device.phone);
```

**waitFor()** - Waits for a widget to appear with timeout:

```dart
await tester.waitFor(find.byType(DataWidget), timeout: Duration(seconds: 10));
```

### Best Practices

- Always call `await setUpWidgetTest()` in `setUp()`
- Test across all devices using `Device.all` loop
- Use `pumpAndSettle()` to wait for async operations
- Mock external dependencies (APIs, databases, services)
- Use descriptive golden file names indicating widget state
- Combine `expect(find...)` assertions with golden file tests
- Review visual diffs before updating golden files

## Code Coverage

- There is an [existing issue](https://github.com/flutter/flutter/issues/27997) regarding untested files not being included in the code coverage report. As a workaround, we use [`full_coverage`](https://pub.dev/packages/full_coverage) to generate a dummy file that imports all files in a specified directory. This is just to make sure all files are "included" when running the test.
- Another thing is the code coverage of generated files. The project uses a script [`ignore_generated_files_from_coverage.sh`](https://github.com/dustincatap/starterkit-mobile-application-flutter/blob/main/scripts/ignore_generated_files_from_coverage.sh) to remove the generated files from the code coverage report. Before running the test with coverage, make sure to run this script first once every time you run `build_runner`.