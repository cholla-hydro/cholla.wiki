### Static Gravity

Static gravity is activated using ```STATIC_GRAV```. Static gravity is a simple prescription for gravity and does not require any other gravity flags. Static gravity behaves as a momentum and energy source term in ```src/hydro/hydro_cuda.cu``` and is calculated by ```src/gravity/static_grav.h```. As of Feb 3 2023 the static gravitational field is hard-coded to provide a Milky Way-like model or an M82-like model.


### (TODO: Paris Solver, other Gravity types)