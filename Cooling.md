### Flags

The ```COOLING_GPU``` flag activates gpu-native cooling, which is either the default CIE cooling or Cloudy Cooling. 

The ```CLOUDY_COOL``` flag overrides default CIE cooling with Cloudy Cooling from cooling tables. 

The ```COOLING_GRACKLE``` flag activates CPU-native Grackle cooling 

### Cloudy Cooling 

Cloudy cooling loads data from relative paths ```./cloudy_coolingcurve.txt``` or ```src/cooling/cloudy_coolingcurve.txt``` (see ```src/cooling/load_cloudy_texture.cu```). 

The provided table spans log densities from -6 to 6 and log10 temperatures from 1 to 9 with 0 cooling for temperatures below 10 K.

Cooling is computed from the table using bilinear interpolation. A custom function is used for double precision because the CUDA built-in performs interpolation using 8-bit accuracy. 


### CIE Cooling

CIE cool provides an analytic fit to a solar metallicity CIE cooling curve calculated using Cloudy, with 0 cooling below 10^4 K. 
