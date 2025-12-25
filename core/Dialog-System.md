The dialog system provides a simple and consistent way to show alerts, confirmations, and text input dialogs throughout the application. It's built on top of the navigation system using [auto_route](https://pub.dev/packages/auto_route) for routing and the MVVM pattern for dialog logic.

## Core Components

### DialogService

`DialogService` is the main entry point for showing dialogs. It provides three methods:

```dart
@lazySingleton
class DialogService {
  final NavigationService _navigationService;

  DialogService(this._navigationService);

  Future<void> alert({
    required String message,
    String? title,
    String? primaryText,
    String? secondaryText,
  }) async { ... }

  Future<DialogAction> confirm({
    required String message,
    String? title,
    String? primaryText,
    String? secondaryText,
  }) async { ... }

  Future<String?> textInput({
    required String message,
    String? title,
    String? primaryText,
    String? secondaryText,
  }) async { ... }
}
```

### DialogAction

`DialogAction` enum represents the result of dialog interactions:

```dart
enum DialogAction { primary, secondary, cancelled }
```

- `primary` - User clicked the primary button (e.g., "OK", "Confirm")
- `secondary` - User clicked the secondary button (e.g., "Cancel", "No")
- `cancelled` - Dialog was dismissed without clicking any button

## Using DialogService

### Basic Alert Dialog

Shows a simple alert with a message. Returns when the user dismisses the dialog.

```dart
class ExampleViewModel {
  final DialogService _dialogService;

  ExampleViewModel(this._dialogService);

  Future<void> showAlert() async {
    await _dialogService.alert(
      message: 'Operation completed successfully',
      title: 'Success',
      primaryText: 'OK',
    );
    
    // Code here runs after the dialog is dismissed
  }
}
```

### Confirmation Dialog

Shows a dialog with two buttons and returns the user's choice.

```dart
class ExampleViewModel {
  final DialogService _dialogService;

  ExampleViewModel(this._dialogService);

  Future<void> deleteItem() async {
    final DialogAction action = await _dialogService.confirm(
      message: 'Are you sure you want to delete this item?',
      title: 'Confirm Delete',
      primaryText: 'Delete',
      secondaryText: 'Cancel',
    );

    if (action == DialogAction.primary) {
      // User confirmed - proceed with deletion
    } else {
      // User cancelled or dismissed
    }
  }
}
```

The `confirm` method returns `DialogAction.cancelled` if the user dismisses the dialog without clicking any button. If `secondaryText` is not provided, it defaults to the localized "Cancel" text.

### Text Input Dialog

Shows a dialog with a text input field and returns the entered text.

```dart
class ExampleViewModel {
  final DialogService _dialogService;

  ExampleViewModel(this._dialogService);

  Future<void> renameItem() async {
    final String? newName = await _dialogService.textInput(
      message: 'Enter a new name for this item',
      title: 'Rename',
      primaryText: 'Save',
      secondaryText: 'Cancel',
    );

    if (newName != null && newName.isNotEmpty) {
      // User entered text and clicked Save
    } else {
      // User cancelled or entered empty text
    }
  }
}
```

Returns `null` if the user clicks the secondary button or dismisses the dialog.

## Dialog Architecture

### Dialog Routes

Dialogs are registered as routes using `CustomDialogRoute` in [navigation_router.dart](../starterkit_app/lib/core/presentation/navigation/navigation_router.dart):

```dart
@override
List<AutoRoute> get routes {
  return <AutoRoute>[
    CustomDialogRoute(page: AlertDialogViewRoute.page, path: '/dialogs/alert'),
    CustomDialogRoute(page: TextInputDialogViewRoute.page, path: '/dialogs/text-input'),
    // ... other routes
  ];
}
```

Dialog parameters (message, title, primaryText, secondaryText) are passed as query parameters through the route.

### BaseDialogView

All dialog views extend `BaseDialogView<T>`, which provides the common dialog UI structure:

```dart
abstract class BaseDialogView<T extends BaseDialogViewModel> extends StatelessWidget {
  final String? _message;
  final String? _title;
  final String? _primaryText;
  final String? _secondaryText;

  @override
  Widget build(BuildContext context) {
    return AutoViewModelBuilder<T>(
      builder: (BuildContext context, T viewModel) {
        final Widget? content = buildContent(context, viewModel);

        return AlertDialog(
          title: _title == null ? null : Text(_title),
          content: Column(
            children: <Widget>[
              Text(_message ?? ''),
              if (content != null) Flexible(child: content),
            ],
          ),
          actions: <Widget>[
            if (_secondaryText != null)
              TextButton(
                onPressed: viewModel.onSecondaryButtonPressed,
                child: Text(_secondaryText),
              ),
            TextButton(
              onPressed: viewModel.onPrimaryButtonPressed,
              child: Text(_primaryText ?? context.il8n.generalOk),
            ),
          ],
        );
      },
    );
  }

  Widget? buildContent(BuildContext context, T viewModel) => null;
}
```

Dialog views can override `buildContent()` to add custom UI between the message and buttons.

### BaseDialogViewModel

All dialog view models extend `BaseDialogViewModel`, which handles button interactions:

```dart
abstract base class BaseDialogViewModel {
  @protected
  final NavigationService navigationService;

  BaseDialogViewModel(this.navigationService);

  Future<void> onPrimaryButtonPressed() async {
    await navigationService.pop(DialogAction.primary);
  }

  Future<void> onSecondaryButtonPressed() async {
    await navigationService.pop(DialogAction.secondary);
  }
}
```

