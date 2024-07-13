# Description

This scale will measure the food that the cat eats with great precision.

![](https://github.com/psy0rz/meowton/blob/rpi/3d/foodscale/drawing.png)

* Easier to print and assemble
* Easier to clean
* Cat proof
* Reliable
* Very precise: 0.1g

## Requirements

### 3D printed parts

You can find them at either of these sites:
* https://www.thingiverse.com/thing:3355640 

The loadcell is very sensitive when too much load is applied: I used some compliant design tricks to make the scale flex when a cat steps on the bowl.

### Load cell

The most critical part is a 100g loadcell of a specific size.

Since the 3D parts are drawn to exactly fit this one, you'll need the same one I used.

You can find it here: https://www.aliexpress.com/item/0-100g-200g-300g-750g-Electronic-Scale-Aluminum-Alloy-Weighing-Sensor-Load-Cell-Weight-Discount-50/32670225988.html

**Use the 100g version.**

Dimensions: 

![](https://github.com/psy0rz/meowton/blob/rpi/3d/foodscale/loadcell.png)


### Screws/bolts

I only have european measurements:

* 4 x M3 Bolt, 15mm length
* 2 x M3 Nut

## Assembly

Use this exploded view as a guide on how to assemble it:

![](https://github.com/psy0rz/meowton/blob/rpi/3d/foodscale/exploded.png)


### Load cell

Make sure the loadcell is connected such that the ARROW points down and is connected to the moving RED part.

Bolt and screw the loadcell to the green and red parts. One side of the loadcell has threads, the other side needs the nuts.

#### Alignment

Its important that the RED part in the above drawing can move freely and doesnt touch the other parts.

Here is a sliced version so you can see whats going on inside:

![](img/foodscale%204.19%20analyse.png)


As you can see the stuff thats connected to the topside of the loadcell is supposed to "float" and not touch anything.


## Bolt it down

When assembly is done make sure the cables go through the hole, and screw the green part to the base plate.

### Bowl

The bowl (white) should fit loosely into the red part. This is to allow easy maintenance and cleaning.

Its important its loose! If its too tight you will damage the loadcell when removing it.

### Rim

The blue protection rim is to prevent food from falling in and jamming up the red part.

Its fitted pretty loosely, so i might redesign it to snap into it better.

### Victory!

\o/

## Potential issues/improvements

These are some problems i can think of, that didn't happen to me yet, but can be an issue for other people.

* The rim is loose, a cat that is scratching the bowl might remove it and the bowl. We should create a better locking/snapping system for that. When the bowl is removed and it keeps scratching it might even damage the loadcell.
