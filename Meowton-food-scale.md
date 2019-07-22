# Description

This part will measure the food that the cat eats with great precision.
![](https://cdn.thingiverse.com/renders/cb/de/8c/d7/08/9a15b003d0758f80b5d012bab71e1df4_preview_featured.jpg) 

# Requirements 

## 3D printed parts

You can find them at either of these sites:
* https://www.thingiverse.com/thing:3355640 
* https://www.prusaprinters.org/prints/4561-meowton-precision-food-scale

To protect the very sensitive loadcell, i've made small clearances. If there is too much weight applied, the scale should be limited by this, thus protecting the loadcell

Because of this its important to ensure this part is printed smooth and precise. Its also imporant you print the parts with the orientation in the STL file. This ensures that the critical parts are printed on top.

Feel free to improve the design and share it: https://a360.co/2DaCX0t

## Load cell 
The most critical part is a 100g loadcell of a specific size.

Since the 3D parts are drawn to exactly fit this one, you'll need the same one I used.

You can find it here: https://www.aliexpress.com/item/0-100g-200g-300g-750g-Electronic-Scale-Aluminum-Alloy-Weighing-Sensor-Load-Cell-Weight-Discount-50/32670225988.html

If anyone knows if this is a specific size or type, let me know. Other types are welcome as well. Internally I call this "type 3".

I made the fusion 360 quite parametric, so adjusting it for other loadcells should be easy. If you modify the Fusion 360 drawings to fit other types, please share them and let me know so i can update the wiki.

## Electronics

* A HX711 converter board, sources:
  * https://www.aliexpress.com/w/wholesale-hx711.html
  * https://www.sparkfun.com/products/13879

## Screws/bolts

I only have european measurements:

* 4 x M3 Bolt, 15mm length
* 2 x M3 Nut

## Calibration weight.

Look at the [[Meowton-setup]] page where to get this.

# Assembly

**The white part of the loadcell is delicate: Make sure you dont apply a lot of force during assembly. This also means dont pull/push the scale too hard when its complete.**

We're using a 100g loadcell for the greatest precision, but this also means you shouldn't apply much more force than this on it. (300g max or something? someone knows what the general rule of thumb is?)

[[https://cdn.thingiverse.com/renders/23/39/11/fc/63/f3c7595480143d110386802e3cba4ac0_preview_featured.jpg]]

## 1. Bolt loadcell to middle part

Start with the middle part, make sure the arrow points the correct way. Use the 2 bolts to screw it in place:

[[https://cdn.thingiverse.com/renders/65/3e/9d/18/10/d2b5ca33bd970f64a6301fa75ae2eb22_preview_featured.jpg]]


## 2. Bolt loadcell to bottom part

Fit the wires nicely through the slit and bolt on the bottom part:
[[https://cdn.thingiverse.com/renders/23/8c/0c/9f/68/d2b5ca33bd970f64a6301fa75ae2eb22_preview_featured.jpg]]

## 3. Alignment check

Make sure both parts are properly aligned and aren't touching each other: 
[[https://cdn.thingiverse.com/renders/f6/72/d1/cd/8a/d2b5ca33bd970f64a6301fa75ae2eb22_preview_featured.jpg]]

If they do, unscrew/screw the bolts a bit or wiggle a bit. 

**Dont apply too much force! This is only a 100g loadcell, if you apply too much force it will stretch the resistorwires too much and break.**

## 4. Snap in removable top part

Make sure to cut away enough of the brim so it fits. Also hold the middle part while pressing it in, to protect the loadcell:
[[https://cdn.thingiverse.com/renders/5a/70/2e/e3/89/d2b5ca33bd970f64a6301fa75ae2eb22_preview_featured.jpg]]

The part is removable so you can replace it when it gets old/dirty.

