# Introduction


The food dispenser can dispense small amounts of food.

[[https://cdn.thingiverse.com/renders/a9/18/9e/a3/d0/75ec2c85d9f971e1ca8440b03eab5ac7_preview_featured.jpg]]

So far i only tested it with my specific brand of cat food, so i don't know how well it works with larger or smaller food. I tried to leave enough margin as possible so i hope its fine. 

The size of the food i'm using:

[[https://cdn.thingiverse.com/renders/b2/c2/36/04/bb/91b4d08028e6603ac1419279fe830ba9_preview_featured.jpg]]


Differences compared to most other printable dispensers out there:
* Easy to print
* Easy to assemble
* Only one simple servo needed
* Does not jam or crush food
* Does not make loud scary noises.
* Reliable
* Hard to cheat with by cat. (needs more testing, but works for my cats :P )

This part actually took the most time to develop, test and refine. There where many redesigns.

# Requirements 

## 3D printed parts

You can find them at either of these sites:
* https://www.thingiverse.com/thing:3362147
* https://www.prusaprinters.org/prints/4558-meowton-pet-food-dispenser

Usually you would print the silo yourself.  (Its possible to use an existing transparant jar, but it has to fit exactly. The jar I used is pretty obscure, i'll try to find something more common and standard and adjust the design.)

If you use translucent PLA or PETG, you can also see the food. 

This part was designed to be easy printable without supports.

Feel free to improve the design in Fusion 360 and share it: https://a360.co/2U9I4nc

## Electronics

You only need one continuous rotation servo, the MG995. **Make sure its 360 degrees continuous rotation, and not a normal servo!**

You can find it here:
 * https://www.aliexpress.com/item/2pcs-lot-Servo-360-Degree-Continuous-Rotation-Servo-MG995-Metal-Gear-Arduino-Servo-Digital-Servo-High/2049017834.html

Its cheap, works well and is simple to use without any extra driver boards.


# Assembly

Assembly is pretty simple: Start at the bottom and work your way up. 

This part was designed to be assembled with minimal effort and tools.

This is an exploded view WITHOUT the silo (the gray part is low and allows a for another silo to be fitted): 

[[https://cdn.thingiverse.com/renders/f1/1b/86/bc/30/b5fb12dff178f98da5a55e55d474c368_preview_featured.jpg]]

In the next steps we will use the version WITH silo, since thats what most people will use.

**The guide below was made with version 95, I already made some adjustments and improvements.**

## 1. Mount the servo onto the lower part.

Make sure the servo is oriented correctly and guide the cable through the bracket.

Gently push the servo in. Use your other hand to slightly pull the plastic bracket at the right side out of the way. **Do not bend the brackets too much or they will break!**

[[https://cdn.thingiverse.com/renders/19/6e/90/88/3e/73ebdb48b819857c4e5e9d894aa404dd_preview_featured.jpg]]

If everything is fine it should look like this: 

[[https://cdn.thingiverse.com/renders/9c/75/2b/f1/d6/4d69568384eb97ff0fe7c5f1457d6b4c_preview_featured.jpg]]

## 2. Add the silo

Now add the silo and make sure the hole will be aligned properly.

You should be able to twist and turn it in, this is how it looks when you're just starting:

[[https://cdn.thingiverse.com/renders/ae/46/92/93/62/1c5376e30f6e0a0a958b1302367dbc1b_preview_featured.jpg]]

Make sure it is properly aligned with the food-hole:

[[https://cdn.thingiverse.com/renders/74/8a/18/00/a5/2b77a0736018fe9a45a634569b32c68d_preview_featured.jpg]]

When you're done it should look like this: 

[[https://cdn.thingiverse.com/renders/ef/07/41/dc/13/dea2220b05298b86e448daf00476fb25_preview_featured.jpg]]

If it doenst fit, you probably didn't remove the enough of the brim?

## 3. Add the rotor

Currently there is one with 4 'blades'. I'm also experimenting with 8 blades to see if that improvers food consistency.

[[https://cdn.thingiverse.com/renders/af/52/89/ac/98/2f53495da573a8da75e18204cf33dad3_preview_featured.jpg]]

## 4. Add the stator

Add the stator on top of the rotor:

[[https://cdn.thingiverse.com/renders/74/9b/d0/2a/86/38a4b64b03c6fc2608ef523f65b37d98_preview_featured.jpg]]

This part you should be able to turn and twist in. The stator has 4 clips and the silo has four slides they fit in.

Make sure it also aligns with the food-hole. 

## 5. Optional: Add the food divider.

**Note: Its useless, it doesnt prevent food builtup. Maybe if you scale the whole fooddispenser up, so will leave it for now.**

You have to glue in this part. It's not critical, but it helps to prevent food buildup on the stator plate.

[[https://cdn.thingiverse.com/renders/bb/f4/1e/7a/df/3185dec7bb76eb58ac809a5aedf9f782_preview_featured.jpg]]

(Picture shows an older version that doesn't fit exactly.)

## 6. Done

Add the lid and you're done: 

[[https://cdn.thingiverse.com/renders/e9/c6/e1/b0/19/f50bf421d2bb7d04e907704f2920a91d_preview_featured.jpg]]

## Potential issues/improvements

These are some problems i can think of, some didn't happen to me yet, but can be an issue for other people.

* A determined cat can easily remove the lid, mine didn't yet, but we should add some kind of bajonet fitting for that. Update: I changed the lid, its in the fusion link, now it fits much tighter.
* If the cat hugs the silo, it will kind of move and dispense a few food pellets. I solved it by glueing the silo, but now i cant reach the motor anymore. (superglue works very well) The silo should fit more tightly and/or have some kind of bajonet system.
* Can a get put is paw deep enough in the food slope? I dont think so but mine never even tried.
