What Is Docker?
===================
Docker is open-source software development platform using which developers and sysadmins can build, ship, and run distributed applications".

Docker allows you to run containers. A container is a sandboxed process running an application and its dependencies on the host operating system. 
The application inside the container considers itself to be the only process running on the machine while the machine can run multiple containers independently.

Since container contains application alongwith its required dependencies its possible to run that application on any other machine without any issue.

Architecture
=================
Docker architecture consists of these 5 main entities which are Registry, Images, Containers, Docker Daemon and Client.

    Registry: It hosts the public and official images, docker registry that we use is Dockerhub.
    Images: It can be downloaded from the registry directly or implicitly when starting a container.
    Containers: They are basically instances of the images, multiple containers for a single image is possible.
    Docker daemon: Daemon creates, runs and monitors the containers along with building and storing the images.
    Client: Client talks to daemon via http.


IMAGES AND LAYERS:
================
Docker Images

Docker images are built based on a Dockerfile. A Dockerfile defines all the steps required to create a Docker image with your application configured and ready to be run as a container. The image itself contains everything, from operating system to dependencies and configuration required to run your application.

Having everything within the image allows you to migrate images between different environments and be confident that if it works in one environment, then it will work in another.

The Dockerfile allows for images to be composable, enabling users to extend existing images instead of building from scratch. By building on an existing image, you only need to define the steps to setup your application. The base images can be basic operating system installations or configured systems which simply need some additional customisations.


A container image is a tar file containing tar files. Each of the tar file is a layer. Once all tar files have been extract into the same location then you have the container's filesystem.

This can be explored via Docker. 

docker pull redis:3.2.11-alpine    #Pull the layers onto your local system.

docker save redis:3.2.11-alpine > redis.tar   #Export the image into the raw tar format.

tar -xvf redis.tar   #Extract to the disk

ls    #All of the layer tar files are now viewable.

The image also includes metadata about the image, such as version information and tag names.

cat repositories

cat manifest.json

Extracting a layer will show you which files that layer provides.

tar -xvf da2a73e79c2ccb87834d7ce3e43d274a750177fe6527ea3f8492d08d3bb0123c/layer.tar


A Docker image is built up from a series of layers. Each layer represents an instruction in the image’s "Dockerfile". Each layer except the very last one is read-only. Consider the following Dockerfile:

FROM ubuntu:15.04
COPY . /app
RUN make /app
CMD python /app/app.py  #Last command should always  run in forground other wise docker will exit.

This Dockerfile contains four commands, each of which creates a layer. The FROM statement starts out by creating a layer from the ubuntu:15.04 base image. The COPY command adds some files from your Docker client’s current directory. The RUN command builds your application using the make command. Finally, the last layer specifies what command to run within the container.

Each layer is only a set of differences from the layer before it. The layers are stacked on top of each other. When you create a new container, you add a new writable layer on top of the underlying layers. This layer is often called the “container layer”. All changes made to the running container, such as writing new files, modifying existing files, and deleting files, are written to this thin writable container layer.

BASE IMAGE:
We select base image based upon collection of default programs that	we need to successefully build our image.

SPECIFYING BASE IMAGE IN Dockerfile:
FROM <Image Name>:<version> 
FROM <Repository Name>:<tag name>

COPY EXPLAINED:

COPY ./<Path to folder to copy from on "your machine"  ./<Place to copy stuff inside "the container"
		 relative to build context> 

DOCKER HUB:
Docker Hub is a cloud based registry/repository of publicly available images.

ALPINE:
Alpine is a term in the Docker world for an image that is as small and compact as possible.

CONTAINER VS IMAGE:

An instance of an image is called a container. You have an image, which is a set of layers as you describe in Dockerfile. If you start this image, you have a running container of this image. You can have many running containers of the same image.

You can see all your images with "docker images" command, whereas you can see your running containers with "docker ps" command (and you can see all containers with docker ps -a).

So a running instance of an image is a container.

Container = Isolated docker process

DOCKER COMMANDS
================================

docker version  #Shows docker version
 
docker run hello-world  #Runs hello-world image in container. If the image doesn't exists locally, it pulls it from docker hub repository.

