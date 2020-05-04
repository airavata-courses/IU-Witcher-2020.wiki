## FINAL PROBLEM STATEMENT

Implement a sturdy service mesh that is immune to malicious attacks, performant under varying traffic conditions, easily deployable, and quick to test. Use all the built-in istio tools to build do appropriate traffic monitoring and setting up destination and routing rules for the same.

[Previous problems in the project](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Problem-statement-Detail)


## PROBLEM STATEMENT DEVELOPMENT

Github Issue:

[Routing rules in istio](https://github.com/airavata-courses/IU-Witcher-2020/issues/122)

[Testing kiali dashboard](https://github.com/airavata-courses/IU-Witcher-2020/issues/117)

[Running Kiali ](https://github.com/airavata-courses/IU-Witcher-2020/issues/121)

[Istion ingress gateway]( https://github.com/airavata-courses/IU-Witcher-2020/issues/120)

Slack discussion regarding running kiali and other istio services on Jetstream.
https://app.slack.com/client/T0VST4W8P/CTCMXESTB

## METHODOLOGY
We used the features provided by istio to address our problems of traffic management, security, logging transactions. Kiali helped in checking up any and every update to the istio mesh and helped in debugging.

## IMPLEMENTATION

We created separate versions of microservices one with fewer features (less network overhead) and one with detailed features.

[UI version 2](https://github.com/airavata-courses/IU-Witcher-2020/commit/9f6c7fc2c036acb8301f7ce5e4e20f4054d28244)

[Api gateway v2](https://github.com/airavata-courses/IU-Witcher-2020/commits/dockerized_api_gateway_v2)

### KIALI

The First Step we did was to install Istio in the Kubernetes Cluster and try to access the Kiali dashboard on the browser. The curl command was used in the terminal after SSHing into the cluster and it generated an HTML page stating that it was running, but we weren't able to access it on the browser. 

As per the official documentation, we did generate the key and were using the default Demo Profile. We initially tried our own YAML file but that didn't work so we tried to access the default YAML used to launch Kiali as a service. We edited the type from ClusterIP to NodePort and tried to access it on the respective port number of the floating IP. 

We were able to access it on the browser but it was showing invalid credentials while trying to sign in. We removed all the unnecessary dependencies and just installed Istio with Prometheus, Grafana, and Kiali and used the generated secret to sign in and we were able to sign in without any conflicts. Here is the link to the Kiali Service.

* [Kiali](http://149.165.171.22:30941/)

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_4.png)

`Username - iuwitcher2020`

`Password - Password@123`

### GATEWAY

We developed an Ingress Gateway along with a Virtual Service connecting it to the User Interface making all user requests limited to the User Interface and keeping it secure. 

### SIDECAR-INJECTION

After establishing a connection with Kiali we enabled auto-side car injection for any every deployment which we ran using `kubectl label namespace default istio-injection=enabled`.

### MULTIPLE VERSIONS

Thereafter we made deployments of 2 different versions of the API Gateway as well the User Interface which both are visible in Kiali. 

Second respective deployments of the backend microservices were built as a quicker yet faster alternative to the original services which could be used in case the traffic load reaches bottleneck. Since these faster services do limited processing making the code to quickly and they have fewer dependencies making their Dockerfiles relatively lighter and quick to run and push to the DockerHub via Jenkins instance.

### TRAFFIC MONITORING

Traffic monitoring weighted average was given to the Multiple versions of API Gateway and the User Interface which can be seen in the Kiali.

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_5.png)

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_6.png)

## DESTINATION RULES
Destination rules were set up for the virtual services which can be accessed in Kiali. Besides, [router rules](https://github.com/airavata-courses/IU-Witcher-2020/blob/istio_service/istio_service/rules_config.yaml) were made for the user-interface to add on delay and to see testing for various kinds of error and adding features such as retrying multiple requests in case one of them gets lost in the queues. Autoscaling of the deployments as per the traffic load was also enabled making the appropriate use of Deployments only when needed and optimizing resource usage. All the service files were commented thoroughly and all the redundant code was removed making the files smaller, faster, and user-friendly.

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/All.png)

* [Prometheus](http://149.165.171.22:30535/)

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Prometheus.png)

## EVALUATION

We used Postman and Jmeter to test individual services and manually tried different types of devices to access the website. The functionality of the services can be seen in Kiali.

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_0.png)

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_1.png)

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_2.png)

![alt text](https://github.com/airavata-courses/IU-Witcher-2020/blob/keys/Kiali_3.png)

## CONCLUSION AND OUTCOMES
Based on the results shown from Kiali our services usually function and error handling has been added to the services to a fair extent but there's a threshold up till which our services can handle the load. The sidecar injection was established and was visible in Kiali. The destination rules and the virtual services performed were functioning correctly again as shown and the connection through the Gateway is also clear in the graph.

## FUTURE SCOPE

Besides these frontend services having a deployment as well service, the three backends microservices Data Retrieval, Model Execution, and Post Processing also had 2 versions implemented as can be seen in there branches. Since RabbitMQ has a queue messaging service making 2 deployments of the same service won't make any sense since both the services will be receiving in the same queue. If both were implemented in different queues than all the 3 services will be inter-dependent since the queue for Model Execution version 1 and 2 will receive only from respective versions queue specifically. Again if both will be receiving from both the queue it won't make any sense of 2 different services receiving in different queues. Therefore this second set of versions services implemented which are version independent in the sense that the Post Processing of Version v1 can receive from Model Execution of version v2 and so on. The second set of version services have a response time of less than 1/2 second for all the 3 services combined whereas for version v1 its a little more than 3 seconds. So, these services can be used as an alternative when traffic load is too high for version 1 to handle. 

The routing rules have a scope of being added as well and so does the quicker yet less processing versions of backend services. Utilizing the full extent of the Prometheus service for logging of pods is one more stretch goal.

## Team Member Contribution

Sanyam Rajpal --40 %

ISSUES
*  Kiali

   [Issue 116](https://github.com/airavata-courses/IU-Witcher-2020/issues/116)

   [Issue 117](https://github.com/airavata-courses/IU-Witcher-2020/issues/117)

   [Issue 118](https://github.com/airavata-courses/IU-Witcher-2020/issues/118)

   [Issue 119](https://github.com/airavata-courses/IU-Witcher-2020/issues/119)

   [Issue 121](https://github.com/airavata-courses/IU-Witcher-2020/issues/121)

*  Gateway

   [Issue 120](https://github.com/airavata-courses/IU-Witcher-2020/issues/120)

   [Gateway File](https://github.com/airavata-courses/IU-Witcher-2020/blob/istio_service/istio_service/ui_istioingress.yaml)

*  Virtual Service

   [Issue 126](https://github.com/airavata-courses/IU-Witcher-2020/issues/126)

   [API Virtual Service File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/istio_service/api_virtual_service.yaml)

   [UI Virtual Service File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/istio_service/ui_virtual_service.yaml)

* Multiple Versions

   [Issue 122](https://github.com/airavata-courses/IU-Witcher-2020/issues/122)

   [UI version 2 Deployment File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/ui/ui_config_2.yaml)

   [API Version 2 Deployment File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/api_gateway/api_gateway_config.yaml)

* Sidecar Injection

   [Issue 125](https://github.com/airavata-courses/IU-Witcher-2020/issues/125)

* Traffic Monitoring

   [Issue 124](https://github.com/airavata-courses/IU-Witcher-2020/issues/124)

   [UI Traffic Monitoring File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/istio_service/ui_virtual_service.yaml)

   [API Traffic Monitoring File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/istio_service/api_virtual_service.yaml)
* Prometheus & Rules

   [Issue 122](https://github.com/airavata-courses/IU-Witcher-2020/issues/122)

   [Rules File](https://github.com/airavata-courses/IU-Witcher-2020/blob/kubernetes_config/istio_service/rules_config.yaml)

Vishal  Patel (Git username: VishalUzumaki, IU : vijpatel)  -- 35% 

Developed different versions of microservices (lighter versions of microservice)
 
[UI version 2](https://github.com/airavata-courses/IU-Witcher-2020/commit/9f6c7fc2c036acb8301f7ce5e4e20f4054d28244)

[Api gateway v2](https://github.com/airavata-courses/IU-Witcher-2020/commits/dockerized_api_gateway_v2)

Testing of Istio on Local machine

[Istio on local machine](https://github.com/airavata-courses/IU-Witcher-2020/issues/116)

[Kiali dashboard](https://github.com/airavata-courses/IU-Witcher-2020/issues/117)

[Implement Istio ingress gateway](https://github.com/airavata-courses/IU-Witcher-2020/issues/120)

[Istio config files for UI, IngressGateway and Virtual Service](https://github.com/airavata-courses/IU-Witcher-2020/commits/istio_service)

Akshay Gupta (github@akshaygpt)

- [Created guidelines for bootstrapping project 3 Istio implementation](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Project-3-Part-I)

- Fixed issues for microservices not working with Kubernetes in latest versions

- [Mongo db](https://github.com/airavata-courses/IU-Witcher-2020/commit/c556952adf8cb9d82efeadfe0818460a3170dd03)

- Node server - session management
  - [Creating new yaml](https://github.com/airavata-courses/IU-Witcher-2020/commit/3fbfa4d55c0d9306e88446406aac283def55fdf9)
  - [Fixing routes](https://github.com/airavata-courses/IU-Witcher-2020/commit/cc49f498135e8edb0e81c6e451379cb1b1dc1dee)
  - [Making service synchronous](https://github.com/airavata-courses/IU-Witcher-2020/commit/c556952adf8cb9d82efeadfe0818460a3170dd03)

- Updated the documentation for the implemented features (Wiki)

- [Kubernetes service and deployment setup bug fixes](https://github.com/airavata-courses/IU-Witcher-2020/commits/kubernetes_config)

***
