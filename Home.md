# Tomcat Control Script

This script is designed to make using Tomcat as a daemon easier; it is primarily designed for developers to use (and makes it easy to kill tomcat - this will help test your error recovery logic, and is also faster than waiting for an orderly shutdown). It is also helpful when managing Tomcat remotely, because environment variables (such as memory min/max sizes) can be tuned in a separate `conf/tomcat.conf` property file.

## Installation
Copy ```control.sh``` into the bin/ folder of Apache Tomcat installation. Next, run
```
./control.sh install
```

scripts will be created for `start.sh`, `stop.sh`, `kill.sh`, etc. and the previous `startup.sh` and `shutdown.sh` scripts will be removed.

## Use

Call `(tomcat)/bin/start.sh` or `(tomcat)/bin/stop.sh` from anywhere on your system. The script will change working directory, locate Java, switch to the Tomcat user and then execute the command.

## Removal
To remove the control script and restore `startup.sh` and `shutdown.sh`, simply run:
```
./control.sh uninstall
```

## Launching
The script will automatically sudo to the owner of the tomcat folder

## init.d script
Copy the `tomcat` script from this repository into `/etc/init.d` and run:
```
update-rc.d tomcat defaults
```

Optionally, update `/etc/init.d/tomcat` to specify the `TOMCAT_USER` variable (which will ensure that root privileges will be shed before calling the control script.