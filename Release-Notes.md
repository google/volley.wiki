# Volley 1.0.1-SNAPSHOT (Upcoming release)

* Apache HTTP is now an optional dependency ([#2](https://github.com/google/volley/issues/2)). See [Migrating from Apache HTTP](https://github.com/google/volley/wiki/Migrating-from-Apache-HTTP) for details on how to avoid using it.
* Fix OutOfMemoryErrors and NegativeArraySizeExceptions in DiskBasedCache ([#12](https://github.com/google/volley/issues/2)).
* Support for multiple identical response headers ([#21](https://github.com/google/volley/issues/21)).
* Fix potential NullPointerException in ImageRequest/JsonRequest/StringRequest ([#64](https://github.com/google/volley/pull/64)).
* Fix soft TTL for duplicate in-flight requests ([#73](https://github.com/google/volley/pull/73)).
* Fix case-sensitive header reads from cache ([#76](https://github.com/google/volley/issues/76)).

# Volley 1.0.0

Initial release.