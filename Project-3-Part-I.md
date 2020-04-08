## Problem Statement
These are the current problems and vulnerability in our project:

1)Security:
In the vanilla Kubernetes Cluster there is  no security,when we are passing user name and password from front end to Api gateway it is not encrypted, also applicable to other user request within the cluster.To mitigate it we have integrate TLS certificate to each service in the cluster.

2)Load Balancing:
The default load balancing in our app is done by Round Robin and though it works fine, it is not the perfect technique for this specific application.

3) Tracing a latency problem is difficult:
In vanilla kubernetes it is difficult to find the latency problem.

## Proposed Solution

## Implementation plan

## Links to communications