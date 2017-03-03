# WioLink Server

In order to setup the boards and sensors through WioLink, we need to setup our own server. This servs the firmware necessary to run the sensors and actuators, and acts as a proxy between them and other platforms, such as OpenHAB2.

For more information about WioLink boards and their sensors available, refers to their web pages:

- http://wiki.seeed.cc/Wio_Link/
- http://wiki.seeed.cc/Grove_System/

## Installation Procedure

We detailed two ways to install, one for each platform we need in our organization: Windows and Linux.

We first tried Windows, but for some reason we don't know, it didn't work as expected. We were able to connect to the sever via APP, but we couldn't setup the boards. So we gave up and set a new Linux to install it.

There is available a global server maintained by Seed team, but they said is just for testing purpose, and then they don't ensure their 100% availability.

Here it is the procedure to install on Linux:

- [WioLink Server over Linux](Setting-up-WioLink-server-in-Linux-16.04.md)

I put the link to the Windows installation procedure too, but keep in mind is just experimental:

- [WioLink Server over Windows](Setting-up-WioLink-server-in-Windows.md)
