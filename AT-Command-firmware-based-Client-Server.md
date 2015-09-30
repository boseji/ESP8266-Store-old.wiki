## 1.0 Init

First use the method [Bootloader]() section to load the *AT-Firmware* as detailed. This would enable the **ESP8266 module** to be able to interact using the *AT-Firmware*. 

In this section we would be using 3 different types of methods to interact with the **ESP8266 module** having the *AT-Firmware*.

*   Using [HW-group **Hercules** SETUP utility](http://www.hw-group.com/products/hercules/index_en.html) _version 3.2.8_ currently on a Windows 7 client

*   Using [**Python 2.7**](https://www.python.org/downloads/release/python-2710/) with [*pyserial*](https://pypi.python.org/pypi/pyserial/2.7) and [*socket*](https://docs.python.org/2/library/socket.html) library (can be on Linux or Windows) we use Windows 7

*   Using **Netcat** utility for [Windows 7](https://eternallybored.org/misc/netcat/) and Linux (available by default)

***

##### 1.1 Notes for HW-group **Hercules** SETUP utility

After copying the HW-group **Hercules** SETUP utility to direction on first run it would request for **Permissions to connect to Network** make sure to give permission to access both ***Public Networks*** and ***Private Networks*** (closed group). This would help it to be used for diagnostics.

***

##### 1.2 Notes for Python

While installation of Python on Windows one needs to **turn on the check-box** that specifies <u>*python directory needs to be added to PATH*</u> this would help in making **pip** to work right off the command line.

After the Installation is done its time to install the libraries type the following command:

    pip install pyserial

This would install the package *pyserial* from the internet.

***

##### 1.3 Notes for NetCat on Windows

Make sure the correct version of the *netcat* is installed as per the Windows version (64-bit or 32-bit). 

Also make sure that the **nc.exe** file is accessible by PATH so that the command line can be used to call this utility.

***

## 2.0 Lets Begin - Serial Config

Connect you module to the PC using the serial connection as detailed in the [Bootloader]() sections.

Open the *Serial port* terminal of your choice with the following configuration

* BAUD: 115200

* Data Size: 8 bit

* Parity: None

* Handshake: Off

* Line End: CR+LF (For AT-Commands)

We prefer to use the *HW-group Hercules SETUP utility* on the Windows 7 target where we created this tutorial.

Here is the configuration picture For serial settings: and right-clicked config):

![Hercules Configuration1](https://github.com/boseji/ESP8266-Store/raw/master/images/SerialConfig1-hercules.PNG)

Here is the configuration picture For right-clicked End of line config:

![Hercules Configuration2](https://github.com/boseji/ESP8266-Store/raw/master/images/SerialConfig2-hercules.PNG)


Now **Open** the *Serial Port* with the above configuration.


## 2.1 ESP8266 module as Server *(PC as Client)*

In normal cases using a SoftAP on the *ESP8266 module* is better but we are going to **Join** the ESP into our wireless network and then perform this experiment.

#### 2.1.1 ESP8266 module configuration as Server

First we need to make sure that the module is in the initialized state.

    AT+RST

This would reset the module and wait till the `ready` prompt appears.

Next we need to join the Wireless network so give the command:

    AT+CWMODE=1
    
    OK
    AT+CWJAP="SSID","password"
    WIFI CONNECTED
    WIFI GOT IP

The first one would configure the *ESP8266 module* as an **Station** which means it can connect to the Wireless network but will not host a **SoftAP** of its own. 

The second command helps to connect the wireless network `"SSID"` with the password as `"password"` (of course without quotes). The last two status lines `WIFI CONNECTED` and `WIFI GOT IP` are only shown if connection attempt to the wireless network was successful.

Next we need to configure the number of connections supported:

    AT+CIPMUX=1

This would help us to *host multiple clients* on the same *ESP8266 module* the **maximum number being 4** as of now.

Finally lets know our IP address of the *ESP8266 module* that it obtained from the wireless network:

    AT+CIFSR
    +CIFSR:STAIP,"192.168.1.4"
    +CIFSR:STAMAC,"18:fe:34:f5:12:23"
    
    OK

The first response `STATIP` is the **IP address** of the *ESP8266 module* and second response `STAMAC` is the **Station MAC Address**. The IP address would be handy for connecting to the *ESP8266 module* from **PC**.

Next step is to host the Server we would use the port **1001** for *ESP8266 module*

    AT+CIPSERVER=1,1001
    
    OK

The command contains two parts : first being the *Flag 1* to **Start Server** and second `1001` is the port number on which the server would *listen*. Once this is done we are ready to begin our next steps on the PC.

#### 2.1.2 PC Side configuration using *HW-group Hercules SETUP utility*

![Hercules Client](https://github.com/boseji/ESP8266-Store/raw/master/images/Client-Hercules.png)

Configure the **IP address** and **Port** properly as stated in the earlier [*section 2.1.1*](https://github.com/boseji/ESP8266-Store/wiki/AT-Command-firmware-based-Client-Server#211-esp-module-configuration-as-server).

On pressing the **Connect** button it would make the Connection show the message

    Connecting to 192.168.1.4 ...
    Connected to 192.168.1.4

And one the *ESP8266 module* Serial port side it would show

    0,CONNECT

This means that one node is connected to the *ESP8266 module*

We will keep this session open for later use. Next lets do the same using NetCat.


#### 2.1.3 PC Side configuration using *NetCat* on Linux

Give this command to start the connection with terminal attached:

    nc 192.168.1.4 1001

In this command there are two parts **IP Address** for the *ESP8266 module* and the **Port** opened on *hosted Server*

And one the *ESP8266 module* Serial port side it would show

    1,CONNECT

This means that two nodes are connected to the *ESP8266 module* keeping in mind we also have a Windows machine connected to the *ESP8266 module* from the previous [section 2.1.2](https://github.com/boseji/ESP8266-Store/wiki/AT-Command-firmware-based-Client-Server#212-pc-side-configuration-using-hw-group-hercules-setup-utility).

#### 2.1.4 Using Python as Client

For python we can directly do this via the *python console* to do the most:
```python
    >>> import socket
```
Instantiate the *socket* package.

Next lets create a socket instance:
```python
    >>> sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
```
This would create the object for the *socket* type for communication

Finally to start the link:
```python
    >>> sock.connect(('192.168.1.4',1001))
```
In order to prepare the connection a tuple containing `(<Ip address>,<port>)` is prepared to initiate the client side connection.

And on the *ESP8266 module* Serial port we get:

    2,CONNECT

This means that three nodes are connected to the *ESP8266 module* keeping in mind we also have a Windows machine & linux machine with NetCat connected to the *ESP8266 module* from the previous [section 2.1.2](https://github.com/boseji/ESP8266-Store/wiki/AT-Command-firmware-based-Client-Server#212-pc-side-configuration-using-hw-group-hercules-setup-utility) and [section 2.1.3](https://github.com/boseji/ESP8266-Store/wiki/AT-Command-firmware-based-Client-Server#213-pc-side-configuration-using-netcat-on-linux) .

Its time now to send some data to the Clients one by one of course - **as broadcast is not possible in ESP8266 module**.

#### 2.1.4 Send data from *ESP8266 module* to its Clients

In order to send data we will have an invisible command this time:

    AT+CIPSEND=0,5

    OK
    > 
    Recv 5 bytes

    SEND OK

In this command there are 3 parts. 

First would be the command spec `AT+CIPSEND=<Connection ID>,<Bytes>`, in this case the `Connection ID:0` which is our *HW-group Hercules SETUP utility*. 

Next part comes after `>` prompt where we type the words `Hello` containing 5 bytes and the same is received on the other side on the Hercules Terminal as

    Hello

This was our first transmission.

Next lets try the same to the Client `ID:2` which is the **NetCat** tool on Linux

    AT+CIPSEND=1,5

    OK
    > 
    Recv 5 bytes

    busy s...

    SEND OK

Some times you might see the `busy s...` message also which means that the *ESP8266 module* was busy in sending the data and you pressed **enter** key or tried to **command** the *ESP8266 module* or pressed additional keys.

And we Receive on **NetCat** prompt:

    Hello

Finally its time to check for **Python**.

In Python we need to specify the number of bytes to be received and we know that already `5` bytes
```python
    >>> data = sock.recv(5)
```
Next on the *ESP8266 module* side we do:

    AT+CIPSEND=2,5

    OK
    > 
    Recv 5 bytes

    SEND OK

Finally we would need to see what data received on Python side:
```python
    >>> data
    'Hello'
    >>> sock.close()
```
The last line in the python console closes the *Socket* as there is no more data to be received.

This concludes the demonstration of the different clients connecting to **ESP8266 module**.

***

##### 2.1.5 Note ESP8266 module Server Disconnect Problem

One might notice that the Client side connections might get closed. You get to see the message on *ESP8266 module* serial port as `0,CLOSED`. This means the client has either stopped the connection or timed out.
The default time out would be `180 seconds`. This can be changed using the command `AT+CIPSTO=<Time>` where `<Time>` is **TCP server timeout** in range **0~7200 seconds**.

***

## 2.2 ESP8266 module as Client *(PC as Server)*

Interestingly switching from client to Server is very easy. In fact this can be done at tandem given that all the TCP connections are closed. One easy way around is to reset the *ESP8266 module* using the `AT+RST` command.