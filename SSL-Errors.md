Some users have experienced ssl connection errors similar to the following:  
` _ssl.c:499: error:14077438:SSL routines:SSL23_GET_SERVER_HELLO:tlsv1 alert internal error`

* [Causes](#causes)
* [Solutions](#solutions)
* [QNAP](#qnap)
* [Notes](#notes)

___
### Causes
___

* You have pyOpenSSL > v0.13.1 and do not have the Python cryptography module installed so you have no SNI, and are trying to access a site on shared hosting
* Your system OpenSSL version is less than 1.0.1 and you are trying to access a site using TLS1.1 or TLS1.2 

___
### Solutions
___

1. Make sure you have OpenSSL 1.0.1. Check with `openssl version`. Google how to upgrade OpenSSL on your system.

2. Downgrade pyOpenSSL or install missing modules.

a. Downgrade pyOpenSSL (Best/Easiest Solution, should work on all platforms with apt)
```
sudo apt-get install --reinstall build-essential python-pip python-dev libssl-dev libffi-dev
sudo pip2.7 install -U setuptools pip pyasn1 ndg-httpsclient pyopenssl==0.13.1
```

b. Install the Python cryptography module (PITA, Does not work on all platforms)
This will build and install all of the packages needed to use pyOpenSSL from SickRage:
```
sudo apt-get install build-essential python-pip python-dev libffi-dev libssl-dev
wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python2
sudo pip install -U cryptography ndg-httpsclient pyopenssl
```

c. Upgrade Python to 2.7.9

### Why don't we just include the correct version of pyOpenSSL?
* Architecture. pyOpenSSL compiles some shared objects when installed, and for example x64 .so files will not work with x86 and vice versa, or other architectures.

___
### Notes
___

* The wget line is because some distributions do not even have setuptools available.
* Some platforms have a funky wget, if you have problems with the wget command do this in place of that step: 
```
curl http://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O -L
sudo python2 ez_setup.py
```
* `urllib3` does not run using `pyopenssl` unless `ndg-httpsclient`, `pyasn1`, and `pyopenssl` modules are installed, it runs with the standard `ssl` built into python. The other packages, and libraries, are dependencies or build dependencies for upgrading some python packages.

___
### Please add any platform specific instructions for completing these tasks below
___

### QNAP
First make sure you are running an recent/uptodate SickRage package for your QNAP. (Many of the SSL errors are caused by using an outdated package.)  
http://apps.qnap.community/11-community/17-qsickrage  
```
curl https://bootstrap.pypa.io/get-pip.py -L -k | python2.7
ipkg install openssl-dev
pip2.7 install -U setuptools pip pyopenssl==0.13.1
```

https://github.com/pyca/pyopenssl/issues/157