This is the basic procedure to upgrade firmware on a ZumIQ-enabled device. It assumes that your device is already licensed for ZumIQ functionality. 

### Firmware Compatibility

* Device firmware versions 1.0.4.x and v1.0.6.0 **ARE NOT** RF compatible with device firmware version v1.1.0.1 (and later) when operating at 250 kbps and 500 kbps data rates. 
* Device firmware versions 1.0.4.x and v1.0.6.0 **ARE** compatible with device firmware version v1.1.0.1 (and later) when operating at 115.2 kbps, 1 Mbps, and 4 Mbps data rates. 
* Device firmware versions 1.0.7.0 and v1.1.0.1 (and later) **ARE** RF compatible at all data rates 

**WARNING:** DO NOT downgrade to non-ZumIQ capable versions of ZumLink firmware (1.0.3.x, 1.0.4.x, and 1.0.7.x). Doing so could render the device non-functional. See **[[Known Issues]]** for more information.

### 0) Obtain firmware

As of version 1.1.0.x, firmware is now available for download on the FreeWave website (http://support.freewave.com/article-categories/zumlink-software/) (Login required).


### 1) Load base device firmware package

The base device firmware package contains the main device operating system and services. It also contains hooks to support the ZumIQ developer environment, so it must always be installed prior to the corresponding developer environment package. The file has the naming convention:

**1_Device_Firmware_vX_X_X_X.pkg**

where **X_X_X_X** is the version number.

The base device firmware can be loaded by dragging and dropping it in Windows, uploading via the device website, or for expert users, using "scp" (see **[[Transfer Files]]** for the procedure).

The base firmware takes ~4-5 minutes to install once the files is copied/uploaded, during which time the LEDs on the front will blink in a variety of patterns. When complete, the unit will reboot. DO NOT REMOVE POWER DURING THE FIRMWARE UPDATE OPERATION.

### 2) Load radio firmware package

**(Z9-P/PC/PE only, not required for ZIQ products)**

The radio firmware package contains firmware that runs on the radio module to provide core RF functionality. In general, the radio firmware should match across all radios in a network. The file has the naming convention:

**2_Radio_Firmware_vX_X_X_X.fcf**

where **X_X_X_X** is the version number. Note that the radio firmware version may differ from the device firmware version.

The radio firmware can be loaded by dragging and dropping it in Windows, uploading via the device website, or for expert users, using "scp" (see **[[Transfer Files]]** for the procedure).

The radio firmware take only a few seconds to install once the files are copied/uploaded, during which time the LEDs on the front of the device will blink in a variety of patterns. The unit will not reboot after the radio firmware is updated, however some settings may take a minute to update to reflect the any underlying changes.


### 3) Load development environment firmware package

**NOTE:** Loading a new development environment firmware is not necessary when upgrading the base device firmware if you are not using the ZumIQ functionality or if you already have an application running in the ZumIQ environment on your device that you are satisfied with.

The development environment firmware package contains a template for a Debian Linux-based development sandbox. It must be installed after the base firmware package with the corresponding firmware version. The file has the naming convention:

**3_Optional_ZumIQ_Environment_vX_X_X_X.pkg**

where **X_X_X_X** is the version number. Note that the ZumIQ firmware version may differ from the device and radio firmware versions.

where **XXXX** is the version number, and **YY** is the build number.

The development environment firmware can be loaded by dragging and dropping it in Windows, uploading via the device website, or for expert users, using "scp" (see **[[Transfer Files]]** for the procedure).

The development environment firmware takes ~6-7 minutes to install once the file is copied/uploaded, during which time the LEDs on the front will blink in a variety of patterns. DO NOT REMOVE POWER DURING THE FIRMWARE UPDATE OPERATION.

**NOTE:** Installing the new development environment firmware *only* updates the template version. It does not affect the current runtime environment in any way unless the environment is reset in step 4 below.

### 4) OPTIONAL - Activate the new ZumIQ template

**WARNING:** Activating the development environment will erase everything in your current development environment and reset the environment to a clean factory images. Effectively, this copies the template installed in step 3 above into the runtime location. This is intended to be a development aid. For units in production you will generally want to use **apt-get** to update individual software packages rather than reset the entire environment.

**Back up any files or data prior to activating the development environment.**

To activate the development environment, execute the following commands from the CLI:
```
    rteReset hard
    reset now
```
This will take ~3-4 minutes, and the device will reboot. See [["Resetting the Linux File System"|ZumLink-CLI#resetting-the-linux-file-system]] for more information.
