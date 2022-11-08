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