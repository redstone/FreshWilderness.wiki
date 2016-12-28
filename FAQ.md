Due to the increased popularity of this plugin I've been getting a lot of questions. So hopefully this here will answer your questions.

If none of these 'Frequently Asked Questions' answers your question, please ask! 

* [How does Fresh Wilderness work?](#how-does-fresh-wilderness-work)
* [Won't regenerating a chunk make it easier for people to get diamonds?](#wont-regenerating-a-chunk-make-it-easier-for-people-to-get-diamonds)
* [What makes a chunk inactive?](#what-makes-a-chunk-inactive)
* [Does the check run when land is unclaimed?](#does-the-check-run-when-land-is-unclaimed)
* [Won't it be slow to regenerate the chunk?](#wont-it-be-slow-to-regenerate-the-chunk)
* [Will this work with EpicWorldGenerator, and other custom world generators?](#will-this-work-with-epicworldgenerator-and-other-custom-world-generators)

## How does Fresh Wilderness work? 
Simply put; when a wilderness chunk becomes inactive based on a certain amount of time, the chunk will regenerate based on your configuration. This time is specified in ```secondsBetweenResets```

## Won't regenerating a chunk make it easier for people to get diamonds?
You can configure Fresh Wilderness to strip out important ores. See ```removeMaterialsOnRegen``` in the [[configuration]]. By default, it removes diamonds, emeralds, mob spawners, and chests. You can add more or less if you would like but these must be in the [MATERIAL](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) format.

## What makes a chunk inactive?
A chunk is inactive when the amount of time specified in ```secondsBetweenResets``` has passed since a block has been broken or placed in the chunk. 

## Does the check run when land is unclaimed?
Yes. If ```logWhenUnclaimed``` is set to true and the plugin supports it, the plugin will log it as a change. 

## Won't it be slow to regenerate the chunk?
The plugin references the server methods directly and call the chunk generate method - so it's generates at the normal speed! Also ```removeMaterialsOnRegen``` block placements uses the nms methods, not the Bukkit API methods - so its fast (like FAWE fast). You have nothing to worry about in terms of speed. 

## Will this work with EpicWorldGenerator, and other custom world generators?
Yes! Unless the world generator is doing something odd - if you have a bug please report it as an issue on the GitHub page. 