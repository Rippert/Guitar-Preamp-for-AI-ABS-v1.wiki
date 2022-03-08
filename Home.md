# KiCad initial setup

Probably the first point of call is to work out who you will use for PCB manufacture. Go there and find their standard PCB specifications. For example [pcbway capabilities](https://www.pcbway.com/capabilities.html) show that you should set your minimum trace width to 0.15mm to avoid higher costs. Drill sizes should be a minimum 0.3mm. From this information you can work out how to setup your board in pcbnew.

Goto pcbnew and adjust File->board setup->Net Classes. Alter the "default" settings for clearance, track width, via size, via drill. One example setup is : 
* Clearance : 0.2mm
* Track Width : 0.25mm
* Via Size : 0.5 mm
* Via Drill : 0.3 mm

Setup the design rules if necessary : File->board setup->Design Rules. Make sure the global settings there allow the Net classes you have set.