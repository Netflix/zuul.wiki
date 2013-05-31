## What is Zuul?

Zuul is an edge service built to enable dynamic routing, monitoring, resiliency and security.

Zuul sits at the edge of the Netflix cloud and routes requests to multiple Amazon Auto Scaling Groups as appropriate.  Zuul has been accepting 100% of Netflix API traffic since May of 2012, and is currently being integrated with multiple other Netflix services.


## Why did we build Zuul?

The volume and diversity of Netflix API traffic ensures that production issues arise quickly and without warning.  We needed a system that would allow us to rapidly change behavior in order to react to these situations.

The flexibility of Zuul [[Filters]] enabled us to build a lot of functionality within our edge service, such as:

* Authentication and Security - identifying authentication requirements for each resource and rejecting requests that do not satisfy them.

* Insights
* Stress Testing
* Canary Testing
* Dynamic Routing
* Load Shedding
* Security
* Static Response handling
* Multiregion Resiliency 


## Key Zuul Concepts

### Filters

Zuul's core user-facing functionality is provided by a series of [[Filters]], each of which defines a unique action within an HTTP request/response lifecycle.


### Context