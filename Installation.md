# Ubuntu 14.04

## Install Java 8

Installing Java 8 on Ubuntu 14.04 is quite a mess. There is one way to do this like the installation of the Adobe Flash plugin. A wrapper package is installed, which downloads the official Oracle JDK and installs this locally. There is an explanation right here: http://tecadmin.net/install-oracle-java-8-jdk-8-ubuntu-via-ppa/

Hopefully there will be easier ways in the future.

## Add repository

This step is only required once. It will add the APT repository to your system.

Install the package signing key:

```
sudo apt-key adv --keyserver hkp://keys.gnupg.net --recv-keys 97A336A9320E6224
```

And create a new file to add the repository `/etc/apt/sources.list.d/PackageDrone.list`:
```
deb http://repo.dentrassi.de/apt package-drone main
```

You can use the following command for creating the file:
```
sudo sh -c "echo deb http://repo.dentrassi.de/apt package-drone main > /etc/apt/sources.list.d/PackageDrone.list"
```

## Installing the package

Refresh the package cache before installing:

```
sudo apt-get update
```

And then install the package:

```
sudo apt-get install package-drone-server
```

## Starting and stopping

Package Drone uses upstart on Ubuntu.

Start package drone by:

```
$ sudo start package-drone-server
```

Stop package drone by:

```
$ sudo stop package-drone-server
```

## Uninstalling

Uninstall package drone:

```
sudo dpkg --purge package-drone-server
```

# CentOS 7

## Install Java 8

Installing Java 8 on CentOS is no better. There are official packages of Java 8 from Oracle: https://www.java.com Be sure to download the right (JRE is ok) version and install it using RPM.

This is easier than Ubuntu. However the name of the RPM package contains the version of Java. Instead of providing "jre" with version 1.8.x, they provide "jre-1.8.x" with version 1.8.x.

Adding a dependency impossible that way, since it would force one to reference a jre with a specific version. Once an updated version is available, you could not install package drone with that newer version. So it is not possible to add any (reasonable) dependency at all on CentOS (and RHEL).

## Add repository

This step is only required once. It will add the YUM repository to your system.

Create a new file `/etc/yum.repos.d/pdrone.repo`:
```
[PackageDrone]
name=Package Drone Repository
baseurl=http://repo.dentrassi.de/yum
enabled=1
gpgcheck=1
gpgkey=http://repo.dentrassi.de/PD-GPG-KEY
```

## Install package

Run as root:

```
# yum install package-drone-server
```

The first time it will ask you if you want to import the GPG used for signing Package Drone. You need to answer "yes" or disable the GPG check instead.

## Uninstalling

In order to uninstall Package Drone issue the following command:

```
# rpm -e package-drone-server
```

# Initial setup

Follow the instruction to [setup of the system](https://github.com/ctron/package-drone/wiki/Setup). Of course you can skip the installation of the software.