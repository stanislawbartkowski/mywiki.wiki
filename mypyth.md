| Command | Description | Example
| - | - | - |
| pip list | List installed packages 
| python3 -m pytest /dir/* | Run tests in the directory 

### VSC pytest discovery

The name of the file containing the test should follow the pattern **test_...py**. Otherwise, not tests would be found.<br>

For instance<br>
* mytests
  * test_1.py
  * test_2.py

### VSC PYTHONPATH directory

```JSON
{
    "python.testing.pytestArgs": [
        "mytests1","mytests"
    ],
    "python.testing.unittestEnabled": false,
    "python.testing.pytestEnabled": true,
    "python.envFile": "${workspaceFolder}/.env"
}  
```

.env<vr>

```
PYTHONPATH=/Users/stanislaw.bartkowski/work/testp
```