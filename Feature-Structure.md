Features are self-contained modules that implement specific functionalities of the application. Each feature follows a consistent structure based on Clean Architecture principles, dividing code into three main layers: **data**, **domain**, and **presentation**.

## Feature Directory Structure

```
features/
└── post/                       # Feature name
    ├── data/                   # Data layer
    │   ├── local/              # Local data sources
    │   │   └── post_repository.dart
    │   └── remote/             # Remote data sources
    │       └── post_api.dart
    ├── domain/                 # Domain layer
    │   ├── exceptions/         # Feature-specific exceptions
    │   │   ├── get_post_exception.dart
    │   │   └── get_posts_exception.dart
    │   ├── models/             # Domain models
    │   │   ├── post_entity.dart
    │   │   ├── post_data_object.dart
    │   │   ├── post_data_contract.dart
    │   │   └── post_data_table.dart
    │   └── services/           # Business logic
    │       └── post_service.dart
    └── presentation/           # Presentation layer
        ├── view_models/        # View models
        │   ├── posts_view_model.dart
        │   └── post_details_view_model.dart
        └── views/              # UI views
            ├── posts_view.dart
            └── post_details_view.dart
```

## Layer Responsibilities

**Data Layer** (`data/`)

Handles all data access operations:

```dart
// local/ - Database repositories
@lazySingleton
class PostRepository extends BaseRepository<AppDatabase, PostDataTable, PostDataObject> {
  Future<PostDataObject?> getPost(int postId) async { /* ... */ }
  Future<void> deletePost(int postId) async { /* ... */ }
}

// remote/ - API clients
@lazySingleton
@RestApi()
abstract interface class PostApi {
  @GET('/posts')
  Future<List<PostDataContract>> getPosts();
  
  @GET('/posts/{id}')
  Future<PostDataContract> getPost(@Path('id') int id);
}
```

**Domain Layer** (`domain/`)

Contains business logic and domain models:

```dart
// models/ - Domain models
// - Entities (*_entity.dart): Pure domain objects
// - Data Objects (*_data_object.dart): Database table definitions  
// - Data Contracts (*_data_contract.dart): API models
// - States (*_state.dart): UI state objects

// services/ - Business logic orchestration
@lazySingleton
class PostService {
  final PostApi _postApi;
  final PostRepository _postRepository;
  final ConnectivityService _connectivityService;
  final Logger _logger;
  
  Future<Result<PostEntity>> getPost(int id) async { /* ... */ }
  Future<Result<Iterable<PostEntity>>> getPosts() async { /* ... */ }
}

// exceptions/ - Feature-specific exceptions
class GetPostException implements Exception {
  final String message;
  final Object? innerException;
  final StackTrace? stackTrace;
  
  const GetPostException(this.message, [this.innerException, this.stackTrace]);
}
```

**Presentation Layer** (`presentation/`)

Handles UI and user interactions:

```dart
// view_models/ - State management and presentation logic
@injectable
class PostsViewModel extends ViewModel implements Initializable {
  final PostService _postService;
  final NavigationService _navigationService;
  
  final ValueNotifier<PostsListState> _state = ValueNotifier(PostsListState.loading());
  ValueListenable<PostsListState> get state => _state;
  
  Future<void> loadPosts() async { /* ... */ }
  Future<void> onPostTapped(PostEntity post) async { /* ... */ }
}

// views/ - UI widgets and screens
@RoutePage()
class PostsView extends StatelessWidget {
  const PostsView({super.key});
  
  @override
  Widget build(BuildContext context) {
    return AutoViewModelBuilder<PostsViewModel>(
      builder: (context, viewModel) { /* ... */ },
    );
  }
}
```

## Creating a New Feature

**Create Directory Structure**

```bash
mkdir -p lib/features/your_feature/data/local
mkdir -p lib/features/your_feature/data/remote
mkdir -p lib/features/your_feature/domain/models
mkdir -p lib/features/your_feature/domain/services
mkdir -p lib/features/your_feature/domain/exceptions
mkdir -p lib/features/your_feature/presentation/views
mkdir -p lib/features/your_feature/presentation/view_models
```

