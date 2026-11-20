Structure Set that places structures per chunk. Recommended to use with Large Jigsaw & Density Based Structures. You would place them in data/[namespace]/worldgen/structure_set/ like any other structure set definition!

Example definition:
``` json5
{
  "placement": {
    // ID for Grid Structure Sets.
    // I would not recommend adding any extra features as it may
    // result in irregular terrain-gen, especially frequency.
    "type": "largestructlib:grid",
    "salt": 10387312
  },
  "structures": [
    {
      "structure": "testing:village",
      "weight": 1
    }
  ]
}
```