# Information about engine
welcome to the Polarstar engine community! This engine is developed by indie developer Mr.KecoBcTaBpo (Kesov Stavros). Also this engine has general GNU license, what allows you to modify it and use in your goals.
To use engine you should to install pygame:<br/>
pip install pygame
# Object map
The path of first map is written on the first line of file "save.txt" at the project folder.
the map of objects has format "*.kmf". One line in the map file is one object. Object has this format:
id/:/obj id/;/type/:/obj type/;/args/:/arg1?:?arg1 value?;?arg2?:?arg2 value?:?[other arguments]
here are 7 types of objects:
1. image
2. bg (background)
3. collision
4. door
5. trigger
6. var (variable).
7. player
## Image
Image object takes these arguments:
1. front - image texture
2. pos - position of image
3. scale - image scale
example:
id/:/imgex/;/type/:/image/;/args/:/pos?:?0,0?;?scale?:?100,100?;?front?:?textures/player.png
## Background
Background is image what doesn't lye on other objects and player. It takes only one argument - img
## collision
collision is a place to what player can't go. It takes 4 arguments:
x1,y1,x2,y2,
example:
id/:/collex/;/type/:/collision/;/args/:/x1?:?10?;?y1?:?50?;?x2?:?100?;?y2?:?500
The size of the window is 500x500 pixels
## Door
door has collision arguments and two more - map and save.
map argument is full name of map file(if map is in project direction, full name without path to project direction, ex. maps/scene1/map1) without file format.<br/>
save argument is or True or False,if it's false,map name will be saved in save file(save.txt)
## Variable
Variable is an editable object type. It takes 2 arguments:
1. vtype - type of variable (string or number)
2. value - value of variable.
The name of variable is id of object.
Example:
id/:/varex/;/type/:/var/;/args/:/vtype?:?number?;?value?:?1
## player
Player is an object what is defining the player. It takes 3 arguments:
1. spawn - position of the spawn
2. scale - size of the player
3. speed - player speed
example:<br/>
id/:/player/;/type/:/player/;/args/:/spawn?:?0,0?;?scale?:?100,100?;?speed?:?10.0
# End of first page
that's all of basics. Soon, in next pages, I will talk you about triggers, animations and dialogs