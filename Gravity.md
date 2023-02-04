### Static Gravity

Static gravity is activated using ```STATIC_GRAV```. Static gravity is a simple prescription for gravity and does not require any other gravity flags. Static gravity behaves as a momentum and energy source term in ```src/hydro/hydro_cuda.cu``` and is calculated by ```src/gravity/static_grav.h```. As of Feb 3 2023 the static gravitational field is hard-coded to provide a Milky Way-like model or an M82-like model.


### (TODO: Paris Solver, other Gravity types)

Document the following flags:

```GRAVITY```

```GRAVITY_GPU``` (thankfully, there is no GRAVITY_CPU)

```GRAVITY_5_POINTS_GRADIENT```

```GRAVITY_ANALYTIC_COMP```

```DGRAVITY_LONG_INTS```

```PARIS_GALACTIC```

```PARIS_GALACTIC_3PT```

```PARIS_GALACTIC_5PT```

```PARIS_GALACTIC_TEST```

```PARIS_3PT```

```PARIS_5PT```