[zuul-simple-webapp]: https://github.com/Netflix/zuul/tree/1.x/zuul-simple-webapp

[zuul-core]: https://github.com/Netflix/zuul/tree/1.x/zuul-core

[DynamicBooleanProperty]: http://netflix.github.io/archaius/archaius-core-javadoc/com/netflix/config/DynamicBooleanProperty.html

[Debug]: https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/groovy/filters/pre/Debug.groovy

[PreDecoration]: https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/groovy/filters/pre/PreDecoration.groovy

[ZuulHostRequest]: https://github.com/Netflix/zuul/blob/1.x/zuul-netflix-webapp/src/main/groovy/filters/route/ZuulHostRequest.groovy

[ZuulServlet]: https://github.com/Netflix/zuul/blob/1.x/zuul-core/src/main/java/com/netflix/zuul/http/ZuulServlet.java

[ContextLifecycleFilter]: http://github.com/Netflix/zuul/blob/1.x/zuul-core/src/main/java/com/netflix/zuul/context/ContextLifecycleFilter.java

[StartServer]: https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/java/com/netflix/zuul/StartServer.java




## Running zuul-simple-webapp

[zuul-simple-webapp][] is an example web application that shows a few simple use cases of [zuul-core][].

The best way to understand it is to load it into your environment, run it, modify it, then run it again to notice the changes.

On a Mac or unix-like environment, cd into the `zuul-simple-webapp` directory and run this command:

`../gradlew jettyRun`

After compilation you will see a message like this:

`> Building > :zuul-simple-webapp:jettyRun > Running at http://localhost:8080//`

