## Key Zuul Concepts

### Filters

Zuul's core user-facing functionality is provided by a series of [[Filters]], each of which defines a unique action within an HTTP request/response lifecycle.

Filters are currently written in Groovy, although Zuul supports any JVM-based language. The source code for each Filter is written to a specified set of directories on the Zuul server that are periodically polled for changes. Updated filters are read from disk, dynamically compiled into the running server, and are invoked by Zuul for each subsequent request.


### RequestContext

[[Filters]] do not communicate with each other directly - instead they share state through a RequestContext which is unique to each request.  The RequestContext is basically an untyped ConcurrentHashMap used to store request and response state in key-value form.

