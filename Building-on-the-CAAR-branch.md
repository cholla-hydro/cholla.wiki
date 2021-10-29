This page describes the current build environment on the CAAR branch of the Cholla code.

# Overview
Building on the CAAR branch is slightly more complicated than just commenting / uncommenting flags in the top level Makefile, but is designed to provide a more streamlined process to accommodate build environments for different machines, and to provide some default settings for frequently-used configurations of Cholla (such as hydro-only). When compiling Cholla on a new machine for the first time, you will need to edit a few files in the builds directory in order to get started.

## The builds directory
Within the builds directory, there are several types of files:
* machine.sh
* make.host.*
* make.type.*
* setup.*.sh

To compile Cholla, you should edit both machine.sh and create a new make.host.[yourmachinename] file with the relevant information about which compiler to use, etc. If you are running on a cluster, you will need to load the relevant modules in order to run whatever type of test you need. For example, for basic hydro, you only need gcc and a cuda compiler, but for multi-GPU runs you will need an mpi compiler, for output hdf5 is recommended, and if you want to use a gravity solver, you may need an FFT library (which library depends on which gravity solver you are using). If make is unable to find the relevant libraries during compilation or linking, you may need to provide explicit paths to them in the make.host file, as well.

If you don't know your host name, you can type "hostname --fqdn" to determine it. This is what will be used by default. If your host has an unpleasant name, you may wish to use something simpler in your make.host.<name> file and in machine.sh. In that case, you can override the default host name by setting "export CHOLLA_MACHINE=<name>" in the terminal.

## The Makefile
In the top-level cholla directory, you will see the Makefile, which is not designed to be edited directly, though you may need to in certain circumstances (for example, the -arch sm_70 flag for nvcc is set in the top-level makefile at the moment, and will need to be edited for machines with NVIDIA GPUs other than V100s). By default, the Makefile assumes you want to build for basic hydro.

## make.type
If you want to run using a preset collection of Makefile flags, you can just type "make" in the top-level directory, which will build a hydro-only version of cholla and put the executable in the "bin" directory. If you would like to build for one of the other presets, you can use, for example "make type gravity", which includes all the necessary flags for the default hydro build, plus flags needed for the Paris gravity solver (by default). You can also define your own make.type. file to build your favorite version of Cholla. The wiki page [Makefile](https://github.com/cholla-hydro/cholla/wiki/Makefile) contains most of the available flags.

# Build scripts
Also included in the builds directory is a directory called "scripts" which contains examples of shell scripts you can use to build and run cholla on various platforms. These typically perform the function of 1) loading relevant modules 2) exporting additional environment variables 3) cleaning and running make. If you prefer to use a shell script to compile, you can create your own based on one of these (descriptions are given in the Readme for the CAAR branch) and put it in the top-level cholla directory to run. Similar "run" scripts are available in the examples/scripts directory.
