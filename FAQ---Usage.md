This document contains frequently asked questions about using the ZumLink IPR development environment.

## Switching between CLI and Linux Shell

If you log in to the unit as "devuser", you will be start in the Linux Bash shell. From there, you can execute the **cliBridge** command to launch the configuration CLI. If you're in the CLI, you can type **exit** to return to the Linux shell.

However, if you log in as "admin", you will be taken directly to the CLI. You can type **exit** again from the CLI, but you'll be dropped back into the device login prompt. Furthermore, even if you elevate your user account from within the CLI (using the CLI's **login** command), you still won't be able to exit out of the CLI into the Linux shell. There is no way to get from the CLI to the Linux shell if you initially logged into the unit as "admin", by design. 

Basically, if you want access to the Linux shell, you must log in to the unit as **devuser**.

## Why can't I log in via a serial connection multiple times in a row?

This is a limitation of the underlying Debian Linux system. Basically, the **sysvinit** process will throttle connections if too many logins are attempted in a short period of time. If you get locked out of serial logins, wait at least two minutes before attempting to connect again.