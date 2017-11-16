To check a radio's ZumIQ version, or to verify that the radio supports ZumIQ, check the system information fields

#### Contents

* [From the ZumLink CLI](from-the-cli)
* [From the Website](#from-the-website)

## From the CLI

1. Log in to the ZumLink CLI as "admin" (see **[[Logging In]]** for details)
2. Use the "systemInfo" command to view all of the system information settings:


    systemInfo

Results in something similar to:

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

3. Verify the following settings:

**Setting**           | **Value**
--------------------- | ---------
radioFirmwareVersion  | FWT1060TA.11
deviceFirmwareVersion | FWT1060TB.68
rteVersion            | FWT1060TB.68
rteTemplateVersion    | FWT1060TB.68
licenses              | Custom Apps

If all the settings match, the radio is currently enabled for ZumIQ. 

**NOTE**: If "rteVersion" is blank but other settings match, see **[[Activating ZumIQ]]**.

If any settings do not match, see [Troublshooting ZumIQ Firmware Versioning](#troubleshooting-zumiq-firmware-versioning).

## From the Website

1. Using a web browser, navigate to ``http://<device-ip-address>``. The home page shows system information:

<img src="images/website-home-1060.png" />

2. Verify the following settings:

**Setting**             | **Value**
----------------------- | ---------
Radio Firmware Version  | FWT1040TA.11
Device Firmware Version | FWT1060TB.68
Rte Version             | FWT1060TB.68
Rtd Template Version    | FWT1060TB.68
Licenses                | Custom Apps

If all the settings match, the radio is currently enabled for ZumIQ. 

**NOTE**: If "Rte Version" is blank but other settings match, see **[[Activating ZumIQ]]**.

If any settings do not match, see [Troublshooting ZumIQ Firmware Versioning](#troubleshooting-zumiq-firmware-versioning).


## Troubleshooting ZumIQ Firmware Versioning

There are a number of different moving parts needed to support ZumIQ functionality.  From the factory, a unit purchased with the ZumIQ feature will have firmware matching the above version numbers (with the exception of **Rte Version (rteVersion)** -- see **[[Activating-ZumIQ]]** for first-time activation instructions).

However, radios tend to move around, switch hands, have firmware upgraded or downgraded. Some might have been demo or beta units, other may have had some development done on them. The following describes each of the key settings, it's purpose, and what to do if it's not the expected value.

**NOTE:** As of this writing, the only version of firmware that supports ZumIQ is 1.0.6.0.

### Radio Firmware Version (radioFirmwareVersion)

Expected Value: FWT1040TA.11

This is the firmware that runs on the radio module itself. 