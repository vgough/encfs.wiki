# Cygwin

## Installation

EncFS can be compiled and used on Cygwin.

Here are the required steps.

1. Install [Cygwin](https://cygwin.com) with the following packages :
* cmake
* make
* gcc-g++
* gettext-devel
* openssl-devel
* procps-ng
* perl-test-harness


2. Install [WinFsp](https://github.com/billziss-gh/winfsp), latest stable is preferred.

3. Using Cygwin terminal, install WinFsp FUSE into Cygwin :

`cd /cygdrive/c/Program*/WinFsp/opt/cygfuse`

`sh install.sh`

4. In `/usr/include/fuse/winfsp_fuse.h` :

Modify : `return cygwin_create_path(`

To : `return (char *)cygwin_create_path(`

_(see https://github.com/billziss-gh/winfsp/pull/154)_

5. Get [last EncFS version](https://github.com/vgough/encfs/releases) (at least 1.9.5).

6. Using Cygwin terminal, [build as usual](https://github.com/vgough/encfs/blob/master/INSTALL.md).

## Usage

Use as usual.

If you care about symlinks, you may consider :
- value of `winsymlinks` in [`CYGWIN` environment variable](https://cygwin.com/cygwin-ug-net/using-cygwinenv.html) ;
- usage (or not) of the limited `-o rellinks` option (see more in [billziss-gh/winfsp#153](https://github.com/billziss-gh/winfsp/issues/153)).

For performance matters, you may consider :
- the `exec` / `notexec` [Cygwin mount option](https://cygwin.com/cygwin-ug-net/using.html#mount-table).

For performance and ACLs matters, you may also consider :
- the `noacl` [Cygwin mount option](https://cygwin.com/cygwin-ug-net/using.html#mount-table).

Regarding IVs, which are based on inode numbers : depending on configuration, they may lead to some problems, as file IDs (used to compute inode numbers) may not be consistent on Windows (see [1](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/ntifs/ns-ntifs-_file_id_both_dir_information) and [2](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/ntifs/ns-ntifs-_file_internal_information)). If not sure, they can be disabled during EncFS configuration.