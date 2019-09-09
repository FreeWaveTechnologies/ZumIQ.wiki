## The IQ Developer Environment

FreeWave recommends that developers use the [IQ developer environment](https://github.com/FreeWaveTechnologies/ZumIQ/wiki/Linux-Environment) for their app development. The developer environment contains a wealth of development tools suited for ZumLink's resources.

## Adding More Packages with apt and apt-get

You may find that a package that you need is not available in the developer environment. Since IQ runs on Debian, you can use **apt** or **apt-get** to install additional packages.

Some packages will not work with ZumLink, because the packages require drivers or hardware features which are absent on ZumLink. Some packages may simply be too big for ZumLink. If you need the functionality of these packages, search the Internet for smaller alternatives which offer the functionality that you need, without all the extra baggage.

## Adding More Python Packages with pip

You can install additional Python packages as binaries with **apt** or **apt-get**, but their versions usually lag behind the versions you can install using **pip**.

The IQ environment includes Python 2 and Python 3, but it only includes **pip** for Python 2. You will have to install **pip3** before you can use **pip** to install Python 3 packages. To install **pip3**, follow the instructions at https://pip.pypa.io/en/stable/installing/. Make sure to use the command `python3 get-pyp.py` to ensure that you are installing **pip3**, and not **pip** for Python 2.

One caveat when installing additional packages: because of the way Python and pip manage memory during installation, a package with a large number of dependencies may fail to install, and return a _"Not enough memory"_ error. If this happens, try installing the dependencies first, one at a time, and then installing the top-level package. You can also point **pip3** to a different temporary location for the installation files:

For example, **pandavro** depends on **numpy**, **pandas**, and **fastavro**.  Trying to install **pandavro** using the command
```
pip3 install --user pandavro
```
fails, because it runs out of temporary space for the installation. Try this instead:
```
mkdir /ptp/pandavro_install
pip3 install --user numpy -b /ptp/pandavro_install
pip3 install --user pandas -b /ptp/pandavro_install
pip3 install --user fastavro -b /ptp/pandavro_install
pip3 install --user pandavro -b /ptp/pandavro_install
rm -rf /ptp/pandavro_install            # clean up after installation
```

Even that won't help with huge packages like Pillow, since according to [the Pip documentation](https://pip.pypa.io/en/stable/reference/pip_install/), an initial build still takes place in the **/tmp** directory. One way around this is to change the **TMPDIR** environmental variable:
```
mkdir /ptp/tmp
export TMPDIR=/ptp/tmp                  # pip uses this for the initial build
mkdir /ptp/pillow_install               # pip uses this for the final build
pip3 install --user pillow -b /ptp/pillow_install
rm -rf /ptp/tmp /ptp/pillow_install      # clean up after installation
export TMPDIR=''                         # Back to default value, /tmp
```

**WARNING:** The ZumLink uses the **/ptp** directory during firmware upgrades. If the ZumLink attempts a firmware upgrade and there's not enough room in the **/ptp** directory, the firmware upgrade will fail and the ZumLink may brick. Therefore, always try to keep 1 GB free in the **/ptp** directory, and _always_ clear the **TMPDIR** variable and remove the temporary directories after using them in this fashion.

## Switching from the Developer Environment to the Minimum Jail

You may reach a point where you run out of memory for either your application or for the packages you need to run the application. At this point, you will start looking around for things you can throw out, packages and tools and libraries that you don't need. 

Or you may be ready to deploy your application, but you don't want your jail to be cluttered with all the extra stuff that makes up the IQ developer environment.

What you really need is an environment like the developer environment, but with only the stuff needed for your application. You're ready for the Minimum Jail.

FreeWave have created an environment like the developer environment, but with most of the development tools stripped out. This is an official FreeWave product, but it's not for sale, and therefore it doesn't have a fancy name: it's just called the Minimum Jail. It is intended for use after you have reached one of the milestones described above.

You can obtain the Minimum Jail by sending a request to support@freewave.com.

## Installing the Minimum Jail

The Minimum Jail is distributed as a package file called **fw_devuser_applications-FWT1000MJ.xx.pkg**.

Installing the Minimum Jail will delete and replace everything in the **/home/devuser** directory. This is where most, if not all, of your application and your development work reside. Therefore, before installing the Minimum Jail, move or copy all of your work from **/home/devuser** to someplace safe. 
* You may be able to fit it in the **/ptp** directory, which is persistent storage and survives reboots and jail installations. **WARNING:** The ZumLink uses the **/ptp** directory during firmware upgrades. If the ZumLink attempts a firmware upgrade and there's not enough room in the **/ptp** directory, the firmware upgrade will fail and the ZumLink may brick. Therefore, always try to keep 1 GB free in the **/ptp** directory.
* It's slower, but safer, to use **scp** to move your work completely off the ZumLink.

Once all your work is safely moved, you can either **scp** the package file to the **/ptp** directory, or, if you're using Windows, drag and drop the package file onto the device in the File Explorer window.

The TX and RX LEDs will blink in unison while the ZumLink is installing the Minimum Jail. After the LEDs go dark and the CD LED is a solid red or green, login as **admin**. At the Freewave Shell, type the command
```
> systemInfo
```
and verify that the `rteTemplateVersion` is `FWT1000MJ.xx`. Then type the following two commands:
```
rteReset=hard
reset=now
```
to reset the ZumLink and load the Minimum Jail.

Login as **devuser** and verify that the Minimum Jail has loaded, by typing the command
```
$ cliBridge systeminfo
```
and verifying that the `rteVersion` is now `FWT1000MJ.xx`.

## Using the Minimum Jail

Install any packages or dependencies that you need, using **apt**, **apt-get**, or **pip** as described above.

Copy your work from its backup location to **/home/devuser**.

The directory **/home/devuser/bin** contains the same helper scripts as in the IQ developer environment.

The minimum jail, installed on a device running firmware v1.1.2.2, makes these resources available:
* 4.0 GB of the 4.4 GB on **/ptp**.
* 1.5 GB of the 1.9 GB on **/persist**.
* All but 45.5 MB of RAM. That’s 452.5 MB on a Z9-PE, about 959 MB on a ZIQ-PE2, and about 957 MB on a Z9-PE2.

## IMPORTANT LEGAL STUFF

**The Minimum Jail is the property of FreeWave Technology. By supplying you with a link to download the Minimum Jail, FreeWave grants to you and your organization, and ONLY you and your organization, the right to use the Minimum Jail.**

**You may use the Minimum Jail for development and deployment of your application(s), and your application(s) only. You may make additional copies of the Minimum Jail, but only for use within your organization. You may NOT transfer it or distribute copies of it to anyone outside of your organization.**

**The Minimum Jail is not authorized for redistribution outside of your organization. If someone outside of your organization asks for a copy of the Minimum Jail, you must redirect them to support@freewave.com to obtain their own copy.**

## Contents of Minimum Jail

The contents of the Minimum Jail are listed on the [[Contents of Minimum Jail]] page.