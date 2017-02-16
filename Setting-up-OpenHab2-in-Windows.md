# OpenHAB Management

These are the versions I'm used:
* openHAB Rest API Version: 0.9.0.b4
* HABDroid version: 1.8.0.5
* Windows 10

## Install OpenHAB
Dowload OpenHAB zip package
http://www.openhab.org/downloads.html

## Configure OpenHAB for windows
http://docs.openhab.org/installation/windows.html

## Install Addons
### Actions
* Mail actions
* Transformations
* JSONPath transformation

### MISC
* OpenHAB Cloud

## Set up the items and rules
TODO

## Change Port of OH2 instance
TODO

## Set up myopenhab.org connection
Basically, I follow the site where OpenHAB announce the new feature: [www.myopenhab.org](http://www.myopenhab.org/)

1. The UUID and the secret files are in UserData folder of the OH2 instance.
2. Install the Add-ons "openHAB Cloud Connector" in misc tab, in the Paper UI. Then, in configuration->services->IO, configure the OpenHAB Cloud.
3. Set "openHAB Cloud Connector" mode and select the iems you want to exposed, in the menu "Items to expose to apps such as IFTTT". In my case, I choose all of them.
4. Then, in the App, go to settings, and enter "https://myopenhab.org" as a remote url and your myopenHAB account username and password as credentials.
5. I add the method `sendBroadcastNotification()` to some rule in order to get it working. And it works like a charm!

That's all!
