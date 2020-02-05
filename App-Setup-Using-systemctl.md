This procedure describes the basic steps needed to get an app installed and running in the ZumIQ environment using **systemctl**.

This ony works with firmware versions v1.3.1.1 and later. For earlier firmware versions, use **runit** instead of **systemctl**. See the wiki page [[App Setup Using runit]].

#### Contents

* [Hello World Example](#hello-world-example) - Simple "Hello, World" examples in a variety of programming languages.
* [Installing and Starting](#installing-and-starting) - Step-by-step procedure explaining how to get an app running.
* [Installation Helper Script](#installation-helper-script) - Helper script that can automate parts of app installation and setup.
* [Stopping the App](#stopping-the-app) - Simplest way to stop an app from automatically starting.
* [Advanced App Control](#advanced-app-control) - More information on using tools from the "runit" package to manage services.


### Hello World Example

For the purpose of this procedure, we will use a simple Python 3 "Hello World" web app, following the procedure documented below.

### Installing and Starting

App installation and startup will be demonstrated by with a simple Python 2 web app, built on the [Flask](http://flask.pocoo.org/) web framework.

The basic procedure is:

1. [Install Prerequisites](#1-install-prerequisites)
2. [Create App Directory](#2-create-app-directory)
3. [Copy App Files to Device](#3-copy-app-files-to-device)
5. [Create systemd Service](#4-create-systemd-service)


#### 1. Install Prerequisites

First, ensure that the package index is up-to-date:
```bash
sudo apt-get update
```
(Optional) Upgrade any existing packages:
```bash
sudo apt-get upgrade
```

Python 3 is on the device by default, however for this example, pip, the Python package manager, needs to be manually installed. Skip this step if using version 1.1.0 or higher:
```bash
sudo apt-get install python3-pip
```
Finally, use **pip3** to install the Flask module:
```bash
sudo pip3 install flask
```

#### 2. Create App Directory

Login to the device as **devuser** (see **[[Logging In]]**)

Change directory to /home/devuser/apps
```bash
cd ~/apps
```
Create an app directory using the template directory. (This will create a placeholder *run* script):
```bash
cp -r template HelloDemo
```

#### 3. Copy App Files to Device

App files must be manually copied to the device using one of the techniques described on the **[[Transfer Files]]** page.

**NOTE:** If you copy the files to the device using the [[PTP Drag-and-Drop|Transfer-Files#upload-via-ptp-drag-and-drop-interface]] or [[Website|Transfer-Files#upload-via-website]], you will need to move the files from the upload location in the */ptp* directory to the app directory created above. Assuming the file is named *hello.py*:
```bash
cd /ptp
mv hello.py ~/apps/HelloDemo
```
**NOTE:** If you copy the files to the device using [[SCP|Transfer-Files#upload-via-scp]], you have the option of copying the files directly into the app directory created above.

For simple examples such as this one, the files can be created and edited directly on the device in the app directory.

For the purpose of this example, we will assume that you have a file named *hello.py* located in */home/devuser/apps/HelloDemo*, containing the following code.

```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello World!"

if __name__ == "__main__":
    app.run(host='0.0.0.0')
```

#### 4. Create systemd Service

Create a **Unit file** to define a systemd service for your HelloDemo app. Call this file hellodemo.service. You can create the file in the ~/apps/HelloDemo directory:

```bash
[Unit]
Description=Hello world systemd service.

[Service]
Type=simple
ExecStart=/usr/bin/python3 /home/devuser/HelloDemo/hello.py

[Install]
WantedBy=multi-user.target
```
This defines a simple service. The critical part is the `ExecStart` directive, which specifies the full pathnames for both the command (**python3**) that will run the app, and the app itself (**hello.py**).

Copy the Unit file to `/etc/systemd/service` and give it permissions:

```bash
sudo cp hellodemo.service /etc/systemd/system/.
sudo chmod 644 /etc/systemd/system/hellodemo.service
```

With the Unit file in the `/etc/systemd/system` directory, you are ready to test the service:

```bash
sudo systemctl start hellodemo.service
```

You can verify that the app is running by using **ps**:
```bash
ps -ef
```
This will result in something like the following:

    UID        PID  PPID  C STIME TTY          TIME CMD
    devuser   1448     1  0 Aug28 ?        00:00:01 runsvdir -P /home/devuser/service
    devuser   1505  1493  0 15:18 pts/0    00:00:00 /bin/bash
    devuser   1523  1448  0 15:18 ?        00:00:00 runsv HelloDemo
    devuser   1524  1523  0 15:18 ?        00:00:00 /bin/sh ./run
    devuser   1525  1524  1 15:18 ?        00:00:01 python hello.py
    devuser   1532  1505  0 15:20 pts/0    00:00:00 ps -ef

Note that there are three processes involved:

1. "runsvdir -P /home/devuser/service" monitors the service directory for services to run.
2. "runsv HelloDemo" is the service wrapper for the app.
3. "python hello.py" is the actual running app process.

Finally, to verify that the app is actually functioning as expected, in a web browser, go to ``<IP address>:5000``. The website should respond with "Hello, World!":

<img src="images/ZLpic7.png" />

### Stopping the App

The service can be stopped or restarted using standard systemd commands.

```bash
sudo systemctl stop hellodemo.service
sudo systemctl restart hellodemo.service
```

### Start the service when the system boots

Finally, use the `enable` command to ensure that the service starts whenever the system boots:

```bash
sudo systemctl enable hellodemo.service
```

You can use the `disable` command to disable this autostart action:

```bash
sudo systemctl disable hellodemo.service
```

### Advanced App Control

Services can be managed with a finer grain of control using the capabilities provided by the "**[runit](http://smarden.org/runit/)**" package. For comprehensive documentation on how to use those capabilities, including using the **sv** program to control service, see the documentation at the [**runit** web site](http://smarden.org/runit/).

For more information see the [sv man page](http://smarden.org/runit/sv.8.html) for details on using **sv** to manage running services.
