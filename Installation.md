## Dependencies
The plugin requires the [panda3d](https://github.com/panda3d/panda3d) package to work. 

To satisfy the dependencies, you need to take a few steps.

### Step 1

Update pip, in the blender, go to the scripting tab.

![Image alt](https://github.com/serkkz/res/blob/master/ModColor.png)

In the python prompt, enter: 

![Image alt](https://github.com/serkkz/res/blob/master/ModColor.png)

```py
import pip
```

Click button, "Enter" and enter:

```py
pip.main(['install', '--upgrade', 'pip'])
```

![Image alt](https://github.com/serkkz/res/blob/master/ModColor.png)

After the pip update message, enter:

```py
pip.main(['install', 'panda3d'])
```
![Image alt](https://github.com/serkkz/res/blob/master/ModColor.png)

Do not pay attention to the warnings, they will not affect the functionality of the plugin.

### Step 2

Now you can install the plugin.

1. Download it the plugin as a [zip](https://github.com/serkkz/Panda3DTools/archive/refs/heads/main.zip) file.
2. Opening the settings window `Edit -> Preferences... -> Add-ons`
3. Press the button `Install...`
4. And select the previously downloaded zip file
5. Find the plugin and check the box for activation.
6. Press `N` button and go to the `PandaTools` tab