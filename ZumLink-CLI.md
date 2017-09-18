All ZumLink Z9-P Series products support a CLI (command-line interface) for configuration and management of the device. This section covers CLI usage common for app development tasks. 

* See the **[[Logging In|Logging-In]]** procedure to access the CLI.
* See the the [ZumLink Z9-P/Z9-PE User Manual]( http://support.freewave.com/knowledge-base/z9-pe-user-manual/) for information about general CLI use and a list of all configurable settings.

#### Contents

* **System Commands**
    - [Getting Help](#system-commands_getting-help)
    - [CLI Organization](#system-commands_cli-organization)
    - [Seeing All Settings](#system-commands_seeing-all-settings)
    - [Dump Format](#system-commands_dump-format)
    - [Settings Layout](#system-commands_settings-layout)
* **Configuration Commands**
    - [Rebooting the Radio](#configuration-commands_rebooting-the-radio)
    - [Setting Factory Defaults](#configuration-commands_setting-factory-defaults)
    - [Saving Configuration Changes](#configuration-commands_saving-configuration-changes)
* **Developer Environment Commands**
    - [Resetting the Linux File System](#developer-environment-commands_resetting-the-linux-file-system)
* **Key Settings**
    - [SystemInfo Page](#key-settings_systeminfo-page)
    - [COM1 and COM2 Pages](#key-settings_com1-and-com2-pages)
    - [Network Page](#key-settings_network-page)
    - [NTP Page](#key-settings_ntp-page)
    - [Security Page](#key-settings_security-page)
    - [Services Page](#key-settings_services-page)

-------------------------------------------------------------------------------

## System Commands

Once in the ZumLink CLI, there are a number of commands that can be issued and settings that can be configured. This section describes the commands and settings most pertinent to app development. Details on commands and settings can be found in the [ZumLink Z9-P/Z9-PE User Manual]( http://support.freewave.com/knowledge-base/z9-pe-user-manual/).

### Getting Help

The **help** command (**system.help**) is used to get additional information about:

* all commands and settings
* commands and settings on a specific page, or
* a specific command or setting.

**All Help Information**

For all help on all commands and settings, type:

    help

*(results omitted for clarity)*

**Single Page Information**

For help information for a single page, use the **help** command with the page name as an argument. Type:

    help systemInfo

*(results omitted for clarity)*

**Single Command or Setting Help**

For help information for a single command or setting, use the **help** command with the command or setting names as an argument. Type:

    help radioSettings.txPower
    
Results in:
    
    ==========================================================================
                            radioSettings
    ==========================================================================
    radioSettings.txPower=27dbm

    Transmit Power
        This item sets the transmit power. A higher power can be used
        to increase link margin.  Use a lower transmit power to reduce
        interference when multiple radio links are in close proximity.
        The maximum transmit power can be limited if radioHoppingMode
        is set to Hopping_On.  See frequencyMasks for more details.

        type:uint32_t default:27dbm
        options:["30dbm","29dbm","28dbm","27dbm","26dbm",
                "25dbm","24dbm","23dbm","22dbm","21dbm",
                "20dbm","19dbm","18dbm","17dbm","16dbm",
                "15dbm","14dbm","13dbm","12dbm","11dbm",
                "10dbm","min"]
        ** Savable Configuration Item **
    --------------------------------------------------------------------------
    RESULT:0:OK


**NOTE:** If the setting or command name is unique across all pages,  you can eliminate the page name and just use the command name directly (e.g., **help txPower** is a valid command). This is true any time a command or parameter is accessed.

### CLI Organization

The CLI is organized into pages containing related commands and configurable parameters.

A list of all pages can be found by executing the **pages** command. Type:

    pages

Results in:

    Pages
        system
        systemInfo
        radioSettings
        encryption
        dataPath
        localDiagnostics
        config
        services
        network
        networkStats
        ntp
        Com1
        Com2
        date
        snmp
        security
        runtimeEnvironment
    RESULT:0:OK

#### Page Descriptions

| **Page**             | **Description**
| -------------------- | ----------------------------------------------------------------|
| Com1                 | Configuration of COM1 serial port                               |
| Com2                 | Configuration of COM2 serial port                               |
| config               | Commands to manage configuration                                |
| dataPath             | Configuration of how data is handled                            |
| date                 | Contains assorted date and time parameters                      |
| encryption           | Configuration of radio encryption parameters                    |
| license              | Configuration of license settings                               |
| localDiagnostics     | Read-only local diagnostics information                         |
| network              | Configuration of Ethernet port and other network settings       |
| networkStats         | Read-only network statistics                                    |
| ntp                  | Configuration of Network Time Protocol settings                 |
| radioSettings        | Configuration of the radio module                               |
| radioSettingsHelpers | Gives feedback on validity of radio settings                    |
| security             | Configuration of miscellaneous security settings                |
| services             | Configuration of miscellaneous services                         |
| snmp                 | Configuration of SNMP security settings                         |
| system               | System-level commands                                           |
| systemInfo           | Mostly read-only device description and identification settings |


### Seeing All Settings

Type the **dump** command to view the state of all configurable parameters (and see what commands are available):

    dump

### Dump Format

The **system.dumpFormat** command changes the manner in which the results of CLI commands are returned. 

**IMPORTANT:** **system.dumpFormat** affects the format of responses of ALL commands and setting changes in addition to the **dump** command.

**dumpFormat Short**

Displays the page name in a header row, then each setting indented with its value, if applicable:

    >dumpFormat Short
    dumpFormat=Short
    RESULT:0:OK
    >
    >network
    [Page=network]
        mac_address=00:07:e7:00:01:eb
        ip_address=192.168.111.100
        netmask=255.255.255.0
        gateway=192.168.111.1
        stpEnabled=false
        txqueuelen=25
        mtu=1500
        netmaskFilterEnabled=false
        nameserver_address1=8.8.8.8
        nameserver_address2=8.8.4.4
    RESULT:0:OK

**dumpFormat Full** or **dumpFormat Result**

Displays each setting with its fully-qualified name and value (page.setting=value):

    >dumpFormat Full
    dumpFormat=Full
    RESULT:0:OK
    >
    >network
    network.mac_address=00:07:e7:00:01:eb
    network.ip_address=192.168.111.100
    network.netmask=255.255.255.0
    network.gateway=192.168.111.1
    network.stpEnabled=false
    network.txqueuelen=25
    network.mtu=1500
    network.netmaskFilterEnabled=false
    network.nameserver_address1=8.8.8.8
    network.nameserver_address2=8.8.4.4
    RESULT:0:OK

**dumpFormat Verbose**

Displays each setting with its fully-qualified name and value AND the page name in a header row:

    >dumpFormat Verbose
    dumpFormat=Verbose
    RESULT:0:OK
    >
    >network
    [Page=network]
    network.mac_address=00:07:e7:00:01:eb
    network.ip_address=192.168.111.100
    network.netmask=255.255.255.0
    network.gateway=192.168.111.1
    network.stpEnabled=false
    network.txqueuelen=25
    network.mtu=1500
    network.netmaskFilterEnabled=false
    network.nameserver_address1=8.8.8.8
    network.nameserver_address2=8.8.4.4
    RESULT:0:OK

**dumpFormat Json**

Displays the output result in JavaScript Object Notation:

    >dumpFormat Json
    dumpFormat=Json
    ,"RESULT":{"RESULT":0, "MESSAGE":"OK"}}

    >
    >network{"RESPONSE":
    {"pages":{
        "network":{
            "mac_address":"00:07:e7:00:01:eb",
            "ip_address":"192.168.111.100",
            "netmask":"255.255.255.0",
            "gateway":"192.168.111.1",
            "stpEnabled":"false",
            "txqueuelen":"25",
            "mtu":"1500",
            "netmaskFilterEnabled":"false",
            "nameserver_address1":"8.8.8.8",
            "nameserver_address2":"8.8.4.4"}}}
    ,"RESULT":{"RESULT":0, "MESSAGE":"OK"}}

**NOTE:** When using the web interface CLI, results are returned in JSON format, identical to the format when dumpFormat=Json.


### Settings Layout

Use the **showLayout** command to see a formal description of metadata for each setting. This can be useful when developing programmatic access to CLI commands, as this formally describes the interface.

    showLayout

*(results omitted for clarity)*

This command returns a YAML representation of all pages and settings/commands.

**NOTE:** Content varies depending on the nature of the setting or command. 

The general form is:

    %YAML 1.1
    ---

    pages:

       - page1:
          - setting1:
              (metadata fields)
          - setting2:
              (metadata fields)
       - page2:
          - setting3:
              (metadata fields)
          - setting4:
              (metadata fields)
       etc.



| **Metadata Type** | **Description** |
|-------------------|-----------------|
| default           | The default value of this setting. |
| description       | A detailed description of the setting. |
| max               | The maximum allowable value. |
| min               | The minimum allowable value. |
| modbus            | The Modbus register holding the value of the setting. |
| options           | A dictionary of discrete options for multiple-choice settings. When read, the name of the option will be returned, but the option can be set either by its name or its numeric value. |
| size              | The size of text field in characters. |
| tags              | A collection of tags indicating the scope of this setting. |
| title             | A short description of the setting. |
| type              | Internal data type representing this setting. Settings of type "execute" are commands that do some additional internal processing that may or may not return a value. |


## Configuration Commands

There are a number of configuration commands on the **config** page. The most commonly use are these three:

* Rebooting the Radio
* Setting Factory Defaults
* Persisting Configuration Changes

### Rebooting the Radio

Execute the **reset now** command:

    >reset now

    The system is going down for reboot NOW!(console) (Fri Aug 25 21:45:51 2017):
    devuser@freewave-ib:~$ exit


**NOTE:**  Unlike other CLI commands, there is no RESULT line that follows this command. The radio simply reboots.

### Setting Factory Defaults

**WARNING!** Factory defaults are applied immediately.

When connected to the radio using a network connection, that network connection is lost, and you won't be able to contact the radio again. This command should only be executed when you have physical access to the radio and can configure it via Micro-USB port.

Execute the **factoryDefaults set** command:

    >factoryDefaults set
    factoryDefaults=Defaults set
    RESULT:0:OK
    >

    freewave-ib login:

**NOTE:** Resetting factory defaults only affects the ZumLink CLI settings. It does NOT impact any files or apps in the Linux filesystem.

### Saving Configuration Changes

Configuration changes are applied to the running CLI but will not persist through a reboot unless explicitly saved. This gives the user the option to experiment with changes without committing them to flash storage.

Execute the **save now** command to save changes to flash, so that the changes are restored on a reboot.

    >save now
    save=Saved
    RESULT:0:OK
    >


## Developer Environment Commands

### Resetting the Linux File System

To completely reset the Linux File System to a pristine state, the **rteReset** command is used. ("rte" is the abbreviation for Runtime Environment). This provides a factory default version useful for development and testing, with the exception of the */ptp* directory, which is not affected.

**WARNING:** Back up all files or data prior to resetting the developer environment.

 The */ptp* directory can be used to back up files on the device since it is preserved between resets. All other directories off of "/" are wiped out and reset. 
 
**FreeWave Recommends:** Create a single **tar** file for storage in the */ptp* directory to minimize interference with ZumLink system files.

1. Execute **rteReset Hard** to stage the reset
2. Execute **reset now** to reboot the radio and restore a pristine copy of the developer Linux filesystem:

```
>rteReset Hard
rteReset=Runtime environment hard reset scheduled for next boot.
RESULT:0:OK
>
>reset now

The system is going down for reboot NOW!(console) (Fri Aug 25 21:59:19 2017):
```

To cancel the reset after executing **rteReset Hard** but before rebooting, execute the **rteReset Cancel** command:

```
>rteReset Hard
rteReset=Runtime environment hard reset scheduled for next boot.
RESULT:0:OK
>
>rteReset Cancel
rteReset=Runtime environment reset cancelled.
RESULT:0:OK
```

## Key Settings

See the [ZumLink Z9-P/Z9-PE User Manual] (http://support.freewave.com/knowledge-base/z9-pe-user-manual/) for a comprehensive list of all Z9-P/PE settings and commands

Setting most relevant for app development are listed in these pages:

- [SystemInfo Page](#key-settings_systeminfo-page)
- [COM1 and COM2 Pages](#key-settings_com1-and-com2-pages)
- [Network Page](#key-settings_network-page)
- [NTP Page](#key-settings_ntp-page)
- [Security Page](#key-settings_security-page)
- [Services Page](#key-settings_services-page)

### SystemInfo Page

The SystemInfo page contains (mostly) read-only properties related to the identity and firmware status of the Z9-P/PE.

**NOTE:** **SystemInfo** settings are read-only unless otherwise specified.

**Setting**           | **Description**
--------------------- | ---------------
serialNumber          | The device serial number.
radioFirmwareVersion  | The radio module firmware version.
deviceName            | The user-supplied device name (writable).
deviceId              | The Modbus ID of the device (writable).
deviceFirmwareVersion | The base ZumLink firmware.
rteVersion            | The running version of the developer environment.
rteTemplateVersion    | The developer environment template version.
license               | This lists any licenses applied to this unit. <br>**NOTE:** "Custom Apps" indicates that the unit is licensed for app development.


### COM1 and COM2 Pages

These pages contain configurable parameters for the two serial ports on the front of the Z9-P/PE.

**NOTE:** Most serial port settings are familiar. The **handler** setting requires additional explanation.

**handler**    | **Description**
-------------- | ---------------
TerminalServer | The default setting. Serial data is passed through to the Ethernet port on the TCP port assigned to the TerminalServerPort setting.
Cli            | The FreeWave CLI is exposed on the serial port.
Trace          | The FreeWave CLI is exposed on the serial port with trace enabled (for FreeWave internal use only).
Setup          | The serial port is setup and then released to the operating system for control. When set for COM1, COM1 will be accessible as */dev/ttyO5*. When set for COM2, COM1 will be accessible as */dev/ttyO1* |


### Network Page

**Setting**         | **Description**
------------------- | ---------------
ip_address          | IP address of the unit.
netmask             | Subnet mask of the unit.
gateway             | Network gateway of the unit.
nameserver_address1 | Primary DNS server IP address.
nameserver_address2 | Secondary DNS server IP address.


### NTP Page

Accurate system time is critical to many applications and is generally required when installing packages using **apt-get** from the Linux command line. By default, the ZumLink unit will attempt to retrieve its time from a network time server (*time.nist.gov* is the default). 

**IMPORTANT:** The Z9-P/PE has no battery backed real-time clock. Its time MUST BE synchronized with network time servers whenever it is power cycled.

**NOTE:** Using the **setdate.sh** script at the Linux command line will attempt to set the time while the system remains powered. However, to ensure that settings are available at boot, they MUST BE configured using the NTP page.

**Setting**     | **Description**
--------------- | ---------------
ntpReference    | Set to "NETWORK_TIME_SERVER" to use the NTP servers listed in the ntp_address settings, or "REFCLK_LOCALCLOCK" to use the internal clock.
ntp_address1..5 | Server to use for time synching. Use the IP address or hostname. Set to 0.0.0.0 or blank to disable.

**Command** | **Description**
----------- | ---------------
ntpRestart  | Restarts the NTP system.
ntpDate     | Forces a sync with NTP servers.


### Security Page

These settings support disabling interfaces to reduce the attack surface of the Z9-P/PE.

**NOTE**: Changes to settings on the **security** page require a reboot to take effect, either by executing "**reset now**" in the CLI or by power-cycling the Z9-P/PE.

**enablePtpInterface**

Controls whether or not the PTP interface is available

**Value** | **Behavior**
--------- | ------------
true      | PTP (drag-and-drop) interface is enabled.
false     | PTP (drag-and-drop) interface is disabled.

**NOTE:** When disabled, the ZumLink device will not be present in Windows File Explorer, and drag-and-drop configuration will not be available

**enableEthernetLogin**

Controls whether or not SSH logins to the unit are supported.

**NOTE:** This does **NOT** affect website logins but does affect only logins via SSH and other related connection mechanisms such as SCP.

**Value** | **Behavior**
--------- | ------------
true      | SSH logins are enabled.
false     | SSH logins are disabled.


### Services Page

**timeOutCli**

This setting defines the amount of time (in seconds) that the CLI remains active without any user input. After this timeout expires, the user is dropped back to the Bash shell (if logged in as "devuser"), or the connection to the ZumLink device is closed (if logged in as "admin")

