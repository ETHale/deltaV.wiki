# Kimberlite
It is very similar to stone but slightly faster to mine and easier to explode. With a mining time and blast resistance of 3.0. It has polished versions with slabs, stairs, and walls. It also has ore versions of all the ores in the game.


Kimberlite has a pressure plate and a button. The pressure plate mimics the behaviour of a stone pressure plate. As does the button, however, the button will hold for 25 ticks.

## Kimberlite Carrot 
A cave generation that is spawned in about 1 in every 110 (not sure how often this check is made). Starting from bedrock, it will grow upwards until either it runs out of 'health' (see below) or it reaches the surface. The shape is determined by the following things (all random floats are between 0 and 1):
* It has a random 'health' of `80 + (random float * 300)` which decrements by `random float * 5` each layer it adds
* Its radius starts between 1 and 6 blocks (inclusive)
* Its radius increases by: `0.1 + (random float * 0.015)` - this is floored each level
* It has added noise around the edges to make it feel more natural 
* It will start placing incomplete levels when its health < 15. At this point, it will start fizzling out, biasing the edges (placing more blocks at the edge)
* Each level is shifted on the x and  z axis very slightly

As it goes up, it will replace the following blocks:
* Any stone/Carver replaceable will be replaced with Kimberlite 
* All ores are replaced with kimberlite versions
* Bedrock has a 5% chance of becoming Molten Bedrock
* at the bottom 2% of the world, anything that would be kimberlite has the following chances to be:
  * 0.5% magma block
  * 0.5% obsidian
  * 0.5% kimberlite diamond ore
* Between the bottom 2% and 10%, anything that would be kimberlite has the following chances to be:
  * 0.2% magma block
  * 0.3% obsidian
* At any other layer, there is a 0.15% chance that a kimberlite block is instead kimberlite coal ore.

# Molten Bedrock
Molten bedrock works much the same as magma, except that, like bedrock, it cannot be broken and is immune to blast damage. It will create a bubble column and hurt you if you walk on it without crouching. However, it does 2 damage and sets you on fire for 3 seconds. 

# Hot Springs
A noise function is applied to the entire world, the inner workings of which are too complicated to explain here, but it should form an occasional pool. These pools follow the world terrain and form rims carving out the pool below them. 
## Silica
Made from the sand textures, with a saturation of 10, lightness of 22. Followed by a Gaussian Blur of radius 1.5, Gamma Boost 0, and quality 1.
Comes in sand and sandstone forms.