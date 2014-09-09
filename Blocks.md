##Contents
* [Portal Frame](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-frame)
* [Portal Controller](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-controller)
* [Redstone Interface](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#redstone-interface)
* [Network Interface](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#network-interface)
* [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device)
* [Module Manipulator](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#module-manipulator)
* [Fluid Transportation Modules](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#fluid-transportation-module)
* [Item Transportation Modules](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#item-transportation-module)
* [Energy Transportation Modules](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#energy-transportation-module)
* [Dimensional Bridge Stabilizer](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer)
* [Bordered Quartz](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#bordered-quartz)
* [Ender-Infused Metal](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#ender-infused-metal)

### Portal Frame
![Portal Frame Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/portal_frame.png)

The Portal Frame made out of a reinforced metal that, when exposed to high gravity, strengthen it, making it ideal in the strenuous task of harnessing a wormhole portal. It is used in the construction of a Portal, and in the crafting of other portal blocks.

![A configured Portal Frame](http://mods.atomicbase.com/enhancedportals/forum_files/wiki/portal_frame.png)

***

### Portal Controller
![Portal Controller Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/portal_controller.png)

The Portal Controller is the computational hub for the entire Portal structure. It acts as a hub and communicates with the [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) to stabilize and transfer data to and from the wormhole. You can remove, replace, or add more portal blocks onto the portal structure, but as long as the Portal Controller doesn't get broken, you wont need to re-establish a link to the [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer).

It is also important that the portal Controller is placed against the air blocks that you intend to create a portal in, however the Controller doesn't actually need to be connected to the portal frame.

To link the Controller to a [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer), you will need to right click on it with a [Location Card](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#location-card) that has already been synced to a [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer). Once it has been successfully linked, you may set the portals Unique ID (UID), which allows you to access the portal, if configured with a [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device).

![The Unique ID GUI](http://mods.atomicbase.com/enhancedportals/forum_files/wiki/uid.png)

If you set the Controller to Private, only portals on the same [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) can access it. However, private portals may dial to outside, public portals.

***

### Redstone Interface
![Redstone Interface Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/redstone_interface.png)

The Redstone Interface portal block allows you to interact with portal subroutines through the use of simple redstone signals. Simply craft and attach the block in any configuration to the frame and right-click on it with a [Wrench](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#wrench) to access the Redstone Interface GUI.

![The Redstone Interface GUI](http://mods.atomicbase.com/enhancedportals/forum_files/wiki/redstone_interface_gui.png)

Keep in mind that you can add as many Redstone Interface blocks as you'd like to increase your options in what you can accomplish.

You can set your Redstone Interface to one of two modes: Input and Output. Input will idle until it receives a signal, where it will then do one of the chosen subroutines. Output will output a signal under the chosen scenario:

**INPUT**
* Create portal on signal (Note: Only works on portals with Network Identifiers)
* Remove portal on signal
* Create portal on pulse (Note: Only works on portals with Network Identifiers)
* Remove portal on pulse
* Dial specific identifier (Note: Only works on portals with [Dialing Devices](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device). Will dial the identifier in the Dialer's list corresponding to the strength of the signal (Sending a signal of strength 1 will dial the first entry in it's list))
* Dial specific identifier (2) (Same as above, but will terminate the connection when a redstone signal is no longer being received)
* Dial random identifier (Note: Only works on portals with Network Identifiers. Will dial a random identifier in it's list)
* Dial random identifier (2) (Same as above, but will terminate the connection when a redstone signal is no longer being received)

**OUTPUT**
* Portal Created
* Portal Removed
* Portal Active (Continuously emits while the portal is active)
* Portal Inactive (Continuously emits while the portal is inactive)
* Entity Touch Portal (Emits when any entity first touches the portal)
* Player Touch Portal (Same as above, but for players only)
* Animal Touch Portal (Same as above, but for animals only)
* Monster Touch Portal (Same as above, but for monsters only)

***

### Network Interface
![Network Interface Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/network_interface.png)

The Network Interface augments the [Portal Controller](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-controller) to establish a network connection to other portals. When crafted and placed onto a portal frame, you can right click on it with a [Wrench](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#wrench) to access the Network GUI.

![The Network ID GUI](http://mods.atomicbase.com/enhancedportals/forum_files/wiki/nid.png)

By setting a network identifier in it's GUI, it will connect to all the portals linked up to the same network identifier. By using a [Redstone Interface](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#redstone-interface) and setting it to create a portal, it will create a portal to the next portal in the network list (defined by the order in which you add them).

***

### Dialing Device
![Dialing Device Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/dialing_device.png)

The Dialing Device is an upgraded version of the [Network Interface](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#network-interface). Instead of connecting to networks, it is able to connect to other portals directly by dialing their unique Portal ID. You can also save portal IDs into a list from which you can easily select and dial to in the future.

In addition, it also has the ability to customize the portal, frame and particle texture based on which portal it is dialing. It will also turn the receiving portal's textures into the same texture. When the connection is terminated, both portals will return to their original textures.

***

### Module Manipulator
![Module Manipulator Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/module_manipulator.png)

Module Manipulators allow custom modifications, called [Modules](https://github.com/SkyNetAB/enhanced-portals/wiki/Modules), to augment the portal it's placed in. Simply craft the Module Manipulator block and place it onto a portal frame. You can access the GUI via right-clicking on it with a [Wrench](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#wrench).

***

### Fluid Transportation Module
![Fluid Transportation Module Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/fluid_trans_module.png)

With this block you can attach fluid pipes or fluiducts to the portal, allowing transfers of the fluid on portal activation if the connecting portal has a Fluid Transportation Module as well.

***

### Item Transportation Module
![Item Transportation Module Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/item_trans_module.png)

When attached with an Itemduct or similar device (such as a hopper), an active portal will transport the item to a connected portal frame with an Item Transportation Module configured with it.

***

### Energy Transportation Module
![Energy Transportation Module Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/energy_trans_module.png)

With this block you can attach energized conduits to the portal, allowing the transfer of energy on portal activation if the connecting portal has an Energy Transportation Module as well.

***

### Dimensional Bridge Stabilizer
![Dimensional Bridge Stabilizer Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/dbs.png)

DBS blocks can be configured in 2 width, 3 length, and at least 2 high. When configured correctly, it will turn into a multiblock structure when right-clicked on with a [Wrench](https://github.com/SkyNetAB/enhanced-portals/wiki/Items#wrench).

![A configured DBS](http://mods.atomicbase.com/enhancedportals/forum_files/wiki/dbs_setup.png)

A DBS is the energized container and central hub for the wormhole technology. It stabilizes a point of space through dimensions so that wormhole formation and information can be sent through safely. The default 2x3x2 configuration can maintain 4 active portals and hold 30,000 [RF](https://github.com/SkyNetAB/enhanced-portals/wiki/Power). Every new tier upward will allow 2 more portal connections and 15,000 [RF](https://github.com/SkyNetAB/enhanced-portals/wiki/Power) to be stored.

It takes an enormous amount of energy to stabilize and transfer bio data through a portal. You can choose to use less energy to reinforce the wormhole at the cost of instability. Unstable wormhole transmissions may cause undesired side effects.

![The DBS GUI](http://mods.atomicbase.com/enhancedportals/forum_files/wiki/dbs_gui.png)

***

### Bordered Quartz
![Bordered Quartz Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/bordered_quartz.png)

Purely decorative.

***

### Ender-Infused Metal
![Ender-Infused Metal Recipe](http://mods.atomicbase.com/enhancedportals/forum_files/recipes/ender_infused_metal.png)

Another decorative block.