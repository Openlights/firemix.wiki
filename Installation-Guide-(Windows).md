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

### Firesim Installation (Python 3)

Install the latest Python 3.
Install PyQt5 with `pip3 install PyQt5`
Install other dependencies with `pip3 install -r requirements.txt`
Launch with `python firesim.py <scene>`