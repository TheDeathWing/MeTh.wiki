# Installation
### Requirements
required:
* urllib
* bs4
* decorator
* future
* requests
* cfscrape

### Installation on Termux
```
apt update && apt upgrade
pkg  install git
pkg install python2
git clone https://github.com/TheDeathWing/MeTh.git
cd MeTH
termux-setup-storage
chmod +x meth.py
python2 setup.py install
python2 meth.py or /meth.py
```
### Installation on Kali Linux:
```
apt-get install python2-pip
git clone https://github.com/TheDeathWing/MeTh.git
cd MeTH
Python2 -m pip install -r requirements.txt
python2 meth.py
```