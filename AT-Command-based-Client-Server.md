First use the method [AT-Bootloader]() section to load the *AT-Firmware*. This would enable the **ESP module** to be able to interact using the *AT-Firmware*. 

In this section we would be using 3 different types of methods to interact with the **ESP module** having the *AT-Firmware*.

*   Using [HW-group **Hercules** SETUP utility](http://www.hw-group.com/products/hercules/index_en.html) _version 3.2.8_ currently on a Windows 7 client

*   Using [**Python 2.7**](https://www.python.org/downloads/release/python-2710/) with [*pyserial*](https://pypi.python.org/pypi/pyserial/2.7) and [*socket*](https://docs.python.org/2/library/socket.html) library (can be on Linux or Windows) we use Windows 7

*   Using **Netcat** utility for [Windows 7](https://eternallybored.org/misc/netcat/) and Linux (available by default)

***

##### Notes for HW-group **Hercules** SETUP utility

After copying the HW-group **Hercules** SETUP utility to direction on first run it would request for **Permissions to connect to Network** make sure to give permission to access both ***Public Networks*** and ***Private Networks***(closed group). This would help it to be used for diagnostics.

***

##### Notes for Python

While installation of Python on Windows one needs to **turn on the check-box** that specifies <u>*python directory needs to be added to PATH*</u> this would help in making **pip** to work right off the command line.

After the Installation is done its time to install the libraries type the following command:

    pip install pyserial

This would install the package *pyserial* from the internet.