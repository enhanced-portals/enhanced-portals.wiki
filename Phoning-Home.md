Portals have a second way to communicate with each other, and that's through a [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device). A [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device) is a portal frame block that allows you to input the UID of another portal and establish a wormhole with it.

By means of the [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dialing-device), you may  dial portals outside of your [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) Network; however, these "outside-of-network" portals must be set to "Public" in their [Portal Controllers](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#portal-controller). Otherwise, if the Controller is set to "Private", only portals networked through the same [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) may access them.

Basically, **all Portals** (regardless of [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) Network and of being a Public or Private Portal) can access **any Public Portal**, and Portals may only access a Private Portal **only if** both portals are on the **same [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer) Network**.

Keep in mind, unless the connection is terminated, the two portals will stay linked together and other portals will not be able to dial and connect to either portal, not to mention the power drain on the [DBS](https://github.com/SkyNetAB/enhanced-portals/wiki/Blocks#dimensional-bridge-stabilizer). I'm sure you can think of a Redstone circuit that could **automatically** terminate the connection for you.


***

### Next :: [Accessorizing](https://github.com/SkyNetAB/enhanced-portals/wiki/Accessorizing)