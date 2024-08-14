registering a transformation is probably the easiest thing out of the lot, two textures and a line of code, can you beleive it!


first off is the icon for your transformation and the quickchange menu, a 16x16 texture in assets/grave.ht/textures/gui/icons/watches/qc/varient_(your aliens id number).png

the example pack also shows icons for watches (atm only proto but more will be added in the future):
the proto is an all black screenshot of the model set to 400pxl by 400pxl


now for registering the actual alien in a script!
in addon/grave.ht/kubejs_scripts/alien_database.js you need to write the line
```
global.grave_alien_(your aliens number) = ['(the name of your superpower)']
```

your aliens number is the number between 101 and 1000 that uniquely identifies it to the other aliens in the addon