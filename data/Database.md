Database is one of the (local) data sources of our application. It is responsible for persisting data on the device. This is important if you plan to support offline functionality in your application.

The project is using [drift](https://drift.simonbinder.eu/) as the database.

## Creating the Database

The database file is saved in the application's cache directory. `DatabaseFactory` is responsible for opening the database when we are going read or write data.

## Creating a Data Object
A `DataObject` is a class that represents a table in the database.

See [Data Objects](data-objects) for more details.

## Creating a Local Data Source

`LocalDataSource` is an interface that defines the operations that can be done in the database. We use this interface to hide the implementation details of the database to the consumers of the data source.

```dart
abstract interface class LocalDataSource<TTable extends DataTable, TDataObject extends Insertable<TDataObject>> {
  Future<TDataObject?> get(int id);

  Future<Iterable<TDataObject>> getAll();

  Future<void> addOrUpdate(TDataObject object);

  Future<void> addOrUpdateAll(Iterable<TDataObject> objects);

  Future<void> remove(TDataObject object);

  Future<void> removeAll(Iterable<int> ids);
}
```

:bulb: **<span style="color: orange">IMPORTANT</span>**

- By default, we expose `getAll` and `deleteAll` database operations with filters. This is to avoid loading all the data in the database at once. This is important if you have a large amount of data in the database. Loading all the data without any filters may be applicable for tables that have a small or fixed  amount of data.
- Update the implementing interfaces of `LocalDataSource` if you wish to add additional filters. See the next sections below for more details.

Once you have created your data object, you can now create your local data source by extending `BaseLocalDataSource`.

```dart
@lazySingleton
class PostLocalDataSource extends BaseLocalDataSource<AppDatabase, PostDataTable, PostDataObject> {
  PostLocalDataSource(super.attachedDatabase);

  Future<PostDataObject?> getPost(int postId) async {
    final SimpleSelectStatement<PostDataTable, PostDataObject> query = select(table)
      ..where((PostDataTable t) => t.postId.equals(postId));
    final PostDataObject? post = await query.getSingleOrNull();

    return post;
  }
}
```

- `@lazySingleton` is used to register the data source as a lazy singleton.
- `BaseLocalDataSource` is a base class that implements `LocalDataSource`. It is responsible for opening the database and executing transactions.
- `PostDataTable` is the schema of the table in the database.
- `PostDataObject` is generated after running the `build_runner`. This is the class that represents the table in the database.
- It is important that we only implement `LocalDataSource<PostDataObject>` to `PostLocalDataSource`. This will hide the unnecessary implementation details of `BaseLocalDataSource` to the consumers of `PostLocalDataSource`.
