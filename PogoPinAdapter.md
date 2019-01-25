This is a utility to auto generate programming jigs for boards. 
To use do the following: 
* Create the PogoPinAdapter with the pcb you want.
* Call AddLatch with lines from the EdgeCuts you want create a guide and a latch for. I recommend two opposing lines.
* Call AddPad with all of the pads you want to have a pogo pins for. I recommend adding dedicated round SMD pads from the TestPoints footprint library. 
* Call Generate. You have a few options: 
* * Bottom Mode: You can choose How would you like the the bottom layer to be created:
* * 1. Printed: A 3d model with a spot for standard 2.54mm male headers (I recommend longer than usual ones). Only supports 1mm pins
* * 2. PCB_no_connect: A raw PCB with a place for the pogo pins and a connector. You will have to connect them manually.
* * 3. PCB_connect_direct: A PCB with a place for the pogo pins, and a direct connection between every pad to the connector, left to right. good for horizontal patterns.
* * 4. PCB_connect_via_grid: A PCB with a place for the pogo pins, and a horizontal back line, a via and front vertical line for each pad. good for horizontal connectors.
* * Pogo pins: 
* * 1. Floating_1mm: such as https://www.adafruit.com/product/2430 . Will create contact with bottom and the programmed PCB by being spring loaded.
* * 2. Soldered_2mm: such as https://www.aliexpress.com/item/10pcs-Spring-Loaded-Pogo-Pin-Connector-2-mm-2-5-3-3-5-4-4-5/32829246846.html . Only supported for PCB types. Can be soldered to bottom, and spring loaded against the top. 