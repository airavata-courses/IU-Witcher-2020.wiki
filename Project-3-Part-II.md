## FINAL PROBLEM STATEMENT

## DIFFERENCES FROM INITIAL PROBLEM STATEMENT
Among Istio, Linkerd, and Envoy we used Istio with Envoy Proxy as a service mesh. Istio having the largest userbase made it easy to get helpful resources needed to drive this project.

## PROBLEM STATEMENT DEVELOPMENT

## METHODOLOGY

## IMPLEMENTATION
The First Step we did was to install Istio in the Kubernetes Cluster and try to access the Kiali dashboard on the browser. The curl command was used in the terminal after SSHing into the cluster and it generated an HTML page stating that it was running, but we weren't able to access it on the browser. 

As per the official documentation, we did generate the key and were using the default Demo Profile. We initially tried our own YAML file but that didn't work so we tried to access the default YAML used to launch Kiali as a service. We edited the type from ClusterIP to NodePort and tried to access it on the respective port number of the floating IP. 

We were able to access it on the browser but it was showing invalid credentials while trying to sign in. We removed all the unnecessary dependencies and just installed Istio with Prometheus, Grafana, and Kiali and used the generated secret to sign in and we were able to sign in without any conflicts. Here is the link to the Kiali Service.

* [Kiali](http://149.165.171.22:30941/)

`Username - iuwitcher2020`

`Password - Password@123`

* [Prometheus](http://149.165.171.22:30535/)

After establishing a connection with Kiali we enabled auto-side car injection for any every deployment which we ran using `kubectl label namespace default istio-injection=enabled`.

Thereafter we ran Ingress Gateway along with a Virtual Service connecting it to the User Interface making all user requests limited to the User Interface and keeping it secure. Thereafter we made deployments of 2 different versions of the API Gateway which both are visible in Kiali. 

Second respective deployments of the backend microservices were built as a quicker yet faster alternative to the original services which could be used in case the traffic load reaches bottleneck. Since these faster services do limited processing making the code to quickly and they have fewer dependencies making their Dockerfiles relatively lighter and quick to run and push to the DockerHub via Jenkins instance.

Autoscaling of the deployments as per the traffic load was also enabled making the appropriate use of Deployments only when needed and optimizing resource usage. All the service files were commented thoroughly and all the redundant code was removed making the files smaller, faster, and user-friendly.

## EVALUATION

## CONCLUSION AND IMPLEMENTATION