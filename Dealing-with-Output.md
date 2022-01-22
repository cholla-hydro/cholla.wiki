So, you've got some Cholla data. What do you do with it? This page describes Cholla output, and contains some brief examples of plotting, etc. The first part deals with finite-volume data (average values in a cell represented on a grid), the second part deals with particle outputs.

By default, Cholla outputs files in the hdf5 format. A single hdf5 file will generally correspond to a single snapshot from a simulation (or perhaps a subset of the simulation domain). Information in the file is generally split between "attributes", which are pieces of information that describe the data, and "datasets", which hold the values of the simulation data itself.

### Attributes
The following attributes are attached to all Cholla outputs:
- 'gamma', the ratio of specific heats
- 't', the time of the snapshot, in code units (usually kyr)
- 'dims', a three dimensional attribute that gives the number of cells in the x, y, and z directions
- 'n_step', the simulation step when the data was output

Additional attributes that are attached to newer Cholla outputs include:
- 'dx', a three dimensional attribute that gives the x, y, and z dimensions of a cell, in code units,

and a series of "unit" attributes, that provide the conversion between whatever units the code was run in and cgs:
- 'length_unit'
- 'time_unit'
- 'mass_unit'
- 'density_unit'
- 'velocity_unit'
- 'energy_unit'

So, for example, if you have read the density into an array, 'd', multiplying that array by the density unit would convert it to $$g/cm^3$$.

### Datasets
Datasets contain the different fields that are evolved by the simulation. They are 1, 2, or 3 dimensional arrays, corresponding to the dimensionality of the simulation. The following are fields that are always present in a hydrodynamic simulation (all are output in code units):
- 'density', the mass density in each cell (i.e. M_sun / kpc^3)
- 'momentum_x', the x-momentum density
- 'momentum_y', the y-momentum density
- 'momentum_z', the z-momentum density
- 'Energy', the total energy density

If Cholla is run with the dual energy flag on ('DE'), the thermal energy field will also be present:
- 'GasEnergy', the thermal energy density

And if Cholla is run with passive scalars, a number of scalar fields may also be present, e.g.:
- 'scalar0', the density of the passive scalar

### Particle data
