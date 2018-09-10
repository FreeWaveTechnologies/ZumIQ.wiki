These are instructions to check a unit's ZumIQ version and license status.

#### Contents

* [Check version from the CLI](check-version-from-the-cli)
* [Check version from the Website](#check-version-from-the-website)
* [Troubleshooting firmware version or license issues](#troubleshooting-firmware-version-or-license-issues)

## Check version from the CLI

**1.** Log in to the ZumLink CLI as "admin" (see **[[Logging In]]** for details)

**2.** Use the "systemInfo" command to view all of the system information settings:

```
systemInfo
```

Results in something similar to:
```
    [Page=systemInfo]
        serialNumber=4026711656
        modelCode=0
        radioModel=AMT0100AA
        radioModelCode=0
        radioFirmwareVersion=FWT1040TA.11
        radioSerialNumber=4026711656
        deviceName=
        deviceModel=Z9-PE-DEV
        deviceConfiguration=R1
        deviceFirmwareVersion=FWT1060TB.68
        deviceId=1
        layoutHash=529070878
        resetInfo=
        hopTableVersion=SET0001HT
        rteVersion=
        rteTemplateVersion=FWT1060TB.68
        licenses=Custom Apps
    RESULT:0:OK
```

**3.** Verify the following settings:

**Setting**           | **Value**
--------------------- | ---------
radioFirmwareVersion  | FWT1040TA.11 (Z9-P/PE only)
deviceFirmwareVersion | FWT1060TB.68
rteVersion            | FWT1060TB.68
rteTemplateVersion    | FWT1060TB.68
licenses              | Custom Apps

If all the settings match, the radio is currently enabled for ZumIQ.

**NOTE**: If "rteVersion" is blank but other settings match, see **[[Activating ZumIQ]]**.

If any settings do not match, see [Troubleshooting firmware version or license issues](#troubleshooting-firmware-version-or-license-issues).

## Check version from the Website

**1.** Using a web browser, navigate to ``http://<device-ip-address>``. The home page shows system information similar to the following:

<img src="images/website-home-1060.png" />

**2.** Verify the following settings:

**Setting**             | **Value**
----------------------- | ---------
Radio Firmware Version  | FWT1040TA.11 (Z9-P/PE only)
Device Firmware Version | FWT1060TB.68
Rte Version             | FWT1060TB.68
Rtd Template Version    | FWT1060TB.68
Licenses                | Custom Apps

If all the settings match, the radio is currently enabled for ZumIQ. 

**NOTE**: If "Rte Version" is blank but other settings match, see **[[Activating ZumIQ]]**.

If any settings do not match, see [Troubleshooting firmware version or license issues](#troubleshooting-firmware-version-or-license-issues).


## Troubleshooting firmware version or license issues

There are a number of different moving parts needed to support ZumIQ functionality. Since radios tend to move around, switch hands, or have firmware upgraded or downgraded, sometimes the firmware versions will not necessarily be what is expected. The following describes each of the key firmware and license settings, and what to do if something doesn't have the expected value.

**NOTE:** As of this writing, the only version of firmware that supports ZumIQ is 1.0.6.0.

### Radio Firmware Version (radioFirmwareVersion)

This is the firmware that runs on the radio module itself. In general, all radios in a network must have the same radio firmware version to have full compatibility with one another. As of this writing, **FWT1040TA.11** is the only supported ZumIQ radio firmware version. 

**NOTE:** This setting is only applicable to Z9-P/PE devices. It will be "0" for the ZumIQ Application Server.

If the radio firmware version is not the expected value, contact [FreeWave Customer Support](http://www.freewave.com/support/) for assistance.

### Device Firmware Version (deviceFirmwareVersion)

The is the base firmware that runs on a device. It contains core FreeWave functionality. As of this writing, **FWT1060TB.68** is the only supported ZumIQ device firmware version.

If the device firmware version is not the expected value, contact [FreeWave Customer Support](http://www.freewave.com/support/) for assistance.

### Rte Version (rteVersion)

This is the version of the runtime **[[Linux Environment]]**. It is accessed when logging in as "devuser". As of this writing, **FWT1060TB.68** is the only supported runtime Linux Environment version.

**NOTE:** From the factory, a unit purchased with the ZumIQ feature will have firmware matching the above version numbers (with the exception that **Rte Version (rteVersion)** will be blank -- see **[[Activating ZumIQ]]** for first-time activation instructions).

If after activation the runtime environment version is not the expected value, contact [FreeWave Customer Support](http://www.freewave.com/support/) for assistance.

### Rte Template Version (rteTemplateVersion)

As the name suggests, this it the template of the runtime **[[Linux Environment]]**. It will be copied into the Runtime Environment when ZumIQ is activated for the first time (See **[[Activating ZumIQ]]**, or whenever the Linux environment is reset (see [Resetting the Linux File System](#resetting-the-linux-file-system)). As of this writing, **FWT1060TB.68** is the only supported Runtime Environment version.

If the runtime environment template version is not the expected value, contact [FreeWave Customer Support](http://www.freewave.com/support/) for assistance.

### Licenses (licenses)

From the factory, a unit purchased with the ZumIQ feature enabled will have **Custom Applications** listed in the Licenses property. If you are interested in upgrading an existing unit to have ZumIQ functionality, or if you purchased a ZumIQ-enabled unit and this field is blank, contact [FreeWave Customer Support](http://www.freewave.com/support/) for assistance.

