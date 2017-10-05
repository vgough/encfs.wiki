This document supplements the generic build instructions in the [INSTALL.md](https://github.com/vgough/encfs/blob/master/INSTALL.md) file that is bundled with the source code. It adds specific instructions for compiling EncFS on several Linux distributions and Mac OS X (IN PROGRESS).

### Debian and Ubuntu

Install the build tools and dependencies:

    apt-get install build-essential cmake make
    apt-get install libfuse-dev libssl-dev librlog-dev libboost-serialization-dev gettext attr

Compile, test and install following instructions in the INSTALL.md file from the version you use.
For example, for 1.9.2 : https://github.com/vgough/encfs/blob/v1.9.2/INSTALL.md