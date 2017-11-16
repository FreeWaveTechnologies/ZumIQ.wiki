As a security measure, ZumIQ-enabled Z9-P Series radios are shipped wtih ZumIQ functionality installed, but not enabled. Before the ZumIQ [[Linux Environment]] is used for the first time, it must be activated.

To activate ZumIQ, follow the procedure in **[[Resetting the Linux Environment]]. 

### 1) Verify that unit supports ZumIQ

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

3. Verify the following three settings:

**Setting**           | **Value**
--------------------- | ---------
deviceFirmwareVersion | FWT1060TB.68
rteTemplateVersion    | FWT1060TB.68
licenses              | Custom Apps

If all three of these settings match, then the radio supports ZumIQ.

4. Verify that

2.	Type "systemInfo" to see all of the system information settings.
3.	Verify that the "licenses" property contains the text "Custom Apps".
4.	Verify that the "rteTemplateVersion" property exists and has a firmware version listed (such as "FWT1060TB.68").
5.	Verify that that "rteVersion" property exists and is empty. 
6.	See "Activating ZumIQ" below to activate the feature.
 
NOTE: If the "rteVersion" field is not empty, then ZumIQ has already been activated.

### 2) Reset the Linux Environment

### 3) Log in to the Linux Environment
1. Verify that unit supports ZumIQ
2. Reset the Linux Envronment
3. Log into the 