## Problem Statement
These are the current problems and vulnerability in our project:

### Security:
In the vanilla Kubernetes Cluster, there is no security, when we are passing the user name and password from front end to Api gateway it is not encrypted, also applicable to another user request within the cluster. To mitigate it we have integrated a TLS certificate to each service in the cluster.

### Load Balancing:
The default load balancing in our app is done by Round Robin and though it works fine, it is not the perfect technique for this specific application.

### Tracing a latency problem is difficult:
In vanilla Kubernetes, it is difficult to find the latency problem. In our project, we are using RabbitMQ as message broker which sometimes takes more time to initialize. But looking from the outside we can't exactly find what is the problem, it can also be caused by a malfunctioned query.

### Replicas
Making multiple replicas of the Deployments and the Services running in the Kubernetes cluster was difficult to handle among the backend microservices. Traffic routing among different replicas could be targetted as one improvement using the service mesh.

The problems mentioned above fall into the category of Byzantine failures and using service mesh to handle this our proposed solution as explained below. But besides the problems mentioned above, configuring and operating a service mesh in itself will be another challenge for us.

## Proposed Solution
We are planning to use Istio as a service mesh with Envoy proxy over the Kubernetes cluster to handle the above problems. Among the prominent service mesh technologies used( Istios, Envoy, Linkerd ) Istios has the maximum functional traffic management features.

## Implementation plan

We are aiming to define the traffic management rules for setting the traffic redirection and Grafana Monitoring to monitor the traffic flow in the cluster. Making it resilient and fault-tolerant is another feature to be added.