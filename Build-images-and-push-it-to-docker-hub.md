*Create a Docker file 
* eg
* FROM nginx
* copy index.html /usr/mkdir/index.html
* # it will paste content of index.html in conatiner which is created from docker images
* To build images from docker file
* docker build -t reoname/imagename:tag
* it will create docker images 
* to tag and push imag3s to registry
* docker tag curenimagename reponame/imagenameyouwant;tagyou want
docker push repo/image:tag
