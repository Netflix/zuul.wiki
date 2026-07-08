Filters are the core of Zuul's functionality. They are responsible for the business logic of the application and can perform a variety of tasks.

* __Type__: most often defines the stage during the routing flow when the Filter will be applied (although it can be any custom string)
* __Async__: define if the filter is sync or async, generally meaning do you need to make an external call or just doing work on-box
* __Execution Order__: applied within the Type, defines the order of execution across multiple Filters
* __Criteria__: the conditions required in order for the Filter to be executed
* __Action__: the action to be executed if the Criteria is met

Zuul provides a framework to run these Filters. Filters do not communicate with each other directly - instead they share state through a `SessionContext` which is unique to each request.

Filters are written in Java (or any JVM-based language) and compiled into the application. Dynamic loading of Groovy filters from disk was removed in Zuul 3 - see the [[Upgrade Guide 3.0]].

## Incoming

Incoming filters get executed before the request gets proxied to the origin. This is generally where the majority of the business logic gets executed. For example: authentication, dynamic routing, rate limiting, DDoS protection, metrics.

## Endpoint

Endpoint filters are responsible for handling the request based on the execution of the incoming filters. Zuul comes with a built-in filter (`ProxyEndpoint`) for proxying requests to backend servers, so the typical use for these filters is for static endpoints. For example: health check responses, static error responses, 404 responses.

## Outgoing

Outgoing filters handle actions after receiving a response from the backend. Typically they're used more for shaping the response and adding metrics than any heavy lifting. For example: storing statistics, adding/stripping standard headers, sending events to real-time streams, gziping responses.

## Async

Filters can be executed either synchronously or asynchronously. If your filter isn't doing a lot of work and is not blocking or going off-box, you can safely use a sync filter by extending `HttpInboundSyncFilter` or `HttpOutboundSyncFilter`.

However, in some cases you need to get some data from another service or a cache, or perhaps do some heavy computations. In these cases, you should not block the Netty threads and should use an async filter that returns a `CompletableFuture` wrapping the response. For these filters you would extend the `HttpInboundFilter` or `HttpOutboundFilter` and override `applyAsync`.

In Zuul 3 and earlier, async filters returned an RxJava `Observable`. Zuul 4 replaced this with `CompletableFuture` - see the [[Upgrade Guide 4.0]] for how to migrate an existing filter.

Example of a sync filter: [Routes](https://github.com/Netflix/zuul/blob/master/zuul-sample/src/main/java/com/netflix/zuul/sample/filters/inbound/Routes.java)

Example of an async filter: [SampleServiceFilter](https://github.com/Netflix/zuul/blob/master/zuul-sample/src/main/java/com/netflix/zuul/sample/filters/inbound/SampleServiceFilter.java)

## Extracting Body Content

By default Zuul doesn't buffer body content, meaning it streams the received headers to the origin before the body has been received. This streaming behavior is very efficient and desirable, as long as your filter logic depends on header data. However, if you want to extract the request or response body in your inbound or outbound filter, you will need to explicitly tell Zuul to buffer the body. You can do this by overriding the `needsBodyBuffered()` method in your filter:

```java
    @Override
    boolean needsBodyBuffered(HttpResponseMessage input) {
        return true;
    }
``` 

## Useful Filters

Zuul comes with some useful filters built and examples of other in the [sample app](https://github.com/Netflix/zuul/tree/master/zuul-sample).

### Sample Filters
* [Healthcheck](https://github.com/Netflix/zuul/blob/master/zuul-sample/src/main/java/com/netflix/zuul/sample/filters/endpoint/Healthcheck.java) - simple static endpoint filter that returns 200, if everything is bootstrapped correctly
* [ZuulResponseFilter](https://github.com/Netflix/zuul/blob/master/zuul-sample/src/main/java/com/netflix/zuul/sample/filters/outbound/ZuulResponseFilter.java) - add informational headers to provide extra details on routing, request execution, status and error cause

### Core Filters
* [GZipResponseFilter](https://github.com/Netflix/zuul/blob/master/zuul-core/src/main/java/com/netflix/zuul/filters/common/GZipResponseFilter.java) - can be enabled to gzip outbound responses
