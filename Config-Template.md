```
<dnsi>
/* Main parameters */

// compilation mode
<target value="winexe" />

// optional autorun (default is false)
<autorun value="(true|false)" />

// optional entry point of the program (can be autodetected)
<entrypoint value="MyApp.Program" />

// if needed, the output filename
<output value="myApp.exe" />

/* Install options */
<shortcut target="desktop" /> 
<shortcut target="startmenu" />

/* Required libraries */
<library file="C:\MyLibraries\MyLibrary.dll" />
<library file="SomeGAC.dll" />

/* Local source code files */
<link src="Program.cs" />
<link src="./Main.Designer.cs" />
<link src="Main.cs" />

/* Remote source code files */
<link src="http://www.myhost.com/remoteSource/SomeVBNet.vb" />
<link src="http://www.myhost.com/remoteSource/Utils.cs" />

</dnsi>
```
