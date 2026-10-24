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

## Values
Values are the values detected from the density function. Represented by a key and value, they are utilized by the structures to detect if they generate or not. There are currently 3 types of values to detect for

### Default
Returns true if the density function at said location is within bounds.

Definition:
```json5
"0": {
  "type": "largestructlib:default",
  "minimum": -10.0,
  "maximum": -0.2
},
```

### Axis for Value
Returns true if any value detected by the density function along an axis is within bounds

Definition:
```json5
"1": {
  "type": "largestructlib:axis_for_value",
  "minimum": 0.0,
  "maximum": 0.4,
  // Axis to check values. Either x, y, or z.
  "axis": "y"
}
```

### Plane for Value
Same as axis but detects an entire plane.

Definition:
```json5
"2": {
  "type": "largestructlib:axis_for_value",
  "minimum": 0.0,
  "maximum": 0.4,
  // Plane to check values. Either x, y, or z,
  // with x checking yz plane, y checking xz plane,
  // etc.
  "axis": "y"
}
```