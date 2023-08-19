Animations are used to create simple text or color animations in holograms. The animation will endlessly cycle through an ordered list of strings at a fixed time interval.  
> Note: placeholders do not work inside animations.
  
## Options
| Option  | Value Type | Description |
| ------------- | ------------- | ------------- |
| interval-seconds  | _number_  | How long each frame should be visible for, in seconds. |
| animation-frames  | _list_  | The list of strings to display in a cycle. |
  
## Example Animation
<pre>
interval-seconds: 0.5
animation-frames:
  - "This is an example."
  - "This line will change every 0.5 seconds..."
  - "because it's an animation."
</pre>
  
## Creating a New Animation
1. Open the folder _/plugins/HolographicDisplays/animations/_.
2. Copy and rename the file of an existing animation (recommended) or create a new file and manually add the options.
3. Change the options of the animation.
4. Save the file and reload the plugin with _/hd reload_.
5. Add the animation with **{animation: <filename>}**. Example: _/hd addline hologram {animation: example.yml}_.