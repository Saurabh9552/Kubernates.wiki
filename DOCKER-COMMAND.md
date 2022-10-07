* Docker pull <registryname>/image:version
* eg docker pull saurabhpilankar1234/appdb:demo
* to run the conatiner from docker images
* docker run --name<name of conatiner> -p localport:portof conatiner -d full image path
* docker run --name test -p 80:8080 -d saurabhpilankar1234/appdb:demo
* docker ps // to see the running conatiner
* docker ps -a // to see all conatiner
* docker  images // to see the images
* docekr rm container id 
* docker rmi images name
* docker ps -q // give conatiner id
* connet container to terminal
* docker exec -it containername /bin/sh
* docker rm $(Docker ps -a -q) 
