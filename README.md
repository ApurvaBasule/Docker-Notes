# Docker-Notes
Created to brush up docker concepts

Topic - Docker


docker container run -d -- name [image] [command][arg] { create and run a new container and return a container id}

-d -- name → this part is [option]
-d runs container in bg which means it does not attach the host terminal to that container.
 

docker container run -it -- name proxy nginx {create and run a new container and attach a host terminal to default command of image it ran on start up does not return a container id}

We can change/update the default command of image/main process of image at the time of start up only.

docker container top [image] gives top process/main process of image
docker container stat [image] gives performance of containers-memory/cpu
docker container inspect [image] gives original configuration of an image

docker container start [name/id] starts container and return container name.
docker container start -ai [name/id] starts container and attach terminal to it.

docker container exec -it [name/id] use to get into existing running container interactively
Can give arg example-docker container exec -it [name/id] bash 
It does run additional process bash on existing running container.




Docker n/w config-
ethernet-n/w adapter
1.physical ethernet-wifi card
2.virtual ethernet-docker container n/w

Commands-
docker network ls
docker network inspect  - to inspect particular n/w
docker network create  - - driver (default driver is bridge)
docker network connect   
docker network disconnect
- to attach or disconnect different n/w drivers to the container(it is like attaching/dettaching nic to the container )

Types of container n/w-
1.Bridge-default one
2.Host-special n/w does not have much restriction
3.None- can customize n/w config around the container.
4.Custom n/w-user defined n/w,bridge-type, but with automatic DNS.

You can specify any of these three n/w type anytime e.g. with docker container run -d/-it - - name new --network host/bridge/none/custom image 

Docker Network : DNS
docker container run -it --link db:cache centos:7 bash ;cache is the hostname the CentOS container uses to reach db.(one-way & default bridge only )
A custom n/w has built-in DNS, where all containers resolve each other by container name automatically. 
Docker container image-
Docker image is the binaries,dependencies and the metadata that applications runs on.
Image tags can be different for the same base image.Different versions of base images have different IDs. 
docker image ls –lists all images
docker history {image name:image tag}--Shows each layer, the command that created it, and its size. 
docker image inspect {image}--Returns JSON metadata 
Image cache?
assignments**
