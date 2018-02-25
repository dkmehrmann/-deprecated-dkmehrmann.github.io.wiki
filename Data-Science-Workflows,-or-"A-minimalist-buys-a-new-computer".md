**I just want the fucking tutorial (link to the tutorial part).**

I've made a choice to take my personal projects a little more seriously lately and to motivate myself decided it was time to replace my old, clunky college laptop. I've had it up to my neck with Microsoft and couldn't bear the thought of wiping an expensive operating system (that I paid for) in favor of some trendy Open-Source thing like Ubuntu, so I put my money where my mouth is. $1100 later (and picking it up from a Best Buy in the next state to save a little on taxes), I'm the proud owner of a brand new MacBook. I drank the proverbial kool-aid.

Anyway, because I get nervous when things are in a state of disarray and the folks at Apple have spent so much time ensuring this machine is beautiful inside and out, I don't want to start blindly installing software and making a mess of my investment (thats what you call things you shouldn't have spent money on but did to convince yourself it wasn't a mistake) from the outset. You know, the usual suspects: git, Python 3, R, RStudio, TensorFlow, etc. 

As an armchair economist, I also appreciate how "the cloud" (here I just mean Amazon Web Services) creates beaucoup consumer surplus by allowing compute resources to be used more efficiently much like Uber does in the market for shared vehicles/drivers. Many of you are probably becoming uneasy as you think back to the mandatory Supply and Demand classes you had to take to graduate college, so I'll get to the point. AWS makes it easy for schmucks like me to get access to lots of processing power and cheaply, while also hosting on a centralized platform that makes it ideal for hosting web apps and services.

So whats the point? Doing data science on your local machine is convenient, but not scalable. What a lot of people do is develop code locally, maybe on a smaller sample of data (if using data at all), and then push that code up to some version of a cloud (be it AWS, Microsoft Azure, their company's internal servers). The problem is that code often has dependencies that you don't even know or think about. Everybody loves a good GCC or glibc error amirite? So that solution only really works if you get lucky or somehow ensure that the code is running in identical environments on your local machine and the cloud machine.

Enter Docker...**then talk about docker**

Wait so what was all that shit about the new computer? Docker actually solves that problem too. Now all my data science libraries and software can live in a little container that I can move around with me if I get a new computer, and isn't cluttering up the expensive and elegant MacOS that came with my MacBook.

# Getting started with Docker

### Get Docker CE (Community Edition): https://www.docker.com/community-edition

If that goes well, you should be looking at the following:

```
Andrews-MacBook-Pro:~ andrew$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
ca4f61b1923c: Pull complete 
Digest: sha256:083de497cff944f969d8499ab94f07134c50bcf5e6b9559b27182d3fa80ce3f7
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://cloud.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/

Andrews-MacBook-Pro:~ andrew$ 
```

If you get a message about the Docker daemon not running, the actual app has to be open/running in order for the daemon to be up. You can also tell (on a Mac) if the daemon is running by the presence of the following icon:

**insert screenshot of icon**

### Spin up a container for Data Science

You can use one of several pre-made containers. I found one [here](https://www.dataquest.io/blog/docker-data-science/) from the folks at dataquest.

* The -p flag sets the ports so that we can access the Jupyter notebook server from our machine.
* The -d flag runs the container in detached mode, as a background process.
* The -v flag lets us specify which directory on the local machine to store our notebooks in.

`docker run -d -p 8888:8888 -v /Users/andrew/work/notebooks:/home/ds/notebooks dataquestio/python3-starter`

[View the Dockerfile](https://github.com/dataquestio/ds-containers/blob/master/python3/Dockerfile)

A major downside of using Docker is that when you install a package within the container, it won't be persisted to the container after its shut down. This is a hassle for those who often install packages while working inside a container. Provide workaround? Is this even true?
Is it also true that every time you spin up a container the packages etc are downloaded?

### Optional: make a container by writing a Dockerfile



# Docker Cheat Sheet

```
## List Docker CLI commands
docker
docker container --help

## Display Docker version and info
docker --version
docker version
docker info

## Excecute Docker image
docker run hello-world

## List Docker images
docker image ls

## List Docker containers (running, all, all in quiet mode)
docker container ls
docker container ls --all
docker container ls -a -q
```

# Resources

* [This Tutorial. Good, and thorough](https://docs.docker.com/get-started/)