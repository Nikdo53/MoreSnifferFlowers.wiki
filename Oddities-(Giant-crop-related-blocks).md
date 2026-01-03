This page contains all blocks craftable from cropressor pieces or cropressed crops

# Cropressor
2 blocks wide, crafted from one of each cropressor piece, converts 16 crops into a single cropressed crop. (1.5) Has a progress bar on the side signifying how many more of the crop last inserted needed for cropressing.

<img src="https://github.com/user-attachments/assets/68ae0608-5c54-4262-9c23-83a748edd725" alt="cropressor" width="280"/>             


Added in 1.4, updated in 1.5 

# Rebrewing Stand
2 blocks tall, crafted from 2 broken rebrewing stands, 2 cropressed netherwarts and a tube piece. requires cropressed netherwarts, water bottles and bottles o'Extraction to work.

<img src="https://github.com/user-attachments/assets/781d9d4f-f164-4034-85df-898b4238ab80" alt="rebrewing stand" width="200"/>                       ![extracted effect icon](https://github.com/user-attachments/assets/35197577-bb20-46e2-b3d2-72b228399d81) - Extracted effect icon
![bottle o extraction](https://github.com/user-attachments/assets/5765b4e4-169c-41cb-8339-a2d0cb2808c1) - Bottle o'Extraction



Added in 1.4

### Bottle o'Extraction
Crafted from 2 amethyst shards and 3 glass block, can be used to extract the users current effect into an Extracted Potion, which can later be rebrewed. Cannot be used when the user has the **Extracted effect**.

### Rebrewing
A process of converting a single extracted potion into up to 3 stronger rebrewed potions, while adding the aforementioned extracted effect spanning their whole duration. 
The cost of each rebrewing is 2+(2*effect_count), meaning a potion with a single effect (like jump boost III) would cost 4 cropressed netherwarts, but a potion with 3 different effects (like jump boost III, water breathing and strength V) would cost 8. The red number in the bottom left shows the current cost.

Each rebrewing also requires 1 additional ingredient (like regular brewing stand) effects of each are listed below:
* **Redstone Dust** - adds 1 effect level, increases duration by 10 minutes
* **Glowstone Dust** - adds 2 effect levels, increases duration by 5 minutes
* **Gunpowder** - adds 1 effect level, increases duration by 5 minutes, converts to a splash potion
* **Dragons Breath** - adds 1 effect level, increases duration by 5 minutes, converts to a lingering potion

# Beroot Cauldron

<img width="400" alt="image" src="https://github.com/user-attachments/assets/315ca76e-5051-4e95-b4d3-33e00f92583b" />

added in 6.0

A large cauldron for crafting Beroot Soup, a soup with multiple uses and special potion effects. The cooking process starts by throwing in 1 - 3 cropressed beetroots, depending on how much soup should be made. Next step is throwing in 1 - 8 food ingredients (only vanilla and farmers delight are supported by default, more can be added with a datapack), these ingredients have 5 flavor stats: sour, salty, spicy, sweet and neutral. The final soup will vary based on these stats, the ingredients food/saturation values and the amount of stuff thrown in. The soup gets finalized by stirring the pot by right clicking a few times, then taking the soup out with a regular bowl

### Soup balancing
Calculations for the resulting soup after all ingredient have been thrown in

Soup food = 6 + average food value

Soup saturation = 7 + average saturation values

Soup item uses = (total food value/ 3f) + (total ingredient count - 4) / 2 (later clamped to 1-6 to prevent weird values)

Cauldron soup amount (how many soup items can you get) = cropressed beetroot count + (ingredients / 4)

Color = purely decorational, based on each items largest flavor, gets averaged when the soup is finished

### Soup effects (flavors)
Based on how the flavors are mixed, the soup gets 1 or more positive or negative effects.

All flavors get balanced in relation to the neutral flavor, meaning its always considered 100%. aka if you manage to get neutral of 0, all the other flavors that aren't 0 are infinity% (not good)

- The perfect sweet spot for each flavor is 66.6%, resulting in a positive effect of that flavor with an amplifier of 5
- The minimal threshold is 50%, any flavor with equal or less than that gets ignored
- The maximum is 75%, anything over gives a negative effect instead, with the amplifier increasing based on how much over 75% it is.

For example, combining tropical fish (salty 80, neutral 60) and a carrot (neutral 80) would make it 80/140 = 57%, resulting in the positive salty effect with an amplifier of 3.

Each flavor can give 1 effect meaning you could potentially have a soup with 4 effects, why not 5? because there is an exception: the neutral effects. These only show up when a soup doesn't have any other effect: The positive one (Well balanced) when the soup had over 120 of total flavor (not counting neutral) and the negative (Bland) otherwise.

### Beroot Cookbook
A book logging all effects and ingredients the player has tasted. Sorted by flavor.


