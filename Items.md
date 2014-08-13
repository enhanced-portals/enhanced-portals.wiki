##Contents
* [Wrench](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#wrench)
* [Glasses](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#glasses)
* [Nanobrush](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#nanobrush)
* [Location Card](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#location-card)

### Wrench
![Wrench Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/wrench.png)

The Wrench allows you to open all the GUIs of every block (that has one). It is also used to reconfigure a portal after you have broken a portal part, or added a new portal part onto an existing portal structure. You can instantly dismantle a portal block by shift-right clicking on the block with a Wrench in your hand.

A Buildcraft or Thermal Expansion Wrench may also be used.

***

### Glasses
![Glasses Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/glasses.png)

The Glasses allow you to see the difference between all of your portal frames. It will overlay an icon on top of the frame, allowing you to distinguish which frame is which. The only exception to this is the [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device), which can be seen without the Glasses.

***

### Nanobrush
![Nanobrush Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/nanobrush.png)

The Nanobrush is what does all of the portal customization. You can right click on any active portal part to open up the customization screen; however, there are a few shortcuts to getting to a specific tab.

If you activate a portal frame, the GUI will open up on the Frame Customization Tab. If you activate the portal, it will open up on the Portal Tab. If you sneak-activate the portal, it will open up onto the Particles Tab.

Note that when you are changing colors with the tab on the right of the customization screen - you will need to click 'Save' before you close the GUI or go onto something else (such as a different tab), or your changes will be lost.

In addition to changing the colors, you can also use the Facade Slot and the Custom Icon Slot.

Facades allow you to change the portal or portal frame texture into any block or fluid. Simply put a block or fluid container into the slot and it will take its texture. However, if you have a Custom Icon set, the Custom Icon will take priority.

Custom Icons allow you to include new textures for your portals and portal frames. Double-click on an icon to select it. Double-click it again to deselect. You can also right-click anywhere on the icon selection area to deselect any selected icon.

You can add more custom icons by creating textures and storing them in a resource pack, using the following directory structures:
* For frames, put your textures into: **assets/enhancedportals/textures/blocks/customFrame/**
* For portals, they go here: **assets/enhancedportals/textures/blocks/customPortal/**

All icons must be named 00.png and increment upwards. If there is a gap in the numbering, it will stop loading there and any textures after it will not be loaded. By default, the portal contains 15 default custom icons, named 00.png to 014.png.

***

### Location Card
![Location Card Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/location_card.png)

The Location Card stores the location of a [Dimensional Bridge Stabilizer](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer). Open up the GUI of the [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) and place the Location Card into the slot. The [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) will encode its information onto the card. Activate the [Portal Controller](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-controller) with the new Location Card to initialize the portal. If you move the [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) with portals still connected to it, you will need to re-link the [Portal Controller](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-controller) to the new [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer). To do this, simply take the new Location Card and use it on the [Portal Controllers](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-controller) of the portals. Moving and/or re-linking to a new [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) will not cause any loss of customizations to the portals.