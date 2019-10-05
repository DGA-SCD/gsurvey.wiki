# Setup Jenkins by Docker

## Pull a docker image
```
docker pull jenkins/jenkins
```

## Prepare Host for Jenkins
```
useradd  -p <YourPassword> -s /bin/bash jenkins 
```

## Create a Container
```
docker run -idt -e JENKINS_PASSWORD=Acho20mkr -p 8088:8080 -p 8443:8443 -p 50001:50000 --name jenkins -v /home/jenkins/:/var/jenkins_home jenkins/jenkins
```

## Setup an user 

login on your browser `http://<YourHostIP>:8088`

unlock Jenkins by using default password
 
![](https://christiankleinblog.files.wordpress.com/2017/10/login.png)

ref: https://christiankleinblog.wordpress.com/2017/10/01/liferay-themes-and-jenkins-auto-build/