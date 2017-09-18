To facilitate app development, a semi-privileged **devuser** account is available on the Z9-PE-DEVKIT when the "Custom Apps" license has been applied. Logging in with this account will take you to a Linux Bash shell prompt. (See the **[[Logging In|Logging-In]]** page for details on logging in).

The developer environment is based on Debian Linux. In general, documentation, procedures, how-tos, etc. that apply to Debian Linux and its variants will also apply to the IPR development environment. Notable differences are listed below.

The developer filesystem is a sandboxed environment distinct from the core system. It is open for read/write by the app developer using **sudo** as needed. All applications, libraries, config files, etc. should be placed within this filesystem. The purpose of notable directories is listed below.

#### Contents

* [Home Directory](#home-directory)
* [/home/devuser/bin Helper Scripts](#home-devuser-bin-helper-scripts)
* [PTP Directory](#ptp-directory-files)
* [Manually Accessing the ZumLink CLI](#manually-accessing-the-zumlink-cli)
* [Programmatically Accessing the ZumLink CLI](#programmatically-accessing-the-zumlink-cli)

--------------------------------------------------------------------------------

### Home Directory

**/home/devuser**
- The home directory of the **devuser** account.

**/home/devuser/apps**
- The recommended location for installing custom user applications.

**/home/devuser/apps/template**
- Example of what an app directory should look like.
- Contains a sample **run** script that can be used to launch the application if following the automatic service startup procedure described in **[[App Setup|App-Setup]]**.

**/home/devuser/service**
- The location for service links that support automatic app startup. (See **[[App Setup|App-Setup]]** for more information.)

**/home/devuser/bin**
- Contains optional helper scripts that bundle package installation and service setup for some common tools or platforms. They are intended to be used to jump start development, but should not be considered to be authoritative.

### /home/devuser/bin Helper Scripts

**add-service.sh**
- Automates the creation of a service directory and run script for an existing app.
- See **[[App Setup|App-Setup]]** for an example.

**install-buildtools.sh**
- Installs compilers and other build toolchain programs and libraries.

**install-essentials.sh**
- Installs common tools that are useful to developers.

**install-mosquitto.sh**
- Installs the [Mosquitto](https://mosquitto.org/) MQTT broker service.

**install-mysql.sh**
- Installs the [MySQL](https://www.mysql.com/) database engine service.

**install-node-red.sh**
- Configures the [Node-RED](https://nodered.org/) service to run at startup. (Node-RED is included in the developer environment but is not enabled by default).
- Node-RED will be available at the default location of http://\<ip address\>:1880

**install-node.sh**
- Installs [Node.js](https://nodejs.org/en/) v6.

**install-node8.sh**
- Installs [Node.js](https://nodejs.org/en/) v8.

**install-npm-modules.sh**
- Installs a starter pack of Node-RED modules, including serial, Modbus, dashboard, and MySQL support, among others.

**NOTE:** Sometimes this script will fail the first time it is run with "ENOTFOUND" errors. This is due to an issue with the "serialport" module. Should this occur, running the script a second time will resolve the issue.

**install-openPLC**
- Installs [Open PLC](http://www.openplcproject.com/).

**setdate.sh**
- Utility script that will ensure that the system date is set properly by contacting a network time server. (The Z9-PE does not maintain the system date through a power cycle, and must resync with a network time server after a cold boot.)

NTP is configured by default within the **[[ZumLink CLI|ZumLink-CLI]]** to contact a network time server, so this script is useful only if the default behavior is disabled and you want set up NTP directly.

### PTP directory

**/ptp**
- This is the directory that the user sees as the "ZumLink-##########" PTP device when connected to a computer via a USB cable.
- Is is also the location that files are uploaded to via the "File Upload" tab in the website, and the location of files displayed in the "User Data - Drag and Drop Files" tab of the website.
- See **[[Transfer Files|Transfer-Files]]** for more information on using this directory to upload or download files to the unit.
- Files placed in here with extensions recognized by the device will be automatically be processed. These file extensions are:

| **Extension**  | **File Type**                    |
| -------------- | -------------------------------- |
| .pkg; .pkg.txt | Interface board firmware updates |
| .cfg; .cfg.txt | Configuration changes            |
| .fcf; .fcf.txt | Radio module firmware updates    |

The purpose of the individual files is discussed in more detail in the [ZumLink Z9-P/Z9-PE User Manual](http://support.freewave.com/knowledge-base/z9-pe-user-manual/).

### PTP directory Files

**/ptp/boot_results.txt**
- Shows the firmware version the device booted and is currently running.

**/ptp/config.txt**
- Shows the state of all configurable parameters of the device.

**/ptp/fw_upgrade_result.txt**
- Shows the status of a device firmware upgrade, if one has occurred.

**/ptp/help.txt**
- Describes CLI commands and configurable parameters of the device.

**/ptp/layout.txt**
- A YAML-formatted definition of configurable parameters for use by management applications.

**/ptp/result.txt**
- If present, Contains the results of any configuration changes made by copying a .cfg or .cfg.txt file into the **ptp** directory.

**/ptp/sys_info.txt**
- Contains device identity properties.


### Manually Accessing the ZumLink CLI

If logged in as "devuser", you can access **[[ZumLink CLI|ZumLink-CLI]]** functionality in two ways.

**1.** Execute the **cliBridge** command with NO arguments. This will launch the interactive ZumLink CLI, providing behavior identical to logging in directly as **admin**:

    devuser@freewave-ib:~$ cliBridge
    FreeWave Shell
    >

**2.** Execute the **cliBridge** command with a CLI argument, for example "**cliBridge txPower**". This will execute the CLI command, print the results to stdout, and return to the Bash shell:

    devuser@freewave-ib:~$ cliBridge txPower
    FreeWave Shell
    >txPower
    radioSettings.txPower=27dbm
    RESULT:0:OK
    >exit
    devuser@freewave-ib:~$

**NOTE:** The ZumLink CLI is not case-sensitive (unlike the Linux Bash shell)

To return to the Linux Bash shell from the CLI, use the **exit** command:

    devuser@freewave-ib:~$ cliBridge
    FreeWave Shell
    >exit
    devuser@freewave-ib:~$


### Programmatically Accessing the ZumLink CLI

Using the **cliBridge** command with an argument as described above provides a programmatic interface with the ZumLink CLI. By programmatically issuing commands and parsing the results, developers can interact with built-in functionality.

An simple program demonstrating this capability is available in the [CLI Bridge Example](https://github.com/FreeWaveTechnologies/zumlink-ipr-sdk/tree/master/samples/cliBridge) in the repository.


