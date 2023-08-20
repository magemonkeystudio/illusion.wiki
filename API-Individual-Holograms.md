This tutorial will teach you how to make individual holograms, and show/hide them to players dynamically.

The primary class to use for individual holograms is the [VisibilitySettings](http://filoghost.me/HolographicDisplays/me/filoghost/holographicdisplays/api/hologram/VisibilitySettings.html) of a hologram. You can retrieve it with this code:
<pre>
// Suppose to have a player obtained before
HolographicDisplaysAPI api = HolographicDisplaysAPI.get(plugin);
Hologram hologram = api.createHologram(player.getLocation());
VisibilitySettings visibilitySettings = hologram.getVisibilitySettings();
</pre>
With the VisibilitySettings you can choose if all the players should see or not a hologram by default, and also set rules for individual players. By default a hologram will be visible by default to everyone. Let's try to completely hide a hologram, for everyone:  
<pre>
// Hide the hologram to everyone
visibilitySettings.setGlobalVisibility(Visibility.HIDDEN);
</pre>
Let's show it `back`:  
