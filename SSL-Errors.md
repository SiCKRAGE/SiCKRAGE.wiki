On some platforms users have experienced ssl connection errors similar to the following:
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

* Missing or outdated python libraries, which openssl depends on
* Some unknown issue causes this to happen only on certain systems, possibly funky patches applied by certain distributions.

___
###Solutions:###
___

This will build and install all of the packages needed to use pyOpenSSL from SickRage:
```
sudo apt-get install build-essential python-pip python-dev libffi-dev libssl-dev
wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python2
sudo pip install -U setuptools cffi cryptography pycparser pyasn1 ndg-httpsclient pyopenssl
```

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