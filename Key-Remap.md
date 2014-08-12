### Changing axis properties
	AxisConfiguration axisConfig = InputManager.GetAxisConfiguration("MoveVertical");
	axisConfig.positive = KeyCode.W;
	axisConfig.negative = KeyCode.S;
	axisConfig.sensitivity = 2.0f;
	axisConfig.invert = true;
	// The AxisConfiguration class allows you to change any parameter that you can change in the custom editor window
	 
### Key remap
	private void OnGUI()
	{
		 // Scan for key
		 if(GUILayout.Button("Jump"))
		{
			// InputManager.StartKeyScan(KeyScanHandler scanHandler, float timeout, string cancelScanButton, params object[] optional)
			InputManager.StartKeyScan((key, params object[] arg) => {
				AxisConfiguration axisConfig = InputManager.GetAxisConfiguration("Jump");
				axisConfig.positive = (key == KeyCode.Backspace) ? KeyCode.None : key;
			}, 10.0f, null);
		}
		// Scan for joystick axis
		if(GUILayout.Button("Move"))
		{
			// InputManager.StartJoystickAxisScan(AxisScanHandler scanHandler, int joystick, float  timeout, string cancelScanButton, params object[] optional)
			InputManager.StartJoystickAxisScan((axis, params object[] arg) => {
				if(axis >= 0)
				{
					 AxisConfiguration axisConfig = InputManager.GetAxisConfiguration("Move");
					 axisConfig.SetAnalogAxis(0, axis); // Use axisConfig.SetMouseAxis() to change a mouse axis
				 }
			}, 0, 10.0f, null);
		}
	}