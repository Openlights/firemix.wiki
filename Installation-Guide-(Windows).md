### 1. Install Dependencies

FireMix requires Python 2.7 and the following libraries:

- PySide
- numpy (Download the binary installer [here](http://sourceforge.net/projects/numpy/files/latest/download))
- scipy (Download the binary installer [here](http://sourceforge.net/projects/scipy/files/latest/download))
- noise
- distribute (You may have pip/distribute already.)
- yappi (may require Visual C++ 9.0 from https://www.microsoft.com/en-us/download/details.aspx?id=44266)
- pyzmq

On Windows, start by making sure you can run `python` and `pip` from the command line (make sure your PATH includes the Python directories, usually `C:\Python27` and `C:\Python27\Scripts`)

Then, install the rest of the dependencies using pip:

```
pip install -r requirements.txt
```

### 2. Create default files

The repository ships with example settings and playlist files to get you started (the program can not yet create them automatically).  You will need to create local copies (do not include these copies in pull requests!).  In the command line:

```
copy data/settings.json.example data/settings.json
copy data/playlists/default.json.example data/playlists/default.json
```

(You can also just use Windows Explorer to copy and rename the files)

### 3. Compile Qt resources

The GUI forms need to be run through Qt's compiler.  Since we use PySide, the program is called `pyside-uic`.  There are scripts you can run to automatically compile all of the resources.

Run the script `compile-ui.bat`.


### 4. Startup

At this point, you should be able to run FireMix and see output on FireSim.  Use the command:
```
python firemix.py demo
```

### Firesim Installation notes (Python 3)

- Install the latest Python 3.
- Install PyQt5 with `pip install PyQt5`
- Install other dependencies with `pip install -r requirements.txt`
- Launch with `python firesim.py <scene>`

### Firemix installation notes (Python 3)

- Install the latest Python 3
- Grab the appropriate numpy+mkl wheel package for your python: http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
- Grab the appropriate scipy wheel package for your python: http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy
- Install with (for example) `pip install numpy-1.13.1+mkl‑cp36‑cp36m‑win32.whl` and `pip install scipy-0.19.1-cp36-cp36m-win32.whl`
- Install PyQt5 with `pip install PyQt5`
- Install the rest of the dependencies with `pip install -r requirements.txt`
- Compile the UI by running `compile-ui.bat`
- Launch with `python firemix.py <scene>`