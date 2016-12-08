### Docker - A sandbox for your application
## Introduction to Docker
Docker is an open source software tool based on Linux (Ubuntu 14.04 LTS) which allows a Dev-Ops or App developer to sandbox his development and deploy it to any VM (Virtual Machine) like VirtualBox or Amazon AWS or Google Cloud.


As mentioned on Docker’s website;


> PACKAGE YOUR APPLICATION INTO A STANDARDIZED UNIT FOR SOFTWARE DEVELOPMENT
> Docker containers wrap a piece of software in a complete filesystem that contains everything needed to run: code, runtime, system tools, system libraries – anything that can be installed on a server. This guarantees that the software will always run the same, regardless of its environment.


## So why do we want to use Docker as our base of development? 
While we can directly download and install open source softwares like Hadoop, Spark and Python on a VM or Cloud instance, the challenge arises when we want to rebuild this entire environment on a different instance or system. Since the core components of these instances change our whole installation process has to be customize. With Docker we can make it easy and simple. We develop and build for Ubuntu 14.04 LTS and then deploy these Docker containers on any VM or Cloud instance and we will see the same performance. Thus making our work completely portable and reproducible.


## How to learn using Docker?
One of the good resources apart from Docker’s own documentation is this tutorial by Prakhar Srivastav - Docker for Beginners. This tutorial takes one from learning how to install and set up Docker before providing step-by-step guide on creating your first web app using Docker.


