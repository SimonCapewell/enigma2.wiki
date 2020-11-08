### On your Enigma2 box
- install _gdb_ `opkg install gdb`
- install _pip_ `opkg install python-pip`
- install _debugpy_ Python package `pip debugpy`
- To launch Enigma2 with the debugger, put this in _mytest.py_ `import debugpy; sys.argv = []; debugpy.listen(("192.168.1.85", 9998))`
  Note that the IP address must be specified, not a hostname.
- Attaching to an existing Enigma2 process isn't supported yet. Command would be ``python -m debugpy --connect 192.168.1.85:9998 --pid `pidof enigma2` ``
- Run `enigma2`

### On a dev machine
- In Visual Studio Code, create a launch.json
```
{
	"version": "0.2.0",
	"configurations": [
		{
			"name": "Attach to Enigma2",
			"type": "python",
			"request": "attach",
			"pathMappings": [
				{
					"localRoot": "${workspaceRoot}\\lib\\python",
					"remoteRoot": "/usr/lib/enigma2/python",
				}
			],
			"port": 9998,
			"host": "192.168.1.85",
			"justMyCode": false, // Need this because our code is under /usr/lib
		}
	]
}
```
- Press F5 to attach
- Note that running with the debugger attached doesn't seem terribly stable. The e2 process can crash with sigfault occasionally