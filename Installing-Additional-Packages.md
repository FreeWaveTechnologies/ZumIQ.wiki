Since the ZumLink uses a Linux operating system, it is almost infinitely expandable, subject to the restrictions of memory, disk space, and CPU power. This article describes some tools that you can use to easily add functionality to the ZumLink.

## Using apt or apt-get

The ZumLink's RTE is based on Debian Linux. This makes it easy to add functionality to the ZumLink using the tool `apt-get` or its more modern equivalent, `apt`. For example, although the default ZumLink RTE editor is **Tiny Vim**, this can be extended into the full-featured **[Vim](https://www.vim.org/)** by executing the command
```
sudo apt install vim
```

Note that `apt` must always be preceded by `sudo` on the ZumLink.

## Using pip or pip3 for Python

Python is ideally suited for app development on a ZumLink. Python packages can be added using either `apt` or Python's own `pip` installation tool. The ZumLink RTE includes both Python3 and Python 2.7. [Support for Python 2.x was discontinued on January 1, 2020](https://pythonclock.org/), and it is included only for backwards compatibility. *FreeWave strongly recommends that future development be done only in Python3.*

Python's package-management tool is called `pip`. Python3 is invoked using the command `python3`, not `python`, and Python3 packages must be installed using `pip3`, not `pip`. Older versions of the RTE do not include `pip3`. It must be installed using the command
```
sudo apt install python3-pip
```
and is invoked using the command
```
pip3 install <packagename>
```

Many Python packages can be installed using either `apt` or `pip`. Generally, `apt` installs a precompiled binary, and installation is faster and more trouble-free than `pip`. On the other hand, the `apt` binaries may be older than the versions available using `pip`, and so many developers prefer to download and compile the fresher versions using `pip`. 

For example, the `protobuf` package can be installed using:
```
sudo apt install python3-protobuf
-or-
pip3 install protobuf
```

### More about Python 2.7 versus Python3

Most of the dust has settled with regards to the Python 2.7 to Python 3 transition.  However, some users will suffer through the ambiguity of `python` vs. `python3` and `pip` vs. `pip3`. The most common effect is an unexpected error message during program execution complaining about a missing module or missing package.

With the release of **Device Firmware FWT2024** FreeWave has introduced *Python 3.7* in the Linux RTE distributions of **FWT2021** as the default python distribution.

Many, if not most, problems with Python dependencies will be a result of mistakenly installing a Python 2.7 version of a package instead of a Python3 version (*always* use `pip3`, not `pip`, or if using `apt`, make sure to install the `python3-packagename` version of a package), or mistakenly executing a Python3 script with the Python 2.7 command (*always* use `python3 filename.py`, not `python filename.py`).

Advanced users, or users who tire of the frustration, may choose to go into the */usr/bin* directory and create symbolic links for `python` and `pip` that point to `python3` and `pip3`, to eliminate the ambiguity.

## Using npm for Node.js

Node.js is another powerful language ideally suited for app development on a ZumLink. Node.js uses its own package manager, `npm`. It is invoked using the command
```
npm install <packagename>
```

## Dependencies

Many packages rely on functions available in other packages, and therefore, those other packages must also be installed. Because package A depends on packages B, C and D, those packages are referred to as *dependencies*. The tools `apt`, `apt-get`, `pip` and `npm` do a fairly good job of sorting out dependencies, but they aren't perfect.

Careful examination of error messages generated during package installation or during program execution will reveal the missing dependencies. On the ZumLink, a common dependency for packages is the package 'gcc'. Because of space limitations on the ZumLink, and because not every user or application requires it, 'gcc' is omitted from the default RTE installation. It can be installed using either the `apt` command, or by running the `install-essentials.sh` helper script:
```
sudo apt install gcc
-or-
cd ~/bin
./install-essentials.sh
```

## Using Conda to manage dependencies

Rather than pore over error messages to find missing dependencies, you may wish to consider using [**Conda**](https://docs.conda.io/en/latest/miniconda.html) to install packages and manage dependencies. Conda is relatively small, and fits well on a ZumLink.

Before getting **Conda**, you must make sure that the date is correct on the ZumLink. If the date is not correct, you will get the following error messages when trying to install **Conda**.
```
ERROR: The certificate of 'repo.anaconda.com' is not trusted.
ERROR: The certificate of 'repo.anaconda.com' is not yet activated.
```

**Conda** on the Zumlink needs this script to bootstrap.
```
wget http://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-armv7l.sh
chmod +x Miniconda3-latest-Linux-armv7l.sh
./Miniconda3-latest-Linux-armv7l.sh
```

After installing `conda`, you can create and activate an env such as:
```
conda create -n myProjectEnv python
source activate myProjectEnv
```

The popular Python image-processing package `Pillow` depends on several other packages, and its installation demonstrates how `conda` solves the dependency issues.
```
conda install -n myProjectEnv pillow
```

Once it's all installed, you can use `conda list` to check the setup and you will see:
```
(myProjectEnv)devuser@freewave-ib:~/miniconda3/bin$ conda list

    packages in environment at /home/devuser/miniconda3/envs/myProjectEnv:
    #
    freetype 2.5.2 2
    html5lib 1.0.1 <pip>
    jpeg 8d 0
    libpng 1.6.17 0
    ...
```
 
Conda on ARM is a little bit downrev, so it may not be a fit for everyone, but you may find it useful. You can even use it to install a different version of Python, as in this example:
```
conda create -n MyProjectEnv python=3.4
```

## Running out of memory

Using `pip` to install some large Python packages, such as **Pillow** or **pandavro**, can fail because the ZumLink runs out of memory during the installation. Two strategies to avoid this situation are:
1. Install the dependencies first, one at a time, then install the top-level package
2. Specify a different *temporary directory* for `pip` to use.

More details on these strategies can be found in [this article in the wiki](https://github.com/FreeWaveTechnologies/ZumIQ/wiki/Advanced-Development%3A-the-Minimum-Jail#adding-more-python-packages-with-pip).
