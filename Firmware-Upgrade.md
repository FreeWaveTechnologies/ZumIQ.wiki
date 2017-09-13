This is the basic procedure to upgrade firmware on a ZumLink IPR-enabled radio.

**WARNING:** DO NOT downgrade to previous non-IPR versions of ZumLink firmware. Doing so could render the unit non-functional. See **[[Known Issues|Known-Issues]]** for more information.

### 1) Load base firmware package

The base firmware package contains the main device operating system and services. It also contains hooks to support the developer environment, so it must always be installed prior to the corresponding developer environment package. The file has the naming convention:

**fw_full_image_set-FWTXXXXTB.YY.pkg**

where **XXXX** is the version number, and **YY** is the build number.

The base firmware can be loaded by dragging and dropping it in Windows, uploading via the device website, or for expert users, using "scp" (see **[[Transfer Files|Transfer-Files]]** for the procedure).

The base firmware takes ~4-5 minutes to install once the files is copied/uploaded, during which time the LED on the front will blink in a variety of patterns. When complete, the unit will reboot. DO NOT REMOVE POWER DURING THE FIRMWARE UPDATE OPERATION.

### 2) Load development environment firmware package

The development environment firmware package contains a template for a Debian Linux-based development sandbox. It must be installed after the base firmware package with the corresponding firmware version. The file has the naming convention:

**fw_devuser_applications-FWTXXXXTB.YY.pkg**

where **XXXX** is the version number, and **YY** is the build number.

The development environment firmware can be loaded by dragging and dropping it in Windows, uploading via the device website, or for expert users, using "scp" (see **[[Transfer Files|Transfer-Files]]** for the procedure).

The development environment firmware takes ~6-7 minutes to install once the file is copied/uploaded, during which time the LED on the front will blink in a variety of patterns. DO NOT REMOVE POWER DURING THE FIRMWARE UPDATE OPERATION.

### 3) OPTIONAL - Reset development environment

**WARNING:** Resetting the development environment will erase everything in your current development environment and reset the environment to a clean factory images. This is intended to be a development aid. For units in production you will generally want to use **apt-get** to update individual software packages rather than reset the entire environment.

**Back up any files or data prior to resetting the development environment.**

To reset the development environment, execute the following commands from the CLI:

    rteReset hard
    reset now

This will take ~3-4 minutes, and the device will reboot. See **[["Resetting the Developer Runtime Environment"|ZumLink-CLI#developer-runtime-environment-commands_resetting-the-developer-runtime-environment]]** for more information.
