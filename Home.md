# Sensors Project over WioLink and OpenHAB2
Documentation and configuration files to get ready a Monitorization tool using WioLink boards and OpenHAB software

## Overview
Many buildings are not look after during winter due to no availability of workers to take care on them. 
Them, the Maintenance Team needs sensors which can help, through alarms, to take care in case of freeze tubes or water leaks.

## Goals
- Monitor the temperature: Install sensors in inhabitated buildings.
- Check water leaks: Install sensors in places tending to leak.
- Send alerts: Send mail alerts if a threshols is over.
- Control panel: To have a panel to check values and historics.

## Specifications

### Sensors
The system selected to monitor the different situatios is the [wio link board with grove sensors](https://github.com/Seeed-Studio/Wio_Link). We choose them because:
- are open source and open hardware, 
- which allow us to have control and customize them according our needs,
- allow OTA confituration
- have a wide range of sensors and actuators available

## Control Panel
The software who store the values, the historic, and send alerts in case, is [OpenHAB](http://www.openhab.org/).
Is open source and allow many different customization. It has also an [iOS](https://itunes.apple.com/us/app/wio-link/id1054893491?mt=8) and [Android](https://play.google.com/store/apps/details?id=cc.seeed.iot.ap) app.

## Design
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






