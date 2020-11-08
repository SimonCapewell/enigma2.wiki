### On your Enigma2 box
- Install _gdb_, _python-pip_ and the _debugpy_ Python package
  ```
  opkg install gdb python-pip
  pip debugpy
  ```
- To launch Enigma2 with the debugger, put this in _mytest.py_
  ```
  import debugpy; sys.argv = []; debugpy.listen(("192.168.1.85", 9998))
  ```
  Note that the IP address has to be must be specified, not a hostname.
- Attaching to an existing Enigma2 process isn't supported yet. Command would be 
  ```
  python -m debugpy --connect 192.168.1.85:9998 --pid `pidof enigma2`
  ```
- Run `enigma2`

### On a dev machine
- In Visual Studio Code, create a _launch.json_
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