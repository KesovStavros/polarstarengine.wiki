# Animations and triggers
At this page i will talk about animations and triggers
# Animations
Animations are written at file "*. anims.kaf".
Animations file have this structure:
All animations are splitted by iterator /;/.
Every line in animation has it own structure:
1st line - animation id
2nd line - object id
3rd line - texture frames of animation (should be in textures/ direction). All frames are splitted by space.
4th line - position's changes. It's in format 0;0,where 1st number - x axis change, 2nd number - y axis change. Also they're splitted by space
5th line - loop (true or false).
Animation file example:
Planedown <br/>
Plane <br/>
plane.png plane.png plane_wheels.png plane_wheels.png plane_wheels.png <br/>
0;0 -1;-1 -3;-2 -6;-3 -10;-4 <br/>
false/;/Planefly </br>
Plane <br/>
plane_fly1.png plane_fly2.png plane_fly3.png <br/>
0;0 0;-1 0;1 <br/>

# dialogs
Dialogs add ability to talk with NPC in your game.
Dialogs are written in file "*.dialogs.kdf".
Dialogs also are splitted by iterator /;/.
Dialog has this structure:
1. Id of dialog
2. Name of talker
3. Phrases(they're splitted by \n iterator,or one line after id and name of talker = one phrase)
Example of dialog file:
Dialog1 <br/>
Author <br/>
Oh <br/>
Welcome to my game!/;/Dialog2 <br/>
Author <br/>
Oh<br/>
You are still here?<br/>
Okay<br/>
I will tell you a story/;/Dialog3<br/>
Author<br/>
One day on past at the earth were <br/>some heroes...<br/>
These heroes were very famous<br/>


# End of guide
That's all about the engine. Good luck!