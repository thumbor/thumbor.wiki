Installing thumbor is really easy because it supports the distutils form of packaging ([[http://docs.python.org/distutils/setupscript.html]]).

## Stable

The latest stable version of thumbor is always published in the Python Package Index ([[http://pypi.python.org/pypi]]), so it can be easily installed using `pip install thumbor` or `easy_install thumbor`.

## Ubuntu/Debian using aptitude (apt-get)

There's now an officially supported ppa for thumbor if you are using aptitude.

To install using aptitude, add the following lines to your sources list:

    deb http://ppa.launchpad.net/thumbor/ppa/ubuntu <your release> main 
    deb-src http://ppa.launchpad.net/thumbor/ppa/ubuntu <your release> main 

If you are using ubuntu 12.10 (quantal), it would be:

    deb http://ppa.launchpad.net/thumbor/ppa/ubuntu quantal main 
    deb-src http://ppa.launchpad.net/thumbor/ppa/ubuntu quantal main 

If you need more detail head to [https://launchpad.net/~thumbor/+archive/ppa](https://launchpad.net/~thumbor/+archive/ppa).

## From the source of a stable release

Download the latest stable source-code version here on github or Pypi and decompress it.

In the path you decompressed, execute `pip install .` or `python setup.py install`.

## From the latest version of the source

Clone thumbor's repository and install it using one of the following:

`pip install git+git://github.com/globocom/thumbor.git`

or

```bash
git clone git://github.com/globocom/thumbor.git

cd thumbor

python setup.py install
```