**Define Domain Models**

```dart
// lib/features/your_feature/domain/models/your_entity.dart
class YourEntity with EquatableMixin {
  static const YourEntity empty = YourEntity(id: 0, name: '');
  
  const YourEntity({required this.id, required this.name});
  
  final int id;
  final String name;
  
  @override
  List<Object> get props => [id, name];
}
```

**Create Data Sources**

```dart
// lib/features/your_feature/data/remote/your_api.dart
@lazySingleton
@RestApi()
abstract interface class YourApi {
  @factoryMethod
  factory YourApi(Dio dio) = _YourApi;
  
  @GET('/your-endpoint')
  Future<List<YourDataContract>> getItems();
}
```

Define your repository:

```dart
// lib/features/your_feature/data/local/your_repository.dart
@lazySingleton
class YourRepository extends BaseRepository<AppDatabase, YourDataTable, YourDataObject>
    implements Repository<YourDataTable, YourDataObject> {
  YourRepository(super.attachedDatabase);
  
  // Add feature-specific query methods here
  Future<YourDataObject?> getItemByName(String name) async {
    final query = select(table)..where((t) => t.name.equals(name));
    return await query.getSingleOrNull();
  }
}
```

**Implement Service**

```dart
// lib/features/your_feature/domain/services/your_service.dart
@lazySingleton
class YourService {
  final YourApi _api;
  final YourRepository _repository;
  final ConnectivityService _connectivity;
  final Logger _logger;
  
  YourService(this._api, this._repository, this._connectivity, this._logger) {
    _logger.logFor<YourService>();
  }
  
  Future<Result<YourEntity>> getItem(int id) async {
    // Implement service logic
  }
}
```

**Create View Model**

```dart
// lib/features/your_feature/presentation/view_models/your_view_model.dart
@injectable
class YourViewModel extends ViewModel {
  final YourService _service;
  
  YourViewModel(this._service);
  
  final ValueNotifier<YourState> _state = ValueNotifier(YourState.initial());
  ValueListenable<YourState> get state => _state;
  
  Future<void> loadData() async { /* ... */ }
}
```

**Create View**

```dart
// lib/features/your_feature/presentation/views/your_view.dart
@RoutePage()
class YourView extends StatelessWidget {
  const YourView({super.key});
  
  @override
  Widget build(BuildContext context) {
    return AutoViewModelBuilder<YourViewModel>(
      builder: (context, viewModel) {
        return Scaffold(
          appBar: AppBar(title: const Text('Your Feature')),
          body: ValueListenableBuilder(
            valueListenable: viewModel.state,
            builder: (context, state, child) {
              // Build UI based on state
            },
          ),
        );
      },
    );
  }
}
```

**Register Routes**

```dart
// lib/core/presentation/navigation/navigation_router.dart
@AutoRouterConfig()
class NavigationRouter extends RootStackRouter {
  @override
  List<AutoRoute> get routes => [
    // ... other routes
    AutoRoute(page: YourViewRoute.page, path: '/your-feature'),
  ];
}
```

**Run Code Generation**

```bash
fvm dart run build_runner build --delete-conflicting-outputs
```

## Dependency Rules

✅ **Allowed:**
- Feature → Core modules (infrastructure, data, domain, presentation)
- Feature → Common utilities
- Feature domain → Same feature data
- Feature presentation → Same feature domain
- Feature data → External packages

❌ **Not Allowed:**
- Feature → Another feature (features should be independent)
- Core → Feature
- Data → Presentation
- Domain → Presentation

## Best Practices

- **Keep features independent**: Avoid dependencies between features
- **Single responsibility**: Each feature should handle one specific domain area
- **Consistent structure**: Follow the same folder structure for all features
- **Naming conventions**: Use consistent naming patterns (e.g., `PostService`, `PostRepository`, `PostEntity`)
- **Error handling**: Create feature-specific exceptions for better error context
- **Logging**: Use the `Logger` in services for debugging and monitoring
- **Testing**: Create tests following the same structure in the `test/` directory

## Examples

Use the `post` feature as a reference - it demonstrates all layers and patterns.
