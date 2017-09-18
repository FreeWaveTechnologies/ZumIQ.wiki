There are three different ways to login to the ZumIQ-enabled Z9-P Series device:

* [Serial Connection](#serial-connection) using the Micro-USB port on the Z9-P/PE.
* [SSH Connection](#ssh-connection) via network (either Ethernet connection or over-the-air).
* [Website](#website) via network (either Ethernet connection or over-the-air).

When logging in via Serial or SSH connections, the choice of user name will determine the shell that you have access to:

**User Name** | **Default Password** | **Account Type**     | **Shell**                                                      
------------- | -------------------- | -------------------- | ---------
admin         | admin                | Device Administrator | **[[ZumLink CLI|ZumLink-CLI]]**                                
devuser       | devuser              | App Developer        | **[[Linux Environment|Linux-Environment]]**     
        
**NOTE:** The "devuser" account has all the privileges of the "admin" account.

### Serial Connection

To use the serial connection, use a serial terminal application. [Tera Term](http://ttssh2.osdn.jp/index.html.en) and [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) are popular at FreeWave.

**1.** Connect a Micro-USB cable between your computer and the Z9-P/PE.

**2.** Configure your serial terminal application with the following parameters:

Parameter     | Value
------------- | -----
Baud Rate     | 115200
Data Bits     | 8
Parity        | None
Stop Bits     | 1
Flow Control  | None

**3.** Login with the user name "**devuser**" to enter the **[[Linux Environment|Linux-Environment]]** Bash shell, or login with the user name "**admin**" to enter the **[[ZumLink CLI|ZumLink-CLI]]**.


### SSH Connection

To use the SSH connection, use an SSH terminal application. [Tera Term](http://ttssh2.osdn.jp/index.html.en) and [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/) also provide this functionality, or use the **ssh** command line utility if it is installed on your system.

**1.** Ensure that the Z9-P/PE is on a subnet reachable from your computer. This can be done either by changing the network settings of your computer (if connected directly via an Ethernet cable), or by changing the network settings of the Z9-P/PE itself. Refer to the [ZumLink Z9-P/Z9-PE User Manual](http://support.freewave.com/knowledge-base/z9-pe-user-manual/) for more information.

**2.** Verify that you have a network connection to the Z9-P/PE (this example assumes that the computer has an IP address in 192.168.111.* subnet and the radio is using the default IP address of 192.168.111.100):
```powershell
    C:\demo> ping 192.168.111.100

    Pinging 192.168.111.100 with 32 bytes of data:
    Reply from 192.168.111.100: bytes=32 time<1ms TTL=64
    Reply from 192.168.111.100: bytes=32 time<1ms TTL=64
    Reply from 192.168.111.100: bytes=32 time<1ms TTL=64
    Reply from 192.168.111.100: bytes=32 time<1ms TTL=64

    Ping statistics for 192.168.111.100:
        Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
    Approximate round trip times in milli-seconds:
        Minimum = 0ms, Maximum = 0ms, Average = 0ms
    C:\demo>    
```
**3.** Login with the user name "**devuser**" to enter the **[[Linux Environment|Linux-Environment]]** Bash shell, or login with the user name "**admin**" to enter the **[[ZumLink CLI|ZumLink-CLI]]**.  If using the **ssh** command line program, the syntax is as follows:
```powershell
    C:\demo> ssh devuser@192.168.111.100
    devuser@192.168.111.100's password:
    devuser@freewave-ib:~$
```

### Website

Each ZumLink Z9-P Series devices includes a configuration and management website. To reach it, navigate to `http://<device-ip-address>` in a web browser.

The details are covered in the **[[Website|Website]]** page.



    
