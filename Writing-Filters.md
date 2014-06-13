## Filter Basics

### Filter Interface

Filters must extend [ZuulFilter](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/ZuulFilter.html) and implement the following methods:

```java
String filterType();

int filterOrder();

boolean shouldFilter();

Object run();
```

### To Run, or Maybe Not

The method [shouldFilter\(\)](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/IZuulFilter.html#shouldFilter\(\)) returns a `boolean` indicating if the Filter should run or not.


### Ordering

The method [filterOrder\(\)](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/ZuulFilter.html#filterOrder\(\)) returns an `int` describing the order that the Filter should run in relative to others.


### Filter Types

A Filter's type is a String which can be any value that you desire.  There are 2 uses for this:

1. Zuul's primary request lifecycle consists of "pre", "routing", and "post" phases, in that order.  All filters with these types are run for every request.

1. Filters of any type can be explicitly run using the method [GroovyProcessor.runFilters\(String type\)](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/FilterProcessor.html#runFilters\(java.lang.String\)).

### Filter Coordination

Filters have no direct way of accessing each other.  They can share state using [RequestContext](http://netflix.github.io/zuul/javadoc/zuul-core/com/netflix/zuul/context/RequestContext.html) which is a Map-like structure with some explicit accessor methods for data considered primitive to Zuul.


## Special Filter Extensions

### StaticResponseFilter

[StaticResponseFilter](http://github.com/Netflix/zuul/blob/master/zuul-core/src/main/groovy/com/netflix/zuul/filters/StaticResponseFilter.groovy) allows the generation of responses from Zuul itself, instead of forwarding the request to an origin.

### SurgicalDebugFilter

[SurgicalDebugFilter](http://github.com/Netflix/zuul/blob/master/zuul-core/src/main/groovy/com/netflix/zuul/filters/SurgicalDebugFilter.groovy) allows specific requests to be routed to a separate debug cluster or host.