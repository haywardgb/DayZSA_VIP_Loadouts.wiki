### How do I add more Loadouts? 

That's beyond the scope of my FREE support. However, you can take a look at the `init.c.merge-other-maps` file in the root of my repository and figure it out from there. If you have a basic understanding of coding/scripting then you'll be okay. The part where you need to be careful is the loadout code block and the `if else` statement.

### How do I add x_classname to a loadout?

Add this line: `player.GetInventory().CreateInInventory("Classname");`   
After: `player.GetInventory().CreateInInventory(knifeArray.GetRandomElement());`  
Replace `Classname` with yours (i.e "Lockpick")

### How do I add x number of classname ? (stackable items) 

Look through the config for the `Rags` example and the `addMags` example.


