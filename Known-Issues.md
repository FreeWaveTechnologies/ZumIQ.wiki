This document contains known issues and other idiosyncrases of the IPR radio and development platform. These issues *may* be addressed in future releases.

## Known Issues

* [The web page isn't available for several minutes after the unit comes up from a reboot](#the-web-page-isnt-available-for-several-minutes-after-the-unit-comes-up-from-a-reboot)
* [Security page settings require a reboot to take effect](#security-page-settings-require-a-reboot-to-take-effect)
* [RSA (SSH) id changes on firmware upgrade/downgrade](#rsa-ssh-id-changes-on-firmware-upgrade-downgrade)


### The web page isn't available for several minutes after the unit comes up from a reboot

When a ZumLink unit reboots (especially after a firmware update), there are several background tasks that are executed. Priority is given to getting the data path and network interfaces up and running. The device web services are a lower priority, and can take up to two minutes to be available after network interfaces are restored. This affects both the website as well as the web CLI.

### Security page settings require a reboot to take effect

The security settings **security.enablePtpInterface** and **security.enableEthernetLogin** are supported at a low level in the operating system and require a reboot to be applied.

### RSA (SSH) id changes on firmware upgrade/downgrade

The RSA id will change whenever the main firmware is upgraded or downgraded. This will require you to accept new SSH keys when logging in remotely.