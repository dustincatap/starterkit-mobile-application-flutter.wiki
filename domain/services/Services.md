Services encapsulate the business logic and orchestrate operations across different data sources. They coordinate between repositories, APIs, and other services to fulfill specific functionalities within a feature.

## Service Responsibilities

A service typically:
- Orchestrates data fetching from multiple sources (remote APIs and local databases)
- Implements caching strategies
- Handles connectivity checks before making network requests
- Transforms data between layers using mapping extensions
- Logs operations and errors
- Returns results using the `Result` pattern
- Maintains no state (should be stateless)

## Example: PostService

For example, here's a service that manages post data:

```dart
@lazySingleton
class PostService {
  final Logger _logger;
  final PostApi _postApi;
  final PostRepository _postRepository;
  final ConnectivityService _connectivityService;

  PostService(
    this._logger,
    this._postApi,
    this._postRepository,
    this._connectivityService,
  ) {
    _logger.logFor<PostService>();
  }

  Future<Result<PostEntity>> getPost(int postId) async {
    try {
      _logger.log(LogLevel.info, 'Getting post with ID: $postId');

      final bool isConnected = await _connectivityService.isConnected();

      if (isConnected) {
        final PostDataContract contract = await _postApi.getPost(postId);
        final PostDataObject dataObject = contract.toDataObject();
        await _postRepository.deletePost(dataObject.postId);
        await _postRepository.addOrUpdate(dataObject);
      }

      final PostDataObject? dataObject = await _postRepository.getPost(postId);

      if (dataObject == null) {
        return const Failure<PostEntity>(GetPostException('Post not found'));
      }

      final PostEntity entity = dataObject.toEntity();

      return Success<PostEntity>(entity);
    } catch (e, st) {
      _logger.log(LogLevel.error, 'Error getting post', e, st);
      return Failure<PostEntity>(GetPostException('Error getting post', e, st));
    }
  }
}
```

## Key Points

- **`@lazySingleton`** registers the service as a singleton in the dependency injection container
- **Connectivity check**: The service checks if the device is connected before making API calls
- **Cache-first strategy**: If online, fetch from API and update local cache; always return from local cache
- **Result pattern**: Use `Result<T>` to handle success (`Success<T>`) and failure (`Failure<T>`) scenarios
- **Error handling**: Catch exceptions, log them, and return a `Failure` with a domain-specific exception
- **Logging**: Use the `Logger` to track operations and errors for debugging
- **Mapping**: Use extension methods to convert between data contracts, data objects, and entities

## Service vs Repository vs API

- **API**: Defines network endpoints and handles HTTP requests/responses (remote data source)
- **Repository**: Directly accesses a single data source (local database)
- **Service**: Orchestrates APIs, repositories, and other services to implement business logic

The data flow is typically: View Model → Service → Repository/API → Data Source. Services coordinate between multiple data sources while repositories and APIs each handle a single data source.

Services are called by view models to perform domain operations, while repositories and APIs are called by services to access data sources.