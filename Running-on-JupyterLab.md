## Introduction
This page explains how to install the panda-client package in Jupyter lab to submit/manage analysis jobs on PanDA.

## Preparation
First, you need to set up Python 3 and JupyterLab on your computer.
[Downloading Python](https://wiki.python.org/moin/BeginnersGuide/Download) and
[JupyterLab installation guide](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html)
would help if you have to install them by yourself.

Here is an example with macOS Big Sur, Python 3.9, venv, JupyterLab, and pip.

1. Download macOS 64-bit installer from [python 3.9.0 download page](https://www.python.org/downloads/release/python-390/) and double-click the pkg file.

1. Go to Applications &rarr; Python 3.9 and double-click Install `Certificates.command` to install trusted root certificates.

```python
import sys
!{sys.executable} -m pip install panda-client
```

```python
%run panda_setup.py
```