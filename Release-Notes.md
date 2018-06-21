# Volley 1.1.1 (upcoming)

* Fix incorrect tag in MarkerLog when Request#finish is called from a background thread ([#115](https://github.com/google/volley/issues/115)).
* Additional fixes for IllegalArgumentExceptions and OutOfMemoryErrors in DiskBasedCache#readHeaderList  ([#127](https://github.com/google/volley/issues/127)).
* Exclude time spent waiting for an item on the request queue when measuring network time in NetworkDispatcher ([#140](https://github.com/google/volley/pull/140)).
* Prevent spurious wakeups from prematurely finishing a RequestFuture ([#162](https://github.com/google/volley/pull/162)).
* Fix StrictMode errors when using HurlStack ([#138](https://github.com/google/volley/issues/138)).
* Improve error messaging and fail more loudly when making unsafe concurrent calls to ImageLoader ([#132](https://github.com/google/volley/issues/132)).
* Add `@Nullable` annotations to nullable parameters ([#185](https://github.com/google/volley/pull/185)).
* Prevent cache collisions between requests using the same URI but different methods ([#154](https://github.com/google/volley/issues/154)).
* Prevent duplicated/conflicting HTTP headers when using HurlStack ([#193](https://github.com/google/volley/pull/193)).
* Flesh out RetryPolicy's documentation ([#80](https://github.com/google/volley/issues/80)).
* Re-raise interrupt flag when quitting dispatcher threads ([#60](https://github.com/google/volley/issues/60)).
* Improve error message when a null key/value is returned by getParams or getPostParams ([#201](https://github.com/google/volley/issues/201)).

# Volley 1.1.0

* Apache HTTP is now an optional dependency ([#2](https://github.com/google/volley/issues/2)). See [Migrating from Apache HTTP](https://github.com/google/volley/wiki/Migrating-from-Apache-HTTP) for details on how to avoid using it.
* Fix OutOfMemoryErrors and NegativeArraySizeExceptions in DiskBasedCache ([#12](https://github.com/google/volley/issues/2)).
* Fix memory leak in Request#mErrorListener ([#15](https://github.com/google/volley/issues/15)).
* Support for multiple identical response headers ([#21](https://github.com/google/volley/issues/21)).
* Fix potential NullPointerException in ImageRequest/JsonRequest/StringRequest ([#64](https://github.com/google/volley/pull/64)).
* Fix soft TTL for duplicate in-flight requests ([#73](https://github.com/google/volley/pull/73)).
* Fix case-sensitive header reads from cache ([#76](https://github.com/google/volley/issues/76)).
* Fix memory leak of last finished request in CacheDispatcher/NetworkDispatcher ([#114](https://github.com/google/volley/issues/114)).

# Volley 1.0.0

Initial release.