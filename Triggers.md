# Triggers
Trigger is object what will add life to your game. Triggers takes 6 required arguments:
1. taoid - object what collides with trigger
2. trigtype - type of trigger
3. x1,x2,y1,y2.
4. maxactivs - max activations
   It also can take optional arguments:
1. key - key what triggers trigger, when it can be activated.
2. operator, v1 and v2
   If trigger has these arguments, it can be activated if condition in these arguments is true.
   operator - operator of condition
   v1 - id of variable 1
   v2 - id of variable 2
   example:
   id/:/iftex/;/type/:/trigger/;/args/:/trigtype?:?move?;?maxactivs?:?inf?;?taoid?:?player?;?x1?:?50?;?x2?:?300?;?y1?:?340?;?y2?:?500?;?operator?:?==?;?v1?:?numb1?;?v2?:?numb2?;? move trigger arguments...
    operators:
1. = - string 1 equal string 2
2. == - number 1 equal number 2
3. &gt; - number 1 is greater than number 2
4. &lt; - number 1 is smaller than number 2.
# Trigger types
Triggers have 5 types:
1. move
2. animation
3. dialog
4. vchange
5. sound
## move trigger 
move trigger is a trigger, what moves object with "pos" argument. It takes these arguments:
1. moid - moving object id (player for player)
2. xm - move in x axis
3. ym - move in y axis
example:
id/:/mtex/;/type/:/trigger/;/args/:/x1?:?100?;?y1?:?100?;?x2?:?150?;?y2?:?150?;?maxactivs?:?100?;?taoid?:?player?;?trigtype?:?move?;?moid?:?player?;?xm?:?1?;?ym?:?0
## animation trigger
animation trigger takes only one argument - anim (animation id)
## dialog trigger
dialog trigger takes only one argument - dialog (dialog id)
## vchange trigger
vchange - trigger,what changes variable
It takes 3 arguments:
1. vtype - type of variables
2. v1 - variable 1
3. v2 - variable 2
vtype have 3 variants of values:
1. = - set variable 1 to variable 2
2. &plus; - add variable 1 to variable 2
3. &minus; (only for numbers) - variable 1 minus variable 2
example:
4. &ast; - multiply variable 1 with variable 2
5. / - divide variable 1 to variable 2
id/:/mtex/;/type/:/trigger/;/args/:/x1?:?100?;?y1?:?100?;?x2?:?150?;?y2?:?150?;?maxactivs?:?100?;?taoid?:?player?;?trigtype?:?vchange?;?vtype?:?string?;?v1?:?var1?;?v2?:?var2
## sound
sound trigger takes 2 arguments:
sound(path to sound) and loop (True or False)
# End of the second page
In this page you learned about trigger object - the most difficult object in the engine. At the next page i will talk about animations and dialogs