By default zuul-simple-webapp uses [apache.org](http://apache.org) as the origin.  You can verify this by accessing [http://localhost:8080](http://localhost:8080) in a browser.


## Examining zuul-simple-webapp

In `build.gradle` we set the `zuul.filter.root` system property to `src/main/filters` in order to make it work.

[zuul-simple-webapp/src/main/groovy/filters](https://github.com/Netflix/zuul/tree/1.x/zuul-simple-webapp/src/main/groovy/filters) is a standard layout for Zuul Filters, containing __pre__, __route__, and __post__ directories for each primary Filter type, respectively.

### [web.xml](http://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/webapp/WEB-INF/web.xml) declarations

web.xml configures a few things:

* [StartServer][] as a `ServletContextListener` that initializes the app.
* [ZuulServlet][] is a servlet that matches all requests.  It performs the core Zuul Filter flow of executing __pre__, __routing__, and __post__ Filters.
* [ContextLifecycleFilter][] is a servlet filter matching all requests.  It cleans up the `RequestContext` after each request, ensuring isolation. 

```xml
<listener>
    <listener-class>com.netflix.zuul.StartServer</listener-class>
</listener>

<servlet>
    <servlet-name>Zuul</servlet-name>
    <servlet-class>com.netflix.zuul.http.ZuulServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>Zuul</servlet-name>
    <url-pattern>/*</url-pattern>
</servlet-mapping>

<filter>
    <filter-name>ContextLifecycleFilter</filter-name>
    <filter-class>com.netflix.zuul.context.ContextLifecycleFilter</filter-class>
</filter>
<filter-mapping>
    <filter-name>ContextLifecycleFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

### [StartServer][] initialization

`StartServer` first sets the `FilterLoader`'s compiler as a [GroovyCompiler](http://github.com/Netflix/zuul/blob/1.x/zuul-core/src/main/java/com/netflix/zuul/groovy/GroovyCompiler.java) instance.

```java
FilterLoader.getInstance().setCompiler(new GroovyCompiler());
```

The compiler can be set to any implementation of [DynamicCodeCompiler](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/DynamicCodeCompiler.html) that is capable of converting Files or named code snippets into Class instances.

We then initialize the `FilterFileManager` to look for Groovy files on the filesystem in the specified __pre__, __routing__, and __post__ directories every 5 seconds.

```java
final String scriptRoot = System.getProperty("zuul.filter.root");
try {
    FilterFileManager.setFilenameFilter(new GroovyFileFilter());
    FilterFileManager.init(5,
            scriptRoot + "/pre",
            scriptRoot + "/route",
            scriptRoot + "/post");
} catch (Exception e) {
    throw new RuntimeException(e);
}
```


## zuul-simple-webapp Filter Execution Flow

### 1. [Debug][] executes with type "pre" and filterOrder 1

`shouldFilter()` evaluates to __true__ since the [DynamicBooleanProperty][] `routingDebug` defaults to __true__.  If `routingDebug` was changed to default to __false__ it could be enabled by passing the HTTP parameter "d=true".

```java
boolean shouldFilter() {
    if ("true".equals(RequestContext.getCurrentContext().getRequest().getParameter(debugParameter.get()))) return true;
    return routingDebug.get();
}
```

`run()` enables Zuul route and request debugging:

```java
Object run() {
    RequestContext ctx = RequestContext.getCurrentContext()
    ctx.setDebugRouting(true)
    ctx.setDebugRequest(true)
    return null;
}
```

### 2. [PreDecoration][] executes with type "pre" and filterOrder 5

`shouldFilter()` is always __true__:

```java
boolean shouldFilter() {
    return true;
}
```

`run()` sets the origin host (via [RequestContext.setRouteHost()](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/context/RequestContext.html#setRouteHost(java.net.URL\))) and adds a Cache-Control header to pass along (via [RequestContext.addZuulRequestHeader()](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/context/RequestContext.html#addZuulRequestHeader(java.lang.String,%20java.lang.String\)))

```java
Object run() {
    RequestContext ctx = RequestContext.getCurrentContext()

    // sets origin
    ctx.setRouteHost(new URL("http://apache.org/"));

    // sets custom header to send to the origin
    ctx.addOriginRequestHeader("cache-control", "max-age=3600");
}
```

### 3. [DebugRequest](https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/groovy/filters/pre/DebugRequest.groovy) executes with type "pre" and filterOrder 10000

`shouldFilter()` evaluates to __true__ (since [Debug.debugRequest()](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/context/Debug.html#debugRequest(\)) was set to true by [DebugFilter][]:

```java
boolean shouldFilter() {
    return Debug.debugRequest()
}
```

`run()` adds request debug information via [Debug.addRequestDebug()](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/context/Debug.html#addRequestDebug(java.lang.String\))

```java
Object run() {
    HttpServletRequest req = RequestContext.currentContext.request as HttpServletRequest

    Debug.addRequestDebug("REQUEST:: " + req.getScheme() + " " + req.getRemoteAddr() + ":" + req.getRemotePort())
    Debug.addRequestDebug("REQUEST:: > " + req.getMethod() + " " + req.getRequestURI() + " " + req.getProtocol())
    
   // and so on
}
```

### 4. [javaPreFilter](http://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/java/com/netflix/zuul/StartServer.java) executes with type "pre" and filterOrder 50000

This filter doesn't do anything of value - it serves as an example of a pure Java filter that can even be registered as an anonymous inner class.


### 5. [SimpleHostRequest](https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/groovy/filters/route/SimpleHostRequest.groovy) executes with type "routing" and filterOrder 100

`shouldFilter` evaluates to __true__ since the `routeHost` was set by [PreDecorationFilter][] and `sendZuulResponse` defaults to __true__:

```java
boolean shouldFilter() {
    return RequestContext.currentContext.getRouteHost() != null && RequestContext.currentContext.sendZuulResponse()
}
```

###  6. [SendResponse](http://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/filters/postProcess/SendResponseFilter.groovy) executes with type "post" and filterOrder 1000

`shouldFilter` evaluates to __true__ since `zuulResponseHeaders`, `responseDataStream` and `responseBody` were set by [SimpleHostRequest](https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/groovy/filters/route/SimpleHostRequest.groovy).

```java
boolean shouldFilter() {
    return !RequestContext.currentContext.getZuulResponseHeaders().isEmpty() ||
            RequestContext.currentContext.getResponseDataStream() != null ||
            RequestContext.currentContext.responseBody != null
}
```

`run` copies the origin response into Zuul's response - gruesome details omitted for brevity:

```java
Object run() {
    addResponseHeaders()
    writeResponse()
}
```

###  7. [Stats](https://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/groovy/filters/post/Stats.groovy) executes with type "post" and filterOrder 2000

`shouldFilter` is hardcoded to __true__ as we always want to log the stats if they exist.

`run` logs the routing and request stats to stout:

```java
Object run() {
    dumpRoutingDebug()
    dumpRequestDebug()
}
```

### 8. [javaPostFilter](http://github.com/Netflix/zuul/blob/1.x/zuul-simple-webapp/src/main/java/com/netflix/zuul/StartServer.java#L92) executes with type "post" and filterOrder 50000

This filter doesn't do anything of value - it serves as an example of a pure Java filter that can even be registered as an anonymous inner class.