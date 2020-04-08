## Problem Statement
These are the current problems and vulnerability in our project:

1)Security:
In the vanilla Kubernetes Cluster there is  no security,when we are passing user name and password from front end to Api gateway it is not encrypted, also applicable to other user request within the cluster.To mitigate it we have integrate TLS certificate to each service in the cluster.

2)Load Balancing:
The default load balancing in our app is done by Round Robin and though it works fine, it is not the perfect technique for this specific application.

3)Tracing a latency problem is difficult:
In vanilla kubernetes it is difficult to find the latency problem. In our project we are using RabbitMQ as message broker which sometime take more time to initiliaze. But looking from the outside we cant exactly find what is the problem, it can also caused by a malfunctioned query.


## Proposed Solution

We are thinking of using Istio as a service mesh on kubernetes cluster to solve the above problems.





## Implementation plan

We are aiming to define the traffic management rules for setting the traffic redirection and Grafana Monitoring to monitor the traffic flow in the cluster.


## Links to communications