This class holds data for zones.
There are two main ways to create a zone: 
1. Call AddZone (with a net and layer) and add points to the returned object. This will create a poligon of your choice. 
2. Call AddZone with a net, layer and a rectangle. This will create a zone over the rectangle. I recommend this usage: pcb.Zones.Add(VCC /* net */, true /* front layer */, pcb.Bounds /* Whole PCB */);
