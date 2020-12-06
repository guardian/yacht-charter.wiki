## Quick start

To initialise:
```
import ColorScale from "./shared/colorscale"
this.colors = new ColorScale()
```
This defaults to the guardian colour, using ordinal scale.


Then to set the keys:
```
this.colors.set(keys)
```

When entering the data and looking for the key/colour pair:
```
.style("background-color", (d) => this.colors.get(d.name))
```
 

## Additional usage
### Parsing keys, userKey and option and determine which one to use

Import dataTools helper functions, then call `getKeyColors` and pass in object with `{keys, userKey, option}` . See `options.colorScheme` below for usage.
```
import dataTools from "./dataTools"
const keyColor = dataTools.getKeysColors({
  keys,
  userKey,
  option
})
```

Then use the returned variables to set the color scale
```
this.colors.set(keyColor.keys, keyColor.colors)
```


## options.colorScheme
if `options.colorScheme` is provided, it will look for hard-coded presets (i.e. guardian) or [d3 scale chromatic categorical sets](https://github.com/d3/d3-scale-chromatic#categorical).

To manually set to guardian (though it already defaults to this colour preset)
```
options.colorScheme = 'guardian'
```

To use d3 scale chromatic sets (currently supports all categorical scheme sets)
```
options.colorScheme = 'schemeCategory10'
```


## Using Linear color scale
If using a linear colour scale

Provide options for scale/color and optionally, the maxValue
```
options.colorLinearRange = {
  0: "#fff",
  500: "green",
  800: "#ecaa8e"
}
options.colorMax = 1000 // optional
```

Note also the `colorLinearRange` can also be an array.
```
options.colorLinearRange = [0, 1000]
```


Use dataTools helper to parse and get `colorDomain, colorRange, colorMax`.
Note `options.colorMax` is optional, if it’s not passed in, then the function will figure out the max value. (i.e. the returned `colorMax` will be 800, instead of 1000)
```
const {
  colorDomain,
  colorRange,
  colorMax
} = dataTools.getColorDomainRangeMax(options)
```

Then initialise the colorScale with a config object with type ‘linear’
```
this.colors = new ColorScale({
  type: "linear",
  domain: colorDomain,
  colors: colorRange,
  divisor: colorMax
})
```

When entering the data and looking for the colour:
```
.style("background-color", (d) => this.colors.get(d.value))
```