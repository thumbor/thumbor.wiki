Installing thumbor is really easy because it supports the distutils form of packaging (http://docs.python.org/distutils/setupscript.html).

## Stable

The latest stable version of thumbor is always published in the Python Package Index (http://pypi.python.org/pypi), so it can be easily installed using one of the following:

```bash
pip install thumbor

easy_install thumbor
```

## From the source of a stable release

Download the latest stable source-code version here on github or in the Python Package Index and decompress it.

In the path you decompressed, execute one of the following:

```bash
pip install .

python setup.py install
```

## From the latest version of the source

Clone thumbor's repository and install it using the following:

```bash
git clone git://github.com/globocom/thumbor.git

cd thumbor

pip install .
# or python setup.py install
```