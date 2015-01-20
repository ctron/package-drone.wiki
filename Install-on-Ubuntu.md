# Install 

## Install Java 8

Installing Java 8 on Ubuntu 14.04 is quite a mess. There is one way to do this like the installation of the Adobe Flash plugin. A wrapper package is installed, which downloads the official Oracle JDK and installs this locally. There is an explanation right here: http://tecadmin.net/install-oracle-java-8-jdk-8-ubuntu-via-ppa/

Hopefully there will be easier ways in the future.

# Starting and stopping

Package drone uses upstart on Ubuntu.

Start package drone by:

```
$ sudo start package-drone-server
```

Stop package drone by:

```
$ sudo stop package-drone-server
```

# Initial setup

Follow the instruction to [setup of the system](https://github.com/ctron/package-drone/wiki/Setup). Of course you can skip the installation of the software.