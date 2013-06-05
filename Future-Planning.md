### Pluggable Rendering Engine

Remove the concept of a playlist (there is not a good use-case for a pre-determined playlist; this software should just generate an interesting and constantly changing output).

Add a pluggable rendering engine instead of the fixed rendering engine currently in Mixer.

Instead of a "preset time" / "transition time", just have a "change it up" time.  Whatever the current rendering engine is can decide how to deal with it.

The simplest rendering engine acts like the current Mixer implementation, i.e. playing back a single preset and then using a transition to switch to a new one.

More interesting rendering engines would create output by combining multiple (2+) presets.


### Enhancements to Preset

Presets should have baked-in support for scaling, rotating, polar coordinates, changing timebase, etc


### Improve Preset Handling of Time 

It would be nice to have controls for running the simulation faster / slower / backwards.
Some of the presents currently have speed parameters which crash on negative values.

### Use HSV or HSL as native concepts

A lot of presets are running on just the hue channel currently. We probably will want a way to run those same filters on brightness/lum/value sometimes.

### Distortion Filters

### "Layers" view a la Photoshop (in place of the current playlist gui)