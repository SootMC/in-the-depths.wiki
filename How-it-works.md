This plugin works in a few different parts.

## The event firing
When a player mines a block and it drops an item, it will fire the `BlockDropItemEvent`. From there the plugin will run a few checks to make sure it is valid for an opal drop. These include checking if the item dropped was a diamond, if the diamond was NOT dropped from a container breaking etc...

Once it has done the checks it will then "roll a dice". This will determine if the player has won a "Charged Opal". It does this via some very basic math.

## Rolling the dice
The way the server determines if a player has won an opal is by "rolling a dice". Essentially what it does is it has a set total (in our case 250) which is the overall size of the roll (it could be anywhere from 1-250). It then has a set number which is the "jackpot" number (in our case 66). If the randomly generated number is 66 it will then drop an opal for a player, if not it won't do anything and will leave the diamond.