docker run busybox ls   #Runs the override "ls" command inside the busybox image container.

docker ps 				#Shows running docker process.

docker ps --all			#Shows the list of all the containers ever created.

root@subhash5480:~# docker ps --all
CONTAINER ID  IMAGE       COMMAND   CREATED        STATUS                          PORTS               NAMES
e386501a5750  hello-world "/hello"  4 minutes ago  Exited (0) About a minute ago             reverent_goldstine
b7a9905341b3  busybox  "ping google.com"  14 minutes ago   Exited (1) 12 minutes ago          elegant_blackburn

docker start -a b7a9905341b3 < -a attaches the container id  #To restart stopped containers

docker run = docker create + docker start

docker create 	#Gets the File System ready

root@subhash5480:~# docker create busybox echo hello world
a35f85c0d1663d01b94860a5e75def8909c23030bf1b2ebc397558d29bade5bf <--Container id

docker start 	#Executes primary startup command

root@subhash5480:~# docker start -a a35f85c0d1663d01b94860a5e75def8909c23030bf1b2ebc397558d29bade5bf
hello world

root@subhash5480:~# docker logs a35f85c0d1663d01b94860a5e75def8909c23030bf1b2ebc397558d29bade5bf 
#docker logs #It prints all the logs emitted by the container of which ths container ID belongs to. It's very useful in debugging issues.

docker system prune 	#Remove all stopped containers, dangling images and build cache.

docker stop <container id>		#STOP command sends termination signal SIGTERM to primary process to shutdown 									on it's own time by doing necessary cleanup. does graceful stop

docker kill <container id>		#KILL command sends kill signal SIGKILL to primary process to shutdown 											immediately without doing any further changes.

Execute additional command inside container:

docker	 exec 	-it 	<container id> 		<command>

docker 			#Reference to docker client
exec   			#Run another command
-it    			#Allow to provide input to the container
<container id>	#ID of the container
<command>		#Command to execute


CREATING AND RUNNIG CONTAINER FROM AN IMAGE:

docker run <image name>

docker 			#Reference to docker client
run  			#Try to create and run a container
<image name>	#Name of image to use for this container

docker run -it busybox sh


docker pull redis:3.2.11-alpine    #Pull the layers onto your local system.

docker save redis:3.2.11-alpine > redis.tar   #Export the image into the raw tar format.


DOCKER FILE:
==============
Creating a Dockerfile..flow:

Specify base image
		|
Run some commands to install additional programs
		|
Specify a command to run on container setup


Dockerfile EXAMPLE:
--
FROM alpine						#Use an existing docker image as a base.

RUN apk add --update redis  	#Download and install a dependency.

CMD ["redis-server"]			#Tell the image what to do when it starts as a container
--

APK = stands for Alpine Linux package manager. You use the apk command to delete, install, upgrade, or list software on a running Alpine Linux based system.

Below are common most used Instructions telling Docker server what to do.

FROM
RUN
CMD 

----
After creating Dockerfile run below command from Dockerfile location.

docker build . 			#The docker build command builds Docker images from a Dockerfile and a “context”. A 							build’s context is the set of files located in the specified PATH or URL.

> BELOW IS DOCKER BUILD PROCESS:

> root@subhash5480:/workspace/dockers/redis-image# docker build .\
> Sending build context to Docker daemon  2.048kB \
> Step 1/4 : FROM alpine \
>  ---> 196d12cf6ab1 \
> Step 2/4 : RUN apk add --update gcc \
>  ---> Using cache \
>  ---> 6cb646b63f7f \
> Step 3/4 : RUN apk add --update redis \
>  ---> Using cache \
>  ---> f05e51937f11 \
> Step 4/4 : CMD ["redis-server"] \
>  ---> Using cache \
>  ---> acd813a841db \
> Successfully built acd813a841db <-This is image ID \

We can create the Container by using the above image ID.

docker run acd813a841db  #When we run this an instance of redis container starts.

docker build -t subhash/redis:latest .   # -t tags image with whatever name you specify
:latest tag is automatically appended if you don't specify it

