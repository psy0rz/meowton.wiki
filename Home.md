![logo](https://raw.githubusercontent.com/psy0rz/meowton/master/logo/normal.png)

**I'm currently creating this wiki. Keep an eye on it. :) I'm already using the complete system for many months now, so all the stuff below does already exist, but just needs to be uploaded and documented, and refined in some cases.**

# Introduction

[[https://cdn.thingiverse.com/renders/46/2a/fd/84/41/26297a73e9c0a18b2d931fa420fa695f_preview_featured.jpg]]

The Meowton project was designed to measure the weight of your pets and automatically feed your pets according to their diets. 

The whole project is designed with modularity and flexibility in mind. It's perfectly possible to only use parts of this project and modify things for your situation.

Although I created this for cats, I hope someone will soon create a modified version for dogs or other situations. Ill try to update the wiki with links to interesting modified versions.


These are the modules:
* [The cat scale](Meowton-cat-scale) to measure your pets while it's eating.
* [The food dispenser](Meowton-food-dispenser) to automatically dispense food according to your pets diet.
* [The food scale](Meowton-food-scale) to measure exactly how much each pet is eating.
* [The electronics](Meowton-electronics) to control everything
* [The database](Meowton-database) to record weight and food intake and create nice graphs. (InfluxDB + Grafana) Also shows you if your pet is loosing or gaining weight too fast.
* [The RFID scanner](Meowton-rfid-scanner) to identify your pet by their microchip (not created yet)



# Meowton modules

The system modulair, so you can only build and connect what you need for your use case.

Below we will describe all the modules.

All the modules below need [the electronics module](Meowton-electronics) offcourse.

## [The cat scale](Meowton-cat-scale) module.

[[https://cdn.thingiverse.com/renders/a8/34/72/35/39/a44a0ca4223e4e143e05baf60ac26ae2_preview_featured.jpg]]

* Can be used without any other modules.
* Weighs your pets while they are eating.
* Works with multiple pets, but weights need to be in different ranges. (e.g. never cross each other.)
* Great to monitor diets and health.
* Optionally use [[Meowton-database]] to track progress.
* Optionally use [[Meowton-rfid-scanner]] to track multiple pets with the same weight.

##############
# Use cases

The system supports different usecases, according to your needs.

## Use case: Full multi-cat dieting system
This is the most complete use case and uses all the modules. It's also the one I currently use to successfully diet one of my cats. 

* Each cat has a certain food quota per day. The quota is increase every minute, and decreased whenever the cat is eating. This spreads the food over the day as much as possible, and still allows your cat to choose when he wants to eat.
* The scale will identify the cat by its weight. (No RFID support yet, so the weights of the cats should be in different ranges)
* As long as the quota of the cat is >0, the dispenser will keep dispensing food. (if the bowl is empty)
* The food scale measures exactly how much your cat eats and updates the quota.
* When the cat leaves the scale, the collected data will be send to the database. 
* When all the cats have a positive quota, the system will dispense food in the bowl. This way the cats know when its feeding time, and prevents them from obsessively hanging around the scale.
* Added bonus is that you can sometimes detect your cat is sick, because of sudden weight changes.

## Use case: Simple cat scale

Modules needed: [[Meowton-cat-scale]], [[Meowton-database]] (optional)

* Weighs your cats while they are eating.
* Works with multiple cats.
* Great to monitor diets and health.

## Use case: Simple food dispenser

**Work in progress**

Modules needed: [[Meowton-food-dispenser]]

* Can dispense food at certain times.
* Can spread a daily quota out over the whole day.
* Doesn't measure anything, so the quota is in 'portions'.
* Works best with one cat.

## Use case: Measuring food dispenser

**Work in progress**

Modules needed: [[Meowton-food-dispenser]], [[Meowton-food-scale]], [[Meowton-database]] (optional)

* Can dispense food at certain times.
* Can spread a daily quota out over the whole day.
* Measures how much is actually eaten, so the quota is in grams.
* The database will show you how much and when the cat is eating.
* Works best with one cat.

