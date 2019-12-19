The belt layout is the very center of a CoreXY design, so we are spending some time exploring different layouts before we lock in on the layout we will use. This page starts with a quick documentation of the critical parameters of a CoreXY belt layout, then continues with several we looked at, with a critique of each.


# CoreXY belt layout principals
"CoreXY" refers to a method of arranging two belts around a set of pulleys and connected to a single block so that by moving one or both belts, the motion of the block can be controlled. One useful thing about this design for 3D printers is that motors used to control the position of the belts do not move with the block so is easy to "bolt things down". a second useful thing about the coreXY design is that if the belts are ideal (no stretch) the position of the block is completely controlled by positions of the two belts. This help precision, but we must also worry about the fact that our belts _can _stretch and we'll need to add features to minimize the effects. 

## Generic Core XY belt layout
Most CoreXY belt layouts use two belt designs that are a mirror image of each other. This seems to keep things simple and we'll be following this practice on our printer.  The picture below shows a generic belt layout where I've purposely located some of the pulleys in unusual locations. This is to make it easier to highlight the pulley positions that are required for a functional coreXY design.

![GENERIC BELT IMAGE GOES HERE](https://github.com/BainbridgeArtisanResourceNetwork/Mark4_printer/blob/master/images/wiki_genric_belt_layout.jpg)