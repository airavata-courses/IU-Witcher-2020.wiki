The first step for this project was Dockerizing all the microservices into separate Dockerfiles. All the Dockefiles which have been built have used a predefined operating system image as the base image on which all the dependencies have been installed. We used Linux based images that are easy to install dependencies on and are easy to host on the server which is itself usually Linux based and is thus compatible. 

### Message-Broker
RabbitMQ the message-broker we used had a predefined image already uploaded on Dockerhub but we needed to add the ports which had to be exposed within the file so that they could be used by the services using it. So we built a separate Dockerfile which pulled the predefined Rabbitmq image within the alpine operating system image.

### Data Retrieval
The dependencies for the data-retrieval microservice were usually difficult to install on Alpine image which is a relatively lighter Linux Image. So we used a Debian image on which all the dependencies were easily installed.

### Model Execution
The model execution microservice was installed just like data retrieval.

### Post Processing
The post-processing microservice was installed just like data retrieval.