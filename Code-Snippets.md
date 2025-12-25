VS Code code snippets provide quick templates for common code patterns. The project includes custom snippets for Dart code in `.vscode/dart.code-snippets`.

## Using Snippets

Type the snippet prefix and press `Tab` or select from the autocomplete menu. Use `Tab` to jump between placeholders.

## Available Snippets

**View Models**

- **`vm`** - ViewModel Class
  ```dart
  import 'package:injectable/injectable.dart';
  
  @injectable
  class NameViewModel extends ViewModel {
  }
  ```

- **`initVm`** - Initialize View Model
  ```dart
  @override
  Future<void> onInitialize() async {
    
  }
  ```

**Properties and State**

- **`propn`** - Change Notifier Property
  ```dart
  Type _prop;
  Type get prop => _prop;
  set prop(Type value) {
    if (_prop != value) {
      _prop = value;
      notifyListeners();
    }
  }
  ```

- **`propgf`** - Getter Property with Field
  ```dart
  Type _prop;
  Type get prop => _prop;
  ```

- **`valn`** - Value Listenable/Notifier
  ```dart
  final ValueNotifier<Type> _name = ValueNotifier(initialValue);
  ValueListenable<Type> get name => _name;
  ```

- **`valb`** - Value Listenable Builder
  ```dart
  ValueListenableBuilder<Type>(
    valueListenable: valueListenable,
    builder: (context, value, child) {
      throw UnimplementedError();
    },
  )
  ```

**Views (Routable)**

- **`vrsl`** - View (Stateless)
  ```dart
  @RoutePage()
  class NameView extends StatelessWidget {
    const NameView() : super(key: const Key(NameViewRoute.name));
    
    @override
    Widget build(BuildContext context) {
      return AutoViewModelBuilder<NameViewModel>(
        builder: (BuildContext context, NameViewModel viewModel) {
          return Scaffold(
            appBar: AppBar(
              title: const Text('Name'),
            ),
          );
        },
      );
    }
  }
  ```

- **`vrsf`** - View (Stateful)
  ```dart
  @RoutePage()
  class NameView extends StatefulWidget {
    const NameView() : super(key: const Key(NameViewRoute.name));
    
    @override
    State<NameView> createState() => _NameViewState();
  }
  
  class _NameViewState extends State<NameView> {
    @override
    Widget build(BuildContext context) {
      return AutoViewModelBuilder<NameViewModel>(
        builder: (BuildContext context, NameViewModel viewModel) {
          return Scaffold(
            appBar: AppBar(
              title: const Text('Name'),
            ),
          );
        },
      );
    }
  }
  ```

**Data Layer**

- **`api`** - Retrofit API
  ```dart
  // coverage:ignore-file
  
  import 'package:retrofit/retrofit.dart';
  import 'package:injectable/injectable.dart';
  import 'package:starterkit_app/core/data/api/dio_provider.dart';
  
  part 'api_name.g.dart';
  
  @lazySingleton
  @RestApi()
  abstract interface class ApiNameApi {
    @factoryMethod
    factory ApiNameApi(Dio dio) = _ApiNameApi
  }
  ```

- **`jsonC`** - JSON Serializable Class
  ```dart
  part 'file_name.g.dart';
  
  @immutable
  @JsonSerializable()
  class ClassName extends JsonSerializableObject {
    const ClassName();
    
    factory ClassName.fromJson(Map<String, dynamic> json) => _$ClassNameFromJson(json);
    
    @override
    Map<String, dynamic> toJson() => _$ClassNameToJson(this);
  }
  ```

- **`repo`** - Repository Class
  ```dart
  // coverage:ignore-file
  
  import 'package:drift/drift.dart';
  import 'package:injectable/injectable.dart';
  import 'package:starterkit_app/core/data/database/app_database.dart';
  import 'package:starterkit_app/core/data/database/base_repository.dart';
  import 'package:starterkit_app/core/data/database/repository.dart';
  
  @lazySingleton
  class NameRepository extends BaseRepository<AppDatabase, NameDataTable, NameDataObject>
      implements Repository<NameDataTable, NameDataObject> {
    NameRepository(super.attachedDatabase);
    
    // Add feature-specific query methods here
  }
  ```

**Testing**

- **`gtest`** - Test Group
  ```dart
  import 'package:flutter_test/flutter_test.dart';
  
  void main() {
    group(UnitToTest, () {
      
      setUp(() {
        // Setup your mocks here
      });
      
      UnitToTest createUnitToTest() {
        return UnitToTest();
      }
      
      group('{methodToTest}', () {
        test('should {expected} when {condition}', () {
          final unit = createUnitToTest();
        });
      });
    });
  }
  ```

## Best Practices

- **Use snippets for consistency**: Ensures all team members follow the same patterns
- **Tab through placeholders**: Quickly fill in class names, types, and variables
- **Combine with code generation**: Use snippets for initial structure, then run `build_runner`
- **View snippets require routes**: After creating a view with `vrsl` or `vrsf`, add it to the navigation router and run code generation

## Common Workflows

**Creating a New Feature View**

1. Create view file: `lib/features/feature_name/presentation/views/feature_view.dart`
2. Type `vrsl` and press Tab
3. Fill in `FeatureName` placeholders
4. Add imports as needed
5. Register route in `navigation_router.dart`
6. Run `fvm dart run build_runner build`

**Creating a Service**

1. Create service file: `lib/features/feature_name/domain/services/feature_service.dart`
2. Add interface and implementation with `@lazySingleton` annotation
3. Implement business logic methods
4. Run `fvm dart run build_runner build` to register with DI

**Creating a Repository**

1. Create repository file: `lib/features/feature_name/data/local/feature_repository.dart`
2. Type `repo` and press Tab
3. Replace `Name` with your feature name
4. Add custom query methods as needed
5. Run `fvm dart run build_runner build`

**Creating a View Model**

1. Type `vm` and press Tab
2. Add properties using `valn` snippet
3. Add `onInitialize` using `initVm` snippet if needed
4. Inject dependencies through constructor

:bulb: **<span style="color: green">TIP</span>**

- Snippets are workspace-specific and can be customized in `.vscode/dart.code-snippets`
- Press `Ctrl+Space` (or `Cmd+Space` on Mac) to trigger autocomplete and see available snippets
- Use multi-cursor editing (`Cmd+D` / `Ctrl+D`) when snippet placeholders need the same value
