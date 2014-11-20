If you simply want to *use* Neuroptikon, download one of the [installers](https://github.com/JaneliaSciComp/Neuroptikon/wiki/Installation).
If you want to create a new installer, you are in the right place.

To test locally, you need to have certain python modules installed:
* wxpython 
  * [on Windows] easy_install wxpython
  * [on Mac and Linux] sudo easy_install wxpython

To build on Mac, install the following prerequisites:
* export CFLAGS="-arch i386 -arch x86_64"
* pcre http://www.pcre.org/
* swig http://sourceforge.net/projects/swig/
* OpenSceneGraph http://www.openscenegraph.org/
* osgswig https://github.com/cmbruns/osgswig

## Creating installer

* Test current code base in place
* Edit version number in Source/\__version__.py

* To create installer on Windows (from comments in setup.py):
  * Edit Source line in Source/Neuroptikon.iss to point to local source folder
  * Commit current code state
  * [Install Enthought Python Distribution] [TODO is this needed?]
  * Install Inno Setup QuickStart Pack from http://jrsoftware.org/isdl.php
  * move aside networkx(?) and pyxml site-packages 
  * python setup.py --quiet py2exe

* To create installer on Mac (based on comments in setup.py)
  * Make <certain> python active: sudo python_select python27 (?)
  * sudo easy_install py2app
  * sudo easy_install numpy
  * sudo easy_install sphinx
  * Install wxPython from http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/wxPython2.8-osx-unicode-2.8.12.1-universal-py2.7.dmg
  * export PYTHONPATH=/usr/local/lib/wxPython-unicode/lib/python2.5/site-packages:/Library/Python/2.5
  * python setup.py --quiet py2app

* Finally:
  * run and test resulting installer
  * create release file at github
