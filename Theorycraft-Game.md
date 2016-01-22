Start:  
Describe Location -> Enter/approach area -> Describe room  
  
  
string room[x,y,info id]  
info id’s:  
-doors  
-wall material  
-floor material  
-extra detail, only for looks (eg. small cube room)  
  
string object[object id, info id]  
object id’s: 0 is a non-existent one. used for null values (eg. unselected target).     1 is the player  
info id’s:  
-mass  
-name  
-enchantments and curses  
-container,method           includes room[x,y] or room[x,y]door[direction] containing method     eg. on, in, worn by, held by, blocking  
-limbs  
-stats  incl hp  
-extra    eg. stairs, firey, openable, teaches magic [x]  
-alignment to player      ally - attacks aggressors of player, neutral - doesn’t attack, enemy - attack player      enemy or ally is applied to traps, depending on who set it up  
-target  
-sentience	  object, dead, aggressive, self-preservation, pacifist  
-damage    eg. bleeding  
-description  
-dialog  
-moving         (if it should do anything during a time frame)  
  
  
If total limb hp is 0, the object is destroyed. If a limb’s hp is 0, it is a destroyed limb.  
If object hp = 0, it is dead and takes bonus limb hp damage instead of object hp damage. It will not be moving.  
Limbs cause a varying amount of hp damage on removal. Some can be reattached.  
  
Some objects are non-solid, eg.  a potion. The potion will be inside the bottle.  
  
  
Through use of a spell, you may randomly learn a slight variant of it (which may be stronger)  
  
Large weapons will increase hit ease regardless, meaning a big club but 1 FLX can still be easy to hit with.  
