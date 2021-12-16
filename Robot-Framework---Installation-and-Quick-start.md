# Robot Framework - Installation and Quick start

## Installation

### Prerequisites

* python3
* python3-pip
* Internet connection

### Installation steps

The following describes a way to install RobotFramework assuming the operating system is a Linux distribution (Ubuntu recommended).

* Initialize a python virtual environment
```shell
python3 -m venv /home/$USER/robotfw
# You can change this path to fit your needs, keep in mind to change it accordingly for the following steps if you do so.
```

* Activate the virtual environment
```shell
source /home/$USER/robotfw/bin/activate
```

* Install RobotFramework
```shell
pip3 install robotframework
 ```
 
* Install Selenium library (used for webui testing)
```shell
pip3 install robotframework-seleniumlibrary
```

* Verification of the installation
```shell
robot --version
# Should returns something like the following : 
# Robot Framework 4.1.2 (Python 3.8.10 on linux)
```

## Quick start

### Test execution

* Activate the virtual environment (skip this step if it's already enabled)
```shell
source /home/$USER/robotfw/bin/activate
```

* Simple execution of an existing test
```shell
robot /home/$USER/robotfw/tests/testfile
```

After execution, that command creates 3 files in the current directory
* report.html
* log.html
* output.xml

It's possible to change the location of these output files by using the -d parameter, such as : 
```shell
robot -d /home/$USER/robotfw/output/testname/ /path/to/testfile
```



