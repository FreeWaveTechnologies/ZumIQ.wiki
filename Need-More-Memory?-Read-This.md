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

## The /data directory: /ptp's companion

Because of the **/ptp** directory's primary purpose as a PTP repository, and because of the limitations of the PTP protocol, the **/ptp** directory can manage a maximum of 32,000 files. For this reason, it's not a good place to offload several megabytes of data or programs. That's why the 4.4 GB partition has another directory, the **/data** directory.

The **/data** directory sits unused most of the time. This could be because it's owned by root and is read-only:
```
devuser@freewave-ib:~$ ls -ld /data
drwxr--r-- 5 root root 4096 May  1 15:16 /data
```
Executing the command `sudo chmod 777 /data` opens up the **/data** directory and makes it accessible to all users.

Trying to cram too many large applications, and their data files, into the  **/home/devuser/apps** directory may quickly fill up the 1.9 GB partition. This can cause not just your application, but all apps running on the ZumLink, to stop working right. Linux's _symbolic link_ feature allows you to store your files in the **/data** directory, and link to them from the **/home/devuser** directory. In this way, all of the normal Linux (or Python or Node.js or ...) functions and applications can access your files as if they were residing in **/home/devuser**, even though they are physically residing on the 4.4 GB partition.

_(Side note: If you need to install Java 11 on the ZumLink, in order to run Ignition Edge 8.0.x or Java-based AWS lambdas, then create the symbolic links and install Java in the 4.4 GB partition.)_

RTE updates and hard resets completely erase the 1.9 GB partition. Since the 4.4 GB partition is not erased during RTE updates or hard resets, this also gives you a good way to preserve your apps and data. The symbolic links are stored on the 1.9 GB partition, so they will have to be re-created, but that's much easier than reloading an entire application.

Use of the **/data** directory is illustrated in the following two examples.

### Example 1: Application Data and Log files 

Suppose you have an application, **my_app** which will need a place to store data files and log files. The following sequence of commands will create directories for those files on the **/data** directory.
```
sudo chmod 777 /data
mkdir -p /data/my_appdata
mkdir -p /data/my_applogs
cd /home/devuser/apps/my_app
ln -s /data/my_appdata data
ln -s /data/my_applogs logs
```

Now, when your app writes files to the **data** or **logs** directory, they will be physically stored on the 4.4 GB drive, but accessible through the **/home/devuser/apps/my_app** directory, as the following screen capture shows.
```
devuser@freewave-ib:~/apps/my_app$ ls
data  logs  my_app.py
devuser@freewave-ib:~/apps/my_app$ ls -l
total 4
lrwxrwxrwx 1 devuser devuser 16 Sep  9 16:01 data -> /data/my_appdata
lrwxrwxrwx 1 devuser devuser 16 Sep  9 16:01 logs -> /data/my_applogs
-rw-r--r-- 1 devuser devuser 37 Sep  9 16:01 my_app.py
devuser@freewave-ib:~/apps/my_app$ ls data
datafile1  datafile2
devuser@freewave-ib:~/apps/my_app$ ls /data/my_appdata
datafile1  datafile2
devuser@freewave-ib:~/apps/my_app$ ls logs
logfile1.log
devuser@freewave-ib:~/apps/my_app$ ls /data/my_applogs
logfile1.log
devuser@freewave-ib:~/apps/my_app$
```

### Example 2: The Entire **/apps/** directory

Suppose you know that your application(s) will be too big for the 1.9 GB partition, and it's not even worth your time to try to install them there.

So, before you install anything, simply relocate the entire directory **/home/devuser/apps** to the **/data** directory.
```
sudo chmod 777 /data     # if you haven't done this already
mkdir -p /data/apps
cd /home/devuser/apps/
cp -r * /data/apps/.     # (optional) copies existing content before creating the link
rm -rf apps              # deletes the apps directory
ln -s /data/apps apps    # puts the symbolic link in its place
```

### A Hint or Mnemonic for Symbolic Links

The command `ln -s` takes two arguments. Think of `ln -s` as being similar to the copy command, `cp`. The first argument is the item that already exists, like **/data/apps**. The second argument is the item that you want to link (or copy) it to, which doesn't exist until you execute the command.

As an additional note, `ln -s` works for files and directories. You can link to a file as easily as you link to a directory. The following command creates a symbolic link, **file2**, which allows a user to access **file1** without typing the super-long pathname.
```
ln -s /super/long/and/difficult/to/type/without/errors/path/to/file1 file2
```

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