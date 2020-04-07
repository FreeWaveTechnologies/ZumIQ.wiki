## Introduction

MachineShop is a fleet management tool that allows you to manage multiple Zum devices from a centralized Web interface.

## Prerequisites

MachineShop requires **systemd** tools in order to operated. Therefore, it can only be installed on Zum devices running firmware versions 1.3.1.6 or later. To upgrade the firmware on your system, go to http://support.freewave.com > ZumIQ Firmware > Z9-P ... > Firmware ZIP Files. Make sure to download both ZIP files. Follow the software update instructions at **insert link here**.

## Installing MachineShop

You will need to login to the Zum as *devuser*. At the *devuser* prompt, enter the following one-line command. You can copy and paste it from this page. **Be sure to include the sudo at the beginning the line**, because this command must be executed as root.
```
sudo wget -q https://machineshopapi.com/api/v1/platform/installers/install.sh -O install.sh && /bin/bash install.sh -e prod -c freewave_demo -mk freewave -md z9-pe -u https://machineshopapi.com/api/v1/platform/installers/freewave/z9-pe/edge-2.5.9.run
```