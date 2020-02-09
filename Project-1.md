# Project 1

## Installation Instructions
Make a virtual environment in your system so that it doesn't interfere with your local system's default installations. Virtual Environment Installation in Ubuntu, macOS, and Windows respectively-

* https://linuxize.com/post/how-to-create-python-virtual-environments-on-ubuntu-18-04/
* https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Mac/
* https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Windows/

Install Pycharm's latest stable version in your machine. You can download Pycharm for windows, ubuntu or mac using the following link - 
* https://www.jetbrains.com/pycharm/download/#section=windows

Add the Following Libraries in your Pycharm by going to Settings.

* numpy
* matplotlib
* pika
* pytemperature
* metpy
* boto3
* botocore

Installing Erlang( RabbitMQ dependency ) for Windows, Ubuntu, and macOS
* https://erlang.org/doc/installation_guide/INSTALL-WIN32.html
* https://computingforgeeks.com/how-to-install-latest-erlang-on-ubuntu-18-04-lts/
* http://macappstore.org/erlang/

Installing RabbitMQ for Windows, Ubuntu, and macOS-
* https://www.rabbitmq.com/install-windows.html
* https://medium.com/@antonlytvynov/install-rabbitmq-on-linux-or-mac-os-x-833cbd2157be

Using this-
* https://www.jetbrains.com/help/pycharm/installing-uninstalling-and-upgrading-packages.html
 
To access NEXRAD files from the AWS servers, we need to set up an AWS account here:
* https://aws.amazon.com/

Don't worry it's free. Once an account is set up, we need to make use of the authorization key provided under the Project Name > My Security Credentials tab. Next click on the link "Access Keys". Click the button "Create New Access Key". An access key ID and secret access key will be displayed. Set up the AWS configuration for your machine following the instructions here:
* http://boto3.readthedocs.io/en/latest/guide/quickstart.html#configuration

Add your AWS Access Key ID and AWS Secret Key to the post_processing.py file.

## Messenger
RabbitMQ is used as the only source of communication for interaction within the microservices as well for the interaction of microservices with the API Gateway. It requires elements that will be pushed and popped from the queue to be JSON objects.

## MircroServices
The connection is established using the Pika library to the RabbitMQ server. All the queues will be initialized in both the sender and the receiver of the queue.
Not all the microservices and the API gateway act both as sender and receiver of some information. Since in RabbitMQ the concept is such that the receiver keeps on running and consumes whenever something is pushed in by the sender so it runs indefinitely until interrupted. So to keep all the services running one has to add an infinite loop to keep the code running until manually interrupted. Since not all the queues pass on data at the same speed there will be some queues which will end up getting stacked at a pace more than its elements are extracted.
### Data Retrieval
Data Retrieval receives user location from the API Gateway. Then it downloads a temporary file locally from the Nexrad AWS directory. The file downloaded from the NEXRAD AWS directory is of the time closest to the current time since the current time data isn't available in the directory. Since the data can be accessed as class Object it can't be passed on in the Queue of RabbitMQ. It can't be converted to a JSON object while not losing any of its methods and properties. So we extract the information in lists which can be accessed as values in the dictionary which will be passed on as a JSON object. The previous object having user details is merged with the current data extracted from the class object to be sent to the Model Execution.
### Model Execution
Model Execution receives user location and the latest weather data from Data Retrieval. Model execution calls the OpenWeatherMap API to get the forecasting data by using the USER location. Since the API gives plenty of parameters, some of the less important parameters are filtered. Then the parameters are converted is merged into a JSON object with the previous data. Note every time we merge data to the JSON object, there might be a hierarchy of dictionary for every merge. So if let's say we have 10 microservices, we have to access the dictionary[ "Key1" ][ "Key2" ]...[ "Key10" ] which will be really cumbersome. So we make sure that the elements of the dictionary are merged not the dictionary as a whole.
### Post Processing
In post-processing, we get use the weather data to plot the range of Reflectivity for the most recently updated data in AWS Nexrad Directory for the current date. After generating an image for the same we save it locally. Then we add the image to a bucket in the AWS directory and make it public. Then we pass on the predesignated URL along with the forecasting data to the API Gateway using RabbitMQ which will eventually be shown to the USER.