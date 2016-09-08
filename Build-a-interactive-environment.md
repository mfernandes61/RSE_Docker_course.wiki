Docker containers life-cycle is the the launched process - when it dies so does the container. Developers deploying a web app usually run a server daemon and it runs until the container is stopped.  
What we probably want is something similar. I will introduce one way of providing an interactive command-line environment for an unprivileged user i.e. the user does not need to be using 'docker run' to use the container. We do this by using another package called ['shellinabox'](http://www.tecmint.com/shell-in-a-box-a-web-based-ssh-terminal-to-access-remote-linux-servers/).  
This can provide an interactive terminal to your container via a web browser. Note, if you run this on a server rather than on a tool like Kitematic then you will need to do more to beef up the security as it could constitute a system vulnerability.  
     Take a look at foodresearch/ngsintro on Dockerhub and examine it's Dockerfile.  
     Things to note:  
     - It builds on an existing image (now look at it's Dockerfile)  
     - It installs further software and the image it uses also uses a variety of ways to install software  
     - The shellinabox program has a never ending pip which keeps the process alive (and the container)  
     (Note that it is also possible to use the Linux supervisor package to run multiple processes in a docker   
     container and the supervisor daemon is the immortal process)  
     - If you run it (mapping port 4200 to 4200) and then point a web- browser at that port on your VM/Linux   
     machine you will get a webpage with a login prompt (username guest, password guest) NB it is possible to   
     override Container environment variable like usernames & passwords at the 'docker run' statement.  
     To do any useful work you with it you will have to map the VOLUMEs to local disk directories.  
     [Show this in kitematic if there is time]  
