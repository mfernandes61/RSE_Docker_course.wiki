* Docker uses a union filesystem created from image layers and can provide a complete software ecosystem (container) for your software to run in. 
![](https://github.com/mfernandes61/RSE_Docker_course/blob/master/images/Docker%20lego%20bricks.png) 
An advantage is that if a second container is downloaded that has common layers with an existing one then these do not need to be downloaded or take up more space.
* It can be deployed to a users machine be it Mac or Windows (using Kitematic)  or Linux without interfering with their configuration in those OSs.
* Docker containers are 'isolated' software instances that contain only the software to carry out a particular application.
Additionally a container can be configured to expose just those network ports that it requires and can re-map 'standard' ports to other port numbers. For persistent storage it can also mount disks/directories on a host.
* Container life cycle - focused upon a process. When it ends so does container. Great for running apps like web-servers.
For interactive Linux sessions we need to get sneaky and use scripts that are stay-alive processes. We can give the 'terminal' access via a web-browser using ShellinaBox.

* Security - tread carefully & only allow trusted users to control the Docker daemon....
* For a more in-depth, Wikipedia has quite a good article [here.](https://en.wikipedia.org/wiki/Docker_(software))