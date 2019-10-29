# Welcome to the Meetup11 wiki!

![IoT Main Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

IoT Meetup Wednesday 30th October

# Part 1 (What's New in Python 3.8)
[Python 3.8](https://www.python.org/downloads/source/) (stable) was released on October 14th 2019.
This talk is going through 2 new concepts in Python 3.8. However for anyone who wants to try this out on their own Linux machine there is a setup and tutorial guide here to help you. This WiKi also contains links to some example source code to try out.

## Creating A Python Virtual Environment
First things first. Before cloning the repo you should setup a python virtual environment so that nothing used in this project will inter-fear with anything else you are working on. If you are new to setting up python virtual environments go to our [Python Setup Wiki](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/wiki/Python-Setup) page and follow the instructions.



## Setup Python 3.8 On Your Linux System
Your Linux distribution will probably not have the latest version of Python, or maybe you just want to be able to build the latest, greatest version yourself. Here are the steps you need to take to build Python from source:

*Step 1: Download the Source Code*
To start, you need to get the Python source code. Python.org makes this fairly easy. If you go to the Downloads page, you will see the latest source for Python 3 at the top. (Make sure you don’t grab Legacy Python, Python 2.)

When you select the version, at the bottom of the page there is a Files section. Select the Gzipped source tarball and download it to your machine. If you prefer a command line method, you can easily use wget to download it to your current directory:

$ wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tgz

*Step 2: Prepare Your System*

There are a few distro-specific steps involved in building Python from scratch. The goal of each step is the same on all distros, but you might need to translate to your distribution if it does not use apt-get:

The first step you should take when doing an operation like this is to update the system packages on your machine before you start. On Debian, this is what that looks like:

```bash
    $ sudo apt-get update
    $ sudo apt-get upgrade
```
Next, we want to make sure the system has the tools needed to build Python. There are a bunch of them and you might already have some, but that’s fine. I’ve listed them all in one command line, but you can break the list into shorter commands by just repeating the sudo apt-get install -y portion:

### For apt-based systems (like Debian, Ubuntu, and Mint)

```bash
    $ sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev  libncursesw5-dev xz-utils tk-dev
```
### For yum-based systems (like CentOS)
```bash
    $ sudo yum -y groupinstall development
    $ sudo yum -y install zlib-devel
```

*Step 3: Build Python*
Once you have the prerequisites and the tar file, you can unpack the source into a directory. Note that the following command will create a new directory called Python-3.6.5 under the one you are in:

```bash
    $ tar xvf Python-3.8.0.tgz
    $ cd Python-3.8.0
```
Now you need to run the ./configure tool to prepare the build:
```bash
    $ ./configure --enable-optimizations --with-ensurepip=install
```
Next, you build the Python programs using make. The -j option simply tells make to split the building into parallel steps to speed up the compilation. Even with the parallel builds, this step can take a several minutes:
```bash
    $ make -j 8
```
Then, you’ll want to install your new version of Python. You’ll use the altinstall target here in order to not overwrite the system’s version of Python. Since you’re installing Python into /usr/bin, you’ll need to run as root:
```bash
    $ sudo make altinstall
```
Warning: Please only use the altinstall target on make. Using the install target will overwrite the python binary. While this seems like it would be cool, there are big portions of the system that rely on the pre-installed version of Python.

*Step 4: Verify Your Python Install*
Finally, you can test out your new Python version:
```bash
$ python3.6 -V
Python 3.6.5
```

## Running Python 3.8 On your System

## Assignment Operator


### Why The Change


### Code Examples


## Sockets

### How Were Sockets Used Before

### New Socket Interface Examples

 
# Part two (5:30 – till end…)
Fun Project Work

## Anyone Pitching An Idea


## Working With One UI
The prototype now has a Wifi manager allowing it to setup as AP or connect to other Wifi networks. I'll be looking at making my microserver web pages look nice using the Samsung One UI.
You can have a look at our [setup guide](https://github.com/SamsungResearchUK-IoT-Meetup/projects/wiki/Setup-Guide) for our python platform here. To guide you through setup of the WiFi manager it's in the [WiFi project folder](https://github.com/SamsungResearchUK-IoT-Meetup/projects/tree/master/micropython/multimode-sensor/wifi). This will eventually have it's own Wiki page! At the time of writing it was not done!

Going on from this we will be using the ONE UI Samsung web framework to make our pages look nice! More info can be found [here](https://github.com/SamsungInternet/OneUI-CSS) on that project.

This is all work in progress, so IT WILL CHANGE daily and is not fully complete!

And as a reminder, the projects is on [Gitbub](https://github.com/SamsungResearchUK-IoT-Meetup/projects), we now have a [HLD](https://github.com/SamsungResearchUK-IoT-Meetup/projects/wiki/High-Level-Design) and people can track and get involved in tasks on [our KANBAN](https://github.com/SamsungResearchUK-IoT-Meetup/projects/projects/1). This is still a WIP. In case anyone has forgotten we have a ‘challenge’ to build a sensor farm in the building connecting to IoT gateways based on the Mozilla IoT Gateway. Data from the farm will be pipelined into the AI groups systems.
