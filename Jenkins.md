A separate instance of Ubuntu on the jetstream was built for the purpose of using Jenkins. All the steps of building the instance were the same as for generating the cluster instances and generating its floating IP. It wasn't supposed to be added to the cluster so some lesser steps.

Java and its dependencies were installed required by Jenkins. After going through all the steps of hosting Jenkins on an instance it was accessible on the following address.
* `http://149.165.171.128:8080/`
Credentials: username: admin password: admin

Separate jobs were built for each of the microservices which were hooked to the particular branch for that microservice of the repository on Github.

Earlier we used AutoBuild feature of docker hub to build images on each git push. And to notify kubernetes we used  [Cloudbees Plugin](https://docs.cloudbees.com/docs/cloudbees-core/latest/cloud-secure-guide/example-configurations),
hence on each git push a new image was build on dockerhub and on each successful build jenkins was notified via a webhook and ssh to kubernetes and deploy new build.

Afterwards we removed it because docker hub was taking longer time to build images and switched to perform the build steps also on jenkins.

The Jenkins job was built which erased all the extra memory is used on the instance whenever it ran and made sure that repetitive model calling didn't use too much space of the finite-sized instance. The job deletes the respective pod of the service it wants to rerun and then reruns its YAML in the cluster and finishes. It makes sure of the key validation available in each of the dockerized branch and uses that to ssh into the instance and run all the necessary commands.