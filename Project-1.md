# Project 1

## Quick run
Installation instructions for each microservice have been separated into different files:
- [User Management]()
- [Data Retrieval]()
- [Model Execution]()
- [Post Processing]()
- [API Gateway](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Api-Gateway)
- [Session Management]()
- [UI](https://github.com/airavata-courses/IU-Witcher-2020/wiki/UI)

## Detailed Installation Guide
It is suggested to run this repository in a virtual environment so that it doesn't interfere with your local system's default installations. Please refer to the guides for creating virtual environment in [Ubuntu](https://linuxize.com/post/how-to-create-python-virtual-environments-on-ubuntu-18-04/), [macOS](https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Mac/), and [Windows](https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Windows/).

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