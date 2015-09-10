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

Or you can add the repository to you sources list via the command line:

    sudo add-apt-repository ppa:thumbor/ppa

After that just update your sources:

    sudo aptitude update

And install using plain old aptitude install:

    sudo aptitude install thumbor

A service will be created for you that gets started when the machine starts up (using upstart).

By default thumbor will be disabled. Open ``/etc/default/thumbor`` and change (or remove) the flag ``enabled`` to ``1`` or use the command ``sudo service thumbor start force=1`` (force_start=1 for thumbor<3.7.0) to temporarily start thumbor. You can also override other defaults like the location of the configuration file by editing ``/etc/default/thumbor``.

The configuration for thumbor will be at ``/etc/thumbor.conf`` and the security key at ``/etc/thumbor.key``. There will be one instance running at ``http://localhost:8888``.

If you want to run many instances of thumbor you'll need to run it in many ports. That means you'll need to use some form of load balancing (NGINX, Apache, Varnish, Haproxy, etc).

Running many instances of thumbor is as simple as editing  ``/etc/default/thumbor`` and changing the ``port`` key to as many ports as you want, comma-separated: ``port=8888,8889,8890`` (for thumbor>3.7.0).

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

## Alternative installation
Works on Ubuntu 12.04 x32, except webp detection with opencv doesn't seem to work :(

```bash
apt-get install ffmpeg libjpeg-dev libpng-dev libtiff-dev libjasper-dev libgtk2.0-dev python-numpy python-pycurl webp python-opencv python-dev python-pip
pip install thumbor
```

## Installation with Chef

The [thumbor](https://supermarket.chef.io/cookbooks/thumbor) chef cookbook will install all necessary components to run thumbor including NGINX as proxy.

Example to install thumbor, generate a secret and disable unsafe-mode:
```json
{
  "name":"my_node",
  "run_list": [
    "recipe[thumbor]"
  ],
  "default_attributes": {
    "thumbor": {
      "key": "This-Is-A-Secret-Key",
      "options": {
        "ALLOW_UNSAFE_URL": false
      }
    }
  }
}
```

Alternatively there is also [thumbor-ng](https://supermarket.chef.io/cookbooks/thumbor_ng) chef cookbook.


## Windows 7 (by @dsinghr)

Requirements:
1. Python 2.7.x
2. Microsoft Visual C++ Compiler for Python 2.7 (For non Visual Studio users)
3. modified pycurl for windows

Steps:
1. Download python from https://www.python.org/downloads/ and download specifically 2.7.x latest version and NOT 3.x.x and install it.
2. Skip this step if MS VIsual Studio is already installed (required to compile c++ files) or go to the link http://www.microsoft.com/en-in/download/details.aspx?id=44266 to download Microsoft Visual C++ Compiler for Python 2.7 and install it.
3. Download modified pycurl for windows from http://www.lfd.uci.edu/~gohlke/pythonlibs/#pycurl and choose according to windows (x86/64) pycurl-7.19.5.1-cp27-none-xxxxx.whl
4. Install the wheel file by using following command in command propmt:

    pip install pycurl-7.19.5.1-cp27-none-xxxxx.whl

5. Finally install thumbor:

    pip install thumbor