<img style="image-rendering: pixelated;" src="https://raw.githubusercontent.com/Wuerfel21/The-Derpy-Shiz-Mod/master/src/main/resources/assets/derpyshiz/textures/items/hammer.png" align="left" height="128" width="128" >
This massive iron tool is used not only to break rotary components and axises, but also to rotate certain blocks (rightclick).

This Tool has [[multiple modes|Item Modes]]

Here is a list of everything that can be rotated:
* Axis
* Gearboxes
* Cranks
* Stairs (shift to flip the stairs like that dude: (╯°□°）╯ )
* Furnaces
* Redstone repeaters and comperators
* Pistons
* Logs
* Quarz pillars
* Dispensers/Droppers

Modder info: if you want your own atuff to be able to be rotated with the hammer, please take a look at [DerpyEvents.java](https://github.com/Wuerfel21/The-Derpy-Shiz-Mod/blob/master/src/main/java/net/wuerfel21/derpyshiz/DerpyEvents.java#L87 ) to see how the rotating is done.
To implement it into a block, i recommend implementing [ISmashable](https://github.com/Wuerfel21/The-Derpy-Shiz-Mod/blob/master/src/main/java/net/wuerfel21/derpyshiz/ISmashable.java)