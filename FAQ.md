# Frequently Asked Questions

Due to the increased popularity of this plugin I've been getting a lot of questions. So hopefully this here will answer your questions.

## How does Fresh Wilderness work? 
Simply put; when a wilderness chunk becomes inactive based on a certain amount of time, the chunk will regenerate based on your configuration. This time is specified in ```secondsBetweenResets```

## Won't regenerating a chunk make it easier for people to get diamonds?
You can configure Fresh Wilderness to strip out important ores. See ```removeMaterialsOnRegen``` in the [[configuration]]. By default, it removes diamonds, emeralds, mob spawners, and chests. You can add more or less if you would like but these must be in the [MATERIAL](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) format.

## What makes a chunk inactive?
A chunk is inactive when the amount of time specified in ```secondsBetweenResets``` has passed since a block has been broken or placed in the chunk. 

## Does the check run when land is unclaimed?
Yes. If ```logWhenUnclaimed``` is set to true, it will log it as a change. 