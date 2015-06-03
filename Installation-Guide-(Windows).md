### 1. Install Dependencies

FireMix requires Python 2 (tested in 2.7) and the following libraries:

- PySide
- numpy
- noise
- distribute (You may have pip/distribute already.)
- yappi (may require Visual C++ 9.0 from https://www.microsoft.com/en-us/download/details.aspx?id=44266)
- pyzmq

On Windows, start by installing pip [http://stackoverflow.com/questions/4750806/how-to-install-pip-on-windows]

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