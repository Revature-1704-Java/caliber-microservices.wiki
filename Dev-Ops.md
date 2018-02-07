# Dev Ops 
MicroServices are running on Amazon AWS EC2 instance leveraging Jenkins to provide CI/CD/CD. Each individual microservice is built as a SpringBoot application and then containerized using docker with a docker-compose file. In this section we will discuss how we approached and solved the development environment for building, deploying and testing our microservices.
## Overview of EC2 setup for Microservices
Large ec2 instance with sufficient RAM is required to run the numerous microservices containers. Setup of ec2 should otherwise not change from generic template. Security groups will need to be added based on one's need.
### Downloading Docker
* Install docker on the ec2 using the generic package manager of your choice. Most ec2 instances have yum command would be: 
`sudo yum install -y docker`
* The docker daemon then needs to be started in order to have access to docker commands: 
`sudo service docker start`
* Finally we need to change user permissions run the command: 
`sudo usermod -a -G docker ec2-usermod`. 
This will give the default user access to docker command line commands that we later be using to build and deploy images.
* These changes may not update until the user logs out and logs back in
### Download docker-compose
* Docker-Compose is separate from the basic docker that we just downloaded, but it is easy to install we need only run the following two commands
* ``sudo curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose``
* `sudo chmod +x /usr/local/bin/docker-compose`
* These commands will add docker-compose to the users bin and set the access for the user
### Installing Maven
Maven was used as the build tool for this project
* Use the wget command and the link to the binary tar file from the apache maven website https://maven.apache.org/download.cgi
* Unzip the tar file using the following command: `tar -xvzf path/to/file/apache-maven-binary.tar.gz`
* ojdbc6 is used in this iteration of caliber and must be added to your .m2. Once ojdbc6-11.2.0.jar file is acquired add it to `.m2/com/oracle/ojdbc6/11.2.0/`
* The path variable must be updated to point to the maven bin in order to have access to the mvn commands. 
* The correct java version must also be used. Some ec2 instances have java7 as the default java8 was used for this iteration of caliber
* A multi-modular project was used in order to build each microservices from a shared parent directory. 
### Setup of Jenkins
* get the Jenkins.war file in a similar manner to Maven using the command: `wget http://mirrors.jenkins.io/war-stable/latest/jenkins.war`
* Run the Jenkins jar and follow the instructions for initial Jenkins setup 
* A GitHub web hook will need to be setup as well as credentials to provide continuous integration with version control.
* A pipeline project was created using a Jenkins file in the shared parent directory. 
### Compiling and running 
The Jenkins file will execute a few commands. First it clones the GitHub project and then executes `docker-compose down` along with `docker system prune`. This will ensure that any running containers are stopped. Next `mvn clean install` is executed from the shared parent directory of the microservices. This will clean up artifacts created by prior builds and download any new dependencies. Then `mvn package` will take the compiled code and package it in its distributable format. Finally we need to start each docker image. This is where docker-compose will be very helpful we simply need to call `docker-compose up` which will build and deploy each image onto containers. With that every microservice will be started and available.