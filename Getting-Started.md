## Requirements
* C/C++ compiler
* NVIDIA cuda compiler
* NVIDIA graphics card
* hdf5 library (recommended)

## Downloading the code
The public version of the code can be found at https://github.com/cholla-hydro/cholla. To download it, you can either clone the main repository directly

```git clone https://github.com/cholla-hydro/cholla```

or create your own fork on github and clone that (recommended if you plan to contribute).

## Compiling the code

The main repository contains two makefiles, one for linux and one for macs. Once you have downloaded the required compilers and libraries, you should be able to compile the code by selecting the relevant makefile

```make -f makefile.linux```

If successful, this should create an executable called "cholla" in the main directory. You may have to edit the makefile to tell it where the libraries are. If you are running cholla on a cluster, you may also need to load the relevant modules prior to compiling the code.

## Running the code (serial mode)