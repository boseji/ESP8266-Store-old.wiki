# Pocket Guide to MQTT Tool : mqtt-spy

There are many tools out there that allow the configuration and testing of MQTT based application.
Initially this might seam confusing for many as its a difficult to make a choice.

In this document the focus would be on a particular tool [__mqtt-spy__][l1]

## mqtt-spy

Here is what the offical detail says:

> mqtt-spy is an open source utility intended to help you with monitoring activity on MQTT topics.     It's been designed to deal with high volumes of messages, as well as occasional publications.
    
> mqtt-spy is a JavaFX application, so should work on any operating system with an appropriate version of Java 8 installed. It's been tried on various Linux distributions (Mint, Ubuntu, RedHat) and Windows 7/8.
    
It works using *Java 7* or greater one may need to install the latest [___JVM___][l2] to run this.
And that's the best part, this tool can run on any OS as long as the [__JVM__][l2] is available for that OS platform. 

In this document we would be using a *Windows 7* target machine with Internet connected over *Wi-Fi*.

### Screen Shots

![Initial Screen Without Settings][i1]

## Download

Somehow the download link is not in the same Wiki:

[https://github.com/kamilfb/mqtt-spy/wiki/Downloads](https://github.com/kamilfb/mqtt-spy/wiki/Downloads)

Here is the Detailed Wiki for __Usage Info__ and __Advanced topics__:

[https://github.com/kamilfb/mqtt-spy/wiki](https://github.com/kamilfb/mqtt-spy/wiki)


## Configuration

For the ___mqtt-spy___ to work properly the local settings need to saved.

#### 1. Create Local Settings

![Click on the Settings][i2]

![Settings Window][i3]

![Create the Settings][i4]

#### 2. After Successful Confirmation

![Configured Settings][i5]



## First Connection :+1: `iot.eclipse.org`

In order to test the MQTT operation, the easiest platform 
is the [*Eclipse Foundation's*][l3] own __MQTT server__.

This server runs on the same name as the website `iot.eclipse.org` on Socket `1883`.
These are generally the defaults on the ___mqtt-spy___.

Lets now look at the Steps to Create A connection to [*Eclipse Foundation's* __MQTT server__][l3]

#### 1. Click here on the main window of ___mqtt-spy___

![Add Connection][i6]

#### 2. Connection Configuration

![New Config Connection][i7]

#### 3. Set the *Eclipse Foundation's* __MQTT server__

![Eclipse MQTT Connection][i8]

#### 4. Connect to the Broker

![Connect to Broker][i9]

#### 5. Successful Connection

![Success Eclipse MQTT Connection][i10]


## Secure connection to :lock: `iot.eclipse.org`

The *Eclipse Foundation's* __MQTT server__ also provides a encrypted channel for MQTT. Though this is not completely secure but its helpful to test how a *TLS* connection would look like. There are other document consisting of connection with ___AWS-Iot Network___ which would deal a bit deeper into this.

#### Just small Changes in Settings

![Secure Settings][i11]

#### Successful Secure Connection

![Success Secure Eclipse MQTT Connection][i12]


   [l1]: https://github.com/eclipse/paho.mqtt-spy/wiki
   [l2]: https://www.java.com/en/
   [l3]: http://iot.eclipse.org/
   [I1]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture01.PNG
   [I2]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture02.PNG
   [I3]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture03.PNG
   [I4]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture04.PNG
   [I5]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture05.PNG
   [I6]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture06.PNG
   [I7]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture07.PNG
   [I8]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture08.PNG   
   [I9]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture09.PNG   
   [I10]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture10.PNG   
   [I11]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture11.PNG   
   [I12]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture12.PNG   

