This document supplements the generic build instructions in the [INSTALL.md](https://github.com/vgough/encfs/blob/master/INSTALL.md) file that is bundled with the source code. It adds specific instructions for compiling EncFS on several Linux distributions and Mac OS X (IN PROGRESS).

### Debian and Ubuntu

Install the build tools and dependencies:

    apt-get install build-essential cmake make
    apt-get install libfuse-dev libssl-dev librlog-dev libboost-serialization-dev gettext

Compile, test and install (see also the instructions in INSTALL.md):

    mkdir build
    cd build
    cmake ..
    make
    sudo make install

