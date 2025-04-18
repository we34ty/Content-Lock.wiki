Content Lock slightly modifies the world generation of the world, which causes more floating islands and overhangs to appear.
The files that have been modified to achieve these effects are located in minecraft/worldgen/*. Here's a list of all of them:
* */configured_carver/canyon.json
* */density_function/end/base_3d_noise.json
* */density_function/overworld/base_3d_noise.json
* */density_function/overworld/sloped_cheese.json

Additional modifications to the world have been implemented to prevent Diamonds from appearing in the Overworld and instead placing them in the Nether. To balance this change now Ancient Debris will appear more frequently and has a chance to be exposed.

The chances of structures appearing as well as their locations have been modified as well, to encourage more exploration.

Vilages now generate similiarly to strongholds in rings around the [0,0] point. There can be up to 420 villages per world because of this change.