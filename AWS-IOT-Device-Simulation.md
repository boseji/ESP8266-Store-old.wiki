# Simulating an AWS IoT Node with mqtt-spy

In order the test the cloud solution before deployment, one needs to test out various aspects and stimuli for a given use-case requirement. 

[__AWS-IoT Framework__][l1] provides a secure device level connectivity to the __MQTT Broker__ in the Cloud.

There are missing pieces in the documentation of How to connect to the __AWS IoT service__. 
The way in which TLS is expected to operate or how one needs to use the keys is not clearly explained.
Hence this leads to confusion. This document attempts to disambiguate the connectivity options.

One of the Important Missing links is that of the Root certificate `root-cert.pem`:

[VeriSign-Class%203-Public-Primary-Certification-Authority-G5.pem][l2]

This is mandatory to provide the TLS security. So this needs to be [*downloaded*][l2] in every
IoT device that needs to be authenticated and talk to the __AWS IoT__ Cloud.

In this document we proceed from creating a new Device to Actually 
simulating the connect to Cloud using ___mqtt-spy___.
Most of this document is inspired by the original [AWS-IoT for Raspberry Pi article][i3], 
however here the focus is on simulation rather than actual device operation.

## AWS IoT Device Creation :baby: 

If one visits the First time to the AWS IoT Page, here is how it looks like:

![Get Started][ai1]

Select the __Get Started__ option to Begin.

#### 1. Create A Device

![Create 1][ai2]

Click on the New Device

![Create 2][ai3]

Enter the Name of the Device and Confirm.

![Create 3][ai4]

![Create 4][ai5]

#### 2. Configure Device

Clicking on the Device itself bring open the __Info Pane__ which contains specifics of the selected IoT device.

![Configure 1][ai6]

Click to actually create the device instance by *Connecting a Device* button.

![Configure 2][ai7]

First select the Choice as __Embedded C__ to get the __Generate Certificate__ Button to appear.
The reason Embedded C is selected as it gives the needed configuration information in one
place. Next click on the __Generate Certificate__ Button.

![Configure 3][ai8]

Wait for the Security Key download screen to Appear. All the generated Keys need to stored in safe place.
Typically these reside in the embedded MCU's Flash memory. For Simulation purpose we store them on the PC in
a directory.

![Configure 4][ai9]

#### Make sure to Download the [Root-Cert][l2] Needed for the TLS authentication along with the above files.

There should be 4 Files after this Namely:

 * `VeriSign-Class 3-Public-Primary-Certification-Authority-G5.pem` = Root Certificate of AWS IoT for TLS

 * `xxxxxxxxxx-certificate.pem` = Client Certificate for TLS

 * `xxxxxxxxxx-private.pem.key` = Client Private Key for TLS (Non-Encrypted)

 * `xxxxxxxxxx-public.pem.key` = Client Public Key

#### 3. Click to Continue for Device Config information

![Device Info][ai10]

In this we have the following Inputs:

  * __AWS IoT Broker URI__ used by the Device to establish connection with the Cloud

  * __AWS IoT Port__ its important to note this as its not the default one.

  * __AWS IoT Key file names__ used for TLS encrypted communications

This info would later used to configure the ___mqtt-spy___ tool.


## mqtt-spy tool and AWS IoT Connection Simulation

#### 1. Add a New Connection

![New Connection][i1]

![Connection Select][i2]

#### 2. Configure the Connection

Now use the Earlier noted info about the __Broker URI__.
Make sure to Add the `:8883` postfix to the __Broker URI__ as __AWS IoT__ Support different port number.
Also make sure that the Client ID is same as the Device name created.

![Connection Config 1][i3]

#### 3. Add Security

Here after making the TLS selection as shown, all the important files needs to be mapped.

  * CA certificate file = Root CA = `VeriSign-Class 3-Public-Primary-Certification-Authority-G5.pem`

  * Client certificate File = `xxxxxxxxxx-certificate.pem`

  * Client key file = `xxxxxxxxxx-private.pem.key`

  * Client key password = though there is not password as mentioned in the key file still entering some thing else in the filed helps to keep the operation consistent.
  
  * Client key in PEM format = True

![Security Config][i4]

#### 4. Testing out the connectivity

![Successful Connection][i5]


  [l1]: https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html
  [l2]: https://www.symantec.com/content/en/us/enterprise/verisign/roots/VeriSign-Class%203-Public-Primary-Certification-Authority-G5.pem
  [i3]: https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-sdk-node.html
  [ai1]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT-first-visit.png
  [ai2]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT01.PNG
  [ai3]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT02.PNG
  [ai4]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT03.PNG
  [ai5]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT04.PNG
  [ai6]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT05.PNG
  [ai7]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT06.PNG
  [ai8]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT07.PNG
  [ai9]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT08.PNG
  [ai10]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/AWS-IOT09.PNG
  [i1]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture13.PNG
  [i2]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture14.PNG
  [i3]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture15.PNG
  [i4]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture16.PNG
  [i5]: https://github.com/boseji/ESP8266-Store/raw/master/images/Wiki_images/Capture17.PNG