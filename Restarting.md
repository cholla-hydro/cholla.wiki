# General + Hydro

Cholla supports restarting a simulation from a checkpoint. The default full grid output serves as a checkpoint for hydro builds (amend this statement if/when particles, MHD, etc. restarts are supported).

Currently, Cholla requires that the restart has the same number of processes as the original simulation, and will expect to read the raw un-concatenated output files with filenames [**indir**][**nfile**].h5.[rank], where [**indir**] is the directory path holding the output files to be read, `time = [nfile] * outstep `, and [rank] is the MPI rank id. Note that [**indir**] should end with a slash (/) and may be a relative path. In summary, a restart requires the input file parameters [**indir**] and [**nfile**], and requires the correct number of requested ranks when submitting the job.

Loading hydro is governed by [this section of code](https://github.com/cholla-hydro/cholla/blob/7ce2daaf99ce9c2d75493bda6954dafc67fc6dc3/src/io/io.cpp#L2510)

Example restart using command line override (no change to input file needed) to continue a run where it left off, assuming you can predict nfile: 
```
./bin/cholla input_file.txt # original run
./bin/cholla input_file.txt init=Read_Grid indir=./dirname/ outdir=./dirname/ nfile=4 # 
```

# Particles 

Expects [**indir**][**nfile**]_particles.h5.[rank]

Loading particles is governed by [this section of code](https://github.com/cholla-hydro/cholla/blob/434fc7d5d90766ac8f86a147f18ea34329a30567/src/particles/io_particles.cpp#L24)