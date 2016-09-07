Here is an Example Dockerfile
{insert here}
It usually starts with a base image. Some are supplied by organisations like Ubuntu that represent minimal systems for different versions of their Linux distribution. How ever you can start with an existing Docker container as a base image and inherit the whole environment as your starting point.  
MAINTAINER  
RUN  
ADD  
VOLUME  
EXPOSE  
Important Tip: If you do use an existing container ALWAYS look at its Dockerfile and note down any VOLUME and EXPOSE statements (The why of this will be covered in a later example)


----------------------------
## Let us now build a container from a Dockerfile (and some ancillaries)
**First let us learn about the 'docker' command**  
NB Unless user is in the ‘docker’ group in /etc/group then docker commands have to be preceded by ‘sudo ‘.
Key commands start with ‘docker’. Help is available from CL with –help option e.g.
docker –help
docker build --help  

docker login --username=<dockerhub_username> --email=<your_email@your_org.com>
Logs you into the Docker Hub (You can log out using ‘surprise’ docker logout).  
docker search <phrase e.g. a repository name like ‘mfernandes61’ or a desired package e.g. ‘Qiime’)  
docker pull <tag> e.g. mfernandes61/ifr_epad  
downloads any layers needed (i.e. not previously downloaded) to construct requested image
[Quick demo of Kitematic under Windows doing search & pull]
docker images – lists images on your system (‘ls’ for container images)
[Learn about Dockerfile at this stage]
docker build –constructs the layers for a new image based upon a Dockerfile
docker tag <image ID> <dockerhub_username e.g. fred> <tag e.g.coolimage:latest>
Tags your image with a human-readable name
docker push fred/coolimage:latest
Pushes the image into a repository under your account.  
docker run  
Runs the named image with the set parameters e.g.
‘docker run -d -p 9001:9001 -p 80:80 -v /home/data:/data ifr_epad’
-d means run this in background i.e. daemon
-p enables you to remap an EXPOSEd container port to a different port on your host
-v maps VOLUMEs to a host directory

## Housekeeping on your Docker server
docker ps
docker stop [ID] stops the execution of the container with the stated id.
docker rm [ID] removes the container matchin id (can be a list of ids)
docker rmi
docker stats <container ID>  (i.e. ‘top’ for docker containers)

cid - $(docker run....)
docker kill $cid
docker rm $cid

"--------------------------------"  
**Summary of Dockerfile Commands:**  
ADD	Copies a file from the host system onto the container  
CMD	The command that runs when the container starts  
ENTRYPOINT
ENV	Sets an environment variable in the new container  
EXPOSE	Opens a port for linked containers  
FROM	The base image to use in the build. This is mandatory and must be the first command in the file.  
MAINTAINER	An optional value for the maintainer of the script  
ONBUILD	A command that is triggered when the image in the Dcokerfile is used as a base for another image  
RUN	Executes a command and save the result as a new layer  
USER	Sets the default user within the container  
VOLUME	Creates a shared volume that can be shared among containers or by the host machine  
WORKDIR	Set the default working directory for the container  