View models can override these methods to customize the result. For example, `TextInputDialogViewModel` returns the entered text instead of `DialogAction.primary`:

```dart
@injectable
final class TextInputDialogViewModel extends BaseDialogViewModel {
  String text = '';

  TextInputDialogViewModel(super.navigationService);

  @override
  Future<void> onPrimaryButtonPressed() async {
    await navigationService.pop(text);
  }

  @override
  Future<void> onSecondaryButtonPressed() async {
    await navigationService.pop<Object>(null);
  }
}
```

## Creating Custom Dialogs

To create a custom dialog:

1. **Create the View Model** extending `BaseDialogViewModel`:

```dart
@injectable
final class CustomDialogViewModel extends BaseDialogViewModel {
  CustomDialogViewModel(super.navigationService);

  // Add custom properties and methods
  int selectedOption = 0;

  @override
  Future<void> onPrimaryButtonPressed() async {
    // Return custom result
    await navigationService.pop(selectedOption);
  }
}
```

2. **Create the View** extending `BaseDialogView<T>`:

```dart
@RoutePage()
class CustomDialogView extends BaseDialogView<CustomDialogViewModel> {
  const CustomDialogView({
    @QueryParam('message') super.message,
    @QueryParam('title') super.title,
    @QueryParam('primaryText') super.primaryText,
    @QueryParam('secondaryText') super.secondaryText,
  }) : super(key: const Key(CustomDialogViewRoute.name));

  @override
  Widget? buildContent(BuildContext context, CustomDialogViewModel viewModel) {
    // Add custom UI between message and buttons
    return Column(
      children: <Widget>[
        RadioListTile(
          title: const Text('Option 1'),
          value: 0,
          groupValue: viewModel.selectedOption,
          onChanged: (int? value) => viewModel.selectedOption = value ?? 0,
        ),
        RadioListTile(
          title: const Text('Option 2'),
          value: 1,
          groupValue: viewModel.selectedOption,
          onChanged: (int? value) => viewModel.selectedOption = value ?? 0,
        ),
      ],
    );
  }
}
```

3. **Register the Route** in [navigation_router.dart](../starterkit_app/lib/core/presentation/navigation/navigation_router.dart):

```dart
@override
List<AutoRoute> get routes {
  return <AutoRoute>[
    CustomDialogRoute(page: CustomDialogViewRoute.page, path: '/dialogs/custom'),
    // ... other routes
  ];
}
```

4. **Add Method to DialogService** (optional):

```dart
Future<int?> customDialog({
  required String message,
  String? title,
  String? primaryText,
  String? secondaryText,
}) async {
  final int? result = await _navigationService.push<int>(
    CustomDialogViewRoute(
      message: message,
      title: title,
      primaryText: primaryText,
      secondaryText: secondaryText,
    ),
  );

  return result;
}
```

5. **Run Code Generation**:

```bash
dart run build_runner build --delete-conflicting-outputs
```

This generates the necessary route files in [navigation_router.gr.dart](../starterkit_app/lib/core/presentation/navigation/navigation_router.gr.dart).

## Best Practices

### Message and Title

- Use `message` for the main content - it's always displayed
- Use `title` for the dialog heading - it's optional
- Keep messages concise and actionable
- Use `Il8n` for localized text:

```dart
await _dialogService.confirm(
  message: context.il8n.deleteConfirmationMessage,
  title: context.il8n.deleteConfirmationTitle,
  primaryText: context.il8n.delete,
  secondaryText: context.il8n.generalCancel,
);
```

### Button Text

- `primaryText` defaults to "OK" if not provided
- `secondaryText` defaults to "Cancel" for `confirm()` and `textInput()` methods
- Make button text action-oriented ("Delete", "Save") rather than generic ("Yes", "No")
- Primary button should be on the right (handled automatically)

### Error Handling

Dialogs are part of the UI layer and should not throw exceptions. Handle errors before showing dialogs:

```dart
Future<void> performOperation() async {
  try {
    await _repository.deleteItem();
    await _dialogService.alert(
      message: 'Item deleted successfully',
    );
  } catch (e) {
    await _dialogService.alert(
      message: 'Failed to delete item: ${e.toString()}',
      title: 'Error',
    );
  }
}
```

### Dependency Injection

`DialogService` is automatically registered as a lazy singleton through `@lazySingleton` annotation. Inject it in view models:

```dart
@injectable
class MyViewModel {
  final DialogService _dialogService;

  MyViewModel(this._dialogService);
}
```

### Testing

Mock `DialogService` in tests:

```dart
final MockDialogService mockDialogService = MockDialogService();

when(mockDialogService.confirm(
  message: anyNamed('message'),
  title: anyNamed('title'),
  primaryText: anyNamed('primaryText'),
  secondaryText: anyNamed('secondaryText'),
)).thenAnswer((_) async => DialogAction.primary);

final MyViewModel viewModel = MyViewModel(mockDialogService);
await viewModel.deleteItem();

verify(mockDialogService.confirm(
  message: 'Are you sure?',
  title: 'Confirm Delete',
  primaryText: 'Delete',
  secondaryText: 'Cancel',
)).called(1);
```

## Related Documentation

- [Navigation](Navigation.md) - Dialog routing through NavigationService
- [State Management](../presentation/State-Management.md) - View model pattern
- [Localization](../Localization.md) - Localizing dialog text
- [Dependency Injection](Dependency-Injection.md) - Injecting DialogService
