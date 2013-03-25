## Overview

## Filter Interface

Filters must extend **com.netflix.zuul.groovy.ProxyFilter** and implement the following methods:

```java
String filterType();

int filterOrder();

boolean shouldFilter();

Object run();
```

## Filter Types



## Ordering


## To Run, or Maybe Not


## Filter Coordination


## Special Filter Extensions
