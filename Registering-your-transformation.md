registering a transformation is probably the easiest thing out of the lot, two textures and a line of code, can you beleive it!


first off is the icon for your transformation and the quickchange menu, a 16x16 texture in assets/grave.ht/textures/gui/icons/watches/qc/varient_(your aliens id number).png

the example pack also shows icons for watches (atm only proto but more will be added in the future):
the proto is an all black screenshot of the model set to 400pxl by 400pxl

# this is for an old version 
now for registering the actual alien in a script!
in addon/grave.ht/kubejs_scripts/alien_database.js you need to write the line
```
global.grave_alien_(your aliens number) = ['(the name of your superpower)']
```

# the most up to date version
now for registering the actual alien in a script!
in addon/grave.ht/kubejs_scripts/alien_database.js you need to write
```
function Alien(name, can_ult, can_kix, unlockable, randomizer) {
    this.name = name;
    this.can_ult = can_ult;
    this.can_kix = can_kix;
    this.unlockable = unlockable;
    this.randomizer = randomizer;
};
global.grave_alien_(your aliens number) = new Alien("(the name of your superpower)", false, false, false, false);
```
each of the falses correspond to a different feature in the function
the first one being if it can turn ultimate (leave that as false for now even if u have an ultimate planned)
the second if it can use omnikix (also leave as false)
the third for if the omnitrix can unlock it once that system is implimented
and the final one is if the randomizer can choose it

your aliens number is the number between 101 and 1000 that uniquely identifies it to the other aliens in the addon