The aim of this **page** is taking the first steps :footprints: to **Docker**. So, our **Docker** is running ? A good way to check it is by *docker version*:

```bash
vagrant@ubuntu-xenial:~$ docker version
Client: Docker Engine - Community
 Version:           19.03.2
 API version:       1.40
 Go version:        go1.12.8
 Git commit:        6a30dfc
 Built:             Thu Aug 29 05:28:19 2019
 OS/Arch:           linux/amd64
 Experimental:      false

Server: Docker Engine - Community
 Engine:
  Version:          19.03.2
  API version:      1.40 (minimum version 1.12)
  Go version:       go1.12.8
  Git commit:       6a30dfc
  Built:            Thu Aug 29 05:26:54 2019
  OS/Arch:          linux/amd64
  Experimental:     false
 containerd:
  Version:          1.2.6
  GitCommit:        894b81a4b802e4eb2a91d1ce216b8817763c29fb
 runc:
  Version:          1.0.0-rc8
  GitCommit:        425e105d5a03fabd737a126ad93d62a9eeede87f
 docker-init:
  Version:          0.18.0
  GitCommit:        fec3683
```

It seems that everything is fine. Go **Docker**!! :whale:

---

We are going to run a **NGINX** container and export its port **80** in order to get access by **curl** or **Web browser**:

```bash
vagrant@ubuntu-xenial:~$ docker container run --name nginx -p 8080:80 -d nginx
821168800b370b9bb9f15070fd1a1c36f720e228371690fca7273a1ddbd57d6b

vagrant@ubuntu-xenial:~$ docker container ls
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                  NAMES
821168800b37        nginx               "nginx -g 'daemon of…"   19 seconds ago      Up 18 seconds       0.0.0.0:8080->80/tcp   nginx

vagrant@ubuntu-xenial:~$ docker image ls
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
nginx               latest              ab56bba91343        8 days ago          126MB
```

Now that we have exposed **NGINX** port (**80**) to **8080** ( `-p 8080:80`), one way to check it is by **curl**:

```bash
curl localhost:8080

vagrant@ubuntu-xenial:~$ docker container logs -f nginx 
172.17.0.1 - - [21/Sep/2019:10:24:29 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/7.47.0" "-"
```

Tidying up:

```bash
vagrant@ubuntu-xenial:~$ docker container stop nginx 
nginx
vagrant@ubuntu-xenial:~$ docker container rm nginx 
nginx
vagrant@ubuntu-xenial:~$ docker image rm nginx:latest
```

---

Go with another example :construction_worker:!!!

We are going to run a [Alpine](https://hub.docker.com/_/alpine) container in order to show the **container lifecycle**: 

```bash
vagrant@ubuntu-xenial:~$ docker container run --name alpine -ti alpine sh
/ # ps -la
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    6 root      0:00 ps -la
```

Although it looks like there are two processes running, there are not. The first process (**PID 1**), it is **sh** (shell) which we told to *docker container run*. The second process is, **ps -la**, it is momentary process that has already exited by the time the output is displayed. If we press **Ctrl-PQ**, we will exit the container without terminating it. 

On the other hand, if we pressed **exit**, container would be **stopped**:

```bash
vagrant@ubuntu-xenial:~$ docker container attach alpine
/ # ps -la
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    8 root      0:00 ps -la
/ # exit

vagrant@ubuntu-xenial:~$ docker container ls
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES

vagrant@ubuntu-xenial:~$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                     PORTS               NAMES
f4b568a6684c        alpine              "sh"                5 minutes ago       Exited (0) 9 seconds ago                       alpine

vagrant@ubuntu-xenial:~$ docker container start alpine 
alpine

vagrant@ubuntu-xenial:~$ docker container attach alpine
/ # ps -la
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    6 root      0:00 ps -la
```

And...is there any way to **restart automatically** a container when it had **status=exited (0)** ? The answer is yes, containers have **three restart policies**:

* **always**: it will always restart a stopped container unless we have used *docker container stop*. However, if we restart **Docker daemon**/**server**, container will start.
* **unless-stopped**: containers will not be restarted when they were stopped and **Docker Daemon**/**server** was restarted. If the container was running before server reboot, the container would be restarted once the system restarted.
* **on-failed**: it will restart a container if it exits with a non-zero exit code and it will restart container when **Docker daemon** (*service docker restart*) restarts.

The next example will run a container with `restart --always` by using exit command:

```bash
vagrant@ubuntu-xenial:~$ docker container run --name alpine -d -ti --restart always alpine sh
015636bc6dd6ed029ccd61b93b1b1e5bdeb2a141cff957c3158fe6ff5bc3b449

vagrant@ubuntu-xenial:~$ docker container attach alpine 
/ # ps -la
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    6 root      0:00 ps -la
/ # exit

vagrant@ubuntu-xenial:~$ docker container ls -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
015636bc6dd6        alpine              "sh"                13 seconds ago      Up 2 seconds                            alpine
```

 As you can see above, **Alpine container** was created **13 seconds ago**, however, its status is **2 seconds ago**.

Tidying up:

```bash
vagrant@ubuntu-xenial:~$ docker container stop alpine 

vagrant@ubuntu-xenial:~$ docker container rm alpine

vagrant@ubuntu-xenial:~$ docker image rm alpine:latest
```