# Checker
Configs modules path is:
```
MeTH/modules/configs
```
Please, add configs modules in config path for new releases. Every subdirectory should have an `__init__.py` file or don't will work.
Tree dir:
```
▾ MeTH
  ▸ core
    utils.py
    ▾ Modules
      ▾ configs
      ▸ Spotify 
      ▸ Minecraft
      ▾ Blim
        __init__.py
        blim.py
```
## Checker Skeleton
```python
import os, sys
import requests
from MeTh.core.modules import *
from MeTh.utils import *
from MeTH.core.exceptions import *

class Checker(Checker):
   __info__ = {
     "Name": "Spotify Checker",
     "Authors": (
                   "Mr-Z3r0"
                ),
     "Version":"0.1",
     "LastModified": "13-02-2020",
     "StartText": "Spotify checker v0.1",
     "Description": "Spotify Account checker.\n"
                    "See more in https://t.me/S0ZS78"
   }
   combo = OptString("", "Insert your combolist")
   def run(self):
     *Be creative*
```

**Librariers**
In all modules line should be:
```python
from MeTh.core.modules import *
```
Because it import attributes, inputs, etc.
You can import:
```python
from MeTh.core.utils import *
```
it import utils. Example:
```python
 Print_error("Error")
 Print_success("Success!!")
```
Librariers for checkers:
If you want make pettions to pages you should import any library. For example:
```python
import requests 
```
You are importing requests library it work for make GET, POST pettions and more. You can play with it :+1: 
Import your own libraries for pettions. You can add you custom inputs. 

**Module Information**
```python
  __info__ = {
     "Name":"Example",
     "Authors": "Mr-Z3r0",
     "Description": "Add  your description",
     "LastModified":"DD-MM-YY"
  } 
```
__info__ dict contains all information about config modules. Keys: Name, Authors, Description, LastModified are important don't leave in blank or it can generate errors.

**Inputs**
You can add custom attributes, for example:
```python
Name = OptString("", "Please set an file") 
```
And with command set user can set it:
`set Name *dirname*`
If you want user set and directory and it will check use:
```python
 combo = OptString("", "Set description")
```
combo say to interpreter it will be a directory. But, you can use too:
```python
proxylist = OptString("","proxylist please")
# or Try with
wordlist = OptString("", "Set value here")
```
I'll modify it. I'll add input only for dirs without keywords :)
**Run function**
```python
  def run(self):
     """
     It is the most important function of the class. Never forget it.
     : return String :
     """
     String = "It work!!"
     return Strint
```
