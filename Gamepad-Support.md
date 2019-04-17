# Standardized Gamepad Input
In order to make gamepads easier to manage the plugin comes with a system that allows you to map various gamepads to a single, standardized, set of buttons and axes(modeled after the Xbox controller). The mapping of an arbitrary gamepad layout to the standard layout is done through a script that implements the **IGamepadStateAdapter** interface. At the moment the plugin ships with three gamepad adapters which can be enabled by adding the respective component on the _Input Manager_ game-object.

# Standard Layout
The standard layout is modeled after the Xbox controller and contains the following buttons and axes:
* **LeftThumbstickX** & **LeftThumbstickY** - Left analog stick.
* **RightThumbstickX** & **RightThumbstickY** - Right analog stick.
* **DPadX** & **DPadX** - DPad axes. For gamepads where the DPad is a series of buttons the axes are simulated from the button input, same as **Digital Axis** bindings.
* **LeftTrigger** & **RightTrigger** - Trigger axes. For gamepads with buttons instead of analog triggers the triggers are simulated from the button input, same as **Digital Axis** bindings.
* **LeftStick** & **RightStick** - The buttons that work by pressing down on the analog sticks.
* LeftBumper & RightBumper
* **DPadUp, DPadDown, DPadRight, DPadLeft** - DPad buttons. If the gamepad uses axes instead of buttons for the DPad the buttons will be simulated, same as **Analog Button** bindings.
* **Back** & **Start**
* ********ActionBottom, ActionRight, ActionLeft, ActionTop******** - These buttons map to **A**, **B**, **X** and **Y** respectively on the Xbox controller.

All these values are available in the input editor if you set the binding type to **Gamepad Button**, **Gamepad Analog Button** or **Gamepad Axis**.

