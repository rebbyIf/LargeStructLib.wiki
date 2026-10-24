Density Based Structures require their own page regarding how complex they are. They utilize a single density function to generate their pieces.

## Structure Definition
```json5
{
  // ID for Density Based Structures
  "type": "largestructlib:density_based",
  // Default structure format
  "biomes": "#minecraft:is_overworld",
  "step": "raw_generation",
  "spawn_overrides": {},
  // Cubic size of each piece in factors of 2.
  // A factor of 2 results in a size of 4,
  // a factor of 3 results in a size of 8,
  // etc.
  //
  // Ranges from 2-4.
  "factor": 3,
  // Y space where pieces may generate. Must
  // not be outside world bounds.
  "min_y": 0,
  "max_y": 256,
  // Density function that the values track.
  // Can be an existing density function or
  // a custom one you've created.
  "density_function": "testing:depth",
  "values": See in Values...
  "structures": See in Structures...
}
```

# Values
Values are the values detected from the density function. Represented by a key and value, they are utilized by the structures to detect if they generate or not. There are currently 3 types of values to detect for

## Default
Returns true if the density function at said location is within bounds.
```json5
"0": {
  "type": "largestructlib:default",
  "minimum": -10.0,
  "maximum": -0.2
},
```

## Axis for Value
Returns true if any value detected by the density function along an axis is within bounds
```json5
"1": {
  "type": "largestructlib:axis_for_value",
  "minimum": 0.0,
  "maximum": 0.4,
  // Axis to check values. Either x, y, or z.
  "axis": "y"
}
```

## Plane for Value
Same as axis but detects an entire plane.
```json5
"2": {
  "type": "largestructlib:plane_for_value",
  "minimum": 0.0,
  "maximum": 0.4,
  // Plane to check values. Either x, y, or z,
  // with x checking yz plane, y checking xz plane,
  // etc.
  "axis": "y"
}
```

### Example:

```json5
{
  "type": "largestructlib:density_based",
  "biomes": "#minecraft:is_overworld",
  "step": "raw_generation",
  "spawn_overrides": {},
  "factor": 3,
  "min_y": 0,
  "max_y": 256,
  "density_function": "testing:depth",
  "values": {
    "0": {
      "type": "largestructlib:default",
      "minimum": -10.0,
      "maximum": -0.2
    }
  }
  "structures": See in Structures...
}
```


# Tips and Tricks.
If you want to check for a single value along a plane or axis, define a single value check for it and fill the rest with a value check that encompasses the whole. For example, if you want to check for a specific value on the xy plane, you may want to define a "plane_for_value" check as so:
```json5
"xy": {
  "type": "largestructlib:plane_for_value",
  "minimum": 0.0,
  "maximum": 0.4,
  "axis": "z"
}
```
Then you'll define a default check that encompasses all possible values at that area:
```json5
"a": {
  "type": "largestructlib:default",
  "minimum": -10.0,
  "maximum": 10.0
},
```
And finally in your structure piece definition, you format the both values as so:
```json5
{
      "type": "largestructlib:default",
      "name": "Northwest inner temple",
      "elements": "yumecraft:verdant_temple/inner_temple/northwest",
      "bounding_size": [3,4,3],
      "size": [1,3,1],
      "location": [1,0,1],
      "grid": [
        "a", "-", "-",
        "xy", "-", "-",
        "a", "-", "-",

        "a", "-", "-",
        "a", "-", "-",
        "a", "-", "-",

        "a", "-", "-",
        "a", "-", "-",
        "a", "-", "-",

        "a", "-", "-",
        "a", "-", "-",
        "a", "-", "-",
      ]
},
```
**Note "xy" can be anywhere along the xy plane.**