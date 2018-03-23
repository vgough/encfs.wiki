This document supplements the generic build instructions in the `INSTALL.md` file that is bundled with the source code. It adds specific instructions for compiling EncFS depending on your environment.

### Debian and Ubuntu

Install the build tools and dependencies:

    apt-get install build-essential cmake make
    apt-get install libfuse-dev libssl-dev gettext attr
    apt-get install librlog-dev libboost-serialization-dev #no more needed with EncFS >= 1.9

Compile, test and install following instructions in the `INSTALL.md` file from the version you use.
For example, for 1.9.4 : https://github.com/vgough/encfs/blob/v1.9.4/INSTALL.md

### Mac OS X

_In progress_

### FreeBSD

    pkg install fusefs-encfs

or

    cd /usr/ports/sysutils/fusefs-encfs/
    make build
    make install
    make clean

You can also compile, test and install following instructions in the `INSTALL.md` file from the version you use.
For example, for 1.9.4 : https://github.com/vgough/encfs/blob/v1.9.4/INSTALL.md
