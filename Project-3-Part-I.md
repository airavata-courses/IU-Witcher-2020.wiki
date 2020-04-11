# Goal

Implement a sturdy service mesh that is immune to malicious attacks, performant under varying traffic conditions, easily deployable and quick to test.

# Problem Statement

These are the current limitations and vulnerabilities in the project:

### Traffic management

All the users are currently directed to the same version of the microservices and the traffic is managed internally. Intelligent system to control the flow of traffic and the API calls between services needs to be set up.

### Testing app response to traffic

Testing the robustness of the app in heavy traffic is difficult in vanilla `kubernetes`. We need better ways to test it out.

### Security

In the vanilla Kubernetes Cluster, when we are passing the user name and password from front end to API gateway it is not encrypted. This is also applicable for user requests within the cluster. Currently, to mitigate it, we have integrated a TLS certificate to each service in the cluster. A more robust system is required for scalability.

### Monitoring and logging

A granular view of the running app is missing. We want to have graphical monitoring and logging for all the services.

### Load Balancing

The default load balancing in our app is done by Round Robin and though it works fine, it is not the perfect technique for this specific application.

# Proposed Solution

We are planning to use `Istio` as a service mesh with `Envoy proxy` over the `Kubernetes` cluster to handle the above problems. Among the prominent service mesh technologies used (`Istio, Envoy, Linkerd`), `Istio` helps us tackle all these problems most efficiently with its inbuilt features.

![Before Istio](https://collabnix.com/wp-content/uploads/2018/10/Before_Istio.png)

![After Istio](https://collabnix.com/wp-content/uploads/2018/10/after-istio.png)

Image reference: Collabnix

# Implementation plan

1. Run all the microservices with `istio sidecar` enabled

2. Deploy a [testing pod](https://github.com/istio/istio/tree/release-1.5/samples/sleep), to use for sending requests to the microservices

3. Set up different versions of microservices and create replicas

4. Configure `istio ingress gateway`

5. Create a virtual service and routing rules for traffic management

6. Setup load balancer using `envoy`

7. Use a gateway to manage inbound and outbound traffic for the mesh

8. Use Grafana Monitoring to monitor the traffic flow in the cluster. 


### Links to communications with the Apache Airavata developer list archives pointing to discussions with the developer community. 

