## Housekeeping on your Docker server
'docker ps' shows containers running on your host
'docker stop [ID]' stops the execution of the container with the stated id.
'docker rm [ID]'  removes the container matching id (can be a list of ids)
'docker rmi [ID]' removes pulled image id (only do this is space is a concern)
'docker stats <container ID>'  (i.e. ‘top’ for docker containers)

## Have trouble remembering those IDs or want to script them?
cid - $(docker run....)
docker kill $cid
docker rm $cid

## Dockerfile tricks
 Use && to combine command - this reduces the number of layers and can result in smaller images (downside file is not so readable
Use \ to continue long lines (just like Linux) which can improve readability when you have large lists of pre requisite packages
If you look at my Dockerfiles you will notice 