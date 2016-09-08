It is possible to link a Docker Hub repository to a GitHub repository.    
If a file is changed on the GitHub it can automatically trigger a build on   
the Docker Hub and if successful will update the image that users will get on   
run or pull requests. If layers already exist on their machine only the changed  
layer(s)  will be downloaded.  
This means that developers can use Github as they often do to develop software 
and automatically push out the next version.  
They can also make good use of Github's issue tracker to report bugs and the
wiki to provide hosted documentation.
Go to the [mfernandes61/rse_simple_docker](https://hub.docker.com/r/mfernandes61/rse_simple_docker/)   
repository on Docker Hub in a web-browser and click on the 'build details' item to get a log of  
build entries (successes and failures). Click on the entries to get the full build log.  
The 'build settings' item details how the builds interact with GitHub (or Bitbucket).  