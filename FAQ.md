### How do I add more Loadouts? 

That's beyond the scope of my FREE support. However, you can take a look at the `init.c.merge-other-maps` file in the root of my repository and figure it out from there. If you have a basic understanding of coding/scripting then you'll be okay. The part where you need to be careful is the loadout code block and the `if else` statement.

### How do I add x_classname to a loadout?

Add this line: `player.GetInventory().CreateInInventory("Classname");`   
After: `player.GetInventory().CreateInInventory(knifeArray.GetRandomElement());`  
Replace `Classname` with yours (i.e "Lockpick")

### How do I add x number of classname ? (stackable items) 
```
	ItemBase rags = player.GetInventory().CreateInInventory("Rag"); 
	rags.SetQuantity(4);
```
`rags` can be anything you want, but it must match the name on the second line.

### How do I add an inventory item with an attachment ?
```
	ItemBase light = player.GetInventory().CreateInInventory("Flashlight");
	light.GetInventory().CreateAttachment("Battery9V");
```
`light` can be anything you want, but it must match the name on the second line. 

### How do I give the player a gun with attachments ? 
```
	EntityAI gun = player.GetInventory().CreateInInventory("AKM");							// Weapon
	gun.GetInventory().CreateAttachment("AK_RailHndgrd");								// Weapon Attachment 
	ItemBase gunlight = gun.GetInventory().CreateAttachment("UniversalLight");					// Weapon Attachment (Universal Light)
	gunlight.GetInventory().CreateAttachment("Battery9V");								// Add battery to Universal Light
	addMags(player, "Mag_AKM_30Rnd", 4);										// Magazines
```
This example is already included in the config files.