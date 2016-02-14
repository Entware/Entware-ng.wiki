To install python modules that are not in repository install gcc as described in [[Using-gcc-(native-compilation)|Using-gcc-(native-compilation)]], install python-pip package `opkg install python-pip`. You do not need to assign any special environment variables by running `/opt/bin/gcc_env.sh`, all needed flags will be used automatically by python.

If your home directory point to ram (tmpfs), create a directory on your storage. pip creates big caches and will fill you ram quickly. To install a python modyle simply run `HOME=<storage directory> python pip install <module-name>:


```
# HOME=/share/HDA_DATA/Public/test-modules/python pip install pycparser
Collecting pycparser
  Downloading pycparser-2.14.tar.gz (223kB)
    100% |--------------------------------| 225kB 243kB/s
Installing collected packages: pycparser
  Running setup.py install for pycparser ... done
Successfully installed pycparser-2.14


# HOME=/share/HDA_DATA/Public/test-modules/python pip install regex
Collecting regex
  Downloading regex-2016.01.10.tar.gz (574kB)
    100% |--------------------------------| 577kB 108kB/s
Installing collected packages: regex
  Running setup.py install for regex ... done
Successfully installed regex-2016.1.10
```

pip will automaticaly download all dependent python packages and compile C extensions, if any:

```
# HOME=/share/HDA_DATA/Public/test-modules/python pip show -f regex
---
Metadata-Version: 1.1
Name: regex
Version: 2016.1.10
Summary: Alternative regular expression module, to replace re.
Home-page: https://bitbucket.org/mrabarnett/mrab-regex
Author: Matthew Barnett
Author-email: regex@mrabarnett.plus.com
License: Python Software Foundation License
Location: /share/HDA_DATA/.qpkg/Entware-ng/lib/python2.7/site-packages
Requires:
Files:
  _regex.so
  _regex_core.py
  _regex_core.pyc
  regex-2016.1.10-py2.7.egg-info
  regex-2016.1.10-py2.7.egg-info/PKG-INFO
  regex-2016.1.10-py2.7.egg-info/SOURCES.txt
  regex-2016.1.10-py2.7.egg-info/dependency_links.txt
  regex-2016.1.10-py2.7.egg-info/top_level.txt
  regex.py
  regex.pyc
  test_regex.py
  test_regex.pyc
```

_regex.so file here was compiled automatically by pip.