### 1. Install Dependencies

FireMix requires Python 2 (tested in 2.7) and the following libraries:

- PySide
- numpy
- noise
- distribute (You may have pip/distribute already.)
- yappi
- pyzmq

Use pip to install the dependencies:

```
pip install -r requirements.txt
```

Notes for installing on OS X:
 - It is recommended to try installing pyside via homebrew rather than pip
 - To compile qt from source, you may need to install cmake. If you have homebrew installed, install it using `brew install cmake`.
 - You may also need to install Qt (in order to install qmake), ie, `brew install qt`.
 - You may also need to install the `pyside-tools` package with homebrew in order to get pyside-uic.
 - You may need to use the [homebrew qt4](https://github.com/cartr/homebrew-qt4) taps to install `pyside-tools` under MacOS Sierra. `brew tap cartr/qt4 && brew install pyside-tools`

### 2. Create default files

The repository ships with example settings and playlist files to get you started (the program can not yet create them automatically).  You will need to create local copies (do not include these copies in pull requests!).  In the Linux console:

```
cp data/settings.json.example data/settings.json
cp data/playlists/default.json.example data/playlists/default.json
```

### 3. Compile Qt resources

The GUI forms need to be run through Qt's compiler.  Since we use PySide, the program is called `pyside-uic`.  There are scripts you can run to automatically compile all of the resources.

run `./compile-ui.sh`

On OS X, if you get an error like this:
```
Traceback (most recent call last):
  File "/usr/local/bin/pyside-uic", line 7, in <module>
    from PySide.scripts.uic import main
  File "/Library/Python/2.7/site-packages/PySide/scripts/uic.py", line 27, in <module>
    from PySide import QtCore
ImportError: dlopen(/Library/Python/2.7/site-packages/PySide/QtCore.so, 2): Library not loaded: libpyside-python2.7.1.2.dylib
  Referenced from: /Library/Python/2.7/site-packages/PySide/QtCore.so
  Reason: image not found
```
(possibly repeated multiple times), you can try to fix it by running these commands, replacing `/Library/Python/2.7/site-packages/PySide/` with the path from the error message:
```
for i in Core Gui Network Declarative; do for j in pyside shiboken; do
    install_name_tool -change lib$j-python2.7.1.2.dylib @loader_path/lib$j-python2.7.1.2.dylib /Library/Python/2.7/site-packages/PySide/Qt$i.so
done; done
install_name_tool -change libshiboken-python2.7.1.2.dylib @loader_path/libshiboken-python2.7.1.2.dylib /Library/Python/2.7/site-packages/PySide/libpyside-python2.7.1.2.dylib
```

### 4. Startup

At this point, you should be able to run FireMix and see output on FireSim.  Use the command:
```
python firemix.py demo
```