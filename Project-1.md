# Project 1

## Detailed Installation Guide
It is suggested to run this repository in a virtual environment so that it doesn't interfere with your local system's default installations. Please refer to the guides for creating virtual environment in [Ubuntu](https://linuxize.com/post/how-to-create-python-virtual-environments-on-ubuntu-18-04/), [macOS](https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Mac/), and [Windows](https://programwithus.com/learn-to-code/Pip-and-virtualenv-on-Windows/).

We recommend using python3 and pip3 whenever you are running the code to use the Python 3 version in case there is more than one version of python installed.

Do add all these libraries in your virtual environment or the conda environment. But you will have to use pip for installing pytemperature. Anaconda comes with most of the libraries mentioned below so we strongly encourage you to use **Anaconda**. Libraries -

`numpy matplotlib pika pytemperature metpy boto3 botocore`

Conda using terminal commands
* `conda install -c anaconda numpy`
* `conda install -c conda-forge matplotlib`
* `conda install -c conda-forge pika`
* `conda install -c conda-forge metpy`
* `conda install -c anaconda boto3`
* `conda install -c anaconda botocore`

Pip using terminal commands
* `pip3 install numpy`
* `pip3 install matplotlib`
* `pip3 install pika`
* `pip3 install pytemperature`
* `pip3 install metpy`
* `pip3 install boto3`
* `pip3 install botocore`

Installing Erlang( RabbitMQ dependency ) for [Windows]( https://erlang.org/doc/installation_guide/INSTALL-WIN32.html ), [Ubuntu]( https://computingforgeeks.com/how-to-install-latest-erlang-on-ubuntu-18-04-lts/ ), and [macOS]( http://macappstore.org/erlang/ ).

Installing RabbitMQ for [Windows]( https://www.rabbitmq.com/install-windows.html ) , [Ubuntu]( https://medium.com/@antonlytvynov/install-rabbitmq-on-linux-or-mac-os-x-833cbd2157be ) and [macOS]( https://medium.com/@antonlytvynov/install-rabbitmq-on-linux-or-mac-os-x-833cbd2157be ).
 
To access NEXRAD files from the AWS servers, we need to set up an AWS account [here]( https://aws.amazon.com/ ).

Don't worry it's free. Once an account is set up, we need to make use of the authorization key provided under the Project Name > My Security Credentials tab. Next click on the link "Access Keys". Click the button "Create New Access Key". An access key ID and the secret access key will be displayed. Set up the AWS configuration for your machine following the instructions [ here ]( http://boto3.readthedocs.io/en/latest/guide/quickstart.html#configuration ).

Add your AWS Access Key ID and AWS Secret Key to the post_processing.py file.

Make sure that all the above dependencies are installed and functional. The installation guide above explains all the things including the activation of servers and the environment.
* RabbitMQ server should be running.
* The virtual / conda environment should be activated.

Clone the git repository in your system

* `git clone https://github.com/airavata-courses/IU-Witcher-2020.git`

Move to the current working directory -

* `cd IU-Witcher-2020/`

## Final run
Run all the microservices below in the respective order for the code to function.
- [User Management](https://github.com/airavata-courses/IU-Witcher-2020/wiki/User-Management)
- [Data Retrieval](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Data-Retieval)
- [Model Execution](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Model-Execution)
- [Post Processing](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Post_Processing)
- [API Gateway](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Api-Gateway)
- [Session Management](https://github.com/airavata-courses/IU-Witcher-2020/wiki/Session-Management)
- [UI](https://github.com/airavata-courses/IU-Witcher-2020/wiki/UI)