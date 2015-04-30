On some platforms users have experienced ssl connection errors similar to the following:
` _ssl.c:499: error:14077438:SSL routines:SSL23_GET_SERVER_HELLO:tlsv1 alert internal error`

###Causes:###
* The built in ssl of python is not updated enough, and causes this error.
* Upgrading ndg-httpsclient with pip will upgrade the ssl standard python library 
* You may need the library headers from python-dev libffi-dev libssl-dev to build or upgrade packages with pip
* There is a good chance that you likely have an outdated setuptools, or none at all.

###Solutions:###
```
sudo apt-get install python-dev libffi-dev libssl-dev
wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python2
sudo pip install --upgrade ndg-httpsclient pyasn1
```
Also, `urllib3` does not run using `pyopenssl` unless `ndg-httpsclient`, `pyasn1`, and `pyopenssl` modules are installed, it runs with the standard `ssl` built into python.
If you continue having issues, try adding `pyopenssl` to the mix from above.
```
sudo pip install --upgrade pyopenssl
```
