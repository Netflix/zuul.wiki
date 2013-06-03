## Key Zuul Concepts

### Filters

Zuul's core user-facing functionality is provided by a series of [[Filters]], each of which defines a unique action within an HTTP request/response lifecycle.

### RequestContext

[[Filters]] do not communicate with each other directly - instead they share state through a RequestContext which is unique to each request.  The RequestContext is basically an untyped ConcurrentHashMap used to store request and response state in key-value form.
