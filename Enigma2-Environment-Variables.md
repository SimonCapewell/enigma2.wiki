| Variable | Description |
| -- | -- |
| PYTHONPATH | Determines the directory containing the Python parts of Enigma2. Defaults to `/usr/lib/enigma2/python` |
| ENIGMA_DEBUG_LVL | 0 - Fatal<br>1 - Error<br>2 - Warning<br>3 - Info<br>4 - Debug<br>Defaults to 4 |
| ENIGMA_DEBUG_TIME | 0 - No time<br>1 - Seconds since boot<br>2 - Local time<br>Defaults to 1 |

To override during a debug session in ssh, use for example:
```
export ENIGMA_DEBUG_TIME=2
```