PORT MAPPING:
Docker container can make requests/connections on it's own behlaf to the outside world, there is no limitation on it. But there is limitation for the incoming traffic to the container.

DOCKER RUN WITH PORT MAPPING:
docker 	run   -p 80 <--route incoming request. 	      :  8080<--this port inside 	<image name/ID>
					 to this port on local host to..>	    the container.>

RUNNING SHELL INSIDE THE CONTAINER:
docker run -it subhash/simpleweb sh

WORKDIR:
The default workdir in Docker is / .So to avoid accidently overwriting files one should specify WORKDIR for their app. The `WORKDIR` line in Dockerfile specifies a new default directory within the image's file system. The COPY and ADD instructions allow you to copy files into your image's filesystem.

WORKDIR /usr/app <--Any following command will be executed relative to this path in the container>

NOTE ABOUT MAKING CHANGES ABOVE COPY INSTRUCTION IN Dockerfile:
The files least likely to be changed should be in lower layers, while the files most likely to change should be added last.

If you have multiple Dockerfile steps that use different files from your context, COPY them individually, rather than all at once. This ensures that each step’s build cache is only invalidated (forcing the step to be re-run) if the specifically required files change.

CACHE:
Docker will cache the results of the first build of a Dockerfile, allowing subsequent builds to be super fast.

DOCKER exec :
Docker exec is used to startup second process inside the container. 
Get ID of running container using "docker ps" then execute below command.

docker exec -it 6e519901c807 <--container ID> sh

DOCKER-COMPOSE:
==============
Docker-compose is a seprate CLI that gets installed alongwith docker. 
It's used to startup multiple docker containers at the same time.
It also, automates some of the long-winded arguments we were passing to 'docker run'.

docker-compose.yml
--------
version: '3'
services:
  redis-server:
    image: 'redis'
  node-app:
    build: .
    ports:
      - "4001:8081"
----------

docker-compose.yml explained:
------------------------------
Here are the containers I want created:

redis-server
	Make it using the 'redis' image
node-app
	Make it using the Dockerfile in the current directory
	Map port 4001:8081
--------------------------------

DOCKER-COMPOSE COMMANDS:
docker-compose --build
docker-compose up
docker-compose up --build
docker-compose up -d 	#Launch in background
docker-compose down 	#Stop containers
docker-compose ps 	#this command needs to be run from docker-compose project directory. 
					#It needs docker-compose.yml file to understand which docker-compose status to show.

DOCKER-COMPOSE: Restart policies:

"no"			#Default, Never attempt to restart this container even if it crashes or stops. 
				#In yaml no = false , that's why no is added in "quotes"
always			#If this container stops for any reason always attempt to restart it.
on-failure		#Only restart if the container stops with an error code.
unless-stopped	#Always restart unless we (the developers) forcebly restarts it.

USING Dockerfile WITH EXTENSION:
Dockerfile.dev #for some projects you may have to create Dockerfile with extensions.

docker build -f Dockerfile.dev .    #Here -f is used to specify file to use to build

DOCKER VOLUMES: BOOKMARKING VOLUMES:

docker run -p 3000:3000 -v /app/node_modules -v $(pwd):/app c6e5c13e519d 

In above command, 
-v /app/node_modules #Is a reference link inside the container 
-v $(pwd):/app  	 #Is a location on the host machine

What above command is doing is, It's creating refrence link inside container which points back to the -
$(pwd) = present working directory on the host machine. So, that everytime you make any minor changes in file on the host machine $pwd/app which doesn't require image to be re-build again, it can reflect those changes immediately without re-building image.

LINKING LOCALHOST VOLUMES/DIR TO CONTAINER USING docker-compose.yml:

docker-compose.yml
--------
version: '3'
services:
  web:
    build: 
      context: .	#This specifies where we want our proj files and folders pulled from, the dot tells 							cwd
      dockerfile: Dockerfile.dev  #It specifies which Dockerfile to use.
    ports:
      - "3000:3000"	 		#Map port 3000 outside the container with 3000 inside the container.
    volumes:
      - /app/node_modules	#This tells don't map this folder with /app/node_modules inside the container.
      - .:/app  		    #This tells map current working directories folder to the app folder inside 						container.

