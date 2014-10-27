The _Joystick Mapping_ addon allows you to map any joystick's buttons/axis to Unity key codes/axis. The joystick mappings can be viewed in the _Mapping Explorer_ and used when you create input configurations. The addon ships with mapping wizards only for XBox 360 and PS3 controller clones but you can create your own custom wizards.

## Create a wizard settings file
This is an XML file that contains a list of all buttons and axis your joystick has. The wizard will run through the list and prompt you to press the correct button/axis on your joystick.

![](http://s20.postimg.org/bkbiwsbtp/ps3_wizard_def.png)

* name - This can be anything you want. It's used only for display purposes
* scanType - **Button** or **Axis**

## Create a mapping wizard
* Create a new scene, create an empty game-object and add the _MappingWizard_ component on it.
* Drag and drop the wizard settings file in the _MappingWizards_'s inspector.

![](http://s20.postimg.org/fxa2f7kkd/mapping_wizard.png)

* Run the scene and follow the instruction.
* Once the mapping wizard is finished you will need to enter a name for the new joystick mapping. The mapping will be saved as an XML file in _YourProjectFolder/JoystickMappings_. You can upload the file on the internet and share it with other people.

## Use the joystick mapping
To view the new joystick mapping go to _Team Utility/Input Manager_ and select _Open Mapping Explorer_.

![](http://s20.postimg.org/46w4xtrrx/mapping_explorer.png)

To convert the new joystick mapping to an input configuration open the advanced editor, go to the _File_ menu and select _Import Joystick Mapping_.

![](http://s20.postimg.org/p2nh66ual/mapping_import.png)