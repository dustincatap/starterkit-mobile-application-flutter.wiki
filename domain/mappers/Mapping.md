Mapping is the process of converting objects from one type to another. This is useful when converting data between layers (e.g., from data contracts to entities, or from data objects to entities).

The project uses **extension methods** to provide mapping functionality directly on model classes. This approach is simpler and more maintainable than creating separate mapper classes.

## Extension Methods for Mapping

Extension methods are defined on the model classes themselves to provide convenient conversion methods.

### Example: Mapping from PostDataContract to PostDataObject

```dart
extension PostDataContractExtension on PostDataContract {
  PostDataObject toDataObject() {
    return PostDataObject(
      id: const Uuid().v4(),
      postId: id,
      userId: userId,
      title: title,
      body: body,
    );
  }
}
```

Usage:
```dart
final PostDataContract contract = await postApi.getPost(1);
final PostDataObject dataObject = contract.toDataObject();
```

### Example: Mapping from PostDataObject to PostEntity

```dart
extension PostDataObjectX on PostDataObject {
  PostEntity toEntity() {
    return PostEntity(
      userId: userId,
      id: postId,
      title: title,
      body: body,
    );
  }
}
```

Usage:
```dart
final PostDataObject? dataObject = await postRepository.getPost(1);
final PostEntity entity = dataObject?.toEntity() ?? PostEntity.empty;
```

## Mapping Collections

You can easily map collections using Dart's `map` method combined with extension methods:

```dart
final List<PostDataContract> contracts = await postApi.getPosts();
final List<PostDataObject> dataObjects = contracts.map((c) => c.toDataObject()).toList();

final List<PostDataObject> dataObjects = await postRepository.getAll();
final Iterable<PostEntity> entities = dataObjects.map((d) => d.toEntity());
```

## Benefits of Extension Methods

- **Simplicity**: No need for separate mapper classes or dependency injection
- **Discoverability**: Mapping methods are available directly on the object via IDE autocomplete
- **Type Safety**: Compile-time type checking ensures correct mappings
- **Maintainability**: Mapping logic lives alongside the model definition
- **No Boilerplate**: No need for abstract interfaces or implementations

:bulb: **<span style="color: green">TIP</span>**

- Define extension methods in the same file as the source model class
- Use descriptive method names like `toEntity()`, `toDataObject()`, or `toContract()`
- For bidirectional mappings, create extensions on both types