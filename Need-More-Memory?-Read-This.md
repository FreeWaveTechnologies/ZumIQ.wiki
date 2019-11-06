The ZumLink/ZumIQ has 512 MB (three-port version) or 1 GB (four-port version) of RAM.

As of firmware version 1.1.2.2, The ZumLink/ZumIQ has about 8 GB of flash memory, organized in this fashion. The **Used** and **Avail** numbers on your unit will be different from this example.
```
devuser@freewave-ib:/ptp$ df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        241M  4.0K  241M   1% /dev
/dev/root       232M  128M   88M  60% /lib/modules
/dev/mmcblk0p7  4.4G  300M  3.9G   8% /ptp
/dev/mmcblk0p3  1.9G  1.2G  560M  68% /persist
tmpfs            32M     0   32M   0% /tmp
tmpfs            32M     0   32M   0% /run
```
This gives you a 4.4 GB nonvolatile partition, a 1.9 GB nonvolatile partition, and a 32 MB temporary partition, to work in.

The system uses the **/tmp** directory for its own purposes, including during software installation and updates using **apt**, **apt-get**, and **pip**. Since **/tmp** is only 32 MB, you may get "Out of memory" errors when trying to install or upgrade software. The contents of **/tmp** may or may not survive reboot.

The **/persist** and **/ptp** directories are nonvolatile locations that you can use to store programs and data. You do not need to access the **/persist** directory directly; you specify the **/home/devuser** directory instead. You can access the **/ptp** directory directly.

## How to take advantage of /ptp

If your program outgrows the available space in the 1.9 GB partition where **/home/devuser** is located, you can move your files to the **/ptp** directory and create a symbolic link to it in the **/home/devuser** or **/home/devuser/apps** directory, like this:
```
cd ~
(or cd ~/apps)
mv myprogram /ptp
ln -s /ptp/myprogram myprogram
```

If, in the course of your development work, you hard-reset the IQ development environment often, you may wish to create a directory **/ptp/dotfiles** and store copies of your files **.bashrc** and **.bash_aliases** in the directory, so you can restore the files quickly after a hard reset.

## Two warnings

**Always leave 1 GB free in /ptp and 256 MB free in /persist.** The system software uses these directories during firmware updates and hard resets (**rteReset=hard**, followed by **reset=now**). If there's insufficient space for the system software to complete the update, you may brick the unit.

The system software interprets files in the **/ptp** directory with suffixes **.fcf**, **.cfg**, **.lic**, **.pkg**, and sometimes **.zip** and **.txt**, as files intended for it to act upon. If you put a file with one of these suffixes on the base level of **/ptp** it may disappear without a warning and without a trace. Therefore, we suggest that you create a subdirectory in **/ptp** and put your file(s) in the subdirectory.

## If you run out of memory during a pip install

Installing Python libraries using **pip** uses a lot of space in **/tmp**. Installing large libraries, such as Pandavro, Numpy, or Pillow, can use up the entire 32 MB and cause **pip** to exit with a "Not enough memory" error.
Here are a couple of workarounds, as described in the accompanying page [[Advanced Development: the Minimum Jail]].

First, you can instruct **pip** to use an alternate location for its temporary storage:
```
mkdir /ptp/pip_install
pip install -b /ptp/pip_install <library_name>
rm -rf /ptp/pip_install
```
Second, according to [the Pip documentation](https://pip.pypa.io/en/stable/reference/pip_install/), **pip** also does a prebuild, using the location named in the environmental variable **TMPDIR**. If **TMPDIR** is not defined, it defaults to **/tmp**. On the ZumLink/ZumIQ, **TMPDIR** is not predefined. You can create the variable in order to point **pip** at a different directory for prebuilds:
```
export TMPDIR=/ptp/tmp
mkdir $TMPDIR
pip install <library_name>
rm -rf $TMPDIR
export TMPDIR=''
```

You can also use the **-b** and **TMPDIR** workarounds together.

## If you run out of memory installing Node-RED or during an npm install

Node.js uses **npm** to install libraries. The included script **/home/devuser/bin/install-node-red.sh** uses **npm** to install Node-RED. Like **pip**, **npm** uses the **/tmp** directory. You may encounter a situation where **npm** uses up the entire 32 MB and exits with a "Not enough memory" error.

In this case, set up a new **tmp** directory in **/ptp**:
```
sudo umount /tmp
mkdir /ptp/tmp
sudo chown -r devuser:devuser /ptp/tmp 
sudo mount /ptp/tmp /tmp
```

After rebooting, the original **/tmp** directory is restored.