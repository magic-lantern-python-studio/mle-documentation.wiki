This document describes how to set up and use a python virtual environment. A virtual environment is a self-contained directory tree that contains a Python installation for a particular version of Python, plus a number of additional packages.

# Resources
* venv - Creation of virutal environments: https://docs.python.org/3/tutorial/venv.html

# Create a Virtual Environment

To create a virtual environment, use:

````
python3 -m venv /path/to/new/virtual/environment
````

Note: You may need to install the venv package:

````
sudo apt-get install python3-venv
````

# Use a Virtual Environment

To use the new virtual environment, do:

````
source /path/to/new/virtual/environment/bin/activate
````

This will start up a shell using the python3 packages and modules configured in the _/path/to/new/virtual/environment_ directory.