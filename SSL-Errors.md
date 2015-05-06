Some users have experienced ssl connection errors similar to the following:
` _ssl.c:499: error:14077438:SSL routines:SSL23_GET_SERVER_HELLO:tlsv1 alert internal error`

___
###Related Issues:###
___

[#1231 (Main Discussion)](https://github.com/SiCKRAGETV/sickrage-issues/issues/1231)

[#1457](https://github.com/SiCKRAGETV/sickrage-issues/issues/1457)

[#1403](https://github.com/SiCKRAGETV/sickrage-issues/issues/1403)

[#1329](https://github.com/SiCKRAGETV/sickrage-issues/issues/1329)

___
###Causes:###
___

* You have pyOpenSSL > v0.13.1 and do not have the Python cryptography module installed
___
###Solutions:###
___

1. Downgrade pyOpenSSL (Best/Easiest Solution, should work on all platforms)
`sudo pip install pyopenssl==0.13.1`


2. Install the Python cryptography module (PITA, Does not work on all platforms)
This will build and install all of the packages needed to use pyOpenSSL from SickRage:
```
sudo apt-get install build-essential python-pip python-dev libffi-dev libssl-dev
wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python2
sudo pip install -U cryptography ndg-httpsclient pyopenssl
```

###Why don't we just include the correct version of pyOpenSSL?###
* Architecture. pyOpenSSL compiles some shared objects when installed, and for example x64 .so files will not work with x86 and vice versa, or other architectures.
___
###Notes:###
___

* The wget line is because some distributions do not even have setuptools available.
* Some platforms have a funky wget, if you have problems with the wget command do this in place of that step: 
```
curl http://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O -L
sudo python2 ez_setup.py
```
* `urllib3` does not run using `pyopenssl` unless `ndg-httpsclient`, `pyasn1`, and `pyopenssl` modules are installed, it runs with the standard `ssl` built into python. The other packages, and libraries, are dependancies or build dependancies for upgrading some python packages.

___
###Please add any platform specific instructions for completing these tasks below###
___

hpyca/pyopenssl#157
