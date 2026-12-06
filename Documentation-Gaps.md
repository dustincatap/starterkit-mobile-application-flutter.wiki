# Documentation Gaps

This document tracks areas in the codebase that are not yet documented or need documentation updates.

## Status Legend

- ⬜ Not Started
- ✅ Completed
- 🔄 In Progress

## Core Infrastructure

### 1. Logging System ✅
**Location**: `lib/core/infrastructure/logging/`

**Status**: Completed in `docs/Logging.md`
- `Logger` interface and `LoggerImpl` implementation
- `LogLevel` enum (error, warning, info, debug, off)
- How to use `logFor<T>()` for scoped logging
- Best practices for logging in services and view models
- Usage examples in services, view models, and infrastructure
- Log output format and viewing logs

### 2. Platform Services ⬜
**Location**: `lib/core/infrastructure/platform/`

- `ConnectivityService` - checking network connectivity (partially documented in Repositories.md)
- `DirectoryService` - for accessing application directories
- Platform-specific implementations and abstractions
- Module pattern for infrastructure components

## Core Presentation

### 3. Dialog System ✅
**Location**: `docs/core/Dialog-System.md`

**Status**: Completed
- `DialogService` interface with alert(), confirm(), and textInput() methods
- `DialogAction` enum (primary, secondary, cancelled)
- BaseDialogView and BaseDialogViewModel architecture
- Usage examples for alerts, confirmations, and text input
- Creating custom dialogs with buildContent() override
- Integration with navigation system and auto_route
- Best practices for dialog messages, button text, and testing

### 4. Custom Widgets ⬜
**Location**: `lib/core/presentation/widgets/`

- `InfiniteListView` - for infinite scrolling lists
- `SpacedColumn` and `SpacedRow` - for consistent spacing
- `SpacedLinearLayout` - layout utilities
- `BuildContextExtensions` - extension methods for BuildContext
- Usage examples and best practices

### 5. ViewModelBuilder Pattern Details ⬜
**Location**: Extends Views.md

While Views.md mentions ViewModelBuilder, missing details about:
- Lifecycle hooks integration (onCreate, onDispose)
- Automatic initialization of `Initializable` interface
- Integration with `FirstRenderable` interface
- How `AutoViewModelBuilder` resolves dependencies
- Full lifecycle flow diagram

## Common Layer

### 6. Localization ✅
**Location**: `docs/Localization.md`

**Status**: Completed
- How to use `Il8n` class for internationalization
- Adding new translation keys
- Supporting multiple languages
- Generated localization workflow with Flutter's `gen-l10n`
- ARB file structure and management
- Parameters and pluralization
- Best practices and common patterns

### 7. Utilities ⬜
**Location**: `lib/common/utils/`

- `DateTimeUtil` - utility for date/time operations
- Other utility classes and their purposes
- When to add utilities to common vs feature-specific

## Core Data

### 8. API Infrastructure ⬜
**Location**: `lib/core/data/api/`

- `DebugLoggingInterceptor` - for logging HTTP requests/responses
- `ApiModule` - dependency injection setup for APIs
- Dio configuration and customization
- Adding custom interceptors
- Error handling for API calls

### 9. Database Infrastructure ⬜
**Location**: `lib/core/data/database/`

- `DatabaseFactory` - creating and managing database instances
- `DatabaseQueryExecutor` - query execution patterns
- `BaseRepository` vs `Repository` interface distinction
- Database migration strategies
- Transaction handling

## Core Domain

### 10. Base Models ⬜
**Location**: `lib/core/domain/models/`

- `DataObject` abstract class
- `DataTable` abstract class
- `JsonSerializableObject` base class
- When to extend vs implement these base classes

**Note**: While Data-Objects.md exists, missing details about base classes.

## Development Workflow

### 11. Code Snippets ✅
**Location**: `.vscode/dart.code-snippets`

**Status**: Completed in `docs/Code-Snippets.md`
- Complete list of available snippets with examples
- `cac` - abstract/concrete class pattern
- `vm` - ViewModel creation
- `valn` - ValueListenable/ValueNotifier
- `valb` - ValueListenableBuilder
- `vrsl`/`vrsf` - View creation
- `propn` - Change Notifier Property
- `propv` - Value Notifier Property
- `propgf` - Getter Property with Field
- And more (15 snippets total)

### 12. Build Configuration ⬜
**Location**: `build.yaml`, `dart_test.yaml`

- Build runner configuration options
- Test configuration settings
- Custom builders and their purposes
- Performance optimization settings

### 13. Makefile Commands ⬜
**Location**: `makefile`

- Available make targets for common development tasks
- Build automation workflows
- Testing commands
- Code generation shortcuts

## Testing Infrastructure

### 14. Test Utilities ✅
**Location**: `docs/Testing.md`

**Status**: Completed
- `test_utils.dart` - setupLocale() and readFileAsString() utilities
- `widget_test_utils.dart` - setUpWidgetTest(), Device class, WidgetTesterExtension
- `test_matchers.dart` - anyInstanceOf<T>() and captureAnyInstanceOf<T>() custom matchers
- `full_coverage_test.dart` - Coverage testing approach and makefile commands
- Mock creation patterns with @GenerateNiceMocks annotation
- Best practices for test organization and naming
- Widget test patterns with golden files
- Dependency overriding in tests

## Feature Organization

### 15. Feature Structure ✅
**Location**: `docs/Feature-Structure.md`

**Status**: Completed
- How to create a new feature following the project structure
- Feature-level data/domain/presentation organization
- Dependencies between features

### 16. Services Pattern ✅
**Location**: `docs/domain/services/Services.md`

**Status**: Completed
- Distinction between Services, Repositories, and APIs
- Service implementation patterns
- Domain services vs infrastructure services

## Additional Gaps

### 17. Error Handling Patterns ⬜
**Location**: Extends Error-Handling.md

- Custom exception hierarchy
- Exception handling in different layers
- Error propagation strategies
- User-facing error messages

### 18. State Management Patterns ⬜
**Location**: Extends State-Management.md

- Complex state objects
- State transitions
- Loading/error/success states pattern
- Optimistic updates

### 19. Navigation Advanced Topics ⬜
**Location**: Extends Navigation.md

- Deep linking
- Navigation guards implementation examples
- Nested navigation patterns
- Navigation analytics

### 20. Environment Variables ⬜
**Location**: Extends Environments.md

- Complete list of available environment variables
- How to add new environment variables
- Platform-specific environment handling
- Security considerations for secrets

---

## Priority Recommendations

### High Priority (Core functionality needed by most developers)
1. ✅ Localization (Item 6) - COMPLETED
2. ✅ Code Snippets (Item 11) - COMPLETED
3. ✅ Logging System (Item 1) - COMPLETED
4. ✅ Dialog System (Item 3) - COMPLETED
5. ✅ Test Utilities (Item 14) - COMPLETED

### Medium Priority (Useful but not immediately critical)
6. Custom Widgets (Item 4)
7. API Infrastructure (Item 8)
8. Database Infrastructure (Item 9)
9. ViewModelBuilder Pattern Details (Item 5)
10. Build Configuration (Item 12)

### Low Priority (Advanced topics or reference material)
11. Platform Services (Item 2)
12. Base Models (Item 10)
13. Makefile Commands (Item 13)
14. Error Handling Patterns (Item 17)
15. State Management Patterns (Item 18)
16. Navigation Advanced Topics (Item 19)
17. Environment Variables (Item 20)

---

**Last Updated**: December 25, 2025
