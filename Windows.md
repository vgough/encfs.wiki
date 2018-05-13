## Existing solutions

[Encfs4win](https://encfs.win) ([GitHub](https://github.com/jetwhiz/encfs4win))

[EncFSMP](https://encfsmp.sourceforge.io) ([GitHub](https://github.com/rhiestan/EncFSMP))

Mainline EncFS with Cygwin (detailed below)

## Comparison

Solution | FUSE replacement | GUI
-|-|-
Encfs4win | [Dokany](https://dokan-dev.github.io) ([GitHub](https://github.com/dokan-dev/dokany/)) | Yes
EncFSMP | [Pismo File Mount](http://pismotec.com/pfm/) | Yes
Mainline EncFS with Cygwin | [WinFsp](http://www.secfs.net/winfsp/) ([GitHub](https://github.com/billziss-gh/winfsp)) | Yes, using [SiriKali](https://mhogomchungu.github.io/sirikali/) ([GitHub](https://github.com/mhogomchungu/sirikali))


## Mainline EncFS with Cygwin

### Installation

An installer may be on the way. For now, follow the steps below.

### Installation from sources

EncFS can be compiled and used on Cygwin.

Here are the required steps.

You'll also find a Chinese guide written by @youngh070 [here](https://github.com/vgough/encfs/issues/519#issuecomment-386497809).

1. Install [Cygwin](https://cygwin.com) (64 bits version preferred because of [this](https://github.com/billziss-gh/winfsp/issues/161)) with the following packages :
* cmake
* make
* gcc-g++
* gettext-devel
* openssl-devel
* procps-ng
* perl-test-harness


2. Install [WinFsp](http://www.secfs.net/winfsp/), latest stable is preferred.

3. Using Cygwin terminal, install WinFsp FUSE into Cygwin :

`cd /cygdrive/c/Program*/WinFsp/opt/cygfuse`

`sh install.sh`

4. In `/usr/include/fuse/winfsp_fuse.h` :

If needed, modify : `return cygwin_create_path(`

To : `return (char *)cygwin_create_path(`

_(see https://github.com/billziss-gh/winfsp/pull/154)_

5. Get [last EncFS version](https://github.com/vgough/encfs/releases).

6. Using Cygwin terminal, compile, test and install following instructions in the `INSTALL.md` file from the version you use. For example, for 1.9.5 : https://github.com/vgough/encfs/blob/v1.9.5/INSTALL.md

### Usage

[Use as usual](https://github.com/vgough/encfs/blob/master/encfs/encfs.pod), from a Cygwin or Windows terminal.

You should provide EncFS with a drive-like mountpoint, such as `X:` (or `/cygdrive/x`).  
Example : `encfs /cygdrive/c/enc /cygdrive/x`  
Example : `encfs C:\enc X:`

You may also consider [SiriKali](https://mhogomchungu.github.io/sirikali/) GUI ([GitHub](https://github.com/mhogomchungu/sirikali)).

### Tuning

Symlinks are not fully supported, their integration tests may then partially fail.  
Symlinks behavior depends on some options, so if you care about them, you may consider :
- value of `winsymlinks` in [`CYGWIN` environment variable](https://cygwin.com/cygwin-ug-net/using-cygwinenv.html) ;
- usage (or not) of the limited `-o rellinks` option (see more in [billziss-gh/winfsp#153](https://github.com/billziss-gh/winfsp/issues/153)).

For performance matters, you may consider :
- the `exec` / `notexec` [Cygwin mount option](https://cygwin.com/cygwin-ug-net/using.html#mount-table).

For performance and ACLs matters, you may also consider :
- the `noacl` [Cygwin mount option](https://cygwin.com/cygwin-ug-net/using.html#mount-table).

### Warnings

Regarding IVs, which are based on inode numbers : depending on configuration, they may lead to some problems, as file IDs (used by Cygwin to compute inode numbers) may not be consistent on Windows (see [1](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/ntifs/ns-ntifs-_file_id_both_dir_information) and [2](https://docs.microsoft.com/en-us/windows-hardware/drivers/ddi/content/ntifs/ns-ntifs-_file_internal_information)). If not sure, they can be disabled during EncFS configuration.