# Installation - Linux
## Linux is the preferred way to run our GUI

### Clone the repository
```
git clone https://github.com/meharkhurana03/ReBound
```
> **_NOTE:_** If any command doesn't exist, run sudo apt-get install <command> for Debian based systems

### Check your python version

This fork has been tested on python3.8, may also work on python3.6/7
```
python3 --version
```
### Install dependencies
```
//install pipenv
pip install pipenv
​
//Add bin to path to faciliate running pipenv
export PATH=$PATH:/home/[your_username]/.local/bin/
​
//Navigate to src directory
cd ReBound/src
​
//Finally, install dependencies
pipenv install
// if this fails, try running `pipenv install --skip-lock`
```
> **_NOTE:_** Adding the export line to your .bashrc ensures that all new shells have the correct environment variable setup

### Finished
Now that all dependencies are installed, you are ready to use the GUI application.

> **_NOTE:_** This tutorial only installs the base dependencies for the visualization application. To use conversion tools, you may need to augment your environment. Instructions to do this for each conversion tool are found in their section