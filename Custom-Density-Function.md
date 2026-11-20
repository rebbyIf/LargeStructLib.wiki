Large Structure Lib adds a custom Density Function in order to help with generation! You would place these in data/[namespace]/worldgen/density_function/ like you would any other density function.

## Interpolate
Interpolates a 3d space based upon the dx, dy, & dz size. Can also be used to limit worldgen to generate along a single axis.

```json5
{
  // Id of function.
  "type": "largestructlib:interpolate",
  // Optional size of the space to interpolate.
  // If any of these axis are zero the space
  // generates with said axis at its origin.
  // Defaults to 1.
  "dx": 10,
  "dy": 10,
  "dz": 10,
  // Interpolation method. Can be either "linear",
  // "floor" or "ceil"
  "interpolation": "floor",
  // Density function to sample from. Can be either
  // an object or reference.
  "input": "testing:veins_old"
}
```