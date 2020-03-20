A separate instance on the jetstream was built for the purpose of using Jenkins. All the steps of building the instance were the same as for generating the cluster instances and generating its floating IP. It wasn't supposed to be added to the cluster so some lesser steps.

Java, its dependencies and its compiler were installed over which Jenkins was installed. After going through all the steps of hosting Jenkins on an instance it was accessible on the following address.
* `http://149.165.171.128:8080/`

Separate jobs were built for each of the microservices which were hooked to the particular branch for that microservice of the repository on Github. DockerHub has as an auto-build option which automatically builds an image if there is any change in the respective Github repository branch it is linked too. So need of building an image on Jenkins and pushing it on Dockerhub isn't always necessary.

The Jenkins job was built which erased all the extra memory is used on the instance whenever it ran and made sure that repetitive model calling didn't use too much space of the finite-sized instance. The job deletes the respective pod of the service it wants to rerun and then reruns its YAML in the cluster and finishes. It makes sure of the key validation available in each of the dockerized branch and uses that to ssh into the instance and run all the necessary commands.