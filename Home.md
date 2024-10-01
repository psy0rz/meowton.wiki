![logo](https://raw.githubusercontent.com/psy0rz/meowton/rpi/logo/meowton-colored.png)

# TLDR

 * Diet and weigh your cat
 * Cheap
 * Easy to print
 * Easy to assemble
 * Easy to configure

# Introduction

![](https://github.com/psy0rz/meowton/blob/rpi/3d/mogwai.jpg)

The Meowton project was designed to measure the weight of your pets and automatically feed your pets according to their diets. 

# How does it work?

**Check out the [youtube channel of my cats](https://www.youtube.com/channel/UC91dBCCF5MRUt8zm8YhqT_g/featured) to see a demo** 

* Each cat has a certain food quota per day. The quota is increased when its feeding time, and decreased whenever the cat is eating. 
* We try to get the cat used to a schedule, but if the cat has quota left it can eat whenever it desires.
* The scale will identify the cat by its weight. (No RFID support yet, so the weights of the cats should be in different ranges)
* The cat can keep eating as long as it has quota.
* The food scale measures exactly how much your cat eats and updates the quota.
* It creates nice graphs to track your cats weight.

More info about my cats and the things i learned while trying to make a cat lose weight: https://github.com/psy0rz/meowton/discussions/4

# Build instructions

## The cat scale

Start with the base plate and cat scale:

![](https://github.com/psy0rz/meowton/blob/rpi/3d/overview.jpg)

Make sure to align it to the edge of the build plate, so that there is room left for the dispenser and food scale.

[Cat scale build instructions.](Meowton-cat-scale)

## Food dispenser and scale

Now add the food dispenser and food scale:

![](https://github.com/psy0rz/meowton/blob/rpi/3d/dispenser/front.jpg)

[Food dispenser build instructions.](Meowton-food-dispenser)

[Food scale build instructions.](Meowton-food-scale)

## The electronics and software


![](https://github.com/psy0rz/meowton/blob/rpi/3d/software/main.png)

After you've done all of the above, its time to connect everything together: [Electronics build instructions.](Meowton-electronics) 

And then you can install the software on the RPI: [Install and config instructions](Meowton-software)




