	private void CreateKeyboardConfiguration()
	{
		InputManager.CreateInputConfiguration("MyKeyboardConfig");
	 
		InputManager.CreateDigitalAxis("MyKeyboardConfig", "Horizontal", KeyCode.D, KeyCode.A, 3.0f, 3.0f);
		InputManager.CreateDigitalAxis("MyKeyboardConfig", "Vertical", KeyCode.W, KeyCode.S, 3.0f, 3.0f);
		InputManager.CreateButton("MyKeyboardConfig", "Jump", KeyCode.Space);
	 
		InputManager.SetConfiguration("MyKeyboardConfig");
	}
	 
	private void CreateJoystickConfiguration()
	{
		InputManager.CreateInputConfiguration("MyJoystickConfig");
		InputManager.CreateAnalogAxis("MyJoystickConfig", "Horizontal", 0, 0, 1.0f, 0.1f);
		InputManager.CreateAnalogAxis("MyJoystickConfig", "Vertical", 0, 1, 1.0f, 0.1f);
		InputManager.CreateButton("MyJoystickConfig", "Jump", KeyCode.JoystickButton0);
	 
		InputManager.SetConfiguration("MyJoystickConfig");
	}

*InputManager.CreateButton* and *InputManager.CreateDigitalAxis* have overloads that take secondary keys.