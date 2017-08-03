This document contains frequently asked questions about using the ZumLink IPR development environment.

## Questions...

* [How do I get to the Linux shell if I log in as "admin"?](#how-do-i-get-to-the-linux-shell-if-i-log-in-as-admin)
* [Why is my unit refusing serial connections after I disconnect and reconnect a few times?](#why-is-my-unit-refusing-serial-connections-after-i-disconnect-and-reconnect-a-few-times)
* [Why can I copy a file larger than 1GB onto the unit, but I can't create one larger than 1GB from the unit?](#why-can-i-copy-a-file-larger-than-1gb-onto-the-unit-but-i-cant-create-one-larger-than-1gb-from-the-unit)
* [I used **passwordRestoreDefaults** to reset my password, but I still can't log in](#i-used-passwordrestoredefaults-to-reset-my-password-but-i-still-cant-log-in)
* [Why does the CLI show me logged in as admin when I enter it using cliBridge from the devuser account?](#why-does-the-cli-show-me-logged-in-as-admin-when-i-enter-it-using-clibridge-from-the-devuser-account)
* [Serial comms using Com2 works, but not using Com1 with the same settings](#serial-comms-using-com2-works-but-not-using-com1-with-the-same-settings)
* [The web page isn't available for several minutes after the unit comes up from a reboot](#the-web-page-isnt-available-for-several-minutes-after-the-unit-comes-up-from-a-reboot)
* [Changes on the security pages aren't being applied](#changes-on-the-security-pages-arent-being-applied)

### How do I get to the Linux shell if I log in as "admin"?

Short answer: You can't.

If you log in to the unit as "devuser", you will start in the Linux Bash shell. From there, you can execute the **cliBridge** command to launch the configuration CLI. If you're in the CLI, you can type **exit** to return to the Linux shell.

However, if you log in as "admin", you will be taken directly to the CLI. You can type **exit** again from the CLI, but you'll be dropped back into the device login prompt. Furthermore, even if you elevate your user account from within the CLI (using the CLI's **login** command), you still won't be able to exit out of the CLI into the Linux shell. There is no way to get from the CLI to the Linux shell if you initially logged into the unit as "admin", by design. 

Basically, if you want access to the Linux shell, you must log in to the unit as **devuser**.

### Why is my unit refusing serial connections after I disconnect and reconnect a few times?

This is a limitation of the underlying Debian Linux system. Basically, the **sysvinit** process will throttle connections if too many logins are attempted in a short period of time. The default is 10 logins within 2 minutes. If you get locked out of serial logins, wait at least two minutes before attempting to connect again.

### Why can I copy a file larger than 1GB onto the unit, but I can't create one larger than 1GB from the unit?

There is a hard limit of 1GB for all files _created_ or _appended_ within the developer filesystem. This was put in place to prevent a single log file from growing and inadvertently consuming all storage on the device. However, a file larger than 1GB _can_ be copied into the developer filesystem via drag-and-drop from File Explorer, or by uploading from the website.

### I used **passwordRestoreDefaults** to reset my password, but I still can't log in

After executing the **passwordRestoreDefaults** command, you must reboot the unit for the changes to be applied. Execute **reset now** in the CLI or power cycle the radio for the password reset to take effect.

### Why does the CLI show me logged in as admin when I enter it using cliBridge from the devuser account?

The CLI is always entered under the "admin" account, regardless of what account was used to log in to the unit initially. To change users once logged in to the CLI, execute the **password** command, however at this time there is no difference in CLI functionality when logged in as "devuser" versus "admin".

### Serial comms using Com2 works, but not using Com1 with the same settings

Com1 does not support hardware flow control. If you're using the CLI or website to configure Com1, you won't be able to turn hardware flow control on. Problems can arise if you've set the port mode to "Setup" and are accessing it programmatically at /dev/ttyO5. In this case, an external application may need to be explicitly configured **NOT** to use hardware flow control

### The web page isn't available for several minutes after the unit comes up from a reboot

When a ZumLink unit reboots (especially after a firmware update), there are several background tasks that are executed. Priority is given to getting the data path and network interfaces up and running. The device web services are a lower priority, and can take up to two minutes to be available after network interfaces are restored. This affects both the website as well as the web CLI.

### Changes on the security pages aren't being applied

The security settings **security.enablePtpInterface** and **security.enableEthernetLogin** are supported at a low level in the operating system and require a reboot to be applied.
