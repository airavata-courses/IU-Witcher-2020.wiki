# Problem Statement

These are the current limitations and vulnerabilities in the project:

### Traffic management

All the users are currently directed to the same version of the microservices and the traffic is managed internally. An intelligent system to control the flow of traffic and the API calls between services needs to be set up.

### Testing app response to traffic

Testing the robustness of the app in heavy traffic is difficult in vanilla `Kubernetes`. We need better ways to test it out.

### Security

In the vanilla Kubernetes Cluster, when we are passing the user name and password from front end to API gateway it is not encrypted. This is also applicable to user requests within the cluster. Currently, to mitigate it, we have integrated a TLS certificate to each service in the cluster. A more robust system is required for scalability.

### Monitoring and logging

A granular view of the running app is missing. We want to have graphical monitoring and logging for all the services.

### Load Balancing

The default load balancing in our app is done by Round Robin and though it works fine, it is not the perfect technique for this specific application.

![SideCar Mesh Design](https://dotnetvibes.files.wordpress.com/2018/07/sidecar-design-pattern.png)
[Image Reference](https://dzone.com/articles/sidecar-design-pattern-in-your-microservices-ecosy-1)

