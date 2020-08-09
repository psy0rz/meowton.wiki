# Description

The cat scale will measure the cat with great precision.

[[https://cdn.thingiverse.com/renders/a8/34/72/35/39/a44a0ca4223e4e143e05baf60ac26ae2_preview_featured.jpg]]

**Do not use the scale for weights that are too far above 5kg. If you step on the scale it will probably break all your loadcells instantly!** 

## Updates

### Version 3

Fixed in this version:

* Protection against sideway forces from cats jumping of.
* More room for electronics
* Smaller printed parts (for smaller printers)
* Flexible choice of scale plate.
  
In the previous version I had to "do stuff" sometimes, like realigning loadcells or fixing the plate. The new version has been used for weeks and doesnt ever require intervention.

That version was more of a proof of concept, to see if I could make something snap-fit without screws. (I could, but i shouldn't. The new version requires more screws, but screw it.  ;)

## Requirements

### Scale plate

You need a 30cm x 30cm plate for the cat to sit on. It can be any material you like, as long as its flat and stiff enough.

You can make it bigger as well, the position of the loadcells is flexible.

I use 'Complate'. Almost the same as 'Trespa'. Its extremely durable material, but expensive and hard to saw. I bought one huge plate and had them saw it in 6 plates for me. (since i need more than one scale for testing)

You can also use floor tiles, but it helps if the plate isn't too cold so the cat likes to sit on the plate. :)

### Base plate

You need a wooden plate to screw all the 3d printed parts onto. The plate is also needed for weight so it doesnt slip around when the cat jumps off. 

I dont know the size, but make sure you leave room for the feeder as well.

### 3D printed parts

You can find them here:
* https://www.thingiverse.com/thing:3356816

Its important that the long bars are printed in the correct Z-axis orientation. This ensures optimal strength for holding the loadcells in place. Tested with a 6Kg cat for a few months now ;)

Feel free to improve the design and share it: https://a360.co/2X3BrGU

### Loadcell 

The main part are 4 x 5Kg loadcells.

Its imporant you have exactly the correct type, since the plastic parts are made to exactly fit.

I ordered these: https://www.aliexpress.com/item/1kg-5kg-10kg-small-range-weighing-pressure-sensor-load-cell-set-weight-sensor-set-sensor-HX711AD/32765498523.html

I dont know if there is some kind of size standard for these things, but at least they specify the dimensions.

I've made the Fusion 360 design parametric, so you should be able to adjust it quite easy.

Note: Also get the HX711 converters, see [Electronics requirements](Meowton-electronics.md)


## Assembly

I designed this scale with in a way it requires no glue and only screws and wooden base plate.

Assembly should be quite easy:

[[https://cdn.thingiverse.com/assets/6c/e1/2c/19/cf/large_display_scale_3_v39.resized.png]]

NOTE: The bars can be in any orientation you like, as long as the contact points with the are roughly somewhere in the corner.

### 1. Start with the corners.
 
Put the scale plate on the base plate as a guide for the corners.

Make sure there is about 1mm room between the plate and each corner: 

[[https://cdn.thingiverse.com/assets/f8/cf/c6/31/18/featured_preview_20200728_163749.resized.jpg]]

Its very important that the plate moves freely and isn't jamming on any of the corners. 

### 2. Insert loadcell into the bars and scalejoint parts.

**Handle the white part of the loadcells gently!**

Push the loadcell into the bar and scale-joint as shown below. Make sure you slide the cable through the hole first:

[[https://cdn.thingiverse.com/assets/35/e1/d9/2a/e1/featured_preview_20200728_184928.resized.jpg]]

**Important: The arrow on the loadcell should point down and be in the part that contacts the scale.**

### 3. Screw the loadbars to the base plate

Screw the loadbars to the base plate:

[[https://cdn.thingiverse.com/assets/c1/c8/e2/16/45/featured_preview_20200728_163820.resized.jpg]]

You can use any orientation you like, i made sure i had all the room for the electonics and stuff, since the cables where long enough.

### 4. Add scale plate and marvel. :) 

Check if everything seems to fit nicely:

[[https://cdn.thingiverse.com/assets/ca/45/9d/4b/3a/featured_preview_20200728_163730.resized.jpg]]

Make sure the bottom of the loadcell doesnt touch the baseplate anywhere: 

[[https://cdn.thingiverse.com/assets/57/15/c2/89/57/featured_preview_20200728_163721.resized.jpg]]

(1mm should be enough room, it barely moves if a cat is on it)

### 5. Let me know if you built it.

If you built one, place let me know, or better yet upload a make to thingiverse, so i know my existing has any meaning. :)

## Potential issues/improvements

These are some problems i can think of, that didn't happen to me yet, but can be an issue for other people.

* A determined cat might be able to get UNDER the scale by pushing it up. Perhaps we should develop some snap-on caps on the corners that prevent this.
