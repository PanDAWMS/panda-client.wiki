## Introduction
This page explains how to install panda-client in JupyterLab to submit/manage analysis jobs on PanDA.

## Preparation
First, you need to set up Python 3 and JupyterLab on your computer.
[Downloading Python](https://wiki.python.org/moin/BeginnersGuide/Download) and
[JupyterLab installation guide](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html)
would help if you have to install them by yourself.

Here is an example with macOS X Big Sur, Python 3.9, venv, JupyterLab, and pip.

1. Download macOS 64-bit installer from [python 3.9.0 download page](https://www.python.org/downloads/release/python-390/) and double-click the pkg file.

1. In Finder, go to Applications &rarr; Python 3.9 and double-click Install `Certificates.command` to install trusted root certificates.

1. Open a Terminal and make a virtual environment.
```
python3 -m venv ~/mywork
cd ~/mywork
. bin/activate
```
4. Install JupyterLab via pip.
```
pip install jupyterlab
```

Now you can install panda-client on JupyterLab.

5. Start JupyterLab in a subdirectory.
```
mkdir jupyter_home
cd jupyter_home
jupyter lab
```
JupyterLab will open automatically in your browser.
You may access JupyterLab by entering the local notebook server’s [URL](http://localhost:8888/lab) into the browser. 

6. Launch a notebook and install panda-client.
```python
import sys
!{sys.executable} -m pip install panda-client
```
7. Copy the setup file and modify it if necessary.
```python
import sys
!cp {sys.exec_prefix}/etc/panda/panda_setup.example.py panda_setup.py
```

## Using panda-client API
To use panda-client API in your notebook, you need to set it up first.
```python
%run panda_setup.py
```