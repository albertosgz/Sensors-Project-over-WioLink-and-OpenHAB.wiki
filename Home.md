# Sensors Project over WioLink and OpenHAB2
Documentation and configuration files to get ready a Monitorization tool using WioLink boards and OpenHAB software

## Overview
Many buildings are not look after during winter due to no availability of workers to take care on them.
Them, the Maintenance Team needs sensors which can help, through alarms, to take care in case of freeze tubes or water leaks.

### Goals
- Monitor the temperature: Install sensors in inhabitated buildings.
- Check water leaks: Install sensors in places tending to leak.
- Send alerts: Send mail alerts if a threshols is over.
- Control panel: To have a panel to check values and historics.
- Cheap components.

## Installation Procedure

The procedure to install the system are basically two: Install WioLink Server, and then OpenHAB2 server. They are independent one another. But we usually install first WioLink Server to get ready the sensors, and thereby we have a real platform to start testing in OpenHAB2.

1. [Install WioLink Server](WioLink-Server-Installation.md)
2. [Install OpenHAB2](Setting-up-WioLink-server-in-Windows.md)

### WioLink Server, sensors platform
The system selected to monitor the different situations is the [wio link board with grove sensors](https://github.com/Seeed-Studio/Wio_Link). We choose them because:
- are open source and open hardware,
- which allow us to have control and customize them according our needs,
- allow OTA confituration
- have a wide range of sensors and actuators available

### OpenHAB2, control panel
The software who store the values, the historic, and send alerts in case, is [OpenHAB](http://www.openhab.org/).
Is open source and allow many different customization. It has also an [iOS](https://itunes.apple.com/us/app/wio-link/id1054893491?mt=8) and [Android](https://play.google.com/store/apps/details?id=cc.seeed.iot.ap) app.

### Design
```
                   reads               +----------+
     +---------+   periodically        | Sensors  |
     | OpenHAB |---------------------->|  Server  |
     +---------+                       +----------+
         ^ |                                |
read     | | send                           |
historic | | alerts                         |
         | \/                               |
   +------------+                      +----------+
   |    user    |                      |  Sensor  |
   | (web, app) |                      +----------+
   +------------+
```

### Some screenshot

- Building 1 panel

[[https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/screenshots/building1.jpg|alt=Building 1 panel]]

- Main menu overview

[[https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/screenshots/main%20menu%20overview.jpg|alt=Main menu overview]]

[[https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/screenshots/main%20menu%20overview2.jpg|alt=Main menu overview (forecast)]]

- API web to test boards

[[https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/screenshots/sensors%20api.jpg|alt=Board API to testing]]

Usefull to copy the URLs into the OpenHAB2 items and rules settings.

- Touchscreen sample of building 2

[[https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/screenshots/touchscreen%20building2.jpg|alt=Touchscreen sample of building 2]]

Intended to be displayed in some touchscreen.
