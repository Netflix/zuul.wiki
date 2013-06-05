![zuul-physical-arch.png](http://netflix.github.io/zuul/images/zuul-physical-arch.png)

## Overview

Zuul gives us a lot of insight into our systems, in part by making use of other Netflix OSS components.  We use Hystrix to wrap calls to our origins, which allows us to shed and prioritize traffic when issues occur.  We use Ribbon for all outbound requests from Zuul, which provides detailed information into network performance and errors.  We use Turbine to aggregate fine-grained metrics in real-time so that we can quickly observe and react to problems.  We use Archaius to dynamically change properties. 

With Zuul, we can quickly change system behavior. We add new routes, assign authorization access rules, and categorize routes all by adding or modifying filters. And when unexpected conditions arise, Zuul gives us the ability to quickly intercept requests so we can explore, workaround, or fix the problem. 

The dynamic filtering capability of Zuul allows us to find and isolate problems that would normally be difficult to locate among our large volume of requests.  We can create a filter to route a specific customer or device to a separate API cluster for debugging.  We used this technique when we were tuning a new page from the website.  We were seeing performance problems, as well as unexplained errors. It was difficult to debug the issues because the problems were only happening to a small set of customers. We needed to isolate the traffic to see in real time if there was a pattern or discrepancy in these calls. We used what we call a “SurgicalDebugFilter”. This is a special “pre” filter that will route a request to an isolated cluster if the patternMatches() criteria is true.  Adding this filter to match for the new page allowed us to quickly identify and analyze the problem.  Prior to using Zuul, we were using Hadoop to query through billions of logged requests to find the several thousand requests we were interested in.  We were able to reduce the problem to a search through a relatively small log file on a few servers and observe behavior in real time.


## Stress Testing

Gauging the performance and capacity limits of our systems is important for us to predict our EC2 instance demands, tune our autoscaling policies, and keep track of general performance trends as new features are added.  We have an automated process that uses dynamic Archaius configurations within a Zuul filter to steadily increase the traffic routed to a small cluster of origin servers. As the instances receive more traffic, we measure their performance characteristics and capacity. This informs us of how many EC2 instances we will need to run at peak, whether our autoscaling policies need to be modified, and whether or not a particular build has the required performance characteristics to be pushed to production.


## Multi-Region Resiliency

Zuul is central to our multi-region ELB resiliency project that we call Isthmus. As part of Isthmus Zuul is used to bridge requests from the west coast cloud region to the east coast to help us have multi-region redundancy in our ELBs for our critical domains. Stay tuned for a tech blog post about our Isthmus initiative. 
