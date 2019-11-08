# Welcome to the Meetup11 wiki!

![IoT Main Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

IoT Meetup Wednesday 30th October

# Part 1 (What's New in Python 3.8)
[Python 3.8](https://www.python.org/downloads/source/) (stable) was released on October 14th 2019.
This talk is going through 2 new concepts in Python 3.8. However for anyone who wants to try this out on their own Linux machine there is a setup and tutorial guide here to help you. This WiKi also contains links to some example source code to try out.
If you are a python developer and have your own python virtual environment then you can skip section 1.1 and create your own for this project. But it is not a requirement, but recommended to stop conflict with other python projects you may have or work on in the future. If you want to create your own virtual environment then please follow through steps 1.1.


## 1.1 Creating A Python Virtual Environment
First things first. Before cloning the repo you should setup a python virtual environment so that nothing used in this project will interfere with anything else you are working on. If you are new to setting up python virtual environments go to our [Python Setup Wiki](https://github.com/SamsungResearchUK-IoT-Meetup/multimode_sensor_platform/wiki/Python-Setup) page and follow the instructions.


## 1.2 Setup Python 3.8 On Your Linux System
Your Linux distribution will probably not have the latest version of Python, or maybe you just want to be able to build the latest, greatest version yourself. Here are the steps you need to take to build Python from source:

*Step 1: Download the Source Code*
To start, you need to get the Python source code. Python.org makes this fairly easy. If you go to the Downloads page, you will see the latest source for Python 3 at the top. (Make sure you don’t grab Legacy Python, Python 2.)

When you select the version, at the bottom of the page there is a Files section. Select the Gzipped source tarball and download it to your machine. If you prefer a command line method, you can easily use wget to download it to your current directory:
```bash
$ wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tgz
```

*Step 2: Prepare Your System*
There are a few distro-specific steps involved in building Python from scratch. The goal of each step is the same on all distros, but you might need to translate to your distribution if it does not use *apt-get* as the software package manager:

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

## 1.3 Running Python 3.8 On your System
If you followed the steps up till now you will a local project folder with the compiled source for Python3.8 on your system *AND* you will have installed python3.8 into your system folder at: **/usr/local/bin/python3.8**. 

You can run your python3.8 interpretor simply using the python3.8 binary executable within your /usr/local/bin folder like:
```bash
   $/> python3.8
   Python 3.8.0 (default, Oct 29 2019, 15:51:20) 
   [GCC 5.4.0 20160609] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
```
Or if you like, you can run the python binary that you compiled in the earlier step. Hence if you installed and downloaded your python3.8 source into ~/myworkspace/Python-3.8.0 you can do:
```bash
   $/> cd ~/myworkspace/Python-3.8.0
   $/> ./python
   Python 3.8.0 (default, Oct 29 2019, 15:51:20) 
   [GCC 5.4.0 20160609] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
```

## 1.4 Assignment Expressions
The new **Assignment Expression** in Python3.8 is known as the 'walrus operator'. The technical detail of this feature is covered in [PEP 572](https://www.python.org/dev/peps/pep-0572/).
This operator is often called the walrus operator as it resembles the eyes and tusks of a walrus on its side.

### Why The Change
It's used to assign and return a value in the same expression.

### Code Examples
Consider the following code segment on Python 2.7:
```bash
>>> walrus = False
>>> print(walrus)
False
>>> print(walrus := True)
  File "<stdin>", line 1
    print(walrus := True)
                 ^
SyntaxError: invalid syntax
>>>
```
And on Python3.8 we can do:
```bash
$ python3.8
Python 3.8.0 (default, Oct 29 2019, 15:51:20) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print(walrus := True)
True
```
The assignment expression allows you to assign True to walrus, and immediately print the value. But keep in mind that the walrus operator does not do anything that isn’t possible without it. It only makes certain constructs more convenient, and can sometimes communicate the intent of your code more clearly.

Taking an example from 'Real Python' you can see the improvement in code readability and use in **while** loops. So anything that initialises and updates a variable. In code that asks the user for input it would look something like this:
```python
   print("Get user input program version 1")
   inputs = list()
   current = input("Type 'quit' to quit the program: ")
   while current != "quit":
       inputs.append(current)
       current = input("Type 'quit' to quit the program: ")
```
This code is less than ideal. You’re repeating the input() statement, and you are adding *current* to the list before asking the user for it. A better solution can be to use the infinite while loop, then use break to stop the program:
```python
   inputs = list()
   print("Get user input program version 1")
   while True:
       current = input("Type 'quit' to quit the program: ")
       if current == "quit":
           break
       inputs.append(current)
```
This is better, but we can make it simpler by using the *walrus* operator!
But using the *walrus* operator you can do:
```python
   inputs = list()
   print("Get user input program version 1")
   while (current := input("Type 'quit' to quit the program:")) != "quit":
       inputs.append(current)
```
## 1.5 Sockets
There are many socket programming guides and examples on Python that are written better than I can achieve! For details on Sockets [Real Python](https://realpython.com/python-sockets/#socket-api-overview) have in my opinion the best overview that I've seen. And I'll be pulling from this to provide examples

### How Were Sockets Used Before
The most basic is an echo server from *'Real Python'* shown below:
```python
#!/usr/bin/env python3

import socket

HOST = '127.0.0.1'  # Standard loopback interface address (localhost)
PORT = 65432        # Port to listen on (non-privileged ports are > 1023)

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.bind((HOST, PORT))
    s.listen()
    conn, addr = s.accept()
    with conn:
        print('Connected by', addr)
        while True:
            data = conn.recv(1024)
            print("Yasuko's server got this message: {}".format(data))
            if not data:
                break
            conn.sendall(data)
```
This shows the typical pattern of creating a socket interface which is to:
1. Create the correct type of socket (e.g. IP v4, IP v6, UNIX, etc...) and the type of protocol (stream, datagram, raw etc..).
2. Once you have the socket object you bind it to a port and address.
3. Once your socket is bound to a port and address you call the **listen()** method on it.
You are now ready to receive data from the socket.

This is shown in the [echoserver.py](https://github.com/SamsungResearchUK-IoT-Meetup/Meetup11/blob/master/socket/echoserver.py) code in our meetup repository. You can try this out by opening up to terminals, in one run the echo server with:
```bash
   />$ python echoserver.py 
   Connected by ('127.0.0.1', 47638)
```
in the other terminal connect to your echo server with telnet like:
```bash
   $/> telnet localhost 65432
   Trying 127.0.0.1...
   Connected to localhost.
```
You are now connected to your server. You can send messages by typing on the telnet client and see them pop up in the server console window. If you type 'hello world' on your telnet terminal window:
```bash
   $/> telnet localhost 65432
   Trying 127.0.0.1...
   Connected to localhost.
   Escape character is '^]'.

   hello world
   hello world
```
It should look like this on the echo server console:
```bash
   $/> python echoserver.py 
   Connected by ('127.0.0.1', 47638)
   Yasuko's server got this message: b'\r\n'
   Yasuko's server got this message: b'hello world\r\n'
```

### New Socket Interface Examples
The new sockets module on python defines [2 new functions](https://docs.python.org/3/whatsnew/3.8.html#socket) which define the 2 changes as:

**"Added create_server() and has_dualstack_ipv6() convenience functions to automate the necessary tasks usually involved when creating a server socket, including accepting both IPv4 and IPv6 connections on the same socket. (Contributed by Giampaolo Rodolà in bpo-17561.)"**

This shows two new methods **has_dualstack_ipv6()** which is used to detect a platform that is capable of detecting IPV6. The other method **create_server()** short circuits the need to do a call for bind and listen. It also applies default parameters for the type of socket to create, data buffer size and protocol supported which are AF_INET, STREAM and 1024 bytes buffer size.

You should be able to see this in the file [createServer_python3-8.py](https://github.com/SamsungResearchUK-IoT-Meetup/Meetup11/blob/master/socket/createServer_python3-8.py) which looks like:

```python
#!/usr/bin/env python3.8

import socket

HOST = '127.0.0.1'  # Standard loopback interface address (localhost)
PORT = 65433        # Port to listen on (non-privileged ports are > 1023)

with socket.create_server((HOST, PORT)) as s:
    conn, addr = s.accept()
    with conn:
        print('Connected by', (HOST, PORT))
        while True:
            data = conn.recv(1024)
            print("Yasuko's server got this message: {}".format(data))
            if not data:
                break
            conn.sendall(data)
```

You will notice all the heavy lifting is done with this line:

```python
   with socket.create_server(addr) as s:
```
The next method call is to listen on the socket. There is no need to specify stream type, address family, bind to a port and socket, or call the **listen** method. You just need to accept data on this socket. You can try this out on your local machine by opening two terminals in one terminal do:
```bash
   $\> python3.8 createServer_python3-8.py 
   Connected by ('127.0.0.1', 65433)
```
In the other terminal connect to your server using the telnet client like this:

```bash
telnet localhost 65433
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
```

Notice that you are using the **python3.8** binaries to run the script that you previously setup on your machine.

Now you can type **hello world** on your telnet client, which should be echoed back, and a print statement pushed out on your server like:

```bash
telnet localhost 65433
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.

hello wolrd
hello wolrd

``` 

On your server you should see:
```bash
   $\> python3.8 createServer_python3-8.py 
   Connected by ('127.0.0.1', 65433)
   Yasuko's server got this message: b'\r\n'
   Yasuko's server got this message: b'hello wolrd\r\n'
```
Great! You are now using the new **create_server** method used in python 3.8! :-) 


 
# Part two (5:30 – till end…)
Fun Project Work

## Anyone Pitching An Idea


## Working With One UI
The prototype now has a Wifi manager allowing it to setup as AP or connect to other Wifi networks. I'll be looking at making my microserver web pages look nice using the Samsung One UI.
You can have a look at our [setup guide](https://github.com/SamsungResearchUK-IoT-Meetup/projects/wiki/Setup-Guide) for our python platform here. To guide you through setup of the WiFi manager it's in the [WiFi project folder](https://github.com/SamsungResearchUK-IoT-Meetup/projects/tree/master/micropython/multimode-sensor/wifi). This will eventually have it's own Wiki page! At the time of writing it was not done!

Going on from this we will be using the ONE UI Samsung web framework to make our pages look nice! More info can be found [here](https://github.com/SamsungInternet/OneUI-CSS) on that project.

This is all work in progress, so IT WILL CHANGE daily and is not fully complete!

And as a reminder, the projects is on [Gitbub](https://github.com/SamsungResearchUK-IoT-Meetup/projects), we now have a [HLD](https://github.com/SamsungResearchUK-IoT-Meetup/projects/wiki/High-Level-Design) and people can track and get involved in tasks on [our KANBAN](https://github.com/SamsungResearchUK-IoT-Meetup/projects/projects/1). This is still a WIP. In case anyone has forgotten we have a ‘challenge’ to build a sensor farm in the building connecting to IoT gateways based on the Mozilla IoT Gateway. Data from the farm will be pipelined into the AI groups systems.
