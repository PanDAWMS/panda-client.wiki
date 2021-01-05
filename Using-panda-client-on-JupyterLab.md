## Introduction
This page explains how to submit/manage analysis on PanDA using JupyterLab.

### 0. Preparation
First, you need Python 3 and JupyterLab.
[Downloading Python](https://wiki.python.org/moin/BeginnersGuide/Download) and
[JupyterLab installation guide](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html)
would help if you have to install them by yourself on your computer.

Here is an example of setup procedures with macOS X Big Sur, Python 3.9, venv, JupyterLab, and pip.

1. Download macOS 64-bit installer from [python 3.9.0 download page](https://www.python.org/downloads/release/python-390/) and double-click the pkg file.

1. In Finder, go to Applications &rarr; Python 3.9 and double-click `Install Certificates.command` to install trusted root certificates.

1. Open a Terminal and make a virtual environment.
```
$ python3 -m venv ~/mywork
$ cd ~/mywork
$ . bin/activate
```
4. Install JupyterLab via pip.
```
$ pip install jupyterlab
```
5. Start JupyterLab in a subdirectory.
```
$ mkdir jupyter_home
$ cd jupyter_home
$ jupyter lab
```
JupyterLab will open automatically in your browser.
You may access JupyterLab by entering the local notebook server’s [URL](http://localhost:8888/lab) into the browser.

You should do hereafter all procedures in Jupyter notebook.

## Table of contents

### 1. Installation of panda-client [[notebook](https://github.com/PanDAWMS/panda-client/blob/master/notebooks/installation.ipynb)]
### 2. Setup [[notebook](https://github.com/PanDAWMS/panda-client/blob/master/notebooks/setup.ipynb)]
### 3. Using python API [[notebook](https://github.com/PanDAWMS/panda-client/blob/master/notebooks/run.ipynb)]
### 4. Using client tools [[notebook](https://github.com/PanDAWMS/panda-client/blob/master/notebooks/magic.ipynb)]