"hologram" is a Hologram object we've already created. Read the [API basic tutorial](API-Basic-Tutorial) if you haven't yet.

Let's start by adding five lines to the hologram:

<pre>
for (int i = 1; i <= 5; i++) {
	hologram.getLines().appendText(Integer.toString(i));
}
</pre>
  
Let's insert a bedrock block before the first line, then change it to grass:
<pre>
ItemLine itemLine = hologram.getLines().insertItem(0, new ItemStack(Material.BEDROCK));
itemLine.setItemStack(new ItemStack(Material.GRASS));
</pre>
  
We want to change the last line with a sponge now:  
<pre>
hologram.getLines().remove(hologram.size() - 1); // Remember how arrays work, it's the same here
hologram.getLines().appendItem(new ItemStack(Material.SPONGE));
</pre>
Use the javadocs to see all the methods. These are just some basic ones.  

Notes:  
* Indexes start from 0, as in normal arrays.
* If you specify an invalid index, an ArrayOutOfBoundsException will be raised.
