# Information about engine
welcome to the Polarstar engine community! This engine is developed by indie developer Mr.KecoBcTaBpo (Kesov Stavros). Also this engine have general GNU license, what allows you to modify it and use in your goals.
# Object map
the map of objects has extension "*.kmf". One line in the map file is one object. Object has this format:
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
# Background
Background is image what doesn't lye on other objects and player. It takes only one argument - img
# collision
collision is a place to what player can't go. It takes 4 arguments:
x1,y1,x2,y2,
example:
id/:/collex/;/type/:/collision/;/args/:/x1?:?10?;?y1?:?50?;?x2?:?100?;?y2?:?500
The size of the window is 500x500 pixels