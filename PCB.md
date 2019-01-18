This is mostly a container for all of the other objects. 
The most useful things it does on its own are: 
* MoveAll - allows to move everything on the board. this allows to build the board around (0,0) while coding and then move the actual circuit to a more reasonable spot on the board. In all samples the last call before ToString() is pcb.MoveAll(100,100).
* Bounds - Returns a rectangle containing the whole board. useful for creating things that will work with the board externally (like OpenScad models) and zones. You can do [[Zones]].Add(GND, false /* back layer */, pcb.Bounds);. This will create a copper pour on your all circuit on the back layer
* ToString() - Will return the string for the whole board. this is why we're all here :)`