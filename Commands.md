TransmuteIt has some commands for you to use!

# `/transmute`
*Permission node: `transmute.main`*

The main command is `/transmute`, it houses most of the plugin. There are many subcommands, such as

## `/transmute take [amount]`
This takes an [amount] of the item in your main hand and converts it to EMC, given it has an EMC value (see /getemc). `/transmute take` without any arguments takes the entire stack. If this is your first time transmuting the item, you'll have discovered it, enabling you to get it below.

## `/transmute get [item] [amount]` 
This converts a discovered item from EMC. Tab complete is supported for the item name.

## `/transmute learn`
This discovers the item without turning it into EMC.

# `/discoveries [search term?]`
*Permission node: `transmute.player.discoveries`*

Here you can view everything you've discovered. Just typing `/discoveries` shows everything. Adding an argument searches for that item.

# `/getemc`
*Permission node: `transmute.emc.get`*

Gets the current EMC value of the held item

# `/emc`
*Permission node: `transmute.player.emc`*

Gets your current EMC value.

# `/setemc`
*Permission node: `transmute.admin.emc.set`*

Set the EMC value of the held item.