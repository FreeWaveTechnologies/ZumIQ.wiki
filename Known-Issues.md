This document contains known issues and other idiosyncrasies of the IPR radio and development platform. These issues *may* be addressed in future releases.

#### Contents

* [Downgrade to earlier versions of ZumLink firmware is not supported](#downgrade-to-earlier-versions-of-zumlink-firmware-is-not-supported)
* [The web page isn't available for several minutes after the unit comes up from a reboot](#the-web-page-isn-t-available-for-several-minutes-after-the-unit-comes-up-from-a-reboot)
* [Security page settings require a reboot to take effect](#security-page-settings-require-a-reboot-to-take-effect)
* [RSA (SSH) id changes on firmware upgrade/downgrade](#rsa-ssh-id-changes-on-firmware-upgrade-downgrade)
* [Reboot required after applying a license file](#reboot-required-after-applying-a-license-file)

### Downgrade to earlier versions of ZumLink firmware is not supported

**Due to significant internal changes to support programmability, downgrade from 1.0.6.0 to 1.0.3.2, 1.0.4.1, 1.0.4.2, 1.0.4.3, or any other earlier ZumLink firmware is not supported. Doing so may render your unit non-functional in a way that is not field-recoverable.** Should this occur, please contact [FreeWave Customer Support](http://www.freewave.com/support/) for assistance.

Please note that 1.0.6.0 is fully over-the-air and compatible with 1.0.4.* firmware versions.

### The web page isn't available for several minutes after the unit comes up from a reboot

When a ZumLink unit reboots (especially after a firmware update), there are several background tasks that are executed. Priority is given to getting the data path and network interfaces up and running. The device web services are a lower priority, and can take up to two minutes to be available after network interfaces are restored. This affects both the website as well as the web CLI.

### Security page settings require a reboot to take effect

The security settings **security.enablePtpInterface** and **security.enableEthernetLogin** are supported at a low level in the operating system and require a reboot to be applied.

### RSA (SSH) id changes on firmware upgrade/downgrade

The RSA id will change whenever the main firmware is upgraded or downgraded. This will require you to accept new SSH keys when logging in remotely.

### Reboot required after applying a license file

If you apply a license file to a ZumLink IPR radio (using one of the upload methods listed in **[[Transfer Files|Transfer-Files]]**), a reboot is required for the licensed features to be activated, even if "systemInfo.license" indicates that the license is present. Either powercycle the unit or issue the `reset now` command in the ZumLink CLI.