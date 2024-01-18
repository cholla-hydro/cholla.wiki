### Flags

The ```COOLING_GPU``` flag activates gpu-native cooling, which is either the default CIE cooling or Cloudy Cooling. 

The ```CLOUDY_COOL``` flag overrides default CIE cooling with Cloudy Cooling from cooling tables. 

The ```COOLING_GRACKLE``` flag activates CPU-native Grackle cooling.

### Cloudy Cooling 

Cloudy cooling loads data from relative paths ./cloudy_coolingcurve.txt or src/cooling/cloudy_coolingcurve.txt (see [src/cooling/load_cloudy_texture.cu](https://github.com/cholla-hydro/cholla/blob/main/src/cooling/load_cloudy_texture.cu)). A copy of the Cloudy table can be found [here](https://github.com/cholla-hydro/cholla/blob/dev/src/cooling/cloudy_coolingcurve.txt).

The provided table spans densities `log(n) = -6` to `log(n) = 6` (cm^-3) and temperatures from `log(T) = 1` to `log(T) = 9` (K) with 0 cooling for temperatures below 10 K.

Cooling is computed from the table using bilinear interpolation. A custom function is used for double precision because the CUDA built-in performs interpolation using 8-bit accuracy. 


### CIE Cooling

CIE cool provides an analytic fit to a solar metallicity CIE cooling curve calculated using Cloudy, with 0 cooling below 1e4 K.
