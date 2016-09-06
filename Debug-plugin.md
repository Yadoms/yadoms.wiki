As you know, a plugin is a separated process of Yadoms. Traditional debugging (debug main application to enter in the plugin code) is not available. Here is ways to debug your plugin.

# On Windows (with Visual Studio)

To debug your plugin under Windows, use this method [(source here)](https://msdn.microsoft.com/en-us/library/a329t4ed(v=vs.90).aspx) :
In the registry, add in `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows NT\currentversion\image file execution options`, a key of the name of your plugin executable (ex : `dev-fakePlugin.exe`).
Add a string value named `debugger`, containing the string `vsjitdebugger.exe`.

Next time Yadoms will start your plugin, you will prompted for open a debugger, that will stop at your plugin first line.

Now just open your source files (with File/Open menu command) to set breakpoints or debug step-by-step.

# On Linux (Ubuntu)

TODO