Filters are are the core of Zuul's functionality. They are responsible for the business logic of the application and can perform a variety of tasks.

* __Type__: most often defines the stage during the routing flow when the Filter will be applied (although it can be any custom string)
* __Async__: define if the filter is sync or async, generally meaning do you need to make an external call or just doing work on-box
* __Execution Order__: applied within the Type, defines the order of execution across multiple Filters
* __Criteria__: the conditions required in order for the Filter to be executed
* __Action__: the action to be executed if the Criteria is met

Zuul provides a framework to dynamically read, compile, and run these Filters. Filters do not communicate with each other directly - instead they share state through a RequestContext which is unique to each request.

Filters are currently written in Groovy, although Zuul supports any JVM-based language. The source code for each Filter is written to a specified set of directories on the Zuul server that are periodically polled for changes. Updated filters are read from disk, dynamically compiled into the running server, and are invoked by Zuul for each subsequent request.

## Incoming

Incoming filters get executed before the request gets proxied to the origin. This is generally where the majority of the business logic gets executed. For example: authentication, dynamic routing, rate limiting, DDoS protection, metrics.

## Endpoint

Endpoint filters are responsible for handling the request based on the execution of the incoming filters. Zuul comes with a built-in filter (`ProxyEndpoint`) for proxying requests to backend servers, so the typical use for these filters is for static endpoints. For example: health check responses, static error responses, 404 responses.

## Outgoing

## Async

## Useful Filters
