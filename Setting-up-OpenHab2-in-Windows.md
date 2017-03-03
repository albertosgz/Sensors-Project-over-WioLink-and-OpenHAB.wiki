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

I will explain each file in the directory `conf`.
Here is the link to such folder in the github repository:
https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/tree/master/sample_files/oh2/conf/

### html

I've just add some new icons for the 'forecast' widget in HAP Panel.
More info [here](https://community.openhab.org/t/template-example-weather-binding/15869).

### Icons

I don't anything, all files came by default.

### items

**This file is important** since here are defined all objects used in OpenHAB2, from buttons to texts, to switches, etc.

The files is self explained enough.

### persistence

I've added the default rules:
https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/oh2/conf/persistence/rrd4j.persist

The most important are:
```
// persistence strategies have a name and a definition and are referred to in the "Items" section
Strategies {
	  // for rrd charts, we need a cron strategy
	  everyMinute : "0 * * * * ?"
    everyHour : "0 0 * * * ?"
    everyDay  : "0 0 0 * * ?"

    // if no strategy is specified for an item entry below, the default list will be used
    default = everyChange
}

Items {
	// persist all items once a day and on every change and restore them from the db at startup
    * : strategy = everyChange, everyMinute, restoreOnStartup
}
```
Since apply to all items by default, it doesn't matter their names.

### rules

All the actions to take when something happen, from change a text when a sensor changes to send alerts.

The files is self explained enough.

### scripts

No files.

### services

Some of the plugins need to be configured.
In our case, I've set up [mail.cfg](https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/oh2/conf/services/mail.cfg) and [weather.cfg](https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/oh2/conf/services/weather.cfg) only.

- mail.cfg

  The important lines are:
  ```
  hostname=smtp.gmail.com
  port=465
  username=luminosa.servers@gmail.com
  password=foobar
  from=luminosa.servers@gmail.com
  ssl=true
  ```

  To be able to send mail alerts, we are using gmail as a relay server.
  For more info, check:
  http://stackoverflow.com/questions/1783710/sending-an-email-using-commons-email-to-gmail
  https://commons.apache.org/proper/commons-email/userguide.html

- weather.cfg

  To get the forecast information, from all provider available, we choose Weather Underground, because we use their mobile app very often, and we trust in their forecast good enough.

  For the specific case of Mariapolis Luminosa, we set:
  ```
  apikey.Wunderground=1234567890
  location.mariapolisluminosa.name=hydepark
  location.mariapolisluminosa.latitude=41.783333
  location.mariapolisluminosa.longitude=-73.9
  location.mariapolisluminosa.provider=Wunderground
  location.mariapolisluminosa.language=en
  location.mariapolisluminosa.updateInterval=30
  location.mariapolisluminosa.units=us
  ```
  You can choose the location name of your preference.

  I used wikipedia to find out the geolocation coordinates of the town.
  Sure there is another better way. I am open for suggestions ;)

### sitemaps

Configured the main BasicUI, the GUI used to see all items by browser and mobile app. This configuration **not apply** to HABPanel. The HABPanel is configured in the browser itself.

The files is self explained enough.

### sounds

Came by default.

### things

