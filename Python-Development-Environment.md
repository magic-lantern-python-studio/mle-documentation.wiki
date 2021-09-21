This page describes how to set up the Python development environment for building Magic Lantern Python Studio.

# Table of Contents

# Linux Playtform

These instructions may be used to set up the Python development environment for the Linux Platform. They have been tested using the Ubuntu 18.04 LTS 64-bit operating system.

## Resources

* [How to Install Python3](https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-programming-environment-on-ubuntu-18-04-quickstart)

## Install Python

Update and upgrade your system to ensure that your shipped version of Python 3 is up-to-date.

````
sudo apt update
sudo apt -y upgrade
````

Check which version of Python 3 is installed by typing:

````
python3 -V
````

#### Install pip

To manage software packages for Python, install _**pip**_, a tool that will install and manage libraries or modules to use in your projects.

````
sudo apt install -y python3-pip
````
 
Python packages can be installed by typing:

````
pip3 install package_name
````