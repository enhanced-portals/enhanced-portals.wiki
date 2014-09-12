##Contents
* [Portal Controller](https://github.com/SkyNetAB/enhanced-portals/wiki/ComputerCraft#portal-controller)
* [Network Interface](https://github.com/SkyNetAB/enhanced-portals/wiki/ComputerCraft#network-interface)
* [Dialing Device](https://github.com/SkyNetAB/enhanced-portals/wiki/ComputerCraft#dialing-device)
* [Fluid Transportation Module](https://github.com/SkyNetAB/enhanced-portals/wiki/ComputerCraft#fluid-transportation-module)
* [Item Transportation Module](https://github.com/SkyNetAB/enhanced-portals/wiki/ComputerCraft#item-transportation-module)
* [Energy Transportation Module](https://github.com/SkyNetAB/enhanced-portals/wiki/ComputerCraft#energy-transportation-module)

### Portal Controller

| Method | Arguments | Description |
| --- | --- | --- |
| `isPortalActive()` | | Returns true if the portal has an active connection. |
| `getUniqueIdentifier()` | | Returns a string containing the numeric glyph IDs of each glyph in the unique identifier. |
| `setUniqueIdentifier()` | String | Sets the UID to the specified string. If no string is given it will reset the UID. Must be given as numbers seperated by spaces |
| `getFrameColour()` | | Returns the hexidecimal colour of the portal frame |
| `setFrameColour()` | String | Sets the portal frame colour to the specified hexidecimal string |
| `getPortalColour()` | | Returns the hexidecimal colour of the portal |
| `setPortalColour()` | String | Sets the portal colour to the specified hexidecimal string |
| `getParticleColour()` | | Returns the hexidecimal colour of the particles |
| `setParticleColour()` | String | Sets the particle colour to the specified hexidecimal string |

### Network Interface

| Method | Arguments | Description |
| --- | --- | --- |
| `dial()` | String | Attempts to create a connection to the next portal in the network |
| `terminate()` | | Terminates any active connection |

### Dialing Device

| Method | Arguments | Description |
| --- | --- | --- |
| `dial()` | String | Attempts to create a connection to the specified portal. UID must be given as a single string in the format of numbers seperated by spaces |
| `terminate()` | | Terminates any active connection |
| `dialStored()` | Integer | Dials the specified entry in the Dialing Device's list |
| `getStoredName()` | Integer | Returns the name of the specified entry in the Dialing Device's list |
| `getStoredGlyph()` | Integer | Returns the UID as a string of the specified entry inthe Dialing Device's list |
| `getStoredCount()` | | Returns the amount of entries in the Dialing Device's list |

### Fluid Transportation Module

| Method | Arguments | Description |
| --- | --- | --- |
| `getFluidStored()` | | Returns the fluid ID of the fluid stored inside the module |
| `getAmountStored()` | | Returns the amount of fluid stored inside the module |
| `isFull()` | | Returns true if the module is full |
| `isEmpty()` | | Returns true if the module is empty |
| `isSending()` | | Returns true if the module is set to send fluids |

### Item Transportation Module

| Method | Arguments | Description |
| --- | --- | --- |
| `getItemStored()` | | Returns the item name of the item stored inside the module |
| `getAmountStored()` | | Returns the stack size of the item stored inside the module |
| `isFull()` | | Returns true if the module is full |
| `isEmpty()` | | Returns true if the module is empty |
| `isSending()` | | Returns true if the module is set to send items |

### Energy Transportation Module

| Method | Arguments | Description |
| --- | --- | --- |
| `getEnergyStored()` | | Returns the amount of energy stored inside the module |
| `isFull()` | | Returns true if the module is full |
| `isEmpty()` | | Returns true if the module is empty |
| `isSending()` | | Returns true if the module is set to send energy |