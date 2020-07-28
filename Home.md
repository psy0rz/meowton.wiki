![logo](https://raw.githubusercontent.com/psy0rz/meowton/master/logo/normal.png)

**I'm currently creating this wiki. Keep an eye on it. :) I'm already using the complete system for many months now, so all the stuff below does already exist, but just needs to be uploaded and documented, and refined in some cases.**

**(C)DatuX - For commercial use/support/development contact us at http://datux.nl/index.php/contact-info**

# Introduction

[[https://cdn.thingiverse.com/renders/46/2a/fd/84/41/26297a73e9c0a18b2d931fa420fa695f_preview_featured.jpg]]

The Meowton project was designed to measure the weight of your pets and automatically feed your pets according to their diets. 

The whole project is designed with modularity and flexibility in mind. It's perfectly possible to only use parts of this project and modify things for your situation.

Although I created this for cats, I hope someone will soon create a modified version for dogs or other situations. Ill try to update the wiki with links to interesting modified versions.


# How does it work?

**Check out the [live stream of my cats](https://www.youtube.com/channel/UC91dBCCF5MRUt8zm8YhqT_g) using the system**

Preview of the new mobile webinterface: https://youtu.be/MHWvX9gfuJ0

The full system uses all the modules mentioned below and is the one i currently use to successfully diet one of my cats:

* Each cat has a certain food quota per day. The quota is increase every minute, and decreased whenever the cat is eating. This spreads the food over the day as much as possible, and still allows your cat to choose when he wants to eat.
* The scale will identify the cat by its weight. (No RFID support yet, so the weights of the cats should be in different ranges)
* As long as the quota of the cat is >0, the dispenser will keep dispensing food. (if the bowl is empty)
* The food scale measures exactly how much your cat eats and updates the quota.
* When the cat leaves the scale, the collected data will be send to the database. 
* When all the cats have a positive quota, the system will also dispense food in the bowl. This way the cats know when its feeding time, and prevents them from obsessively hanging around the scale.
* Added bonus is that you can sometimes detect your cat is sick, because of sudden weight changes.

# Meowton modules

These are the modules:
* [The cat scale](Meowton-cat-scale) to measure your pets while it's eating.
* [The food dispenser](Meowton-food-dispenser) to automatically dispense food according to your pets diet.
* [The food scale](Meowton-food-scale) to measure exactly how much each pet is eating.
* [The electronics](Meowton-electronics) to control everything and show stuff on a display.
* [The software](Meowton-Meowton-software) has a nice webinterface to view the status and configure stuff. 
* [The database](Meowton-database) to record weight and food intake and create nice graphs. (InfluxDB + Grafana) Also shows you if your pet is loosing or gaining weight too fast.
* [The RFID scanner](Meowton-rfid-scanner) to identify your pet by their microchip (not created yet)

The system modulair, so you can only build and connect what you need for your use case.

Below we will describe all the modules.

All the modules below need [the electronics module](Meowton-electronics) offcourse.

## The cat scale

[[https://cdn.thingiverse.com/renders/a8/34/72/35/39/a44a0ca4223e4e143e05baf60ac26ae2_preview_featured.jpg]]

* Weighs your pets while they are eating.
* Works with multiple pets, but weights need to be in different ranges. (e.g. never cross each other.)
* Great to monitor diets and health.
* Optionally use [[Meowton-database]] to track progress.
* Optionally use [[Meowton-rfid-scanner]] to track multiple pets with the same weight.
* Can be used as a general purpose precision scale. (max 20kg?)

[Build instructions.](Meowton-cat-scale)

## The food dispenser

[[https://cdn.thingiverse.com/renders/a9/18/9e/a3/d0/75ec2c85d9f971e1ca8440b03eab5ac7_preview_featured.jpg]]

* Can spread a daily food quota out over the whole day.
* Can dispense fairly small portions. (a few grams) 
* Optionally use [[Meowton-food-scale]] to track actual weight of the food that is eaten.
* To feed/diet multiple cats and also prevent "cheating" by food stealing, combine with [[Meowton-cat-scale]] and [[Meowton-food-scale]].

[Build instructions.](Meowton-food-dispenser)

## The food scale

[[https://cdn.thingiverse.com/renders/cb/de/8c/d7/08/9a15b003d0758f80b5d012bab71e1df4_preview_featured.jpg]]

* Can measure amount of eaten food in realtime.
* Is precise enough to measure weight of individual food chunks.
* Is build to measure small portions (fits up to 10g?), so should be used in combination with [[Meowton-food-dispenser]].
* Can be used as standalone generic purpose precision scale.

[Build instructions.](Meowton-food-scale)

## The database

[[https://raw.githubusercontent.com/psy0rz/meowton/master/graphs/Selection_025.png]]

* Can collect food and weight stats.
* The white line shows average weight measured each day.
* The green area shows safe weight change range. (currently +/- 1% of body weight per week)
* The yellow dots is the total of amount of food eaten per day.
* Uses InfluxDB and Grafana.
* TODO: I'll try to provide a public database that can be used for free.
* Example: https://snapshot.raintank.io/dashboard/snapshot/409BpeEfwtKrdCaWA6GnIHySgh69k2VS

[More info.](Meowton-database)

## The electronics

[[https://raw.githubusercontent.com/psy0rz/meowton/master/examples/display.jpg]]

* Always required, unless you use something else.
* Display is optional.
* Based on one ESP32 with micropython.
* Currently using a breadboard, but i'll start working on a nice PCB.

[Build instructions.](Meowton-electronics) 

## The RFID scanner

* Can be used to identify pets if their weight is similar.

Still a work in progress: Reading a pet-rfid-chip while they are eating is a bit difficult but should be possible. 

This was the best reader i could find: https://www.aliexpress.com/item/134-2K-Long-distance-RFID-AGV-Animal-Tag-Reader-Module-TTL-Interface-ISO11784-85-FDX-B/32833759686.html?spm=a2g0s.9042311.0.0.27424c4dm3EOa9

Its quite expensive and i still wasnt able to read the chip reliable during eating. Have to do some more reseach and testing. 

There are other commercial products that use their own solution and coils. Maybe print and wind our own huge coil that the cat can step through? Or under the scale?

Tips and help are welcome.

[More info](Meowton-rfid-scanner)