Added next line to [demo.things file](https://github.com/albertosgz/Sensors-Project-over-WioLink-and-OpenHAB/blob/master/sample_files/oh2/conf/things/demo.things) to set the astro settings for Hyde Park, Mariapolis Luminosa it is.
```
astro:sun:mariapolisluminosa  [ geolocation="41.783333,-73.9", altitude=73, interval=60 ]
```

### transform

Came by default.

## Change Port of OH2 instance
Set this variable inside the start.bat file:
```
set OPENHAB_HTTP_PORT=8888
set OPENHAB_HTTPS_PORT=9999
```
Get from the [OH2 forum](https://community.openhab.org/t/changing-port-number-on-openhab-2-0/2300/45)

For further info, check out:
* https://community.openhab.org/t/changing-port-number-on-openhab-2-0/2300
* https://community.openhab.org/t/oh2-on-different-port/6180/4
* https://community.openhab.org/t/no-access-to-openhab2-via-port-8080/6080/4

## Set up myopenhab.org connection
Basically, I follow the site where OpenHAB announce the new feature: [www.myopenhab.org](http://www.myopenhab.org/)

1. The UUID and the secret files are in UserData folder of the OH2 instance.
2. Install the Add-ons "openHAB Cloud Connector" in misc tab, in the Paper UI. Then, in configuration->services->IO, configure the OpenHAB Cloud.
3. Set "openHAB Cloud Connector" mode and select the iems you want to exposed, in the menu "Items to expose to apps such as IFTTT". In my case, I choose all of them.
4. Then, in the App, go to settings, and enter "https://myopenhab.org" as a remote url and your myopenHAB account username and password as credentials.
5. I add the method `sendBroadcastNotification()` to some rule in order to get it working. And it works like a charm!

That's all!

# FAQs

## After set the sensors URL in item and rules files, I cannot connect to them, and the logs shows 'unable to find valid certification path to requested target'
If the next log came up for each items:
```
2017-02-16 16:49:24.435 [ERROR] [org.openhab.io.net.http.HttpUtil    ] - Fatal transport error: javax.net.ssl.SSLHandshakeException: sun.security.validator.ValidatorException: PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException: unable to find valid certification path to requested target
2017-02-16 16:49:24.435 [ERROR] [ab.binding.http.internal.HttpBinding] - No response received from 'https://192.168.20.39/v1/node/GroveMoistureA0/moisture?access_token=505634203823630c39f570244df6e4b5'
```

It means the certificate cannot be verified. If the certificate is self certified, that is how we did it, then cannot be verify.
The solution is to add the certificate to the java virtual machine (JVM).

1. Download the certificate to your computer. In our example we downloaded it with Firefox (see below the link which explain it), in our Desktop folder.
2. Then, added into the Java Virtual Machine key store.
```
Microsoft Windows [Version 10.0.14393]
(c) 2016 Microsoft Corporation. All rights reserved.

C:\WINDOWS\system32>cd ..

C:\Windows>cd ..

C:\>cd "Program Files (x86)"

C:\Program Files (x86)>cd Java

C:\Program Files (x86)\Java>cd jre1.8.0_121

C:\Program Files (x86)\Java\jre1.8.0_121>cd bin

C:\Program Files (x86)\Java\jre1.8.0_121\bin>keytool -keystore ..\lib\security\cacerts -import -alias sensors.server -file "C:\Users\Luminosa Maintenance\Desktop\sensors_server_certificate.crt"
Enter keystore password:
Owner: EMAILADDRESS=luminosa.servers@gmail.com, CN=192.168.20.118, OU=Maintenance Team, O=Mariapolis Luminosa, L=Hyde Park, ST=NY, C=US
Issuer: EMAILADDRESS=luminosa.servers@gmail.com, CN=192.168.20.118, OU=Maintenance Team, O=Mariapolis Luminosa, L=Hyde Park, ST=NY, C=US
Serial number: dbf6d91bd7472812
Valid from: Wed Feb 15 11:30:40 EST 2017 until: Thu Feb 15 11:30:40 EST 2018
Certificate fingerprints:
         MD5:  CD:A9:3A:0D:C6:93:55:F9:F2:90:17:5C:C9:1A:B6:D0
         SHA1: 50:03:3A:05:E4:00:E3:E5:3C:A9:AB:B0:F4:F2:05:45:CD:FE:A2:06
         SHA256: B4:99:9E:43:A0:20:DF:76:61:8F:37:50:BA:89:6D:FC:E5:04:58:D3:93:8A:6E:E9:09:7B:16:80:97:CC:4C:17
         Signature algorithm name: SHA256withRSA
         Version: 3

Extensions:

#1: ObjectId: 2.5.29.35 Criticality=false
AuthorityKeyIdentifier [
KeyIdentifier [
0000: B1 79 D5 FE 2C F0 1F D2   95 78 70 72 89 ED 3D 75  .y..,....xpr..=u
0010: EC DB 6B AA                                        ..k.
]
]

#2: ObjectId: 2.5.29.19 Criticality=false
BasicConstraints:[
  CA:true
  PathLen:2147483647
]

#3: ObjectId: 2.5.29.14 Criticality=false
SubjectKeyIdentifier [
KeyIdentifier [
0000: B1 79 D5 FE 2C F0 1F D2   95 78 70 72 89 ED 3D 75  .y..,....xpr..=u
0010: EC DB 6B AA                                        ..k.
]
]

Trust this certificate? [no]:  yes
Certificate was added to keystore

C:\Program Files (x86)\Java\jre1.8.0_121\bin>
```
3. And finally restart the OpenHab2 instance.
3.1. Close the window
3.2. `Run start.bat`

Check out next links to know more about it.
* http://superuser.com/questions/97201/how-to-save-a-remote-server-ssl-certificate-locally-as-a-file
* https://docs.oracle.com/javase/tutorial/security/toolsign/rstep2.html
* http://stackoverflow.com/questions/6908948/java-sun-security-provider-certpath-suncertpathbuilderexception-unable-to-find

## Where to check out the logs

The logs are in subfolders of OpenHAB folder. In:
* `\userdata\logs\events.log`
* `\userdata\logs\openhab.log`
