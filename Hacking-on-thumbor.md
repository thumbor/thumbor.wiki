So you want to contribute with thumbor? Welcome onboard!

There are a few things you'll need in order to properly start hacking on it.

First step is to [fork it](http://help.github.com/fork-a-repo/) and create your own clone of thumbor.

## Dependencies

We seriously advise you to use [virtualenv](http://pypi.python.org/pypi/virtualenv) since it will keep your environment clean of thumbor's dependencies and you can choose when to "turn them on".

You'll also need python >= 2.6 and < 3.0.

The following packages are required:

* Tornado >= 2.1.1
* pyCrypto >= 2.4.1
* pycurl >= 7.19.0
* Pillow >= 1.7.5
* redis >= 2.4.11
* pymongo >= 2.1.1
* hbase-thrift >= 0.20.4

You'll also need a recent version of [OpenCV](http://opencv.willowgarage.com/wiki/) installed. When installing OpenCV, it will create a python binding. Make sure this binding is visible to your current virtualenv (if you are using it).

Other than that, you'll also need a mongo database running, as well as a redis database running. Both are trivial to setup at modern linux or mac os systems.

For the HBase tests to run you'll need to install it in your operating system. Ubuntu/Debian has packages for it, while installing it on Mac OS X is trivial with homebrew (brew install hbase).

## Running the Tests

Running the tests is as easy as:

    make test

You should see the results of running your tests after an instant.

## Pull Requests

After hacking and testing your contribution, it is time to make a pull request. Make sure that your code is already integrated with the master branch of thumbor before asking for a pull request.

To add globocom's thumbor as a valid remote for your repository:

    git remote add globocom git://github.com/globocom/thumbor.git

To merge thumbor's master with your fork:

    git pull globocom master

If there was anything to merge, just run your tests again. If they pass, [send a pull request](http://help.github.com/send-pull-requests/).