This document supplements the generic build instructions in the [INSTALL.md](https://github.com/vgough/encfs/blob/master/INSTALL) file that is bundled with the source code. It adds specific instructions for compiling EncFS on several Linux distributions and Mac OS X (IN PROGRESS).

### Debian and Ubuntu

Install the build tools and dependencies:

    apt-get install build-essential autoconf automake make libtool
    apt-get install libfuse-dev libssl-dev librlog-dev libboost-serialization-dev

Compile, test and install:

    autoreconf -if
    ./configure
    make
    make test
    sudo make install

Note: EncFS is automatically build-tested by Travis CI:
[![Build Status](https://travis-ci.org/vgough/encfs.svg)](https://travis-ci.org/vgough/encfs). Travis uses Ubuntu build boxes, which is why the Travis configuration file [.travis.yml](https://github.com/vgough/encfs/blob/master/.travis.yml) always contains up-to-date instructions for compiling EncFS on Ubuntu.