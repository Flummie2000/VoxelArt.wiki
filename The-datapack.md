# The VoxelArt datapack
VoxelArt is a datapack aimed at builders and map designers to make complex, big and organic shapes easier to create.
It features a fully customizeable brush system which can be modded easily to fit your needs. I aim at making VoxelArt fully multiplayer capeable so vanilla servers can use it as an easy to use alternative to plugins and mods.

# technically

## block placement
To place blocks without cloning blocks from the world, VoxelArt uses the [bID library](https://github.com/Flummie2000/blockID-library/wiki/The-datapack). With it VoxelArt can easily replace, place and detect existing blocks while leaving the server owner the option to install a bID with a selected set of blocks.

all block placement behaviour is controlled from vart:entitybased/clickevent

## brush movement
The brush movement is devided into multiple functions which are applied to the brush depending on the players settings:
### brush movement
  This movement is used to move the brushhead itself. It can be used to make all sorts of brushmovements which directly influence the brushs position relative to the player. To stop vart from drawing with the brush, the player can be given a score: override.va = 1  Like this, brush movements can even perform algorithmic movements and place blocks by executing the clickevent function manually.
### brush shape
  This movement is used to control the brush parts. Shape has two main variants:
   1. relative/dynamic shape

Relative shape uses axis teleportation by the brush head to move the brushparts. This enables the ability to rotate the brush easily, however the brush shape can't be edited ingame. Each shape has to have its sizes pre-programmed in the function file.

   2. total/math shape

Total shape calculates the position of the brushparts from scores which define the relative position to the brushhead. This makes it possible to post edit the position of each brushpart ingame while disabling the use of rotation. Algorithms can be used to generate new brushpart positions with total shapes.
### brush melting/hardness
  This movement controls brush behaviour relative to its current situation. It is used to make shapes blend into the terrain.