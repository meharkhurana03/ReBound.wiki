# Installation - MacOS

### Clone the repository
```
git clone https://github.com/meharkhurana03/ReBound
```

### Check your python version

Our tool supports python 3.6-3.8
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

//install geos, libomp via homebrew
brew install geos
brew install libomp
​
//Finally, install dependencies
pipenv install
// if this fails, please run `pipenv install --skip-lock`


// If you're unable to find the pipenv location, you can run:
python3 -m pipenv install
```
> **_NOTE:_** Adding the export line to your .bashrc ensures that all new shells have the correct environment variable setup

### Finished
Now that all dependencies are installed, you are ready to use the GUI application.