###  Importing the plugin
* Download or clone the repository. The repository contains a Unity project with the plugin and some examples.
* Open the Unity project, in the _Project Panel_ select the folder named _InputManager_, right-click on it and select _Export Package_. 
* Open your game project in Unity and drag the package you just exported to the _Project Panel_ to import it.
* If you're using an older Unity version and you import the UI input addon you'll get a bunch of errors that originate in the **StandaloneInputModule.cs** script. To fix them, in the _Project Panel_, navigate to _InputManager/Addons/UIInputModules/Resources/ui_input_modules_, open the correct file for your Unity version, copy it's content and overwrite the content of the **StandaloneInputModule.cs**.
* If your scripts make any calls to the **UnityEngine.Input** class, you need to open the project in _MonoDevelop_ or _Visual Studio_ and replace all calls to **UnityEngine.Input** with calls to **TeamUtility.IO.InputManager**.

### Creating the input configurations
* Go to the **Team Utility > Input Manager** menu and select **Create Input Manager**.
* Go to the **Team Utility > Input Manager** menu and select **Open Input Editor**. The first time you open the _Input Editor_ you will be prompted to overwrite your project's input settings. You can also do it from the **File** menu of the _Input Editor_ at a later time.
* Use the options available in the **Edit** menu of the _Input Editor_ to set up your input configurations.

It is recommended that you have only one _Input Manager_ in your game. Add it in the first scene and enable **Dont Destroy On Load** in the inspector. You should also enable **Ignore Timescale** if you pause the game by setting the timescale to zero.

_Note: The names you'll use for the (Alt)Positive and (Alt)Negative keys are not the same as the ones you would use with the default input manager; they are the names of the [KeyCode](http://docs.unity3d.com/ScriptReference/KeyCode.html) values. The names are case insensitive. For example, instead of **2** you would use **Alpha2**._

### Using the plugin with the Unity 4.6 UI
* In order to use the plugin with the new UI introduced in Unity 4.6 you need the **UIInputModules** addon.
* When you create a new UI canvas make sure you go to the **Team Utility > Input Manager** menu and select **Use Custom Input Module**.

**If you use a Unity version lower than 4.6 skip the addon and the examples when you import the plugin.**
