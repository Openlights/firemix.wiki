### Installation on Mac OS

While Mac OS is not currently a tested platform, firemix does run on it and we have plans to eventually support it as a first-class platform.  These instructions should get you up and running for development on firemix.  They were tested on Mac OS 10.12.5, and so while these instructions might work fine on other versions, you may have to make adaptations in some places.

### 1. Install Dependencies

First of all, you'll probably need Xcode installed so that you can build pyqt5 on your system, since it doesn't seem to be distributed in binary form compatible with Python 2.

You will need Python 2.7, which is not the default Python on recent versions of Mac OS.
We recommend using [pyenv](https://github.com/pyenv/pyenv) to allow easy management of multiple Python versions on your system.  You can use it to install the latest 2.7 release and set that as your default Python if desired:

```
brew install pyenv
pyenv install 2.7.12
pyenv global 2.7.12
```

Qt and PySide need to be installed using Homebrew:

```
brew install pyqt5 --with-python --without-python3
```

Use pip to install the dependencies:

```
pip install -r requirements.txt
```

### 2. Create default files

The repository ships with example settings and playlist files to get you started (the program can not yet create them automatically).  You will need to create local copies (do not include these copies in pull requests!).  In the Linux console:

```
cp data/settings.json.example data/settings.json
```

### 3. Compile Qt resources

The GUI forms need to be run through Qt's UI compiler.  There is a script you can run to automatically compile all of the resources

```
pyenv global system
./compile-ui.sh
pyenv global 2.7.12
```

The switching of Python using `pyenv` is necessary because on Mac OS 10.12, PyQt5 is only packaged for Python 3, but firemix requires Python 2.

### 4. Startup

At this point, you should be able to run FireMix and see output on FireSim.  Use the command:
```
python firemix.py demo
```