There are a number of non-printed parts in the microscope design.  The most basic version of the microscope requires:
* 3x M3 screws, hexagon head, 25mm threaded length.
* 3x M3 nut, preferably brass.  
* 3x M3 washer
* 3x Viton O rings, 30mm inner diameter, 2mm thickness.  Can be replaced with #32 elastic bands (used to tension the actuators, you may want a spare or two!)
* Camera and lens.  This could be the Raspberry Pi camera module, a webcam, or even an RMS-threaded microscope objective and a tube lens, depending on your requirements.  See below.
* LED for illumination.
* 2x M3x8mm screw for attaching sample clips (optional)
* 2x M2x6mm screw for securing Raspberry Pi camera module (optional)

If you can't get any of the above...
* If you can't get hex head screws, get another head shape and jam a nut up against the head.  The nut then takes the place of the hex head, and keeps the screw attached to the gear.  Ultimately, what you need is about 25mm of M3 thread, with a hexagon at one end - either the head of the screw, or a nut jammed up against it.
* The brass nuts are embedded in the actuators, and used to move them up and down.  Brass will have lower friction and smoother motion, but steel should also work fine.  I've not tried Nylon, it may well work nicely, though you'd need to be careful to avoid damaging them.
* The Viton O rings are much better than elastic bands because they don't perish with exposure to moisture and UV light.  If you can't get them, theelastic bands I've specified as #32, which are 3x1x75mm in size.  You'll need to either double them over (which does make them a bit too thick) or wrap them around the base of the microscope feet in order to get them tight enough to work.  As of v5.16, this is supported (there's slots in the feet to allow you to wrap them around, as per the latest v5.15 instructions) but Viton bands are the default, because they are easier to work with.  In quantity they're not too expensive, but buying fewer than 100 doesn't scale well.  Hopefully WaterScope will be able to sell non-printed part kits soon, so you can get bulk prices.