---------- 
Dockerfile.yml

COPY . .	#Copy everything from current dir in localhost to container



docker search mysql #it will search for mysql docker images in hub
docker pull mysql	#it will pull mysql image to host machine
docker images 		#it will show docker images on local machines
docker rm mysql 	#it will remove dead container image which "docker ps -a" shows

docker login 	#To login docker hub
docker push subashkdocker/simple-web:v01  #To push docker image in docker hub


CLEANUP EXITED/DEAD CONTAINERS
==============================
docker rm -v $(docker ps -a -q -f status=exited)

155-THE WHY'S AND WHAT'S OF KUBERNETES:
======================

What is kubernetes?

Kubernetes (k8s) is an open-source system for automating deployment, scaling, and management of containerized applications in a clustered environment.

It's a system for running many different containers over multiple different machines.

WHY USE KUBERNETES?
When you need to run many different containers with different images.


CONTAINERS:
=========
A container image “is a lightweight, stand-alone, executable package of a piece of software that includes everything needed to run it: code, runtime, system tools, system libraries, settings.”

In other words, a container wraps up everything an application needs—not just your code but all of its dependencies, libraries, and configurations—and abstracts it away from any of the environments, physical or virtual, in which it will run. Ideally, that means your code runs consistently across environments—from dev to test to production, from a local machine to a cloud instance.

kubectl get pods -n kube-system  #Show pods status from particular Namespace


==========================
SUPERVISORD :-
=========


===
Docker is stateless, it's logs are ephemeral,  once docker is restarted logs will be lost.

Orchestration:-
================
Orchestration is used for controlling and automating many tasks for the container. There are many Docker Orchestration tools like Docker Swarm, Kubernetes etc,


DOCKER COMMANDS + EXAMPLE + EXPLAINATION
=========================================


**# Pushing and Pulling to and from Docker Hub**
===================================================
Docker Hub is the place where open Docker images are stored. 

**docker run --rm -p 8787:8787 rocker/verse**

the software first checked if this image is available on your computer and since it wasn’t it downloaded the image from Docker Hub. 

If you just want to **pull the image but not run it**, you can also do

**docker pull rocker/verse**

**Getting an image to Docker Hub**

sign up for an account on https://hub.docker.com/

Log in on https://hub.docker.com/
Click on Create Repository.
Choose a name (e.g. verse_gapminder) and a description for your repository and click Create.

Log into the Docker Hub from the command line

**docker login --username=yourhubusername --email=youremail@company.com**

just with your own user name and email that you used for the account.

**Check the image ID using**

**docker images**

and what you will see will be similar to

REPOSITORY              TAG       IMAGE ID         CREATED           SIZE
verse_gapminder_gsl     latest    023ab91c6291     3 minutes ago     1.975 GB
verse_gapminder         latest    bb38976d03cf     13 minutes ago    1.955 GB
rocker/verse            latest    0168d115f220     3 days ago        1.954 GB

and **tag your image**

**docker tag bb38976d03cf yourhubusername/verse_gapminder:firsttry**

The number must match the image ID and :firsttry is the tag.

**Push your image to the repository** you created

**docker push yourhubusername/verse_gapminder**

Your image is now available for everyone to use.

**Saving and loading images**

To save a Docker image after you have pulled, committed or built it you use the docker save command. For example, lets save a local copy of the verse_gapminder docker image we made:

**docker save verse_gapminder > verse_gapminder.tar**

If we want to load that Docker container from the archived tar file in the future, we can use the docker load command:

**docker load --input verse_gapminder.tar**

***
**Port, TargetPort, and NodePort in Kubernetes**

**port**

Expose the service on the specified port internally within the cluster. That is, the service becomes visible on this port, and will send requests made to this port to the pods selected by the service.

**targetPort**

This is the port on the pod that the request gets sent to. Your application needs to be listening for network requests on this port for the service to work.


**nodePort**

This setting makes the service visible outside the Kubernetes cluster by the node’s IP address and the port number declared in this property. The service also has to be of type NodePort (if this field isn’t specified, Kubernetes will allocate a node port automatically).