### On your Enigma2 box
- install _gdbserver_
  `opkg install gdbserver`
- Launch gdbserver
  - To attach to Enigma2 if already running
    ``gdbserver localhost:9999 --attach `pidof enigma2` ``
  - To launch a new Enigma2 instance
    `gdbserver localhost:9999 /ustr/bin/enigma2`

### On a Windows dev machine
- Install gdb-multiarch. A ready compiled version can be found [here](http://static.grumpycoder.net/pixel/gdb-multiarch-windows/gdb-multiarch-9.2.zip)
- In Visual Studio Code, create a launch.json
```
{
	"version": "0.2.0",
	"configurations": [
		{
			"name": "GDB debug",
			"type": "cppdbg",
			"request": "launch",
			"program": "c:\\XTrend\\enigma2", <==== local copy of enigma2 binary
			"args": [],
			"stopAtEntry": false,
			"cwd": "${workspaceFolder}",
			"environment": [],
			"externalConsole": false,
			"MIMode": "gdb",
			"setupCommands": [
				{
					"description": "Enable pretty-printing for gdb",
					"text": "-enable-pretty-printing",
					"ignoreFailures": true
				}
			],
			"autorun": [
				"directory /Source/sc-enigma2/lib" <= supposed to map files, haven't got this quite right yet
			],
			"miDebuggerPath": "c:\\tools\\gdb\\gdb.exe",
			"miDebuggerServerAddress": "192.168.1.85:9999"
		}
	]
}
```
- Press F5 to run
- After a wait while debug symbols are pulled across from the box, you'll be able to set breakpoints, press pause, etc.

### Some gotchas
- It can sometimes take a minute or two for debug symbols to be pulled down from the box before you see any signs of progess
- Files are expected to be in the compiled location, in my case `C:\usr\src\debug\enigma2\5.4-r0\sc-enigma2`. On my dev machine they live in `c:\source\sc-enigma2\`. gdb has commands to map source directories, but I've not found the magic combination that makes it work yet.