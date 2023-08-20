This basic tutorial will explain how to check that HolographicDisplays is enabled (if strictly required) and how to create your first hologram.
  
# 1) Download and Recommendations
See the main [README.md](https://github.com/filoghost/HolographicDisplays/blob/master/README.md) if you use Maven or Gradle. Alternatively, you can directly download the JAR file [here](https://repo.codemc.io/service/rest/repository/browse/maven-public/me/filoghost/holographicdisplays/holographicdisplays-api/) (not recommended).
  
Use the latest version of HolographicDisplays while coding and ask your users to do the same. The API can change, and some methods could be missing in previous versions.
  
# 2) Check if HolographicDisplays is enabled
To use the API, you first have to check if the plugin is installed and enabled. You can use the following code in your plugin.yml and in your onEnable() to check that the plugin is installed and enabled.  
  
Add a soft-dependency to your plugin.yml:  
  
<pre>softdepend: [HolographicDisplays]</pre>  
  
If you use _depend_ in place of _softdepend_ your users will see an error on the console when the server starts if HolographicDisplays is not enabled, and your _onEnable()_ will not be called. I personally prefer to use _softdepend_ because you can customize the error message.  
  
If HolographicDisplays is strictly required, you can use the following code:  
<pre>
@Override
public void onEnable() {

	if (!Bukkit.getPluginManager().isPluginEnabled("HolographicDisplays")) {
		getLogger().severe("*** HolographicDisplays is not installed or not enabled. ***");
		getLogger().severe("*** This plugin will be disabled. ***");
		this.setEnabled(false);
		return;
	}
	
	// ...
}
</pre>
  
If it's not strictly required, you can just check if the plugin is enabled, and use a field in your plugin to see if you should make calls to the API:  
<pre>
private boolean useHolographicDisplays;

@Override
public void onEnable() {
	useHolographicDisplays = Bukkit.getPluginManager().isPluginEnabled("HolographicDisplays");

	// ...
}
</pre>
# 3) Start using the API
  
The main API class is HolographicDisplaysAPI. With the method createHologram(...) you can create a hologram with some lines. The method returns the hologram just created. Example:  
<pre>
Plugin plugin = ... // Your plugin's instance
Location where = ... // The location where the hologram will be placed
HolographicDisplaysAPI api = HolographicDisplaysAPI.get(plugin); // The API instance for your plugin
Hologram hologram = api.createHologram(plugin, where);
TextHologramLine textLine = hologram.getLines().appendText("A hologram line");
</pre>
  
Done! With just two lines of code you created a hologram. The TextHologramLine object represents the line you added: it can be used to retrieve and modify the content of that line.  
  
# 4) Return types
Before reading further tutorials, you should be aware that when you append or insert a line, an object is returned:  
<pre>
TextHologramLine textLine1 = hologram.getLines().appendText("...");
TextHologramLine textLine2 = hologram.getLines().insertText(0, "...");

ItemHologramLine itemLine1 = hologram.getLines().appendItem(new ItemStack(Material.STONE));
ItemHologramLine itemLine2 = hologram.getLines().insertItem(0, new ItemStack(Material.STONE));
</pre>
# 5) What to do now?
If you think this tutorial is enough, you may want to read the [javadocs API documentation](https://ci.codemc.io/job/filoghost/job/HolographicDisplays/javadoc/me/filoghost/holographicdisplays/api/HolographicDisplaysAPI.html). The most relevant classes are _HolographicDisplaysAPI_ and the interface _Hologram_.  
