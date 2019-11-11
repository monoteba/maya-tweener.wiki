## Automatic Installation

Download [tweener-install.py](https://github.com/mortenblaa/maya-tweener/raw/master/tweener-install.py) and drag 
the file into Maya's viewport. The automatic install will also ask to create a shelf button for you.

You can execute the following Python commands to load the plug-in and open the tool window

```python
import maya.cmds as cmds
cmds.loadPlugin(tweener.py, q=True)
cmds.tweener()
```

The automatic installation may fail due to firewall permissions, in which case you can try the manual installation instead.

## Manual Installation

### 1. Download

Download the latest release from the [Releases](https://github.com/mortenblaa/maya-tweener/releases) page. 

### 2. Extract to the plug-ins folder

Unzip the file and copy the contents to a folder named **tweener** inside your Maya's plug-ins folder.

Typical locations for the plug-ins folder:

**Windows:** `C:\Users\<username>\Documents\maya\plug-ins\`

**macOS:** `~/Library/Preferences/Autodesk/maya/plug-ins/`

In some cases the plug-ins folder will not exists, in which case you can just create it.

### 3. Create a module file

Go to the **modules** folder inside your Maya preferences directory. Again, if it doesn't exist you need to create it.

Create a new file and name it **tweener.mod** inside the **modules** folder, and add the following lines where you replace the path to your own plug-ins directory:

Windows example:

```
+ Tweener 0.0 C:\Users\<username>\Documents\maya\modules\
MAYA_PLUG_IN_PATH +:= 
```

macOS example:

```
+ Tweener 0.0 /Users/username/Library/Preferences/Autodesk/maya/plug-ins/tweener
MAYA_PLUG_IN_PATH +:= 
```

### 4. Restart Maya

You need to restart Maya after copying the files. You can verify the installation of the plug-in by seeing if `tweener.py` shows up in the Plug-in Manager. All plug-in paths can be found using the following Python code in the Script Editor:

```python
import maya.mel
paths = maya.mel.eval('getenv MAYA_PLUG_IN_PATH').split(':')
for p in paths:
    print p
```

### 5. Launch Tweener and add a shelf button

After the plug-in is succesfully installed, execute the following three lines as Python or add them to a shelf button:

```python
import maya.cmds as cmds
cmds.loadPlugin(tweener.py, q=True)
cmds.tweener()
```

The icon is located in the **icons** folder where you installed the plug-in.