ZumIQ is supported by the following firmware versions:

**Release** | **Device Version** | **RTE Template Version** | **Release Date**
----------- | ------------------ | ------------------------ | ----------------
1.0.6       | FWT1060TB.68       | FWT1060TB.68             | October 2017
1.1.0       | FWT1101TB.17       | FWT1100TP.2              | September 2018
1.1.1       | FWT1112TB.45       | FWT1112TP.55             | January 2019
1.1.2       | FWT1122TB.66       | FWT1112TP.16             | July 2019

Note that either runtime environment version will run on either device version.

## 1.0.6 (October 2017)

**[[Installed Packages|Installed-Packages-(1.0.6)]]**

### Notable Additions

* Initial ZumIQ Linux development environment

## 1.1.0 (September 2018)

**[[Installed Packages|Installed-Packages-(1.1.0)]]**

### Notable Changes
* Base environment has been upgraded from [Debian 8 (jessie)](https://www.debian.org/releases/jessie/) to [Debian 9 (stretch)](https://www.debian.org/releases/stretch/)
* gcc upgraded from gcc-4.9 to gcc-6
* Node.js upgraded to 8.11
  
### Notable Additions
* dev-essentials
* Full Python 2.7 (including pip)
* Python 3
* zip/unzip
* tcpdump/iperf

### Notable Removals
* nano
* Beta OpenPLC install script

## 1.1.1 (January 2019)

**[[Installed Packages|Installed-Packages-(1.1.1)]]**

### Notable Changes
* Node.js upgraded to 8.12
* Python3 upgraded to 3.5.3
* Expanded MIB and SNMP agent
  
### Notable Additions
* iproute
* nano is back
* Modbus support

### Notable Removals
*TBD*

## 1.1.2 (July 2019)

**[[Installed Packages|Installed-Packages-(1.1.2)]]**

### Notable Changes
* Web interface redesign
* Node.js upgraded to 8.15
* directory structure rearranged
  * **/ptp** directory now has 4.4 GB instead of 1.8 GB
  * applications reside in **/persist** directory
  
### Notable Additions
* kmod
* iputils-arping
* net-tools
* vlan

### Notable Removals
* manpages and manpages-dev 4.10-2





