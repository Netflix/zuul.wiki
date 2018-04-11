## Service Discovery

Zuul is built to work seamlessly with [Eureka](https://github.com/Netflix/eureka) but can also be configured to work with static server lists or a discovery service of your choice. 

The standard approach with a Eureka server would look like this:
```properties
### Load balancing backends with Eureka

eureka.shouldUseDns=true
eureka.eurekaServer.context=discovery/v2
eureka.eurekaServer.domainName=discovery${environment}.netflix.net
eureka.eurekaServer.gzipContent=true

eureka.serviceUrl.default=http://${region}.${eureka.eurekaServer.domainName}:7001/${eureka.eurekaServer.context}

api.ribbon.NIWSServerListClassName=com.netflix.niws.loadbalancer.DiscoveryEnabledNIWSServerList
api.ribbon.DeploymentContextBasedVipAddresses=api-test.netflix.net:7001
```
In this configuration you have to specify your Eureka context and location. Given that, Zuul will automatically select the server list from Eureka with the given VIP for the `api` [Ribbon](https://github.com/Netflix/ribbon) client. You can find more info about Ribbon configuration [here](https://github.com/Netflix/ribbon/wiki/Working-with-load-balancers). 

To configure Zuul with a static server list or a different discovery provider, you'll have to keep the the `listOfServers` property up to date:
```properties
### Load balancing backends without Eureka

eureka.shouldFetchRegistry=false

api.ribbon.listOfServers=100.66.23.88:7001,100.65.155.22:7001
api.ribbon.client.NIWSServerListClassName=com.netflix.loadbalancer.ConfigurationBasedServerList
api.ribbon.DeploymentContextBasedVipAddresses=api-test.netflix.net:7001
```
Notice in this configuration the server list class name is `ConfigurationBasedServerList` instead of `DiscoveryEnabledNIWSServerList`.

## Load Balancing

## Connection Pooling

## Retries

## Request Passport

## HTTP/2

## Mutual TLS

## Proxy Protocol

## GZip Filter