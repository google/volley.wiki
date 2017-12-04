# Volley 1.1.1 (upcoming)

* Fix incorrect tag in MarkerLog when Request#finish is called from a background thread ([#115](https://github.com/google/volley/issues/115)).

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