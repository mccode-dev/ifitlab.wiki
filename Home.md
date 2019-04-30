0) 
For installation with ldap, follow the [McWeb wiki](https://github.com/McStasMcXtrace/McWeb/wiki/Simulator---Django), but use pip3 and Django 2.1.4.


--- FIXME
* Updated docs - fails:
```
git clone https://github.com/McStasMcXtrace/ifitlab.git
```
in /srv/mcweb

* Get, set execute permissions and install a specific Miniconda for Python 3.6 (
```
wget https://repo.continuum.io/miniconda/Miniconda3-4.3.31-Linux-x86_64.sh
chmod a+x Miniconda3-4.3.31-Linux-x86_64.sh
./Miniconda3-4.3.31-Linux-x86_64.sh -b -p $PWD/iflvenv
```

* Enable the newly installed environment and install gcc for stable compilation of some PY dependencies
```
source iflvenv/bin/activate 
conda install gcc
export CC=$PWD/iflvenv/bin/gcc
conda install nomkl
conda install scipy
```

* Install remaining PY dependencies, except Matlab-interface
```
pip install -I Django==2.1.4 simplejson django_auth_ldap uwsgi python-ldap 
```

--- Ubuntu 19.04:

sudo apt-get install python3-dev


pip install -I Django==2.1.4 simplejson django_auth_ldap uwsgi python-ldap scipy numpy


virtualenv -p python3 iflvenv
source iflvenv/bin/activate