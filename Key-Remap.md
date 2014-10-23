### Changing axis properties
	AxisConfiguration axisConfig = InputManager.GetAxisConfiguration("MoveVertical");
	axisConfig.positive = KeyCode.W;
	axisConfig.negative = KeyCode.S;
	axisConfig.sensitivity = 2.0f;
	axisConfig.invert = true;
	
The AxisConfiguration class allows you to change any parameter that you can change in the custom editor window
	 
### Basic Key Remap
	private void OnGUI()
	{
		 // Scan for key
		 if(GUILayout.Button("Jump"))
		{
			InputManager.StartKeyScan((key, arg) => {
				AxisConfiguration axisConfig = InputManager.GetAxisConfiguration("Jump");
				axisConfig.positive = (key == KeyCode.Backspace) ? KeyCode.None : key;
				return true;
			}, 10.0f, null);
		}
		// Scan for joystick axis
		if(GUILayout.Button("Move"))
		{
			InputManager.StartJoystickAxisScan((axis, arg) => {
				if(axis >= 0)
				{
					AxisConfiguration axisConfig = InputManager.GetAxisConfiguration("Move");
					axisConfig.SetAnalogAxis(0, axis); // Use axisConfig.SetMouseAxis() to change a mouse axis
					return true;
				}
				return false;
			}, 0, 10.0f, null);
		}
	}
	
### Advanced Key Remap

	private void OnGUI()
	{
		//	The last parameter of the StartKeyScan method is a parameter array and is used to pass
		//	additional data to the scan handler.
		//	In this example it sends the axis name, whether we want to change the primary or secondary key
		//	and whether we want to change the positive or the negative key.
		
		//	Remap secondary positive key of the Horizontal axis
		if(GUILayout.Button("Horizontal"))
		{
			InputManager.StartKeyScan(HandleKeyScan, 10.0f, null, "Horizontal", false, true);
		}
		//	Remap primary negative key of the Vertical axis
		if(GUILayout.Button("Vertical"))
		{
			InputManager.StartKeyScan(HandleKeyScan, 10.0f, null, "Vertical", true, false);
		}
	}

	private void HandleKeyScan(KeyCode key, object[] arg)
	{
		string axisName = (string)args[0];
		bool primary = (bool)args[1];
		bool positive = (bool)args[2];
		
		AxisConfiguration axisConfig = InputManager.GetAxisConfiguration(axisName);
		if(positive)
		{
			if(primary)
				axisConfig.positive = key == KeyCode.Backspace ? KeyCode.None : key;
			else
				axisConfig.altPositive = key == KeyCode.Backspace ? KeyCode.None : key;
		}
		else
		{
			if(primary)
				axisConfig.negative = key == KeyCode.Backspace ? KeyCode.None : key;
			else
				axisConfig.altNegative = key == KeyCode.Backspace ? KeyCode.None : key;
		}
		
		return true;
	}
